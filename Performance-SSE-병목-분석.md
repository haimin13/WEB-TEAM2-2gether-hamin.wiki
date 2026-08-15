# 6.7 SSE 병목 분석

## 1. 배경 및 문제 상황
SSE는 단순히 연결만 유지하는 기능이 아니라, 입찰 이벤트가 발생할 때 여러 연결에 동시에 Fan-out해야 하는 별도 성능 경로다.
초기 구조에서는 요청 처리 흐름과 SSE 전송 책임이 충분히 분리되지 않아 연결 수가 늘어날수록 요청 latency까지 함께 악화됐다.

---

## 2. 테스트 환경 및 조건
2차 테스트에서는 입찰 Rate를 50으로 고정하고 SSE 사용자 수를 증가시켰다.
- 100 users
- 200 users
- 300 users
- 500 users
사용자 1명당 경매 SSE와 알림 SSE 두 채널을 유지하므로 500명은 약 1,000개 이상의 장기 연결을 의미했다.
3차에서는 SSE 연결 수 자체와 QPS를 분리하기 위해 250/500/1000 VU와 Bid-only 시나리오를 사용했다.

---

> 📷 **캡처/그래프 삽입 위치** — SSE 연결 수별 latency/CPU 변화와 executor 도입 전후 비교 그래프를 넣어 주세요.

## 3. 2차 테스트 결과 — Executor 적용 전후
동일한 `500 VU / arrival-rate 50 / 3분` 조건으로 비교했다.
<table header-row=\"true\">
<tr>
<td>지표</td>
<td>Executor 적용 전</td>
<td>적용 후</td>
</tr>
<tr>
<td>k6 평균 duration</td>
<td>3.0s</td>
<td>229ms</td>
</tr>
<tr>
<td>p95</td>
<td>8.0s</td>
<td>789ms</td>
</tr>
<tr>
<td>p99</td>
<td>9.0s</td>
<td>2.0s</td>
</tr>
<tr>
<td>SSE 처리량</td>
<td>261/s</td>
<td>1,475/s</td>
</tr>
<tr>
<td>HTTP 요청률</td>
<td>45.9/s</td>
<td>62.5/s</td>
</tr>
<tr>
<td>System CPU</td>
<td>약 1.7%</td>
<td>약 57.9%</td>
</tr>
<tr>
<td>Executor active</td>
<td>없음</td>
<td>최대 3 / core 4</td>
</tr>
<tr>
<td>Executor queue</td>
<td>-</td>
<td>최대 382 / 2000</td>
</tr>
<tr>
<td>Rejected task</td>
<td>-</td>
<td>0</td>
</tr>
</table>
CPU 사용률이 크게 올라갔지만 이는 악화가 아니라, 기존에는 요청 Thread가 Blocking Socket Write에 묶여 CPU를 충분히 사용하지 못하고 있었다는 의미로 해석했다.
<callout icon=\"⚠️\" color=\"yellow_bg\">
\t이 테스트의 `http_req_duration`에는 REST 요청과 장시간 열린 SSE 요청이 섞여 있다. p95/p99 감소 전체를 입찰 API latency 개선으로 단정하지 않는다.
</callout>

---

## 4. 연결 수 증가 테스트
<table header-row=\"true\">
<tr>
<td>사용자 수</td>
<td>Executor</td>
<td>관측 latency</td>
<td>해석</td>
</tr>
<tr>
<td>100</td>
<td>없음</td>
<td>약 118\\~165ms</td>
<td>낮은 연결 수에서는 안정</td>
</tr>
<tr>
<td>200</td>
<td>없음</td>
<td>약 172\\~543ms</td>
<td>연결 증가에 따라 지연 증가</td>
</tr>
<tr>
<td>300</td>
<td>없음</td>
<td>약 702ms\\~2s</td>
<td>Broadcast 비용 가시화</td>
</tr>
<tr>
<td>500</td>
<td>없음</td>
<td>약 8\\~9s</td>
<td>연결/전송 병목 심화</td>
</tr>
<tr>
<td>500</td>
<td>있음</td>
<td>약 789ms\\~2s</td>
<td>전용 Executor 후 개선</td>
</tr>
<tr>
<td>300</td>
<td>있음</td>
<td>약 245ms\\~2s</td>
<td>개선 구조 재검증</td>
</tr>
</table>
500명부터는 SSE 채널 수가 1,000개를 넘기면서 Nginx/Backend FD 제한과 Tomcat `max-connections=1000` 설정도 함께 확인했다.

---

