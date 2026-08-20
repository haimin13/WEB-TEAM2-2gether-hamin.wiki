# 3.6 Projection 장애 및 복구

## 1. 개요 및 장애 격리 (Fault Isolation)
Redis 승인 경로와 MySQL 투영(Projection) 경로는 완전히 비동기적으로 분리되어 있습니다. 
따라서 MySQL DB에 일시적인 장애(데드락, 커넥션 풀 고갈, 네트워크 단절 등)가 발생해도, **사용자의 실시간 입찰 및 지갑 트랜잭션은 Redis 상에서 계속 승인될 수 있습니다.** 이때 DB Inbox에 적재하지 못한 Stream 이벤트는 Redis에 대기하므로, Redis 자체의 손실까지 대비하려면 AOF·복제 등의 내구성 설정이 필요합니다.

장애 복구 후 밀려 있던 이벤트를 DB Inbox에서 다시 투영하여 최종 일관성(Eventual Consistency)을 달성합니다. Projection 오류는 해당 경매 aggregate에만 격리되며, 관계없는 다른 경매와 지갑 이벤트는 계속 처리됩니다.

---

## 2. 장애 처리 및 복구 흐름 다이어그램

```mermaid
flowchart TD
    Start["투영 작업 실행 (project)"] --> CatchError{"오류 발생 여부"}
    
    CatchError -- "정상 완료" --> Success["markProcessed (status: PROCESSED)"]
    
    CatchError -- "오류 발생" --> CheckTransient{"일시적 오류인가?<br/>(TransientDataAccessException 등)"}
    
    %% 일시적 오류 분기
    CheckTransient -- "일시적 오류 (Transient)" --> RetryCheck{"총 시도 횟수 < maxRetries?<br/>(기본값 3)"}
    RetryCheck -- "재시도 가능" --> Backoff["지수 백오프 대기<br/>(기본값: 1초 -> 2초)"] --> Start
    RetryCheck -- "설정된 총 시도 횟수 소진" --> MarkError
    
    %% 영구적 오류 분기
    CheckTransient -- "영구적/도메인 오류 (Terminal)" --> MarkError["Inbox 상태 ERROR로 변경<br/>(failure_message 보존)"]
    
    MarkError --> BlockNext["같은 auctionId의 후속 PENDING만 일시 중단<br/>(다른 aggregate는 계속 처리)"]
    
    BlockNext --> AdminFix["운영자 원인 분석 및 조치<br/>(코드 배포, DB 수동 보정 등)"]
    
    AdminFix --> AdminReplay["POST /api/admin/auction-stream/recovery/replay<br/>(첫 번째 ERROR를 PENDING으로 원자적 되돌림)"]
    
    AdminReplay --> ResumeWorker["백그라운드 Worker가<br/>처리 가능한 PENDING 중 ID 순서대로 투영 재개"]
```

---

## 3. 세부 오류 분류 및 처리 전략

### 3.1 일시적 오류 (Transient Errors)
- **대상**: `TransientDataAccessException`, `RecoverableDataAccessException`, `CannotCreateTransactionException` (DB 커넥션 부족, 락 획득 타임아웃 등).
- **처리 전략**:
  - `AuctionBidStreamConsumer.projectWithRetry()`는 `maxRetries`에 설정된 횟수만큼 **총 Projection 시도**를 수행합니다. 기본값은 3이므로 최초 1회와 재시도 2회를 포함합니다.
  - 실패 후 다음 시도까지 `1L << attempt` 초를 대기하므로, 기본 설정의 대기는 1초 $\to$ 2초입니다. 마지막 실패 후에는 4초를 대기하지 않고 `ERROR`로 전환합니다.
  - 각 시도는 Inbox의 `attempt_count`를 증가시키고 `last_attempt_at`을 갱신합니다.
  - 일시적 부하 해소 시 정상적으로 `PROCESSED`로 전이됩니다.

