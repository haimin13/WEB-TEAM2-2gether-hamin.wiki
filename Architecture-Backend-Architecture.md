# Dibidding 백엔드 시스템 아키텍처 (Backend Architecture)

포켓몬 카드 실시간 경매 플랫폼 **Dibidding (`WEB-TEAM2-2gether`)** 백엔드의 전체 시스템 구조, 핵심 설계 패턴, 데이터 파이프라인 및 모듈 구성을 체계적으로 정리한 아키텍처 명세입니다.

---

## 1. 시스템 개요 및 핵심 설계 원칙

Dibidding은 마감 직전 초당 대규모 동시 입찰 트래픽이 몰리는 실시간 경매 도메인의 특성을 고려하여 **"Redis 인메모리 승인 + 단일 타임라인 비동기 RDB 영속화"** 구조를 채택했습니다.

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                   핵심 설계 원칙                                        │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│ 1. 초저지연 원자적 입찰: Redis Lua를 단일 진실 공급원(Authoritative Write-Model)으로 활용 │
│ 2. 데이터 무결성 및 영속화: 단일 타임라인 스트림과 2단계 비동기 투영(Two-Phase Projection)│
│ 3. 실시간 양방향 전파: 용도별 3대 채널로 분리된 경량 SSE(Server-Sent Events) 파이프라인  │
│ 4. 금융 도메인 불변식 보장: 가용/동결 잔액 분리 및 Outbid 시점 즉시 환불/알림          │
│ 5. 데이터 정합성 및 안정성: ShedLock 기반 스케줄러 및 단일 워커 순차 영속화 보장        │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 전체 시스템 아키텍처 다이어그램

```mermaid
flowchart TB
    subgraph ClientLayer ["1. 클라이언트 계층 (Client Layer)"]
        Browser["웹 브라우저 (React Frontend)"]
    end

    subgraph GatewayLayer ["2. 웹 프록시 계층 (Reverse Proxy)"]
        Nginx["Nginx Reverse Proxy / SSL Termination"]
        S3[("AWS S3<br/>카드 이미지 저장소")]
    end

    subgraph AppLayer ["3. 백엔드 애플리케이션 (단일 Spring Boot Server / Java 21)"]
        API["REST Controllers / SSE Emitter Hub"]
        Service["Domain Services (Auction, Wallet, Order 등)"]
        Consumer["Stream Consumer Worker<br/>(AuctionBidStreamConsumer)"]
        Scheduler["Schedulers (@Scheduled / ShedLock)"]
        
        API --> Service
        Service --> Consumer
    end

    subgraph InMemoryLayer ["4. 인메모리 트랜잭션 & 캐시 (단일 Redis Standalone)"]
        LuaEng["Redis Lua Scripts<br/>(원자적 검증 및 인메모리 상태 변이)"]
        StateHash[("Redis Hashes<br/>auction:state / wallet:balance")]
        StreamBuff[("Redis Stream<br/>event:timeline (초경량 단기 버퍼)")]
        SortZSet[("Redis ZSets<br/>정렬 / 마감임박 / 랭킹 인덱스")]
    end

    subgraph StorageLayer ["5. 영속성 스토리지 (단일 MySQL 8.0 Standalone)"]
        InboxDB[("DB Inbox Table<br/>auction_timeline_events")]
        DomainDB[("Domain Relational Tables<br/>auctions / bids / wallets / orders")]
        ShedLockDB[("ShedLock Table<br/>shedlock")]
    end

    subgraph ObservabilityLayer ["6. 관제 및 알림 계층 (Observability)"]
        Prometheus["Prometheus Metrics (:9091)"]
        Grafana["Grafana Dashboards"]
        Slack["Slack Webhook Logging"]
    end

    Browser -->|"HTTP/HTTPS, SSE"| Nginx
    Nginx -->|"Proxy Pass (포트 8080)"| API
    API -.->|"Presigned URL"| S3

    API -->|"Lua Execute / Hash Read"| LuaEng
    LuaEng -->|"State Update"| StateHash
    LuaEng -->|"Index Update"| SortZSet
    LuaEng -->|"XADD"| StreamBuff

    Consumer -->|"XREADGROUP & XACK/XDEL"| StreamBuff
    Consumer -->|"Phase 1: Ingestion (REQUIRES_NEW)"| InboxDB
    Consumer -->|"Phase 2: Domain Projection"| DomainDB

    Scheduler -->|"마감/정리 주기 실행"| LuaEng
    Scheduler -->|"ShedLock Table 동기화"| ShedLockDB

    AppLayer -.->|"Scrape (:9091)"| Prometheus
    Prometheus -->|"Dashboard"| Grafana
    AppLayer -.->|"Error Alert"| Slack
```

