# 8.6 Card / Statistics

카드 카탈로그(`card_sets`/`card_metadata`)와 시세 통계 3계층(`item_statistics`/`item_daily_statistics`/`market_daily_statistics`), 그리고 PSA 인증 관련 테이블을 다룬다.

## 카드 카탈로그 — 등급은 카드 메타데이터에 귀속

`card_metadata`는 `card_sets`에 대한 `@ManyToOne`과 `name`/`language`/`psaGrade`/`rarity`/`imagePath`/`issuedYear`/`cardNumber`를 갖는다. **"리자몽 PSA10"과 "리자몽 PSA9"는 서로 다른 `card_metadata` row다** — 등급이 다르면 다른 카탈로그 항목으로 취급하는 게 처음부터 의도된 설계다([notes/erd-review.md](../erd-review.md) 2절 확인 후 정정된 결론). 이 전제라면 `item_statistics.item_id`가 `card_metadata.id`(이미 등급별로 분리된 단위)를 참조하는 것도 문제없다 — "등급이 섞여서 평균이 왜곡된다"는 초기 우려는 철회됐다.

`auctions`에도 `psa_certification`/`self_grade`/`psa_verified` 컬럼이 있지만, 이는 카탈로그 등급을 대체하는 게 아니라 **그 리스팅(listing) 시점의 판매자 인증 주장**이다 — 경매 등록 시 `request.psaGrade()`가 `card.psaGrade()`와 정규화 후 일치하는지 검증하는 용도다.

**초기 ERD 제안과의 차이**: `erd-review.md`는 단일 `grade` 컬럼을 `grade_type`/`grade_value`/`psa_cert_number`/`population` 4개로 쪼개자고 제안했지만, 최종 스키마는 여전히 단일 `psa_grade VARCHAR(15)` 컬럼 하나만 갖는다 — 4컬럼 분리는 적용되지 않았다. 자가등급은 `auctions.self_grade`에, population은 저장 컬럼 없이 요청 시점에 계산된다.

## PSA 인증 — 두 개의 서로 다른 시도

**실제 PSA Open API 연동(스코프 제외, 2026-08-09)**: 설계까지 진행했으나 실제 PSA API가 유료 구독이 필요해 기능 자체를 하지 않기로 결정하고 브랜치를 폐기했다. 

**Fixture 기반 조회(구현·유지, 이후 추가)**: 이후 더 작은 범위로 다시 구현했다 — 실제 API 없이도 판매 등록 폼에서 "그럴듯한" 인증번호를 입력하면 카드 정보(이름/세트/등급/발행년도/카드번호)를 자동 채워주는 기능이다. `psa_certification_fixtures(certification_number UNIQUE, item_id → card_metadata)`는 등급/population 등 자체 컬럼을 갖지 않는다 — 항상 `card_metadata.psa_grade`를 그대로 참조해서, 응답이 카탈로그 등급이나 `AuctionCommandService`의 검증 로직과 어긋날 수 없게 설계했다. `population`은 저장하지 않고 인증번호의 결정적 해시로 매번 계산한다. 즉 **일반/구독 기반 PSA 조회는 취소됐지만, 이 fixture 기반 데모 조회 기능은 현재도 살아있는 코드**다

## 시세 통계 3계층

| 테이블 | 그레인 | 역할 |
|---|---|---|
| `item_daily_statistics` | 카드 × 일자(유니크) | 그 카드의 하루치 확정 결과(최근가/평균/최저/최고, 실제 입찰수·종료경매수). 거래 없는 날도 row는 생성(`price=null`, count=0)해 차트에 공백이 없게 한다 |
| `item_statistics` | 카드당 1행(PK=item_id) | 30일 롤링 스냅샷(`*_30d` + `wishlist_count` + 일/주/월 변동률) — 카드 목록/상세 요약이 즉시 읽는 캐시성 테이블 |
| `market_daily_statistics` | 일자당 1행(PK) | 전 카드 합산 시장 지표 — 홈 화면 "최근 30일 경매가·입찰량" 위젯 전용, 매번 재집계하지 않도록 미리 계산된 어제자 값 |

