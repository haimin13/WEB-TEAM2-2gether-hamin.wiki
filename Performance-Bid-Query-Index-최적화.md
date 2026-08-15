# 6.4 Bid Query Index 최적화

## 1. 배경 및 문제 상황
Hot Auction 테스트에서 같은 Rate라도 누적 입찰 수가 적은 새 Auction은 안정적으로 처리되지만, 수천 건의 Bid History가 쌓인 오래된 Auction에서는 HikariCP가 빠르게 포화되는 차이가 나타났다.
즉 Row Lock 자체뿐 아니라 **Transaction 안에서 수행되는 Bid 조회 비용이 Lock Hold Time을 늘리는 문제**가 있었다.

---

## 2. 기존 Query 문제
입찰 Transaction에서는 Auction 상태 검증과 함께 최근 입찰/최고가/유효 입찰 조회가 반복됐다.
누적 Bid가 약 7천 건 수준인 Auction에서 EXPLAIN ANALYZE를 확인한 결과, 일부 조회가 많은 Row를 읽고 Filesort까지 수행했다.
### Index 적용 전
<table header-row=\"true\">
<tr>
<td>Query</td>
<td>Rows Examined</td>
<td>Latency</td>
<td>Filesort</td>
</tr>
<tr>
<td>최신 입찰 조회</td>
<td>7,080</td>
<td>7ms</td>
<td>발생</td>
</tr>
<tr>
<td>최고가/조건 조회</td>
<td>7,024</td>
<td>4ms</td>
<td>발생</td>
</tr>
<tr>
<td>상태 조건 조회</td>
<td>7,080</td>
<td>2ms</td>
<td>없음/낮음</td>
</tr>
</table>
기존에는 `auction_id` 단일 인덱스 중심으로 접근해 조건과 정렬을 충분히 커버하지 못했다.

---

> 📷 **캡처/그래프 삽입 위치** — 인덱스 적용 전후 EXPLAIN 결과와 rows examined 비교 캡처를 넣어 주세요.

## 3. 개선 방향
조회 패턴을 기준으로 Composite Index를 추가했다.
`idx_bids_auction_status_amount`
목표는 다음과 같다.
- Auction 단위 검색 범위 축소
- Status 조건 필터링 비용 감소
- Amount 기준 정렬/최고가 탐색 비용 감소
- Filesort 제거
- Transaction 내부 Query 시간 단축

---

## 4. 개선 결과
### EXPLAIN ANALYZE 비교
<table header-row=\"true\">
<tr>
<td>항목</td>
<td>Before</td>
<td>After</td>
</tr>
<tr>
<td>Query 1 Rows Examined</td>
<td>7,080</td>
<td>1</td>
</tr>
<tr>
<td>Query 2 Rows Examined</td>
<td>7,024</td>
<td>3</td>
</tr>
<tr>
<td>Query 3 Rows Examined</td>
<td>7,080</td>
<td>3</td>
</tr>
<tr>
<td>Query 1 Latency</td>
<td>7ms</td>
<td>0ms</td>
</tr>
<tr>
<td>Query 2 Latency</td>
<td>4ms</td>
<td>0ms</td>
</tr>
<tr>
<td>Query 3 Latency</td>
<td>2ms</td>
<td>0ms</td>
</tr>
<tr>
<td>Filesort</td>
<td>발생</td>
<td>제거</td>
</tr>
</table>
0ms는 EXPLAIN ANALYZE 출력 단위에서 반올림된 값이며 실제 실행 시간이 정확히 0이라는 의미는 아니다.
### 동일 Auction / Rate 50 부하 비교
<table header-row=\"true\">
<tr>
<td>지표</td>
<td>Before Index</td>
<td>After Index</td>
<td>변화</td>
</tr>
<tr>
<td>MySQL CPU</td>
<td>1.84\\~1.97 core</td>
<td>0.54 core</td>
<td>약 71\\~73% 감소</td>
</tr>
<tr>
<td>Hikari Active</td>
<td>30</td>
<td>2</td>
<td>약 93% 감소</td>
</tr>
<tr>
<td>Hikari Pending</td>
<td>20</td>
<td>0</td>
<td>대기 제거</td>
</tr>
<tr>
<td>Median Latency</td>
<td>기존 포화 구간</td>
<td>78.8ms</td>
<td>정상화</td>
</tr>
</table>
해당 테스트 보고서에는 동일 조건의 정확한 Stage별 p95/p99가 없으므로 그 값은 임의로 작성하지 않는다.

---

## 5. 원인 분석
Index 적용 전에는 많은 Bid Row를 읽고 정렬하는 시간이 Transaction 내부에 포함됐다.
```plain text
Bid History 증가
↓
조회/정렬 비용 증가
↓
Transaction 실행 시간 증가
↓
Auction Row Lock 보유 시간 증가
↓
후속 입찰 Lock Wait 증가
↓
Hikari Connection 점유 증가
```
Composite Index는 이 중 **Transaction 내부 조회 비용**을 줄였다.
하지만 하나의 Auction 상태를 DB Row Lock으로 직렬화하는 논리적 구조 자체를 없애지는 못한다.

---

## 6. 결론 및 다음 검증
Composite Index를 통해 누적 Bid History가 Lock 병목을 증폭시키는 문제는 크게 완화했다.
다만 Hot Auction의 상태 갱신을 MySQL Row Lock으로 직렬화하는 구조는 여전히 남아 있다. 이후 Redis Atomic State Update 구조로 Hot Path를 옮긴 뒤, 9차 테스트에서 같은 Stage 기준으로 다시 비교한다.
> 이 문서는 codex의 도움을 받아 작성하였습니다
