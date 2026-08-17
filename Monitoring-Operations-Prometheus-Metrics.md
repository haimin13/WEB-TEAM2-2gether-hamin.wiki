# 11.1 Prometheus Metrics

## 1. 개요 및 계측 설계 원칙
`WEB-TEAM2-2gether`의 모니터링 시스템은 Spring Boot Actuator와 Micrometer를 기반으로 구축되었으며, `/actuator/prometheus` 엔드포인트를 통해 프로메테우스(Prometheus)가 15초 주기로 스크랩합니다.

### 1.1 저카디널리티 (Low-Cardinality) 원칙
- **금지 태그**: `auctionId`, `userId`, `bidId`, `orderId`, `ip` 등 고유 식별자는 메트릭 태그에 포함하지 않습니다. (Cardinality 폭발로 인한 Prometheus 시계열 DB 메모리 고갈 방지)
- **허용 태그**: `operation`, `result`, `status`, `stream`, `connector`, `step`, `executor` 등 한정된 Enum 값만 태그로 사용합니다.

---

## 2. 전체 메트릭 분류 체계도

```mermaid
flowchart LR
    Root["DBidding Metrics"]
    
    Root --> HTTP["1. HTTP Server & Web"]
    HTTP --> H1["http.server.requests"]
    HTTP --> H2["http.server.requests.active"]
    
    Root --> Auction["2. Auction Domain"]
    Auction --> A1["dbidding.bid.duration"]
    Auction --> A2["dbidding.bid.critical_section.duration"]
    Auction --> A3["dbidding.bid.step.duration"]
    Auction --> A4["dbidding.bid.db_flush.duration"]
    Auction --> A5["dbidding.auction.lock.wait"]
    Auction --> A6["dbidding.auction.close.duration"]
    Auction --> A7["dbidding.auction.ending.transitions"]
    
    Root --> Wallet["3. Wallet Domain"]
    Wallet --> W1["dbidding.wallet.operation.duration"]
    Wallet --> W2["dbidding.wallet.lock.wait"]
    Wallet --> W3["dbidding.wallet.transaction.outcomes"]
    
    Root --> SSE["4. SSE Infrastructure"]
    SSE --> S1["dbidding.sse.connections"]
    SSE --> S2["dbidding.sse.connect.duration"]
    SSE --> S3["dbidding.sse.broadcast.saturated"]
    SSE --> S4["dbidding.sse.broadcast.saturated.caller-runs.duration"]
    SSE --> S5["dbidding.auction.sse.send.duration"]
    SSE --> S6["dbidding.auction.sse.send.failures"]
    
    Root --> Pool["5. Tomcat & HikariCP"]
    Pool --> T1["tomcat.connector.threads.busy"]
    Pool --> T2["tomcat.connector.threads.current"]
    Pool --> T3["tomcat.connector.threads.max"]
    Pool --> HK1["hikaricp.connections.active"]
    Pool --> HK2["hikaricp.connections.pending"]
    Pool --> HK3["hikaricp.connections.idle"]
    
    Root --> JVM["6. JVM & System"]
    JVM --> J1["jvm.memory.used"]
    JVM --> J2["jvm.gc.pause"]
    JVM --> J3["process.cpu.usage"]
```

---

## 3. 영역별 메트릭 전수 명세표 (Metrics Catalog)

### 3.1 HTTP Server & Spring Web 계층
| 메트릭 이름 | 타입 | 태그 (Tags) | 단위 | 설명 및 SLO 기준 |
| :--- | :--- | :--- | :--- | :--- |
| **`http.server.requests`** | `Timer` | `uri`, `method`, `status`, `exception` | 초 (`seconds`) | HTTP 요청 전체 레이턴시 (SLO 버킷: 100ms, 300ms, 500ms, 1s, 2s) |
| **`http.server.requests.active`** | `Gauge` | `uri`, `method` | 개수 | 현재 처리 중인 활성 인바운드 HTTP 요청 수 |

---

