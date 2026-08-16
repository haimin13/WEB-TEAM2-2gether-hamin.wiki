# 8.4 Wallet / Wallet Hold

`wallets`/`wallet_holds`/`point_records` 세 테이블로 잔액·홀드·이력을 분리해서 관리한다.

## 스키마

```sql
CREATE TABLE wallets (
    id INT NOT NULL AUTO_INCREMENT, user_id INT NOT NULL, point BIGINT NOT NULL,
    projection_version BIGINT NOT NULL DEFAULT 0,
    CONSTRAINT uk_wallets_user_id UNIQUE (user_id)
);

CREATE TABLE wallet_holds (
    id BIGINT NOT NULL AUTO_INCREMENT, wallet_id INT NOT NULL, auction_id INT NOT NULL,
    amount BIGINT NOT NULL, status VARCHAR(20) NOT NULL, projection_version BIGINT NOT NULL DEFAULT 0,
    event_id BINARY(16) NULL, created_at TIMESTAMP(6) ..., released_at TIMESTAMP(6) NULL,
    CONSTRAINT uk_wallet_holds_event_id UNIQUE (event_id),
    INDEX idx_wallet_holds_wallet_status (wallet_id, status)
);

CREATE TABLE point_records (
    id BIGINT NOT NULL AUTO_INCREMENT, wallet_id INT NOT NULL, auction_id INT NULL,
    amount BIGINT NOT NULL, balance BIGINT NOT NULL, transaction_type VARCHAR(32) NOT NULL,
    idempotency_key VARCHAR(64) NULL, event_id BINARY(16) NULL,
    CONSTRAINT uk_point_records_wallet_idempotency UNIQUE (wallet_id, idempotency_key),
    CONSTRAINT uk_point_records_event_id UNIQUE (event_id)
);
```

## 왜 세 테이블로 나눴는가 — `notes/erd-review.md`의 원안

유저는 동시에 여러 경매에 입찰 중일 수 있다. `wallets.point` 하나만으로는 "지금 몇 개의 입찰에 얼마씩 묶여있는지"를 개별 추적할 수 없어, 홀드 전용 테이블(`wallet_holds`)을 분리했다.

| 테이블 | 역할 | 성격 |
|---|---|---|
| `wallet_holds` | **지금 현재** 묶여있는 돈이 얼마인지 | 살아있는 상태(mutable) — 해제 시 상태만 바뀜, hard delete 금지(단편화 방지) |
| `point_records` | 잔액이 **왜/언제** 변했는지 감사 로그 | 불변(append-only) |

`가용 잔액 = wallets.point - SUM(wallet_holds WHERE status='HELD')`로 계산한다. 홀드/해제는 `wallets.point`를 건드리지 않고 `wallet_holds`의 상태 전이로만 남기고, 낙찰 시에만 실제로 `wallets.point`를 차감하면서 `point_records`에 한 줄을 남긴다 — 이게 홀드 방식이 "차감 후 환급" 방식보다 원장이 깨끗한 이유다.

## HoldStatus — HELD → RELEASED / CAPTURED, 한 번만 종료

```java
public enum HoldStatus { HELD, RELEASED, CAPTURED }
```

`WalletHold`는 `held()`로 생성되고, `release()`/`capture()`는 둘 다 `transitionTo()`를 거쳐 **HELD 상태에서만** 전이가 허용된다(`validateHeld()`, 위반 시 `InvalidWalletHoldStateException`) — 홀드 하나는 정확히 한 번만 종료될 수 있다.

| 시점 | 동작 | wallet_holds | wallets.point | point_records |
|---|---|---|---|---|
| 입찰(신규) | `hold()` | `HELD` row 생성 | 불변 | 없음 |
| 재입찰(같은 경매 상향) | `increaseTo(newAmount)` | 기존 `HELD` row의 `amount`만 증가(재하향 불가) | 불변 | 없음 |
| 상회 입찰당함 | `release()` | `HELD` → `RELEASED` | 불변 | 없음 |
| 낙찰 | `capture()` | `HELD` → `CAPTURED` | 실제 차감 | `AUCTION_CAPTURE`(음수) 기록 |

`PointTransactionType`: `CHARGE`, `REFUND`, `AUCTION_CAPTURE`, `ORDER_SETTLEMENT`, `ORDER_CANCEL_REFUND` — `CHARGE`/`ORDER_SETTLEMENT`/`ORDER_CANCEL_REFUND`는 양수, `REFUND`/`AUCTION_CAPTURE`는 음수로 저장한다.

지갑 락(`FOR UPDATE`)은 `uk_wallets_user_id`로 단일 row만 잡고, `sumHeldAmount()`(`WHERE wallet_id = ? AND status = 'HELD'`)는 `idx_wallet_holds_wallet_status` 복합 인덱스로 곧장 좁혀진다 — 아래 동시성 버그 수정 이후에도 이 조회 자체는 계속 인덱스로 처리된다. 지갑별 거래 이력 페이지네이션(`point_records`, `wallet_id` + `created_at` 정렬)도 `idx_point_records_wallet_created_at` 하나로 정렬까지 끝난다.

## 동시성 이슈 — 두 차례의 실전 버그와 수정

### 1) Hold 합계 오버런 (스냅샷 격리 문제)

