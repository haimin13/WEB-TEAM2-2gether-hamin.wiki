# MySQL InnoDB Lock 완전 정리

> 기준: MySQL 8.4 / InnoDB  
> 핵심: **InnoDB는 SQL의 WHERE 문장 자체가 아니라, 실행 계획이 실제로 스캔한 인덱스 레코드와 인덱스 구간을 잠근다.**

---

# 1. 락이 잡히는 실제 흐름

```text
SQL 조건
  ↓
Optimizer가 실행 계획과 인덱스 선택
  ↓
InnoDB가 인덱스 범위 스캔
  ↓
스캔한 인덱스 레코드와 필요한 Gap에 Lock 설정
  ↓
COMMIT 또는 ROLLBACK에서 해제
```

같은 결과를 반환하는 SQL도 다음에 따라 잠금 범위가 달라진다.

- 사용 인덱스
- UNIQUE 여부와 완전 동등 검색 여부
- 범위 조건 여부
- 격리 수준
- `SELECT`, `FOR SHARE`, `FOR UPDATE`, `UPDATE`, `DELETE` 구분
- 실제 스캔한 레코드 수
- Secondary Index 후 Clustered Index 접근 여부

MySQL 공식 문서는 locking read, `UPDATE`, `DELETE`가 일반적으로 SQL 처리 과정에서 **스캔한 모든 인덱스 레코드**에 Record Lock을 설정한다고 설명한다. 최종 WHERE 필터에서 제외된 행도 스캔 과정에 따라 잠길 수 있다.

---

# 2. Lock과 Latch

## Lock

트랜잭션 사이의 논리적 데이터 충돌을 조정한다.

- Record Lock
- Gap Lock
- Next-Key Lock
- Intention Lock
- AUTO_INCREMENT Lock
- Predicate Lock

특징:

- 트랜잭션 의미를 가짐
- 다른 트랜잭션을 대기시킬 수 있음
- Deadlock 대상
- 보통 Commit/Rollback까지 유지

## Latch

InnoDB 내부 메모리 구조를 짧게 보호한다.

- B+Tree 페이지 변경
- Buffer Pool 구조
- 내부 Mutex, RW-Lock

```text
Lock  = 트랜잭션 간 데이터 충돌 제어
Latch = 엔진 내부 자료구조의 순간적 보호
```

---

# 3. MVCC 조회와 Locking Read

## 일반 SELECT

```sql
SELECT * FROM orders WHERE order_id = 10;
```

일반적으로 Consistent Read다.

- Row Lock을 잡지 않음
- Read View에 맞는 버전 조회
- 필요하면 Undo Log로 과거 버전 재구성
- 다른 트랜잭션이 최신 Row를 잠가도 과거 버전을 읽을 수 있음

## 잠금 읽기

```sql
SELECT * FROM orders WHERE order_id = 10 FOR SHARE;
SELECT * FROM orders WHERE order_id = 10 FOR UPDATE;
```

- 현재 처리 가능한 최신 레코드를 조회
- 인덱스 레코드에 잠금 설정
- 호환되지 않는 잠금과 충돌
- 이후 변경 전에 상태가 바뀌지 않도록 보호

`REPEATABLE READ`에서 일반 SELECT와 `FOR UPDATE`는 서로 다른 결과를 볼 수 있다.

```text
일반 SELECT     = Snapshot Read
SELECT FOR UPDATE = Current/Locking Read
```

---

# 4. S Lock과 X Lock

## Shared Lock

```sql
SELECT * FROM products WHERE product_id = 1 FOR SHARE;
```

- 같은 Record에 여러 S Lock 가능
- 다른 S Lock과 호환
- UPDATE/DELETE에 필요한 X Lock은 차단

## Exclusive Lock

```sql
SELECT * FROM products WHERE product_id = 1 FOR UPDATE;
```

또는:

```sql
UPDATE products SET stock = stock - 1 WHERE product_id = 1;
```

- 다른 S/X Lock과 충돌
- 해당 Record의 변경을 독점

