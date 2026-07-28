# JWT와 SSE 티켓 인증 책임을 어디에서 처리할 것인가

## 고민 배경

2026-07-28

일반 API는 Access Token을 `Authorization` 헤더로 전달할 수 있지만, 브라우저의 기본 `EventSource`는 커스텀 헤더를 설정할 수 없다. 따라서 일반 API는 JWT, SSE 연결은 일회용 티켓을 사용하는 별도의 인증 흐름이 필요하다.

이 과정에서 다음과 같은 고민이 생겼다.

- 각 도메인 컨트롤러가 JWT 또는 SSE 티켓을 직접 검증해야 하는가?
- 인증된 사용자 엔티티 전체를 컨트롤러에 전달해야 하는가?
- 일반 API와 SSE 컨트롤러가 서로 다른 방식으로 현재 사용자를 받아야 하는가?
- JWT와 SSE 티켓 기능이 완성되기 전까지 다른 도메인은 어떻게 개발해야 하는가?
- 임시 인증 방식 때문에 최종 API 계약이 변경되어도 괜찮은가?

인증 구현이 각 도메인으로 퍼지면 JWT 해석, 티켓 검증 및 사용자 조회가 중복된다. 인증 방식이 변경될 때 모든 컨트롤러를 함께 수정해야 하며, 개별 도메인이 Auth 또는 User 도메인의 구현에 직접 의존하는 문제도 생긴다.

