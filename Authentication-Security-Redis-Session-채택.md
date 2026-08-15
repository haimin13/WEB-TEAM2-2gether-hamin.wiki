# 7.3 Redis Session 채택

## 1. 배경 및 요구사항
Session 방식을 선택한 뒤 가장 중요한 요구사항은 Multi-instance 환경에서 인증 상태를 공유하는 것이었다.
In-memory HttpSession을 사용하면 Instance마다 Session이 분리되므로 Sticky Session이나 Session Replication이 필요하다.
서비스가 이미 Redis를 사용하고 있어 Spring Session의 Redis Repository로 인증 상태를 중앙화했다.

---

## 2. 구조
```plain text
Client
↓
Session Cookie
↓
Backend Instance A / B / C
↓
Spring Session Repository
↓
Redis
```
어느 Backend Instance로 요청이 들어가더라도 동일 Session ID로 같은 인증 정보를 조회한다.

---

> 📷 **캡처/그래프 삽입 위치** — 다중 Instance가 Redis Session을 공유하는 구조를 보여 주는 배포 다이어그램을 넣어 주세요.

## 3. 저장 정보
Session에는 Spring Security Authentication과 서비스에서 필요한 최소 인증 Context를 저장한다.
사용자별 Session을 찾기 위해 Principal Index를 사용한다.
```plain text
principal:userId
↓
활성 Session ID 목록
```
이 인덱스로 다음 기능을 구현한다.
- 사용자 강제 로그아웃
- 단일 로그인
- 계정 상태 변경 시 전체 Session 폐기
- 특정 Session과 연결된 SSE 종료

---

## 4. Cookie 정책
Browser 인증은 Session Cookie를 사용한다.
기본 정책은 다음 보안 속성을 적용한다.
- HttpOnly
- Secure
- 적절한 SameSite 정책
- HTTPS 환경에서만 운영
Frontend의 Cross-Origin 요청이 필요한 경우 `credentials` 정책과 CORS 설정을 함께 맞춘다.

---

## 5. Redis 장애 시 정책
Redis Session은 인증의 Source of Truth이므로 Redis가 사용할 수 없는 상태에서 보호 API 인증을 우회하지 않는다.
```plain text
Redis 정상
→ Session 확인
→ 보호 API 처리

Redis 장애
→ Session 검증 불가
→ 보호 API Fail-Closed
```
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
<td>인증 실패</td>
</tr>
<tr>
<td>Redis 복구 후 유효 Session</td>
<td>저장 상태 기준 정상 처리</td>
</tr>
</table>

---

## 7. 최종 정책
인증 상태는 Backend Local Memory가 아니라 Redis에 저장한다.
Sticky Session에 의존하지 않고 어느 Instance에서나 동일 Session을 검증하며, 인증 상태를 즉시 삭제할 수 있도록 구성했다.
> 이 문서는 codex의 도움을 받아 작성하였습니다
