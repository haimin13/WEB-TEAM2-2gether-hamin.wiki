# 3.5 Redis Stream 기반 데이터 영속화

## 1. 개요 및 설계 배경
Redis 인메모리 엔진에서 초고속으로 승인된 입찰 및 지갑 트랜잭션은 MySQL RDB에 안전하게 영속화되어야 합니다. 
네트워크 단절이나 인스턴스 재기동 시에도 데이터 유실을 방지하고, 시스템 내 모든 상태 변경의 **전역 순서(Total Ordering)**를 유지하기 위해 **단일 타임라인 스트림(Single Timeline Stream: `event:timeline`)** 아키텍처를 채택했습니다.

---

## 2. Redis Stream 영속화 아키텍처 다이어그램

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
        Stream[("Stream: event:timeline<br/>(단기 버퍼 큐)")]
    end

    subgraph ConsumerGroup ["3. 비동기 컨슈머 계층 (Consumer Group)"]
        direction TB
        Lock{"Leader Lock 획득?<br/>(AuctionBidStreamConsumerLeaderLock)"}
        Stream -->|XREADGROUP| Lock
        Lock -- "Leader 인스턴스" --> Consumer["AuctionBidStreamConsumer (단일 활성 워커)"]
        Lock -- "Follower 인스턴스" --> Standby["대기 (Standby)"]
    end

    subgraph IngestionDB ["4. DB 수신 및 스트림 정리 (Inbox Ingestion)"]
        direction TB
        Consumer -->|1. REQUIRES_NEW| Inbox[("DB Table: auction_timeline_events<br/>(status: PENDING)")]
        Inbox -->|2. 즉시 정리| AckDel["XACK & XDEL (스트림 메모리 비우기)"]
    end

    style Producers fill:#f0f5ff,stroke:#adc6ff,stroke-width:2px
    style RedisStream fill:#fff7e6,stroke:#ffd591,stroke-width:2px
    style ConsumerGroup fill:#f6ffed,stroke:#b7eb8f,stroke-width:2px
    style IngestionDB fill:#fff0f6,stroke:#ffadd2,stroke-width:2px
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

## 4. 단일 리더 락 (`AuctionBidStreamConsumerLeaderLock`)

- **분산 환경의 단일 워커 보장**: 
  - 다중 서버가 배포된 환경에서 여러 Consumer가 동시에 스트림을 소비하면 이벤트 투영 순서가 뒤엉킬 수 있습니다.
  - Redis 분산 락(`auction:timeline:consumer-lock`)을 획득한 **단 1개의 인스턴스만 활성 워커로 동작**하여 전역 순차성을 일관되게 보장합니다.
- **Failover 지원**:
  - 리더 인스턴스가 다운되면 TTL(`consumer-lock-at-most-for: 5m`) 만료 후 대기 중이던 다른 인스턴스가 락을 획득하여 작업을 이어받습니다.

---

## 5. 스트림의 단기 버퍼화 및 XACK & XDEL 정책

Redis Stream을 영구 저장소로 사용하면 메모리가 지속적으로 누적됩니다. 따라서 다음과 같은 즉시 정리 정책을 적용합니다:
1. `AuctionBidStreamConsumer`는 스트림 메시지를 읽자마자 MySQL DB의 `auction_timeline_events` 테이블(Inbox)에 원본 JSON payload와 함께 `PENDING` 상태로 저장합니다 (`recordPending`).
2. DB 저장이 확인되면 즉시 `XACK` 및 `XDEL`을 수행하여 스트림에서 해당 엔트리를 영구 삭제합니다.
3. 이로써 Redis Stream은 항상 비어 있거나 처리 중인 소수의 메시지만 남는 **초경량 단기 버퍼**로 유지됩니다.

---

> 이 문서는 AI의 도움을 받아 작성하였습니다.