관련 이슈: [#42 공통 현재 사용자 및 SSE 인증 계약 구현](https://github.com/softeerbootcamp-8th/WEB-TEAM2-2gether/issues/42)

## 한 줄 요약

각 도메인 담당자는 JWT나 SSE 티켓을 직접 검증하지 않는다. 공통 인증 필터가 인증을 완료한 뒤 요청에 `userId`를 저장하면, 컨트롤러는 `@CurrentUser Integer userId`로 사용자 식별자만 전달받아 사용한다.

## 요구사항

- JWT와 SSE 티켓의 검증 책임은 공통 인증 계층에 있어야 한다.
- 각 도메인은 인증 방식의 차이를 알지 않아야 한다.
- 일반 API와 SSE 컨트롤러는 동일한 방식으로 현재 사용자 ID를 받아야 한다.
- 컨트롤러에 사용자 엔티티 전체를 전달하지 않아야 한다.
- 개별 도메인이 인증을 목적으로 `UserRepository`를 조회하지 않아야 한다.
- SSE URL에 실제 Access Token을 포함하지 않아야 한다.
- 인증 기능이 완성되기 전에도 각 도메인이 같은 컨트롤러 계약으로 개발할 수 있어야 한다.
- 임시 개발 기능이 운영 환경에서 활성화되지 않아야 한다.

## 선택지

### 선택지 1 — 각 도메인 컨트롤러에서 직접 인증

각 컨트롤러가 JWT 또는 SSE 티켓을 전달받아 직접 검증하고 사용자 ID를 추출한다.

```java
@GetMapping("/example")
public Response get(
    @RequestHeader("Authorization") String token
) {
    Integer userId = jwtProvider.getUserId(token);
    return service.get(userId);
}
```

#### 장점

- 개별 API만 보면 인증 흐름이 직접 드러난다.
- 별도의 공통 사용자 주입 구조를 만들지 않아도 된다.

#### 단점

- JWT 해석과 티켓 검증 코드가 여러 컨트롤러에 중복된다.
- 각 도메인이 인증 구현체에 직접 의존한다.
- 인증 정책이 변경되면 여러 도메인을 함께 수정해야 한다.
- SSE와 일반 API의 컨트롤러 작성 방식이 달라진다.
- 도메인별로 인증 실패 처리 방식이 달라질 수 있다.

### 선택지 2 — 인증된 사용자 엔티티 전체 전달

공통 인증 계층에서 사용자를 조회하고 `User` 엔티티 전체를 컨트롤러에 전달한다.

```java
@GetMapping("/example")
public Response get(@CurrentUser User user) {
    return service.get(user);
}
```

#### 장점

- 컨트롤러에서 사용자 정보를 즉시 사용할 수 있다.
- 사용자 정보를 추가로 조회하는 코드가 줄어들 수 있다.

#### 단점

- 모든 인증 요청에서 사용자 엔티티 조회가 발생할 수 있다.
- 인증 계층이 User 도메인과 강하게 결합한다.
- 다른 도메인의 컨트롤러에 User 엔티티가 전파된다.
- 실제로 사용자 ID만 필요한 API에도 불필요한 정보가 전달된다.

### 선택지 3 — 공통 필터에서 인증하고 userId만 전달

JWT 또는 SSE 티켓 검증은 공통 서블릿 필터에서 처리한다. 검증에 성공하면 사용자 ID를 요청 속성에 저장하고, `CurrentUserArgumentResolver`가 이를 `@CurrentUser Integer userId`로 변환한다.

```java
@GetMapping("/example")
public Response get(@CurrentUser Integer userId) {
    return service.get(userId);
}
```

일반 API와 SSE 컨트롤러 모두 같은 방식으로 현재 사용자를 받는다.

```java
@GetMapping(
    value = "/subscribe",
    produces = MediaType.TEXT_EVENT_STREAM_VALUE
)
public SseEmitter subscribe(@CurrentUser Integer userId) {
    return notificationService.subscribe(userId);
}
```

#### 장점

- 각 도메인이 JWT와 티켓의 구조를 알 필요가 없다.
- 일반 API와 SSE 컨트롤러의 사용 방식이 동일하다.
- 인증 방식이 변경되어도 공통 인증 계층만 수정하면 된다.
- 사용자 엔티티가 다른 도메인으로 전파되지 않는다.
- 인증을 위한 불필요한 `UserRepository` 조회를 방지할 수 있다.
- 각 도메인이 인증 구현을 기다리지 않고 동일한 계약으로 병렬 개발할 수 있다.

#### 단점

- 필터, 요청 속성 및 Argument Resolver로 실행 흐름이 나뉘어 처음에는 구조를 파악하기 어려울 수 있다.
- 필터와 Resolver 사이에서 사용하는 요청 속성 이름과 타입을 공통 계약으로 관리해야 한다.
- 인증 실패와 현재 사용자 누락을 일관되게 처리해야 한다.

## 선택지 비교

| 항목 | 컨트롤러 직접 검증 | 사용자 엔티티 전달 | 공통 필터 + userId 전달 |
|---|---|---|---|
| 인증 코드 중복 | 많음 | 적음 | 적음 |
| Auth/User 도메인 결합 | 높음 | 매우 높음 | 낮음 |
| 일반 API와 SSE의 사용 방식 | 서로 다름 | 같게 구성 가능 | 동일 |
| 사용자 조회 | 컨트롤러별로 발생 가능 | 인증마다 발생 가능 | 필요한 도메인에서만 수행 |
| 인증 정책 변경 영향 | 여러 도메인 | 공통 계층과 User | 공통 인증 계층 |
| 병렬 개발 | 인증 구현에 영향받음 | User 구현에 영향받음 | 공통 계약으로 선행 가능 |

## 최종 결정

**선택지 3인 공통 인증 필터와 `@CurrentUser Integer userId` 방식을 채택한다.**

인증 흐름은 여러 컨트롤러에 공통으로 적용된다는 점에서 AOP와 비슷하게 느껴질 수 있다. 하지만 실제 인증은 AOP가 아니라 컨트롤러보다 먼저 실행되는 서블릿 필터에서 처리한다.

```mermaid
flowchart TD
    A["클라이언트 요청"] --> B["공통 인증 필터"]
    B --> C["JWT 또는 SSE 티켓 검증"]
    C --> D["검증된 userId를 request에 저장"]
    D --> E["CurrentUserArgumentResolver"]
    E --> F["컨트롤러의 @CurrentUser Integer userId"]
    F --> G["각 도메인 서비스 실행"]
```

`@CurrentUser`에는 사용자 엔티티 전체가 아닌 인증이 완료된 사용자 식별자만 들어온다. 프로필, 닉네임 또는 주소와 같은 추가 정보가 필요하면 해당 도메인의 정상적인 조회 흐름을 사용한다.

## 역할 구분

| 담당 | 해야 하는 일 | 하지 않는 일 |
|---|---|---|
| 각 도메인 담당자 | `@CurrentUser`로 `userId`를 받아 도메인 로직에 사용 | JWT 해석, 티켓 검증, 인증 목적의 `UserRepository` 조회 |
| 공통 인증 담당자 | JWT와 SSE 티켓을 검증하고 요청에 `userId` 저장 | 알림, 대시보드 등 개별 도메인 로직 구현 |
| 공통 보안 코드 | 요청에 저장된 `userId`를 `@CurrentUser` 인자로 변환 | 사용자 엔티티 전체를 컨트롤러에 전달 |

## 도메인 컨트롤러 작성 규칙

도메인 컨트롤러에서는 다음 작업을 하지 않는다.

- 경로나 요청 본문으로 인증용 `userId` 받기
- JWT 직접 해석하기
- SSE 티켓 직접 검증하기
- 인증을 목적으로 `UserRepository` 조회하기
- `TicketProvider` 직접 주입하기
- 임시 사용자 ID를 위한 별도 API 계약 만들기

일반 API와 SSE 컨트롤러 모두 `@CurrentUser Integer userId`를 사용한다.

## 일반 API 인증 흐름

로그인 이후 일반 API는 Access Token을 사용한다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant J as JwtAuthFilter
    participant R as CurrentUserArgumentResolver
    participant D as 도메인 컨트롤러

    C->>J: Authorization: Bearer AccessToken
    J->>J: 서명과 만료 검증 및 userId 추출
    J->>R: request에 userId 저장
    R->>D: @CurrentUser Integer userId 주입
    D-->>C: 도메인 응답
```

`JwtAuthFilter`가 인증에 실패하면 컨트롤러를 호출하지 않고 요청을 거부한다. 인증에 성공한 요청만 `@CurrentUser`가 선언된 컨트롤러까지 도달한다.

## SSE 인증 흐름

브라우저의 기본 `EventSource`는 `Authorization` 헤더를 직접 설정할 수 없다. Access Token을 SSE URL에 포함하지 않고, 짧은 TTL을 가진 일회용 티켓을 사용한다.

### 1. 티켓 발급

```mermaid
sequenceDiagram
    participant F as 프런트엔드
    participant J as JwtAuthFilter
    participant A as 티켓 발급 API
    participant T as TicketProvider

    F->>J: Access Token으로 티켓 발급 요청
    J->>J: JWT 검증 및 userId 추출
    J->>A: @CurrentUser userId 주입
    A->>T: issue(userId)
    T-->>F: 일회용 SSE 티켓 반환
```

### 2. SSE 연결

```mermaid
sequenceDiagram
    participant E as EventSource
    participant S as SseTicketAuthFilter
    participant T as TicketProvider
    participant R as CurrentUserArgumentResolver
    participant C as SSE 컨트롤러

    E->>S: 티켓을 포함한 SSE 연결 요청
    S->>T: validateAndConsume(ticket)
    T-->>S: userId 반환 및 티켓 즉시 소모
    S->>R: request에 userId 저장
    R->>C: @CurrentUser Integer userId 주입
    C-->>E: SSE 연결 수립
```

알림과 대시보드 등 SSE 담당자는 위 인증 과정을 직접 구현하지 않는다. 일반 API와 동일하게 `@CurrentUser Integer userId`를 사용한다.

## TicketProvider의 책임

```java
public interface TicketProvider {

    String issue(Integer userId);

    Integer validateAndConsume(String ticket);
}
```

`TicketProvider`는 공통 인증 계층의 계약이다.

- `issue(userId)`는 인증된 사용자에게 짧은 TTL을 가진 일회용 티켓을 발급한다.
- `validateAndConsume(ticket)`은 티켓을 검증하고 연결에 사용할 사용자 ID를 반환한다.
- 검증에 성공한 티켓은 즉시 소모하여 다시 사용할 수 없게 한다.
- 개별 SSE 컨트롤러는 `TicketProvider`를 직접 주입하거나 호출하지 않는다.

## 개발 단계의 임시 인증

JWT와 SSE 티켓 구현이 완료될 때까지 인증 기능 때문에 다른 도메인의 개발이 중단되지 않도록 `debug-auth` 프로필에서만 동작하는 `TestAuthFilter`를 사용한다.

```bash
SPRING_PROFILES_ACTIVE=debug-auth ./gradlew bootRun
```

일반 API 요청에는 다음 헤더를 사용한다.

```http
X-Debug-User-Id: 1
```

```bash
curl \
  -H "X-Debug-User-Id: 1" \
  http://localhost:8080/api/example
```

SSE 컨트롤러도 `curl`, Postman 또는 MockMvc에서 같은 방식으로 테스트할 수 있다.

```bash
curl -N \
  -H "X-Debug-User-Id: 1" \
  http://localhost:8080/api/notifications/subscribe
```

기본 프로필에서는 `X-Debug-User-Id`가 동작하지 않는다. 브라우저의 기본 `EventSource`는 이 헤더를 설정할 수 없으므로 브라우저 기반 SSE 인증 통합 테스트는 티켓 기능을 구현한 이후 진행한다.

티켓 기능이 아직 없다는 이유로 SSE 컨트롤러에 임시 `userId` 경로나 쿼리 파라미터를 추가하지 않는다.

## 현재 구현 범위

- `@CurrentUser`
- `CurrentUserProvider`
- `CurrentUserArgumentResolver`
- `TicketProvider` 인터페이스
- `debug-auth` 프로필에서만 동작하는 `TestAuthFilter`

현재 단계에서는 각 도메인이 사용할 공통 계약을 먼저 구현했다. 실제 JWT와 SSE 티켓 구현이 완료되면 같은 계약을 유지한 채 필터와 Provider의 구현을 연결한다.

## 결정 이유

- 인증 책임을 공통 계층으로 모아 도메인별 중복 구현을 방지할 수 있다.
- 각 도메인은 JWT와 SSE 티켓의 차이를 알 필요가 없다.
- 일반 API와 SSE 컨트롤러가 같은 방식으로 현재 사용자를 전달받는다.
- 사용자 엔티티 대신 ID만 전달하여 도메인 간 결합을 줄일 수 있다.
- JWT와 티켓 구현이 완료되기 전에도 다른 도메인이 병렬로 개발할 수 있다.
- 임시 인증 방식이 최종 API 계약에 영향을 주지 않는다.
- 향후 인증 방식이 변경되어도 각 도메인의 컨트롤러와 서비스 코드를 유지할 수 있다.

## 예상되는 단점과 주의점

- 인증 흐름이 필터와 Argument Resolver로 나뉘어 있어 팀원이 전체 구조를 이해해야 한다.
- 요청에 저장하는 사용자 ID의 속성명과 타입을 공통 계약으로 관리해야 한다.
- `debug-auth` 프로필이 운영 환경에서 활성화되지 않도록 주의해야 한다.
- 일회용 티켓도 짧은 시간 동안 SSE 연결 권한을 가지므로 로그 노출과 재사용 방지 정책이 필요하다.
- 티켓 검증과 소모는 원자적으로 처리해야 한다.
- 기본 `EventSource`의 자동 재연결은 기존 URL을 다시 사용하므로 이미 소모된 티켓으로 재연결할 수 없다. 연결이 끊어졌을 때 새로운 티켓을 발급받아 `EventSource`를 다시 생성하는 정책이 필요하다.

## 추후 개선 및 확인 사항

- [ ] `JwtAuthFilter` 구현 및 공통 오류 응답 연결
- [ ] `SseTicketAuthFilter` 구현
- [ ] `TicketProvider` 구현체와 티켓 저장 방식 결정
- [ ] 티켓 TTL 및 난수 생성 정책 확정
- [ ] 티켓 검증과 소모의 원자성 보장
- [ ] 서버 및 프록시 로그의 티켓 쿼리 파라미터 마스킹
- [ ] SSE 연결 종료 시 새 티켓을 발급받는 재연결 정책 정의
- [ ] 인증이 필요한 경로와 공개 경로의 필터 적용 범위 정의
- [ ] `debug-auth` 없이 JWT와 SSE 티켓을 사용하는 통합 테스트 작성
- [ ] 최종 E2E 단계에서 임시 디버그 인증 사용 제거

> 이 문서는 codex의 도움을 받아 작성하였습니다
