# 3.3 Redis Lua 기반 원자적 입찰

## 1. 개요 및 설계 배경
입찰 트랜잭션은 단일 경매 상태 변경뿐 아니라 **입찰자 지갑 잔액 차감(Hold)**, **이전 최고 입찰자 예치금 환불(Outbid/Release)**, **경매 최고가 및 입찰수 증가**, **정렬 인덱스(ZSet) 갱신**, **타임라인 스트림(Stream) 발행**을 한 번에 원자적으로 수행해야 합니다.

이 작업을 위해 [`bid-accept.lua`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/resources/lua/bid-accept.lua) 스크립트를 사용합니다. 경매와 지갑 상태가 이미 Redis에 준비된 warm path에서는 한 번의 `EVAL` 호출로 입찰 승인에 필요한 상태 변경과 Stream 기록을 원자적으로 수행합니다. 상태가 없는 cold path에서는 `RedisBidExecutor`가 경매·지갑 `seedIfAbsent`를 먼저 호출하므로 DB 조회와 추가 Redis 명령이 선행될 수 있으며, 전체 요청이 항상 단 1번의 네트워크 RTT로 끝나는 것은 아닙니다.

---

## 2. Redis Lua의 롤백 부재(No Rollback) 한계와 "선 검증, 후 쓰기" 패턴

### 2.1 롤백 부재 문제
Redis Lua 스크립트는 원자적(Atomic) 실행을 보장하지만, **스크립트 실행 중 에러가 발생했을 때 이전에 실행된 쓰기 명령을 되돌리는 롤백(Rollback) 기능이 없습니다.** 
만약 잔액을 차감한 뒤 경매 상태를 변경하다가 에러가 발생하면 잔액만 깎이고 입찰은 반영되지 않는 치명적인 데이터 오염(Data Corruption)이 발생합니다.

### 2.2 해결책: "선(先) 검증, 후(後) 쓰기 (Validate-All-First, Mutate-Last)" 구조

```mermaid
flowchart TD
    subgraph Phase1 ["1단계: 선(先) 검증 구간 (Read-Only Validation Phase)"]
        direction TB
        V1["GET 멱등성 키 확인 (GET KEYS[4])"] --> V2["HGET 경매 상태/판매자/마감시간 검증"]
        V2 --> V3["HGET 가격·금액 상한 검증"]
        V3 --> V4["HGET 입찰자 가용/동결 잔액 검증"]
        V4 --> V_Check{"단 하나라도 조건 미달인가?"}
        V_Check -- "조건 미달" --> ReturnReject["즉시 RETURN 'REJECTED|{REASON}'<br/>(어떠한 쓰기 명령도 실행되지 않아 안전함)"]
    end

    subgraph Phase2 ["2단계: 후(後) 쓰기 구간 (Deterministic Mutation Phase)"]
        direction TB
        V_Check -- "모든 검증 통과" --> M1["HSET 입찰자 잔액 차감 & 동결 (HINCRBY walletVersion)"]
        M1 --> M2["HINCRBY 이전 최고 입찰자 환불 & 홀드 키 삭제"]
        M3["HINCRBY 경매 sequence & bidCount 증가"]
        M2 --> M3
        M3 --> M4["HSET 경매 currentPrice & highestBidderId 갱신"]
        M4 --> M5["활성/정렬 ZSet + 최근 입찰/참여 상태 갱신"]
        M5 --> M6["XADD event:timeline 스트림 이벤트 발행"]
        M6 --> M7["즉시구매면 Hold capture + Redis 주문 상태 생성"]
        M7 --> M8["SET 멱등성 결과 캐시 저장 (TTL 24h)"]
        M8 --> ReturnAccept["RETURN 'ACCEPTED|...' (성공)"]
    end

    style Phase1 fill:#fff2f0,stroke:#ff4d4f,stroke-width:2px
    style Phase2 fill:#f6ffed,stroke:#52c41a,stroke-width:2px
```

