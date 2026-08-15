# 7.6 단일 로그인

## 1. 배경 및 요구사항
동일 계정의 여러 기기 로그인을 허용하면 계정 공유나 탈취 상황에서 기존 접속을 즉시 끊기 어렵다.
실시간 경매 서비스에서는 새로운 로그인이 발생했을 때 기존 Session뿐 아니라 기존 SSE 연결까지 함께 정리해야 한다.

---

## 2. 기존 문제
단순 Session 인증만 사용하면 사용자의 여러 Session이 Redis에 동시에 남을 수 있다.
새 로그인 시 현재 사용자의 기존 Session을 찾을 Index가 필요하다.

---

> 📷 **캡처/그래프 삽입 위치** — 새 로그인 시 기존 Session과 SSE가 종료되는 흐름을 보여 주는 시퀀스 다이어그램을 넣어 주세요.

## 3. Principal Index 활용
Spring Session의 Principal Index를 이용해 사용자 ID 기준 활성 Session을 조회한다.
```plain text
새 로그인 성공
↓
Principal Index에서 userId의 기존 Session 조회
↓
기존 Session 무효화
↓
기존 Session ID 종료 이벤트 발행
↓
새 Session 생성/유지
```
이 구조에서는 별도의 JWT Token Family나 Refresh Token 목록 없이도 사용자 기준 Session을 제어할 수 있다.

---

## 4. SSE 연동
기존 Session을 Redis에서 삭제해도 각 Backend Instance의 Memory에 보관된 `SseEmitter`가 즉시 사라지는 것은 아니다.
따라서 기존 Session ID를 대상으로 종료 이벤트를 발행한다.
각 Instance는 자신이 보유한 SSE 연결 중 해당 Session ID와 연결된 Emitter를 찾아 종료한다.

---

## 5. 동시 로그인 경쟁
두 로그인 요청이 거의 동시에 들어오면 둘 다 기존 Session을 조회하고 새 Session을 생성하는 Race가 가능하다.
따라서 단일 로그인 정책은 다음을 확인해야 한다.
- Login Critical Section의 원자성
- 기존 Session 삭제와 새 Session 생성 순서
- 동시에 생성된 Session 정리 정책
필요한 경우 사용자 ID 기준 Redis Lock 또는 원자적 Session Registry를 사용해 경쟁을 제어한다.

---

## 6. 검증 시나리오
<table header-row=\"true\">
<tr>
<td>시나리오</td>
<td>기대 결과</td>
</tr>
<tr>
<td>첫 로그인</td>
<td>Session 1 생성</td>
</tr>
<tr>
<td>다른 기기 로그인</td>
<td>Session 1 무효화, Session 2 활성</td>
</tr>
<tr>
<td>Session 1 API 요청</td>
<td>401</td>
</tr>
<tr>
<td>Session 1 SSE</td>
<td>종료</td>
</tr>
<tr>
<td>Session 2 요청</td>
<td>정상</td>
</tr>
<tr>
<td>동시 로그인</td>
<td>최종 활성 Session 1개 유지</td>
</tr>
</table>

---

## 7. 최종 정책
동일 계정은 하나의 활성 로그인만 유지한다.
새 로그인 성공 시 기존 Session을 즉시 무효화하고, 해당 Session에 연결된 SSE 종료를 Multi-instance 전체에 전파한다.
> 이 문서는 codex의 도움을 받아 작성하였습니다
