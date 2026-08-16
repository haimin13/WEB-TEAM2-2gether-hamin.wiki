# 4.6 SSE Executor 구조

세 SSE 스트림(Auction/Notification/Wallet)이 어떤 executor에서 얼마나 분리돼 처리되는지, 그리고 이 구조가 어떻게 지금 형태로 수렴했는지 정리한다.

## 왜 executor를 나눴는가

앱 전체에 `@EnableAsync`만 있고 기본 executor를 지정하지 않으면, Spring은 이름 없는 `@Async`를 `SimpleAsyncTaskExecutor`(풀 없이 호출마다 새 스레드 생성, 개수 제한 없음)로 폴백시킨다. 경매 마감 스케줄러가 여러 경매를 한 배치로 닫을 때처럼 이벤트가 몰리면 스레드가 무한정 생성될 수 있어, SSE 관련 작업은 전부 이름 붙은 bounded executor를 명시적으로 쓴다.

## 도메인별 executor 매핑

| Stream | Executor | 담당 작업 | 기본값(core/max/queue) |
|---|---|---|---|
| Auction | `auctionSseTaskExecutor` | heartbeat + (`sse-virtual-threads`에서만) emitter별 send | 4/8/2000 |
| Auction | `auctionSseBroadcastTaskExecutor` | `broadcast()`의 emitter 순회/코디네이션 전용(기본 프로필에서는 send도 이 스레드에서 동기 실행) | 4/8/2000 |
| Notification | `notificationTaskExecutor` | origin — 저장+발행(`NotificationEventListener`) | 4/8/2000 |
| Notification | `notificationFanOutTaskExecutor` | subscriber — 로컬 fan-out(push/heartbeat) | 4/8/2000 |
| Wallet | `walletSseTaskExecutor` | 전송 전용 | 2/4/500(알림보다 이벤트 빈도가 낮아 작게 시작) |

`auctionSseTaskExecutor`가 실제로 뭘 실행하는지는 `auctionSseSendDispatcher`(`AuctionSseExecutorConfig`) 프로필에 따라 갈린다.

- **기본 프로필(`!sse-virtual-threads`)**: `SynchronousSseSendDispatcher`가 emitter별 send를 `broadcast()` 호출 스레드에서 그대로 실행한다. `broadcast()` 자체가 `@Async("auctionSseBroadcastTaskExecutor")`이므로, 이 경우 실제 send I/O는 `auctionSseTaskExecutor`가 아니라 **`auctionSseBroadcastTaskExecutor`**가 떠안는다. `auctionSseTaskExecutor`는 이 프로필에서 `heartbeat()`만 처리한다.
- **`sse-virtual-threads` 프로필**: `PerConnectionSseSendDispatcher`가 emitter마다 독립 task로 쪼개 `auctionSseTaskExecutor`(가상 스레드)에 위임한다. 이때는 `auctionSseTaskExecutor`가 heartbeat와 emitter별 send를 **같이** 처리한다 — 공유 자원이 없는 전역 브로드캐스트라 커넥션 수만큼 task가 늘어나도 가상 스레드라 고갈 위험이 없다고 판단해 이렇게 뒀다.

**왜 기본 프로필은 이걸 쪼개지 않고 그대로 두는가**: 세분화(emitter 1개당 독립 task)는 가상 스레드 전환과 항상 같은 프로필에서만 켠다. 지금의 bounded 플랫폼 스레드 풀(core 4/max 8/queue 2000)에 세분화만 얹으면, 실제 커넥션 수가 그 상한을 넘는 순간 `CountingCallerRunsPolicy`가 task를 제출한 스레드(`broadcast()`를 돌리는 `auctionSseBroadcastTaskExecutor` 스레드)에서 그대로 동기 실행시켜버려, 결국 한 스레드가 여러 emitter의 send를 순차 처리하는 지금과 같은 모양으로 되돌아간다 — 회귀만 생기고 얻는 게 없다. 자세한 내용은 [4.7](4.7-Virtual-Thread와-동시성-제한.md) 참고(Notification 쪽도 동일한 이유로 배치 단위 `@Async`를 유지한 채 디스패처만 분기한다).

## 히스토리 1 — origin과 fan-out 분리 (#239/#305)

`NotificationSseConnectionManager.heartbeat()`는 원래 `@Async`가 전혀 없어서, 전역 `@Primary` 스케줄러(pool size 1) 스레드가 모든 유저의 모든 emitter에 동기로 send를 돌았다 — 연결이 많거나 클라이언트가 느리면 다른 `@Scheduled` 작업까지 지연시킬 수 있는 구조였다. 반면 `NotificationEventListener`의 5개 핸들러(저장, DB 커넥션 사용)와 push 전송(순수 네트워크 I/O)이 같은 executor를 공유하면, 저장 작업이 몰릴 때 push가, push가 몰릴 때 저장이 서로를 막을 수 있다. 그래서 **DB를 쓰는 origin**(`notificationTaskExecutor`)과 **순수 전송인 fan-out/subscriber**(`notificationFanOutTaskExecutor`)를 처음부터 분리했다.

