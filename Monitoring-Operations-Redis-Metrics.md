# 11.4 Redis System Metrics

## 1. 개요 및 모니터링 목표
Redis는 실시간 입찰 승인 및 지갑 잔액 조작의 최전선 엔진으로 동작하므로, **인메모리 사용률**, **명령어 처리 지연(Latency)**, **캐시 적중/실패율(Hit/Miss Ratio)**, **키 만료 및 가비지 컬렉션(GC)** 상태를 지속적으로 모니터링해야 합니다.

---

## 2. Redis 모니터링 아키텍처

```mermaid
flowchart LR
    Redis[("Redis In-Memory Engine")] --> Exporter["Redis Exporter (:9121)"]
    Exporter --> Prometheus["Prometheus Server"]
    Prometheus --> Grafana["Grafana (Redis Dashboard Panel)"]
    
    subgraph CoreMetrics ["핵심 Redis 감시 항목"]
        direction TB
        M1["1. 메모리 포화도 (used_memory vs maxmemory)"]
        M2["2. 커맨드 레이턴시 (EVAL Lua 소요시간)"]
        M3["3. Cache Hit / Miss 비율"]
        M4["4. 연결 클라이언트 수 (connected_clients)"]
        M5["5. ZSet GC 제거 건수 (active_index_gc)"]
    end
    
    Redis -. 계측 .-> CoreMetrics
```

---

## 3. 핵심 Redis 메트릭 명세표

| 메트릭 이름 (Prometheus) | Redis INFO 필드 | 단위 | 설명 및 이상 징후 판정 기준 |
| :--- | :--- | :--- | :--- |
| **`redis_memory_used_bytes`** | `used_memory` | 바이트 (`bytes`) | Redis가 현재 할당하여 사용 중인 총 메모리 |
| **`redis_memory_max_bytes`** | `maxmemory` | 바이트 (`bytes`) | 설정된 최대 메모리 한도 (초과 시 `OOM` 또는 `eviction` 발생) |
| **`redis_memory_used_rss_bytes`** | `used_memory_rss` | 바이트 (`bytes`) | OS가 Redis 프로세스에 실제로 할당한 물리 메모리 (단편화 비율 `mem_fragmentation_ratio` 산출에 사용) |
| **`redis_commands_duration_seconds_total`** | `cmdstat_eval` | 초 (`seconds`) | `bid-accept.lua` 등 Lua 스크립트 실행 소요 시간 (목표: < 5ms) |
| **`redis_keyspace_hits_total`** | `keyspace_hits` | 건수 | 경매/지갑 캐시 키 조회 성공 횟수 |
| **`redis_keyspace_misses_total`** | `keyspace_misses` | 건수 | 콜드 미스 발생 횟수 (급증 시 Batch Coordinator 부하 감시 필요) |
| **`redis_connected_clients`** | `connected_clients` | 개수 | Spring Boot 서버(Lettuce 풀)와 관리 도구의 활성 TCP 연결 수 |
| **`redis_evicted_keys_total`** | `evicted_keys` | 건수 | `maxmemory` 한도 도달로 강제 축출된 키 수 (정상 상태: 0) |
| **`redis_expired_keys_total`** | `expired_keys` | 건수 | TTL 만료로 정상 회수된 키 수 |

---

## 4. 캐시 적중률 (Hit Ratio) 및 지연 시간 모니터링 PromQL

```promql
# 1. Redis 캐시 적중률 (Hit Ratio, %)
sum(rate(redis_keyspace_hits_total[1m])) 
/ (sum(rate(redis_keyspace_hits_total[1m])) + sum(rate(redis_keyspace_misses_total[1m]))) * 100

# 2. Redis 메모리 포화도 (Maxmemory 대비 사용률, %)
(redis_memory_used_bytes / redis_memory_max_bytes) * 100

# 3. Lua 스크립트 (EVAL) 평균 실행 지연 시간 (밀리초)
rate(redis_commands_duration_seconds_total{cmd="eval"}[1m]) 
/ rate(redis_commands_total{cmd="eval"}[1m]) * 1000

# 4. 메모리 단편화 비율 (Fragmentation Ratio)
redis_memory_used_rss_bytes / redis_memory_used_bytes
```

---

## 5. ZSet 활성 인덱스 가비지 컬렉션 (GC) 모니터링

- 1시간 주기로 실행되는 `auction-active-index-gc.lua` 스케줄러가 종료된 경매 ID를 `auction:active:*` ZSet 인덱스에서 정상 제거하는지 모니터링합니다.
- ZSet의 카디널리티(`ZCARD`)가 활성 경매 수와 비례하여 안정적인 범위를 유지하는지 추적합니다.

---

> 이 문서는 AI의 도움을 받아 작성하였습니다.