---

## 3. 핵심 트랜잭션 & 데이터 파이프라인

### 3.1 Redis Authoritative Write-Model & Lua 스크립트
RDB의 비관적 락(`SELECT FOR UPDATE`)은 동시 다발적인 입찰 시 커넥션 풀 고갈과 락 경합 병목을 유발합니다. Dibidding은 상태 변경의 권한을 Redis 인메모리 엔진에 위임하고 "선 검증, 후 쓰기" 패턴으로 원자성을 보장합니다.

```mermaid
flowchart TD
    subgraph Phase1 ["1단계: 선(先) 검증 구간 (Read-Only Validation)"]
        direction TB
        V1["GET 멱등성 캐시 확인"] --> V2["HGET 경매 상태/판매자/마감시각 검증"]
        V2 --> V3["HGET 최소 호가 검증 (price >= currentPrice + bidIncrement)"]
        V3 --> V4["HGET 입찰자 가용 잔액 검증 (availableBalance >= required)"]
        V4 --> V_Check{"조건 미달 여부 판별"}
        V_Check -- "검증 실패" --> ReturnReject["즉시 RETURN 'REJECTED|{REASON}'<br/>(인메모리 쓰기가 발생하지 않아 오염 방지)"]
    end

    subgraph Phase2 ["2단계: 후(後) 쓰기 구간 (Deterministic Mutation)"]
        direction TB
        V_Check -- "모든 검증 통과" --> M1["HSET 입찰자 잔액 차감 & 동결 (walletVersion 증가)"]
        M1 --> M2["HINCRBY 이전 1위 입찰자 예치금 즉시 환불"]
        M2 --> M3["HSET 경매 최고가/최고입찰자 갱신 (bidCount 증가)"]
        M3 --> M4["ZADD 활성/정렬 ZSet 인덱스 갱신"]
        M4 --> M5["XADD event:timeline 스트림 이벤트 발행"]
        M5 --> M6["SET 멱등성 결과 캐시 저장 (TTL 24h)"]
        M6 --> ReturnAccept["RETURN 'ACCEPTED|...' (성공)"]
    end

    style Phase1 fill:#fff1f0,stroke:#ff4d4f,stroke-width:2px
    style Phase2 fill:#f6ffed,stroke:#52c41a,stroke-width:2px
```

#### 6대 핵심 Lua 스크립트 명세
| Lua 스크립트 | 대상 기능 | 상태 변이 및 발행 이벤트 |
| :--- | :--- | :--- |
| `bid-accept.lua` | 일반 입찰 / 즉시구매 | 잔액 차감, 이전 입찰자 환불, 최고가 갱신, `bid.accepted.v1` / `auction.buy-now.v1` 발행 |
| `auction-create.lua` | 신규 경매 개설 | 경매 상태 초기화, 정렬 ZSet 등록, `auction.created.v1` 발행 |
| `auction-ending-transition.lua` | 마감 5분 전 동적 연장 | 마감 시간 난수 연장, 상태 `ENDING` 전환, `auction.ending-started.v1` 발행 |
| `auction-close-request.lua` | 경매 종료 및 낙찰 | 최종 낙찰자 확정 또는 유찰 처리, `auction.close-requested.v1` 발행 |
| `wallet-transition.lua` | 포인트 충전 / 환불 | 잔액 증가/감소, `wallet.charged.v1` / `wallet.refunded.v1` 발행 |
| `order-wallet-transition.lua` | 구매확정 / 주문취소 | 판매자 정산 및 구매자 환불, `order.completed.v1` / `order.cancelled.v1` 발행 |

---

### 3.2 2단계 비동기 투영 파이프라인 (Two-Phase Projection)

Redis Stream(`event:timeline`)에 쌓인 이벤트는 단일 컨슈머 워커(`AuctionBidStreamConsumer`)에 의해 순차적으로 MySQL에 영속화됩니다.

