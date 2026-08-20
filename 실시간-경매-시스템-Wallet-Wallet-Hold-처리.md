# 3.4 Wallet / Wallet Hold 처리

## 1. 개요 및 잔액 모델
지갑(Wallet)은 사용자의 실제 현금성 포인트를 관리하는 핵심 금융 도메인입니다. 
입찰 중 자금 미수를 방지하고, 낙찰 실패 시 즉각 포인트를 복구할 수 있도록 **가용 잔액(Available Balance)**과 **동결 예치금(Frozen Balance)**으로 잔액을 분리 관리합니다.

---

## 2. 지갑 잔액 구조 및 정합성 불변식 (Invariants)

```
point = availableBalance + frozenBalance
availableBalance >= 0, frozenBalance >= 0
```

```mermaid
classDiagram
    class Wallet {
        +Long point : 총 보유 포인트
        +Long projectionVersion : DB 투영/SSE 순서 버전
    }
    class WalletHold {
        +Long amount : 경매별 예치금
        +HoldStatus status : HELD / RELEASED / CAPTURED
    }
    class RedisWalletBalance {
        +Long availableBalance : 즉시 사용 가능한 포인트
        +Long frozenBalance : 동결 포인트 합계
        +Long walletVersion : Redis 승인 버전
    }
    Wallet "1" --> "0..*" WalletHold
    Wallet ..> RedisWalletBalance : redis 프로필의 실시간 상태
```

- **DB 모드**: `wallets` 테이블에는 `point`와 `projectionVersion`을 저장합니다. `frozenBalance`는 해당 지갑의 `HELD` 상태 `WalletHold.amount` 합계이며, `availableBalance = point - frozenBalance`로 계산합니다.
- **Redis 모드**: `wallet:balance:{userId}` Hash에 `availableBalance`, `frozenBalance`, `walletVersion`을 직접 저장합니다. 직접 지갑 거래와 주문 완료·취소 Stream 이벤트는 이 `walletVersion`을 MySQL 투영 가드로 사용합니다. 입찰 Stream은 지갑 버전 대신 경매별 `auctionVersion` 순서를 검증한 뒤 DB의 Hold/Release/Capture를 재현합니다.
- **가용 포인트 (`availableBalance`)**: 즉시 출금하거나 새로운 입찰에 사용할 수 있는 잔액.
- **동결 포인트 (`frozenBalance`)**: 사용자가 여러 진행 중 경매에서 최고 입찰자로 유지하며 묶어 둔 `HELD` 예치금의 합계.
- **지갑 버전**: DB 엔티티에서는 `projectionVersion`, Redis와 외부 DTO/SSE에서는 `walletVersion`이라는 이름을 사용합니다. `walletVersion`이 포함된 지갑·주문 Stream 투영은 더 낮거나 같은 버전의 이벤트가 최신 DB 상태를 덮어쓰지 못하게 합니다.

---

## 3. 지갑 및 예치금(Hold) 상태 전이 라이프사이클

```mermaid
stateDiagram-v2
    [*] --> HELD: 경매 입찰 (hold)
    HELD --> RELEASED: 타인이 상위 입찰 (outbid/release)<br/>[frozen -= price, available += price]
    HELD --> CAPTURED: 경매 최종 낙찰 (capture)<br/>[frozen -= price, point -= price]
    RELEASED --> [*]
    CAPTURED --> [*]
```

`WalletHold`의 실제 상태는 `HELD`, `RELEASED`, `CAPTURED` 세 가지입니다. 구매 확정과 주문 취소는 Hold 상태를 다시 바꾸지 않습니다. 이미 `CAPTURED`된 구매자 예치금을 기준으로 판매자에게 `ORDER_SETTLEMENT` 포인트 거래를 생성하거나 구매자에게 `ORDER_CANCEL_REFUND` 포인트 거래를 생성합니다.

### 3.1 세부 연산 명세
1. **충전 (`charge`)**:
   - `availableBalance += amount`, `point += amount`.
   - 최소 충전 금액은 1,000원입니다.
