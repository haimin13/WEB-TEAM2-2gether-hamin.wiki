여러 절(3·4·5·7·8)에 걸쳐 있는 대표 흐름들을, 요청이 들어와서 최종적으로 반영되기까지 전체 경로로 정리한다. 별도 표기가 없는 한 `redis` 프로필(운영) 기준이다.

## 입찰 처리

가장 복잡한 흐름이다 — 요청이 들어와서 다른 접속자 화면까지 반영되는 전체 경로.

```mermaid
sequenceDiagram
    actor Client as 입찰자
    participant API as AuctionCommandService
    participant Redis as Redis (Lua)
    participant PubSub as Redis Pub/Sub
    participant OtherInst as 다른 인스턴스
    participant Viewer as 다른 접속자
    participant Consumer as AuctionBidStreamConsumer<br/>(리더 인스턴스 1개)
    participant MySQL as MySQL

    Client->>API: POST /api/auctions/{id}/bids
    API->>Redis: EVAL bid-accept.lua<br/>(가격·홀드 검증 + 상태 전이 + XADD event:timeline)
    Redis-->>API: ACCEPTED + 최신 스냅샷(가격/입찰수/잔고 등)
    API->>PubSub: publish(wallet:sse) — 지갑 변경분
    API->>PubSub: publish(auction:stream) — 입찰 반영분
    API-->>Client: 200 OK

    PubSub-->>OtherInst: 채널 구독으로 전파
    OtherInst-->>Viewer: 로컬 emitter로 SSE push

    par 비동기 · MySQL 반영(순서 보장, 단일 컨슈머)
        Consumer->>Redis: event:timeline 스트림 소비
        Consumer->>MySQL: timeline_events에 PENDING 기록
        Consumer->>MySQL: auctions/bids/wallet_holds 반영
        Consumer->>MySQL: timeline_events PROCESSED로 갱신
    end
```

- **Redis가 승인 기준, MySQL은 뒤따라가는 프로젝션**: 위 4단계(Lua 실행) 성공 시점에 입찰은 이미 확정이고, 그 뒤 지갑/경매 SSE 발행과 HTTP 응답이 이어진다. MySQL 반영은 별도 스레드가 `event:timeline`을 순서대로 소비하며 비동기로 따라간다 — 자세한 내용은 [8.9 Redis ↔ MySQL 정합성](8.9-Database-Data-Redis-MySQL-정합성).
- **SSE는 인스턴스 경계를 Redis Pub/Sub로 넘는다**: 입찰을 처리한 인스턴스와 다른 접속자가 연결된 인스턴스가 다를 수 있어, 두 채널(`wallet:sse`, `auction:stream`)로 모든 인스턴스에 전파한 뒤 각자 자기 클라이언트에게만 최종 전송한다 — 자세한 내용은 [4.9 멀티 인스턴스 릴레이](4.9-실시간-통신-멀티-인스턴스-릴레이-Redis-Pub-Sub).
- **경매 마감/ENDING 전환, 낙찰 정산 등 나머지 흐름**은 이 입찰 흐름과 같은 세 축(Redis Lua 승인 → Pub/Sub SSE 전파 → Stream 비동기 프로젝션)을 그대로 재사용한다 — 도메인별 세부 사항은 [3. 실시간 경매 시스템](실시간-경매-시스템-경매-및-입찰-정책), [8.3 Auction/Bid](8.3-Database-Data-Auction-Bid) 참고.

## 로그인 / 세션

JWT는 완전히 제거됐고, 세션 쿠키(Spring Session Data Redis) 기반이다.

