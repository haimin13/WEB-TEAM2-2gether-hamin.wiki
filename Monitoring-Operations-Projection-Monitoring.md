# 11.5 Projection Monitoring

## 1. 개요 및 관측 목표
Redis 인메모리 트랜잭션과 MySQL RDB 간의 비동기 영속화 파이프라인이 정상적으로 동작하고 있는지, 투영 지연(Lag)이나 처리 실패(Error)가 발생하지 않는지 감시합니다.

---

## 2. 모니터링 아키텍처 다이어그램

```mermaid
flowchart LR
    Redis[("Redis Engine")] -->|Stream| Consumer["AuctionBidStreamConsumer"]
    
    Consumer -->|"Ingestion & Projection"| Inbox[("DB Table: auction_timeline_events")]
    
    subgraph Metrics ["Projection 모니터링 지표"]
        direction TB
        M1["1. PENDING 건수 (미처리 큐 지연)"]
        M2["2. ERROR 건수 (장애 이벤트 즉각 알림)"]
        M3["3. PROCESSED 건수 (정상 처리 누적량)"]
        M4["4. Projection Lag (occurred_at vs processed_at)"]
        M5["5. Leader Lock 활성 여부"]
    end
    
    Inbox -. 집계 .-> Metrics
```

---

## 3. 핵심 모니터링 항목 및 임계치

### 3.1 DB Inbox 상태별 건수 (`auction_timeline_events`)
- **`PENDING` 건수**:
  - `countByProjectionStatus(PENDING)`: 아직 DB 도메인 테이블에 투영되지 않은 지연 큐 크기입니다.
  - 지속적으로 증가하면 Consumer 워커의 병목이나 DB 쓰기 지연을 의미합니다.
- **`ERROR` 건수**:
  - `countByProjectionStatus(ERROR)`: 즉각적인 조치가 필요한 장애 이벤트 건수입니다. (정상 상태: 0)
- **`PROCESSED` 건수**:
  - `countByProjectionStatus(PROCESSED)`: 정상 완료된 누적 이벤트 수입니다.

### 3.2 투영 지연 시간 (Projection Lag)
- 이벤트 발생 시각(`occurred_at`)과 DB 반영 완료 시각(`processed_at`)의 차이를 측정합니다.
- 정상 상태에서는 수십~수백 ms 이내를 유지해야 합니다.

### 3.3 Consumer Leader Lock 생존 여부
- 분산 환경에서 단 하나의 인스턴스가 `AuctionBidStreamConsumerLeaderLock`을 유지하며 폴링을 수행하고 있는지 확인합니다.

---

> 이 문서는 AI의 도움을 받아 작성하였습니다.