**어떤 화면이 무엇을 읽는가**: 카드 목록/상세 요약 헤더 → `item_statistics`. 카드 상세 가격 그래프(일별 히스토리) → `item_daily_statistics`. 홈 "가격 변동 TOP5" → `item_daily_statistics`(최근 두 유효 거래일 비교, `latest_price`가 null/0인 날은 제외하고 `average_price`로 대체하지 않음). 홈 "최근 30일 경매가·입찰량" → `market_daily_statistics`. 홈 "경매 인사이트"는 통계 테이블을 전혀 거치지 않고 `auctions`를 실시간으로 직접 집계 조회한다(`AuctionInsightQueryRepository.aggregateOpenAuctionInsight()`) — 실시간성이 필요해 배치 대상에서 제외됐다. 대상은 `status = OPEN AND estimatedCloseTime > now`뿐이다(`ENDING`은 제외) — 전체 경매 수, 시작가 대비 오른 경매 수/평균 상승률, 입찰이 하나라도 있는 경매 수 4개를 한 쿼리로 집계한다.

`item_id` 없이 넓은 날짜 범위만으로 `item_daily_statistics`를 조회하면(시장 전체 집계 쪽 패턴) 옵티마이저가 인덱스 대신 풀스캔을 택한다 — 날짜 범위가 테이블 대부분을 차지해서다. `item_id`를 함께 걸면(카드 상세 쪽 패턴) 곧바로 `uk_item_daily_statistics_item_date`로 좁혀진다. 상세는 [8.8](8.8-Index-설계.md) 참고.

## 배치 — 새벽 00:10 KST, ShedLock으로 중복 실행 방지

```java
@Scheduled(cron = "0 10 0 * * *", zone = "Asia/Seoul")
@SchedulerLock(name = "daily-statistic-aggregation", lockAtLeastFor = "PT1M", lockAtMostFor = "PT30M")
```

앱 시작 시(`ApplicationReadyEvent`) 캐치업 실행도 **같은 락 이름**을 공유한다 — 재시작 캐치업과 다른 인스턴스의 00:10 크론이 겹쳐도 이중 실행되지 않게 하려는 의도다. 캐치업은 `market_daily_statistics`의 마지막 날짜+1부터 어제까지 하루씩 순회하며 실행하고, 실패하면 그 지점에서 멈춰 다음 실행이 그 날짜부터 다시 시도한다. 하루치 집계(`aggregate(date)`)는 4단계: `item_daily_statistics` upsert → `market_daily_statistics` upsert → `item_statistics`의 30일 롤링 재계산(`date-29`~`date`) → 일/주/월 변동률 재계산(`date-1`/`date-7`/`date-30` 대비). 날짜 경계는 전부 `Asia/Seoul` 기준이고, 미확정인 "오늘"은 항상 집계 대상에서 제외한다.


## 인덱스

- `idx_item_statistics_latest_price (latest_price)` — 카드 목록의 "가격순" 정렬. 인덱스를 역순으로 읽기만 해서 별도 정렬 단계가 없다(MySQL 8의 backward index scan).
- `idx_item_statistics_daily_change_rate (daily_change_rate)` — 스냅샷 테이블에서의 변동률 정렬/필터. 동일하게 정렬 단계 없이 인덱스만으로 처리된다.
- `idx_item_daily_statistics_date_item (statistics_date, item_id)` — 날짜 범위로 먼저 좁히는 조회(홈 위젯/TOP5)에 맞춰 날짜를 선두에 둠. 위에서 설명했듯 `item_id` 없이 넓은 범위만 걸면 옵티마이저가 이 인덱스 대신 풀스캔을 택할 수 있다.
- `uk_item_daily_statistics_item_date (item_id, statistics_date)` — 카드당 하루 1행 제약이면서 동시에 카드 상세의 "이 카드의 최근 N일" 조회도 지원.
- `market_daily_statistics`는 PK(`statistics_date`) 외 별도 인덱스가 없다 — 항상 날짜/날짜범위로만 조회되기 때문에 PK로 충분.
- `idx_card_metadata_card_set_id`/`idx_card_metadata_name` — 세트별 카드 목록, 이름 검색(`LIKE '접두어%'`)을 각각 지원한다.

> 이 문서는 claude의 도움을 받아 작성되었습니다.
