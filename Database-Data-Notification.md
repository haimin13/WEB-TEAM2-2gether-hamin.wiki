# 8.7 Notification

`notification` 테이블 하나로 알림 저장/조회/dedup을 전부 처리한다.

## 스키마

```sql
CREATE TABLE notification (
    id         BIGINT       NOT NULL AUTO_INCREMENT,
    user_id    INT          NOT NULL,
    auction_id INT          NOT NULL,
    type       VARCHAR(32)  NOT NULL,
    bid_id     BIGINT       NOT NULL DEFAULT 0,
    message    VARCHAR(300) NOT NULL,
    is_read    BOOLEAN      NOT NULL DEFAULT FALSE,
    created_at TIMESTAMP(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    CONSTRAINT pk_notification PRIMARY KEY (id),
    CONSTRAINT fk_notification_user FOREIGN KEY (user_id) REFERENCES users (id),
    CONSTRAINT uk_notification_user_auction_type_bid UNIQUE (user_id, auction_id, type, bid_id),

    INDEX idx_notification_user_id (user_id),
    INDEX idx_notification_user_id_is_read (user_id, is_read),
    INDEX idx_notification_bid_id (bid_id)
);
```

`id`는 `BIGINT`다 — 이벤트 하나가 여러 유저에게 fan-out되는 고빈도 쓰기 테이블이라 [8.1](Database-Data-MySQL-Schema)의 ID 타입 정책을 따른다.

```java
public enum NotificationType {
    AUCTION_OPENED, OUTBID, AUCTION_WON, AUCTION_UNSOLD, ORDER_COMPLETED, ORDER_CANCELLED
}
```

## `bid_id` sentinel — dedup 제약을 하나로 통합하기까지의 과정

알림은 종류에 따라 dedup 기준이 다르다 — `AUCTION_OPENED`/`AUCTION_WON`/`AUCTION_UNSOLD`/`ORDER_*`는 "경매당 유저당 1회성"이고, `OUTBID`는 "그 상회 입찰(bid) 1건당 1회성"(같은 유저가 같은 경매에서 여러 번 outbid될 수 있음)이라 기준 자체가 다르다.

**1차 시도(초기 구현)**: `OUTBID`만 제외하고 `(user_id, auction_id, type)` 유니크 제약을 걸려 했으나, MySQL에서 "특정 타입만 제외"하는 조건부 유니크 제약을 걸려면 생성 컬럼(`CASE WHEN type='OUTBID' THEN NULL ELSE type END`) 같은 우회가 필요했다. 이 스키마 트릭을 감수할 가치가 없다고 판단해 한때는 유니크 제약 자체를 없애고 "존재 체크 → insert"(레이스 시 드문 중복 허용)로 갔었다.

**최종 형태(현재 스키마)**: `bid_id BIGINT DEFAULT 0`(bid와 무관한 타입엔 `Notification.NO_BID`(0) sentinel을 저장) 컬럼을 추가해 `(user_id, auction_id, type, bid_id)` 하나의 유니크 제약으로 두 dedup 요구사항을 동시에 만족시켰다.

- MySQL의 `UNIQUE` 인덱스는 `NULL`끼리만 서로 다른 값으로 취급하고, `0`은 일반 값과 동일하게 취급한다 — 그래서 `NULL` 대신 `0`을 sentinel로 쓴다.
- 1회성 타입: `(user_id, auction_id, type, 0)`으로 경매당 유저당 1회 dedup.
- `OUTBID`: `(user_id, auction_id, type, bid_id)`로 그 bid에 대해서만 dedup(같은 유저가 다른 bid로 다시 outbid되면 별도 행 허용).

dedup 존재 체크(`WHERE user_id=? AND auction_id=? AND type=? AND bid_id=?`)는 이 유니크 인덱스 하나로 단일 row 조회가 끝난다. 다만 `idx_notification_user_id`는 실제로는 잘 안 쓰인다 — 단순 "유저별 알림 목록"(`WHERE user_id = ? ORDER BY id DESC`)조차 같은 선두 컬럼을 가진 유니크 인덱스 쪽이 선택되고, 그 경우 정렬은 인덱스로 못 끝내 `filesort`가 붙는다. `idx_notification_user_id_is_read`가 대부분의 실사용 조회를 커버하는 지금 구조에서, 이 단일 컬럼 인덱스가 실제로 필요한 곳이 있는지는 다시 점검해볼 만하다.

```java
public static Notification of(Integer userId, Integer auctionId, NotificationType type, String message) {
    return new Notification(userId, auctionId, type, NO_BID, message); // bid_id = 0
}
public static Notification ofBid(Integer userId, Integer auctionId, NotificationType type, Long bidId, String message) {
    return new Notification(userId, auctionId, type, bidId, message);
}
```

## Fan-out 저장 — `INSERT IGNORE` + 청크, 재조회 없음

경매 오픈처럼 수신자가 여러 명이고 메시지가 동일한 경로는 `NotificationService.saveAllIgnoringDuplicates(userIds, auctionId, type, message)`가, 경매 종료/주문처럼 수신자별 메시지가 다른 경로는 `insertAllIgnoringDuplicates(List<NotificationInsertRow>)`가 담당한다. 둘 다 배치 INSERT를 직접 만든다.

```java
String sql = "INSERT IGNORE INTO notification (user_id, auction_id, type, bid_id, message) VALUES " + placeholders;
```

