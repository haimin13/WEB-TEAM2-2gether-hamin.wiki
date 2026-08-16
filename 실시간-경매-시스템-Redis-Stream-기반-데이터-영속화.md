# 3.5 Redis Stream 기반 데이터 영속화 및 Projection

## 1. 개요 및 설계 배경
Redis 인메모리 엔진에서 초고속으로 승인된 입찰 및 지갑 트랜잭션은 MySQL RDB에 안전하게 영속화되어야 합니다. 
`WEB-TEAM2-2gether`는 네트워크 단절이나 인스턴스 재기동 시에도 데이터 유실을 방지하고, 시스템 내 모든 상태 변경의 **전역 순서(Total Ordering)**를 유지하기 위해 **단일 타임라인 스트림(`event:timeline`)**과 **2단계 비동기 투영(Two-Phase Projection)** 아키텍처를 채택했습니다.

---

## 2. End-to-End 영속화 및 투영 아키텍처 다이어그램

```mermaid
flowchart TD
    subgraph Producers ["1. 트랜잭션 승인 (Producers - 총 6개 Redis Lua 스크립트)"]
        direction TB
        Lua1["1. bid-accept.lua (일반입찰/즉시구매)"] -->|XADD| Stream
        Lua2["2. auction-create.lua (경매 개설)"] -->|XADD| Stream
        Lua3["3. auction-ending-transition.lua (마감임박 연장)"] -->|XADD| Stream
        Lua4["4. auction-close-request.lua (경매 종료/낙찰)"] -->|XADD| Stream
        Lua5["5. wallet-transition.lua (충전/환불)"] -->|XADD| Stream
        Lua6["6. order-wallet-transition.lua (구매확정/주문취소)"] -->|XADD| Stream
    end

    subgraph RedisStream ["2. 단일 타임라인 버퍼 (Redis Stream)"]
        Stream[("Stream: event:timeline<br/>(초경량 단기 버퍼 큐)")]
    end

    subgraph ConsumerGroup ["3. 비동기 컨슈머 계층 (Consumer Group)"]
        direction TB
        Lock{"Leader Lock 획득?<br/>(AuctionBidStreamConsumerLeaderLock)"}
        Stream -->|XREADGROUP| Lock
        Lock -- "Leader 단일 활성 워커" --> Worker["AuctionBidStreamConsumer"]
        Lock -- "Follower 인스턴스" --> Standby["대기 (Standby)"]
    end

    subgraph Phase1 ["Phase 1: 수신 및 스트림 정리 (Inbox Ingestion)"]
        direction TB
        Worker -->|"1. recordPending (REQUIRES_NEW)"| Inbox[("DB Table: auction_timeline_events<br/>(status: PENDING)")]
        Inbox -->|"2. acknowledgeAndDelete"| AckDel["XACK & XDEL (스트림 메모리 즉시 비우기)"]
    end

    subgraph Phase2 ["Phase 2: 비즈니스 도메인 투영 (Domain Projection)"]
        direction TB
        Inbox -->|"findFirstByProjectionStatus(PENDING)"| Projector["AuctionBidStreamPersistenceService"]
        
        Projector --> MatchEvent{"이벤트 종류별 분기"}
        MatchEvent -- "bid.accepted.v1" --> P_Bid["bids 레코드 INSERT<br/>auctions 현재가/입찰수 UPDATE<br/>wallets 잔액 & 홀드 갱신"]
        MatchEvent -- "auction.buy-now.v1" --> P_BuyNow["bids & auctions 낙찰 완료<br/>orders 주문 생성 (PENDING_CONFIRM)"]
        MatchEvent -- "wallet.*" --> P_Wallet["wallets 잔액 UPDATE<br/>point_records 거래내역 INSERT"]
        MatchEvent -- "order.*" --> P_Order["orders 상태 UPDATE<br/>wallets 정산/환불 연동"]
        
        P_Bid & P_BuyNow & P_Wallet & P_Order --> MarkDone["markProcessed (status: PROCESSED)"]
    end

    style Producers fill:#f0f5ff,stroke:#adc6ff,stroke-width:2px
    style RedisStream fill:#fff7e6,stroke:#ffd591,stroke-width:2px
    style ConsumerGroup fill:#f6ffed,stroke:#b7eb8f,stroke-width:2px
    style Phase1 fill:#fff0f6,stroke:#ffadd2,stroke-width:2px
    style Phase2 fill:#f6ffed,stroke:#52c41a,stroke-width:2px
```

