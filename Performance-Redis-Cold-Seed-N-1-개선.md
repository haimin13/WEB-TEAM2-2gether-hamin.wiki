# 6.5 Redis Cold Seed N+1 개선

## 1. 배경 및 문제 상황
Redis를 실시간 상태 저장소로 사용하면 정상 요청 경로는 빨라질 수 있지만, Redis 재시작이나 Cache Miss 이후 여러 Auction 상태를 다시 읽어오는 Cold Seed 과정에서 DB 접근이 집중될 수 있다.
초기 구현에서는 필요한 Auction마다 개별 조회가 발생해 N+1 형태의 DB 접근이 생길 가능성이 있었다.

---

## 2. 기존 구조의 한계
Cold 상태에서 Auction 여러 개가 동시에 요청되면 각 Auction별로 다음 정보들을 다시 구성해야 했다.
- Auction 기본 상태
- 현재 최고가
- 유효 Bid 상태
- Wallet/Hold 관련 상태
- 목록 정렬에 필요한 파생 값
단순 구현에서는 Auction마다 여러 Query가 반복되어 Redis가 비어 있는 시점에 DB Load가 순간적으로 증가할 수 있었다.
SingleFlight를 같은 Auction ID에 적용하면 동일 Key의 중복 조회는 막을 수 있다. 다만 서로 다른 Auction ID에서 Cold Miss가 동시에 발생하면 N+1 문제는 해결하지 못한다.

---

> 📷 **캡처/그래프 삽입 위치** — Cold miss 수에 따른 Query 수 또는 DB connection 사용량의 전후 비교 그래프를 넣어 주세요.

## 3. 개선 방향
Cold Seed 요청을 짧은 시간 동안 모아 Batch Query로 처리하는 Coordinator를 설계했다.
기본 방향은 다음과 같다.
- 짧은 Window 동안 Seed 요청 수집
- 최대 Batch 크기 제한
- 여러 Auction ID를 한 번에 조회
- 조회 결과를 Redis에 일괄 반영
- 요청자는 자신의 Auction 결과만 반환받음
초기 설계값은 약 5ms Window, 최대 200건 Batch를 기준으로 검토했다.

---

## 4. 개선 구조
```plain text
Cold Miss 요청들
↓
Seed Coordinator
↓
짧은 Window 동안 Auction ID 수집
↓
Batch DB Query
↓
Redis Seed
↓
각 요청 결과 반환
```
이 구조는 Redis를 원장으로 쓰더라도 장애/재시작 시 DB Projection을 이용해 상태를 복원할 수 있게 한다.

---

## 5. 검증 기준
아직 Redis 적용 버전의 최종 부하 테스트가 끝나지 않았으므로 개선 효과를 확정하지 않는다.
9차 테스트에서 다음 항목을 확인한다.
<table header-row=\"true\">
<tr>
<td>항목</td>
<td>확인 기준</td>
</tr>
<tr>
<td>Cold Seed Query 수</td>
<td>Auction 수 대비 Query 증가율 감소</td>
</tr>
<tr>
<td>DB CPU</td>
<td>Cold Start 순간 Spike 여부</td>
</tr>
<tr>
<td>Seed Latency</td>
<td>Batch Window 포함 p95/p99</td>
</tr>
<tr>
<td>Redis Hit/Miss</td>
<td>Seed 이후 Hit 안정화 여부</td>
</tr>
<tr>
<td>Error Rate</td>
<td>Seed 중 요청 실패 여부</td>
</tr>
</table>

---

## 6. 결론
Cold Seed Batch는 Redis 도입으로 생기는 새로운 복구 경로 병목을 방지하기 위한 구조다.
정상 경로에서 Redis를 사용하더라도 재시작/장애 시 DB 접근이 통제되지 않으면 새로운 병목이 생길 수 있기 때문에, Cold Seed도 별도의 성능 경로로 관리한다.
실제 효과는 9차 Redis 적용 테스트에서 검증한다.
> 이 문서는 codex의 도움을 받아 작성하였습니다
