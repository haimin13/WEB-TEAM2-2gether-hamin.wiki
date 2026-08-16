# 8.3 Auction / Bid

`auctions`/`bids`/`images`/`auto_bid_contracts`/`timeline_events` 다섯 테이블로 구성된다.

## 엔티티 — 낙관적 락 대신 애플리케이션 버전 관리

`Auction`/`Bid` 모두 JPA `@Version`(낙관적 락)을 쓰지 않는다. 동시성은 두 가지 다른 방식으로 보장한다.

- DB 전용(`!redis`) 경로: `SELECT ... FOR UPDATE`(`findByIdForUpdate`) 비관적 락.
- Redis 전용(`redis`) 경로: Lua 스크립트의 원자성 + `auctions.last_bid_event_version` high-water mark.

`last_bid_event_version`은 낙관적 락 컬럼이 아니라 "이 DB row에 마지막으로 반영된 Redis 스트림 입찰 이벤트 버전"이다. `applyStreamBid(auctionVersion, ...)`는 `auctionVersion <= lastBidEventVersion`이면 아무것도 하지 않고(오래된/중복 이벤트 방어), `isNextBidEventVersion()`으로 엄격한 `+1` 순서까지 검증한다 — 이벤트 소싱의 "높은 수위선" 역할이다.

`Auction.changeRateBasisPoints`는 컬럼이 아니라 `@Formula("floor((current_price - start_price) * 10000.0 / start_price)")`(Hibernate 계산 컬럼)로, 변동률 정렬/랭킹 조회에 별도 저장 없이 쓴다.

```java
public enum AuctionStatus { OPEN, ENDING, ENDED, CANCELLED, FAILED }
public enum BidStatus { LEADING, OUTBID, WON, CANCELLED }
```

`Bid.leading()`으로 생성되고, 새 최고 입찰이 들어오면 `markOutbid()`(LEADING→OUTBID), 마감 시 현재 리더만 `markWon()`(LEADING→WON, 리더가 아니면 예외)으로 전이한다. `findByIdForUpdate`는 PK로 단일 row만 잠근다 — 인덱스나 테이블 전체로 락이 새지 않는다.

`Auction`은 `closeTime`(실제 마감 시각)과 별도로 `estimatedCloseTime`(원래 예정 마감 시각)을 둔다 — 아래 ENDING 전환에서 실제 마감이 랜덤하게 뒤로 밀려도, 클라이언트에는 "원래 몇 시에 끝날 예정이었는지"를 그대로 보여주기 위해서다([4.4](4.4-SSE-이벤트-계약.md) 참고).

## OPEN → ENDING 전환 — 안티스나이핑 윈도우

`ENDING`은 마감 임박 구간에서 저격 입찰(안티스나이핑)을 막기 위한 별도 상태다. 마감 5분 전(`AuctionEndingPolicy.WINDOW = Duration.ofMinutes(5)`)에 도달한 `OPEN` 경매는 60~120초 사이의 임의 시간(`RandomEndingExtensionProvider`)만큼 `closeTime`을 뒤로 미루면서 `ENDING`으로 전이한다 — 매번 다른 폭으로 늘어나기 때문에, 마감 직전에 입찰해 안전하게 낙찰받으려는 시도를 예측할 수 없게 만든다.

- DB 전용 경로: `AuctionEndingTransitionService.transitionIfDue()`가 `findByIdForUpdate` + `@Transactional(REQUIRES_NEW)`로 경매 하나를 잠그고, `OPEN`이면서 윈도우에 든 경우에만 `auction.enterEnding(randomExtension)`을 호출한다.
- Redis 전용 경로: `RedisAuctionEndingTransitionProcessor`가 `auction:ending-window:by-close-time` ZSET에서 대상을 뽑아 전용 Lua 스크립트로 원자적으로 전이시킨다.

두 경로 모두 전이 성공 시 `AuctionCloseScheduleChangedEvent`(재스케줄 신호)와 SSE `AUCTION_ENDING_STARTED` 이벤트를 발행한다.

## 경매 마감 — 두 스케줄러가 "ENDING 전환"과 "종료 처리"를 같이 트리거

