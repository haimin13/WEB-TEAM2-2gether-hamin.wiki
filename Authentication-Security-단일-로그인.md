# 7.6 단일 로그인

## 1. 배경 및 요구사항
동일 계정의 여러 기기 로그인을 허용하면 계정 공유나 탈취 상황에서 기존 접속을 즉시 끊기 어렵다.
실시간 경매 서비스에서는 새로운 로그인이 발생했을 때 기존 Session뿐 아니라 기존 SSE 연결까지 함께 정리해야 한다.

---

## 2. 기존 문제

단순 Session 인증만 사용하면 사용자의 여러 Session이 Redis에 동시에 남을 수 있기 때문에 새 로그인 시 동일 사용자의 기존 33Session을 찾아 제거할 수 있어야 한다.
이를 위해 Spring Session의 Principal Index를 사용한다.

---

## 3. Principal Index 활용
새로운 로그인에 성공하면 Spring Session의 Principal Index를 이용해
동일 사용자의 기존 Session을 조회한다.

현재 로그인 과정에서 사용할 Session은 유지하고,
그 외 기존 Session에 대해서는 SSE 종료 이벤트를 발행한 뒤 Session Repository에서 제거한다.

```mermaid
sequenceDiagram
    autonumber

    participant N as 새 Client
    participant B as Backend
    participant R as Redis Session
    participant P as Redis Pub/Sub
    participant I as Backend Instances
    participant O as 기존 Client

    N->>B: 로그인 요청
    B->>B: 계정 인증 성공
    B->>B: 새 Session 생성 / Session ID 교체

    B->>R: Principal Index로 userId Session 조회
    R-->>B: 기존 Session 목록

    loop 현재 Session을 제외한 기존 Session
        B->>P: 기존 Session ID 종료 이벤트 발행
        P-->>I: 종료 이벤트 전파
        I-->>O: 해당 Session의 SSE 종료
        B->>R: 기존 Session 삭제
    end

    B->>R: 새 Session 인증 정보 저장
    B-->>N: 로그인 성공 + CSRF Token
```

Spring Session은 Session에 저장된 principalName을 기준으로
사용자별 Session을 역조회할 수 있는 Principal Index를 제공한다.

이를 통해 별도의 사용자별 Session Registry를 직접 구현하지 않고도
동일 계정의 기존 Session을 찾아 정리할 수 있다.

현재 구현에서는 조회된 Session 중 새 로그인에서 사용할 현재 Session ID는 제외하고,
나머지 Session에 대해 다음 순서로 처리한다.

1. 기존 Session ID를 기준으로 SSE 종료 이벤트 발행
2. 기존 Session을 Session Repository에서 삭제
3. 새 Session에 사용자 인증 정보와 CSRF Token 저장

따라서 다른 기기에서 다시 로그인하면 기존 인증 상태를 제거하면서,
기존 Session에 연결되어 있던 개인화 SSE 연결도 함께 종료할 수 있다.

---

## 4. SSE 연동
기존 Session을 Spring Session Repository에서 제거하더라도, 각 Backend Instance의 Memory에 보관된 `SseEmitter`가 자동으로 종료되는 것은 아니다.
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

## 6. 주요 검증 시나리오

<table header-row="true">
<tr>
<td>시나리오</td>
<td>기대 결과</td>
<td>실제 결과</td>
</tr>

<tr>
<td>첫 로그인</td>
<td>새 Session 생성 및 인증 정보 저장</td>
<td>통과</td>
</tr>

<tr>
<td>기존 Session이 있는 상태에서 재로그인</td>
<td>현재 Session을 제외한 기존 Session 제거</td>
<td>통과</td>
</tr>

<tr>
<td>기존 Session 제거</td>
<td>해당 Session ID의 SSE 종료 이벤트 발행</td>
<td>통과</td>
</tr>

<tr>
<td>현재 로그인에 사용할 Session</td>
<td>기존 Session 정리 과정에서 제거하지 않음</td>
<td>통과</td>
</tr>
</table>

동시에 발생하는 로그인 요청에 대한 원자적 단일 Session 보장은
현재 구현의 검증 범위에 포함하지 않는다.

---

## 7. 최종 정책
동일 계정은 하나의 활성 로그인만 유지한다.
새 로그인 성공 시 기존 Session을 즉시 무효화하고, 해당 Session에 연결된 SSE 종료를 Multi-instance 전체에 전파한다.
> 이 문서는 codex의 도움을 받아 작성하였습니다
