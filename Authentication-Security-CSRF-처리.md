# 7.4 CSRF 처리

## 1. 배경 및 위험
JWT Bearer Token을 Header에 넣던 구조에서는 Browser가 인증 정보를 자동으로 전송하지 않기 때문에 CSRF 위험이 상대적으로 작았다.
하지만 Redis Session으로 전환하면서 인증 정보가 Cookie에 담기고 Browser가 요청마다 자동 전송하게 되었다.
따라서 인증 구조 변경과 함께 CSRF 방어를 명시적으로 설계해야 했다.

---

## 2. 방어 전략
다중 방어 계층을 사용한다.
1. Spring Security CSRF Token
2. Unsafe Method에서 `X-CSRF-Token` 검증
3. Cookie 보안 속성
4. Origin / Referer 검증
5. `Sec-Fetch-Site` 등 Browser Metadata 활용 가능

---

> 📷 **캡처/그래프 삽입 위치** — CSRF Token 발급과 상태 변경 요청 검증 순서를 보여 주는 시퀀스 다이어그램을 넣어 주세요.

## 3. CSRF Token 흐름
```plain text
Client
↓
GET /api/auth/csrf
↓
CSRF Token 획득
↓
POST / PUT / PATCH / DELETE
↓
X-CSRF-Token Header 포함
↓
Server Token 검증
```
GET/HEAD 등 Safe Method는 상태 변경을 수행하지 않는 것을 전제로 한다.

---

## 4. Cookie 정책
Session Cookie에는 다음 속성을 적용한다.
- HttpOnly
- Secure
- 적절한 SameSite 정책
HttpOnly는 XSS를 막아주는 기능이 아니라 JavaScript에서 Cookie 값을 직접 읽지 못하도록 제한하는 옵션이다. 따라서 XSS 방어는 별도 입력 검증/CSP 등과 함께 고려한다.

---

## 5. Origin 검증
CSRF Token만으로 모든 요청 출처 문제를 해결할 수 있다고 가정하지 않는다.
상태 변경 요청에서는 다음 Header를 활용해 허용 Origin과 일치하는지 추가로 확인한다.
- Origin
- Referer
- Sec-Fetch-Site
Header가 없는 환경이나 Proxy를 고려해 정책을 명확히 정의한다.

---

## 6. 검증 시나리오
<table header-row=\"true\">
<tr>
<td>요청</td>
<td>기대 결과</td>
</tr>
<tr>
<td>정상 Session + 정상 CSRF Token</td>
<td>성공</td>
</tr>
<tr>
<td>Session만 있고 CSRF Token 없음</td>
<td>403</td>
</tr>
<tr>
<td>잘못된 CSRF Token</td>
<td>403</td>
</tr>
<tr>
<td>허용되지 않은 Origin</td>
<td>거부</td>
</tr>
<tr>
<td>Safe Method</td>
<td>상태 변경 없음</td>
</tr>
</table>

---

## 7. 최종 정책
Cookie 기반 Session 인증을 사용하기 때문에 CSRF 방어를 인증 구조의 필수 구성요소로 둔다.
CSRF Token 검증을 기본으로 하고, Cookie 속성과 Origin 계열 Header 검증을 보조 방어로 사용한다.
> 이 문서는 codex의 도움을 받아 작성하였습니다
