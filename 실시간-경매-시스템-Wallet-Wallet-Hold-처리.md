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
        +Long availableBalance : 즉시 사용 가능한 포인트
        +Long frozenBalance : 입찰 중 묶인 동결 포인트
        +Long walletVersion : 단조 증가 버전
    }
```

- **가용 포인트 (`availableBalance`)**: 즉시 출금하거나 새로운 입찰에 사용할 수 있는 잔액.
- **동결 포인트 (`frozenBalance`)**: 현재 진행 중인 경매에서 1위 입찰자로 등록되어 묶여 있는 예치금.
- **지갑 버전 (`walletVersion`)**: 잔액 변경 시마다 1씩 단조 증가하여 비동기 투영 시 낡은 이벤트의 덮어쓰기를 방지합니다.

---

## 3. 지갑 및 예치금(Hold) 상태 전이 라이프사이클

```mermaid
stateDiagram-v2
    [*] --> Available: 회원 가입 및 충전 (charge)
    
    Available --> HELD: 경매 입찰 (hold)<br/>[available -= price, frozen += price]
    
    HELD --> RELEASED: 타인이 상위 입찰 (outbid/release)<br/>[frozen -= price, available += price]
    RELEASED --> Available
    
    HELD --> CAPTURED: 경매 최종 낙찰 (capture)<br/>[frozen -= price, point -= price]
    
    CAPTURED --> SETTLED: 구매 확정 (settle)<br/>[판매자 available += price]
    CAPTURED --> CANCEL_REFUNDED: 주문 취소 (cancelRefund)<br/>[구매자 available += price]
    
    SETTLED --> [*]
    CANCEL_REFUNDED --> [*]
```

### 3.1 세부 연산 명세
1. **충전 (`charge`)**:
   - `availableBalance += amount`, `point += amount`.
   - 최소 충전 금액은 1,000원입니다.
2. **입찰 홀드 (`hold`)**:
   - 입찰 성공 시 해당 금액만큼 가용 잔액을 차감하고 동결 잔액으로 전환합니다 (`WalletHold: HELD`).
3. **상위 입찰로 인한 해제 (`release / outbid`)**:
   - 다른 사용자가 더 높은 금액을 입찰하면 이전 1위의 동결 잔액이 즉시 가용 잔액으로 복구됩니다 (`WalletHold: RELEASED`).
4. **낙찰 예치금 소진 (`capture`)**:
   - 최종 낙찰 시 동결 잔액이 차감되고 총 보유 포인트가 영구 차감됩니다 (`WalletHold: CAPTURED`).
5. **정산 (`settle`) 및 주문취소 환불 (`cancelRefund`)**:
   - 구매 확정 시 판매자에게 포인트 지급 (`ORDER_SETTLEMENT`).
   - 주문 취소 시 구매자에게 포인트 환불 (`ORDER_CANCEL_REFUND`).

---

## 4. 지갑 상태 변경 및 실시간 SSE 전파 시퀀스 (입찰 시나리오)

신규 입찰이 체결되면 입찰자 A의 예치금 동결뿐 아니라 **기존 1위 입찰자 B의 예치금 환불**과 **실시간 지갑/알림 SSE 전송**이 원자적/비동기적으로 연계되어 실행됩니다.

```mermaid
sequenceDiagram
    autonumber
    actor BidderA as 신규 입찰자 A
    actor BidderB as 기존 1위 B (Outbid)
    participant Server as Spring Boot API
    participant Redis as Redis Engine (Lua)
    participant WalletSSE as WalletSseConnectionManager
    participant NotiSSE as NotificationSseConnectionManager

    Note over BidderA, Server: 입찰 요청 인입 (50,000원)
    Server->>Redis: EVAL bid-accept.lua (KEYS, ARGV)
    
    activate Redis
    Note over Redis: 1. Bidder A 가용 잔액 확인 (available >= 50,000)<br/>2. Bidder A: available -= 50,000, frozen += 50,000<br/>3. Bidder B(이전 1위: 40,000원): frozen -= 40,000, available += 40,000<br/>4. Bidder B 홀드 키 삭제 (wallet:hold:...)<br/>5. event:timeline 스트림 발행
    Redis-->>Server: ACCEPTED|... (A와 B의 최신 잔액 동시 반환)
    deactivate Redis

    Server-->>BidderA: 6. HTTP 201 Created 응답 (신규 잔액 DTO 반환)
    
    par 실시간 개인화 SSE 알림 전파 (비동기)
        Server->>WalletSSE: 7. Bidder A 지갑 SSE 발행 (새 가용/동결 잔액)
        WalletSSE-->>BidderA: 8. SSE 수신 (화면 지갑 UI 실시간 갱신)
        
        Server->>WalletSSE: 9. Bidder B 지갑 SSE 발행 (환불된 가용 잔액 갱신)
        WalletSSE-->>BidderB: 10. SSE 수신 (환불 포인트 실시간 복구 반영)
        
        Server->>NotiSSE: 11. Bidder B Outbid 알림 이벤트 발행
        NotiSSE-->>BidderB: 12. SSE 수신 ("상위 입찰자가 발생하여 예치금이 환불되었습니다")
    end
```

---

## 5. 실시간 지갑/알림 SSE 전파 메커니즘

`RedisBidExecutor`는 `bid-accept.lua`로부터 신규 입찰자(`bidderId`)의 잔액뿐 아니라 **기존 1위 입찰자(`prevBidderId`)의 환불된 잔액 정보**까지 한 번에 파싱하여 각각의 사용자 채널로 SSE 이벤트를 발행합니다:

1. **신규 입찰자 A (`publishWalletChanged(bidderId, ...)` )**:
   - `WalletBalanceChangedEvent`를 발행하여 클라이언트의 상단 네비게이션 및 지갑 모달에 차감된 가용 잔액과 증가한 동결 예치금을 즉시 반영합니다.
2. **기존 1위 입찰자 B (Outbid & Refund)**:
   - **지갑 잔액 복구 SSE (`WalletSseConnectionManager`)**: 
     - 묶여 있던 동결 예치금(예: 40,000원)이 즉시 가용 포인트로 복구된 최신 잔액(`availableBalance`)을 SSE로 전송합니다.
     - 사용자가 새로고침을 누르지 않아도 즉각 복구된 가용 포인트를 확인하고 다음 입찰을 진행할 수 있습니다.
   - **상위 입찰 푸시 알림 SSE (`NotificationSseConnectionManager`)**:
     - `OutbidNotificationListener`를 통해 *"다른 사용자가 상위 입찰하여 1위 자리에서 밀려났습니다. 예치금이 환불되었습니다"* 메시지를 토스트/알림 팝업으로 즉각 띄워 재입찰을 유도합니다.

---

## 6. 동시성 및 멱등성 보장

1. **DB 모드 (`!redis`)**:
   - 여러 계좌 조작 시 데드락을 방지하기 위해 `lockWalletsInOrder`를 통해 User ID 오름차순으로 `SELECT ... FOR UPDATE` 잠금을 수행합니다.
2. **Redis 모드 (`redis`)**:
   - [`wallet-transition.lua`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/resources/lua/wallet-transition.lua) 및 `bid-accept.lua` 내부에서 원자적으로 잔액 연산이 수행되므로 별도의 락 획득 과정이 필요 없습니다.
   - 모든 잔액 변경은 `wallet:idempotency:{userId}:{idempotencyKey}`에 결과를 24시간 동안 캐싱하여 중복 결제 및 충전을 방지합니다.

---

> 이 문서는 AI의 도움을 받아 작성하였습니다.
