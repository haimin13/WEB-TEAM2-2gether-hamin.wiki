# 6.3 DB Lock / Connection Pool 병목

## 1. 배경 및 문제 상황
초기 부하 테스트에서는 HikariCP Connection Pool 고갈이 가장 먼저 눈에 띄었다. 하지만 Connection Pool 자체가 원인인지, 더 앞단의 DB Lock과 Transaction 체류 시간이 원인인지 분리할 필요가 있었다.
특히 실시간 경매는 특정 Auction 하나에 입찰이 집중될 수 있으므로, 동일 Row에 대한 `SELECT ... FOR UPDATE`가 병목의 핵심 후보였다.

---

## 2. 테스트 환경 및 조건
3\\~4차에서는 SSE 영향을 제거한 Bid-only / Hot Auction 시나리오를 사용했다.
- 여러 Auction 분산 부하
- 하나의 Auction에 집중한 Hot Auction
- 로컬의 충분한 CPU/RAM 환경에서 동일 Hikari/Tomcat 설정 재현
- Connection Pool 30/50 계열과 100/100 확장 비교
목적은 **인프라 스펙 부족과 DB Lock 구조 문제를 분리**하는 것이었다.

---

> 📷 **캡처/그래프 삽입 위치** — Hikari Active/Pending, MySQL Lock Wait, API p95를 같은 시간축에 둔 Grafana 그래프를 넣어 주세요.

## 3. 테스트 결과
### 3.1 3차 Hot Auction k6 결과
<table header-row=\"true\">
<tr>
<td>항목</td>
<td>p95</td>
</tr>
<tr>
<td>POST 입찰 성공(201)</td>
<td>149ms</td>
</tr>
<tr>
<td>GET bid-context</td>
<td>26,105ms</td>
</tr>
<tr>
<td>GET 경매 목록</td>
<td>25,595ms</td>
</tr>
<tr>
<td>GET 경매 상세</td>
<td>29,572ms</td>
</tr>
</table>
성공한 입찰 POST 자체는 비교적 빠른데 조회 API가 25\\~30초까지 느려지는 현상이 발생했다.
단순히 \"입찰 로직이 느리다\"고 설명하기 어려운 결과였다.
### 3.2 Prometheus 교차검증
<table header-row=\"true\">
<tr>
<td>지표</td>
<td>3차 단일 Hot Auction</td>
<td>4차 단일 Hot Auction</td>
</tr>
<tr>
<td>Hikari Active max</td>
<td>30</td>
<td>30</td>
</tr>
<tr>
<td>Hikari Pending max</td>
<td>22</td>
<td>21</td>
</tr>
<tr>
<td>MySQL threads_running stage avg max</td>
<td>26.0</td>
<td>21.88</td>
</tr>
<tr>
<td>InnoDB row lock waits delta stage max</td>
<td>1,971</td>
<td>1,536</td>
</tr>
<tr>
<td>Backend process CPU stage avg max</td>
<td>약 30%</td>
<td>약 23%</td>
</tr>
</table>
CPU가 포화되지 않았는데도 Hikari와 DB Lock 관련 지표가 포화됐다.
`row lock time delta`는 개별 요청 latency가 아니라 Stage 동안 증가한 MySQL 누적 Lock Wait Time이므로, k6 latency와 함께 상관관계를 보는 용도로만 사용한다.
### 3.3 로컬 대조실험
충분한 CPU/RAM 환경에서도 QPS 150부터 Hikari와 Tomcat이 동시에 포화됐다.
<table header-row=\"true\">
<tr>
<td>QPS</td>
<td>Hikari Active avg/max</td>
<td>Hikari Pending avg/max</td>
<td>Tomcat Busy avg/max</td>
<td>CPU avg</td>
<td>Avg latency</td>
</tr>
<tr>
<td>50</td>
<td>2.2 / 20</td>
<td>0 / 0</td>
<td>2.2 / 20</td>
<td>4.1%</td>
<td>32.4ms</td>
</tr>
<tr>
<td>100</td>
<td>8.1 / 30</td>
<td>3.3 / 21</td>
<td>11.4 / 50</td>
<td>4.8%</td>
<td>127.1ms</td>
</tr>
<tr>
<td>150</td>
<td>30 / 30</td>
<td>20 / 21</td>
<td>50 / 50</td>
<td>6.0%</td>
<td>508.3ms</td>
</tr>
<tr>
<td>200</td>
<td>30 / 30</td>
<td>19.9 / 21</td>
<td>50 / 50</td>
<td>6.2%</td>
<td>501.8ms</td>
</tr>
<tr>
<td>300</td>
<td>30 / 30</td>
<td>19.9 / 21</td>
<td>50 / 50</td>
<td>6.2%</td>
<td>494.5ms</td>
</tr>
<tr>
<td>400</td>
<td>30 / 30</td>
<td>19.9 / 21</td>
<td>50 / 50</td>
<td>6.4%</td>
<td>494.6ms</td>
</tr>
</table>
QPS 150부터 CPU는 약 6% 수준인데 Connection/Thread Pool은 이미 포화됐다.

