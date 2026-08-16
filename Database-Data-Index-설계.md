# 8.8 Index 설계

아래 실행계획은 로컬 DB(MySQL 8.4.10, 이 저장소 스키마 기준)에서 직접 `EXPLAIN`한 결과다. 인덱스 도입 전 상태는 실제로 인덱스를 지우지 않고 `IGNORE INDEX`로 재현해, 있을 때/없을 때를 같은 쿼리·같은 데이터로 나란히 비교했다.

## bids — LEADING 최고가 조회 (`auction_id, status`)

`DbBidExecutor`가 `auctions FOR UPDATE` 락을 쥔 채 호출하는 최고가 조회 쿼리다.

```text
EXPLAIN SELECT * FROM bids WHERE auction_id = ? AND status = 'LEADING'
  ORDER BY bid_price DESC, created_at LIMIT 1;

인덱스 있음:  key: idx_bids_auction_status         rows: 1   Extra: Using filesort
인덱스 없음:  key: idx_bids_auction_id,idx_bids_status (index_merge)
              Extra: Using intersect(...); Using where; Using filesort
```

복합 인덱스가 있으면 `type: ref`로 바로 해당 행에 접근한다. 없으면 옵티마이저가 두 단일 인덱스를 `index_merge`로 교차시켜 결과는 맞게 찾아내지만, 인덱스 두 개를 각각 스캔하는 비용이 추가된다.

## bids — 입찰 내역 페이지네이션 (`auction_id, created_at DESC, id DESC`)

```text
EXPLAIN SELECT * FROM bids WHERE auction_id = ?
  ORDER BY created_at DESC, id DESC LIMIT 20;

인덱스 있음:  key: idx_bids_auction_created   Extra: (없음)
인덱스 없음:  key: idx_bids_auction_id        Extra: Using filesort
```

정렬 컬럼을 인덱스에 그대로 넣었기 때문에, 결과 반환 순서가 이미 인덱스 순서와 일치해 별도 정렬 단계 자체가 사라진다.

## 히스토리 — 부하테스트로 처음 발견한 문제 (이슈 #410)

이 두 인덱스는 t4g.micro(2vCPU) 재현 부하 테스트 중 발견됐다. 누적 입찰 7,000여 건짜리 경매 하나에 RATE=50 이상 부하를 주자 HikariCP 커넥션 풀이 완전히 고갈되고 MySQL CPU가 포화됐는데, 입찰이 없는 신규 경매는 같은 부하에서 깨끗했다. 원인은 위 실행계획과 동일했다 — `status`/`created_at`이 인덱스에 없어 경매의 모든 입찰을 긁어모은 뒤 메모리에서 정렬하고 있었다.

`Bid.markOutbid()`/`markWon()` 로직상 `status='LEADING'`인 row는 경매당 항상 0개 아니면 1개다 — 그래서 정렬 자체보다 "동등 조건에 인덱스가 없어 정렬할 필요조차 없는 후보를 긁어모으는 것"이 근본 원인이었다. 이 쿼리는 `auctions FOR UPDATE` 락을 쥔 트랜잭션 안에서 실행되므로, 이 지연은 곧 락 보유 시간 증가로 이어져 다른 요청의 대기를 늘렸다.

인덱스 적용 후 재검증에서는 HikariCP 고갈이 사라지고 MySQL CPU가 크게 낮아졌으며, 안전 처리량 상한도 크게 올라갔다. 이후 병목은 DB가 아니라 backend CPU(SSE 브로드캐스트)로 넘어갔다 — [6.4 SSE Fan-out 병목과 개선](6.4-SSE-Fan-out-병목과-개선) 참고.

기존 `idx_bids_auction_price(auction_id, bid_price)`는 이 두 인덱스 도입 후 안 쓰이게 되어 제거했다 — `bid_price`는 결과가 어차피 0~1건이라 정렬 컬럼으로 인덱스에 넣을 이유가 없었다.

## auctions — 상태 필터 + 정렬 3종

목록 화면의 세 정렬 기준(최신순/인기순/가격순) 모두 `status` 필터와 정렬 컬럼이 같은 복합 인덱스 안에 있어, 인덱스를 순서대로 읽는 것만으로 필터+정렬이 동시에 끝난다(`type: ref`, 추가 정렬 단계 없음).

`idx_auctions_item_status (item_id, status)`로 특정 카드의 활성 경매 수를 셀 때는 `COUNT(*)`만 필요해 인덱스만 읽고 실제 row에는 접근하지 않는다(커버링 인덱스).

마감 스케줄러의 due-auction 스캔(`status IN (OPEN, ENDING) AND close_time <= NOW() ORDER BY close_time, id`)은 예상과 달리 정렬 단계가 완전히 사라지지 않는다 — `status IN (...)`이 두 값에 걸친 조건이라, 각 상태 구간 안에서는 `close_time` 순서를 타지만 두 구간을 합친 전체 순서·`id` tie-break까지는 인덱스 하나로 보장되지 않기 때문이다. 다만 스캔량 자체가 이미 매우 작아 실질적인 성능 문제로 이어지지는 않는다 — 인덱스가 있어도 정렬이 항상 사라지는 건 아니라는 사례로 남겨둔다.