부하 테스트에서 같은 지갑으로 5개 경매에 동시 입찰하면 `wallet_holds`의 HELD 합계(30,000)가 지갑 총 `point`(10,000)를 3배 초과하는 사고가 있었다. 원인: `WalletService.hold()`가 지갑 row는 `FOR UPDATE`로 정확히 잠그지만, 홀드 합계를 읽는 `sumHeldAmount()`는 잠금 없는 일반 SELECT였다 — MySQL InnoDB의 기본 REPEATABLE READ 격리수준에서, 트랜잭션의 **첫 SELECT**(입찰 멱등성 체크)가 이미 스냅샷을 고정시켜버려서, 그 뒤 지갑 row 락을 획득한 후에 실행되는 홀드 합계 조회도 그 오래된 스냅샷을 계속 읽는다. 그 결과 동시 요청 각각이 "기존 홀드 없음"으로 독립적으로 판단해 검증을 통과했다.

### 2) wallet_holds 락 제거 — 3개 이상 지갑 간 데드락

이후 프로덕션 부하 테스트에서 2시간 동안 36건의 `wallet_holds`/`wallets` 교차 데드락이 발생했다. 원인: 지갑 하나당 **락 자원이 두 개**(`wallets` row `FOR UPDATE` + `wallet_holds` 조회의 별도 `PESSIMISTIC_WRITE`/`FOR UPDATE`)였다. `DbBidExecutor`의 기존 락 순서 규칙(작은 `userId` 먼저 잠그기)은 지갑 2개 사이의 순환은 막지만, 지갑 3개 이상에 걸친 순환까지는 막지 못했고, 락 자원이 지갑당 2개라 이런 순환이 실제로 발생할 여지가 커졌다.

**해결**: `wallet_holds` 레벨의 락을 완전히 제거했다(`PESSIMISTIC_WRITE`/`sumHeldAmountForUpdate` 삭제, 락 없는 `sumHeldAmount()`만 사용). 안전한 이유는 두 가지다.

- `redis` 프로필이 꺼져 있을 때: 지갑 row 락(`lockWallet()`)이 이미 그 지갑의 모든 `wallet_holds`를 배타적으로 보호한다 — `WalletService.hold/release/capture`만이 그 데이터를 건드리는 유일한 경로이기 때문이다.
- `redis` 프로필이 켜져 있을 때: 입찰 수락 자체가 Lua(MySQL 홀드 호출 없음)에서 일어나고, 경매 종료/재생 경로는 전부 **단일 스레드** 스트림 컨슈머를 거치므로 애초에 보호할 동시성이 없다.

이 락은 과거에도 한 번 제거됐다가 데드락 재발로 되돌려진 이력이 있었지만, 그 재도입 시점은 지금의 단일 스레드 스트림 컨슈머 아키텍처(#387) 이전이었다는 점을 확인하고 다시 제거했다 — 롤백 트리거는 "스트림 컨슈머가 멀티 스레드로 바뀌는 시점"으로 명시해뒀다.

## Redis 프로젝션 연동 — `projection_version`/`event_id`

`redis` 프로필에서는 Redis(Lua)가 지갑 상태의 원본이고 MySQL은 프로젝션 대상이다. Redis의 모든 지갑 상태 전이는 `walletVersion`을 정확히 1씩 증가시키며 Redis Stream 이벤트로 발행되고, 단일 스레드 컨슈머가 이를 MySQL에 반영한다(`WalletProjectionService.project()`).

- **`projection_version`**(`wallets`/`wallet_holds`): 들어오는 갱신의 버전이 현재 저장된 버전보다 클 때만 적용한다(`if (version <= projectionVersion) return;`) — Redis Stream의 at-least-once 재전달로 이미 반영된 이벤트보다 오래된 이벤트가 나중에 도착해도 최신 프로젝션을 덮어쓰지 않는다. `redis` 프로필이 꺼져 있어도 `Wallet.advanceProjectionVersion()`은 계속 호출된다 — 서버 재시작을 거쳐도 SSE 스냅샷 버전이 단조 증가하도록 유지하기 위해서다.
- **`event_id`(`wallet_holds`/`point_records`, `BINARY(16)` UNIQUE)**: 스트림 재생(컨슈머 재시작, PEL 복구)으로 같은 이벤트가 두 번 도착해도 중복 반영되지 않도록 하는 멱등키다. `existsByEventId(...)` 체크가 1차 방어선이고, DB의 `UNIQUE` 제약이 애플리케이션 레벨 체크가 레이스로 실패했을 때의 최종 방어선이다.

## Cold Seed — MySQL → Redis 역방향 복원

서버 재시작이나 Redis 초기화로 지갑 키가 비어있을 때, MySQL의 `point`/`projection_version`과 `HELD` 상태 `wallet_holds` 합계로 Redis 값(`availableBalance`/`frozenBalance`/`walletVersion`)을 재구성한다. 동시 seeder가 이미 살아있는 Redis 키를 덮어쓰지 않도록 조건부(`HSETNX` 기반 Lua) 쓰기를 쓴다. MySQL 프로젝션이 아직 따라잡지 못한 상태(Stream inbox에 `PENDING`/`ERROR`가 남아있음)면 오래된 데이터로 seed하는 대신 `STATE_RECOVERY_REQUIRED`로 거절한다. 다수 유저가 동시에 cold miss를 내는 부하 상황(예: 부하테스트 시작 직후)을 대비해, `RedisWalletSeedBatchCoordinator`가 짧은 시간창(기본 5ms, 최대 배치 200)으로 여러 유저의 조회를 배치로 묶어 N+1 쿼리 폭주를 막는다.

> 이 문서는 claude의 도움을 받아 작성되었습니다.
