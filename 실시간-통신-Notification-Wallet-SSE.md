    # 4.3 Notification / Wallet SSE

[4.1 SSE 도입 이유](실시간-통신-SSE-도입-이유)에서 정리한 대로 개인화 데이터라 인증이 필요하고, [4.2 Auction SSE](실시간-통신-Auction-SSE)의 전역 브로드캐스트와 달리 처음부터 "유저 하나 : emitter 여러 개(다중 탭)" 모델이다.

## 연결 계약 — 세션 쿠키 인증

```http
GET /api/me/notifications/stream
GET /api/me/wallet/stream
```

세션 모드(`SessionAuthFilter`)가 이미 검증한 `@CurrentUser Integer userId`를 그대로 쓴다. `SessionNotificationSseController`/`SessionWalletSseController`는 `HttpSession`의 `sessionId`까지 함께 넘겨 커넥션 매니저에 등록한다.

```java
@GetMapping(value = "/api/me/notifications/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public SseEmitter stream(@CurrentUser Integer userId, HttpSession session, HttpServletResponse response) {
    response.setHeader(HttpHeaders.CACHE_CONTROL, "no-cache");
    response.setHeader("X-Accel-Buffering", "no");
    return connectionManager.connect(userId, session.getId());
}
```

**이전 방식(JWT 티켓)과의 차이**: 세션 전환 이전에는 `/api/users/{userId}/notifications/stream?ticket=...` 경로로 30초 TTL 1회용 티켓을 매번 발급받아 연결해야 했다. `EventSource`가 같은 origin이면 세션 쿠키를 자동으로 실어 보내므로, 세션 전환 이후에는 프론트가 별도 티켓 발급 없이 바로 `new EventSource(url, {withCredentials: true})`로 연결한다. 경로도 `{userId}`를 URL에 노출하던 방식에서 `/api/me/...`(세션 소유자 본인만 특정)로 바뀌어, URL 조작으로 다른 유저 스트림을 구독할 수 없다.

## 연결 관리 — 공통 SseEmitterRegistry + 세션 레지스트리

`NotificationSseConnectionManager`/`WalletSseConnectionManager`는 각각 `SseEmitterRegistry<Integer>`(키: `userId`)를 감싸고, 등록 시 `SessionSseConnectionRegistry`에도 함께 등록한다.

```java
public SseEmitter connect(Integer userId, String sessionId) {
    return register(userId, sessionId, new SseEmitter(CONNECTION_TIMEOUT_MILLIS));
}
```

`SessionSseConnectionRegistry`는 `sessionId -> Set<SseEmitter>`를 별도로 관리한다 — 로그아웃/세션 만료/관리자 강제 정지 시 `disconnect(sessionId)`를 호출하면 그 세션이 물고 있는 모든 emitter(알림+지갑 모두)를 한 번에 종료한다. 다중 인스턴스 환경에서는 세션을 삭제한 인스턴스와 SSE 연결을 들고 있는 인스턴스가 다를 수 있어, 종료 신호를 Redis Pub/Sub으로 전파한다(`RedisSessionSseTerminationPublisher`/`SessionSseTerminationRedisSubscriber`, `local-sse` 프로필에서는 `LocalSessionSseTerminationPublisher`로 즉시 로컬 처리).

Auction과 달리 알림/지갑은 이 세션 레지스트리 연동이 필수라, `SseEmitterRegistry` 생성자가 `sessionRegistry`를 옵션으로 받는다(Auction은 `null`을 넘겨 이 기능을 건너뛴다).

## 알림 — 저장과 push는 한 트랜잭션 리스너 안에서

`NotificationEventListener`는 `auction.event.*`(`AuctionOpenedEvent`/`BidPlacedEvent`/`AuctionClosedEvent`)와 `order.event.*`(`OrderCompletedEvent`/`OrderCancelledEvent`)를 `@TransactionalEventListener(AFTER_COMMIT)`으로 직접 구독한다. auction·order 도메인이 발행하는 원본 이벤트를 그대로 쓰고, notification 전용 번역 이벤트는 두지 않는다.

