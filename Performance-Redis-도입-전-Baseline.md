# 6.2 Redis 도입 전 Baseline

## 1. 배경 및 문제 상황
초기 입찰 구조는 MySQL Transaction을 중심으로 경매 상태, 지갑, 입찰 이력을 처리했다. 첫 부하 테스트의 목적은 최대 처리량을 찾는 것이었지만, 테스트가 반복될수록 하나의 병목이 아니라 DB Lock, Connection Pool, SSE, JVM Memory가 서로 다른 구간에서 순차적으로 드러났다.
이 페이지는 Redis 적용 전 1\\~8차 테스트에서 **문제를 어떤 실험으로 좁혀 갔는지** 정리한 Baseline 문서다.

---

## 2. 테스트 환경
초기 공통 환경은 다음과 같다.
<table header-row=\"true\">
<tr>
<td>항목</td>
<td>내용</td>
</tr>
<tr>
<td>Backend</td>
<td>Spring Boot / Java 21</td>
</tr>
<tr>
<td>CPU</td>
<td>2 Core</td>
</tr>
<tr>
<td>RAM</td>
<td>약 1GB</td>
</tr>
<tr>
<td>Swap</td>
<td>3GB</td>
</tr>
<tr>
<td>Database</td>
<td>MySQL 8.4</td>
</tr>
<tr>
<td>Monitoring</td>
<td>Prometheus / Grafana</td>
</tr>
<tr>
<td>Load Test</td>
<td>k6</td>
</tr>
</table>
라운드가 진행되면서 HikariCP, Tomcat connection, SSE executor, Virtual Thread, RAM/Heap 설정은 단계적으로 변경됐다.

---

> 📷 **캡처/그래프 삽입 위치** — 1~8차 테스트에서 병목이 어떻게 이동했는지 보여 주는 라운드별 지표 그래프를 넣어 주세요.