1. **선(先) 검증 단계 (Read-Only Validation Phase)**:
   - 스크립트 상단에서는 오직 `GET`, `HGET` 등의 읽기 명령어만 수행합니다.
   - 상태 누락, 멱등성 충돌, 마감 만료, 판매자 본인 입찰, 금액 상한 초과, 잔액 부족, 호가 미달 등 비즈니스 예외가 감지되면 어떠한 데이터도 수정하지 않고 즉시 `return 'REJECTED|...'`로 안전하게 탈출합니다.
2. **후(後) 쓰기 단계 (Deterministic Mutation Phase)**:
   - 모든 비즈니스 조건 검증을 통과한 후에만 인메모리 상태 변이(`HSET`, `HINCRBY`, `DEL`, `SADD`, `ZADD`/`ZREM`, `XADD`, `SET`)를 수행합니다.
   - **설계 의도**: Redis Lua는 RDB와 달리 실행 도중 비즈니스 예외가 발생해도 **이전 명령을 자동으로 되돌려주는 트랜잭션 롤백(Rollback) 기능이 없습니다.** 만약 쓰기 도중 비즈니스 검증에 실패하면 일부 키만 수정된 채 남는 **부분 쓰기(Partial Write / Dirty State)**가 발생하므로, 비즈니스 롤백이 필요한 모든 상황을 선행 검증 단계에서 차단하고 확정된 상태 변이만 후속 실행하도록 격리한 구조입니다.

---

## 3. 입찰 상태 전이에 영향을 주는 모든 요소의 Redis 상주화

Lua 스크립트 실행 중에는 외부 MySQL DB나 네트워크 API 조회가 불가능합니다. 따라서 상태 전이와 이벤트 발행에 필요한 모든 정보를 Redis Hash에 미리 올려두었습니다:

```mermaid
classDiagram
    class AuctionState {
        status: OPEN / ENDING / ENDED
        sellerId: 판매자 ID
        itemId: 상품 ID
        startPrice: 시작가
        currentPrice: 현재 최고가
        bidIncrement: 호가 단위
        buyNowPrice: 즉시구매가
        closeTime: 서버 내부 실제 마감 시각
        estimatedCloseTime: UI 공개용 마감 예정 시각
        highestBidderId: 최고 입찰자 ID
        highestHoldAmount: 최고 입찰자 동결 금액
        sequence: 경매 이벤트 버전
        bidCount: 누적 입찰 수
        cardName: 카드 이름 (즉시구매용)
        cardPsaGrade: PSA 등급 (즉시구매용)
        cardLanguage: 카드 언어 (즉시구매용)
        cardThumbnailUrl: 카드 썸네일 (즉시구매용)
    }

    class WalletBalance {
        availableBalance: 가용 포인트
        frozenBalance: 동결 포인트
        walletVersion: 버전 번호
    }

    class WalletHold {
        amount: 동결 금액
    }

    AuctionState --> WalletBalance : 입찰 시 상호 연동
    AuctionState --> WalletHold : 경매별 예치금 연동
```

경매 상태는 애플리케이션 기동 시 `RedisAuctionStateWarmUp`이 활성(`OPEN`, `ENDING`) 경매를 적재하고, 누락된 상태는 `RedisAuctionStateSeeder`가 projection catch-up 여부를 확인한 뒤 요청 시점에 cold seed합니다. 입찰자 지갑도 `RedisWalletStateSeeder`가 같은 방식으로 준비합니다.

> **카드 메타데이터를 Redis에 캐싱한 이유**: 즉시구매(`buyNow`) 시 Lua가 `order:state:{auctionId}` 실시간 주문 상태를 만들고, `RedisBidExecutor`가 HTTP 결과와 서비스 계층에서 발행할 종료 이벤트 데이터를 DB 추가 조회 없이 조립하기 위해 사용합니다. `event:timeline`의 `auction.buy-now.v1` 레코드 자체에는 카드 메타데이터가 포함되지 않으며, MySQL 주문 projection은 DB의 경매·카드 정보를 조회합니다.

