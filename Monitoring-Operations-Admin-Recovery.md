# 11.6 Admin Recovery 기능

## 1. 개요 및 설계 배경
비동기 투영 과정에서 비정상적인 페이로드나 데이터 불일치로 인해 `ERROR`가 발생했을 때, 운영자가 원인을 분석하고 안전하게 재처리할 수 있는 관리자 전용 복구 시스템입니다.

---

## 2. 관리자 복구 시퀀스 다이어그램

```mermaid
sequenceDiagram
    autonumber
    actor Admin as 시스템 관리자 (ADMIN Role)
    participant UI as 관리자 웹 화면 (/admin)
    participant API as AuctionStreamRecoveryAdminController
    participant Service as AuctionStreamRecoveryAdminService
    participant DB as DB Table (auction_timeline_events)
    participant Worker as AuctionBidStreamConsumer (Worker)

    Admin->>UI: 1. 관리자 화면 접속
    UI->>API: GET /api/admin/auction-stream/recovery/status
    API->>Service: status(userId) -> requireAdmin 검증
    Service->>DB: PENDING/ERROR 건수 및 첫 에러 메시지 조회
    DB-->>UI: 상태 및 실패 원인 표시

    Note over Admin, UI: 운영자가 에러 원인 분석 및 조치 완료<br/>(코드 배포, DB 정합성 보정 등)

    Admin->>UI: 2. "재처리 (Replay)" 버튼 클릭
    UI->>API: POST /api/admin/auction-stream/recovery/replay
    API->>Service: replay(userId)
    Service->>DB: requeueFirstError() [첫 번째 ERROR 행을 PENDING으로 변경]
    DB-->>UI: 재처리 대기열 등록 완료 응답

    Note over Worker, DB: 3. 백그라운드 Worker가 다음 폴링에서<br/>DB Inbox ID 순서대로 자동 재투영 실행
    Worker->>DB: project(event) -> 정상 반영 시 PROCESSED 마킹
```

---

## 3. 관리자 REST API 명세

| HTTP Method | 엔드포인트 URI | 설명 |
| :--- | :--- | :--- |
| `GET` | `/api/admin/auction-stream/recovery/status` | PENDING, ERROR, PROCESSED 건수, 첫 미완료 스트림 ID, 실패 원인 메시지 반환 |
| `GET` | `/api/admin/auction-stream/recovery/events?page=0` | 미완료(`PENDING`, `ERROR`) 이벤트 목록 페이징 조회 |
| `GET` | `/api/admin/auction-stream/recovery/processed-events?page=0` | 정상 처리(`PROCESSED`) 완료된 이벤트 이력 페이징 조회 |
| `POST` | `/api/admin/auction-stream/recovery/replay` | 가장 오래된 첫 번째 `ERROR` 행을 `PENDING` 상태로 원자적 전환 |

---

## 4. 안전한 복구 원리 (Safe Replay Semantics)

1. **비동기 재처리 위임**:
   - 관리자 HTTP API 요청은 DB 도메인 테이블을 직접 건드리지 않고, 오직 `auction_timeline_events` Inbox 테이블의 상태만 `ERROR -> PENDING`으로 되돌립니다.
   - 실제 투영 로직은 단일 리더 락을 쥔 `AuctionBidStreamConsumer` 백그라운드 워커가 ID 순서대로 안전하게 수행합니다.
2. **연쇄 실패 방지**:
   - 원인 조치가 미흡하여 재처리 시 또다시 실패할 경우, 해당 이벤트는 즉시 다시 `ERROR`로 마킹되고 후속 이벤트는 안전하게 대기 상태(`PENDING`)를 유지합니다.
3. **Redis 상태 비간섭**:
   - 복구 과정은 오직 MySQL DB Inbox 테이블만을 조작하며, 이미 정상 승인된 Redis의 인메모리 상태나 Redis Stream 커서를 임의로 조작하지 않으므로 라이브 트래픽에 일체의 영향을 주지 않습니다.

---

> 이 문서는 AI의 도움을 받아 작성하였습니다.
