# 4.4 SSE 이벤트 계약

세 스트림([4.2 Auction SSE](실시간-통신-Auction-SSE), [4.3 Notification/Wallet SSE](실시간-통신-Notification-Wallet-SSE))의 실제 event name과 payload 필드 계약을 정리한다. 공통 규칙: JSON은 snake_case, 시각은 `Instant`(Auction/Wallet) 또는 `Instant`(Notification), payload는 fan-out 전에 **정확히 1회** 직렬화해 모든 대상 emitter에 같은 JSON 문자열을 보낸다.

## 공통 직렬화 규칙

```java
String serializedPayload = objectMapper.writeValueAsString(payload);
emitters.forEach(emitter -> send(emitter,
    SseEmitter.event().name(eventName).data(serializedPayload, MediaType.APPLICATION_JSON)));
```

`data(String)`만 쓰면 컨버터가 JSON 문자열을 일반 문자열로 취급해 `data: "{...}"`처럼 이중 인코딩할 수 있다 — 반드시 `data(serializedPayload, MediaType.APPLICATION_JSON)`으로 media type을 명시한다. 직렬화 실패는 특정 emitter의 네트워크 오류와 성격이 달라 `IllegalStateException`으로 감싸 fan-out 전체를 중단하고(emitter를 제거하지 않음), 성공한 emitter로의 전송은 실패해도 그 emitter만 제거하고 나머지는 계속 보낸다.

## Auction SSE — `AuctionStreamPayload`

event name은 `AuctionStreamEventType`(`AUCTION_CREATED`/`BID_PLACED`/`AUCTION_CLOSED`/`AUCTION_ENDING_STARTED`) 값을 그대로 쓴다. `type` 필드 자체는 `@JsonIgnore`라 실제 SSE JSON 바디에는 실리지 않는다(Redis pub/sub 왕복 시에는 `AuctionStreamMessage(type, payload)`로 별도로 감싸 전달하고 `withType(...)`으로 복원 — [4.2](실시간-통신-Auction-SSE) 참고). `@JsonInclude(NON_NULL)`이라 null 필드는 응답에서 아예 빠진다.

```java
public record AuctionStreamPayload(
        @JsonIgnore AuctionStreamEventType type,
        Integer auctionId, Integer cardId, String cardName, String cardPsaGrade,
        String cardLanguage, String cardThumbnailUrl, Integer sellerId,
        Integer bidderId, Integer previousBidderId, Integer winnerId,
        Long startPrice, Long currentPrice, Long finalPrice, Long bidIncrement, Integer bidCount,
        Instant endsAt, AuctionStatus status, Instant closedAt, Instant occurredAt, Instant publishedAt
) { ... }
```

이벤트 종류별로 채워지는 필드가 다르다(나머지는 null → JSON에서 생략).

| 이벤트 | 채워지는 필드 | 비고 |
|---|---|---|
| `AUCTION_CREATED` | 카드 스냅샷(`cardId`/`cardName`/`cardPsaGrade`/`cardLanguage`/`cardThumbnailUrl`), `sellerId`, `startPrice`/`currentPrice`(동일값), `bidIncrement`, `bidCount`(0), `endsAt`, `status`(OPEN) | 생성 직후 스냅샷 |
| `BID_PLACED` | `bidderId`, `previousBidderId`(최초 입찰이면 null), `currentPrice`, `bidIncrement`, `bidCount`, `endsAt`, `status` | 카드 스냅샷/`sellerId`는 반복하지 않음(목록의 기존 항목을 갱신하는 용도라 불필요) — 별도 outbid 이벤트는 만들지 않고 `previousBidderId`로 상회 입찰을 표현 |
| `AUCTION_CLOSED` | 카드 스냅샷, `winnerId`(null이면 유찰), `finalPrice`(유찰이어도 non-null), `bidCount`, `closedAt`, `status`(ENDED) | |
| `AUCTION_ENDING_STARTED` | `startPrice`/`currentPrice`/`bidIncrement`/`bidCount`/`endsAt`(estimatedCloseTime, 실제 연장 마감시각과 다름)/`status`(ENDING) | Redis 프로필은 마감 5분 전 Lua 전이 직전 state hash 값을 읽어 채운다(#446) — 처음엔 이 값들을 비워 보내 프론트 파서가 이벤트를 버리는 문제가 있었음 |

`auctionVersion`/`event id`는 payload 필드가 아니라 SSE 프로토콜의 `id:` 필드로 별도 전달한다 — `AuctionSseConnectionManager`가 broadcast마다 애플리케이션 내부 단조 증가 카운터를 부여하고, 프론트는 캐시에 이미 반영된 event id보다 작거나 같은 이벤트를 무시해 도착 순서 역전을 방어한다.

## Notification SSE — `NotificationResponse`

event name: `notification-created`. REST 목록 조회(`GET /api/notifications`)에 쓰는 응답 DTO를 SSE push에도 그대로 재사용한다 — 몸통이 같은 DTO를 SSE 전용으로 하나 더 만들 이유가 없다는 판단이었다.

```java
public record NotificationResponse(
        Long id, Integer auctionId, NotificationType type, Long bidId,
        String message, boolean isRead, Instant createdAt
) { ... }
```

배치 발행 경로(`handleAuctionOpened`, 경매 오픈 알림 등 수신자 전원이 동일 내용을 받는 경우)는 실제 INSERT 결과를 재조회하지 않으므로, `id`는 placeholder(`0L`)·`createdAt`은 근사값(발행 시각)으로 보낸다 — 다음 REST 목록 조회 때 실제 값으로 교정된다. `NotificationType`은 `AUCTION_OPENED`/`OUTBID`/`AUCTION_WON`/`AUCTION_UNSOLD`/`ORDER_COMPLETED`/`ORDER_CANCELLED` 등 알림 종류를 구분하는 enum이다.

## Wallet SSE — `WalletSsePayload`

event name: `wallet-state-changed`. 내부 `WalletBalanceChangedEvent`(Stream ID, 멱등키 등 내부 필드 포함)를 그대로 노출하지 않고 브라우저 전용 DTO로 변환한다.

```java
@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)
public record WalletSsePayload(
        long walletVersion, long totalBalance, long frozenBalance, long availableBalance, Instant updatedAt
) { ... }
```

`walletVersion`이 재연결·재전달 시 순서 역전을 판별하는 유일한 기준이다 — 프론트는 수신한 버전이 현재 캐시 버전보다 클 때만 반영한다. `local-sse` 프로필에서는 `wallets.projection_version`이 버전 원본이고, Redis 프로필에서는 Redis 지갑 hash의 `walletVersion`이 원본이며 Stream projection이 그 값을 DB로 복사한다 — 두 카운터가 별도로 증가하면 충돌하므로 어느 한쪽만 증가시킨다.

## 연결 제어 이벤트 (세 스트림 공통)

| event name | 용도 |
|---|---|
| `connected` | 연결 수립 직후 1회. `reconnectTime` 3초와 함께 전송 |
| `comment: heartbeat` | 25초 주기. named event가 아니라 SSE comment(`:heartbeat`) 형식이라 프론트 로직에 영향 없이 중간 프록시의 유휴 연결 종료만 방지 |

세 스트림 모두 이벤트 replay나 `Last-Event-ID` 기반 유실분 복구는 지원하지 않는다 — 재연결 이후의 최신 상태는 각 도메인의 REST 조회(경매 상세/알림 목록/지갑 조회)가 기준(source of truth)이며, SSE는 "연결 중 발생한 변경을 즉시 반영"하는 역할만 담당한다.

> 이 문서는 claude의 도움을 받아 작성되었습니다.
