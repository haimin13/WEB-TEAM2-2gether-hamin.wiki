# 8.9 Redis ↔ MySQL 정합성

`redis` 프로필에서 Redis가 입찰 승인의 소스, MySQL은 비동기 프로젝션 대상이 되는 구조를 다룬다.

## 왜 이렇게 나눴는가 — 팀 결정 배경

Redis 도입 목적은 세 가지였다: ① 다중 인스턴스 SSE 이벤트 전파(Pub/Sub, [4.1](4.1-SSE-도입-이유.md)), ② 입찰 DB Write 병목 개선, ③ 세션/티켓 저장소 통합. 입찰 병목에 대해 "기존 DB 트랜잭션 중심(락→가격검증→지갑검증→INSERT→UPDATE→COMMIT)" 구조 대신, Redis Hash에 경매 최신 상태만 두고 성공한 입찰만 Redis Stream에 남기는 구조로 결론냈다.

**왜 Lua인가**: Hash 갱신과 `XADD` 사이에 실패가 끼면 "Redis 상태는 바뀌었는데 DB에 반영할 이벤트가 사라지는" 상황이 생긴다. 이 둘을 반드시 하나의 원자적 Lua 실행으로 묶는 게 핵심 결정이었다. 소유자 확인 없는 `DEL` 기반 단순 분산 락은 TTL 만료 후 다른 서버가 획득한 락을 이전 서버가 지우는 레이스가 있어 기각했고, "Redis 장애 시 DB 로직으로 폴백"도 다중 인스턴스에서 DB 락/SSE 전파를 다시 풀어야 해 복잡도가 과하다고 판단해 채택하지 않았다 — 대신 기존 DB-락 기반 입찰 코드를 삭제하지 않고 `!redis`/`redis` 프로필로 병존시켜 성능 비교 용도로 남겼다.

## 전체 흐름

```text
Client → Redis Lua(bid-accept.lua 등): 상태검증 + HSET 상태전이 + XADD event:timeline (하나의 원자 실행)
       → HTTP 200 (이 시점에 이미 Redis에서 승인 완료)
                                   [비동기]
event:timeline → auction-timeline-persistence 컨슈머 그룹(리더 락 보유 인스턴스 1개, COUNT 1)
               → timeline_events에 PENDING 기록 → ACK + XDEL (Redis Stream은 여기서 끝)
               → 별도 루프가 가장 오래된 PENDING 행을 순서대로 실제 도메인 테이블에 반영
               → PROCESSED 또는 ERROR
```

핵심 Lua 스크립트(`backend/src/main/resources/lua/`): `bid-accept.lua`(입찰 hold/release + 상태전이 + XADD), `auction-close-request.lua`(경매 마감), `auction-ending-transition.lua`(ENDING 전환, [8.3](8.3-Auction-Bid.md) 참고), `wallet-transition.lua`(충전/환불/정산), `order-wallet-transition.lua`(주문 유발 지갑 명령), `auction-create.lua`, `auction-state-seed.lua`/`wallet-bootstrap.lua`(콜드 시드용 조건부 쓰기).

