# 7.3 Redis Session 채택

## 1. 배경 및 요구사항
Session 방식을 선택한 뒤 가장 중요한 요구사항은 Multi-instance 환경에서 인증 상태를 공유하는 것이었다.
In-memory HttpSession은 Instance Local 상태이므로,
다중 Instance 환경에서 동일한 인증 상태를 사용하려면
Sticky Session, Session Replication 또는 외부 Shared Session Store가 필요하다.

dbidding은 이미 Redis를 핵심 인프라로 사용하고 있었기 때문에,
Spring Session Data Redis를 이용해 Session 상태를 중앙화했다.

---

## 2. 구조
```mermaid
flowchart LR
    C["Client<br/>SESSION Cookie"]

    subgraph BACKEND["Backend Instances"]
        direction TB
        A["Backend Instance A"]
        B["Backend Instance B"]
        D["Backend Instance C"]
    end

    R["Spring Session<br/>Redis Repository"]
    REDIS[("Redis<br/>Shared Session Store")]

    C --> A
    C --> B
    C --> D

    A --> R
    B --> R
    D --> R

    R --> REDIS
```
어느 Backend Instance로 요청이 들어가더라도 동일한 Session ID를 이용해 Redis에 저장된 동일 인증 상태를 조회한다.

---


## 3. 저장 정보
Session에는 사용자 ID 등 서비스 인증에 필요한 최소 인증 Context만 저장한다.
Spring Session의 Principal Index를 이용해 사용자별 활성 Session을 조회한다.
이를 통해 특정 사용자의 Session ID를 찾고, 강제 로그아웃이나 단일 로그인 정책에서 기존 Session을 제거할 수 있다.

해당 인덱스로 다음 기능을 구현한다.
- 사용자 강제 로그아웃
- 단일 로그인
- 계정 상태 변경 시 전체 Session 폐기
- 특정 Session과 연결된 SSE 종료

---

## 4. Cookie 정책
Browser 인증은 Session Cookie를 사용한다.
기본 정책은 다음 보안 속성을 적용한다.
- `HttpOnly`
- `Secure`
- `SameSite=Lax`
- HTTPS 환경에서 운영

필요한 경우 `SESSION_COOKIE_SAME_SITE` 환경변수로 정책을 변경할 수 있다.
`SameSite=None`을 사용하는 경우 Secure Cookie를 강제한다.

Frontend는 Session Cookie를 포함해 요청하도록 `credentials`를 사용한다.
Frontend와 API가 서로 다른 Origin인 경우, Backend CORS에서도 해당 Origin과 Credential 요청을 허용하도록 구성한다.
---

## 5. Redis 장애 시 정책
Redis Session은 인증의 Source of Truth이므로 Redis가 사용할 수 없는 상태에서 보호 API 인증을 우회하지 않는다.
```plain text
Redis 정상
→ Session 확인
→ 보호 API 처리

Redis 장애
→ Session 검증 불가
→ 보호 API 요청 차단
```
Redis 장애 시 Session 유효성을 확인할 수 없으므로 보호 API 요청을 허용하지 않는다.
다만 이를 일반적인 미인증(401)과 동일하게 처리하지 않고,
인증 인프라 장애로 구분하여 처리한다.

Public Read API 등 인증이 필요 없는 경로는 별도 정책에 따라 계속 제공할 수 있다.

---

## 6. 검증
<table header-row=\"true\">
<tr>
<td>시나리오</td>
<td>기대 결과</td>
</tr>
<tr>
<td>Instance A 로그인 후 Instance B 요청</td>
<td>동일 사용자로 인증</td>
</tr>
<tr>
<td>Session 삭제 후 요청</td>
<td>401</td>
</tr>
<tr>
<td>동일 사용자 Session 검색</td>
<td>Principal Index로 조회 가능</td>
</tr>
<tr>
<td>Redis 장애 중 보호 API</td>
<td>요청 차단 (Fail-Closed / 인증 인프라 오류)</td>
</tr>
<tr>
<td>Redis 복구 후 유효 Session</td>
<td>저장 상태 기준 정상 처리</td>
</tr>
</table>

---

## 7. 최종 정책
Session 인증 상태는 Backend Local Memory가 아니라 Redis에 저장한다.
Sticky Session에 의존하지 않고 어느 Instance에서나 동일 Session을 검증하며, 인증 상태를 즉시 삭제할 수 있도록 구성했다.
> 이 문서는 codex의 도움을 받아 작성하였습니다
