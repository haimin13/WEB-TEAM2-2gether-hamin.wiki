# 8.2 주요 도메인 모델

[8.1 MySQL Schema](Database-Data-MySQL-Schema)의 테이블들이 실제로 어떤 도메인 경계와 참조 규칙 아래 연결돼 있는지 정리한다. 상세는 [8.3](Database-Data-Auction-Bid)~[8.9](Database-Data-Redis-MySQL-정합성) 각 절 참고.

## 패키지 = 도메인 단위, 레이어 단위 아님

`backend/src/main/java/com/dbidding` 아래 최상위 패키지는 레이어(controller/service/repository)가 아니라 **도메인(기능) 단위**로 나뉜다 — `account`, `auction`, `card`, `dashboard`, `notification`, `order`, `psa`, `statistic`, `upload`, `wallet`, `wishlist`, 그리고 여러 도메인이 공유하는 `global`/`sse`.

내부 구조는 도메인 규모에 따라 다르다 — 클래스 수가 많은 도메인(`account`/`auction`/`card`/`upload`/`wallet`)만 `domain`/`repository`/`service`/`controller`/`dto` 등으로 하위 패키지를 나누고, 나머지(`dashboard`/`notification`/`order`/`psa`/`wishlist`)는 Entity/Repository/Service/Controller가 전부 패키지 루트에 플랫하게 있다. 하위 패키지 구성도 도메인마다 다르다 — 예를 들어 `auction`은 `bid`/`sse`/`stream`/`query`/`metrics`/`config`/`exception`까지 갈라져 있지만, `wallet`은 `controller`/`domain`/`dto`/`exception`/`metrics`/`repository`/`service`/`sse` 정도로 더 단순하다.

**다른 도메인 간 참조는 주로 ID/이벤트로 연결하지만, 항상 그런 건 아니다**:

- `notification` 테이블의 `auction_id`/`bid_id`는 `auctions`/`bids`에 대한 **FK가 없다** — 정수 컬럼으로만 저장한다. 하지만 라이브 경로(`NotificationEventListener`)는 `auction.event.*`(아래 표)를 구독해 채워 넣는 반면, 복구 배치(`notification.recovery.NotificationReconciliationService`)는 이벤트를 거치지 않고 `auction.domain.Auction`/`Bid`와 그 Repository를 직접 import해서 원본 상태를 다시 읽는다 — 유실된 이벤트를 복구하는 배치라는 성격상 이벤트 경로에 의존할 수 없기 때문이다([8.7](Database-Data-Notification) 참고).
- `dashboard`도 `auction.domain.AuctionStatus`/`BidStatus`/`MyBidStatus`, `auction.repository.BidRepository`를 직접 import한다 — 참여 경매/최근 낙찰 화면을 만들려고 다른 도메인의 상태를 그 자리에서 동기 조회하는 쿼리 전용 코드라, 이벤트로 비동기 전달할 이유가 없는 읽기 경로다.
- `AuctionStatus`/`BidStatus`/`WalletAmountPolicy` 같은 상태 enum/정책 값 타입은 여러 도메인이 참조용으로 직접 import하는 게 흔하다 — 이 규칙은 Entity/Repository(쓰기 가능한 영속성 객체)에 더 무겁게 적용되고, 읽기 전용 enum 공유까지 막지는 않는다.
- `wishlists.item_id` → `card_metadata.id`, `auctions.item_id` → `card_metadata.id`처럼 FK가 걸린 경우도 있는데, 이는 "카탈로그 참조"(카드가 삭제되면 안 되는 강한 존재 의존)와 "도메인 간 경계"(알림이 경매/입찰 도메인의 내부 스키마를 몰라도 되게)를 구분한 결과다.

## 도메인 간 호출 방식 — 동기 호출 vs 이벤트

`@TransactionalEventListener(AFTER_COMMIT)`로 도메인 이벤트를 구독하는 리스너는 두 개다(`@EventListener(ApplicationReadyEvent.class)`/`WebServerInitializedEvent` 같은 스프링 프레임워크 자체 이벤트 리스너는 제외).

**`NotificationEventListener`**(notification)