경매를 실제로 건드리는 스케줄러는 두 개이고, 각각이 매번 ENDING 전환(`AuctionEndingTransitionProcessor`)과 마감 처리(`AuctionCloseSchedulerProcessor`)를 순서대로 함께 호출한다 — 둘 다 프로필별(`Db*`/`Redis*`) 구현체로 갈리는 인터페이스다.

| 스케줄러 | 주기 | 방식 | `@SchedulerLock` |
|---|---|---|---|
| `AuctionDeadlineScheduler` | 이벤트 기반 정밀 타이머 — 다음 ENDING 진입 시각/마감 시각 중 더 이른 쪽에 한 번만 예약 실행, 처리 후 즉시 재예약 | `TaskScheduler.schedule(..., 정확한 시각)` | 없음 |
| `AuctionClosingScheduler` | 고정 지연 60초(백업, `auction.closing.scheduler.fixed-delay-ms`로 조정 가능) | `@Scheduled(fixedDelayString=...)` | `@SchedulerLock(name="auction-closing-backup-scheduler", lockAtLeastFor=PT10S, lockAtMostFor=PT5M)` |

`AuctionDeadlineScheduler`는 입찰로 마감 시각이 바뀔 때마다(`AuctionCloseScheduleChangedEvent`) 재예약되는 정밀 타이머라 락이 없어도 같은 경매를 중복 처리할 위험이 낮고, TOCTOU 재검증(아래)이 최종 방어선이다. `AuctionClosingScheduler`는 다중 인스턴스에서 60초마다 전원이 동시에 도는 배치라 ShedLock으로 인스턴스 하나만 실행되게 한다.

**DB 전용 경로의 마감 처리(`AuctionDueClosingService`)**:

1. 후보 조회는 `SELECT id`만(`findDueAuctionIds`, `FOR UPDATE` 없음) — 조회 중 row/갭 락을 전혀 잡지 않는다.
2. 후보 전체를 `auctionCloseTaskExecutor`(core=max=4, queue=100)에 `CompletableFuture.supplyAsync`로 한꺼번에 제출한다 — 동시에 처리되는 건 최대 4개뿐이고 나머지는 큐에서 대기한다.
3. 각 후보는 `AuctionCommandService.closeDueAuction()`이 `@Transactional(REQUIRES_NEW, READ_COMMITTED)`인 별도 트랜잭션으로 처리한다 — 경매 row 하나만 잠그고, 정산 직전에 `status IN (OPEN, ENDING) AND close_time <= now`를 다시 검증해(TOCTOU 방어) 이미 처리된 경매를 안전하게 건너뛴다.
4. 락 대기 중 타임아웃(`PessimisticLockingFailureException`)이 나면 경매당 최대 3회까지 재시도하고, 그래도 실패하면 그 경매만 건너뛰고 나머지는 계속 처리한다.
5. 백업 스케줄러(60초)와 이벤트 기반 정밀 타이머가 같은 경매를 동시에 집어도, 먼저 커밋한 트랜잭션이 상태를 바꾸면 나중 트랜잭션은 TOCTOU 재검증에서 걸러져 안전한 no-op이 된다.

**Redis 전용 경로의 마감 처리(`RedisAuctionCloseSchedulerProcessor`)**: `auction:active:by-close-time` ZSET에서 마감 시각이 지난 경매를 뽑아, 경매당 Lua 스크립트(`auctionCloseRequestScript`)로 상태 전이+타임라인 스트림 `XADD`를 원자적으로 실행한다. 낙찰자가 있으면 그 자리에서 `WalletBalanceChangedEvent`도 함께 발행해 SSE로 잔고 변경을 즉시 알린다 — MySQL 반영은 별도의 스트림 컨슈머가 비동기로 따라간다(아래 `timeline_events` 참고).

