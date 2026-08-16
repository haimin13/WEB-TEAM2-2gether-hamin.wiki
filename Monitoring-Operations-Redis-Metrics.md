# 12.4 Redis Metrics 및 콜드시드 최적화 (DB 커넥션 고갈 극복)

## 1. 개요 및 설계 배경
Redis 인메모리 엔진의 안정성과 메모리 효율을 유지하기 위해 **인덱스 가비지 컬렉션(GC)**, **TTL 지터링(Jittering)**, **동시 콜드미스 배칭(Batch Coordination)** 등의 최적화 기법이 적용되어 있습니다.

---

## 2. 온디맨드 콜드시드의 진화와 DB 커넥션 고갈(Connection Starvation) 해결

### 2.1 초기 On-Demand 방식의 문제점
초기에는 경매나 지갑 요청 시 Redis에 데이터가 없으면 개별 `seedIfAbsent(id)`를 호출해 MySQL에서 데이터를 조회하는 단순 Cache-Aside 방식을 사용했습니다.
- **N+1 쿼리 폭발**:
  - 경매 1건 콜드시드 시: 경매 엔티티, 낙찰 후보, 카드 스냅샷, 이미지, 최근 입찰 등 **개별 6개 쿼리** 발생.
  - 지갑 1건 콜드시드 시: 캐치업 검증, 지갑 정보, 예치금 등 **개별 5개 쿼리** 발생.
- **커넥션 풀 고갈**: 서버 재기동 직후나 버스트 트래픽(QPS 300+) 인입 시 수백 건의 콜드 미스가 동시 발생하여 11N개의 개별 쿼리가 MySQL로 쏟아졌고, HikariCP 커넥션 풀(기본 10개)이 즉시 마르는 장애가 발생했습니다.

### 2.2 해결 아키텍처 다이어그램

```mermaid
flowchart TD
    subgraph Problem ["초기 구조: On-Demand 쿼리 폭발"]
        direction TB
        R1["요청 100건 동시 인입"] --> S1["개별 seedIfAbsent() 100회 실행"]
        S1 --> Q1["1,100개의 개별 SELECT 쿼리 동시 발송"]
        Q1 --> PoolFail["HikariCP Pool 고갈 (Connection Starvation)"]
    end

    subgraph Solution ["개선 구조: 3단계 최적화"]
        direction TB
        R2["요청 100건 동시 인입"] --> SingleFlight["1. RedisStateSingleFlight (동일 ID 중복 제거)"]
        SingleFlight --> BatchCoord["2. 5ms 윈도우 Batch Coordinator에 누적<br/>(RedisAuctionSeedBatchCoordinator)"]
        BatchCoord --> BatchQuery["3. WHERE id IN (1, 2, ..., 100) 단 1회의 배치 쿼리 실행"]
        BatchQuery --> FanOut["각 요청자의 CompletableFuture로 결과 Fan-out<br/>(DB 커넥션 단 1개만 점유!)"]
    end

    style Problem fill:#fff2f0,stroke:#ff4d4f,stroke-width:2px
    style Solution fill:#f6ffed,stroke:#52c41a,stroke-width:2px
```

### 2.3 핵심 개선 메커니즘
1. **전역 상태 캐싱 (`RedisProjectionCatchUpVerifier`)**:
   - `isCaughtUp()`(전역 불리언)을 500ms 짧은 TTL 캐시(`AUCTION_CATCHUP_CACHE_TTL`)로 묶어 중복 쿼리를 제거했습니다 (`5N -> 2N`).
2. **배치 코디네이터 (`RedisAuctionSeedBatchCoordinator`, `RedisWalletSeedBatchCoordinator`)**:
   - 5ms 시간 윈도우(`window-ms: 5`) 동안 들어오는 서로 다른 ID 요청을 묶어 단 1회의 `WHERE id IN (...)` 배치 쿼리로 조회합니다 (`2N -> O(배치 수)`).
   - 배치 크기가 200개(`max-batch-size: 200`)에 도달하면 5ms를 기다리지 않고 즉시 flush합니다.
3. **기동 시 Warm-Up 통합 (`RedisAuctionStateWarmUp`)**:
   - 재기동 시점에 마감 임박 경매와 해당 경매의 **현재 1위 입찰자(LEADING) 지갑**을 함께 묶어서 기동 시 일괄 워밍합니다.
4. **TTL 지터 (Staggering)**:
   - 모든 키가 동시에 만료되어 일제히 콜드미스가 발생하는 캐시 스탬피드를 방지하기 위해 `3600 + (id % 18001)` 공식으로 만료 시각을 1시간~6시간 사이로 분산시켰습니다.

---

## 3. ZSet 활성 인덱스 가비지 컬렉션 (Active Index GC)

- [`auction-active-index-gc.lua`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/resources/lua/auction-active-index-gc.lua)와 `RedisAuctionActiveIndexCleanupScheduler`가 1시간 주기로 실행됩니다.
- 종료되었거나 만료된 경매 ID를 정렬 ZSet(`auction:active:*`, `auction:ending-window:*`)에서 주기적으로 제거하여 메모리 누수를 방지합니다.

---

> 이 문서는 AI의 도움을 받아 작성하였습니다.