```mermaid
sequenceDiagram
    autonumber
    actor Bidder as 입찰자 (Client)
    participant API as AuctionController
    participant Lua as Redis (bid-accept.lua)
    participant Stream as Redis Stream (event:timeline)
    participant Worker as AuctionBidStreamConsumer (Single Worker)
    participant InboxDB as MySQL Inbox (auction_timeline_events)
    participant DomainDB as MySQL Domain (auctions, bids, wallets, orders)
    participant SSE as AuctionSseService / WalletSseService

    Bidder->>API: 1. 입찰 요청 (POST /api/v1/auctions/{id}/bids)
    API->>Lua: 2. EVALSHA bid-accept.lua
    Lua->>Stream: 3. XADD event:timeline (이벤트 발행)
    Lua-->>API: 4. ACCEPTED 응답 반환 (단 1 RTT)
    
    par 즉시 실시간 SSE 전파
        API->>SSE: 5. 호가창 브로드캐스트 & Outbid 알림 발행
        SSE-->>Bidder: 6. 실시간 화면 갱신
    and 클라이언트 응답
        API-->>Bidder: 7. HTTP 200 OK
    end

    rect rgb(240, 245, 255)
        Note over Stream, InboxDB: [Phase 1: 수신 및 스트림 정리 (Inbox Ingestion)]
        Worker->>Stream: 8. XREADGROUP (count=1)
        Worker->>InboxDB: 9. INSERT INTO auction_timeline_events (status: PENDING) [REQUIRES_NEW]
        Worker->>Stream: 10. XACK & XDEL (스트림 즉시 삭제하여 메모리 최소화)
    end

    rect rgb(246, 255, 237)
        Note over Worker, DomainDB: [Phase 2: 비즈니스 도메인 투영 (Domain Projection)]
        Worker->>InboxDB: 11. findFirstByProjectionStatus(PENDING)
        Worker->>DomainDB: 12. 버전 연속성 검증 (auctionVersion == lastBidEventVersion + 1)
        Worker->>DomainDB: 13. RDB 도메인 테이블 UPDATE/INSERT (auctions, bids, wallets)
        Worker->>InboxDB: 14. UPDATE auction_timeline_events SET status='PROCESSED' [REQUIRES_NEW]
    end
```

- **스트림의 단기 버퍼화 (`XACK & XDEL`)**: Redis Stream을 영구 보관용이 아닌 단기 버퍼로 유지하여 Redis 메모리 사용량을 최소화합니다.
- **버전 갭 검증 (`BidStreamVersionGapException`)**: 투영 시 경매의 버전이 1씩 단조 증가하는지 체크하여 누락 및 역전을 원천 방지합니다.

---

### 3.3 콜드 시드(Cold-Seed) 및 웜업(Warm-up) 캐싱 전략

```mermaid
flowchart LR
    subgraph Boot ["서버 기동 시점"]
        WarmUp["RedisAuctionStateWarmUp"] -->|"상위 500건 사전 로딩"| RedisHash[("Redis State")]
    end

    subgraph Runtime ["런타임 캐시 미스 (Cold Miss)"]
        Req1["Request A"] --> BatchCoord["AuctionColdBatchCoordinator<br/>(5ms 수집 윈도우)"]
        Req2["Request B"] --> BatchCoord
        BatchCoord -->|"IN (id1, id2, ...)"| MySQL[("MySQL DB")]
        MySQL -->|"상태 적재"| LuaSeed["auction-state-seed.lua"]
        LuaSeed --> RedisHash
    end
```

- **State Warm-Up**: 마감 임박 30분 전 경매 및 최근 개설 경매를 애플리케이션 시작 시 사전 적재
- **Cold-Batching Coordinator**: 런타임에 다수의 요청이 미캐싱 데이터에 접근할 때 5ms 윈도우로 묶어 MySQL N+1 조회를 방지

---

## 4. 실시간 통신(SSE) 아키텍처

클라이언트 유형과 데이터 격리 범위에 따라 **3개의 독립된 SSE 엔드포인트**를 운영합니다.

```mermaid
flowchart TD
    subgraph SSE_Channels ["SSE 채널 구성"]
        Ch1["1. Auction SSE<br/>(/api/v1/auctions/{id}/sse)<br/>- 호가 갱신, 체결 알림<br/>- Multi-client Broadcast"]
        Ch2["2. Wallet SSE<br/>(/api/v1/wallet/sse)<br/>- 가용/동결 잔액 실시간 동기화<br/>- User-specific 1:1"]
        Ch3["3. Notification SSE<br/>(/api/v1/notifications/sse)<br/>- Outbid, 낙찰, 마감임박 알림<br/>- User-specific 1:1"]
    end

    subgraph LifecycleMgr ["연결 생명주기 관리"]
        SseTicket["SseTicket 발급 (단기 일회용 토큰)"]
        Heartbeat["15초 주기 Ping 이벤트 전송 (연결 유지)"]
        Cleanup["타임아웃 / I/O 에러 시 이미터 자동 제거"]
    end

    Ch1 & Ch2 & Ch3 --- LifecycleMgr
```

