# 6.1 부하 테스트 전략

## 1. 배경 및 목적
초기에는 단순히 \"최대 몇 QPS까지 버티는가\"를 확인하는 방식으로 부하 테스트를 시작했다. 하지만 실제 테스트에서는 DB Lock, Connection Pool, SSE Fan-out, JVM Memory가 서로 다른 구간에서 병목으로 나타났다.
부하 테스트의 목적은 최대 처리량 측정이 아니라 **병목이 처음 발생하는 지점과 원인을 찾는 것**으로 정리했다.
검증 대상은 다음과 같다.
- 입찰 API의 안정 처리량
- 단일 Hot Auction 집중 시 DB Lock 영향
- SSE 연결 수 증가가 Backend에 미치는 영향
- Connection Pool / Tomcat Thread / JVM Memory 변화
- Redis 적용 전후 동일 조건 비교

---

## 2. 테스트 환경 및 조건
### 공통 환경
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
<td>Backend CPU</td>
<td>2 Core</td>
</tr>
<tr>
<td>초기 Memory</td>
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
테스트 라운드에 따라 HikariCP, Tomcat connection, SSE executor, Virtual Thread, RAM/Heap 설정은 변경되었다. 설정 변경이 포함된 라운드는 해당 상세 문서에서 별도로 구분한다.

---

## 3. 테스트 시나리오
```mermaid
flowchart LR
    K["k6<br/>Load Generator"]

    subgraph SC["Test Scenario"]
        direction TB
        S1["General Load"]
        S2["Hot Auction"]
        S3["SSE Load"]
        S4["Bid-only"]
    end

    B["Backend<br/>Spring Boot"]

    DB[("MySQL")]
    R[("Redis")]

    P["Prometheus"]
    G["Grafana"]

    K --> SC
    SC -->|HTTP / SSE| B

    B --> DB
    B --> R

    B -. JVM / Hikari / Tomcat .-> P
    DB -. Lock / Connection .-> P
    R -. CPU / Command .-> P

    P --> G

    K -. RPS / p95 / p99<br/>Failure / VU .-> G
```

### 일반 부하
여러 Auction에 요청을 분산해 전체 API 처리량과 JVM/Connection 상태를 확인한다.
### Hot Auction
하나의 Auction에 요청을 집중시켜 동일 Row Lock 경쟁과 Connection 점유를 재현한다.
### SSE 연결 부하
입찰 Rate를 고정하고 SSE 사용자 수를 증가시켜 연결 수 자체와 Broadcast Fan-out 비용을 분리한다.
### Bid-only
SSE를 제거하고 입찰/조회 요청만 수행해 DB 병목과 SSE 병목을 분리한다.

---

## 4. Stage 설계 기준
전체 테스트 평균 p95/p99 하나로 성능을 판단하지 않는다.
부하가 상승하는 각 Stage에서 다음을 별도로 기록한다.
<table header-row=\"true\">
<tr>
<td>구분</td>
<td>확인 내용</td>
</tr>
<tr>
<td>Low Load</td>
<td>정상 상태 latency와 resource baseline</td>
</tr>
<tr>
<td>Medium Load</td>
<td>latency / pending 증가 시작점</td>
</tr>
<tr>
<td>High Load</td>
<td>Pool, CPU, GC 등 주요 자원 포화 여부</td>
</tr>
<tr>
<td>Breaking Point</td>
<td>timeout, 5xx, VU 고갈 등 장애 발생 지점</td>
</tr>
</table>
특히 **QPS 증가에 따라 p95/p99가 언제 급증하는지**를 병목 임계점으로 본다.

---

## 5. 측정 지표
### k6
<table header-row=\"true\">
<tr>
<td>Metric</td>
<td>목적</td>
</tr>
<tr>
<td>Actual RPS</td>
<td>목표 부하가 실제로 생성됐는지 확인</td>
</tr>
<tr>
<td>p50</td>
<td>일반 요청 체감 latency</td>
</tr>
<tr>
<td>p95</td>
<td>상위 지연 요청 구간 확인</td>
</tr>
<tr>
<td>p99</td>
<td>심한 tail latency 확인</td>
</tr>
<tr>
<td>http_req_failed</td>
<td>HTTP 실패율 확인</td>
</tr>
<tr>
<td>VU / dropped iteration</td>
<td>부하 생성기 한계 확인</td>
</tr>
<tr>
<td>SSE connection success</td>
<td>장기 연결 수립 안정성 확인</td>
</tr>
</table>

### Prometheus / JVM / OS
<table header-row=\"true\">
<tr>
<td>Metric</td>
<td>목적</td>
</tr>
<tr>
<td>Backend CPU</td>
<td>CPU 포화 여부</td>
</tr>
<tr>
<td>Memory / Swap</td>
<td>물리 메모리 압박 여부</td>
</tr>
<tr>
<td>GC / Full GC</td>
<td>JVM 정지 원인 확인</td>
</tr>
<tr>
<td>Hikari Active</td>
<td>사용 중 DB connection 수</td>
</tr>
<tr>
<td>Hikari Pending</td>
<td>connection 획득 대기</td>
</tr>
<tr>
<td>MySQL threads_running</td>
<td>DB 내부 동시 실행/대기 상태</td>
</tr>
<tr>
<td>InnoDB row lock wait</td>
<td>DB Lock 경쟁 확인</td>
</tr>
<tr>
<td>Tomcat busy threads</td>
<td>요청 처리 Thread 포화 여부</td>
</tr>
<tr>
<td>SSE executor queue/active</td>
<td>Broadcast 작업 포화 여부</td>
</tr>
</table>

---

## 6. 결과 해석 원칙
성능 문제는 단일 지표로 확정하지 않는다.
예를 들어 p95가 증가했을 때 같은 Stage에서 Hikari Pending과 Row Lock Wait가 함께 증가하고 CPU가 포화되지 않았다면, CPU 부족보다 DB Lock/Connection 점유를 우선 원인으로 본다.
```plain text
QPS 증가
↓
Latency 증가 시작
↓
동일 Stage의 Server Metric 확인
↓
CPU / Lock / Connection / GC 중 병목 축 분리
↓
개선 적용
↓
동일 시나리오 재검증
```

---

## 부록. 비교 기준
운영이 가능한 상태인 6차 테스트 이후부터는 동일한 Stage와 시나리오를 유지해 다음을 비교한다.
- Stage별 p95 / p99
- 실제 처리량
- 실패율
- Hikari Active / Pending
- MySQL CPU / Lock
- Backend CPU
- Redis CPU / Command Latency
- SSE 연결 성공률
- GC / Swap

> 이 문서는 codex의 도움을 받아 작성하였습니다