**`shedlock` 테이블과의 관계**: `AuctionClosingScheduler`(백업, 위 표)는 ShedLock을 쓰지만, `AuctionDeadlineScheduler`(정밀 타이머)는 여전히 안 쓴다. Redis 스트림 프로젝션 컨슈머는 또 다른 메커니즘(Redis 기반 리더 락, `event:timeline:consumer-leader-lock`)을 쓴다 — 스케줄러 3종이 서로 다른 세 가지 방식(ShedLock/무락+재검증/Redis 리더 락)으로 다중 인스턴스 중복 실행을 막는 셈이다.

## 입찰 시 지갑 락 순서 — 데드락 방지

지갑 홀드/해제/캡처가 한 요청 안에서 여러 개 겹칠 수 있는 두 지점이 있고, 각각 다른 방식으로 순서를 고정한다(`DbBidExecutor`).

- **일반 입찰(상회 입찰 발생)**: 새 입찰자의 `hold()`와 직전 리더의 `release()`가 겹친다. `shouldReleasePreviousHoldFirst()`가 `직전 리더의 userId < 현재 입찰자의 userId`이면 release를 먼저, 아니면 hold를 먼저 실행해 항상 작은 userId 쪽 지갑을 먼저 건드린다.
- **즉시구매(buy now)**: 입찰자/직전 리더/판매자까지 최대 3개 지갑이 한 트랜잭션에서 얽힌다. `WalletService.lockWalletsInOrder(userId, previousLeadingBidderId, sellerId)`가 null을 제외하고 userId 오름차순으로 정렬해 순서대로 `lockWallet()`을 미리 호출한다.

두 방식 모두 "여러 지갑을 다룰 땐 항상 작은 userId부터"라는 같은 불변식을 다른 형태로 구현한 것이다 — 회귀 테스트로 강제한다.

## `auto_bid_contracts` — 스키마만 있고 코드는 없는 예약 테이블

`(user_id, auction_id, max_price, bid_unit, finish_time)` 구조로 자동입찰(대리입찰) 기능을 위해 준비된 테이블이지만, 현재 이 테이블을 참조하는 엔티티/리포지토리/서비스/컨트롤러가 전혀 없다. `Bid`/`Auction`에도 이 테이블을 향한 FK나 필드가 없고, 입찰 실행 경로(`DbBidExecutor`/`RedisBidExecutor`) 어디에서도 읽지 않는다 — 유니크 제약과 인덱스까지 갖춘 스키마는 완결돼 있지만, 그걸 태우는 쿼리만 아직 코드에 없는 상태다.

## `timeline_events` — Redis Stream 프로젝션의 durable 로그

`redis` 프로필에서 입찰/지갑/주문 수락과 경매 마감/ENDING 전환은 먼저 Redis Lua 스크립트에서 원자적으로 처리되고, 같은 스크립트가 그 이벤트를 전역 Redis Stream(`event:timeline`)에 `XADD`한다. HTTP 응답은 이 Lua 호출(Redis 상태 반영 + XADD) 성공 시점에 반환된다 — **Redis가 실시간 소스**이고, MySQL은 단일 컨슈머(`auction-timeline-persistence` 컨슈머 그룹, Redis 리더 락으로 인스턴스 1개만 소비)가 순서대로 반영하는 비동기 프로젝션 대상이다.

`timeline_events`는 이 컨슈머의 inbox/outbox 성격 durability 테이블이다 — 스트림 엔트리를 별도 `REQUIRES_NEW` 트랜잭션으로 먼저 `PENDING` 기록한 뒤, 실제 도메인 테이블(auctions/bids/wallet_holds/orders) 반영 트랜잭션을 실행하고, 성공하면 `PROCESSED`, 실패하면 `ERROR`+`failure_message`로 갱신한다. `attempt_count`/`last_attempt_at`은 재시도마다 갱신되고, 운영자가 `ERROR` row를 `PENDING`으로 되돌려(`requeueForProjection`) 재처리를 트리거할 수 있다. `stream_id` UNIQUE 제약이 Redis의 at-least-once 재전달로 인한 중복 삽입을 막고, `auctions.last_bid_event_version`이 그보다 한 단계 더(오래된/역전된 이벤트에 대한) 방어선이다.