- `INSERT IGNORE`로 유니크 제약 위반 행(복구 배치나 다른 경로가 이미 저장해둔 경우)을 조용히 건너뛴다.
- SSE push는 저장된 행을 다시 SELECT해서 확인하지 않는다 — push/읽음 처리(`markAsRead`)가 DB PK(`id`) 없이 `(userId, type, auctionId/bidId)` 복합키만으로 동작하도록 설계했기 때문에(#505), 호출부가 push payload를 직접 조립해서 보낸다.
- 유저 1명당 플레이스홀더 5개를 쓰므로, MySQL 프리페어드 스테이트먼트 한도(65,535개)에 걸리지 않도록 `FAN_OUT_CHUNK_SIZE`(10,000) 단위로 나눠 실행한다. **청크는 이 INSERT 문에만 적용되고, 읽기 경로(찜 유저 조회 등)는 청크하지 않는다** — 쓰기(placeholder 밀집) 구간만 좁게 청크하고 나머지는 넉넉하게 유지하는 편이 성능/복잡도 균형이 낫다는 판단.

## 복구 배치 — 라이브 이벤트 유실에 대한 백스톱

`NotificationEventListener`(라이브 경로)는 `@Async @TransactionalEventListener(AFTER_COMMIT)`으로 동작한다 — 비동기 처리 중 예외가 나거나, 커밋 직후~비동기 실행 사이에 앱이 죽으면 알림이 그냥 유실되고 재시도가 없다. `notification.recovery` 패키지의 `NotificationReconciliationService`(이슈 #189)가 이 갭을 주기적으로 다시 스캔해 메꾸는 백스톱 역할을 한다 — **라이브 경로를 대체하지 않고, 항상 "이미 보냈으면 스킵, 안 보냈으면 지금이라도 보낸다"는 방식으로만 동작**한다.

| 복구 메서드 | 대상 | 조회 범위 |
|---|---|---|
| `recoverAuctionOpenedNotifications(windowStart)` | 최근 오픈된 경매의 찜 유저 | `status IN (OPEN, ENDING) AND open_time >= windowStart` |
| `recoverAuctionClosedNotifications(windowStart)` | 최근 종료된 경매의 낙찰자/판매자 | `status IN (ENDED, FAILED) AND close_time >= windowStart` |
| `recoverEndingOutbidNotifications(windowStart)` | 마감 임박(`ENDING`) 경매의 최신 상회 입찰 | `auctions.status = 'ENDING'` |
| `recoverOpenOutbidNotifications(windowStart)` | 진행 중(`OPEN`) 경매의 최신 상회 입찰 | `bids.status = 'LEADING'` |

상회 입찰 복구는 원래 하나의 메서드였다가 마감 임박 여부로 나뉘었다 — `ENDING` 경매는 입찰 기회가 곧 사라지므로 긴급 스케줄러가, `OPEN` 경매는 비긴급 스케줄러가 각각 담당한다. 둘 다 최근 종료돼 `LEADING`→`WON`으로 넘어간 경매까지 함께 훑는 공용 헬퍼를 거친다.

스케줄러는 "알림 타입"이 아니라 "긴급도"(입찰 기회를 놓칠 수 있는지) 기준으로 나뉜다.

| 스케줄러 | 대상 | 주기 | 조회 윈도우 | `@SchedulerLock` |
|---|---|---|---|---|
| `UrgentNotificationRecoveryScheduler` | 마감 임박 경매의 상회 입찰 | 90초 | 최근 10분 | `notification-recovery-urgent`(lockAtLeastFor 10초/lockAtMostFor 2분) |
| `NonUrgentNotificationRecoveryScheduler` | 경매 생성 + 진행 중 경매 상회 입찰(15분) + 경매 종료(20분) | 5분 | 15분/20분(대상별 상이) | `notification-recovery-non-urgent`(lockAtLeastFor 10초/lockAtMostFor 10분) |

두 스케줄러 모두 ShedLock으로 다중 인스턴스에서 중복 실행되지 않는다.

## 인덱스

- `idx_notification_user_id_is_read (user_id, is_read)` — 안읽음 카운트/목록 조회. 역순으로 읽기만 해서 `ORDER BY id DESC`까지 별도 정렬 없이 처리된다.
- `idx_notification_bid_id (bid_id)` — `bid_id`는 `OUTBID`일 때만 실질적으로 유니크에 가까운 값이라, 복구 배치가 `bid_id IN (...)`으로 존재 여부를 배치 조회할 때 이 인덱스(커버링)만으로 충분히 seek된다.
- `notification(user_id, auction_id, type)` 복합 인덱스는 별도로 만들지 않았다 — `idx_notification_user_id`로 좁힌 뒤 나머지를 거르는 비용이, 유저 한 명당 알림이 수천 건씩 쌓이기 전까진 무시할 수준이라고 판단했다.
- `bids(status)` 인덱스(`idx_bids_status`)는 이 복구 배치(`recoverOutbidNotifications`의 `findAuctionIdsByStatus(LEADING)`) 때문에 추가됐다 — 기존엔 `bids.status`에 인덱스가 전혀 없어 `WHERE status='LEADING'`이 계속 커지는 `bids` 테이블 전체를 스캔해야 했다. 알림 배치 전용이 아니라 입찰 처리의 "현재 최고 입찰 조회" 라이브 쿼리도 같은 갭을 안고 있었다.

> 이 문서는 claude의 도움을 받아 작성되었습니다.