---

## 3. 스트림 이벤트 스키마 및 이벤트 타입 전수 명세

코드베이스의 Lua 스크립트에서 `event:timeline` 단일 글로벌 스트림으로 발행하는 전체 이벤트 목록입니다.

| 발생 Lua 스크립트 | 이벤트 타입 (`eventType`) | 주요 Payload 필드 | 비즈니스 설명 |
| :--- | :--- | :--- | :--- |
| **`bid-accept.lua`** | `bid.accepted.v1` | `auctionId`, `auctionVersion`, `bidderId`, `bidPrice`, `previousBidderId` | 일반 입찰 승인 이벤트 |
| **`bid-accept.lua`** | `auction.buy-now.v1` | `auctionId`, `auctionVersion`, `bidderId`, `bidPrice`, `orderStatus: PENDING` | 즉시구매 체결 및 주문 생성 |
| **`auction-create.lua`** | `auction.created.v1` | `auctionId`, `sellerId`, `itemId`, `startPrice`, `buyNowPrice`, `closeTime` | 신규 경매 개설 이벤트 |
| **`auction-ending-transition.lua`** | `auction.ending-started.v1` | `auctionId`, `closeTime`, `closeTimeEpochMillis`, `occurredAt` | 마감 5분 전 난수 연장 진입 이벤트 |
| **`auction-close-request.lua`** | `auction.close-requested.v1` | `auctionId`, `winnerId`, `sellerId`, `price`, `occurredAt` | 경매 만료 마감 및 낙찰 확정 이벤트 |
| **`wallet-transition.lua`** | `wallet.charged.v1` | `userId`, `walletVersion`, `transactionAmount`, `availableBalance` | 포인트 충전 이벤트 |
| **`wallet-transition.lua`** | `wallet.refunded.v1` | `userId`, `walletVersion`, `transactionAmount`, `availableBalance` | 포인트 환불/출금 이벤트 |
| **`order-wallet-transition.lua`** | `order.completed.v1` | `orderId`, `auctionId`, `sellerId`, `transactionAmount`, `status: COMPLETED` | 구매 확정 및 판매자 정산 이벤트 |
| **`order-wallet-transition.lua`** | `order.buyer-cancelled.v1` | `orderId`, `auctionId`, `buyerId`, `transactionAmount`, `status: CANCELLED` | 구매자 주문 취소 및 환불 이벤트 |
| **`order-wallet-transition.lua`** | `order.seller-cancelled.v1` | `orderId`, `auctionId`, `buyerId`, `transactionAmount`, `status: CANCELLED` | 판매자 주문 취소 및 구매자 환불 |

> **참고 (경매별 최근 입찰 스트림)**:
> 글로벌 타임라인(`event:timeline`) 외에도, `bid-accept.lua`와 `auction-state-seed.lua`는 각 경매방의 최근 호가창 조회를 위해 `auction:recent-bids:{auctionId}` 키에 `MAXLEN 50` 제한으로 단기 입찰 이력을 별도 저장합니다.

---

## 4. 단일 리더 락 및 XACK & XDEL 단기 버퍼 정책

### 4.1 단일 리더 락 (`AuctionBidStreamConsumerLeaderLock`)
- **분산 환경의 단일 워커 보장**: 
  - 다중 서버가 배포된 환경에서 여러 Consumer가 동시에 스트림을 소비하면 이벤트 투영 순서가 뒤엉킬 수 있습니다.
  - Redis 분산 락(`auction:timeline:consumer-lock`)을 획득한 **단 1개의 인스턴스만 활성 워커로 동작**하여 전역 순차성을 일관되게 보장합니다.
- **Failover 지원**:
  - 리더 인스턴스가 다운되면 TTL(`consumer-lock-at-most-for: 5m`) 만료 후 대기 중이던 다른 인스턴스가 락을 획득하여 작업을 이어받습니다.