**재시도 정책은 아직 완전히 확정되지 않았다**: 현재는 실패를 `ERROR`로 기록하고 ACK하지 않아 Redis PEL에 남겨 유휴 시간이 지나면 다시 `claim`해 재수확하는 방식("일괄 자동 재시도")이고, 재시도 횟수 상한은 없다 — 일시적 실패와 영구적 실패를 구분해 재시도 횟수를 제한하는 방식으로의 전환은 열린 논의로 남아있다.

## 멱등성 — `bids`/`auctions`의 idempotency key

클라이언트 요청(입찰, 경매 생성)이 네트워크 타임아웃 등으로 재시도될 때 서버에 두 번 반영되는 걸 막는다. 두 흐름 모두 같은 패턴을 쓴다.

1. 클라이언트가 `Idempotency-Key` 헤더를 보낸다(`IdempotencyKeys.validate()`가 공백/64자 초과를 거절).
2. 서버가 요청의 의미 있는 필드(입찰: `price`, 경매 생성: 생성 페이로드)로 `IdempotencyKeys.sha256(...)` 해시를 만든다 — 같은 키가 다른 내용으로 재사용되면(클라이언트 버그/재전송 오용) 정상 재시도와 구분해 충돌로 처리한다.
3. 저장 전, 자연스러운 스코프로 기존 row를 조회한다 — 입찰은 `(bidderId, auctionId, idempotencyKey)`, 경매 생성은 `(sellerId, createIdempotencyKey)`.
4. 있고 해시가 일치하면 이전 응답을 그대로 반환(부작용 없이 재생), 해시가 다르면 충돌로 거절, 없으면 정상 진행 후 키/해시를 저장한다.
5. `UNIQUE (user_id, auction_id, idempotency_key)`(`bids`)/`UNIQUE (user_id, idempotency_key)`(`auctions`)는 애플리케이션 레벨의 "조회 후 삽입"이 동시 요청 레이스로 뚫렸을 때의 최종 방어선이다 — 이 경우 `DataIntegrityViolationException`으로 드러나고 애플리케이션이 처리한다.

`idempotency_key`가 nullable이라 MySQL 유니크 인덱스는 `NULL`끼리는 서로 다른 값으로 취급한다 — 키 없이 저장된 행(시드 데이터 등)은 제약에 걸리지 않는다. 멱등 재생 체크(`(bidderId, auctionId, idempotencyKey)`/`(sellerId, createIdempotencyKey)` 조회)는 이 유니크 인덱스 하나로 단일 row 조회가 끝난다.

**단일 컬럼 인덱스가 항상 쓰이는 건 아니다**: `idx_auctions_user_id`는 `user_id`로 시작하는 유니크 인덱스(`uk_auctions_user_idempotency`)와 선두 컬럼이 겹치는데, "내 경매 목록"처럼 `user_id`만으로 조회하면 옵티마이저가 단일 컬럼 인덱스 대신 그 유니크 인덱스를 고르는 경우가 있다 — `idx_bids_user_id`는 같은 상황에서도 그대로 선택된다. 통계/카디널리티에 따라 갈릴 수 있다는 뜻이라, "인덱스가 있으니 반드시 그 인덱스로 탄다"고 단정할 수 없다.

## 인덱스 (요약, 상세는 [8.8](8.8-Index-설계.md))

- `idx_auctions_status_close_time (status, close_time)` — 마감 스케줄러의 due-auction 스캔 및 다음 타이머 대상 조회.
- `idx_auctions_status_open_time_id`/`idx_auctions_status_bid_count_id`/`idx_auctions_status_current_price` — 상태 필터 + 각각 최신순/인기순/가격순 목록 조회.
- `idx_bids_auction_status (auction_id, status)` — "이 경매의 현재 LEADING 입찰 조회"(트랜잭션 락 안에서 실행되는 고빈도 쿼리).
- `idx_bids_auction_created (auction_id, created_at DESC, id DESC)` — 경매별 입찰 타임라인/페이지네이션.
- `idx_timeline_events_projection_status` — 프로젝션 컨슈머의 `PENDING`/`ERROR` 재처리 스캔.

> 이 문서는 claude의 도움을 받아 작성되었습니다.
