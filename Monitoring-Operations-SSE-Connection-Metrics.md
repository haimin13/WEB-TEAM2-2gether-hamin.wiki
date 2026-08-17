# 11.3 SSE Connection Metrics

## 1. 개요 및 계측 배경
Server-Sent Events (SSE)는 실시간 경매 호가창 갱신과 사용자 알림을 전달하는 핵심 푸시 채널입니다. 
연결 수립 지연, 활성 연결 수, 비동기 브로드캐스트 스레드 풀 포화 및 전송 실패를 실시간으로 모니터링합니다.

---

## 2. SSE 브로드캐스트 및 포화 감시 메커니즘

```mermaid
flowchart TD
    Event["입찰 체결 / 알림 발생"] --> Task["브로드캐스트 작업 생성"]
    Task --> Pool{"Auction/Notification SSE Executor<br/>(ThreadPoolTaskExecutor)"}
    
    Pool -- "스레드 가용" --> Worker["백그라운드 스레드에서 SseEmitter.send() 실행"]
    
    %% 포화 시 CallerRuns 발동
    Pool -- "풀 & 큐 포화됨!" --> Policy["CountingCallerRunsPolicy 발동"]
    Policy --> SatCount["dbidding.sse.broadcast.saturated 1 증가"]
    Policy --> RunOnCaller["요청 스레드(Tomcat Worker)에서 직접 브로드캐스트 실행<br/>(dbidding.sse.broadcast.saturated.caller-runs.duration 측정)"]
    
    Worker & RunOnCaller --> Result{"전송 성공 여부"}
    Result -- "성공" --> SendDuration["dbidding.auction.sse.send.duration 기록"]
    Result -- "실패 (클라이언트 단절)" --> SendFail["dbidding.auction.sse.send.failures 1 증가<br/>Emitter 정리"]
```

---

## 3. 주요 SSE 메트릭 상세

### 3.1 `dbidding.sse.connections` (`Gauge`)
- **태그**: `stream="auction"`, `stream="notification"`
- **설명**: 현재 서버에 연결을 유지하고 있는 SSE 클라이언트 수입니다.
- **등록 위치**: [`AuctionSseMetrics`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/java/com/dbidding/auction/sse/AuctionSseMetrics.java), [`NotificationSseMetrics`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/java/com/dbidding/notification/sse/NotificationSseMetrics.java).

### 3.2 `dbidding.sse.connect.duration` (`Timer`)
- **태그**: `stream="auction"`, `stream="notification"`
- **설명**: 클라이언트의 SSE 연결 요청 인입부터 최초 `"connected"` 핸드셰이크 이벤트 전송 완료까지의 소요 시간 (목표: p95 < 500ms).

### 3.3 `dbidding.sse.broadcast.saturated` (`Counter`)
- **태그**: `executor="auction"`, `executor="notification"`
- **설명**: SSE Executor의 작업 큐가 가득 차서 [`CountingCallerRunsPolicy`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/java/com/dbidding/sse/config/CountingCallerRunsPolicy.java)에 의해 거부된 작업 건수입니다.
- **의미**: `DiscardPolicy`와 달리 이벤트를 버리지 않고 호출 스레드가 대신 실행하므로 이벤트 유실은 없으나, 요청 스레드의 지연 시간이 증가함을 의미하는 **Saturation(포화도)** 지표입니다.

### 3.4 `dbidding.sse.broadcast.saturated.caller-runs.duration` (`Timer`)
- **설명**: 호출 스레드가 브로드캐스트 작업을 직접 수행하느라 추가로 소모한 지연 시간을 측정합니다.

---

> 이 문서는 AI의 도움을 받아 작성하였습니다.