### 3.2 경매(Auction) 및 입찰(Bid) 도메인 계층 ([`AuctionMetrics`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/java/com/dbidding/auction/metrics/AuctionMetrics.java))
| 메트릭 이름 | 타입 | 태그 (Tags) | 단위 | 설명 및 SLO 기준 |
| :--- | :--- | :--- | :--- | :--- |
| **`dbidding.bid.duration`** | `Timer` | `result` (`accepted`, `rejected`, `error`) | 초 (`seconds`) | 입찰 요청 전체 소요 시간 (목표: p95 < 800ms, p99 < 1s) |
| **`dbidding.bid.critical_section.duration`** | `Timer` | - | 초 (`seconds`) | 락 획득 후 핵심 입찰 비즈니스 연산 시간 |
| **`dbidding.bid.step.duration`** | `Timer` | `step` (`outbid`, `hold`, `save`) | 초 (`seconds`) | 입찰 하위 단계별(이전 1위 환불, 신규 홀드, DB 저장) 처리 시간 |
| **`dbidding.bid.db_flush.duration`** | `Timer` | - | 초 (`seconds`) | `auctionRepository.flush()`로 영속성 컨텍스트를 DB로 비우는 소요 시간 |
| **`dbidding.auction.lock.wait`** | `Timer` | `operation` (`bid`, `close`) | 초 (`seconds`) | DB 모드 경매 Row 비관적 락 획득 대기 시간 (SLO: 1ms ~ 3s) |
| **`dbidding.auction.close.duration`** | `Timer` | `result` (`with_winner`, `without_trade`, `error`) | 초 (`seconds`) | 경매 마감(낙찰 처리 또는 유찰) 전체 처리 시간 |
| **`dbidding.auction.ending.transitions`** | `Counter` | - | 건수 | 마감 5분 전 도달로 `ENDING` 상태에 진입한 누적 경매 건수 |

---

### 3.3 지갑(Wallet) 금융 도메인 계층 ([`WalletMetrics`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/java/com/dbidding/wallet/metrics/WalletMetrics.java))
| 메트릭 이름 | 타입 | 태그 (Tags) | 단위 | 설명 및 SLO 기준 |
| :--- | :--- | :--- | :--- | :--- |
| **`dbidding.wallet.operation.duration`** | `Timer` | `operation` (`hold`, `release`, `capture`, `charge`, `refund`), `result` (`success`, `rejected`, `error`) | 초 (`seconds`) | 지갑 개별 조작 소요 시간 (SLO: 10ms ~ 2s, p95 < 100ms) |
| **`dbidding.wallet.lock.wait`** | `Timer` | `operation` (`hold`, `release`, `capture`, `charge`, `refund`) | 초 (`seconds`) | 지갑 Row 비관적 락(`SELECT FOR UPDATE`) 획득 대기 시간 |
| **`dbidding.wallet.transaction.outcomes`** | `Counter` | `operation`, `outcome` (`committed`, `rollback`) | 건수 | 지갑 작업이 참여한 트랜잭션의 최종 커밋/롤백 결과 |

---

### 3.4 SSE 푸시 및 비동기 인프라 계층 ([`AuctionSseMetrics`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/java/com/dbidding/auction/sse/AuctionSseMetrics.java), [`NotificationSseMetrics`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/java/com/dbidding/notification/sse/NotificationSseMetrics.java))
| 메트릭 이름 | 타입 | 태그 (Tags) | 단위 | 설명 및 역할 |
| :--- | :--- | :--- | :--- | :--- |
| **`dbidding.sse.connections`** | `Gauge` | `stream` (`auction`, `notification`, `wallet`) | 개수 | 현재 활성 유지 중인 SSE 클라이언트 연결 수 |
| **`dbidding.sse.connect.duration`** | `Timer` | `stream` (`auction`, `notification`, `wallet`) | 초 (`seconds`) | 연결 수립 요청부터 최초 `"connected"` 이벤트 전송까지의 지연 시간 (p95 < 500ms) |
| **`dbidding.sse.broadcast.saturated`** | `Counter` | `executor` (`auction`, `notification`, `wallet`) | 건수 | SSE Executor 큐 포화로 `CountingCallerRunsPolicy`가 발동된 횟수 (자원 부족 포화 지표) |
| **`dbidding.sse.broadcast.saturated.caller-runs.duration`** | `Timer` | `executor` (`auction`, `notification`, `wallet`) | 초 (`seconds`) | 작업 포화 시 요청 스레드가 브로드캐스트 작업을 직접 수행하느라 추가 소모한 시간 |
| **`dbidding.auction.sse.send.duration`** | `Timer` | - | 초 (`seconds`) | 단일 SSE 클라이언트로의 데이터 네트워크 전송 시간 |
| **`dbidding.auction.sse.send.failures`** | `Counter` | - | 건수 | 클라이언트 비정상 단절 등으로 인한 SSE 전송 실패 횟수 |