| 요청 \ 보유 | S | X |
|---|---:|---:|
| S | 허용 | 대기 |
| X | 대기 | 대기 |

일반 Snapshot SELECT는 X Lock이 있어도 Undo 버전을 읽을 수 있다.

---

# 5. Intention Lock

Row Lock과 Table Lock의 공존을 조정하는 테이블 수준 잠금이다.

- `IS`: Intention Shared
- `IX`: Intention Exclusive

```sql
UPDATE orders SET status = 'PAID' WHERE order_id = 10;
```

개념적으로:

```text
orders 테이블       : IX
order_id=10 레코드  : X
```

Intention Lock은 서로 다른 Row의 동시 UPDATE를 막지 않는다.

```text
T1: id=10 수정 → IX + Record X(10)
T2: id=20 수정 → IX + Record X(20)
```

두 IX는 호환된다.

| 요청 \ 보유 | IS | IX | S Table | X Table |
|---|---:|---:|---:|---:|
| IS | 허용 | 허용 | 허용 | 대기 |
| IX | 허용 | 허용 | 대기 | 대기 |
| S Table | 허용 | 대기 | 허용 | 대기 |
| X Table | 대기 | 대기 | 대기 | 대기 |

---

# 6. Record Lock

특정 인덱스 레코드 자체에 거는 잠금이다.

```sql
SELECT * FROM users WHERE user_id = 10 FOR UPDATE;
```

`user_id`가 PK인 완전 동등 검색이면 해당 Clustered Index Record를 잠근다.

```text
[8] [9] [10] [11]
         ↑
      Record X
```

중요:

```text
InnoDB Row Lock ≈ Index Record Lock
```

조건 컬럼에 인덱스가 없으면 Clustered Index를 넓게 스캔하면서 많은 레코드를 잠글 수 있다.

---

# 7. Gap Lock

인덱스 레코드 사이의 빈 구간을 잠근다.

인덱스 키:

```text
10, 20, 30
```

Gap:

```text
(10,20), (20,30), (30,+∞)
```

`(10,20)` Gap Lock은 기존 10과 20을 수정하지 못하게 하는 것이 아니라, 11~19 같은 새 키의 삽입을 막는다.

목적:

- Phantom 삽입 방지
- 범위 잠금 읽기의 결과 집합 보호

같은 Gap의 Gap Lock끼리는 공존할 수 있다. 핵심 충돌 대상은 그 Gap으로 들어오는 INSERT다.

---

# 8. Next-Key Lock

```text
Next-Key Lock = 앞쪽 Gap Lock + Record Lock
```

키가 `10,20,30`이면 Next-Key 구간은 개념적으로 다음과 같다.

```text
(-∞,10]
(10,20]
(20,30]
(30,+∞)
```

`REPEATABLE READ`에서 범위 locking read, UPDATE, DELETE는 일반적으로 Next-Key Lock으로 검색 범위와 Phantom 삽입을 막는다.

---

# 9. 존재하지 않는 키도 잠글 수 있다

```sql
SELECT * FROM orders WHERE order_id = 999 FOR UPDATE;
```

결과가 0행이어도 `999`가 삽입될 Gap을 잠글 수 있다.

```text
조회 결과 0행 ≠ Lock 0개
```

또한:

```sql
SELECT * FROM orders WHERE order_id > 100 FOR UPDATE;
```

현재 결과가 없어도 `(마지막 키,+∞)` 범위를 잠가 신규 큰 키 삽입을 막을 수 있다.

---

# 10. Insert Intention Lock

Gap에 삽입하려는 의도를 표시하는 특수 Gap Lock이다.

키가 `10,20`일 때:

```text
T1: 12 INSERT
T2: 18 INSERT
```

삽입 위치가 다르면 같은 큰 Gap 안에서도 서로 진행할 수 있다.

하지만 다른 트랜잭션이 `(10,20)` Gap 전체를 잠갔다면 두 INSERT 모두 대기한다.

