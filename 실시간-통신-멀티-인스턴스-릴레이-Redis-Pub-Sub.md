# 4.9 멀티 인스턴스 릴레이 — Redis Pub/Sub

각 인스턴스는 자신에게 연결된 SSE 클라이언트만 안다(로컬 emitter 레지스트리). 이벤트를 발생시킨 인스턴스와 그 클라이언트가 실제로 연결돼 있는 인스턴스가 다를 수 있으므로, Redis Pub/Sub으로 모든 인스턴스에 이벤트를 전파하고 각 인스턴스가 자기가 들고 있는 연결에만 최종 전송한다.

```mermaid
flowchart LR
    Origin["이벤트 발생<br/>(입찰 처리, 알림 생성, 지갑 변경 등)"] -->|publish| Redis

    Redis["Redis Pub/Sub<br/>auction:stream · notification:push<br/>wallet:sse · session:sse:termination"]

    Redis -->|subscribe| SubA["Redis Subscriber"]
    Redis -->|subscribe| SubB["Redis Subscriber"]

    subgraph InstanceA["인스턴스 A"]
        SubA --> RegA["로컬 emitter 레지스트리"]
        RegA --> ClientA1["클라이언트 1"]
        RegA --> ClientA2["클라이언트 2"]
    end

    subgraph InstanceB["인스턴스 B"]
        SubB --> RegB["로컬 emitter 레지스트리"]
        RegB --> ClientB1["클라이언트 3"]
    end
```

이벤트는 그걸 처리한 인스턴스(위 예시에서는 인스턴스 A)에서 발행되지만, Redis가 구독 중인 **모든** 인스턴스에 그대로 전파한다 — 발행한 인스턴스 자신도 다른 구독자와 동일하게 이 메시지를 받아 자기 클라이언트에게 전송한다. 각 인스턴스는 전체 클라이언트 중 자기가 들고 있는 연결만 알기 때문에, 이 전파 없이는 다른 인스턴스에 연결된 클라이언트(클라이언트 3)에게 이벤트가 도달할 방법이 없다.

## 프로필 — `local-sse`가 전체를 끈다

- 기본(`!local-sse`): Redis Pub/Sub으로 전파. 여러 인스턴스 환경 전제.
- `local-sse`: Redis 없이 이 인스턴스의 로컬 커넥션에 직접 전달(`Local*Publisher`) — 단일 인스턴스 로컬 개발용.

각 도메인이 `XxxPublisher` 인터페이스(채널 상수 + `publish` 메서드)를 정의하고, `Redis*Publisher`/`Local*Publisher` 두 구현체를 프로필로 교체한다 — 호출부는 프로필과 무관하게 같은 인터페이스만 호출한다.

## 채널 4개

| 채널 | 발행 | 구독 | payload |
|---|---|---|---|
| `auction:stream` | `RedisAuctionStreamPublisher` | `AuctionStreamRedisSubscriber` | `AuctionStreamMessage`(이벤트 타입 + 전체 상태) |
| `notification:push` | `RedisNotificationPushPublisher` | `NotificationPushRedisSubscriber` | `List<NotificationPushMessage>`(유저별 배치) |
| `wallet:sse` | `RedisWalletSsePublisher` | `WalletSseRedisSubscriber` | `WalletBalanceChangedEvent` |
| `session:sse:termination` | `RedisSessionSseTerminationPublisher` | `SessionSseTerminationRedisSubscriber` | sessionId 문자열(JSON 아님, raw) |

네 구독자 전부 `RedisPubSubConfig`가 만드는 **하나의 `RedisMessageListenerContainer`**에 등록된다. `taskExecutor`를 따로 지정하지 않아 기본값(`SimpleAsyncTaskExecutor`, 메시지마다 새 스레드)이 쓰인다 — 한 채널의 느린 처리가 다른 채널이나 다음 메시지 처리를 막지 않는다([4.8](실시간-통신-SSE-이벤트-순서·중복·유실처리·느린-구독자)에서 이 기본 executor 특성을 검증한 내용 참고).

## 구독 후 처리 — Redis 리스너 스레드를 오래 붙잡지 않는다

- **Auction**: 구독 즉시 `broadcast()`를 호출하고, 그 안에서 커넥션별 send를 나눈다([4.6](실시간-통신-SSE-Executor-구조) 참고).
- **Notification**: 리스너 메서드 자체가 `@Async("notificationFanOutTaskExecutor")` — 구독 스레드는 역직렬화만 하고 바로 반환한다.
- **Wallet/Session-termination**: 별도 executor 없이 구독 스레드에서 그대로 처리한다 — 순수 로컬 emitter 조작뿐이라 가볍다.

## 이 메커니즘의 보장 수준 — fire-and-forget, 재전달 없음

Redis Pub/Sub은 그 순간 연결돼 있지 않은 구독자에게는 메시지를 그냥 버린다(큐잉·재전달이 없다) — `event:timeline`처럼 durable 저장 후 처리하는 구조([8.9](Database-Data-Redis-MySQL-정합성))가 아니다. 채널별로 유실이 문제되지 않는 이유가 다르다.

- **Auction**: 페이로드가 매번 최신 상태 전체라, 유실돼도 다음 broadcast가 다시 실어 보낸다([4.8](실시간-통신-SSE-이벤트-순서·중복·유실처리·느린-구독자) 참고).
- **Notification**: 저장(DB row)과 발행(이 채널)이 같은 실행 단위에서 순서대로 일어난다 — 그 단위 자체가 포화로 discard되든, 발행 후 Pub/Sub 단계에서 유실되든, 알림 row는 복구 배치가 결국 채운다([8.7](Database-Data-Notification) 참고). 유실되는 건 실시간 push 하나뿐이다.
- **Wallet**: 발행 시점에 잔고는 이미 커밋된 뒤라, 유실돼도 다음 이벤트나 재연결 시 재조회가 캐치업한다([4.5](실시간-통신-SSE-재연결-및-Backoff) 참고).
- **Session 종료**: 유실되면 그 인스턴스의 세션 SSE 연결이 즉시 끊기지 않을 수 있다 — 최종적으로는 다음 세션 재검증(만료/로그아웃 확인)에서 정리된다. 즉시성이 아니라 최종 정합성을 보장하는 채널이다.

> 이 문서는 claude의 도움을 받아 작성되었습니다.