---

### 3.5 톰캣 스레드풀 & HikariCP 커넥션풀 계층 ([`PerConnectorTomcatThreadMetrics`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/java/com/dbidding/global/metrics/PerConnectorTomcatThreadMetrics.java))
| 메트릭 이름 | 타입 | 태그 (Tags) | 단위 | 설명 및 임계치 |
| :--- | :--- | :--- | :--- | :--- |
| **`tomcat.connector.threads.busy`** | `Gauge` | `connector` (`main`, `management`) | 개수 | 현재 요청을 처리 중인 톰캣 워커 스레드 수 (Main 포트 한도: 50) |
| **`tomcat.connector.threads.current`** | `Gauge` | `connector` (`main`, `management`) | 개수 | 현재 생성되어 풀에 존재하는 톰캣 스레드 수 |
| **`tomcat.connector.threads.max`** | `Gauge` | `connector` (`main`, `management`) | 개수 | 설정된 최대 톰캣 스레드 수 |
| **`hikaricp.connections.active`** | `Gauge` | `pool` (`HikariPool-1`) | 개수 | 현재 트랜잭션이 점유 중인 활성 DB 커넥션 수 (한도: 30) |
| **`hikaricp.connections.pending`** | `Gauge` | `pool` (`HikariPool-1`) | 개수 | 커넥션 풀 고갈로 대기 중인 스레드 수 (0 초과 시 즉각 경보) |
| **`hikaricp.connections.idle`** | `Gauge` | `pool` (`HikariPool-1`) | 개수 | 즉시 사용 가능한 유휴 DB 커넥션 수 |

---

### 3.6 JVM 메모리 / GC / OS 시스템 계층
| 메트릭 이름 | 타입 | 태그 (Tags) | 단위 | 설명 |
| :--- | :--- | :--- | :--- | :--- |
| **`jvm.memory.used`** | `Gauge` | `area` (`heap`, `nonheap`), `id` | 바이트 (`bytes`) | 현재 사용 중인 JVM 메모리 |
| **`jvm.memory.max`** | `Gauge` | `area` (`heap`, `nonheap`), `id` | 바이트 (`bytes`) | JVM 최대 할당 가능 메모리 |
| **`jvm.gc.pause`** | `Timer` | `action`, `cause` | 초 (`seconds`) | 가비지 컬렉션(GC) STW(Stop-The-World) 일시 중단 시간 |
| **`process.cpu.usage`** | `Gauge` | - | 비율 (0.0 ~ 1.0) | JVM 프로세스의 CPU 사용률 |
| **`system.cpu.usage`** | `Gauge` | - | 비율 (0.0 ~ 1.0) | 호스트 OS 전체 CPU 사용률 |

---

## 4. 히스토그램 버킷 및 SLO 설정 ([`application.yml`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/resources/application.yml))

```yaml
management:
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true
      slo:
        http.server.requests: 100ms,300ms,500ms,1s,2s
```
- 프로메테우스의 `histogram_quantile(0.95, sum(rate(http_server_requests_seconds_bucket[1m])) by (le))` 쿼리를 통해 엔드포인트별 정확한 p95, p99 레이턴시를 계산합니다.

---

## 5. 핵심 Prometheus PromQL 쿼리 예시

```promql
# 1. 엔드포인트별 p95 레이턴시 (초 단위)
histogram_quantile(0.95, sum(rate(http_server_requests_seconds_bucket[1m])) by (le, uri))

# 2. 5xx 에러율 (SLO 가용성 위반 감시)
sum(rate(http_server_requests_seconds_count{status=~"5.."}[1m])) 
/ sum(rate(http_server_requests_seconds_count[1m])) * 100

# 3. 입찰 전체 소요시간 p99 (상태별)
histogram_quantile(0.99, sum(rate(dbidding_bid_duration_seconds_bucket[1m])) by (le, result))

# 4. SSE 브로드캐스트 스레드 풀 포화율 (초당 포화 횟수)
sum(rate(dbidding_sse_broadcast_saturated_total[1m])) by (executor)

# 5. HikariCP 커넥션 풀 고갈률
hikaricp_connections_active{pool="HikariPool-1"} / (hikaricp_connections_active{pool="HikariPool-1"} + hikaricp_connections_idle{pool="HikariPool-1"}) * 100
```

---

> 이 문서는 AI의 도움을 받아 작성하였습니다.