```mermaid
sequenceDiagram
    actor Client as 사용자
    participant Auth as AuthController
    participant Cred as CredentialAuthenticationService
    participant Strategy as SessionAuthenticationStrategy
    participant SessionStore as Redis<br/>(Spring Session)
    participant PubSub as Redis Pub/Sub<br/>(session:sse:termination)
    participant Csrf as SessionCsrfController

    Client->>Auth: POST /api/auth/login {email, password}
    Auth->>Cred: authenticate(email, password)
    Cred-->>Auth: 비밀번호 검증 통과(encrypted_password + salt)
    Auth->>Strategy: establish(account, request)
    Strategy->>SessionStore: 같은 유저의 기존 세션 조회
    Strategy->>PubSub: 기존 세션마다 종료 신호 발행(단일 로그인 정책)
    Strategy->>SessionStore: 새 세션 생성/rotate + CSRF 토큰 저장
    Strategy-->>Auth: csrfToken
    Auth-->>Client: 200 OK + Set-Cookie(세션 쿠키) + {csrfToken}

    Note over Client,Auth: 이후 요청은 쿠키가 자동 동반되고,<br/>변경 요청(POST 등)은 CSRF 헤더가 필요

    Client->>Auth: (새로고침 시) GET /api/auth/me
    Auth-->>Client: 세션 쿠키 검증 후 사용자 정보
    Client->>Csrf: GET /api/auth/csrf
    Csrf-->>Client: 세션에 저장된 CSRF 토큰 재발급
```

- **단일 로그인**: 로그인 성공 시 같은 유저의 기존 세션을 전부 무효화하고, 그 세션으로 열려 있던 SSE 연결도 `session:sse:termination` 채널로 종료 신호를 보내 끊는다 — 멀티 인스턴스 환경에서도 다른 인스턴스에 붙어있던 세션까지 정리된다([4.9](4.9-실시간-통신-멀티-인스턴스-릴레이-Redis-Pub-Sub), [7. Authentication & Security](7.1-인증-구조-변화) 참고).
- **CSRF**: 세션과 함께 발급되고 세션에 저장된다. 로그인 응답과 `GET /api/auth/csrf` 둘 다 같은 토큰을 돌려준다 — 브라우저 새로고침으로 프론트 상태가 초기화돼도 다시 받아올 수 있게.

## 경매 등록

```mermaid
sequenceDiagram
    actor Seller as 판매자
    participant Upload as UploadController
    participant S3 as S3
    participant API as AuctionCommandService
    participant Redis as Redis (Lua)
    participant PubSub as Redis Pub/Sub
    participant NEL as NotificationEventListener
    participant Wishlist as WishlistService

    Seller->>Upload: POST /api/uploads/images/presigned-url
    Upload-->>Seller: presigned URL + upload_token
    Seller->>S3: 이미지 바이너리 직접 PUT(백엔드 경유 안 함)
    Seller->>API: POST /api/auctions<br/>{itemId, 가격, upload_token 목록 ...}
    API->>API: PSA 인증·이미지 토큰 검증
    API->>Redis: EVAL auction-create.lua<br/>(경매 상태 생성 + 활성 경매 인덱스 등록)
    Redis-->>API: 생성 완료
    API->>PubSub: publish(auction:stream) — AUCTION_CREATED
    API-->>Seller: 201 Created

    API->>NEL: AuctionOpenedEvent 발행(Spring 인프로세스 이벤트)
    NEL->>Wishlist: findUserIdsByCardId(cardId)
    Wishlist-->>NEL: 이 카드를 찜한 유저 목록
    NEL->>PubSub: publish(notification:push) — 찜 유저 전원에게 배치 발행
```

- 이미지 업로드는 경매 등록 API와 별개로 먼저 끝난다 — presigned URL만 백엔드가 발급하고, 실제 파일은 프론트가 S3에 직접 올린다. 경매 등록 요청에는 업로드 완료 토큰만 실어 보낸다.
- 찜한 유저에게 알림이 나가는 경로는 입찰/마감과 마찬가지로 Spring 이벤트 → `NotificationEventListener` → `notification:push` 채널 구조를 그대로 탄다 — [4.9](4.9-실시간-통신-멀티-인스턴스-릴레이-Redis-Pub-Sub), [8.7 Notification](8.7-Database-Data-Notification) 참고.

## 조회 API — Redis 우선 읽기

목록/상세 등 대부분의 GET은 Redis를 먼저 읽고, 없을 때만(cold miss) MySQL에서 채워 넣는다.