---

# 11. UNIQUE 검색과 잠금 범위

## 완전한 UNIQUE 동등 검색

```sql
PRIMARY KEY (order_id)
```

```sql
SELECT * FROM orders WHERE order_id = 100 FOR UPDATE;
```

존재하는 행이면 일반적으로 Record Lock만 필요하다.

## 비고유 인덱스

```sql
INDEX idx_status(status)
```

```sql
SELECT * FROM orders WHERE status = 'READY' FOR UPDATE;
```

같은 값이 여러 건이므로 인덱스 범위와 Gap까지 잠길 수 있다.

## 복합 UNIQUE 일부 검색

```sql
UNIQUE (tenant_id, order_no)
```

```sql
WHERE tenant_id = 1 FOR UPDATE
```

전체 UNIQUE 키가 지정되지 않았으므로 단건 고유 검색이 아니다. 범위 잠금이 가능하다.

## 존재하지 않는 UNIQUE 키

레코드가 없으면 그 키가 들어갈 Gap을 잠글 수 있다.

---

# 12. SQL별 잠금

## 일반 SELECT

```sql
SELECT ...
```

- 일반적으로 MVCC Consistent Read
- Row Lock 없음
- 단, SERIALIZABLE·잠금 읽기·MDL은 별도

## SELECT FOR SHARE

```sql
SELECT ... FOR SHARE;
```

- 검색 Record에 S Lock
- 일반 Snapshot SELECT 허용
- UPDATE/DELETE 대기
- 범위면 Gap/Next-Key 가능

## SELECT FOR UPDATE

```sql
SELECT ... FOR UPDATE;
```

- 검색 Record에 X Lock
- 다른 쓰기·잠금 읽기 차단
- 범위면 Gap/Next-Key 가능

## UPDATE

```sql
UPDATE orders SET status='PAID' WHERE order_id=10;
```

대략:

1. 검색 인덱스 잠금
2. Clustered Record X Lock
3. 변경되는 Secondary Index 엔트리 수정
4. Undo/Redo 기록
5. Commit/Rollback까지 잠금 유지

## DELETE

- 검색 Record X Lock
- Clustered Row 삭제 마킹
- Secondary Index 처리
- FK 자식 검사
- CASCADE면 연쇄 X Lock

## INSERT

- 삽입 위치에 Insert Intention
- 새 Record에 X Lock
- PK/UNIQUE 중복 검사
- FK 부모 존재 검사
- 모든 Secondary Index 엔트리 삽입

---

# 13. Secondary Index로 검색할 때

```sql
CREATE INDEX idx_status ON users(status);
```

```sql
UPDATE users SET email='x@example.com' WHERE status='READY';
```

개념적 흐름:

```text
idx_status에서 READY 범위 스캔·잠금
  ↓
각 Secondary Record의 PK 확인
  ↓
Clustered Index Row 탐색·X Lock
  ↓
email 관련 Secondary Index가 있으면 추가 수정
```

즉 검색에 사용한 Secondary Index만 잠기는 것이 아니다.

```text
검색 Secondary Index
+ 실제 Row의 Clustered Index
+ 변경 대상 Secondary Index
```

가 모두 관련될 수 있다.

---

# 14. 인덱스가 없을 때

```sql
UPDATE users
SET status='DORMANT'
WHERE last_login_at < '2025-01-01';
```

`last_login_at` 인덱스가 없으면 Clustered Index Full Scan이 발생할 수 있다.

최종 수정이 100행이라도 1천만 레코드를 스캔하면 넓은 잠금과 긴 유지 시간이 발생할 수 있다.

영향:

- 다른 UPDATE/DELETE 대기
- INSERT 차단 범위 확대
- Deadlock 가능성 증가
- Lock Memory 증가
- Replica 적용 지연

따라서 **수정 대상 행 수가 아니라 스캔한 인덱스 레코드 수**를 봐야 한다.

---

# 15. 격리 수준별 차이

확인:

```sql
SELECT @@transaction_isolation;
```

## READ UNCOMMITTED

- Dirty Read 가능
- UPDATE/DELETE의 X Lock은 여전히 필요
- “Lock 없는 모드”가 아님

## READ COMMITTED

- 일반 SELECT마다 새 Read View
- 일반 검색의 Gap Lock이 크게 줄어듦
- UPDATE/DELETE에서 조건 불일치 Record Lock을 일찍 해제할 수 있음
- FK 검사와 Duplicate-Key 검사에는 Gap Lock 가능
- Phantom Read 가능

## REPEATABLE READ

InnoDB 기본값.

- 첫 Snapshot Read 기준 Read View 재사용
- 범위 잠금 읽기와 DML에서 Next-Key Lock 사용
- Phantom 삽입 방지
- Gap Lock 경합 증가 가능

## SERIALIZABLE

- 일반 SELECT도 잠금 읽기처럼 동작할 수 있음
- 읽기 잠금 증가
- 동시성 저하와 Deadlock 증가 가능

---

# 16. FOR UPDATE NOWAIT / SKIP LOCKED

## NOWAIT

```sql
SELECT * FROM jobs
WHERE job_id=10
FOR UPDATE NOWAIT;
```

이미 잠겨 있으면 기다리지 않고 즉시 오류.

적합:

- 빠른 실패 API
- 즉시 Retry 또는 다른 대상 선택

## SKIP LOCKED

```sql
SELECT job_id
FROM jobs
WHERE status='READY'
ORDER BY scheduled_at
LIMIT 100
FOR UPDATE SKIP LOCKED;
```

잠긴 Row를 건너뛴다.

적합:

- 여러 Worker의 작업 큐

주의:

- 전체 일관 목록용이 아님
- 결과가 비결정적
- 특정 Row가 반복적으로 건너뛰어질 수 있음

---

# 17. Lock Wait Timeout과 Deadlock

## Lock Wait

한 트랜잭션이 호환되지 않는 잠금 해제를 기다리는 상태다.

```sql
SHOW VARIABLES LIKE 'innodb_lock_wait_timeout';
```

시간 초과 시:

```text
Lock wait timeout exceeded
```

기본적으로 현재 Statement만 Rollback될 수 있으므로 애플리케이션은 트랜잭션 전체를 명시적으로 처리해야 한다.

## Deadlock

서로의 Lock을 순환 대기한다.

```text
T1: A 보유 → B 대기
T2: B 보유 → A 대기
```

InnoDB는 탐지 시 하나를 Victim으로 선정해 Rollback한다.

```text
Deadlock  = 순환 탐지 후 즉시 희생 가능
Lock Wait = 선행 트랜잭션을 기다리다가 Timeout
```

---

# 18. Deadlock 예제

T1:

```sql
BEGIN;
UPDATE accounts SET balance=balance-1000 WHERE account_id=1;
UPDATE accounts SET balance=balance+1000 WHERE account_id=2;
```

T2:

```sql
BEGIN;
UPDATE accounts SET balance=balance-1000 WHERE account_id=2;
UPDATE accounts SET balance=balance+1000 WHERE account_id=1;
```

순서:

```text
T1: account 1 Lock
T2: account 2 Lock
T1: account 2 대기
T2: account 1 대기
```

해결 원칙:

```sql
SELECT *
FROM accounts
WHERE account_id IN (?, ?)
ORDER BY account_id
FOR UPDATE;
```

항상 작은 ID부터 잠그도록 모든 코드 경로를 통일한다.

---

# 19. Deadlock 최소화

1. 모든 코드에서 같은 테이블·Row 순서로 잠금
2. PK 정렬 순서로 여러 Row 처리
3. 트랜잭션을 짧게 유지
4. Lock 획득 후 외부 API 호출 금지
5. 적절한 인덱스로 스캔·잠금 범위 축소
6. 대량 DML을 작은 Batch로 분할
7. Deadlock 시 전체 트랜잭션 Retry
8. Retry에 Backoff와 Jitter 적용
9. 외부 요청과 이벤트는 멱등성 보장
10. 장기 Batch와 OLTP 요청 분리