2. **입찰 홀드 (`hold`)**:
   - 신규 Hold라면 입찰 금액 전체를 가용 잔액에서 동결 잔액으로 전환합니다 (`WalletHold: HELD`).
   - 같은 경매의 기존 Hold를 증액하는 경우에는 `additionalAmount = totalAmount - currentHoldAmount`만 추가로 동결합니다.
3. **상위 입찰로 인한 해제 (`release / outbid`)**:
   - 다른 사용자가 더 높은 금액을 입찰하면 이전 1위의 동결 잔액이 즉시 가용 잔액으로 복구됩니다 (`WalletHold: RELEASED`).
4. **낙찰 예치금 소진 (`capture`)**:
   - 최종 낙찰 시 동결 잔액이 차감되고 총 보유 포인트가 영구 차감됩니다 (`WalletHold: CAPTURED`).
5. **정산 (`settle`) 및 주문취소 환불 (`cancelRefund`)**:
   - 구매 확정 시 판매자에게 포인트 지급 (`ORDER_SETTLEMENT`).
   - 주문 취소 시 구매자에게 포인트 환불 (`ORDER_CANCEL_REFUND`).

---

## 4. 지갑 상태 변경 및 실시간 SSE 전파 시퀀스 (입찰 시나리오)

신규 입찰이 체결되면 입찰자 A의 예치금 동결과 기존 1위 입찰자 B의 예치금 환불은 Lua 안에서 원자적으로 실행됩니다. `event:timeline` 기록도 같은 Lua 실행에 포함되지만, 지갑/알림 SSE는 Lua 승인 후 Java 이벤트로 별도 발행되므로 Redis 상태 변경과 원자적으로 묶이지 않습니다.

```mermaid
sequenceDiagram
    autonumber
    actor BidderA as 신규 입찰자 A
    actor BidderB as 기존 1위 B (Outbid)
    participant Server as Spring Boot API
    participant Redis as Redis Engine (Lua)
    participant EventBus as Spring ApplicationEventPublisher
    participant WalletSSE as WalletSseConnectionManager
    participant Noti as NotificationEventListener

    Note over BidderA, Server: 입찰 요청 인입 (50,000원)
    Server->>Redis: EVAL bid-accept.lua (KEYS, ARGV)
    
    activate Redis
    Note over Redis: 1. Bidder A 가용 잔액 확인 (available >= 50,000)<br/>2. Bidder A: available -= 50,000, frozen += 50,000<br/>3. Bidder B(이전 1위: 40,000원): frozen -= 40,000, available += 40,000<br/>4. Bidder B 홀드 키 삭제 (wallet:hold:...)<br/>5. event:timeline 스트림 발행
    Redis-->>Server: ACCEPTED|... (A와 B의 최신 잔액 동시 반환)
    deactivate Redis

    Server->>EventBus: 6. Bidder A WalletBalanceChangedEvent 발행
    EventBus->>WalletSSE: 7. A 지갑 SSE publish/fan-out 예약
    Server->>EventBus: 8. Bidder B WalletBalanceChangedEvent 발행
    EventBus->>WalletSSE: 9. B 지갑 SSE publish/fan-out 예약
    Server->>EventBus: 10. BidPlacedEvent 발행
    EventBus->>Noti: 11. Outbid 알림 비동기 처리 예약
    Server-->>BidderA: 12. HTTP 201 Created 응답 (신규 잔액 DTO 반환)

    par 실제 SSE 전달 순서는 HTTP 응답과 독립적
        WalletSSE-->>BidderA: 13. 지갑 SSE 수신
        WalletSSE-->>BidderB: 14. 환불 잔액 SSE 수신
        Noti-->>BidderB: 15. 알림 SSE 수신 ("{카드명} 카드 경매에 50,000원에 상회 입찰이 발생했습니다.")
    end
```

---

## 5. 실시간 지갑/알림 SSE 전파 메커니즘

