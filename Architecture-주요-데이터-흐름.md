가장 복잡하고 여러 절(3·4·5·8)에 걸쳐 있는 흐름인 **입찰 1건 처리**를 예로, 요청이 들어와서 다른 접속자 화면까지 반영되는 전체 경로를 정리한다. `redis` 프로필(운영) 기준이다.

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

> 이 문서는 claude의 도움을 받아 작성되었습니다.