---

## 4. Redis Key 및 Argv 명세

### 4.1 KEYS 파라미터
- `KEYS[1]`: `auction:state:{auctionId}` (경매 상태 해시)
- `KEYS[2]`: `wallet:balance:{bidderId}` (입찰자 지갑 잔액 해시)
- `KEYS[3]`: `wallet:hold:{auctionId}:{bidderId}` (입찰자 예치금 해시)
- `KEYS[4]`: `auction:bid:idempotency:{auctionId}:{bidderId}:{idempotencyKey}` (멱등성 결과 캐시)
- `KEYS[5]`: `event:timeline` (단일 타임라인 스트림)
- `KEYS[6]`: `auction:ending-window:by-close-time` (마감임박 ZSet)
- `KEYS[7]~KEYS[10]`: `auction:active:by-bid-count`, `by-price`, `by-change-rate`, `by-open-time` (정렬 ZSet)

### 4.2 ARGV 파라미터
- `ARGV[1]`: `bidderId` (입찰자 ID)
- `ARGV[2]`: `price` (입찰 희망가)
- `ARGV[3]`: `idempotencyKey` (멱등성 키)
- `ARGV[4]`: `requestHash` (요청 SHA-256 해시)
- `ARGV[5]`: `nowEpochMillis` (서버 시각 Epoch Millis)
- `ARGV[6]`: `nowIsoInstant` (서버 시각 ISO-8601 문자열)
- `ARGV[7]`: `maxBalance` (입찰 금액·지갑 총액 상한, 현재 `WalletAmountPolicy.MAX_BALANCE`)

---

## 5. Lua 스크립트 반환값 구조 (Return Protocol)

Redis Lua 스크립트는 네트워크 오버헤드를 최소화하기 위해 파이프(`|`) 구분자 기반의 컴팩트한 문자열 프로토콜을 반환하며, [`RedisBidExecutor`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/java/com/dbidding/auction/bid/RedisBidExecutor.java)에서 이를 파싱하여 DTO 및 이벤트 객체로 조립합니다.

### 5.1 성공 응답 (`ACCEPTED`) 필드 명세 (28개 필드)

현재 Lua 응답은 마지막 `replayed` 필드를 포함해 28개 필드입니다. `RedisBidExecutor`는 배포 전환 중 생성된 구형 캐시와의 호환성을 위해 27개 필드 응답도 허용하며, 이 경우 공개 마감 시각으로 `fields[9]`를 사용합니다.

```
ACCEPTED|streamId|price|auctionVersion|bidCount|newAvailable|newFrozen|...|replayed
```

#### ① 체결 및 멱등성 필드
| 인덱스 | 필드명 | 타입 | 설명 |
| :--- | :--- | :--- | :--- |
| `fields[0]` | `status` | `String` | 성공 상태 태그 (`ACCEPTED`) |
| `fields[1]` | `streamId` | `String` | `event:timeline` 스트림에 발행된 고유 메시지 ID |
| `fields[2]` | `price` | `Long` | 최종 체결된 입찰 금액 |
| `fields[3]` | `auctionVersion` | `Long` | 단조 증가한 경매 이벤트 버전 번호 |
| `fields[4]` | `bidCount` | `Integer` | 경매의 누적 유효 입찰 수 |
| `fields[8]` | `minNextBid` | `Long` | 다음 입찰자가 입찰해야 하는 최소 호가 기준 |
| `fields[10]` | `bidStatus` | `String` | 신규 입찰 상태 (`LEADING` 또는 `WON`) |
| `fields[11]` | `orderStatus` | `String` | 즉시구매 체결 시 HTTP 응답용 pending 표시 (`PENDING`), 일반 입찰 시 빈 문자열. Redis 주문 해시의 실제 상태는 `PENDING_CONFIRM` |
| `fields[27]` | `replayed` | `Boolean` | 멱등성 캐시에 의한 재실행 여부 (`true`/`false`) |

