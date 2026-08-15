# 7.7 Multi-instance Session / SSE 종료 전파

## 1. 배경 및 문제 상황
Redis Session을 사용하면 인증 상태는 모든 Backend Instance가 공유할 수 있다.
하지만 SSE 연결 객체(`SseEmitter`)는 각 Backend Instance의 Memory에 존재한다.
Session을 Redis에서 삭제하는 것만으로는 다른 Instance에 열린 SSE 연결을 즉시 종료할 수 없다.

---

## 2. 구조적 차이
```plain text
Session
→ Redis에 공유

SSE Connection
→ 각 Backend Instance Local Memory
```
예를 들어 사용자가 Instance A에서 로그인하고 Instance B와 SSE 연결을 유지하고 있다면, Instance A에서 Logout 처리 후 Redis Session을 삭제해도 Instance B의 Emitter는 직접 알 수 없다.

---

> 📷 **캡처/그래프 삽입 위치** — Redis Session 삭제와 Pub/Sub 종료 신호가 여러 Instance로 전파되는 구조를 넣어 주세요.

## 3. 종료 전파 구조
Session 종료 이벤트를 Redis Pub/Sub으로 전파한다.
```plain text
Logout / Revoke / New Login
↓
Redis Session 삭제
↓
Session ID 기준 종료 이벤트 Publish
↓
모든 Backend Instance Subscribe
↓
Local SSE Registry 검색
↓
해당 Session의 Emitter 종료
```
보안 경계는 **Session 삭제**다. Pub/Sub 이벤트 전달 자체를 인증 무효화의 유일한 근거로 사용하지 않는다.

---

## 4. 왜 Session 삭제가 먼저인가
Redis Pub/Sub은 Durable Message Queue가 아니다.
Instance 재시작이나 순간적인 연결 문제로 종료 이벤트를 놓칠 가능성이 있다.
따라서 순서를 다음처럼 유지한다.
1. Redis Session을 먼저 무효화
2. 이후 SSE 종료 이벤트 Publish
Pub/Sub 이벤트를 놓치더라도 다음 SSE 재연결이나 API 요청에서는 이미 Session이 없기 때문에 인증에 실패한다.

---

## 5. Pub/Sub 유실 대응
실시간 SSE 종료 전파는 Pub/Sub을 사용하지만, 보안 정합성을 Pub/Sub에 의존하지 않는다.
다음 장치를 함께 사용한다.
- Session 자체는 Redis에서 즉시 삭제
- SSE Heartbeat / Reconnect 시 Session 재검증
- 보호 API 요청마다 Session 검증
- 재연결 시 인증 실패하면 SSE 연결 거부
Pub/Sub은 **빠른 연결 종료를 위한 Accelerator** 역할을 맡는다.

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
사용자 알림은 Last-Event-ID 또는 저장된 알림 상태를 이용해 재연결 시 복구할 수 있게 한다.

---

## 7. 검증 시나리오
<table header-row=\"true\">
<tr>
<td>시나리오</td>
<td>기대 결과</td>
</tr>
<tr>
<td>Instance A에서 Logout</td>
<td>Redis Session 즉시 삭제</td>
</tr>
<tr>
<td>Instance B에 같은 Session SSE 존재</td>
<td>종료 이벤트 수신 후 Close</td>
</tr>
<tr>
<td>종료 이벤트 유실</td>
<td>다음 Heartbeat/Reconnect에서 인증 실패</td>
</tr>
<tr>
<td>새 로그인으로 기존 Session 폐기</td>
<td>기존 Instance들의 SSE 종료</td>
</tr>
<tr>
<td>Redis Session 없는 API 요청</td>
<td>401</td>
</tr>
</table>

---

## 8. 최종 정책
Multi-instance 인증 상태는 Redis Session으로 공유하고, Local SSE 연결 종료는 Redis Pub/Sub으로 빠르게 전파한다.
다만 보안의 Source of Truth는 Pub/Sub이 아니라 Redis Session 상태다.
이렇게 메시지 유실 가능성이 있는 실시간 전파 방식과 인증 정합성을 분리한다.
> 이 문서는 codex의 도움을 받아 작성하였습니다
