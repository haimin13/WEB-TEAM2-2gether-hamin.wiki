# 4.7 Virtual Thread와 동시성 제한

이슈 #362(가상 스레드 전환), #495/#496(동시성 캡). [4.6 SSE Executor 구조](실시간-통신-SSE-Executor-구조)에서 다룬 fan-out 계열 executor(`auctionSseTaskExecutor`, `notificationFanOutTaskExecutor`)를 대상으로 한다.

## 왜 가상 스레드인가

Notification의 fan-out(`notificationFanOutTaskExecutor`)과 Auction의 브로드캐스트(`auctionSseTaskExecutor`)는 공유 자원(DB 등) 없이 순수 네트워크 send만 하는 워크로드다. `emitter.send()`는 블로킹 I/O이고, Tomcat 10.1+/JDK 21 조합에서는 블로킹 I/O가 가상 스레드 park를 지원하므로 이런 워크로드에는 실질적인 이득이 있다.

기본 프로필에서 느린 구독자 하나가 다른 구독자의 전송까지 지연시키는 트레이드오프는 [4.8](실시간-통신-SSE-이벤트-순서·중복·유실처리·느린-구독자) 참고. **세분화(유저/커넥션 1개당 독립 task)와 가상 스레드 전환(캡 제거)은 반드시 같은 PR에서 함께 반영해야 한다** — 지금의 bounded pool(core 4/max 8/queue 2000)에 세분화만 얹으면, 실제 유저·커넥션 수가 그 상한을 넘는 순간 `CountingCallerRunsPolicy`가 task를 제출한 스레드(Redis 구독 스레드 등)에서 동기 실행시켜버려 그 인스턴스의 메시지 처리 전체가 느린 클라이언트에 막히는 회귀가 생긴다.

## 프로필 — `sse-virtual-threads`

`local-sse`/`redis`와 동일한 프로필 배타 패턴을 그대로 따른다.

- **`sse-virtual-threads`**: executor를 가상 스레드로 바꾸고, 세분화(유저/커넥션 1개당 독립 task)도 같은 프로필에서 함께 켠다 — 이 문서가 다루는 가상 스레드 전환의 본 대상.
- **기본값(프로필 미지정)**: 배치 단위 `@Async` + bounded `ThreadPoolTaskExecutor`. 세분화나 풀 재산정을 하지 않는 비교/롤백용 baseline.

`@Async` 애노테이션 자체는 프로필 조건부로 걸 수 없어서, "executor 구현체"와 "async 경계 위치(배치 단위 vs 개별 단위)"를 함께 스위치하기 위해 **디스패처 전략 인터페이스**(`NotificationPushDispatcher`, `SseSendDispatcher`)로 뽑아 프로필별 구현체를 갈아 끼운다.

```java
// NotificationExecutorConfig — 같은 빈 이름, 프로필별 구현체 교체
@Bean(name = "notificationFanOutTaskExecutor")
@Profile("sse-virtual-threads")
public TaskExecutor notificationFanOutVirtualTaskExecutor() {
    return new VirtualThreadSseTaskExecutor("notification-fanout-", meterRegistry, "notification-sse", fanOutVirtualMaxConcurrency);
}

@Bean(name = "notificationFanOutTaskExecutor")
@Profile("!sse-virtual-threads")
public TaskExecutor notificationFanOutTaskExecutor() { /* 기존 ThreadPoolTaskExecutor */ }
```

`AuctionSseExecutorConfig`의 `auctionSseTaskExecutor`/`auctionSseBroadcastTaskExecutor`도 동일한 패턴이다. 빈 이름을 유지하기 때문에 `heartbeat()`처럼 세분화 대상이 아닌 메서드도 `@Async("...")` 참조를 안 건드리고 프로필에 따라 자동으로 가상 스레드를 타게 된다. `Executors.newVirtualThreadPerTaskExecutor()`를 `TaskExecutorAdapter`로 감싸는 방식도 가능했지만, Spring Boot 3.2+/4.x의 표준 패턴인 `SimpleAsyncTaskExecutor` + `setVirtualThreads(true)`가 더 idiomatic해서 이를 채택했다.

## 디스패처 — 유저/커넥션 1개당 독립 task로 세분화