#### ② 신규 입찰자 지갑 변동 필드
| 인덱스 | 필드명 | 타입 | 설명 |
| :--- | :--- | :--- | :--- |
| `fields[5]` | `newAvailable` | `Long` | 예치금 차감 후 입찰자의 최신 가용 포인트 (`availableBalance`) |
| `fields[6]` | `newFrozen` | `Long` | 예치금 동결 후 입찰자의 최신 동결 포인트 (`frozenBalance`) |
| `fields[7]` | `bidderWalletVersion` | `Long` | 갱신된 입찰자 지갑 버전 번호 |

#### ③ 이전 1위 입찰자 환불 필드 (Outbid)
| 인덱스 | 필드명 | 타입 | 설명 |
| :--- | :--- | :--- | :--- |
| `fields[15]` | `prevBidderId` | `Integer` | 1위 자리에서 밀려난 이전 입찰자 ID (`null` 가능) |
| `fields[23]` | `prevAvailable` | `Long` | 예치금 환불 후 이전 1위의 가용 포인트 |
| `fields[24]` | `prevFrozen` | `Long` | 예치금 반환 후 이전 1위의 동결 포인트 |
| `fields[25]` | `prevWalletVersion` | `Long` | 갱신된 이전 1위의 지갑 버전 번호 |

#### ④ 경매 상태 및 상품 메타데이터 (즉시구매 주문 조립용)
| 인덱스 | 필드명 | 타입 | 설명 |
| :--- | :--- | :--- | :--- |
| `fields[9]` | `closeTime` | `String` | 서버 내부 실제 경매 마감 시각 (ISO-8601) |
| `fields[12]` | `itemId` | `Integer` | 경매 대상 카드 상품 식별자 |
| `fields[13]` | `startPrice` | `Long` | 경매 시작가 |
| `fields[14]` | `bidIncrement` | `Long` | 최소 호가 단위 |
| `fields[16]` | `auctionStatus` | `String` | 경매 상태 (`OPEN`, `ENDING`, `ENDED`) |
| `fields[17]` | `closeTimeExtended` | `Boolean` | 구형 응답 계약 호환 필드. 현재 `bid-accept.lua`에서는 항상 `false`이며 `ENDING` 전이는 별도 스크립트가 담당 |
| `fields[18]~[21]` | `cardInfo` | `String` | 카드명, PSA 등급, 언어, 썸네일 URL |
| `fields[22]` | `sellerId` | `Integer` | 판매자 계정 식별자 |
| `fields[26]` | `estimatedCloseTime` | `String` | UI 화면 노출용 마감 예정 시각 |

---

### 5.2 거부 응답 (`REJECTED`) 사유 코드 명세

검증 실패 시 `REJECTED|{REASON}` 형태로 즉시 반환되며, 스프링 서버에서 매핑된 HTTP 예외로 변환됩니다:

| 사유 코드 (`REASON`) | 원인 및 조건 | 변환 HTTP 응답 |
| :--- | :--- | :--- |
| **`IDEMPOTENCY_CONFLICT`** | 동일 멱등키에 서로 다른 요청 파라미터(입찰가) 전달 | `409 Conflict` |
| **`LOW_PRICE`** | 제시한 입찰가가 최소 호가(`currentPrice + bidIncrement`) 미달 | `400 Bad Request` |
| **`INSUFFICIENT_BALANCE`** | 입찰자의 가용 잔액(`availableBalance`) 부족 | `409 Conflict` |
| **`AMOUNT_LIMIT_EXCEEDED`** | 최종 체결 금액이 `maxBalance` 초과 | `400 Bad Request` |
| **`BALANCE_LIMIT_EXCEEDED`** | 입찰자 지갑의 가용·동결 잔액 합계가 `maxBalance` 초과 | `400 Bad Request` |
| **`SELLER`** | 경매 판매자 본인의 자가 입찰 시도 | `403 Forbidden` |
| **`LEADING_BIDDER`** | 이미 1위를 유지 중인 사용자의 연속 입찰 시도 | `409 Conflict` |
| **`CLOSED`** | 서버 마감 시각(`closeTime`)이 이미 지난 경매 | `400 Bad Request` |
| **`NOT_OPEN`** | 경매 상태가 `OPEN` 또는 `ENDING`이 아님 | `400 Bad Request` |
| **`STATE_MISSING`** | 경매 필수 상태 또는 즉시구매용 카드명이 Redis에 없음 | `400 Bad Request` |