```mermaid
sequenceDiagram
    actor Client as 클라이언트
    participant API as AuctionQueryService
    participant Redis as Redis
    participant Seeder as RedisAuctionStateSeeder

    Client->>API: GET /api/auctions 또는 /api/auctions/{id}
    API->>Redis: 경매 상태 조회
    alt Redis에 있음(warm)
        Redis-->>API: 상태 반환
    else Redis에 없음(cold miss)
        API->>Seeder: seedIfAbsent(auctionId)
        Note over Seeder: 상세 절차는 아래 "Redis 콜드 시드" 참고
        Seeder-->>API: 시드 완료(또는 STATE_RECOVERY_REQUIRED)
        API->>Redis: 다시 조회
        Redis-->>API: 상태 반환
    end
    API-->>Client: 응답
```

- `redis` 프로필이 꺼져 있으면(`!redis`) 이 분기 자체가 없고 `DbAuctionQueryService`가 MySQL을 직접 읽는다.
- 목록 조회는 정렬 기준별 ZSET을 커서 기반으로 읽는다 — 키 설계는 [5.2 Redis Key 설계](5.2-Redis-Key-설계) 참고.
- Wallet/Order/Dashboard 등 다른 도메인의 조회도 같은 "Redis 우선, cold miss 시 시드" 패턴을 각자의 State Reader/Seeder로 반복한다.

## Redis 콜드 시드

`seedIfAbsent()` 내부에서 실제로 일어나는 일이다. 다수 유저가 동시에 cold miss를 내는 상황(부하테스트 시작 직후 등)에서도 MySQL에 쿼리가 몰리지 않도록 여러 겹으로 보호한다.

```mermaid
sequenceDiagram
    participant Caller as 호출부(조회/입찰 등)
    participant Flight as RedisStateSingleFlight
    participant Verifier as RedisProjectionCatchUpVerifier
    participant Batch as RedisAuctionSeedBatchCoordinator
    participant MySQL as MySQL
    participant Redis as Redis (Lua, HSETNX 조건부)

    Caller->>Flight: 같은 key(경매 ID)로 동시 요청은 하나로 합류
    Flight->>Verifier: isCaughtUp()?
    alt MySQL 프로젝션이 아직 Redis Stream을 못 따라잡음
        Verifier-->>Flight: false
        Flight-->>Caller: STATE_RECOVERY_REQUIRED (오래된 값으로 seed하지 않음)
    else 캐치업 완료
        Verifier-->>Flight: true
        Flight->>Batch: requestSeedData(auctionId)
        Note over Batch: 짧은 시간창(기본 5ms) 동안 여러 요청을<br/>모아 배치 쿼리 1회로 묶음(최대 200건)
        Batch->>MySQL: 경매/낙찰후보 입찰/카드/이미지 배치 조회
        MySQL-->>Batch: 시드 데이터
        Batch-->>Flight: 시드 데이터
        Flight->>Redis: EVAL auction-state-seed.lua(HSETNX 기반 조건부 쓰기)
        Note over Redis: 그 사이 다른 요청이 이미 채워놨으면 덮어쓰지 않음
        Redis-->>Flight: 완료
        Flight-->>Caller: 완료
    end
```

- **단일 비행(single-flight)**: 같은 경매를 동시에 여러 요청이 cold miss로 만나도 실제 시드 작업은 한 번만 실행된다.
- **캐치업 검증이 우선**: Redis Stream 이벤트가 아직 MySQL에 다 반영되지 않은 상태에서 MySQL을 읽어 seed하면, Redis가 이미 알고 있던 더 최신 상태를 오래된 값으로 덮어쓰는 역행이 생긴다 — 그래서 캐치업이 안 됐으면 시드 자체를 거절한다.
- **N+1 방지 배치**: 개별 cold miss 요청을 짧은 시간창으로 묶어 배치 쿼리 하나로 처리한다 — Wallet/Order/Dashboard 등 다른 도메인의 시더도 같은 패턴(각자의 BatchCoordinator)을 쓴다. 자세한 내용은 [8.9 Redis ↔ MySQL 정합성](8.9-Database-Data-Redis-MySQL-정합성)의 "콜드 시드" 절 참고.

> 이 문서는 claude의 도움을 받아 작성되었습니다.