```java
public interface NotificationPushDispatcher {
    void dispatch(Integer userId, NotificationResponse payload);
}

@Profile("sse-virtual-threads")
public class VirtualThreadNotificationPushDispatcher implements NotificationPushDispatcher {
    @Async("notificationFanOutTaskExecutor")
    public void dispatch(Integer userId, NotificationResponse payload) {
        connectionManager.push(userId, payload); // 유저 1명당 독립 task
    }
}

@Profile("!sse-virtual-threads")
public class SynchronousNotificationPushDispatcher implements NotificationPushDispatcher {
    public void dispatch(Integer userId, NotificationResponse payload) {
        connectionManager.push(userId, payload); // 호출 스레드에서 그대로 실행
    }
}
```

`sse-virtual-threads`는 유저 1명당 한 번 더(가상 스레드라 비용 없는) hop을 추가해 세분화한다 — 배치 단위 `@Async`(`NotificationPushRedisSubscriber.onMessage`/`LocalNotificationPushPublisher.publish()`)는 그대로 두고, 그 안에서 디스패처만 분기한다. 이 배치 단위 `@Async`를 없애고 async 여부를 디스패처에만 맡기면, 기본(`!sse-virtual-threads`) 프로필에서 `LocalNotificationPushPublisher.publish()` 전체가 호출자(origin의 async 컨텍스트)의 스레드에서 동기 실행돼버려 origin/subscriber 풀 공유 문제가 재발하기 때문에, 배치 단위 `@Async`는 유지한다.

Auction의 `broadcast()` 내부(`emitters.forEach`)도 같은 이유로 바깥 `@Async("auctionSseBroadcastTaskExecutor")`는 유지한 채, 내부 순회만 `SseSendDispatcher`(`SynchronousSseSendDispatcher`/`PerConnectionSseSendDispatcher`)로 분기한다.

## 세마포어 동시성 캡 — CPU 예산 보호 (#495/#496)

부하테스트로 확인한 문제: `sse-virtual-threads` 프로필에서 SSE 브로드캐스트가 backend CPU(2 vCPU 캡)를 거의 다 잡아먹어서, 같은 CPU를 나눠 써야 하는 입찰 처리 latency가 크게 저하됐다(SSE_VUS=0일 때 backend CPU 0.29 core, SSE_VUS=300일 때 1.996 core — SSE 하나가 약 1.7 core를 점유). 가상 스레드는 생성 비용이 거의 없어 무제한으로 뜨면 순간적으로 CPU를 전부 점유할 수 있다.

```java
public VirtualThreadSseTaskExecutor(String threadNamePrefix, MeterRegistry registry, String executorName, int maxConcurrency) {
    super(threadNamePrefix);
    setVirtualThreads(true);
    this.concurrencyLimiter = maxConcurrency > 0 ? new Semaphore(maxConcurrency) : null;
    ...
}

@Override
public void execute(Runnable task) {
    if (concurrencyLimiter != null) concurrencyLimiter.acquire(); // execute() 호출 스레드에서 블로킹
    ...
    super.execute(() -> {
        try { task.run(); ... } finally { ...; if (concurrencyLimiter != null) concurrencyLimiter.release(); }
    });
}
```

- `maxConcurrency`가 0이면 무제한(기존 동작 유지), 양수면 세마포어로 `execute()`의 동시 실행 개수를 제한한다.
- permit 획득은 `execute()` 호출 스레드(대개 브로드캐스터 자신의 가상 스레드)에서 블로킹하고, task 완료 시 반납한다 — 초과분은 대기열처럼 자연히 밀린다.
- `AUCTION_SSE_VIRTUAL_MAX_CONCURRENCY`/`NOTIFICATION_FANOUT_VIRTUAL_MAX_CONCURRENCY` 환경변수(기본 0)로 각 executor에 연결한다.
- 값 튜닝을 위한 부하테스트 스윕(무제한→200→100→50→25→10)은 코드 변경과 분리된 별도 작업으로 진행한다 — bid latency 회복과 `auction_sse_delivery_latency` 저하의 트레이드오프를 실측 후 결정한다.

> 이 문서는 claude의 도움을 받아 작성되었습니다.