`RedisBidExecutor`는 `bid-accept.lua`로부터 신규 입찰자(`bidderId`)의 잔액뿐 아니라 **기존 1위 입찰자(`prevBidderId`)의 환불된 잔액 정보**까지 한 번에 파싱하여 각각 `WalletBalanceChangedEvent`를 발행합니다. `WalletSseEventListener`가 커밋 이후(또는 Redis 경로처럼 트랜잭션이 없으면 fallback 실행) 프로필별 Publisher로 전달하고, 최종 연결별 전송은 `WalletSseConnectionManager`의 executor가 처리합니다.

1. **신규 입찰자 A (`publishWalletChanged(bidderId, ...)` )**:
   - `WalletBalanceChangedEvent`를 발행하여 클라이언트가 차감된 가용 잔액과 증가한 동결 예치금을 갱신할 수 있게 합니다.
2. **기존 1위 입찰자 B (Outbid & Refund)**:
   - **지갑 잔액 복구 SSE (`WalletSseConnectionManager`)**: 
     - 묶여 있던 동결 예치금(예: 40,000원)이 즉시 가용 포인트로 복구된 최신 잔액(`availableBalance`)을 SSE로 전송합니다.
     - 정상적으로 전달되면 새로고침 없이 복구된 가용 포인트를 확인할 수 있습니다. SSE는 잔액의 영속 원본이 아니며 연결 단절이나 executor 포화로 전달되지 않을 수 있으므로, 재연결·재조회 시 최신 지갑 상태로 교정합니다.
   - **상위 입찰 푸시 알림 SSE (`NotificationSseConnectionManager`)**:
     - `NotificationEventListener.handleBidPlaced()`가 `@Async("notificationTaskExecutor")`에서 알림을 저장하고 push합니다.
     - 실제 메시지는 *"{카드명} 카드 경매에 {현재가}원에 상회 입찰이 발생했습니다."* 형식입니다.

---

## 6. 동시성 및 멱등성 보장

1. **DB 모드 (`!redis`)**:
   - 각 지갑 변경은 `wallets` 행을 `SELECT ... FOR UPDATE`로 잠근 트랜잭션 안에서 처리합니다.
   - 즉시구매(`buyNow`)는 구매자·이전 최고 입찰자·판매자 ID를 `lockWalletsInOrder`에서 중복 제거하고 오름차순 정렬하여 미리 잠급니다.
   - 일반 입찰은 모든 지갑을 미리 잠그지 않고, 현재 입찰자와 이전 최고 입찰자 ID를 비교하여 낮은 ID의 `hold` 또는 `release`를 먼저 실행합니다.
2. **Redis 모드 (`redis`)**:
   - `bid-accept.lua`는 입찰자의 Hold, 이전 최고 입찰자의 Release, 즉시구매 시 Capture를 처리합니다. 일반 마감 Capture는 `auction-close-request.lua`가 담당합니다.
   - [`wallet-transition.lua`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/resources/lua/wallet-transition.lua)는 지갑 충전·환불과 `RedisWalletService`의 정산/주문취소 환불 전이를 처리합니다. 실제 Redis 주문 완료·취소 경로는 `order-wallet-transition.lua`가 주문 상태와 판매자 정산 또는 구매자 환불을 함께 원자적으로 변경합니다.
   - 멱등키는 명령 범위별로 분리됩니다. 지갑 거래는 `wallet:idempotency:{userId}:{idempotencyKey}`, 입찰은 `auction:bid:idempotency:{auctionId}:{bidderId}:{idempotencyKey}`, 주문 완료·취소는 `order:idempotency:{orderId}:{command}:{orderId}`를 사용하며 각 Lua 결과 캐시는 24시간 TTL입니다.
   - 따라서 모든 잔액 변경이 하나의 `wallet:idempotency:*` 키를 사용하는 것은 아닙니다. 별도 멱등 캐시가 없는 내부 상태 전이는 상위 입찰·경매·주문 명령의 멱등성 또는 상태 전이 검증으로 중복 실행을 차단합니다.

---

> 이 문서는 AI의 도움을 받아 작성하였습니다.