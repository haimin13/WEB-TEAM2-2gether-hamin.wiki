# 12.1 Prometheus Metrics

## 1. 개요 및 설계 원칙
`WEB-TEAM2-2gether`의 메트릭 시스템은 Spring Boot Actuator와 Micrometer를 기반으로 구축되었으며, `/actuator/prometheus` 엔드포인트를 통해 프로메테우스가 주기적으로 스크랩합니다.

### 1.1 저카디널리티 (Low-Cardinality) 원칙
- **금지 태그**: `auctionId`, `userId`, `bidId`, `orderId`, `ip` 등 고유 식별자는 메트릭 태그에 포함하지 않습니다. (Cardinality 폭발로 인한 Prometheus 메모리 고갈 방지)
- **허용 태그**: `operation`, `result`, `status`, `stream`, `connector`, `step` 등 한정된 Enum 값만 태그로 사용합니다.

---

## 2. 주요 비즈니스 및 인프라 메트릭 명세표

```mermaid
flowchart LR
    Root["DBidding Metrics"]
    
    Root --> HTTP["HTTP Server"]
    HTTP --> H1["http.server.requests"]
    
    Root --> Auction["Auction Domain"]
    Auction --> A1["dbidding.bid.duration"]
    Auction --> A2["dbidding.bid.critical_section.duration"]
    Auction --> A3["dbidding.bid.step.duration"]
    Auction --> A4["dbidding.auction.lock.wait"]
    Auction --> A5["dbidding.auction.close.duration"]
    Auction --> A6["dbidding.auction.ending.transitions"]
    
    Root --> Wallet["Wallet Domain"]
    Wallet --> W1["dbidding.wallet.operation.duration"]
    Wallet --> W2["dbidding.wallet.lock.wait"]
    Wallet --> W3["dbidding.wallet.transaction.outcomes"]
    
    Root --> SSE["SSE Infrastructure"]
    SSE --> S1["dbidding.sse.connections"]
    SSE --> S2["dbidding.sse.connect.duration"]
    SSE --> S3["dbidding.sse.broadcast.saturated"]
    SSE --> S4["dbidding.auction.sse.send.duration"]
    
    Root --> Tomcat["Tomcat Threads"]
    Tomcat --> T1["tomcat.connector.threads.busy"]
    Tomcat --> T2["tomcat.connector.threads.current"]
    Tomcat --> T3["tomcat.connector.threads.max"]
```

| 메트릭 이름 | 타입 | 주요 태그 | 설명 및 SLO 기준 |
| :--- | :--- | :--- | :--- |
| `http.server.requests` | Timer | `uri`, `method`, `status` | HTTP 요청 레이턴시 (SLO 버킷: 100ms, 300ms, 500ms, 1s, 2s) |
| `dbidding.bid.duration` | Timer | `result` (`accepted`, `rejected`, `error`) | 입찰 요청 전체 소요 시간 (p95 < 800ms, p99 < 1s) |
| `dbidding.bid.critical_section.duration` | Timer | - | 락 획득 후 핵심 입찰 연산 시간 |
| `dbidding.bid.step.duration` | Timer | `step` (`outbid`, `hold`, `save`) | 입찰 하위 단계별 처리 시간 |
| `dbidding.auction.lock.wait` | Timer | `operation` (`bid`, `close`) | DB 모드 경매 Row 락 획득 대기 시간 |
| `dbidding.wallet.operation.duration` | Timer | `operation` (`hold`, `release`, `capture`), `result` | 지갑 조작 소요 시간 (p95 < 100ms) |
| `dbidding.wallet.lock.wait` | Timer | `operation` | 지갑 Row 락 획득 대기 시간 |
| `dbidding.wallet.transaction.outcomes` | Counter | `operation`, `outcome` (`committed`, `rollback`) | 지갑 트랜잭션 최종 결과 |
| `dbidding.auction.close.duration` | Timer | `result` (`with_winner`, `without_trade`, `error`) | 경매 마감 처리 전체 소요 시간 |
| `dbidding.auction.ending.transitions` | Counter | - | 시간 만료로 ENDING에 진입한 경매 건수 |
| `tomcat.connector.threads.busy` | Gauge | `connector` (`main`, `management`) | 톰캣 커넥터별 Busy 워커 스레드 수 |
| `tomcat.connector.threads.current` | Gauge | `connector` (`main`, `management`) | 톰캣 커넥터별 할당된 총 스레드 수 |

---

## 3. 히스토그램 버킷 및 SLO 설정 ([`application.yml`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/resources/application.yml))

```yaml
management:
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true
      slo:
        http.server.requests: 100ms,300ms,500ms,1s,2s
```
- 프로메테우스의 `histogram_quantile()` 함수를 통해 엔드포인트별 정확한 p50, p95, p99 레이턴시를 계산할 수 있도록 히스토그램 버킷이 활성화되어 있습니다.

---

> 이 문서는 AI의 도움을 받아 작성하였습니다.
