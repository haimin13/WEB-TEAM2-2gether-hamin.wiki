# 6.6 Auction 목록 ZSET 최적화

## 1. 배경 및 문제 상황
Auction 목록은 단순 조회가 아니라 여러 정렬 기준을 지원해야 했다.
기존에는 종료 시각 기준 ZSET에서 후보를 넓게 가져온 뒤 각 Auction Hash를 읽고 Java에서 다시 정렬하거나 Cursor를 계산하는 방식이 포함됐다.
Auction 수가 늘어나면 다음 비용이 커진다.
- 후보 Auction Hash 다건 조회
- Java 정렬 비용
- Cursor 이후 위치 탐색
- 가격/입찰수/변동률 등 정렬 기준별 반복 계산

---

## 2. 개선 목표
목록 조회에서 애플리케이션이 전체 후보를 읽고 재정렬하지 않도록, **정렬 기준 자체를 Redis Index로 유지**하는 방향을 선택했다.
정렬 축은 다음과 같이 분리한다.
- 종료 임박순
- 입찰 수
- 현재 가격
- 가격 변동률
- 등록/오픈 시각

---

> 📷 **캡처/그래프 삽입 위치** — 전체 조회·정렬 방식과 ZSET 범위 조회 방식의 흐름을 비교한 다이어그램을 넣어 주세요.

## 3. 개선 구조
정렬 기준별 ZSET을 유지한다.
```plain text
auction:close-time
auction:bid-count
auction:price
auction:change-rate
auction:open-time
```
Auction 상태가 변경될 때 관련 Score도 함께 갱신한다.
실시간 입찰처럼 여러 값이 동시에 바뀌는 경로에서는 Lua Script를 사용해 Hash 상태와 Index 갱신을 하나의 Redis Atomic Operation으로 묶는다.

---

## 4. Cursor와 동점 처리
Redis ZSET Score는 Double 기반이므로 모든 정렬 조건을 하나의 Composite Score에 억지로 넣으면 정밀도 문제가 생길 수 있다.
따라서 Cursor는 다음처럼 처리한다.
1. 현재 Cursor Score까지 ZSET에서 탐색
2. 경계 Score와 같은 항목을 추가 조회
3. Auction ID 등 안정적인 Tie-breaker로 최종 순서 결정
이 방식으로 Score가 같은 Auction이 페이지 경계에서 누락되거나 중복되는 일을 줄인다.

---

## 5. Redis에서 처리하지 않는 조건
모든 필터를 Redis Index로 만들지는 않는다.
검색 빈도와 Cardinality를 고려해 다음 조건은 후보 조회 후 Application Layer에서 처리한다.
- Keyword
- PSA 여부/번호 조건
- 일부 Status 조합
Index가 너무 많아지면 입찰/상태 변경 시 쓰기 비용과 메모리 사용량이 증가하기 때문이다.

---

## 6. 검증 기준
Redis 적용 최종 테스트가 아직 수행되지 않았으므로 성능 개선 수치를 확정하지 않는다.
9차에서 다음을 비교한다.
<table header-row=\"true\">
<tr>
<td>항목</td>
<td>기존 구조</td>
<td>ZSET 구조</td>
</tr>
<tr>
<td>목록 p95/p99</td>
<td>추후 비교</td>
<td>추후 입력</td>
</tr>
<tr>
<td>Redis command 수</td>
<td>추후 비교</td>
<td>추후 입력</td>
</tr>
<tr>
<td>Backend CPU</td>
<td>추후 비교</td>
<td>추후 입력</td>
</tr>
<tr>
<td>DB Query</td>
<td>기존 DB/혼합 경로</td>
<td>감소 여부 확인</td>
</tr>
<tr>
<td>Cursor 정확성</td>
<td>기능 테스트</td>
<td>기능 테스트</td>
</tr>
</table>

---

## 7. 결론
목록 정렬은 조회 시점에 계산하는 것이 아니라 상태 변경 시 Index를 함께 유지하는 구조로 변경했다.
다만 ZSET 구조가 실제 Backend CPU와 목록 latency를 얼마나 줄이는지는 9차 Redis 적용 테스트 이후 확정한다.
> 이 문서는 codex의 도움을 받아 작성하였습니다