`RedisBidExecutor`는 요청 가격이 상한을 넘는 경우 Lua 실행 전에도 같은 `400 Bad Request`로 차단합니다. `LOW_PRICE`, `CLOSED`, `NOT_OPEN`, `STATE_MISSING`은 Java에서 공통 `INVALID_BID_REQUEST`로 매핑됩니다.

---

## 6. 쓰기 중단 및 장애 발생 시 복구 메커니즘

### 6.1 클라이언트/네트워크 단절 상황
- **단일 스크립트 완결성**: Redis 서버가 계속 동작하는 한, 클라이언트 연결이 중간에 끊어져도 이미 시작된 Lua 스크립트는 다른 명령과 섞이지 않고 끝까지 실행됩니다.
- **멱등성 기반 재조회**: 클라이언트가 타임아웃 등으로 동일 `idempotencyKey`를 재사용하면, 멱등 캐시가 유지된 경우 직전 성공 결과를 반환(`replayed=true`)합니다. 캐시는 24시간 TTL이며 Redis 데이터 유실 시 함께 사라질 수 있습니다.

### 6.2 Redis 프로세스 비정상 종료 (Crash / OOM) 상황
- **원자성과 내구성의 구분**: Lua 원자성은 실행 중 다른 명령이 끼어들거나 비즈니스 검증 실패로 부분 쓰기가 생기는 것을 막지만, Redis 프로세스·노드 장애 이후 데이터 보존까지 보장하지는 않습니다. 내구성은 운영 환경의 Redis AOF/RDB, 복제 및 백업 설정에 의존합니다. 저장소의 로컬 Docker Compose는 AOF나 영속 볼륨을 명시적으로 설정하지 않습니다.
- **DB에 반영된 상태 복원**:
  - [`RedisAuctionStateWarmUp`](file:///Users/hian/java/WEB-TEAM2-2gether/backend/src/main/java/com/dbidding/auction/bid/RedisAuctionStateWarmUp.java)은 기동 시 MySQL에 투영된 활성 경매와 현재 최고 입찰자 지갑을 Redis에 준비합니다.
  - 요청 시 상태가 없으면 `RedisAuctionStateSeeder`와 `RedisWalletStateSeeder`가 해당 경매·사용자 범위의 projection catch-up을 fresh하게 확인한 뒤 배치 코디네이터를 통해 cold seed합니다.
  - DB Inbox에 `PENDING` 또는 `ERROR` 이벤트가 남아 projection이 따라잡지 못한 경우에는 stale한 MySQL 상태를 무조건 seed하지 않고 `STATE_RECOVERY_REQUIRED`로 요청을 차단합니다.
- **아직 DB Inbox에 수신되지 않은 이벤트**: Redis 장애로 Stream과 멱등 캐시가 함께 유실되면, HTTP 승인은 끝났지만 Consumer가 DB Inbox에 기록하지 못한 이벤트를 MySQL만으로 재구성할 수 없습니다. 따라서 이 구간의 승인 내구성을 보장하려면 Redis 영속화·복제 정책이 필요하며, 단순히 “MySQL 기준으로 완전 복원된다”고 볼 수 없습니다.

---


> 이 문서는 AI의 도움을 받아 작성하였습니다.