## 3. 테스트 Timeline
### 1차 — DB / Connection Pool 병목 발견
QPS 50, 150, 300으로 테스트했다.
<table header-row=\"true\">
<tr>
<td>목표 QPS</td>
<td>실제 iter/s</td>
<td>GET p95</td>
<td>POST p95</td>
<td>Iteration p95</td>
<td>최대 VU</td>
</tr>
<tr>
<td>50</td>
<td>49.70</td>
<td>2.38s</td>
<td>2.29s</td>
<td>4.99s</td>
<td>302</td>
</tr>
<tr>
<td>150</td>
<td>93.46</td>
<td>7.21s</td>
<td>6.84s</td>
<td>12.84s</td>
<td>800</td>
</tr>
<tr>
<td>300</td>
<td>94.29</td>
<td>7.14s</td>
<td>6.98s</td>
<td>13.77s</td>
<td>800</td>
</tr>
</table>
150과 300에서 실제 처리량이 약 94 iter/s 부근에서 정체됐고 최대 VU 800에 도달했다. 서버에서는 HikariCP 10개 connection이 모두 사용되고 pending이 약 200까지 증가했다.
당시에는 Wallet/Auction 재조회, 단일 계정 Wallet Lock, 작은 Connection Pool 등을 주요 후보로 보았다.
### 2차 — SSE 연결과 Broadcast 병목 분리
입찰 Rate 50을 고정하고 SSE 사용자 수를 100 → 200 → 300 → 500으로 증가시켰다.
500명 수준에서는 사용자당 두 SSE 채널 때문에 약 1,000개의 장기 연결이 필요했고, FD 제한과 Tomcat `max-connections=1000` 설정도 함께 문제로 드러났다.
동일 500 VU 조건에서 SSE 전용 executor 적용 전후를 비교했을 때 전체 k6 p95는 약 8s → 789ms로 감소했고 SSE 처리량은 약 261/s → 1,475/s로 증가했다. 단, 당시 `http_req_duration`에는 장기 SSE 요청이 함께 섞여 있어 이를 곧바로 입찰 API latency 개선으로 해석하지 않는다.
### 3\\~4차 — Hot Auction Row Lock을 구조적 병목으로 확정
SSE를 제거한 Bid-only 시나리오와 단일 Hot Auction 시나리오를 사용해 DB 병목을 분리했다.
단일 Hot Auction에서는 성공한 입찰 POST 자체는 p95 149ms 수준이었지만, bid-context/목록/상세 GET은 약 25\\~30초까지 지연됐다.
Prometheus 교차검증에서는 Hikari Active가 30으로 포화되고 Pending이 20 이상 발생했으며 MySQL row lock wait가 크게 증가했다.
로컬의 충분한 CPU/RAM 환경에서도 같은 구조로 QPS 150부터 Hikari/Tomcat이 포화되어, EC2 사양이 아니라 동일 Auction Row Lock을 기다리는 Transaction들이 Connection을 점유하는 구조가 핵심 원인임을 확인했다.
### 5차 — Virtual Thread 적용 실패와 OOM
Virtual Thread 프로필 오타로 실제 적용되지 않았고, notification recovery scheduler의 과도한 로드와 작은 물리 메모리가 겹치며 OOM이 발생했다.
1000-tier 실패율은 82.68\\~98.38%였고 3회 중 2회 OOM이 발생했다.
### 6차 — Virtual Thread 적용 + Scheduler 비활성화
Virtual Thread가 정상 적용됐고 문제가 확인된 scheduler를 동시에 비활성화했다.
1000-tier 실패율은 12.65%까지 내려갔고 OOM 없이 완주했지만, 두 변수를 동시에 변경했기 때문에 개선분을 Virtual Thread 단독 효과로 보지 않는다.
### 7차 — GC / Swap 원인 추적
같은 903MB RAM 환경에서 다시 높은 실패율이 나타났고 Full GC 4회가 발생했다. GC pause와 major page fault, swap thrashing이 겹치는 패턴을 확인하면서 병목이 JVM Heap만의 문제가 아니라 **물리 RAM 부족**과 관련 있음을 확인했다.
### 8차 — RAM / Heap 증설 검증
RAM을 약 1.8GiB로 늘리고 Heap을 재조정했다.
1000-tier 실패율은 9.30%, Full GC는 전체 세션 0회가 되었고 pure250 기준 swap-in도 약 339.4 page/s → 4.1 page/s로 크게 감소했다.
하지만 단일 Hot Auction에서는 여전히 매우 높은 latency가 남아 있어 JVM 안정화와 DB Lock 병목은 별개의 문제임을 다시 확인했다.

---

## 4. Redis 도입 전 확정된 병목
<table header-row=\"true\">
<tr>
<td>영역</td>
<td>확인된 문제</td>
<td>근거</td>
</tr>
<tr>
<td>Database</td>
<td>단일 Hot Auction Row Lock 직렬화</td>
<td>Row lock wait / Hikari pending / Hot Auction latency</td>
</tr>
<tr>
<td>Query</td>
<td>누적 Bid History 조회 비용</td>
<td>오래된 Auction에서 같은 Rate에도 성능 악화</td>
</tr>
<tr>
<td>SSE</td>
<td>Broadcast Fan-out과 장기 연결 비용</td>
<td>Executor 전후 비교 / 연결 수 증가 테스트</td>
</tr>
<tr>
<td>JVM / OS</td>
<td>작은 RAM에서 GC + Swap Thrashing</td>
<td>7차 GC/OS 지표, 8차 RAM 증설 비교</td>
</tr>
</table>

---

## 5. Redis 적용 전 Baseline의 의미
1\\~8차를 통해 MySQL 중심 구조에서 어떤 병목이 존재하는지는 충분히 확인했다. 다만 Redis 기반 실시간 상태 구조가 실제로 이 병목을 얼마나 줄이는지는 아직 검증되지 않았다.
9차 테스트에서는 같은 Stage와 Hot Auction/SSE 시나리오로 다음을 확인한다.
- DB Hot Path가 실제로 줄었는가
- Hikari Pending이 감소했는가
- Stage별 p95/p99가 개선됐는가
- 병목이 Redis CPU, Backend CPU, SSE 등 다른 계층으로 이동하지 않았는가
> **최종 성능 개선 수치는 9차 Redis 적용 테스트 후 확정한다.**
> 이 문서는 codex의 도움을 받아 작성하였습니다