| 이벤트 | 발행 도메인 | 알림 타입 |
|---|---|---|
| `AuctionOpenedEvent` | auction | `AUCTION_OPENED`(찜한 유저 전원) |
| `BidPlacedEvent` | auction | `OUTBID`(직전 최고 입찰자) |
| `AuctionClosedEvent` | auction | `AUCTION_WON`/`AUCTION_UNSOLD` |
| `OrderCompletedEvent` | order | `ORDER_COMPLETED`(구매자/판매자) |
| `OrderCancelledEvent` | order | `ORDER_CANCELLED`(구매자/판매자) |

**`WalletSseEventListener`**(wallet)

| 이벤트 | 발행 도메인 | 용도 |
|---|---|---|
| `WalletBalanceChangedEvent` | wallet, auction(`RedisBidExecutor`/`RedisAuctionCloseSchedulerProcessor`), order(`RedisOrderCommandService`) | SSE로 잔고 변경 push(`local-sse` 프로필, [4.3](실시간-통신-Notification-Wallet-SSE) 참고) |

이벤트 타입(`WalletBalanceChangedEvent`)은 wallet 패키지 소유지만, 발행은 그 변경을 유발한 도메인(auction/order/wallet 어디든)이 직접 한다 — "이벤트는 발행자가 아니라 대상 도메인이 shape를 소유"하는 경우다.

**Redis Stream 기반 프로젝션**(세 번째 메커니즘, 위 둘과 다른 성격): `auction.stream.AuctionBidStreamConsumer`가 전역 단일 컨슈머로 하나의 Redis Stream(`event:timeline`)을 읽어 MySQL에 반영한다 — 이 Stream에는 auction/wallet/order 이벤트가 함께 담긴다(`AuctionWalletTimelineEvent`/`OrderStateChangedStreamEvent`). Spring 애플리케이션 이벤트가 아니라 Redis 인프라 수준의 이벤트 소싱이라 별도로 다룬다 — 자세한 내용은 [8.9 Redis ↔ MySQL 정합성](Database-Data-Redis-MySQL-정합성) 참고.

같은 리스너 안에서 알림 메시지를 만들 때는 동기 호출도 쓴다 — `NotificationEventListener`의 `WishlistService.findUserIdsByCardId()`(찜 유저 조회), `CardPriceService.getCard()`(카드 이름 조회) 모두 직접 호출이다.

그 외 도메인 간 동기 호출: `auction`/`account`는 홀드/해제/캡처, 지갑 프로비저닝을 위해 `WalletService`를 직접 호출한다([8.4](Database-Data-Wallet-Wallet-Hold) 참고).

## 도메인 경계를 가로지르는 참조 — FK 유무

```text
auctions.item_id                ──FK──→ card_metadata.id   (카탈로그 참조)
wishlists.item_id               ──FK──→ card_metadata.id   (카탈로그 참조)
orders.auction_id               ──FK──→ auctions.id        (UNIQUE)
wallet_holds.auction_id         ──FK──→ auctions.id
point_records.auction_id        ──FK──→ auctions.id        (nullable)
notification.auction_id/bid_id  ──✕───→ (FK 없음, 정수 컬럼만 — 이벤트로 채움)
```

같은 "다른 도메인 테이블 참조"인데도 notification만 FK가 없는 이유, card_metadata 쪽 FK들이 왜 강한 참조로 남았는지는 위 "다른 도메인 간 참조" 절 참고. 그 외 도메인별 상세 생명주기(상태 전이, 동시성 제어, Redis 프로젝션 여부)는 아래 절에서 다룬다.

- [8.3 Auction / Bid](Database-Data-Auction-Bid) — 경매/입찰 엔티티, 마감 스케줄러, `timeline_events`, 멱등성.
- [8.4 Wallet / Wallet Hold](Database-Data-Wallet-Wallet-Hold) — 홀드/캡처/해제 생명주기, 동시성 버그 2건과 수정.
- [8.5 Order](Database-Data-Order) — 낙찰 후 거래, 구매확정/취소 처리.
- [8.6 Card / Statistics](Database-Data-Card-Statistics) — 카드 카탈로그, 시세 통계 3계층, PSA.
- [8.7 Notification](Database-Data-Notification) — dedup 전략, 복구 배치.
- [8.8 Index 설계](Database-Data-Index-설계) — 실측 기반 인덱스 결정.
- [8.9 Redis ↔ MySQL 정합성](Database-Data-Redis-MySQL-정합성) — Lua 승인 + 비동기 프로젝션 아키텍처.

> 이 문서는 claude의 도움을 받아 작성되었습니다.
