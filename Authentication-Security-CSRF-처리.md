# 7.4 CSRF 처리

## 1. 배경 및 위험
JWT Bearer Token을 Header에 넣던 구조에서는 Browser가 인증 정보를 자동으로 전송하지 않기 때문에 CSRF 위험이 상대적으로 작았다.
하지만 Redis Session으로 전환하면서 인증 정보가 Cookie에 담기고 Browser가 요청마다 자동 전송하게 되었다.
따라서 인증 구조 변경과 함께 CSRF 방어를 명시적으로 설계해야 했다.

---

## 2. 방어 전략
다중 방어 계층을 사용한다.
1. Session 기반 CSRF Token 발급 및 저장
2. Unsafe Method에서 `X-CSRF-Token` 검증
3. `Origin` / `Referer` 검증
4. `Sec-Fetch-Site`를 이용한 Cross-Site 요청 차단
5. Session Cookie 보안 속성

---

## 3. CSRF Token 흐름

```mermaid
sequenceDiagram
    autonumber

    participant C as Client
    participant S as Backend
    participant R as Redis Session

    C->>S: GET /api/auth/csrf<br/>SESSION Cookie
    S->>R: Session 조회
    R-->>S: 인증 Session 반환

    alt CSRF Token이 이미 Session에 존재
        S-->>C: 기존 CSRF Token 반환
    else CSRF Token이 없음
        S->>R: CSRF Token 생성 후 Session에 저장
        S-->>C: CSRF Token 반환
    end

    Note over C: 상태 변경 요청 시<br/>X-CSRF-Token Header 포함

    C->>S: POST / PUT / PATCH / DELETE<br/>SESSION Cookie + X-CSRF-Token

    S->>S: Origin / Referer /<br/>Sec-Fetch-Site 검증

    alt 허용되지 않은 요청 출처
        S-->>C: 403 Forbidden
    else 허용된 요청 출처
        S->>R: Session 조회
        R-->>S: Session + CSRF Token
        S->>S: X-CSRF-Token 비교

        alt Token 불일치 또는 누락
            S-->>C: 403 Forbidden
        else Token 일치
            S->>S: 요청 처리
            S-->>C: Response
        end
    end
```

CSRF Token은 별도 Cookie로 저장하지 않고 Session 내부에 저장한다.
Client는 `/api/auth/csrf` 응답으로 Token을 전달받아 상태 변경 요청의
`X-CSRF-Token` Header에 포함한다.

인증된 사용자는 `GET /api/auth/csrf`를 통해 현재 Session에 연결된 CSRF Token을 조회한다.
Session에 Token이 없다면 새로 발급하여 Session에 저장한다.

GET/HEAD 등 Safe Method는 상태 변경을 수행하지 않는 것을 전제로 한다.

---

## 4. Cookie 정책
Session Cookie에는 다음 속성을 적용한다.
- HttpOnly
- Secure
- SameSite=Lax
HttpOnly는 XSS를 막아주는 기능이 아니라 JavaScript에서 Cookie 값을 직접 읽지 못하도록 제한하는 옵션이다. 따라서 XSS 방어는 별도 입력 검증/CSP 등과 함께 고려한다.

---

## 5. Origin 검증
CSRF Token만으로 모든 요청 출처 문제를 해결할 수 있다고 가정하지 않는다.

상태 변경 요청에서는 다음 순서로 요청 출처를 검증한다.

1. `Sec-Fetch-Site: cross-site`이면 즉시 거부한다.
2. `Origin` Header가 존재하면 허용된 Origin인지 검증한다.
3. `Origin`이 없고 `Referer`가 존재하면 Referer의 Origin을 검증한다.
4. 두 Header가 모두 없는 요청은 현재 정책상 허용한다.

Header가 없는 환경이나 Proxy를 고려해 정책을 명확히 정의한다.

---

## 6. 검증 시나리오

<table header-row="true">
<tr>
<td>요청 시나리오</td>
<td>기대 결과</td>
<td>실제 결과</td>
</tr>

<tr>
<td>정상 Session + 허용된 Origin + 정상 CSRF Token</td>
<td>요청 처리</td>
<td>통과</td>
</tr>

<tr>
<td>정상 Session + CSRF Token 누락</td>
<td>403 Forbidden</td>
<td>403 Forbidden</td>
</tr>

<tr>
<td>정상 Session + 잘못된 CSRF Token</td>
<td>403 Forbidden</td>
<td>403 Forbidden</td>
</tr>

<tr>
<td><code>Sec-Fetch-Site: cross-site</code></td>
<td>403 Forbidden</td>
<td>403 Forbidden</td>
</tr>

<tr>
<td>허용되지 않은 Origin</td>
<td>403 Forbidden</td>
<td>403 Forbidden</td>
</tr>

<tr>
<td>Origin 없음 + 허용되지 않은 Referer</td>
<td>403 Forbidden</td>
<td>403 Forbidden</td>
</tr>

<tr>
<td>Origin / Referer 모두 없음</td>
<td>현재 정책상 출처 검증 통과</td>
<td>통과</td>
</tr>

<tr>
<td>Login / Signup + 허용된 요청 출처</td>
<td>CSRF Token 검증 없이 처리</td>
<td>통과</td>
</tr>

<tr>
<td>GET / HEAD 등 Safe Method</td>
<td>CSRF Filter 검증 생략</td>
<td>통과</td>
</tr>
</table>

---

## 7. 최종 정책
Cookie 기반 Session 인증을 사용하므로 CSRF 방어를 인증 구조의 필수 구성요소로 둔다.

상태 변경 요청에서는 요청 출처를 검증하고,
인증 Session에 저장된 CSRF Token과 `X-CSRF-Token` Header를 함께 확인한다.
Cookie 보안 속성까지 결합하여 다중 방어 계층으로 구성한다.

> 이 문서는 codex의 도움을 받아 작성하였습니다