### 4.2 스트림의 단기 버퍼화 및 즉시 정리 (`XACK & XDEL`)
- Redis Stream을 영구 저장소로 사용하면 메모리가 지속적으로 누적됩니다.
- `AuctionBidStreamConsumer`는 스트림 메시지를 읽자마자 MySQL DB의 `auction_timeline_events` 테이블(Inbox)에 원본 JSON payload와 함께 `PENDING` 상태로 저장(`recordPending`)합니다.
- DB 저장이 완료되면 즉시 `acknowledgeAndDelete()`(`XACK` & `XDEL`)를 호출하여 Redis 스트림 엔트리를 영구 삭제합니다.
- 이로써 Redis Stream은 항상 처리 중인 소수의 메시지만 남는 **초경량 단기 버퍼**로 유지됩니다.

---

## 5. 2단계 비동기 투영 (Two-Phase Projection) 상세 파이프라인

`AuctionBidStreamConsumer`와 [`AuctionBidStreamPersistenceService`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/java/com/dbidding/auction/stream/AuctionBidStreamPersistenceService.java)는 수신(Ingestion)과 도메인 반영(Projection)을 엄격히 분리된 2단계 트랜잭션 파이프라인으로 수행합니다.

### 5.1 2단계 파이프라인 시퀀스 다이어그램

```mermaid
sequenceDiagram
    autonumber
    participant Redis as Redis Stream (event:timeline)
    participant Worker as AuctionBidStreamConsumer (Single Thread)
    participant Service as AuctionBidStreamPersistenceService
    participant InboxDB as MySQL (auction_timeline_events)
    participant DomainDB as MySQL 도메인 테이블 (auctions, bids, wallets, orders)

    rect rgb(240, 245, 255)
        Note over Redis, InboxDB: [Phase 1: 수신 및 스트림 정리 (Ingestion)]
        Worker->>Redis: 1. XREADGROUP count=1 (단일 메시지 수신)
        Redis-->>Worker: 2. Record (streamId, rawPayload)
        Worker->>Service: 3. recordPending(event, rawPayload)
        activate Service
        Service->>InboxDB: 4. INSERT INTO auction_timeline_events (status: PENDING) [REQUIRES_NEW]
        deactivate Service
        Worker->>Redis: 5. acknowledgeAndDelete (XACK & XDEL - 스트림 엔트리 즉시 삭제)
    end

    rect rgb(246, 255, 237)
        Note over Worker, DomainDB: [Phase 2: 비즈니스 도메인 투영 (Domain Projection)]
        Worker->>InboxDB: 6. findFirstByProjectionStatus(PENDING) ORDER BY id ASC
        InboxDB-->>Worker: 7. 최선두 PENDING 이벤트 반환
        Worker->>Service: 8. project(event)
        activate Service
        Service->>DomainDB: 9. 버전 갭 검증 (auctionVersion == lastBidEventVersion + 1)
        Service->>DomainDB: 10. 도메인 테이블 UPDATE/INSERT (auctions, bids, wallets, orders)
        deactivate Service
        Worker->>Service: 11. markProcessed(streamId)
        activate Service
        Service->>InboxDB: 12. UPDATE auction_timeline_events SET status='PROCESSED' [REQUIRES_NEW]
        deactivate Service
    end
```

---

### 5.2 이벤트 종류별 도메인 DB 투영 세부 작업 명세

`AuctionBidStreamPersistenceService.project()`는 전달받은 이벤트 타입에 따라 다음 도메인 엔티티를 갱신합니다:

