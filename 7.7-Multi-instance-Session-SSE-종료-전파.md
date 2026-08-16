# 7.7 Multi-instance Session / SSE 종료 전파

## 1. 배경 및 문제 상황
Redis Session을 사용하면 인증 상태는 모든 Backend Instance가 공유할 수 있다.
하지만 SSE 연결 객체(`SseEmitter`)는 각 Backend Instance의 Memory에 존재한다.
Session을 Spring Session Repository에서 제거하는 것만으로는
다른 Backend Instance의 Local Memory에 존재하는 SSE 연결을 즉시 종료할 수 없다.

---

## 2. 구조적 차이
```mermaid
flowchart LR
    R[("Redis<br/>Shared Session Store")]

    subgraph A["Backend Instance A"]
        A1["Local SseEmitter"]
    end

    subgraph B["Backend Instance B"]
        B1["Local SseEmitter"]
    end

    A --> R
    B --> R
```

Session 상태는 Redis를 통해 여러 Backend Instance가 공유하지만,
실제 SSE 연결 객체인 `SseEmitter`는 연결을 수립한 Instance의 Local Memory에 존재한다.

따라서 한 Instance에서 Session을 무효화하더라도,
다른 Instance가 보유한 SSE 연결은 별도의 종료 신호 없이는 즉시 종료되지 않는다.

---

## 3. 종료 전파 구조
Session 종료 이벤트를 Redis Pub/Sub으로 전파한다.
```mermaid
sequenceDiagram
    autonumber

    participant A as Backend Instance A
    participant R as Redis
    participant B as Backend Instance B
    participant C as Backend Instance C

    Note over A: Logout / Revoke / New Login

    A->>R: Session ID 종료 이벤트 Publish

    par 모든 Instance가 Subscribe
        R-->>A: 종료 이벤트
        R-->>B: 종료 이벤트
        R-->>C: 종료 이벤트
    end

    A->>A: Local SSE Registry 검색
    B->>B: Local SSE Registry 검색
    C->>C: Local SSE Registry 검색

    A->>A: 해당 Session Emitter 종료
    B->>B: 해당 Session Emitter 종료
    C->>C: 해당 Session Emitter 종료

    A->>R: 기존 Session 삭제 / invalidate
```

각 Backend Instance는 동일한 종료 Channel을 Subscribe한다.
종료 메시지를 수신하면 Session ID를 기준으로 자신의 Local Registry에서
연결된 SseEmitter를 찾아 종료한다.

---

## 4. 인증 상태와 SSE 종료 신호의 역할 분리

Redis Pub/Sub은 Durable Message Queue가 아니므로
Session/SSE 종료 이벤트가 모든 Instance에 반드시 전달된다고 보장할 수 없다.

따라서 Pub/Sub은 다른 Instance에 존재하는 SSE 연결을 빠르게 종료하기 위한
전파 수단으로 사용하고, 인증 유효성 자체는 Redis Session 상태를 기준으로 판단한다.

Pub/Sub 이벤트를 수신한 Instance는 해당 Session ID의 Local SSE 연결을 종료한다.
이후 동일 Session으로 새로운 API 요청이나 SSE 연결을 시도하면
Redis Session 상태를 통해 인증 여부를 다시 판단한다.

---

## 5. Pub/Sub 유실 대응

Redis Pub/Sub은 실시간 SSE 종료를 빠르게 전파하기 위한 수단이며,
인증 유효성 자체를 Pub/Sub에 의존하지 않는다.

다음 요청에서는 Redis Session 상태를 다시 검증한다.

- 보호 API 요청 시 Session 검증
- SSE 재연결 시 Session 검증
- 유효하지 않은 Session의 SSE 연결 거부

따라서 Pub/Sub 종료 이벤트가 유실되더라도
해당 Session이 무효화된 이후의 새로운 인증 요청은 허용하지 않는다.

또한 종료 이벤트 수신 직후의 등록 Race를 방지하기 위해,
종료된 Session ID를 Local Registry에서 일정 시간 유지한다.

해당 시간 내 동일 Session ID로 새로운 `SseEmitter`가 등록되면
Registry에 추가하지 않고 즉시 종료한다.

---

## 6. Durable Notification과의 구분
사용자에게 전달해야 하는 실제 알림 이벤트와 Session 종료 이벤트는 요구사항이 다르다.
<table header-row=\"true\">
<tr>
<td>이벤트</td>
<td>전달 방식</td>
<td>이유</td>
</tr>
<tr>
<td>Session/SSE 종료</td>
<td>Redis Pub/Sub</td>
<td>빠른 Instance 간 전파, 유실 시 재검증 가능</td>
</tr>
<tr>
<td>사용자 알림</td>
<td>DB/지속 저장 + SSE</td>
<td>유실되면 사용자 경험/기능 문제 발생</td>
</tr>
</table>
사용자 알림은 DB에 지속 저장하므로, SSE 전달이 유실되더라도 저장된 알림 상태를 기준으로 다시 조회할 수 있다.

---

## 7. 주요 검증 시나리오

<table header-row="true">
<tr>
<td>시나리오</td>
<td>기대 결과</td>
<td>실제 결과</td>
</tr>

<tr>
<td>Session 종료 이벤트 Publish</td>
<td>Redis Pub/Sub Channel로 Session ID 전달</td>
<td>통과</td>
</tr>

<tr>
<td>다른 Instance가 Session 종료 이벤트 수신</td>
<td>Local Registry에서 해당 Session ID 연결 종료</td>
<td>통과</td>
</tr>

<tr>
<td>종료된 Session ID의 SSE 재등록</td>
<td>Emitter 즉시 종료</td>
<td>통과</td>
</tr>

<tr>
<td>Logout</td>
<td>현재 Session의 SSE 종료 이벤트 발행 + Session 무효화</td>
<td>통과</td>
</tr>

<tr>
<td>재로그인으로 기존 Session 제거</td>
<td>기존 Session의 SSE 종료 이벤트 발행 + Session 제거</td>
<td>통과</td>
</tr>
</table>

---

## 8. 최종 정책

Multi-instance 환경의 Session 인증 상태는 Redis를 통해 공유한다.

개인화 SSE 연결은 각 Backend Instance의 Local Memory에 존재하므로,
Session 종료가 발생하면 Session ID를 Redis Pub/Sub으로 전파하여
각 Instance가 자신이 보유한 SSE 연결을 즉시 종료하도록 구성한다.

Redis Pub/Sub은 빠른 연결 종료를 위한 전파 수단이며,
인증 유효성의 Source of Truth는 Redis Session 상태로 유지한다.

이를 통해 인증 상태 관리와 Local SSE 연결 제어의 책임을 분리한다.

> 이 문서는 codex의 도움을 받아 작성하였습니다
