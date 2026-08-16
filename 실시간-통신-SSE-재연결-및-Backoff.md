# 4.5 SSE 재연결 및 Backoff

세 스트림의 재연결 전략은 서로 다르다 — 공개 경매 스트림은 브라우저 기본 동작에 맡기고, 개인화 스트림(알림/지갑)은 인증 실패를 스스로 판별해야 해서 직접 구현했다.

## 공개 Auction SSE — 브라우저 기본 재연결

`useAuctionStream`은 별도 재연결 로직이 없다. 서버가 연결 수립 시 보낸 `reconnectTime`(3초)을 기준으로 브라우저 `EventSource`가 자동 재연결하고, 공유 연결이 다시 `open`되면 프론트가 한 번만 재연결 신호를 발행해 활성 화면의 React Query를 무효화한다 — REST가 최신 상태를 다시 가져오는 구조라, 재연결 자체의 성패를 프론트가 직접 관리할 필요가 없다(인증이 없는 공개 스트림이라 "인증 실패로 무한 재시도"라는 문제 자체가 없음).

> **잠재적 이슈**: 백오프 없이 고정 3초 간격으로 무한 재시도하는 구조라, 서버 장애 복구 시점에 연결돼 있던 클라이언트들이 동시에(3초 배수로) 몰려 재연결 폭주(thundering herd)를 만들 수 있다. 트래픽 규모가 작을 땐 감수할 만하지만, 규모가 커지면 알림/지갑처럼 지수 백오프(+jitter)를 도입할 필요가 있다.

## 개인화 스트림(알림/지갑) — 왜 직접 구현했나

`useNotificationStream`/`useWalletStream`은 초기엔 고정 지연(2초) 재시도만 했다. 문제는 **세션이 죽은 상태에서도 재연결이 영원히 반복**되는 것이었다 — `EventSource`의 `error` 이벤트는 상태 코드를 노출하지 않아서, 네트워크 일시 장애든 401(세션 만료)이든 `onerror`만 뜬다. `AuthProvider`도 초기 마운트 때 `/api/auth/me`를 한 번 호출할 뿐 이후 재검증 트리거가 없어서, 세션이 쿠키 만료나 서버 강제 로그아웃으로 죽어도 `status`는 계속 `authenticated`로 남아 SSE가 고정 2초 간격으로 무한 재시도했다.

> 참고: 세션 전환 이전 JWT 시절엔 `useWalletStream`이 매 재시도마다 티켓을 새로 발급받는 구조라 재연결 실패의 원인이 하나 더 있었지만, 세션 쿠키 인증으로 바뀌면서(현재 `useWalletStream`은 `EventSource(streamUrl(), {withCredentials: true})`로 세션 쿠키만 사용) 그 원인은 이미 사라졌다. 아래는 남은 원인(인증 실패 판별 불가)에 대한 해결책이다.

## 지수 백오프 + 세션 재검증

```ts
// frontend/src/hooks/sseReconnectPolicy.ts
export const SSE_RECONNECT_BASE_DELAY_MS = 2_000;
export const SSE_RECONNECT_MAX_DELAY_MS = 30_000;
export const SSE_REVALIDATE_AFTER_FAILURES = 5;

export function nextSseReconnectDelayMs(consecutiveFailures: number): number {
  const exponent = Math.max(0, consecutiveFailures - 1);
  return Math.min(SSE_RECONNECT_BASE_DELAY_MS * 2 ** exponent, SSE_RECONNECT_MAX_DELAY_MS);
}

export function shouldRevalidateSession(consecutiveFailures: number): boolean {
  return consecutiveFailures > 0 && consecutiveFailures % SSE_REVALIDATE_AFTER_FAILURES === 0;
}
```

지연 시퀀스: 2s → 4s → 8s → 16s → 30s(상한, 이후 고정). 실제 장애 사례("3초 간격 6,376회 재시도")보다 훨씬 완만하다.

**"인증 실패냐 아니냐"를 매 실패마다 단정하지 않는다** — 연속 실패 횟수가 5의 배수가 될 때만 `/api/auth/me`로 실제 세션 상태를 확인한다.

```ts
export async function revalidateSession(): Promise<boolean> {
  try {
    const current = await request<CurrentAccountResponseDto>('/api/auth/me', {credentials: 'include'});
    if (getSessionUserId() !== current.userId) setSessionUserId(current.userId);
    return true;
  } catch {
    setSessionUserId(null);
    clearCsrfToken();
    return false;
  }
}
```

- 재검증 결과 세션이 살아있으면: 지수 백오프를 그대로 계속한다(백엔드가 잠깐 내려간 경우를 로그아웃으로 오판하지 않기 위함).
- 세션이 죽었으면: `AuthProvider.initialize()`의 실패 처리와 동일하게 `setSessionUserId(null)` + `clearCsrfToken()`을 호출한다. `AuthProvider.status`가 `anonymous`로 바뀌면 훅 호출부의 `enabled`가 `false`로 넘어가면서 effect cleanup이 타이머/`EventSource`를 정리한다 — 훅 내부에 별도의 "포기" 상태가 필요 없다. `anonymous` 전환은 이미 `RequireAuth`가 감지해 로그인 필요 토스트 + 리다이렉트로 이어진다(기존 경로 재사용, 새 UI 상태를 추가하지 않음).
- 성공 시 CSRF 토큰은 재발급하지 않는다 — 세션이 살아있으면 기존 토큰도 유효하므로 매 재검증마다 `/api/auth/csrf`를 추가로 부를 이유가 없다.

## 실제 구현 (두 훅 공통 패턴)

```ts
const handleFailure = () => {
  consecutiveFailures += 1;
  if (shouldRevalidateSession(consecutiveFailures)) void revalidateSession();
  reconnect(); // nextSseReconnectDelayMs(consecutiveFailures) 지연 후 재연결
};

eventSource.onopen = () => { consecutiveFailures = 0; /* 성공 시 리셋 */ };
eventSource.onerror = () => { eventSource?.close(); eventSource = null; handleFailure(); };
```

`consecutiveFailures`는 각 훅의 effect 스코프 지역 변수로 두고, 연결 성공(`onopen`) 시 0으로 리셋한다.
- `useWalletStream`은 여기에 더해 재연결 성공(`opened`가 이미 true인 상태에서 다시 `onopen`) 시 `GET /api/wallet`로 잔액을 재조회해, 끊긴 동안 놓친 SSE 이벤트가 있어도 최신 스냅샷으로 캐치업한다 — 이때도 조회 시작 시점의 `walletVersion`과 조회 완료 시점의 값을 비교해, 그 사이 새 SSE가 이미 더 높은 버전을 반영했다면 오래된 조회 결과로 덮어쓰지 않는다.

세션이 아직 살아있는데 SSE만 계속 실패하는 경우(예: 프록시/방화벽이 SSE만 차단)는 별도 사용자 노출 UI를 추가하지 않는다 — 30초 상한 자체가 서버 부하 문제를 해결하고, "인증 영구 실패"라는 핵심 시나리오가 아니기 때문이다.

> 이 문서는 claude의 도움을 받아 작성되었습니다.