---

## 4. 병목 원인 분석
실제 대기 Query는 특정 Auction PK에 대한 `FOR UPDATE` Record Lock으로 확인됐다. Gap Lock이나 광범위 Lock보다 동일 Auction Row의 순수 직렬화가 핵심이었다.
```plain text
특정 Auction에 입찰 집중
↓
동일 Auction Row Lock 경쟁
↓
대기 Transaction 증가
↓
DB Connection 장기 점유
↓
Hikari Active 상한 도달
↓
Hikari Pending 증가
↓
조회 API까지 Connection 획득 대기
↓
전체 Tail Latency 증가
```
Connection Pool을 단순 확장해도 근본 원인은 해결되지 않았다. Hikari/Tomcat을 100/100으로 늘리자 Pending은 감소했지만 QPS 150 이상 평균 latency는 약 900\\~990ms 수준으로 오히려 악화됐다.
더 많은 요청이 Connection을 얻어 MySQL Lock Wait Queue 안으로 들어갔을 뿐, 하나의 Auction Row가 동시에 처리할 수 있는 Transaction 수는 늘지 않았기 때문이다.

---

## 5. 추가로 발견한 Query 비용
같은 QPS 50에서도 새 Auction은 정상인데 누적 입찰이 6,800건 이상인 오래된 Auction은 Pool 고갈이 반복됐다.
Row Lock 자체뿐 아니라 Transaction 내부의 Bid History 조회 비용도 Lock Hold Time을 늘린다는 점을 확인했다.
이 문제는 `6.4 Bid Query Index 최적화`에서 별도로 해결한다.

---

## 6. 개선 방향
개선은 두 단계로 진행했다.
1. Transaction 내부 Query 비용을 줄여 Lock 보유 시간을 단축
2. 실시간 Auction/Wallet 상태 갱신 자체를 Redis Atomic Operation으로 이동해 DB Hot Path를 줄임
Redis 구조의 실제 성능 효과는 9차 부하 테스트에서 동일 Hot Auction Stage로 검증한다.

---

## 7. 결론 및 다음 검증
확정된 사실은 다음과 같다.
- Connection Pool 고갈은 원인이 아니라 결과였다.
- 핵심 원인은 동일 Auction Row Lock을 기다리는 Transaction의 Connection 장기 점유였다.
- CPU가 충분해도 같은 현상이 재현됐다.
- Pool 확장만으로는 해결되지 않았다.
- 누적 Bid Query 비용이 Lock Hold Time을 추가로 늘렸다.
9차 Redis 테스트에서는 QPS 300\\~400 Hot Auction Stage에서 Hikari Active/Pending과 MySQL Lock 지표가 더 이상 기존처럼 포화되지 않는지 확인한다.
> 이 문서는 codex의 도움을 받아 작성하였습니다