---

## 5. 도메인 모듈 및 서브시스템 구조

`com.dbidding` 하위 패키지는 도메인 주도 설계(DDD) 관점으로 계층화되어 있습니다.

```
com.dbidding
├── account         # 사용자 계정, 프로필, 주소록, PBKDF2 비밀번호 암호화
│   ├── authentication # JWT (Access/Refresh), Session 인증 처리
│   └── controller / domain / repository / service
├── auction         # 경매 핵심 도메인
│   ├── bid         # RedisBidExecutor, Lua 입찰 실행기
│   ├── stream      # Redis Stream Consumer, 2-Phase Persistence Service
│   ├── sse         # 경매 호가창 브로드캐스트 SSE
│   ├── warmup      # 기동 시 상태 사전 적재 (Warm-Up)
│   └── scheduler   # 경매 마감 처리기 (AuctionClosingScheduler)
├── wallet          # 지갑 및 포인트 금융 도메인
│   ├── domain      # Wallet, WalletHold, PointRecord
│   ├── sse         # 지갑 변동 1:1 SSE
│   └── service     # Hold, Release, Capture, Charge, Refund
├── order           # 낙찰 후 주문 및 결제 정산 도메인
│   ├── Order       # 주문 엔티티 (PENDING_CONFIRM, COMPLETED, CANCELLED)
│   └── RedisOrderCommandService # 주문 상태 전이 Lua 연동
├── notification    # 통합 알림 도메인 (Outbid, Won, Ending 등)
│   ├── recovery    # 긴급/비긴급 미전송 알림 복구 스케줄러
│   └── sse         # 사용자 개인 알림 수신 채널
├── card            # 포켓몬 카드 메타데이터, 확장팩(CardSet), 시세 정보
├── psa             # PSA 등급 인증 번호 검증 및 스크래핑 픽스처
├── statistic       # 일별/아이템별 거래 통계 및 시세 집계
├── dashboard       # 마이페이지 대시보드 (입찰/낙찰/판매 현황)
├── ranking         # Redis ZSet 기반 실시간 랭킹
├── wishlist        # 경매 찜하기
├── upload          # AWS S3 Presigned URL 발급
└── global          # 공통 인프라 (Security, Metrics, Exceptions, ShedLock)
```

---

## 6. 스케줄링 & 동시성 제어 (Scheduling & Concurrency Control)

```mermaid
flowchart TD
    subgraph Schedulers ["백그라운드 스케줄러 (@Scheduled & ShedLock)"]
        S1["AuctionClosingScheduler<br/>- 1분 주기 만료 경매 감지<br/>- Lua 종료 스크립트 실행"]
        S2["NotificationRecoveryScheduler<br/>- 긴급(90s) / 비긴급(5m) 알림 재시도"]
        S3["ActiveIndexCleanup<br/>- 1시간 주기 만료 ZSet 인덱스 정리"]
    end

    subgraph ConcurrencyControls ["동시성 제어 및 데이터 보호"]
        C1["Redis Lua Engine: 인메모리 원자적 상태 변경"]
        C2["ShedLock (DB Table): 중복 실행 방지 및 안전성 확보"]
        C3["DB FOR UPDATE: 투영 시 대상 경매 및 지갑 행 잠금"]
    end

    S1 -->|"ShedLock 잠금"| C2
    S2 -->|"ShedLock 잠금"| C2
    S3 -->|"Lua 스크립트 실행"| C1
    C1 -->|"인메모리 반영"| MySQL[("MySQL Database")]
    C2 -->|"shedlock 테이블"| MySQL
    C3 -->|"행 잠금 영속화"| MySQL
```

---

## 7. 보안, 모니터링 및 관제 (Observability)

- **인증/인가**:
  - Session 인증 지원
  - PBKDF2 with HMAC-SHA256 (600,000 iterations) 비밀번호 해싱
  - SSE 전용 단기 일회용 티켓(`SseTicket`) 기반 웹소켓/SSE 인증
- **모니터링 & 메트릭**:
  - Spring Boot Actuator + Micrometer Prometheus 포트(`:9091`) 분리 노출
  - HTTP 요청 레이턴시 SLO 히스토그램 (100ms, 300ms, 500ms, 1s, 2s)
  - Projection Pipeline Lag (DB Inbox의 `PENDING`, `ERROR` 잔여량 실시간 집계)
  - SSE 활성 커넥션 수 및 하트비트 유실 카운터
- **에러 알림**:
  - Logback 기반 Slack Webhook 연동 (운영 환경 에러 실시간 채널 전송)
