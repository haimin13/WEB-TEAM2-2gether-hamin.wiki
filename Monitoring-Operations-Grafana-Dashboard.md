# 12.2 Grafana Dashboard

## 1. 개요 및 설계 철학
기존에 5개(`01-load-test-overview`, `02-spring-http-jvm`, `03-infrastructure`, `04-mysql`, `05-auction-bid-wallet`)로 분산되어 있던 대시보드를 Google SRE의 **Four Golden Signals (Latency, Traffic, Errors, Saturation)** 프레임워크 기반 **단일 통합 Overview 대시보드**로 재구성했습니다.

최상위 Overview 대시보드에서 시스템 전반의 4대 신호를 한눈에 파악하고, 세부 원인 분석이 필요한 경우 각 영역별 상세 대시보드로 드릴다운(Drill-down)할 수 있도록 구성되어 있습니다.

---

## 2. 대시보드 계층 구조 다이어그램

```mermaid
flowchart TD
    Top["Top-Level Overview Dashboard<br/>(Four Golden Signals 통합 관측)"]
    
    Top --> S1["1. Latency (지연 시간)"]
    Top --> S2["2. Traffic (트래픽/처리량)"]
    Top --> S3["3. Errors (오류율)"]
    Top --> S4["4. Saturation (자원 포화도)"]
    
    Top -. 드릴다운 링크 .-> D1["01-load-test-overview (k6 부하 테스트 전반)"]
    Top -. 드릴다운 링크 .-> D2["02-spring-http-jvm (Spring/JVM 메트릭)"]
    Top -. 드릴다운 링크 .-> D3["03-infrastructure (EC2/OS 시스템 리소스)"]
    Top -. 드릴다운 링크 .-> D4["04-mysql (MySQL InnoDB 상태 및 QPS)"]
    Top -. 드릴다운 링크 .-> D5["05-auction-bid-wallet (입찰/지갑 도메인 상세)"]
```

---

## 3. Overview 4대 Golden Signals 섹션 구성 상세

### 3.1 Latency (지연 시간)
- **입찰 쓰기 상태코드별(201/400/409/500) 분리 관측**:
  - `POST /api/auctions/{id}/bids` 엔드포인트는 400(최소가 미달)과 409(경합 충돌)도 락 경합을 겪으므로, 성공과 합쳐서 보면 성공 경로의 진짜 비용이 희석됩니다.
  - 성공(201), 정책 거부(400/409), 서버 에러(500)를 각각 분리하여 관측합니다.
- **카테고리별 p95 / p99**:
  - 인증(`/login`, `/refresh`), 일반 조회(목록/상세), `bid-context`를 분리 표시하고 SLO 목표치 임계선을 표시합니다.
- **실시간 SSE 연결 지연**:
  - SSE 연결 수립 시간(`dbidding.sse.connect.duration`) 및 이벤트 전송 지연을 감시합니다.

### 3.2 Traffic (트래픽 / 처리량)
- 주요 엔드포인트별 초당 요청 수 (RPS).
- **SSE 동시 활성 연결 수**: `stream="auction"`, `stream="notification"` 분리 표시.
- MySQL QPS (Queries Per Second) 및 Redis 커맨드 처리량.

### 3.3 Errors (오류율)
- **5xx 서버 에러율 (명시적 실패)**: SLO 판정에 사용하는 유일한 하드 실패 기준 (목표: 가용성 99.9%).
- **4xx 정책적 거부율**: 경합 상황에서 발생하는 정상 거부이므로 SLO 가용성에는 미포함되나, 실시간성 문제로 인한 급증 여부를 SLI로 추적.
- **5xx의 p50 대 p99 격차 패널**: 빠른 실패와 느린 실패의 혼재 여부를 감지.

### 3.4 Saturation (자원 포화도)
- **인스턴스별 시스템 자원**: EC2 인스턴스별 CPU / Memory / Swap 사용률 (개별 분리 표시).
- **DB 커넥션 풀**: HikariCP Connection Pool 상태 (`active`, `idle`, `pending`, `max`).
- **Tomcat 워커 스레드**: 커넥터별 스레드 포화도 (`main: 8080`, `management: 9091` 분리).
- **SSE Executor 포화**: 큐 포화 카운터(`dbidding.sse.broadcast.saturated`) 및 `CallerRuns` 실행 소요 시간.

---

## 4. 도메인 상세 드릴다운 대시보드 (`05-auction-bid-wallet`)

Overview 대시보드에서 도메인 내부 병목이 의심될 경우, 드릴다운 링크를 통해 다음 세부 지표를 심층 분석합니다:
- **입찰 내부 단계별 지연**: 이전 1위 환불(`outbid`), 신규 예치금 동결(`hold`), DB 저장(`save`), `db_flush` 소요 시간
- **지갑 내부 조작 지연**: `hold`, `release`, `capture`, `charge`, `refund` 처리 시간
- **DB 락 대기 시간**: 경매 행 락 대기(`auction.lock.wait`), 지갑 행 락 대기(`wallet.lock.wait`)

---

> 이 문서는 AI의 도움을 받아 작성하였습니다.