## 5. 3차 테스트 — SSE 용량 한계
3차 `pure-throughput.js`에는 입찰가를 고정 1,000,000으로 보내는 버그가 사후 발견됐다. 따라서 해당 실행의 POST 성공/정책 거부 수치는 최종 근거로 사용하지 않는다.
SSE 연결 성공률과 전체/읽기 경로 latency는 참고 가능하다.
<table header-row=\"true\">
<tr>
<td>조건</td>
<td>실제 SSE 채널 수</td>
<td>http_req_failed</td>
<td>경매 SSE 성공</td>
<td>알림 SSE 성공</td>
<td>p95</td>
<td>p99</td>
</tr>
<tr>
<td>250 VU 1차</td>
<td>500</td>
<td>0.094%</td>
<td>64.4%</td>
<td>100%</td>
<td>1.56s</td>
<td>10.87s</td>
</tr>
<tr>
<td>250 VU 2차</td>
<td>500</td>
<td>1.575%</td>
<td>100%</td>
<td>74.4%</td>
<td>20.39s</td>
<td>31.51s</td>
</tr>
<tr>
<td>250 VU 재부팅 후</td>
<td>500</td>
<td>5.028%</td>
<td>100%</td>
<td>100%</td>
<td>20.29s</td>
<td>45.39s</td>
</tr>
<tr>
<td>500 VU</td>
<td>1,000</td>
<td>0.094%</td>
<td>100%</td>
<td>100%</td>
<td>11.52s</td>
<td>13.65s</td>
</tr>
<tr>
<td>1000 VU</td>
<td>2,000</td>
<td>21.013%</td>
<td>30.6%</td>
<td>43.7%</td>
<td>57.28s</td>
<td>60.00s</td>
</tr>
</table>
같은 250 VU에서도 편차가 매우 커서 250\\~500을 명확한 안전 구간으로 단정하지 않는다. 다만 1000 VU에서는 중앙값과 tail latency, 연결 성공률 모두 크게 악화되어 연결 수 자체가 독립적인 병목임을 확인했다.

---

## 6. SSE ON/OFF 비교
동일한 50→400 QPS Ramp에서 SSE 250 연결과 SSE 없는 Bid-only를 비교했다.
<table header-row=\"true\">
<tr>
<td>지표</td>
<td>SSE ON</td>
<td>SSE OFF</td>
</tr>
<tr>
<td>http_req_failed</td>
<td>3.638%</td>
<td>1.479%</td>
</tr>
<tr>
<td>Median</td>
<td>202ms</td>
<td>51ms</td>
</tr>
<tr>
<td>p95</td>
<td>21.49s</td>
<td>12.27s</td>
</tr>
<tr>
<td>p99</td>
<td>37.36s</td>
<td>17.75s</td>
</tr>
<tr>
<td>Max</td>
<td>60.01s</td>
<td>31.46s</td>
</tr>
</table>
SSE는 명확한 악화 요인이지만, SSE를 제거해도 높은 latency가 남았다. 즉 SSE와 DB Lock은 서로 다른 병목 축이었다.

---

## 7. 병목 원인 분석
초기 Broadcast 구조에서는 하나의 입찰 이벤트가 발생할 때 요청 Thread 또는 이벤트 발행 Thread가 다수의 `SseEmitter`를 순회하며 Socket Write를 수행했다.
```plain text
입찰 이벤트 발생
↓
다수 SSE 연결 순회
↓
Blocking Write / 느린 Client 발생
↓
HOL Blocking
↓
요청 Thread 또는 Broadcast Thread 체류 증가
↓
HTTP latency 악화
```
전용 Executor로 책임을 분리하면 요청 Thread는 실제 전송이 아니라 작업 제출까지만 수행한다.
하지만 구조마다 Trade-off가 있다.
- 연결별 Runnable: 병렬 전송 가능, HOL 완화 / 대신 이벤트당 Runnable N개와 Queue 작업 증가
- 하나의 Broadcast Task: 작업 생성 비용 감소 / 대신 느린 연결이 뒤 연결을 막을 수 있음
이 문제를 이후 Virtual Thread 실험으로 이어갔다.

---

## 8. 결론 및 다음 검증
확인된 사실:
- SSE는 별도의 성능 예산이 필요한 핵심 경로다.
- 연결 수 증가와 Broadcast Fan-out 모두 Backend latency에 영향을 준다.
- 전용 Executor는 요청 처리와 전송 책임을 분리하는 데 효과가 있었다.
- SSE를 제거해도 Hot Auction DB 병목은 남는다.
9차 Redis 테스트에서는 SSE 구조를 유지한 상태에서 Redis Hot Path 적용 후 병목이 어디로 이동하는지 다시 확인한다.
> 이 문서는 codex의 도움을 받아 작성하였습니다
