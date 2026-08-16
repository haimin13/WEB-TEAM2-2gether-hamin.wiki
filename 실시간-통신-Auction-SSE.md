# 4.2 Auction SSE

[4.1 SSE 도입 이유](실시간-통신-SSE-도입-이유)에서 정리한 대로, 경매 목록·상세·대시보드는 로그인 여부와 무관한 공개 시세 데이터라 SSE 인증을 거치지 않는다.

## 연결 계약

```http
GET /api/auctions/stream?auctionIds=42,57,81
Accept: text/event-stream
```

응답 헤더는 `Cache-Control: no-cache`, `X-Accel-Buffering: no`. 연결 직후 `connected` 이벤트와 3초 재연결 시간을 보내고, 이후 25초마다 SSE comment 형식의 heartbeat로 중간 프록시의 유휴 연결 종료를 막는다. 연결 timeout은 30분이며, 만료·네트워크 단절 시 브라우저 `EventSource`가 서버가 알려준 재연결 시간을 기준으로 자동 재연결한다.

## 전역 브로드캐스트 → 선택적 구독으로 전환

처음엔 개발 편의를 위해 `auctionId` 필터 없는 **전역 브로드캐스트**로 구현했다 — 스크롤할 때마다 화면에 보이는 경매만 재구독하는 프론트 구현이 초기엔 부담이었기 때문이다. 이후 연결·이벤트 수가 늘며 "이벤트 1건 × 전체 연결 수"로 fan-out 비용이 커지는 문제가 실제로 드러나 선택적 구독으로 전환했다.

- `auctionIds`는 연결당 **최대 16개**까지만 허용한다. 목록 화면은 viewport 기준 최대 15개(현재 보이는 카드 앞뒤 3개 포함)를 구독하는데, 입찰 모달이 뜬 경매 1개가 화면 밖으로 스크롤돼도 별도로 계속 구독되는 구조라 최악의 경우 15 + 1 = 16개까지 늘어날 수 있어 캡을 16으로 잡았다. 초과·빈 값·중복은 `400 Bad Request`로 거절한다.
- 상세 페이지는 ID 하나만 연결한다(`auctionIds=42`).
- `EventSource`는 연결 이후 구독 집합을 바꿀 수 없다(커스텀 메시지를 서버로 못 보냄). 그래서 구독 대상이 바뀌면 **기존 연결을 닫고 새 query URL로 재연결**하는 방식을 쓴다. 프론트는 IntersectionObserver로 실제 교차한 카드 범위를 추적하고, 범위가 바뀔 때만 250~500ms debounce 후 재연결한다 — 스크롤 중 매 프레임마다 재연결하지 않고 스크롤이 잠깐 멈췄을 때만 재연결하기 위해서다.
- 서버는 `AuctionSseConnectionManager`가 `auctionId -> Set<SseEmitter>`와 `emitter -> Set<auctionId>` 두 인덱스(공통 `SseEmitterRegistry<Integer>`)를 유지한다. 정방향은 이벤트 전송(어느 연결에 보낼지), 역방향은 연결 종료 시 정리(그 연결이 구독하던 auctionId들에서 한 번에 제거)에 쓴다 — 연결 하나가 최대 16개 경매를 구독할 수 있어, 역방향 인덱스 없이는 종료 시 전체 경매의 구독 목록을 다 훑어야 한다. `heartbeatAll()`도 이 역방향 인덱스의 키(=연결) 집합을 순회해서, 경매 여러 개를 구독한 연결에도 heartbeat는 한 번만 나간다.

## 연결 관리와 전송

```java
public SseEmitter connect(Set<Integer> auctionIds) {
    return register(auctionIds, new SseEmitter(CONNECTION_TIMEOUT_MILLIS));
}

@Async("auctionSseBroadcastTaskExecutor")
public void broadcast(AuctionStreamPayload event) {
    Set<SseEmitter> emitters = registry.emittersFor(event.auctionId());
    if (emitters.isEmpty()) return;
    long eventId = eventSequence.incrementAndGet();
    AuctionStreamPayload publishedEvent = event.withPublishedAt(clock.instant());
    String serializedPayload = writeJson(publishedEvent);
    AuctionStreamEventType eventType = publishedEvent.type();
    emitters.forEach(emitter -> sendDispatcher.dispatch(() -> registry.send(emitter, event(eventType, serializedPayload, eventId))));
}
```

- payload는 JSON으로 **1회만 직렬화**해 모든 대상 emitter에 같은 문자열을 보낸다(fan-out마다 재직렬화하지 않음).
  - 단, `SseEventBuilder`는 emitter마다 새로 만든다 — `build()`가 내부 상태를 매번 변경하는 구조라 여러 emitter가 같은 인스턴스를 동시에 `send()` 하면 `ConcurrentModificationException`이 날 수 있기 때문이다.
- 이벤트에는 단조 증가하는 SSE `id`를 부여한다. 프론트는 이 id로 도착 순서가 뒤바뀐 이전 이벤트를 버린다([4.8](실시간-통신-SSE-이벤트-순서·중복·유실처리·느린-구독자) 참고). 서버는 이벤트 이력이나 경매별 최신 상태를 저장하지 않으며 `Last-Event-ID`도 처리하지 않는다 — 재연결 후 최신성은 활성 화면의 REST refetch가 보장한다.
- 전송 실패(`IOException`/완료된 emitter 접근)는 해당 emitter만 제거하고 나머지 전송은 계속한다. completion/timeout/error 콜백은 emitter가 가진 모든 구독 auctionId에서 함께 제거한다.
- `broadcast()`와 `heartbeat()`는 서로 다른 executor를 쓴다 — [4.6 SSE Executor 구조](실시간-통신-SSE-Executor-구조) 참고.