| 이벤트 타입 | 도메인 DB 투영 세부 작업 |
| :--- | :--- |
| **`bid.accepted.v1`**<br/>(일반 입찰) | 1. `auctions` 행 잠금(`findByIdForUpdate`) 및 버전 갭 검증 (`lastBidEventVersion + 1 == auctionVersion`)<br/>2. 이전 최고 입찰자 존재 시 `walletService.release` (동결 예치금 해제 및 가용 포인트 복구)<br/>3. 신규 입찰자 `walletService.hold` (가용 포인트 차감 및 예치금 동결)<br/>4. `bids` 테이블에 신규 입찰 레코드 INSERT (`status: LEADING`)<br/>5. `auctions` 테이블의 `current_price`, `bid_count`, `last_bid_event_version` 갱신 |
| **`auction.buy-now.v1`**<br/>(즉시구매) | 1. `bid.accepted.v1`과 동일한 입찰/지갑 투영 수행<br/>2. `bids` 상태를 `WON`으로 확정하고 `auctions` 상태를 `ENDED`로 마감 처리<br/>3. `orders` 테이블에 주문 레코드 INSERT (`status: PENDING_CONFIRM`) |
| **`auction.created.v1`**<br/>(경매 개설) | 1. `auctions` 테이블에 신규 경매 행 Native INSERT (`status: OPEN`, `bid_count: 0`)<br/>2. `auction_images` 테이블에 업로드된 상품 카드 이미지 경로 일괄 저장 |
| **`auction.ending-started.v1`**<br/>(마감 연장) | 1. `auctions` 행 잠금 후 `applyEndingTransition(newCloseTime)` 호출<br/>2. `auctions` 상태를 `ENDING`으로 변경하고 연장된 실제 마감 시각(`close_time`) 갱신 |
| **`auction.close-requested.v1`**<br/>(경매 마감) | 1. `auctions` 행 잠금 후 최종 낙찰자(`BidStatus.LEADING`) 조회<br/>2. 낙찰자 존재 시: `bids` 상태를 `WON`으로 변경, `auctions` 상태를 `ENDED`로 전이, `walletService.capture`로 예치금 영구 차감, `orders` 주문 생성<br/>3. 입찰자 부재 시: `auction.closeWithoutTrade`로 유찰 처리 (`status: FAILED`) |
| **`wallet.*`**<br/>(포인트 충전/환불) | 1. `wallets` 테이블의 `available_balance`, `frozen_balance`, `wallet_version` UPDATE<br/>2. `point_records` 테이블에 충전(`CHARGE`) 또는 환불(`REFUND`) 거래 내역 INSERT |
| **`order.*`**<br/>(구매확정/주문취소) | 1. `orders` 테이블의 주문 상태 UPDATE (`COMPLETED` 또는 `CANCELLED`)<br/>2. 구매 확정 시 판매자 지갑 정산(`ORDER_SETTLEMENT`), 취소 시 구매자 지갑 환불(`ORDER_CANCEL_REFUND`) |

---

## 6. 버전 갭 검증 (`BidStreamVersionGapException`)

데이터 정합성을 위해 경매 입찰 투영 시 엄격한 버전 연속성 검증을 수행합니다:

```mermaid
flowchart TD
    Event["입찰 이벤트 수신 (auctionVersion)"] --> Check{"auctionVersion == DB lastBidEventVersion + 1 ?"}
    
    Check -- "일치 (연속적)" --> Apply["정상 투영 진행 & lastBidEventVersion 갱신"]
    Check -- "이전 버전 (<= last)" --> Skip["중복 이벤트로 간주하고 무시 (No-op)"]
    Check -- "버전 갭 발생 (> last + 1)" --> GapError["BidStreamVersionGapException 발생!<br/>- Inbox 상태 ERROR 전환<br/>- 후속 투영 일시 중단"]
    
    style GapError fill:#fff1f0,stroke:#ff4d4f,stroke-width:2px
```

- 이벤트의 `auctionVersion`이 대상 경매의 `lastBidEventVersion + 1`과 일치하지 않는 경우, 이벤트가 유실되었거나 순서가 뒤바뀐 것으로 간주하여 즉시 예외를 발생시키고 해당 행을 `ERROR`로 마킹합니다.

---

## 7. 실시간 알림/SSE와의 역할 분리

- **Redis 승인 직후**: 사용자 체감 실시간성을 위해 브라우저 대상 호가창 갱신 SSE 및 지갑 변경 알림은 Redis 승인 직후 컨트롤러/이벤트 핸들러에서 즉시 발행합니다.
- **MySQL Projection 시점**: 비동기 Projection 단계에서는 오직 MySQL DB의 상태 테이블 영속화만 담당하며, 중복 브로드캐스트를 방지하기 위해 추가 SSE를 발행하지 않습니다.

---

> 이 문서는 AI의 도움을 받아 작성하였습니다.
