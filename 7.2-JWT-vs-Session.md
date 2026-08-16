# 7.2 JWT vs Session 비교

## 1. 비교 목적
JWT와 Session을 일반론으로 비교하기보다 dbidding의 실제 요구사항에 더 맞는 방식을 살폈다.
핵심 요구사항은 다음과 같다.
- Multi-instance 인증 상태 공유
- 즉시 Logout / Revoke
- 단일 로그인
- SSE 연결 종료와 인증 상태 연동
- Browser 기반 인증
- 운영 복잡도 최소화

---

## 2. 후보 비교
<table header-row=\"true\">
<tr>
<td>항목</td>
<td>JWT</td>
<td>Redis Session</td>
</tr>
<tr>
<td>요청 인증</td>
<td>Local Signature 검증</td>
<td>Redis Session 조회</td>
</tr>
<tr>
<td>서버 상태</td>
<td>기본적으로 Stateless</td>
<td>Stateful</td>
</tr>
<tr>
<td>Multi-instance</td>
<td>별도 공유 상태 없이 가능</td>
<td>Redis 공유로 가능</td>
</tr>
<tr>
<td>즉시 Revoke</td>
<td>Access Token 만료 전 어려움</td>
<td>Session 삭제 즉시 가능</td>
</tr>
<tr>
<td>단일 로그인</td>
<td>별도 Revoke/Token 상태 필요</td>
<td>Principal Index 기반 구현 용이</td>
</tr>
<tr>
<td>Refresh 관리</td>
<td>Rotation/Expiry/동시성 필요</td>
<td>별도 Refresh Token 불필요</td>
</tr>
<tr>
<td>SSE 인증</td>
<td>Header 제한 때문에 Ticket 등 우회 필요</td>
<td>Session Cookie 재사용 가능</td>
</tr>
<tr>
<td>Browser 연동</td>
<td>Access/Refresh 전략 필요</td>
<td>Cookie 중심으로 단순</td>
</tr>
<tr>
<td>CSRF</td>
<td>Header Bearer 사용 시 영향 낮음</td>
<td>Cookie 인증이므로 별도 방어 필요</td>
</tr>
<tr>
<td>Redis 장애</td>
<td>인증 자체는 계속 가능할 수 있음</td>
<td>보호 API 인증 실패</td>
</tr>
</table>

---

```mermaid
flowchart LR
    subgraph JWT["JWT 기반 인증"]
        direction LR
        J1["로그인"]
        J2["Access / Refresh 발급"]
        J3["Bearer Token으로 API 요청"]
        J4["Local Signature / Expiry 검증"]
        J5["기본 인증 완료"]

        J1 --> J2 --> J3 --> J4 --> J5

        J5 --> J6["즉시 Revoke / 단일 로그인 필요"]
        J6 --> J7["Revoke Store / Blacklist<br/>Token Family 상태 관리"]
        J6 --> J8["Refresh Rotation<br/>동시 요청 제어"]

        J5 --> J9["개인화 SSE 연결"]
        J9 --> J10["SSE Ticket 등 별도 인증 경로"]
        J10 --> J11["강제 Logout 시<br/>기존 SSE 별도 종료 필요"]
    end

    subgraph SESSION["Redis Session 기반 인증"]
        direction LR
        S1["로그인"]
        S2["Session 생성"]
        S3["Redis에 Session 저장"]
        S4["Session Cookie로 API 요청"]
        S5["Redis Session 조회"]
        S6["기본 인증 완료"]

        S1 --> S2 --> S3 --> S4 --> S5 --> S6

        S6 --> S7["Principal Index로 현재 Session 확인"]
        S7 --> S8["기존 Session 삭제 / 교체"]
        S8 --> S9["즉시 인증 무효화"]

        S6 --> S10["개인화 SSE 연결"]
        S10 --> S11["Session Cookie로 인증"]
        S8 --> S12["Session 종료 이벤트 전파"]
        S12 --> S13["기존 SSE 연결 종료"]
    end
```

## 3. JWT를 처음 선택한 이유
JWT의 Local Verification은 확장성이 단순하다.
```plain text
Request
↓
Access Token Signature 검증
↓
DB/Redis 조회 없이 Authentication 구성
```
초기에는 Backend Instance가 늘어나도 별도의 Session Replication 없이 인증할 수 있다는 점이 장점이었다.

---

## 4. JWT 구조에서 커진 복잡도
서비스 요구사항이 추가되면서 다음 상태가 필요해졌다.
- Refresh Token Hash
- Rotation
- 강제 Revoke
- Refresh 동시 요청 제어
- Frontend Refresh Queue
- SSE Ticket
- 기존 Token의 즉시 무효화 상태
즉시 제어를 강화할수록 JWT의 Stateless 장점은 줄어들었다.

---

## 5. Redis Session을 선택한 이유
이미 Redis를 서비스 핵심 인프라로 사용하고 있었고, 인증 상태도 Redis에서 관리하면 다음 요구사항을 하나의 State Model로 해결할 수 있었다.
```plain text
userId
↓
Principal Index
↓
현재 Session 확인
↓
Session 삭제 / 만료 / 교체
↓
SSE 종료까지 전파
```
성능상 Session이 JWT보다 우월하다고 주장하지 않는다. 오히려 보호 API마다 Redis 조회 비용이 추가된다.
선택 기준은 성능이 아니라 **즉시 제어, 구현 단순성, 운영 일관성**이다.

---

## 6. 검증 기준
<table header-row=\"true\">
<tr>
<td>검증 항목</td>
<td>JWT 구조에서 필요한 것</td>
<td>Session 구조</td>
</tr>
<tr>
<td>즉시 로그아웃</td>
<td>Revoke Store</td>
<td>Session 삭제</td>
</tr>
<tr>
<td>단일 로그인</td>
<td>Token Family/Revoke 관리</td>
<td>기존 Session 삭제</td>
</tr>
<tr>
<td>SSE 종료</td>
<td>Ticket/Token 상태 연계</td>
<td>Session ID 이벤트 전파</td>
</tr>
<tr>
<td>Multi-instance</td>
<td>Revoke Store 공유 필요</td>
<td>Redis Session 공유</td>
</tr>
<tr>
<td>Refresh 경쟁</td>
<td>Lock/Rotation 처리</td>
<td>해당 없음</td>
</tr>
</table>
성능 비교 수치는 별도 인증 성능 테스트를 수행하지 않았으므로 작성하지 않는다.

---

## 7. 결론
JWT가 잘못된 선택이어서 Session으로 바꾼 것이 아니다.
초기 Stateless 요구사항에는 JWT가 적합했다. 다만 서비스에 즉시 Revoke·단일 로그인·SSE 종료 제어가 필요해지면서 서버가 인증 상태를 직접 관리하는 편이 더 단순해졌다.
현재 구조에서는 Redis Session을 사용한다.
> 이 문서는 codex의 도움을 받아 작성하였습니다
