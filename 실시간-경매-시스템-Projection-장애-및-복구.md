# 3.6 Projection 장애 및 복구

## 1. 개요 및 장애 격리 (Fault Isolation)
Redis 승인 경로와 MySQL 투영(Projection) 경로는 완전히 비동기적으로 분리되어 있습니다. 
따라서 MySQL DB에 일시적인 장애(데드락, 커넥션 풀 고갈, 네트워크 단절 등)가 발생해도, **사용자의 실시간 입찰 및 지갑 트랜잭션은 Redis 인메모리 상에서 정상 승인**됩니다.

장애 복구 후 밀려 있던 이벤트를 순차 투영하여 최종 일관성(Eventual Consistency)을 달성합니다.

---

## 2. 장애 처리 및 복구 흐름 다이어그램

```mermaid
flowchart TD
    Start["투영 작업 실행 (project)"] --> CatchError{"오류 발생 여부"}
    
    CatchError -- "정상 완료" --> Success["markProcessed (status: PROCESSED)"]
    
    CatchError -- "오류 발생" --> CheckTransient{"일시적 오류인가?<br/>(TransientDataAccessException 등)"}
    
    %% 일시적 오류 분기
    CheckTransient -- "일시적 오류 (Transient)" --> RetryCheck{"재시도 횟수 < 3회?"}
    RetryCheck -- "재시도 가능" --> Backoff["지수 백오프 대기<br/>(1초 -> 2초 -> 4초)"] --> Start
    RetryCheck -- "3회 모두 소진" --> MarkError
    
    %% 영구적 오류 분기
    CheckTransient -- "영구적/도메인 오류 (Terminal)" --> MarkError["Inbox 상태 ERROR로 변경<br/>(failure_message 보존)"]
    
    MarkError --> BlockNext["후속 PENDING 이벤트 투영 일시 중단<br/>(순서 무결성 보존)"]
    
    BlockNext --> AdminFix["운영자 원인 분석 및 조치<br/>(코드 배포, DB 수동 보정 등)"]
    
    AdminFix --> AdminReplay["POST /api/admin/auction-stream/recovery/replay<br/>(첫 번째 ERROR를 PENDING으로 원자적 되돌림)"]
    
    AdminReplay --> ResumeWorker["백그라운드 Worker가 DB Inbox 순서대로 투영 재개"]
```

---

## 3. 세부 오류 분류 및 처리 전략

### 3.1 일시적 오류 (Transient Errors)
- **대상**: `TransientDataAccessException`, `RecoverableDataAccessException`, `CannotCreateTransactionException` (DB 커넥션 부족, 락 획득 타임아웃 등).
- **처리 전략**:
  - `AuctionBidStreamConsumer.projectWithRetry()` 메서드가 최대 3회까지 지수 백오프(`1L << attempt` 초: 1초 $\to$ 2초 $\to$ 4초)를 적용하여 재시도합니다.
  - 일시적 부하 해소 시 정상적으로 `PROCESSED`로 전이됩니다.

### 3.2 영구적 오류 (Terminal / Domain Errors)
- **대상**: `InvalidBidStreamEventException`, `BidStreamVersionGapException`, 페이로드 역직렬화 오류 등.
- **처리 전략**:
  - 재시도를 진행하지 않고 즉시 해당 Inbox 행의 상태를 `ERROR`로 변경하고 에러 메시지를 `failure_message` 컬럼에 기록합니다.
  - **후속 이벤트 처리 차단**: 데이터의 인과 관계(Causality)가 왜곡되는 것을 막기 위해 선행 `ERROR`가 존재하는 동안에는 후속 `PENDING` 이벤트의 투영을 멈추고 안전하게 대기합니다.

---

## 4. DB Inbox 상태 전이 라이프사이클

```mermaid
stateDiagram-v2
    [*] --> PENDING: Consumer가 Stream에서 수신하여 Inbox 적재
    
    PENDING --> PROCESSED: 정상 비즈니스 도메인 투영 완료
    
    PENDING --> ERROR: 3회 재시도 초과 또는 영구적 예외 발생
    
    ERROR --> PENDING: 관리자가 원인 해결 후 replay API 호출
    
    PROCESSED --> [*]
```

- **`PENDING`**: 투영 대기 중인 상태.
- **`PROCESSED`**: MySQL RDB 도메인 테이블에 정상 반영 완료된 상태.
- **`ERROR`**: 투영 실패로 멈춰 있는 상태 (운영자 개입 필요).

---

> 이 문서는 AI의 도움을 받아 작성하였습니다.