## item_daily_statistics — 날짜 범위 조회는 조건에 따라 인덱스를 안 탈 수도 있다

`item_id` 없이 넓은 날짜 범위만 걸면(시장 전체 집계 패턴) 옵티마이저가 인덱스 대신 풀스캔을 택한다 — 이 테이블의 데이터는 날짜가 거의 고르게 분포돼 있어, 한 달 범위가 사실상 테이블 전체에 가깝기 때문이다. 인덱스 설계가 잘못된 게 아니라, "날짜 범위가 테이블 대부분을 차지하는 조회"에는 애초에 안 맞는 쓰임이라는 뜻이다.

`item_id` 동등 조건을 함께 걸면(카드 상세의 최근 30일 조회) 곧바로 `(item_id, statistics_date)` 유니크 인덱스로 좁혀진다 — 이 인덱스가 실제로 겨냥한 쓰임이다. 홈 화면의 시장 전체 집계는 애초에 `item_id`가 없는 별도 테이블(`market_daily_statistics`, [8.6](Database-Data-Card-Statistics))로 분리돼 있어 이 문제를 피해간다.

## notification — 복구 배치의 배치 존재 확인

`bid_id IN (...)` 배치 조회는 `idx_notification_bid_id` 하나로 커버링 인덱스 조회가 된다 — `NotificationReconciliationService`가 복구 대상 존재 여부를 배치로 확인할 때 실제로 타는 경로다.

## 일반 원칙

1. **동등(equality) 필터를 정렬 필요 여부보다 먼저 판단한다.** 정렬 대상 자체가 0~1건이면 정렬 컬럼을 인덱스에 넣는 건 낭비다.
2. **정렬이 실제로 여러 건에 걸쳐 필요할 때만 정렬 컬럼(+안정적 tie-breaker)을 인덱스에 포함한다.**
3. **복합 인덱스 컬럼 순서 = 동등 조건 컬럼 → 정렬/범위 컬럼 → 안정적 tie-breaker(id) 순.**
4. **트랜잭션(락) 내부에서 실행되는 쿼리의 비용은 우선순위가 더 높다** — 그 비용이 곧 락 보유 시간이라 다른 요청의 대기로 직결되기 때문이다.
5. **`EXPLAIN`의 `rows`/`Extra` 변화를 개선 전후 비교 지표로 삼는다**, 추측으로 인덱스를 추가하지 않는다.
6. **인덱스가 있어도 옵티마이저가 항상 쓰는 건 아니다** — `status IN (...)`처럼 여러 값에 걸친 조건, 테이블 대부분을 차지하는 범위 조회처럼 선택도가 낮으면 인덱스를 건너뛰거나 filesort가 남을 수 있다.
7. **불필요해진 인덱스는 정리한다** — 새 인덱스가 기존 인덱스를 완전히 대체하면 쓰기 비용/유지비 절감을 위해 제거한다.
8. **선두 컬럼이 같은 유니크 인덱스와 단일 컬럼 인덱스가 공존하면, 단일 컬럼 인덱스는 실제로 거의 선택되지 않을 수 있다** — `auctions`/`notification`에서 각각 실측으로 확인된 패턴([8.3](Database-Data-Auction-Bid), [8.7](Database-Data-Notification) 참고). 인덱스를 추가했다고 그 인덱스가 쓰인다는 보장은 없다.

## 도메인별 복합 인덱스 요약

| 인덱스 | 컬럼 순서 | 지원하는 쿼리 패턴 |
|---|---|---|
| `idx_auctions_status_open_time_id` | status, open_time DESC, id DESC | 상태 필터 + 최신순 목록 |
| `idx_auctions_status_bid_count_id` | status, bid_count DESC, id DESC | 상태 필터 + 입찰수 인기순 |
| `idx_auctions_status_current_price` | status, current_price | 상태 필터 + 가격순 |
| `idx_auctions_item_status` | item_id, status | 특정 카드의 활성 경매 수 카운트(커버링) |
| `idx_auctions_status_close_time` | status, close_time | 마감 스케줄러 due-auction 스캔(filesort는 일부 남음) |
| `idx_bids_auction_status` | auction_id, status | 경매의 LEADING 입찰 단건 조회(락 안에서 실행) |
| `idx_bids_auction_created` | auction_id, created_at DESC, id DESC | 경매별 입찰 타임라인/페이지네이션 |
| `idx_item_daily_statistics_date_item` | statistics_date, item_id | 날짜 범위 통계 조회(단, `item_id` 없이 넓은 범위면 풀스캔이 나을 수 있음) |
| `uk_item_daily_statistics_item_date` | item_id, statistics_date | 카드 1개 기준 최근 N일 조회 |
| `idx_notification_bid_id` | bid_id | 복구 배치의 `bid_id IN (...)` 배치 존재 확인(커버링) |

> 이 문서는 claude의 도움을 받아 작성되었습니다.