- `BidPlacedEvent.previousBidderId`가 있을 때만 상회 입찰 알림을 만든다(별도 outbid 이벤트 없음 — Auction SSE와 동일한 설계 원칙).
- 카드 이름은 `CardPriceService.getCard(cardId, 1)`로 조회한다(카드 담당 패키지의 유일한 공개 진입점을 재사용).
- 저장(`notificationService.save*`) 직후 같은 메서드 안에서 `notificationPushPublisher.publish(...)`를 순차 호출한다 — 저장용 내부 이벤트를 한 번 더 발행해 책임을 분리하는 방안도 검토했으나, 지금 규모에서는 오버엔지니어링이라 채택하지 않았다.
- push 실패(연결 없음/전송 에러)는 알림 저장 자체를 실패시키지 않는다 — `save()`가 먼저 커밋되고, push는 실시간성이 없어도 REST 목록 조회로 여전히 확인 가능한 best-effort 부가 기능이기 때문이다.
- 경매 오픈 알림처럼 수신자가 여러 명이고 내용이 동일하면(`handleAuctionOpened`), 유저마다 `NotificationResponse`를 새로 만들지 않고 하나만 만들어 재사용하며 `publish(List<NotificationPushMessage>)`로 한 번에 발행한다 — 유저 수와 무관하게 발행 호출 자체는 1회로 고정된다.

| 핸들러 | 구독 이벤트 | SSE fan-out |
|---|---|---|
| `handleAuctionOpened` | `AuctionOpenedEvent` | 1 : N(찜한 유저 전원, 배치 발행) |
| `handleBidPlaced` | `BidPlacedEvent` | 1 : 1(이전 최고 입찰자) |
| `handleAuctionClosed` | `AuctionClosedEvent` | 1 : 2 이하(낙찰자+판매자, 유찰이면 판매자만) |
| `handleOrderCompleted` | `OrderCompletedEvent` | 1 : 2(구매자+판매자) |
| `handleOrderCancelled` | `OrderCancelledEvent` | 1 : 2(구매자+판매자) |

`handleAuctionOpened`를 제외한 나머지 4개는 `fallbackExecution=true`를 붙인다 — 트랜잭션이 이미 끝난 뒤 이벤트가 재발행되는 경로가 있어서, 활성 트랜잭션 없이도 실행되도록 하기 위해서다.

## 지갑 — DB 반영 후 상태 스냅샷만 전달

지갑은 알림과 달리 "저장"이 없다(지갑 상태 자체가 이미 DB/Redis에 있음). `WalletSseEventListener`가 `WalletBalanceChangedEvent`(지갑 상태 전이가 승인된 직후 발행)를 구독해 그대로 `WalletSsePublisher.publish(event)`를 호출한다.

```java
@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)
public record WalletSsePayload(
        long walletVersion, long totalBalance, long frozenBalance, long availableBalance, Instant updatedAt) {
}
```

내부 `WalletBalanceChangedEvent`(Stream ID, 멱등키 등 내부 정보 포함)를 그대로 노출하지 않고, 이 브라우저 전용 DTO로 변환해서만 내보낸다. `walletVersion`은 프론트가 재연결 중 도착 순서가 뒤바뀐 이벤트를 판별하는 기준이다 — 현재 캐시 버전보다 작거나 같은 값은 적용하지 않는다([4.8](실시간-통신-SSE-이벤트-순서·중복·유실처리·느린-구독자) 참고).

## Push 릴레이 — Local/Redis 프로필, 알림/지갑 공통 패턴

두 도메인 모두 "발행"과 "로컬 전달"을 인터페이스로 분리해, 단일 인스턴스(`local-sse`)와 다중 인스턴스(기본, Redis Pub/Sub) 환경을 프로필로 병존시킨다.

| | 알림 | 지갑 |
|---|---|---|
| 발행 인터페이스 | `NotificationPushPublisher` | `WalletSsePublisher` |
| `local-sse` 구현체 | `LocalNotificationPushPublisher` — `NotificationPushDispatcher`를 거쳐 전달(프로필별 동기/가상스레드 분기, [4.7](실시간-통신-Virtual-Thread와-동시성-제한) 참고) | `LocalWalletSsePublisher` — `connectionManager.push()` 직접 호출(디스패처 계층 없음) |
| 기본(Redis) 구현체 | `RedisNotificationPushPublisher` → 채널 `notification:push` | `RedisWalletSsePublisher` → 채널 `wallet:sse` |
| 구독자 | `NotificationPushRedisSubscriber` | `WalletSseRedisSubscriber` |