## 히스토리 2 — Auction의 broadcast()와 send 분리 (#507)

가상 스레드 세마포어 캡 실험(#495/#496) 중 발견한 문제: `AuctionSseConnectionManager.broadcast()`가 `@Async("auctionSseTaskExecutor")`라서, emitter별 실제 전송과 **같은 캡(세마포어/스레드풀) 예산을 나눠 썼다.** 순회 자체는 가벼운 작업인데도 send용 캡을 갉아먹었고, 캡이 꽉 차면 `broadcast()`의 호출자 스레드(Redis 구독 스레드 또는 `local-sse` 프로필의 입찰 처리 Tomcat 스레드)가 그대로 블로킹됐다 — 특히 `local-sse`에서는 입찰 POST 응답이 느려지는 역효과로 이어졌다.

그래서 프로필과 무관하게 `broadcast()` 전용 `auctionSseBroadcastTaskExecutor`를 항상 별도로 둔다. `heartbeat()`와 (`sse-virtual-threads`에서의) emitter별 send는 여전히 `auctionSseTaskExecutor`를 쓴다.

## 히스토리 3 — 커넥션 관리 공통화 (#508, 선행 #507)

`AuctionSseConnectionManager`/`NotificationSseConnectionManager`/`WalletSseConnectionManager`가 완전히 따로 구현돼 있고 `*Metrics` 클래스도 세 벌 복붙된 상태였다(close-reason 메트릭 추가 때 거의 동일한 로직을 세 번 반복). **상속이 아니라 위임(composition)** 방향으로 정리했다 — `broadcast(payload)`/`push(userId, payload)`처럼 도메인별 API 시그니처가 달라 템플릿 메서드로 묶는 건 억지스러웠기 때문이다.

- **`SseSendDispatcher`**(`com.dbidding.auction.sse` → `com.dbidding.sse`로 승격) — `SynchronousSseSendDispatcher`(호출 스레드에서 즉시 실행)/`PerConnectionSseSendDispatcher`(커넥션 1개당 독립 task로 executor에 위임).
- **`SseEmitterRegistry<K>`** — `register(Set<K> keys, emitter, sessionId)`/`emittersFor(key)`/`send(...)`/`remove`/`connectionCount`/`heartbeatAll()`을 제공한다. `Set<K> keys`로 일반화해 Auction(emitter 1개 : auctionId 여러 개)과 Notification/Wallet(`Set.of(userId)`)를 같은 코드로 커버한다. 세션 레지스트리는 생성자에서 옵션(nullable)으로 받아 Auction만 비워둔다.

**범위는 등록/제거/connectionCount만** — 비동기·디스패치 계층 구조는 도메인별로 그대로 뒀다. 세 도메인의 "한 번에 몇 명한테 보내는지" 단위가 다르기 때문이다(Auction: 이벤트 1개→emitter 여러 개, Notification: Redis 메시지 1개=유저 여러 명의 배치, Wallet: Redis 메시지 1개=유저 1명). 이 계층을 억지로 합쳤다면(예: Notification의 바깥쪽 `@Async`를 없애고 `push()` 자체로 옮기는 식) 프로필별 task 분할 단위가 조용히 바뀌어 #362가 우려했던 bounded pool task 폭발 위험이 재발할 수 있어 건드리지 않았다.

## 포화 처리 — CallerRuns / Discard

플랫폼 스레드 풀(`ThreadPoolTaskExecutor`)의 거부 정책은 executor마다 다르다.

- **`notificationFanOutTaskExecutor`/`auctionSseTaskExecutor`/`auctionSseBroadcastTaskExecutor`**: `CountingCallerRunsPolicy`. caller가 SSE 전용 백그라운드 스레드(Redis subscriber, heartbeat 스케줄러 등)라, 큐까지 꽉 차도 이벤트를 버리지 않고 호출 스레드에서 직접 실행한다(caller-runs) — 연결된 모든 emitter가 같은 이벤트를 놓치는 것보다는 그 스레드가 잠깐 느려지는 게 낫다는 판단.
- **`notificationTaskExecutor`/`walletSseTaskExecutor`**: `CountingDiscardPolicy`. 이 둘은 caller가 API/커밋 스레드일 수 있다 — origin은 `@TransactionalEventListener(AFTER_COMMIT)`이라 입찰/주문 API 스레드가 커밋을 트리거하고, wallet은 `local-sse` 프로필에서 같은 경로를 탄다. CallerRuns를 쓰면 포화 시 그 API 스레드가 알림 저장(DB write)까지 떠안아 API 지연 + HikariCP 풀 압박이 겹치므로, 대신 task를 버린다 — 알림은 별도 복구 로직으로 목록이 유실되지 않고, 지갑 잔고는 이미 DB에 커밋된 값이라 재연결 시 다시 받으면 되기 때문에 discard해도 데이터 정합성 문제가 없다.

앱 종료 중 거부는 별도 사유(shutdown)로 구분해 정상 운영 중 포화와 혼동하지 않는다.

> 이 문서는 claude의 도움을 받아 작성되었습니다.