## Payload 3종

`AuctionStreamPayload`(구 `AuctionPayload`)는 `AUCTION_CREATED`/`BID_PLACED`/`AUCTION_CLOSED` 3종 이벤트를 표현하는 sealed 계약이다. 공개 JSON은 snake_case, ID는 Integer, 가격/버전은 Long, 시각은 `Instant`다. 필드 상세는 [4.4 SSE 이벤트 계약](실시간-통신-SSE-이벤트-계약) 참고.

- `BidPlacedPayload`는 별도 outbid 이벤트를 만들지 않는다 — `previousBidderId`가 있으면 그 유저가 상회 입찰된 것으로 취급한다.
- Redis 마감임박(`AUCTION_ENDING_STARTED`) 전이 시에도 `startPrice`/`currentPrice`/`bidIncrement`/`bidCount` 등 공통 필수 필드를 Redis state hash에서 채워 넣어 DB 프로필과 동일한 계약을 유지한다.
## 이벤트 발행 경로 — BidExecutor는 판단만, 발행은 AuctionCommandService

`BidExecutor`(`DbBidExecutor`/`RedisBidExecutor`)는 입찰 가능 여부 판단 + wallet 처리 + (buyNow 시) 원자적 쓰기만 담당하고, 이벤트 발행과는 완전히 무관하다. `RedisBidExecutor`(Lua 기반)는 애초에 Lua 안에서 publish를 할 수 없기 때문에, 두 구현체가 동일한 계약을 가지려면 발행은 항상 `AuctionCommandService`가 맡아야 한다.

```text
BidExecutor.execute() -> BidExecutionResult(result, eventData)
  -> AuctionCommandService.publishBidEvents()
       -> auctionEventPublisher.publishBidPlaced(...)     (로컬 Spring 이벤트, notification용)
       -> auctionStreamPublisher.publish(...)             (Redis/Local 직접 publish, DB 조회 없음)
```

`eventData == null`(멱등 재생 경로)이면 아무 이벤트도 발행하지 않는다.

## 인스턴스 간 릴레이 — Redis Pub/Sub

경매 스트림은 저장이 필요 없는 경로라 발행부에서 곧바로 Redis publish한다(알림처럼 로컬 이벤트를 한 번 더 거치지 않음).

```text
AuctionCommandService
  -> AuctionStreamPayload 직접 조립 -> AuctionStreamPublisher(Redis 또는 Local)
  -> [Redis 채널: auction:stream] -> 각 인스턴스의 AuctionStreamRedisSubscriber
  -> 그 인스턴스가 보유한 emitter 중 해당 auctionId 구독자에게만 전송
```

- `local-sse` 프로필: `LocalAuctionStreamPublisher`가 `AuctionSseConnectionManager.broadcast()`를 직접 호출한다(단일 인스턴스·Redis 미사용 개발 환경).
- 기본 프로필: `RedisAuctionStreamPublisher`가 Redis 채널에 발행하고, 각 인스턴스의 `AuctionStreamRedisSubscriber`가 구독해 자신이 들고 있는 emitter에만 전달한다. `AuctionStreamPayload.type()`은 `@JsonIgnore`라 Redis JSON 왕복에서 유실되므로, `AuctionStreamMessage(type, payload)`로 감싸 발행하고 구독자가 `withType(...)`으로 복원한다.
- 두 프로필 모두 `auctionId -> emitter` 인덱스, 최대 16개 검증, emitter 정리, heartbeat, payload 사전 직렬화 로직은 동일하게 공유한다 — 프로필이 바꾸는 건 "로컬 emitter까지 이벤트를 어떻게 전달하느냐"뿐이다.
- Redis 채널은 `auction:{auctionId}`처럼 경매별로 쪼개지 않고 **단일 채널**을 유지한다. 병목이 Redis 역직렬화가 아니라 emitter별 SSE 전송이기 때문에, 채널을 나눠도 얻는 이득보다 구독 관리 복잡도가 더 크다고 판단했다.

## k6 부하 검증

`backend/src/test/k6/sse/auction-stream.js`로 동시 연결 수와 오류율을 측정한다. 기준: SSE 연결 성공률 99% 초과, 연결 오류율 1% 미만, 계약 위반 payload 0건, 목표 동시 연결 50 → 500 단계별 검증. `test` 프로필의 `POST /api/auctions/stream/test-events/random-bid`로 DB 변경 없이 임의 입찰 이벤트를 발행해 부하를 만든다.

## 관찰성

`auctionId`는 Micrometer 태그로 붙이지 않는다(경매 수만큼 시계열이 느는 고카디널리티 문제). 대신 전체 연결 수, 현재 구독 중인 경매 ID 수, 이벤트 1건당 실제 fan-out 대상 수 분포, 연결당 구독 ID 수 분포, 전송 성공/실패 수와 send duration을 집계 지표로 둔다.

## 지갑 개인화 SSE와의 경계

로그인 유저의 지갑 잔액·홀드 변화는 경매 구독 여부와 무관하게 항상 반영돼야 한다. 과거 참여 경매를 전부 공개 스트림 구독 집합에 계속 추가하면 fan-out이 다시 커지므로, 지갑 상태는 이 공개 스트림이 아니라 별도 개인화 스트림(`/api/me/wallet/stream`)으로 분리했다 — [4.3 Notification/Wallet SSE](실시간-통신-Notification-Wallet-SSE) 참고.

> 이 문서는 claude의 도움을 받아 작성되었습니다.
