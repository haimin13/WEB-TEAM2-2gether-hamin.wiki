# 7.5 세션 절대 수명

## 1. 배경 및 요구사항
일반적인 Session Idle Timeout만 사용하면 사용자가 계속 활동하는 동안 Session이 장기간 유지될 수 있다.
탈취된 Session이 무기한 연장되지 않도록, 보안 관점에서 **절대 수명(Absolute Lifetime)**을 별도로 둔다.

---

## 2. 정책
Session 생성 시 `authenticatedAt`을 기록하고, 현재 시각과 비교해 절대 수명을 검사한다.
현재 정책은 절대 수명 12시간을 기준으로 한다.
```plain text
로그인
↓
authenticatedAt 저장
↓
요청마다 절대 수명 확인
↓
12시간 초과
↓
Session 무효화
↓
401 반환
```
Idle Timeout과 Absolute Timeout은 목적이 다르다.
- Idle Timeout: 일정 시간 사용하지 않은 Session 종료
- Absolute Timeout: 계속 활동해도 최대 수명 도달 시 종료

---

> 📷 **캡처/그래프 삽입 위치** — Idle Timeout과 Absolute Lifetime의 차이를 시간축으로 보여 주는 도식을 넣어 주세요.

## 3. SSE와의 연동
Session이 절대 수명을 초과하면 HTTP 요청만 실패시키는 것으로 끝내지 않는다.
해당 Session ID에 연결된 SSE도 종료 대상이 된다.
```plain text
Absolute Timeout 감지
↓
Session 종료 이벤트 발행
↓
Redis Session 무효화
↓
각 Instance의 동일 Session SSE 종료
```

---

## 4. 검증 시나리오
<table header-row=\"true\">
<tr>
<td>시나리오</td>
<td>기대 결과</td>
</tr>
<tr>
<td>로그인 직후</td>
<td>정상 인증</td>
</tr>
<tr>
<td>Idle Timeout 이전 활동</td>
<td>Session 유지</td>
</tr>
<tr>
<td>Absolute Lifetime 이전 지속 활동</td>
<td>Session 유지</td>
</tr>
<tr>
<td>Absolute Lifetime 초과</td>
<td>Session 무효화 + 401</td>
</tr>
<tr>
<td>만료 Session의 SSE</td>
<td>종료</td>
</tr>
</table>

---

## 5. 최종 정책
Session은 사용 중이더라도 절대 수명을 초과하면 재로그인을 요구한다.
이 정책으로 장기간 유지되는 Session 탈취 위험을 제한하고, HTTP 인증 상태와 SSE 연결 생명주기를 같은 기준으로 관리한다.
> 이 문서는 codex의 도움을 받아 작성하였습니다