Deadlock은 완전히 제거하기보다 **줄이고 안전하게 재시도하는 것**이 목표다.

---

# 20. Foreign Key와 잠금

## 자식 INSERT

```sql
INSERT INTO orders(order_id, customer_id) VALUES (1,100);
```

부모 `customers(100)` 존재를 확인하며 부모 Record에 공유 성격의 Lock이 설정될 수 있다.

동시 부모 DELETE와 충돌한다.

## 부모 DELETE

```sql
DELETE FROM customers WHERE customer_id=100;
```

- RESTRICT: 자식 존재 확인 후 거부
- CASCADE: 자식 Row DELETE와 X Lock 확장
- SET NULL: 자식 Row UPDATE와 X Lock 확장

부모 한 행이 수만 자식 Row를 잠글 수 있다.

```text
Parent 1
→ Child 10,000
→ Grandchild 100,000
```

CASCADE는 편의 문법이 아니라 연쇄 DML이다.

---

# 21. AUTO_INCREMENT Lock

확인:

```sql
SHOW VARIABLES LIKE 'innodb_autoinc_lock_mode';
```

개념적 모드:

- 0: traditional
- 1: consecutive
- 2: interleaved

단순 INSERT, 다중 Row INSERT, `INSERT ... SELECT`, 복제 방식에 따라 할당 동시성과 연속성이 달라진다.

AUTO_INCREMENT는 유일한 증가 값을 제공하지만 Gap 없는 번호를 보장하지 않는다.

---

# 22. Metadata Lock

Row Lock과 별개로 MySQL Server 계층에서 테이블 정의를 보호한다.

DML도 테이블 정의가 실행 중 변경되지 않도록 MDL을 가진다.

전형적인 장애:

세션 A:

```sql
BEGIN;
SELECT * FROM orders WHERE order_id=1;
-- COMMIT 안 함
```

세션 B:

```sql
ALTER TABLE orders ADD COLUMN memo VARCHAR(100);
-- MDL 대기
```

이후 신규 DML이 대기 중인 ALTER 뒤에 줄을 서면서 연결이 고갈될 수 있다.

```text
장기 Transaction
→ ALTER 대기
→ 신규 DML도 대기
→ 장애처럼 확산
```

DDL 전에는 장기 트랜잭션, Idle in Transaction, FK 그래프를 확인해야 한다.

---

# 23. Spring/JPA와 InnoDB Lock

## 비관적 락

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select a from Auction a where a.id = :id")
Optional<Auction> findByIdForUpdate(Long id);
```

보통 다음 SQL로 연결된다.

```sql
SELECT ... FROM auction WHERE id=? FOR UPDATE;
```

중요:

- Entity 객체 자체에 추상 락이 붙는 것이 아님
- 실제 InnoDB 인덱스 레코드가 잠김
- 생성 SQL과 실행 계획이 잠금 범위를 결정
- 트랜잭션 종료까지 유지
- 외부 API 호출이 트랜잭션 안에 있으면 Lock도 오래 유지

## 낙관적 락

```java
@Version
private Long version;
```

```sql
UPDATE auction
SET current_price=?, version=version+1
WHERE auction_id=? AND version=?;
```

영향 행이 0이면 충돌.

하지만 최종 UPDATE 순간에는 InnoDB X Lock이 필요하다.

```text
낙관적 락 ≠ DB Lock을 전혀 사용하지 않음
```

---

# 24. 경매 시스템 적용

## 비관적 직렬화

```sql
BEGIN;

SELECT auction_id, current_price, highest_bidder_id, status
FROM auctions
WHERE auction_id=?
FOR UPDATE;

-- 종료 상태, 최소 입찰가, 잔액 검증
-- 입찰 이력 INSERT
-- 현재가 UPDATE

