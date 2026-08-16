# 7.5 세션 절대 수명

## 1. 배경 및 요구사항
일반적인 Session Idle Timeout만 사용하면 사용자가 계속 활동하는 동안 Session이 장기간 유지될 수 있다.
탈취된 Session이 사용자 활동에 의해 장기간 유지되는 위험을 제한하기 위해, Idle Timeout과 별도로 Absolute Lifetime을 둔다.
---

## 2. 정책
Session 생성 시 `authenticatedAt`을 기록하고, 현재 시각과 비교해 절대 수명을 검사한다.
현재 정책은 절대 수명 12시간을 기준으로 한다.
```plain text
로그인
↓
authenticatedAt 저장
↓
인증 요청마다 절대 수명 확인
↓
12시간 도달 또는 초과
↓
Session SSE 종료 이벤트 발행
↓
Session 무효화
↓
401 Unauthorized
```
Idle Timeout과 Absolute Timeout은 목적이 다르다.
- Idle Timeout: 일정 시간 사용하지 않은 Session 종료
- Absolute Timeout: 계속 활동해도 최대 수명 도달 시 종료

---

```mermaid
flowchart LR
    L["로그인<br/>t = 0"]

    subgraph IDLE["Idle Timeout"]
        direction LR
        I1["사용자 활동"]
        I2["활동 발생<br/>Idle 시간 갱신"]
        I3["다시 활동"]
        I4["Idle 시간 갱신"]
        I5["계속 사용 가능"]

        I1 --> I2 --> I3 --> I4 --> I5
    end

    subgraph ABS["Absolute Lifetime"]
        direction LR
        A1["authenticatedAt 저장"]
        A2["활동 중"]
        A3["활동 중"]
        A4["12시간 도달"]
        A5["Session 무효화<br/>401 + SSE 종료"]

        A1 --> A2 --> A3 --> A4 --> A5
    end

    L --> I1
    L --> A1
```

## 3. SSE와의 연동
Session이 절대 수명을 초과하면 HTTP 요청만 실패시키는 것으로 끝내지 않는다.
해당 Session ID에 연결된 SSE도 종료 대상이 된다.
```plain text
Absolute Lifetime 만료 감지
↓
Session 종료 이벤트 발행
↓
Session invalidate
↓
Redis Session 제거
↓
각 Instance의 동일 Session SSE 종료
```

---

## 4. 주요 검증 시나리오

<table header-row="true">
<tr>
<td>시나리오</td>
<td>기대 결과</td>
<td>실제 결과</td>
</tr>

<tr>
<td>절대 수명 이내의 유효한 Session</td>
<td>정상 인증</td>
<td>통과</td>
</tr>

<tr>
<td>Absolute Lifetime 12시간 도달</td>
<td>Session 무효화 + 401</td>
<td>Session 무효화 + 401</td>
</tr>

<tr>
<td>Absolute Lifetime 만료 Session의 SSE</td>
<td>종료 이벤트 발행</td>
<td>종료 이벤트 발행 확인</td>
</tr>
</table>

---

## 5. 최종 정책
Session은 사용 중이더라도 Absolute Lifetime 12시간에 도달하면 무효화하고 재로그인을 요구한다.
이 정책으로 장기간 유지되는 Session 탈취 위험을 제한하고, HTTP 인증 상태와 SSE 연결 생명주기를 같은 기준으로 관리한다.
> 이 문서는 codex의 도움을 받아 작성하였습니다