**단일 큐·단일 컨슈머**(이슈 #383): 모든 경매/지갑 이벤트는 하나의 Stream(`event:timeline`)에만 쓰고, 전역에서 활성화된 컨슈머 하나가 Stream ID 순서대로 한 건씩 처리한다. Sharding/병렬 컨슈머는 의도적으로 배제했다 — projection 순서를 단순하게 유지하기 위해서다.

**Redis Stream은 장기 replay 원본이 아니다**: 컨슈머는 Stream을 읽자마자 `timeline_events`에 PENDING으로 저장한 뒤 곧바로 ACK+`XDEL`한다. 즉 Stream은 "MySQL inbox로 안전하게 넘기기 위한 단기 전달 버퍼"일 뿐이고, 실제 재처리는 별도 루프가 `timeline_events`의 PENDING 행을 대상으로 한다. 실패는 일시적 오류(`TransientDataAccessException` 계열, 최대 3회 재시도 1s/2s/4s)와 그 외로 나뉘고, 재시도로도 안 되거나 영구 오류면 `ERROR`로 마킹한다. **`ERROR` 상태가 남아있는 동안은 이후 PENDING 행 전체의 projection을 멈춘다**(head-of-line blocking으로 순서를 지키기 위한 의도된 설계).

> 설계 문서 일부는 "ACK 후 XDEL하지 않는다"는 이전 정책을 여전히 서술하고 있어 실제 코드와 어긋난다 — 저장소 안에 신구 정책 설명이 혼재한다는 점을 팀도 인지하고 있다. 이 문서는 실제 코드(ACK+XDEL 즉시 수행) 기준으로 작성했다.

## 콜드 시드 — MySQL → Redis 역방향 복원

기동 시 또는 Redis flush 후 Redis 상태를 MySQL로부터 되채운다. 마감 임박/최근 활성 경매만 기동 시 warm-up하고, 그 외는 요청 시 on-demand로 초기화한다. Redis key가 이미 있으면 MySQL 값으로 덮어쓰지 않는다(`HSETNX` 기반 조건부 Lua). **가장 중요한 안전장치**: Stream 최신 이벤트가 MySQL에서 `PROCESSED`이고 `PENDING`/`ERROR` inbox가 없을 때만 MySQL을 seed 원본으로 쓴다 — 이 조건이 깨지면 `STATE_RECOVERY_REQUIRED`를 반환하고 지연된 MySQL 값으로 Redis의 이미 승인된 최신 상태를 되돌리지 않는다.

**N+1 문제와 해결**: 원래는 경매 1건 cold miss마다 6개 쿼리(경매/낙찰후보 bid/카드 스냅샷/이미지/최신 입찰자별 조회/최근 5건 조회)가 개별 실행됐고, 지갑도 유저 1명당 `isCaughtUp()` 확인에 3쿼리 + 홀드 조회 2쿼리가 붙어 유저 N명 동시 cold면 `5N`개 쿼리가 발생했다. `RedisAuctionSeedBatchCoordinator`/`RedisWalletSeedBatchCoordinator`가 single-flight 뒤에 얹혀, 짧은 시간창(기본 5ms) 동안 서로 다른 ID 요청을 모아 배치 쿼리 1회로 묶고 각 대기자에게 `CompletableFuture`로 응답한다(배치 크기 기본 200 도달 시 조기 flush — Kafka `linger.ms`/`batch.size`와 동일한 패턴). 지갑의 `isCaughtUp()`도 전역 고정 키 + TTL 500ms 캐시로 묶어 `5N → 2N → O(배치 수)`로 줄였다. 부수 효과로, 경매 warm-up과 지갑 warm-up이 원래 독립적으로 서로 다른 후보를 골라 "경매는 warm-up됐는데 그 낙찰후보 지갑은 안 됨" 정렬 불일치가 있었는데, 경매 시딩 결과가 낙찰후보 userId 목록을 반환해 지갑 warm-up 호출부로 그대로 넘기는 방식으로 통합했다.

## 멱등 반영 — `event_id`/`stream_id`는 check-unique-then-insert

`WalletProjectionService.project()`는 `INSERT ... ON DUPLICATE KEY`가 아니라 명시적 `existsByEventId(...)` 체크 후 삽입하는 패턴이다.

```java
if (event.transactionType() != null && !pointRecordRepository.existsByEventId(event.eventId())) {
    pointRecordRepository.save(PointRecord.projected(..., event.eventId()));
}
if (event.holdStatus() != null && !walletHoldRepository.existsByEventId(event.eventId())) {
    walletHoldRepository.findTopByWalletIdAndAuctionIdOrderByIdDesc(...)
        .ifPresentOrElse(hold -> hold.applyProjection(..., event.eventId()), () -> walletHoldRepository.save(...));
}
walletRepository.updateProjectionIfNewer(event.userId(), balance, event.walletVersion());
```

`WalletHold.applyProjection()`의 버전 가드(`if (version <= projectionVersion) return;`)가 여기 겹쳐 있어, 이미 최신 버전이 반영된 뒤 옛 버전 이벤트가 재생돼도 상태를 되돌리지 않는다. `wallets.projection_version` 갱신도 네이티브 쿼리 `WHERE projection_version < :version`으로 원자적 conditional update를 쓴다.

경매 쪽(`AuctionBidStreamPersistenceService`)은 좀 더 엄격하다.

```java
if (event.auctionVersion() <= auction.getLastBidEventVersion()) return null; // 이미 반영됨 → 무시(멱등)
if (!auction.isNextBidEventVersion(event.auctionVersion()))                  // 하나 건너뜀 → 예외
    throw new BidStreamVersionGapException(...);
```

`isNextBidEventVersion(v)`는 `v == last + 1`만 허용한다 — 순서가 어긋나면 조용히 넘어가지 않고 명시적으로 실패시킨다. `timeline_events.stream_id UNIQUE`도 `recordPending()`에서 `findByStreamId(...).orElseGet(() -> ...save(...))`로 같은 Stream 이벤트가 재전달돼도 inbox 행이 중복 생성되지 않게 한다.

## 트랜잭션 경계 — "커넥션을 쥔 채 기다리지 않는다"

부하 테스트(경매목록:입찰내역:입찰참여 = 4:4:2, 50→400 QPS)에서 HikariCP 30개 커넥션이 모두 점유된 채 30초간 응답이 없는 문제가 재현됐다(#501). 원인은 `AuctionQueryService.getBidContext()`가 클래스 레벨 `@Transactional(readOnly=true)`로 시작해 JDBC 커넥션을 쥔 채, 콜드 시드 배치의 `future.join()`을 기다리는 구조였다 — 정작 그 배치를 완료해야 할 스레드는 커넥션을 요청 스레드에 선점당해 얻지 못하는 교착 직전 상태였다. `AuctionQueryService`에서 트랜잭션을 완전히 제거해 순수 Redis 라우팅만 담당하게 하고, DB fallback(`DbAuctionQueryService`)과 콜드 시드 DB 조회(`AuctionSeedDataLoader`)를 각각 자체 트랜잭션으로 분리했다 — **"`future.join()`을 호출하는 스레드는 활성 DB 트랜잭션을 들고 있으면 안 된다"**는 불변식으로 정리했다.

## 장애 시나리오와 정책

| 시나리오 | 정책 |
|---|---|
| Lua/XADD 자체 실패 | 상태변경·Stream 둘 다 미적용, HTTP 실패 응답. replay 대상 자체가 없음 |
| 컨슈머가 Stream을 읽기 전에 죽음 | 이벤트는 Stream에 남고 새 리더가 이어받음 |
| inbox 기록 실패(DB 커넥션 단절 등) | ACK하지 않아 PEL 재전달로 자동 재시도 |
| projection 트랜잭션 실패(락 타임아웃/제약 위반/계약 오류) | 현재는 `ERROR` 기록 후 PEL에 남기는 "일괄 자동 재시도" 정책 — 일시 장애와 영구 오류를 구분해 재시도를 제한하는 정책으로의 전환은 아직 팀 결정 대기 |
| 컨슈머가 ACK 직전 중단 | `stream_id`/`event_id` UNIQUE가 중복 삽입을 막고, projection이 멱등적으로 재종료됨 |
| 리더 락 보유 인스턴스 비정상 종료 | 최대 lease 5분, heartbeat로 연장, TTL 만료 후 새 인스턴스가 획득. 강제 kill 시 운영자가 lock key를 수동 삭제할 수 있으나, 소유자가 살아있는데 지우면 컨슈머가 둘이 될 위험이 있어 무조건 삭제는 금지 |

**관리자 복구 도구**(`/api/admin/auction-stream/recovery`, ADMIN 전용): `GET /status`(PENDING/ERROR 건수, 가장 이른 실패 Stream ID/사유), `GET /events`/`GET /processed-events`(inbox 행 조회), `POST /replay`(첫 `ERROR`를 `PENDING`으로 되돌림 — Redis Stream을 다시 읽지 않고 DB inbox ID 순서로 재투영).

**관측 지표**: Stream length, consumer group lag, PEL 건수/가장 오래된 idle, inbox PENDING/ERROR 건수, Redis `used_memory`/AOF 크기. 이 지표들의 Micrometer 노출과 backlog 임계치 기반 승인 제한(backpressure)은 아직 구현되지 않았다.

## 버전 컬럼 요약 — 유실/역전 감지

| 컬럼 | 위치 | 갱신 규칙 |
|---|---|---|
| `auctions.last_bid_event_version` | 경매 단위 | `eventVersion <= last`면 스킵, `== last+1`만 허용, 그 외(gap)는 예외로 실패 |
| `wallets.projection_version` | 지갑 단위 | `WHERE projection_version < :version` 조건부 UPDATE — 낮은 버전 재생 이벤트는 무시 |
| `wallet_holds.projection_version` | 지갑의 경매별 홀드 단위 | `version <= projectionVersion`이면 반영 안 함 |
| `timeline_events.projection_status` | 이벤트 단위 | `PENDING`(수신, 미투영)/`PROCESSED`(완료)/`ERROR`(실패) — 이벤트 단위 상태 기계 |

이 값들은 replay를 무조건 안전하게 만드는 만능 장치가 아니라, "이벤트 계약과 순서가 정상"이라는 전제 위에서 동작한다. 역할은 세 가지다 — **탐지**(순서 역전을 조용히 넘기지 않고 즉시 실패시킴), **catch-up 확인**(replay 완료 검증 시 MySQL 버전과 Redis 버전의 일치 여부 확인), **콜드 시드 안전장치**(`RedisProjectionCatchUpVerifier.isCaughtUp()`이 참일 때만 MySQL 기반 seed를 허용).

> 이 문서는 claude의 도움을 받아 작성되었습니다.
