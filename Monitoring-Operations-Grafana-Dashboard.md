# 11.2 Grafana Dashboard

## 1. 개요 및 설계 철학
기존에 5개(`01-load-test-overview`, `02-spring-http-jvm`, `03-infrastructure`, `04-mysql`, `05-auction-bid-wallet`)로 분산되어 있던 대시보드를 Google SRE의 **Four Golden Signals (Latency, Traffic, Errors, Saturation)** 프레임워크 기반 **단일 통합 Overview 대시보드**로 재구성했습니다.

---

## 2. 대시보드 계층 구조 다이어그램

```mermaid
flowchart TD
    Top["Top-Level Overview Dashboard<br/>(전체 시스템 상태 한눈에 파악)"]
    
    Top --> S1["1. Latency (지연 시간)"]
    Top --> S2["2. Traffic (트래픽/처리량)"]
    Top --> S3["3. Errors (오류율)"]
    Top --> S4["4. Saturation (자원 포화도)"]
    Top --> S5["5. Business (비즈니스 지표)"]
    
    Top -. 드릴다운 링크 .-> D1["01-load-test-overview"]
    Top -. 드릴다운 링크 .-> D2["02-spring-http-jvm"]
    Top -. 드릴다운 링크 .-> D3["03-infrastructure"]
    Top -. 드릴다운 링크 .-> D4["04-mysql"]
    Top -. 드릴다운 링크 .-> D5["05-auction-bid-wallet"]
```

---

## 3. Overview 5대 섹션 구성 상세

### 3.1 Latency (지연 시간)
- **입찰 쓰기 상태코드별(201/400/409/500) 분리 관측**:
  - `POST /api/auctions/{id}/bids` 엔드포인트는 400(최소가 미달)과 409(경합 충돌)도 락 경합을 겪으므로 성공과 뭉치면 성공 경로의 진짜 비용이 희석됩니다.
  - 성공(201), 정책 거부(400/409), 서버 에러(500)를 별도 패널로 분리하여 관측합니다.
- **카테고리별 p95/p99**:
  - 인증(`/login`, `/refresh`), 일반 조회(목록/상세), `bid-context`를 분리 표시합니다.

### 3.2 Traffic (트래픽 / 처리량)
- 주요 엔드포인트별 초당 요청 수 (RPS).
- SSE 스트림별 동시 활성 연결 수 (`stream="auction"`, `stream="notification"`).
- MySQL QPS (Queries Per Second).

### 3.3 Errors (오류율)
- **5xx 서버 에러율**: SLO 판정의 유일한 하드 실패 기준 (목표: 가용성 99.9%).
- **4xx 정책적 거부율**: 정상적인 비즈니스 거부이므로 SLO 가용성에는 미포함되나, 실시간성 문제로 인한 이상 급증 여부를 별도 SLI로 추적.

### 3.4 Saturation (자원 포화도)
- EC2 인스턴스별 CPU / Memory / Swap 사용률.
- HikariCP Connection Pool 상태 (`active`, `idle`, `pending`, `max`).
- Tomcat 커넥터별 스레드 포화도 (`main`, `management` 포트 분리).
- SSE Executor 큐 포화 및 `CallerRuns` 발동 시간.

### 3.5 Business (비즈니스 도메인 지표)
- 초당 입찰 체결 수 및 누적 입찰 수.
- 실시간 포인트 충전/정산/환불 총액.
- 경매 마감(낙찰 vs 유찰) 처리 건수.

---

> 이 문서는 AI의 도움을 받아 작성하였습니다.
