# 7.1 인증 구조 변화

## 1. 배경 및 요구사항
초기에는 Stateless API와 Multi-instance 확장성을 고려해 JWT 기반 인증을 사용했다.
당시 구조는 Access Token을 Memory에 두고 Refresh Token을 HttpOnly Cookie로 관리하며, Refresh Token Hash/Rotation 상태를 DB에서 관리하는 방식이었다.
서비스가 실시간 경매 중심으로 발전하면서 다음 요구사항이 중요해졌다.
- 로그아웃/탈퇴/보안 이벤트 시 즉시 인증 무효화
- 동일 계정 단일 로그인
- Multi-instance 환경에서 인증 상태 공유
- SSE 연결과 인증 생명주기 연동
- 복잡한 Refresh/Rotation 상태 관리 단순화

---

## 2. 기존 JWT 구조
```plain text
Login
↓
Access Token 발급
+ Refresh Token 발급
↓
Access Token은 Client Memory
Refresh Token은 HttpOnly Cookie
↓
API 요청마다 Access Token 검증
```
장점은 각 요청에서 Redis/DB 조회 없이 서명 검증만으로 인증 가능하다는 점이었다.
하지만 실제 운영 요구사항이 추가되면서 상태 관리가 점점 늘어났다.
- Refresh Token 저장/Hash
- Rotation
- 동시 Refresh Lock
- 강제 로그아웃/Revoke
- SSE 인증 Ticket
- Frontend Refresh 동기화
Stateless를 위해 JWT를 선택했지만, 즉시 Revoke와 실시간 연결 제어를 구현하려면 별도 State Store가 결국 필요했다.

---

```mermaid
flowchart TB
    subgraph JWT["JWT 기반 인증"]
        J1["로그인"]
        J2["Access Token 발급"]
        J3["클라이언트가 Token 보관"]
        J4["요청마다 JWT 자체 검증"]

        J1 --> J2 --> J3 --> J4

        J5["서버가 인증 상태를 직접 저장하지 않음"]
        J6["Token 만료 전까지 기본적으로 유효"]
        J7["즉시 로그아웃 / 강제 만료 필요"]
        J8["Blacklist · Token Version 등<br/>별도 상태 저장소 필요"]
        J9["개인화 SSE 종료도 별도 연결 제어 필요"]

        J4 --> J5
        J5 --> J6
        J6 --> J7
        J7 --> J8
        J7 --> J9
    end

    JWT --> R["요구사항 변화<br/>단일 로그인 · 즉시 revoke · SSE 연결 종료"]

    subgraph SESSION["Redis Session 기반 인증"]
        S1["로그인"]
        S2["Session 생성"]
        S3["Redis에 Session 상태 저장"]
        S4["클라이언트는 Session Cookie만 보유"]
        S5["요청 시 Redis Session 조회"]

        S1 --> S2 --> S3
        S3 --> S4 --> S5

        S6["서버가 인증 상태를 직접 관리"]
        S7["기존 Session 즉시 삭제 가능"]
        S8["계정별 활성 Session 조회 가능"]
        S9["Session 종료 이벤트 전파"]
        S10["기존 개인화 SSE 연결 종료"]

        S5 --> S6
        S6 --> S7
        S6 --> S8
        S7 --> S9 --> S10
    end

    R --> SESSION
```


## 3. 요구사항 변화

경매 서비스는 일반 CRUD 서비스보다 인증 상태를 즉시 제어해야 하는 경우가 많다. 예를 들어 다른 기기에서 새로 로그인했을 때 기존 인증 상태뿐 아니라 기존 SSE 연결도 함께 종료해야 한다.

초기에는 JWT를 기본 인증 방식으로 사용했고, Session은 이러한 요구사항에 더 적합한지 검토하기 위한 대안으로 비교하였다. 이 시점에는 Redis 기반 Session 운영을 전제로 하지 않았으며, 먼저 단일 인스턴스의 인메모리 Session부터 구현해 JWT와의 차이를 검증하였다.

이후 즉시 세션 무효화, 단일 로그인 제어, 개인화 SSE 연결 종료와 같은 요구사항을 구체화하면서 서버 측에서 인증 상태를 직접 관리하는 Session 방식의 장점이 커졌다. 다중 인스턴스 환경에서도 동일한 인증 상태를 공유하기 위해 최종적으로 Redis-backed Session을 채택하였다.


---

## 4. 구조 변경
최종적으로 Spring Session + Redis 기반 Session 인증으로 변경했다.
```plain text
Login
↓
Spring Security 인증
↓
Redis Session 생성
↓
Session Cookie 전달
↓
모든 Backend Instance가 동일 Session 조회
```
JWT Access/Refresh Token과 SSE Ticket 구조는 제거했다.

---

## 5. 선택 이유
이 변경은 \"Session이 JWT보다 빠르다\"는 성능 판단이 아니다.
dbidding의 요구사항에서는 다음 특성이 더 중요했다.
- 서버가 인증 상태를 즉시 폐기할 수 있음
- Multi-instance에서도 동일 상태 공유
- Principal Index로 사용자 Session을 찾기 쉬움
- 단일 로그인 구현 단순화
- SSE 종료와 Session Invalidating을 연결하기 쉬움
- Refresh Token Rotation 상태 머신 제거

---

## 6. 검증
최종 인증 구조에서는 다음 시나리오를 검증 대상으로 둔다.
<table header-row=\"true\">
<tr>
<td>시나리오</td>
<td>기대 결과</td>
</tr>
<tr>
<td>정상 로그인</td>
<td>Redis Session 생성</td>
</tr>
<tr>
<td>로그아웃 후 재요청</td>
<td>401</td>
</tr>
<tr>
<td>새 기기 로그인</td>
<td>기존 Session 폐기</td>
</tr>
<tr>
<td>기존 SSE 연결</td>
<td>종료 이벤트 후 연결 종료</td>
</tr>
<tr>
<td>Session 절대 수명 초과</td>
<td>Session 폐기 + 401</td>
</tr>
<tr>
<td>다른 Backend Instance 접근</td>
<td>동일 Session 인증</td>
</tr>
</table>

---

## 7. 최종 정책
인증 구조는 Spring Security + Spring Session + Redis를 사용한다.
JWT는 초기 요구사항에 적합했다. 다만 즉시 상태 제어와 SSE 생명주기가 중요한 현재 구조에서는 Redis Session이 더 단순하고 운영하기 쉬운 선택이다.
> 이 문서는 codex의 도움을 받아 작성하였습니다
