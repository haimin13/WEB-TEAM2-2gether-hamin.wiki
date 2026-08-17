# 11.5 Projection Pipeline Metrics

## 1. 개요 및 관측 목표
Redis 인메모리 트랜잭션과 MySQL RDB 간의 비동기 2단계 투영(Projection) 파이프라인이 정상적으로 동작하고 있는지, 투영 지연(Lag)이나 처리 실패(Error)가 발생하지 않는지 감시합니다.

---

## 2. 모니터링 아키텍처 다이어그램

```mermaid
flowchart LR
    Redis[("Redis Engine")] -->|Stream| Consumer["AuctionBidStreamConsumer"]
    
    Consumer -->|"Ingestion & Projection"| Inbox[("DB Table: auction_timeline_events")]
    
    subgraph Metrics ["Projection 모니터링 핵심 지표"]
        direction TB
        M1["1. PENDING 건수 (미처리 큐 지연)"]
        M2["2. ERROR 건수 (장애 발생 즉시 알림)"]
        M3["3. PROCESSED 건수 (정상 처리 누적량)"]
        M4["4. Projection Lag (occurred_at vs processed_at)"]
        M5["5. Leader Lock 활성 여부 (단일 워커 생존)"]
    end
    
    Inbox -. 집계 .-> Metrics
```

---

## 3. 핵심 모니터링 항목 및 임계치

| 관측 항목 | 메트릭 / 쿼리 소스 | 단위 | 정상 범위 | 경보 기준 (Alert) |
| :--- | :--- | :--- | :--- | :--- |
| **`PENDING` 큐 깊이** | `countByProjectionStatus(PENDING)` | 건수 | 0 ~ 50건 | > 100건 지속 (소비 지연 경보) |
| **`ERROR` 장애 건수** | `countByProjectionStatus(ERROR)` | 건수 | 0건 | > 0건 즉시 알림 (파이프라인 중단) |
| **`PROCESSED` 처리량** | `countByProjectionStatus(PROCESSED)` | 건수 | 단조 증가 | 변화 없음 (워커 다운 의심) |
| **투영 지연 (Lag)** | `processed_at - occurred_at` | 초 (`seconds`) | < 1초 | p95 > 3초 (DB 쓰기 병목) |
| **Leader Lock 생존** | `AuctionBidStreamConsumerLeaderLock` | 불리언 (`0/1`) | 1 (Leader 활성) | 0 (컨슈머 전원 대기 상태) |

---

## 4. Projection 파이프라인 헬스체크 PromQL

```promql
# 1. DB Inbox PENDING 큐 잔여량
dbidding_projection_inbox_pending_count

# 2. DB Inbox ERROR 발생 건수 (0 초과 시 즉각 경보)
dbidding_projection_inbox_error_count > 0

# 3. 비동기 투영 지연 시간 (초 단위)
histogram_quantile(0.95, sum(rate(dbidding_projection_lag_duration_seconds_bucket[1m])) by (le))

# 4. Consumer Leader Lock 활성 상태
dbidding_projection_consumer_leader_active
```

---

## 5. 장애 감지 시 대응 절차

1. **`ERROR > 0` 발생 시**:
   - `GET /api/admin/auction-stream/recovery/status`를 호출하여 첫 번째 실패 이벤트의 `streamId`와 `failure_message`를 확인합니다.
2. **원인 조치**:
   - 페이로드 역직렬화 오류나 스키마 불일치인 경우 핫픽스 배포, DB 정합성 문제인 경우 수동 쿼리 보정을 수행합니다.
3. **재처리 트리거**:
   - `POST /api/admin/auction-stream/recovery/replay`를 호출하여 가장 오래된 `ERROR` 행을 `PENDING`으로 되돌려 단일 워커가 순차 투영을 자동 재개하도록 합니다.

---

> 이 문서는 AI의 도움을 받아 작성하였습니다.
