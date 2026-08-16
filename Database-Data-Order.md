# 8.5 Order

`orders` 테이블 하나로 낙찰 후 거래를 표현한다 — 배송/반품/수수료는 2단계로 미뤄진 범위 밖 기능이다.

## 스키마

```sql
CREATE TABLE orders (
    id INT NOT NULL AUTO_INCREMENT, auction_id INT NOT NULL, buyer_id INT NOT NULL, seller_id INT NOT NULL,
    card_name VARCHAR(200) NOT NULL, price BIGINT NOT NULL, status VARCHAR(32) NOT NULL,
    created_at TIMESTAMP(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    CONSTRAINT uk_orders_auction UNIQUE (auction_id),
    INDEX idx_orders_buyer_status (buyer_id, status),
    INDEX idx_orders_seller_status (seller_id, status)
);
```

`card_name`은 카드 스냅샷이다 — `auctions.item_id` → `card_metadata`로 조인해도 알 수 있는 정보지만, "주문 시점의 이름"을 얼려서 저장해 이후 카드 메타데이터가 바뀌어도 과거 거래 내역 표기가 흔들리지 않게 한다.

## 상태 — `PENDING_CONFIRM` → `COMPLETED` / `CANCELLED`

```java
public enum OrderStatus { PENDING_CONFIRM, COMPLETED, CANCELLED }
```

`Order.pendingConfirm(...)`으로 생성되며 항상 `PENDING_CONFIRM`에서 시작한다. `confirm()`/`cancel()` 둘 다 현재 상태가 `PENDING_CONFIRM`일 때만 허용되고(`requirePendingConfirm()`, 아니면 `InvalidOrderStatusException`), `COMPLETED`/`CANCELLED`는 종단 상태로 되돌아가지 않는다.

## 생성 — 경매 종료와 같은 트랜잭션

`OrderService.createFromAuctionClosed(auctionId, winnerId, sellerId, cardName, winningPrice)`는 `AuctionCommandService.closeLockedAuction()`의 낙찰 분기에서 **지갑 capture 직후, 같은 트랜잭션 안에서 직접 호출**된다. 원래는 `AuctionClosedEvent` + `@Async @TransactionalEventListener(AFTER_COMMIT)` 기반 이벤트 리스너 설계였으나, 코드 리뷰에서 비동기/이벤트 기반 생성의 유실 위험이 지적돼 동기 직접 호출로 바꿨다 — 주문 생성이 실패하면 지갑 capture를 포함한 마감 트랜잭션 전체가 롤백되고, 경매는 `OPEN`/`ENDING`에 남아 마감 스케줄러가 다시 시도한다. `orders.auction_id UNIQUE`가 재시도에 대한 멱등성을 보장한다(중복 삽입은 로그만 남기고 에러로 취급하지 않되, 그 유니크 위반이 아닌 다른 무결성 위반은 그대로 전파한다).

## 구매확정 / 취소 — Order 락 → Wallet 락, 항상 이 순서

`OrderService`의 상태 변경 메서드는 전부 Order row 하나를 잠그고(`findByIdForUpdate`) 그다음 Wallet row 하나를 잠그는 **고정된 순서**를 따른다.

| 동작 | 호출자 | Order 전이 | Wallet 반영 |
|---|---|---|---|
| 구매확정 | 구매자 | `confirm()` → `COMPLETED` | `walletService.settle(sellerId, auctionId, price)` — 판매자 정산(`ORDER_SETTLEMENT`) |
| 구매자 취소 | 구매자 | `cancel()` → `CANCELLED` | `walletService.cancelRefund(buyerId, auctionId, price)` — 구매자 환불(`ORDER_CANCEL_REFUND`) |
| 판매자 취소 | 판매자 | `cancel()` → `CANCELLED` | 동일(구매자 환불) |

두 취소 경로(`cancel`/`sellerCancel`)는 내부적으로 같은 private `cancel(Order, CancelledBy)`로 합쳐지고, `cancelledBy`를 실어 `OrderCancelledEvent`를 발행해 알림이 "누가 취소했는지"를 구분할 수 있게 한다. 상태 변경 메서드마다 Order 하나 → Wallet 하나만 잠그고 순서가 항상 고정이라, 입찰 도메인에서 나타난 "지갑 여러 개 간 락 순서" 데드락 클래스가 이 도메인에는 존재하지 않는다 — 같은 Order에 대한 구매확정/취소 경쟁은 Order row 락으로 직렬화되고, 진 쪽은 `InvalidOrderStatusException`을 받는다.

## 판매자 유찰 탭 — Order 없이 별도 조회

유찰(낙찰자 없음) 경매는 `createFromAuctionClosed`가 `winnerId == null`이면 즉시 리턴해 애초에 `orders` row를 만들지 않는다. 그래서 판매자가 "내 유찰 목록"을 볼 방법이 없었는데, `orders` 테이블과 무관한 별도 엔드포인트 `GET /api/auctions/mine/failed`(`auctions.status = FAILED` 기준)를 추가해 프론트 주문 탭에 읽기 전용 "유찰" 섹션으로 노출했다 — 대응할 Order row가 없으니 버튼 액션도 없다.

## 왜 `deliveries`/`returns`/`fee` 테이블이 없는가 — 의도된 범위 축소(2단계 보류)

`notes/erd-review.md`는 초기에 `returns.order_id → orders.id`처럼 FK로 연결된 별도 배송/반품 테이블(슈퍼타입-서브타입이 아니라 1:0..1 후속 이벤트)과 수수료 마스터 테이블(`fee`)을 제안했다. 하지만 `notes/order-domain-design.md`가 명시적으로 "1단계"(구현)와 "2단계"(배송지 확인 → 발송 → 배송조회 → 수령확인 → 반품, 보류)를 나눴고, **1단계는 `Delivery`/`Return`/`Fee` 엔티티와 `deliveries`/`returns`/`fee` 테이블, `orders.address_id`/`shipment_deadline`/`confirm_deadline` 컬럼을 명시적으로 제외**한다. 즉 오류나 누락이 아니라, "구매확정 → 판매자 전액 정산" / "취소 → 구매자 전액 환불"이라는 두 종단 액션만 우선 구현하고 배송·반품·수수료·자동확정 스케줄러는 전부 2단계로 미룬 의도된 축소다. 그래서 최종 스키마는 `orders.status` 하나로 전체(축소된) 생명주기를 표현한다.

> 이 문서는 claude의 도움을 받아 작성되었습니다.