```text
NotificationEventListener (저장 + 카드명 조회, 변경 없음)
  -> NotificationPushPublisher.publish(...)
       local-sse:  LocalNotificationPushPublisher  -> pushDispatcher.dispatch(...)
       기본:       RedisNotificationPushPublisher  -> Redis "notification:push"
                     -> 각 인스턴스의 NotificationPushRedisSubscriber
                     -> pushDispatcher.dispatch(userId, payload) -> 자기 로컬 연결에만 push
```

이 구조로 "이벤트를 처리한 인스턴스"와 "그 유저의 SSE 연결을 들고 있는 인스턴스"가 달라도 push가 전달된다. `NotificationEventListener`/`AuctionCommandService`의 발행 호출부는 인터페이스만 바라보므로, `local-sse` ↔ Redis 전환에 코드 변경이 필요 없다.

## Executor 분리 — origin vs fan-out

알림은 두 종류의 작업이 섞이지 않도록 executor를 분리했다.

| Executor | 담당 | 특징 |
|---|---|---|
| `notificationTaskExecutor` | `NotificationEventListener`의 저장+발행(origin) | DB 커넥션(HikariCP)을 쓰므로 동시 실행 상한이 방화벽 역할 |
| `notificationFanOutTaskExecutor` | `NotificationPushRedisSubscriber`/`LocalNotificationPushPublisher`/`heartbeat()` (subscriber, 로컬 fan-out) | 순수 네트워크 SSE send만 하는 워크로드라 origin과 풀을 공유하지 않음, `sse-virtual-threads` 프로필에서 가상 스레드로 전환 |
| `walletSseTaskExecutor` | Wallet SSE 전송 전용(core 2/max 4/queue 500) | 알림보다 작게 시작 — 지갑 이벤트 빈도가 알림보다 낮음 |

세부 executor 설정과 프로필별 전환 로직은 [4.6 SSE Executor 구조](실시간-통신-SSE-Executor-구조)/[4.7 Virtual Thread와 동시성 제한](실시간-통신-Virtual-Thread와-동시성-제한) 참고.

## 프론트 — 전역 연결과 알림 팝업

- `useNotificationStream`(`App.tsx`)과 `useWalletStream`(`AuthProvider.tsx`)은 각각 로그인 상태 동안 항상 마운트되는 지점에서 한 번만 연결한다. 둘 다 `useAuth().status === 'authenticated'`일 때만 연결하고, `anonymous`로 바뀌거나 언마운트되면 닫는다 — 알림 벨/드로어처럼 특정 컴포넌트가 열려 있을 때만 마운트되는 지점에서 연결하면 드로어를 닫을 때마다 연결이 끊기는 문제가 있어 전역으로 옮겼다.
- 수신한 알림은 캐시를 **직접 patch**한다(무효화 후 재조회가 아니라, 받은 데이터를 목록/안읽음 카운트 캐시에 바로 반영) — 그래도 SSE는 best-effort이므로, 알림 드로어를 열 때마다 하던 강제 refetch는 안전망으로 그대로 남겨뒀다.
- 화면 우측 하단 알림 팝업 스택(`NotificationToastStack`): 본문 클릭 시 읽음 처리 + 이동, X 클릭 시 읽음 처리 없이 닫기만, 30초 후 자동 소멸(읽음 처리 안 함). 여러 개 도착 시 flex 컬럼 컨테이너 안에서 순서대로 쌓여, 하나가 사라지면 나머지가 자동으로 리플로우된다.
- 지갑은 수신한 `walletVersion`이 현재 캐시보다 클 때만 헤더/지갑 조회 캐시를 갱신한다 — 재연결로 늦게 재전달된 이전 버전 이벤트가 최신 REST snapshot을 덮어쓰지 않는다.

재연결 실패 시 백오프 정책은 [4.5 SSE 재연결 및 Backoff](실시간-통신-SSE-재연결-및-Backoff)에서 다룬다.

> 이 문서는 claude의 도움을 받아 작성되었습니다.