COMMIT;
```

PK 단건이므로 잠금 범위가 명확하다.

장점:

- 구현과 정합성이 명확
- 같은 경매 입찰 직렬화

단점:

- 인기 경매 Row Hotspot
- 트랜잭션이 길면 대기 증가

## 조건부 원자 UPDATE

```sql
UPDATE auctions
SET current_price=?,
    highest_bidder_id=?,
    version=version+1
WHERE auction_id=?
  AND status='OPEN'
  AND current_price < ?
  AND version=?;
```

영향 행 수로 성공 여부 판단.

- 사전 FOR UPDATE Round Trip 감소 가능
- Lock 유지 시간 단축
- 실패 시 전체 업무 재시도
- 입찰 이력·잔액 동결과 같은 트랜잭션에서 처리
- 요청 Idempotency Key 필요

---

# 25. Lock 모니터링

## 현재 Lock

```sql
SELECT *
FROM performance_schema.data_locks;
```

주요 컬럼:

- `ENGINE_TRANSACTION_ID`
- `OBJECT_SCHEMA`
- `OBJECT_NAME`
- `INDEX_NAME`
- `LOCK_TYPE`
- `LOCK_MODE`
- `LOCK_STATUS`
- `LOCK_DATA`

예시 모드:

```text
S
X
IS
IX
X,GAP
X,REC_NOT_GAP
```

## 대기 관계

```sql
SELECT *
FROM performance_schema.data_lock_waits;
```

## 보기 편한 sys View

```sql
SELECT *
FROM sys.innodb_lock_waits;
```

## 최근 Deadlock과 InnoDB 상태

```sql
SHOW ENGINE INNODB STATUS\G
```

빈번한 Deadlock 로그:

```sql
SET GLOBAL innodb_print_all_deadlocks = ON;
```

Error Log 증가를 고려한다.

## 장기 트랜잭션

```sql
SELECT *
FROM information_schema.innodb_trx
ORDER BY trx_started;
```

---

# 26. Lock 진단 순서

```text
1. Waiting Session 확인
2. Blocking Transaction 확인
3. Blocking SQL과 Transaction 시작 시각 확인
4. 사용 인덱스와 Scan Row 수 확인
5. 트랜잭션 안에서 먼저 실행된 SQL 확인
6. 외부 API·사용자 대기 여부 확인
7. FK·CASCADE·Trigger 확인
8. Deadlock Graph 확인
9. Kill 여부 판단
10. 인덱스·접근 순서·트랜잭션 경계 수정
```

중요한 조합:

```sql
EXPLAIN ANALYZE ...;
SELECT * FROM performance_schema.data_locks;
SELECT * FROM performance_schema.data_lock_waits;
SHOW ENGINE INNODB STATUS\G
```

---

# 27. 흔한 오해

## “WHERE에 맞는 행만 잠긴다”

실제 스캔한 인덱스 레코드가 중요하다.

## “Row Lock이니까 Full Scan이어도 다른 행은 안전하다”

Full Scan이면 수많은 인덱스 레코드를 잠글 수 있다.

## “SELECT는 락을 잡지 않는다”

`FOR SHARE`, `FOR UPDATE`, SERIALIZABLE, MDL은 다르다.

## “결과가 0행이면 잠금도 없다”

해당 값이 들어갈 Gap이 잠길 수 있다.

## “UNIQUE 인덱스는 항상 Record Lock만 잡는다”

복합 UNIQUE 일부 검색, 범위 검색, 존재하지 않는 값은 다르다.

## “READ COMMITTED는 Gap Lock이 없다”

FK와 Duplicate-Key 검사에서는 Gap Lock이 가능하다.

## “낙관적 락은 DB Lock이 없다”

최종 UPDATE에는 X Lock이 필요하다.

## “인덱스가 많을수록 무조건 좋다”

검색 범위는 줄 수 있지만, 변경할 Secondary Index와 페이지 경합은 늘어난다.

---

# 28. 체크리스트

## SQL·인덱스

- [ ] 잠금 SQL이 사용하는 인덱스를 확인했는가?
- [ ] `EXPLAIN ANALYZE` 실제 Scan Row를 확인했는가?
- [ ] PK/UNIQUE 완전 동등 검색인가?
- [ ] 범위 조건의 Gap/Next-Key Lock을 예상했는가?
- [ ] Secondary 탐색 후 Clustered Row Lock을 고려했는가?
- [ ] 함수·CAST가 인덱스 사용을 깨지 않는가?

## 트랜잭션

- [ ] Lock 이후 외부 API 호출이 없는가?
- [ ] 긴 계산·사용자 대기가 없는가?
- [ ] 여러 Row와 테이블의 접근 순서가 일관적인가?
- [ ] Deadlock Retry가 전체 트랜잭션 단위인가?
- [ ] Retry 로직이 멱등적인가?

## 격리 수준

- [ ] REPEATABLE READ가 정말 필요한가?
- [ ] READ COMMITTED로 Gap 경합을 줄일 수 있는가?
- [ ] Snapshot Read와 Current Read를 혼용하는가?
- [ ] Phantom 방지가 실제 업무 요구인가?

## 운영

- [ ] `data_locks`, `data_lock_waits`를 조회할 수 있는가?
- [ ] Deadlock 로그를 수집하는가?
- [ ] 장기 트랜잭션을 모니터링하는가?
- [ ] Lock Timeout을 무작정 늘리지 않았는가?
- [ ] DDL 전 Metadata Lock 영향을 확인하는가?
- [ ] 대량 Batch가 OLTP Row를 오래 잠그지 않는가?

---

# 29. 핵심 요약

1. **InnoDB Row Lock은 인덱스 레코드 기반이다.**
2. **Record는 기존 키, Gap은 삽입 위치, Next-Key는 둘을 함께 보호한다.**
3. **완전한 UNIQUE 동등 검색은 잠금 범위를 줄이기 쉽다.**
4. **인덱스가 없으면 스캔과 잠금 범위가 함께 넓어진다.**
5. **일반 SELECT는 Snapshot, FOR UPDATE는 현재 버전을 잠근다.**
6. **격리 수준이 Gap Lock과 Read View 시점을 바꾼다.**
7. **Deadlock은 접근 순서 통일·짧은 트랜잭션·Retry로 처리한다.**
8. **FK와 CASCADE는 부모·자식 방향으로 Lock을 확장한다.**
9. **DDL 장애는 Row Lock이 아니라 Metadata Lock일 수 있다.**
10. **Spring/JPA 락도 최종적으로 SQL과 InnoDB 인덱스 잠금이다.**

---

# 30. 공식 참고 자료

1. InnoDB Locking  
   https://dev.mysql.com/doc/refman/8.4/en/innodb-locking.html

2. Locks Set by Different SQL Statements in InnoDB  
   https://dev.mysql.com/doc/refman/8.4/en/innodb-locks-set.html

3. Transaction Isolation Levels  
   https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html

4. Consistent Nonlocking Reads  
   https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html

5. Locking Reads  
   https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html

6. Deadlocks in InnoDB  
   https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks.html

7. How to Minimize and Handle Deadlocks  
   https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks-handling.html

8. Performance Schema data_locks  
   https://dev.mysql.com/doc/refman/8.4/en/performance-schema-data-locks-table.html

9. Performance Schema data_lock_waits  
   https://dev.mysql.com/doc/refman/8.4/en/performance-schema-data-lock-waits-table.html

10. AUTO_INCREMENT Handling  
    https://dev.mysql.com/doc/refman/8.4/en/innodb-auto-increment-handling.html

11. Metadata Locking  
    https://dev.mysql.com/doc/refman/8.4/en/metadata-locking.html

12. FOREIGN KEY Constraints  
    https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html

13. InnoDB Multi-Versioning  
    https://dev.mysql.com/doc/refman/8.4/en/innodb-multi-versioning.html

이 문서는 chatgpt의 도움을 받아 작성되었습니다.