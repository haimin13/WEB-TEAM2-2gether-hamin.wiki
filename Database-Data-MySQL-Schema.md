# 8.1 MySQL Schema

`backend/src/main/resources/schema.sql` 기준. MySQL 8, `utf8mb4`/`utf8mb4_0900_ai_ci` 고정, 전 테이블 `InnoDB`
<img alt="schema" src="https://github.com/user-attachments/assets/feaa7e80-16a9-47b3-9c75-b96b57c60727" />


## 전체 테이블 목록

| 도메인 | 테이블 |
|---|---|
| 인프라 | `shedlock`(분산 스케줄러 락) |
| 계정 | `users`, `authentication`(refresh token), `addresses` |
| 카드/시세 | `card_sets`, `card_metadata`, `psa_certification_fixtures`, `item_statistics`, `item_daily_statistics`, `market_daily_statistics` |
| 경매/입찰 | `auctions`, `images`, `bids`, `auto_bid_contracts`, `timeline_events`(Redis Stream 프로젝션 로그) |
| 지갑 | `wallets`, `wallet_holds`, `point_records` |
| 위시리스트 | `wishlists` |
| 알림 | `notification` |
| 주문 | `orders` |

도메인별 상세는 [8.2 주요 도메인 모델](Database-Data-주요-도메인-모델) 이하 각 절 참고.

## ID 타입 정책 — `notes/erd-review.md`에서 확정된 규칙

| 타입 | 대상 | 이유 |
|---|---|---|
| `BIGINT` | `bids`, `notification`, `point_records`, `wallet_holds`, `timeline_events`, `item_daily_statistics` | 고빈도로 계속 쌓이는 로그/이벤트성 테이블 — 유저당 반복 발생(입찰), 이벤트당 여러 건(알림 fan-out), 잔액 변동마다(포인트 이력), 입찰마다 생성/해제(홀드) |
| `INT` | 나머지 전부(`users`/`auctions`/`card_metadata`/`orders`/`wallets` 등) | 엔티티·레퍼런스성 테이블 — INT 최댓값(약 21억)으로 이 프로젝트 규모에 충분 |

Unsigned 타입은 쓰지 않는다 — JPA/Hibernate가 Java `int`/`long`(항상 signed)에 매핑하는 게 기본이라 unsigned를 쓰려면 커스텀 컨버터가 필요한데, 이 규모에서 얻는 이득이 없다고 판단했다.

## 시각/문자열 컬럼 공통 규칙

- 시각은 전부 `TIMESTAMP(마이크로초 정밀도)` — `created_at TIMESTAMP(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)` 패턴을 대부분의 테이블이 따른다. 애플리케이션 코드의 엔티티 필드 타입은 전부 `Instant`로 통일돼 있다 — 서버 전체에서 `LocalDateTime`과 `Instant`가 혼용되면 실행 환경(로컬/운영/CI)에 따라 결과가 달라질 수 있어서다. 스키마 자체는 이미 `TIMESTAMP(6)`였기 때문에 컬럼 변경 없이 엔티티 필드 타입만 바꿨다(Hibernate가 `@CreationTimestamp`+`Instant`를 네이티브로 지원). `backend/src` 전체에서 실제 타입으로 쓰이는 `LocalDateTime`은 이제 없다 — 유일한 예외는 raw JDBC 경계(`AuctionSseTestAuctionReader`)로, `ResultSet`에서 `LocalDateTime`으로 읽자마자 그 자리에서 `Instant`로 변환한다(MySQL Connector/J가 `getObject(column, Instant.class)`를 지원하지 않기 때문).
- 고정 길이 해시/토큰 값(비밀번호 해시, salt, refresh token, idempotency key 해시)은 `CHAR`+`ascii`/`ascii_bin`으로 선언한다 — PBKDF2 해시 결과가 고정 길이라 `VARCHAR`보다 정확히 맞는 케이스다. 가변 길이 텍스트(주소, 메시지 등)만 `VARCHAR`를 쓴다.
- 참/거짓 컬럼은 전부 `BOOLEAN`(`is_default`, `is_hyped`, `is_read`, `psa_verified`).

## 멱등성(idempotency) 컬럼 패턴

`auctions`/`bids`에 `idempotency_key VARCHAR(64)`(ascii/ascii_bin) + `idempotency_request_hash CHAR(64)`가 반복되는 패턴으로 들어가 있고, 각각 유니크 제약(`uk_auctions_user_idempotency (user_id, idempotency_key)`, `uk_bids_user_auction_idempotency (user_id, auction_id, idempotency_key)`)으로 묶여 있다 — 네트워크 재시도로 같은 요청이 중복 도착해도 같은 키면 같은 결과를 반환하고, DB에는 한 번만 반영되게 하는 장치다. 상세는 [8.3 Auction/Bid](Database-Data-Auction-Bid) 참고.

## Redis 프로젝션 연동 컬럼 패턴

Redis를 소스로 두고 MySQL을 프로젝션 대상으로 쓰는 테이블들은 공통적으로 버전/이벤트ID 컬럼을 갖는다.

| 테이블 | 컬럼 | 역할 |
|---|---|---|
| `auctions` | `last_bid_event_version BIGINT` | 이 경매에 반영된 마지막 입찰 이벤트 버전 |
| `wallets` | `projection_version BIGINT` | 지갑 상태 프로젝션 버전 |
| `wallet_holds` | `projection_version BIGINT`, `event_id BINARY(16) UNIQUE` | 홀드 상태 프로젝션 버전 + 이벤트 재생 시 중복 반영 방지 |
| `point_records` | `event_id BINARY(16) UNIQUE` | 포인트 변동 이벤트 재생 시 중복 반영 방지 |
| `timeline_events` | `stream_id VARCHAR(64) UNIQUE`, `projection_status`, `attempt_count`, `last_attempt_at` | Redis Stream → MySQL 프로젝션 자체의 처리 로그(재시도/실패 추적) |

상세 흐름은 [8.9 Redis ↔ MySQL 정합성](Database-Data-Redis-MySQL-정합성) 참고.

## 스케줄러 인프라 — `shedlock`

```sql
CREATE TABLE shedlock (
    name VARCHAR(64) NOT NULL,
    lock_until TIMESTAMP(3) NOT NULL,
    locked_at TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    locked_by VARCHAR(255) NOT NULL,
    CONSTRAINT pk_shedlock PRIMARY KEY (name)
);
```

ShedLock 라이브러리가 쓰는 표준 테이블이다. 여러 인스턴스에서 같은 `@Scheduled` 스케줄러(경매 마감, 통계 배치, 알림 복구 등)가 동시에 실행되지 않도록 DB 락으로 조율한다.