### 3.2 영구적 오류 (Terminal / Domain Errors)
- **대상**: `InvalidBidStreamEventException`, `BidStreamVersionGapException`, 페이로드 역직렬화 오류 등.
- **처리 전략**:
  - 재시도를 진행하지 않고 즉시 해당 Inbox 행의 상태를 `ERROR`로 변경하고 에러 메시지를 `failure_message` 컬럼에 기록합니다.
  - **aggregate 단위 후속 차단**: `auctionId`가 있는 `ERROR`가 발생하면 같은 경매의 후속 `PENDING` 이벤트만 대기합니다. `findNextEligiblePending()`은 오류로 막힌 경매를 제외하고 가장 오래된 `PENDING`을 선택합니다.
  - `auctionId`가 없는 지갑 이벤트의 `ERROR`는 특정 경매를 차단하지 않으며, 관계없는 이벤트는 계속 투영됩니다.

---

## 4. DB Inbox 상태 전이 라이프사이클

```mermaid
stateDiagram-v2
    [*] --> PENDING: Consumer가 Stream에서 수신하여 Inbox 적재
    
    PENDING --> PROCESSED: 정상 비즈니스 도메인 투영 완료
    
    PENDING --> ERROR: 기본 총 3회 시도 소진 또는 영구적 예외 발생
    
    ERROR --> PENDING: 관리자가 원인 해결 후 replay API 호출
    
    PROCESSED --> [*]
```

- **`PENDING`**: 투영 대기 중인 상태.
- **`PROCESSED`**: MySQL RDB 도메인 테이블에 정상 반영 완료된 상태.
- **`ERROR`**: 투영에 실패한 상태입니다. `auctionId`가 있으면 해당 경매의 후속 투영이 대기하므로 운영자의 원인 조치 및 replay가 필요합니다.

---

## 5. 관리자 전용 복구 REST API ([`AuctionStreamRecoveryAdminController`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/java/com/dbidding/auction/controller/AuctionStreamRecoveryAdminController.java))

장애 상황에서 운영자가 원인을 분석하고 안전하게 재처리할 수 있도록 전용 관리자 엔드포인트를 제공합니다. Controller와 Service는 `redis` 프로파일에서만 활성화되며, 요청 사용자의 `ADMIN` 권한을 검증합니다.

| HTTP Method | 엔드포인트 URI | 설명 |
| :--- | :--- | :--- |
| `GET` | `/api/admin/auction-stream/recovery/status` | PENDING, ERROR, PROCESSED 건수, 첫 미완료 스트림 ID/실패 메시지, 최근 PROCESSED ID/처리 시각 반환 |
| `GET` | `/api/admin/auction-stream/recovery/events?page=0` | 미완료(`PENDING`, `ERROR`) 이벤트 목록 페이징 조회 |
| `GET` | `/api/admin/auction-stream/recovery/processed-events?page=0` | 정상 처리(`PROCESSED`) 완료된 이벤트 이력 페이징 조회 |
| `POST` | `/api/admin/auction-stream/recovery/replay` | 가장 오래된 첫 번째 `ERROR` 행을 `PENDING` 상태로 원자적 전환 (`requeueFirstError`) |

### 5.1 안전한 복구 원리 (Safe Replay Semantics)
1. **비동기 재처리 위임**:
   - 관리자 HTTP API 요청은 DB 도메인 테이블을 직접 건드리지 않고, `timeline_events` Inbox에서 ID가 가장 작은 `ERROR` 행 하나를 `PENDING`으로 되돌립니다.
   - 실제 투영은 단일 리더 락을 쥔 `AuctionBidStreamConsumer`가 `findNextEligiblePending()`으로 선택한 이벤트를 수행합니다. 차단된 경매를 제외한 처리 가능 이벤트 사이에서 ID 오름차순을 따릅니다.
2. **연쇄 실패 방지**:
   - 원인 조치가 미흡하여 재처리가 다시 실패하면 동일한 재시도 정책을 거친 후 `ERROR`로 복귀합니다. `auctionId`가 있는 경우에만 같은 경매의 후속 `PENDING`이 대기합니다.
3. **Redis 상태 비간섭**:
   - replay API 자체는 Redis Stream 커서나 승인 상태를 수동으로 조작하지 않습니다. 다만 이후 Worker의 Projection은 DB를 갱신하고 주문 Projection 상태를 Redis에 반영할 수 있으며, 처리 리소스를 사용하므로 라이브 트래픽에 영향이 전혀 없다고 보장하지는 않습니다.

---

> 이 문서는 AI의 도움을 받아 작성하였습니다.