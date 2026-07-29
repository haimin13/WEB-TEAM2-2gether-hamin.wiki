# MySQL InnoDB 제약 조건(Constraints) 설계·운영 가이드

> 기준 버전: MySQL 8.4 / InnoDB  
> 연결 주제: InnoDB Page, 인덱스, 데이터 타입, JOIN, 락, 테이블 분리

---

# 0. 제약 조건을 바라보는 핵심 관점

제약 조건은 단순 문법이 아니라 다음을 위한 데이터베이스의 최종 방어선이다.

1. 데이터 무결성 보장
2. 모든 애플리케이션·배치·관리자 SQL에 동일한 규칙 적용
3. 동시성 상황에서 중복과 고아 데이터 방지
4. 잘못된 상태를 사후 탐지하지 않고 쓰기 시점에 차단

반면 다음 비용도 발생한다.

- INSERT·UPDATE·DELETE 시 검증용 인덱스 탐색
- Unique/FK 인덱스 페이지 수정
- 부모·자식 레코드 잠금
- CASCADE 연쇄 DML
- Metadata Lock 범위 확대
- 기존 테이블에 제약을 추가할 때 전체 데이터 검증

```text
제약 조건의 가치
= 무결성 보장 효과
- 쓰기·락·DDL 운영 비용
```

핵심 업무 데이터에서는 대개 무결성 보장 효과가 훨씬 크지만, CASCADE와 대형 테이블의 제약 추가는 운영 비용까지 계산해야 한다.

---

# 1. 제약 조건과 관련 속성

| 종류 | 역할 |
|---|---|
| `PRIMARY KEY` | 행을 유일하게 식별 |
| `UNIQUE` | 컬럼 또는 컬럼 조합의 중복 방지 |
| `FOREIGN KEY` | 부모·자식 참조 무결성 보장 |
| `CHECK` | 행의 값이 조건식을 만족하는지 검증 |
| `NOT NULL` | NULL 저장 금지 |
| `DEFAULT` | 값 생략 시 기본값 제공 |
| `AUTO_INCREMENT` | 정수 식별자 자동 생성 |
| Generated Column | 다른 컬럼의 표현식으로 값 생성 |

`NOT NULL`, `DEFAULT`, `AUTO_INCREMENT`는 컬럼 속성으로 분류되기도 하지만 무결성 설계에서는 제약 조건과 함께 판단해야 한다.

---

# 2. PRIMARY KEY

## 2.1 기본 의미

```sql
CREATE TABLE users (
    user_id BIGINT UNSIGNED NOT NULL,
    email VARCHAR(320) NOT NULL,
    PRIMARY KEY (user_id)
) ENGINE=InnoDB;
```

PRIMARY KEY는 다음 특성을 가진다.

- 값이 유일하다.
- 구성 컬럼은 NULL을 허용하지 않는다.
- 테이블당 하나만 존재한다.
- 복합 PK가 가능하다.
- InnoDB에서는 Clustered Index가 된다.

```text
PRIMARY KEY
= UNIQUE + NOT NULL + 대표 식별자 + Clustered Index
```

## 2.2 InnoDB에서 특별한 이유

Clustered Index Leaf Page에는 행 전체가 저장된다.

```text
[ PK | 일반 컬럼들 ... ]
```

모든 Secondary Index Leaf Record에는 PK가 함께 저장된다.

```text
Secondary Key + Primary Key
```

따라서 PK 폭은 다음에 영향을 준다.

- 모든 Secondary Index 크기
- 페이지당 인덱스 엔트리 수
- Buffer Pool 효율
- Secondary → Clustered Lookup 비용
- 자식 테이블 FK 폭
- 페이지 분할과 삽입 지역성

좋은 PK는 보통 짧고, 변경되지 않으며, 가능한 한 단순하다.

## 2.3 자연키와 대리키

### 자연키

업무적으로 이미 유일한 값이다.

```text
이메일, 사업자 번호, 외부 주문번호, 국가 코드
```

장점:

- 업무 의미가 직접 드러난다.
- 별도 식별자가 필요 없을 수 있다.

단점:

- 길거나 변경될 수 있다.
- 개인정보일 수 있다.
- 모든 Secondary Index와 FK가 커질 수 있다.

### 대리키

```sql
user_id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY
```

장점:

- 짧고 안정적이다.
- FK와 JOIN이 단순해진다.
- 업무 키 변경과 물리 관계를 분리한다.

단점:

- 업무상 중복은 별도 UNIQUE가 필요하다.

```sql
CREATE TABLE users (
    user_id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(320) NOT NULL,
    CONSTRAINT uq_users_email UNIQUE (email)
);
```

대리키를 만들었다고 이메일이나 외부 주문번호의 중복 문제가 해결되는 것은 아니다.

## 2.4 복합 PK

```sql
PRIMARY KEY (tenant_id, user_id)
```

장점:

- 테넌트별 Row가 Clustered Index에서 모인다.
- 테넌트 단위 조회에 유리할 수 있다.

단점:

- 모든 Secondary Index에 두 컬럼이 포함된다.
- 모든 자식 FK도 두 컬럼을 가질 수 있다.
- JOIN과 ORM 모델이 복잡해진다.

## 2.5 PK를 나중에 추가하는 비용

```sql
ALTER TABLE orders
ADD PRIMARY KEY (order_id);
```

InnoDB에서는 Clustered Index를 다시 구성해야 하므로 대형 테이블에서는 비싼 작업이다.

- 테이블 데이터 재배치
- Secondary Index 재구성 영향
- 대량 I/O
- 임시 공간 사용
- Metadata Lock 대기 가능

PK는 가급적 테이블 생성 시점에 정의한다.

---

# 3. UNIQUE

## 3.1 역할

```sql
CONSTRAINT uq_users_email UNIQUE (email)
```

UNIQUE는 InnoDB에서 Unique Index를 통해 구현된다.

```text
무결성 제약 + 인덱스 접근 경로
```

## 3.2 PRIMARY KEY와 차이

| 항목 | PRIMARY KEY | UNIQUE |
|---|---|---|
| 테이블당 개수 | 1개 | 여러 개 |
| NULL | 불가 | 가능 |
| InnoDB 구조 | Clustered Index | 일반적으로 Secondary Index |
| 역할 | 대표 식별자 | 후보키·업무 중복 방지 |

## 3.3 UNIQUE와 NULL

MySQL의 UNIQUE 인덱스는 여러 NULL을 허용할 수 있다.

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    phone VARCHAR(30) NULL,
    UNIQUE KEY uq_phone (phone)
);
```

다음 두 행은 허용될 수 있다.

```sql
INSERT INTO users VALUES (1, NULL);
INSERT INTO users VALUES (2, NULL);
```

따라서 요구사항을 구분한다.

```text
값이 있으면 중복 금지, 값이 없는 행은 여러 개 허용
→ NULL + UNIQUE

모든 행에 값이 있고 중복 금지
→ NOT NULL + UNIQUE
```

## 3.4 복합 UNIQUE

```sql
UNIQUE KEY uq_tenant_email (tenant_id, email)
```

같은 테넌트 내에서만 이메일 중복을 막는다.

구성 컬럼 중 NULL이 있으면 예상보다 중복 허용 범위가 넓어질 수 있으므로 업무상 필수 컬럼은 `NOT NULL`을 함께 사용한다.

## 3.5 애플리케이션 사전 검사만으로는 부족하다

```sql
SELECT COUNT(*) FROM users WHERE email = ?;
-- 0이면 INSERT
```

두 트랜잭션이 동시에 0을 확인할 수 있다.

```text
T1: 중복 없음
T2: 중복 없음
T1: INSERT
T2: INSERT
```

동시성 상황에서 최종 중복을 막는 것은 Unique Index다.

권장 방식:

1. 사용자 경험을 위해 애플리케이션에서 사전 검사
2. DB의 UNIQUE가 최종 보장
3. Duplicate Key 오류를 정상 충돌 흐름으로 처리

## 3.6 쓰기 비용

INSERT마다 Unique Index를 탐색해 중복 여부를 확인하고 인덱스 엔트리를 삽입한다.

UNIQUE가 많을수록:

- 인덱스 탐색 증가
- 페이지 수정 증가
- Redo 증가
- 동시 삽입 충돌 가능성 증가

## 3.7 `INSERT IGNORE` 주의

```sql
INSERT IGNORE INTO users (email)
VALUES ('a@example.com');
```

중복 행이 오류 대신 경고로 처리되고 건너뛰어질 수 있다.

- 일부 행만 반영될 수 있다.
- 애플리케이션이 실패를 놓칠 수 있다.
- 반드시 영향 행 수와 `SHOW WARNINGS`를 확인해야 한다.

---

# 4. NOT NULL

```sql
name VARCHAR(100) NOT NULL
```

다음 값은 서로 다르다.

```text
NULL
''
0
'UNKNOWN'
```

필수값은 `NOT NULL`로 강제하되, 실제로 값이 아직 없는 상태가 의미 있다면 NULL을 허용한다.

```sql
ordered_at DATETIME NOT NULL,
shipped_at DATETIME NULL
```

## 4.1 NOT NULL과 DEFAULT

```sql
status VARCHAR(20) NOT NULL DEFAULT 'READY'
```

- 컬럼 생략: `'READY'` 사용
- 명시적 `NULL`: NOT NULL 위반

## 4.2 SQL Mode 영향

MySQL 8.4 기본 SQL mode에는 `STRICT_TRANS_TABLES`가 포함된다.

Strict Mode에서는 필수 컬럼 누락이나 잘못된 타입 입력이 오류로 처리된다. Strict Mode가 꺼져 있으면 MySQL이 0이나 빈 문자열 같은 암시적 기본값을 넣고 경고만 낼 수 있다.

```sql
SELECT @@sql_mode;
```

운영 환경에서는 Strict Mode를 유지하고, 제약 위반을 조용히 보정하는 동작에 의존하지 않는 것이 좋다.

---

# 5. DEFAULT

```sql
status VARCHAR(20) NOT NULL DEFAULT 'READY'
```

DEFAULT는 INSERT에서 컬럼이 생략됐을 때 사용할 값을 정의한다.

좋은 예:

```sql
is_active BOOLEAN NOT NULL DEFAULT TRUE,
retry_count INT UNSIGNED NOT NULL DEFAULT 0,
created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
```

위험한 예:

```sql
customer_id BIGINT NOT NULL DEFAULT 0,
email VARCHAR(320) NOT NULL DEFAULT ''
```

이런 기본값은 애플리케이션 입력 누락을 숨기고 가짜 참조값이나 중복 문제를 만들 수 있다.

판단 질문:

```text
이 값은 정말 자연스러운 초기 상태인가?
아니면 필수 입력 누락을 감추는가?
```

---

# 6. CHECK

## 6.1 값 범위 검증

```sql
CREATE TABLE products (
    product_id BIGINT UNSIGNED PRIMARY KEY,
    price DECIMAL(12, 2) NOT NULL,
    stock INT NOT NULL,

    CONSTRAINT chk_products_price CHECK (price >= 0),
    CONSTRAINT chk_products_stock CHECK (stock >= 0)
);
```

## 6.2 컬럼 간 관계

```sql
CREATE TABLE reservations (
    reservation_id BIGINT PRIMARY KEY,
    starts_at DATETIME NOT NULL,
    ends_at DATETIME NOT NULL,

    CONSTRAINT chk_reservation_period
        CHECK (ends_at > starts_at)
);
```

CHECK는 데이터 타입만으로 표현할 수 없는 행 내부 규칙에 적합하다.

## 6.3 CHECK와 NULL

```sql
price DECIMAL(12, 2) NULL,
CHECK (price > 0)
```

`price = NULL`이면 조건 결과가 `UNKNOWN`이 되어 통과할 수 있다.

값이 반드시 필요하다면:

```sql
price DECIMAL(12, 2) NOT NULL,
CHECK (price > 0)
```

## 6.4 한계

CHECK는 같은 Row 내부 규칙에 적합하다. 다음 규칙은 CHECK만으로 해결하기 어렵다.

- 다른 테이블 값과 비교
- 다른 Row와 시간 구간 중복 금지
- 사용자당 활성 주문 최대 5개
- 다른 Row들의 합계 제한

이런 규칙은 UNIQUE, FK, 트랜잭션, 잠금, 별도 집계 테이블 또는 서비스 로직으로 처리한다.

## 6.5 이름을 명시한다

```sql
CONSTRAINT chk_orders_amount_positive
CHECK (total_amount >= 0)
```

명시적인 이름은 오류 분석과 마이그레이션에 유리하다. MySQL에서는 CHECK 이름이 같은 Schema 안에서 유일해야 한다.

---

# 7. FOREIGN KEY

## 7.1 역할

```sql
CREATE TABLE customers (
    customer_id BIGINT UNSIGNED PRIMARY KEY
);

CREATE TABLE orders (
    order_id BIGINT UNSIGNED PRIMARY KEY,
    customer_id BIGINT UNSIGNED NOT NULL,

    CONSTRAINT fk_orders_customer
        FOREIGN KEY (customer_id)
        REFERENCES customers(customer_id)
);
```

존재하지 않는 부모를 참조하는 자식 Row를 차단한다.

## 7.2 FK가 막는 문제

```text
orders.customer_id = 100
customers에 100이 없음
```

이런 고아 데이터는 애플리케이션 버그, 배치, 관리자 SQL, 마이그레이션, 동시성 문제로 생길 수 있다.

## 7.3 타입 일치

부모·자식 대응 컬럼은 다음을 맞춘다.

- 데이터 타입
- 정수 크기
- `SIGNED` / `UNSIGNED`
- DECIMAL 정밀도
- 문자셋
- Collation
- 복합 FK 컬럼 순서

```sql
customers.customer_id BIGINT UNSIGNED
orders.customer_id    BIGINT UNSIGNED
```

## 7.4 FK와 인덱스

자식 테이블에는 FK 컬럼이 선두인 인덱스가 필요하다.

```sql
KEY idx_orders_customer (customer_id)
```

없으면 MySQL이 자동 생성할 수 있다.

부모 참조 키는 `PRIMARY KEY` 또는 `UNIQUE`로 설계하는 것이 안전하다. MySQL 8.4에서는 Non-Unique Key를 부모 참조 대상으로 사용하는 비표준 방식이 제한·폐기 방향이다.

## 7.5 복합 FK

```sql
FOREIGN KEY (tenant_id, product_id)
REFERENCES products(tenant_id, product_id)
```

컬럼 수, 순서, 타입이 대응해야 하며 자식 인덱스도 같은 선두 순서여야 한다.

## 7.6 제약이 JOIN을 자동으로 빠르게 하는 것은 아니다

FK를 지원하기 위해 생성된 인덱스가 JOIN에 활용될 수는 있다.

```sql
SELECT ...
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
WHERE c.customer_id = ?;
```

하지만 다음 조회에는 별도 복합 인덱스가 더 적합할 수 있다.

```sql
WHERE customer_id = ?
  AND status = ?
ORDER BY created_at DESC
```

```sql
INDEX idx_orders_customer_status_created
(customer_id, status, created_at DESC)
```

---

# 8. FK 참조 동작

## 8.1 RESTRICT / NO ACTION

```sql
ON DELETE RESTRICT
```

자식이 존재하면 부모 삭제를 거부한다.

MySQL의 FK 검사는 즉시 수행되며 Commit까지 미루는 Deferred Constraint가 아니다. `NO ACTION`도 InnoDB에서는 즉시 검사 관점에서 `RESTRICT`와 유사하다.

## 8.2 CASCADE

```sql
ON DELETE CASCADE
```

부모 삭제가 자식 삭제로 이어진다.

```text
parent DELETE
→ child DELETE
→ grandchild DELETE
```

장점:

- 생명주기가 같은 종속 데이터 정리
- 삭제 순서 누락 방지

위험:

- 한 행 삭제가 대량 DML로 확대
- 많은 Row Lock
- Undo/Redo 증가
- Replica Lag
- Deadlock 가능성
- 실수한 DELETE 피해 확대

CASCADE는 관계의 생명주기가 완전히 같을 때 사용한다.

적합 가능:

```text
order → order_items
```

신중해야 함:

```text
user → payment, audit_log, legal_record
```

## 8.3 SET NULL

```sql
ON DELETE SET NULL
```

부모 삭제 시 자식 FK를 NULL로 바꾼다. 자식 컬럼이 NULL을 허용해야 한다.

```text
작성자는 탈퇴했지만 게시물은 보존
```

과 같은 경우에 적합할 수 있다.

## 8.4 ON UPDATE CASCADE

부모 키 변경 시 자식 FK도 변경한다.

PK와 참조 키는 가급적 변경하지 않는 것이 좋다. 업무 키가 변경될 수 있다면 안정적인 대리 PK와 별도 UNIQUE 업무 키를 검토한다.

---

# 9. FK와 락

## 9.1 자식 INSERT

```sql
INSERT INTO orders (order_id, customer_id)
VALUES (1, 100);
```

InnoDB는 부모 Row 존재를 확인하며 관련 부모 레코드에 공유 성격의 Row-Level Lock을 설정할 수 있다.

```text
T1: customer 100 삭제
T2: customer 100 참조 주문 삽입
```

무결성 보장을 위해 대기 또는 충돌이 발생할 수 있다.

## 9.2 부모 DELETE

```sql
DELETE FROM customers
WHERE customer_id = 100;
```

RESTRICT라면 자식 존재 여부를 확인한다. 자식 FK 인덱스는 이 확인을 빠르게 한다.

## 9.3 CASCADE 잠금 확대

```text
부모 1행 DELETE
→ 자식 10,000행 DELETE
→ 손자 100,000행 DELETE
```

대량 Row Lock, Dirty Page, Undo History, 긴 트랜잭션이 발생할 수 있다.

대량 삭제가 예상되면 명시적 Batch 삭제, Archive, Soft Delete, 비동기 정리 등을 검토한다.

## 9.4 Metadata Lock 확대

FK 관계가 있으면 MySQL은 관련 테이블의 메타데이터 일관성을 위해 Metadata Lock 범위를 확장할 수 있다.

```sql
ALTER TABLE customers ...;
```

직접 변경하는 테이블은 `customers`지만 자식 테이블의 장기 트랜잭션과 대기 관계가 생길 수 있다.

DDL 전에는 전체 FK 그래프와 장기 트랜잭션을 확인한다.

---

# 10. `foreign_key_checks = 0`

```sql
SET SESSION foreign_key_checks = 0;
```

사용 사례:

- Dump 복원
- 적재 순서 문제
- 대량 데이터 로드
- 일부 DDL

중요한 특성:

```text
다시 1로 켜도 비활성화 중 입력된 기존 데이터를 자동 재검증하지 않는다.
```

따라서 고아 데이터가 남을 수 있다.

```sql
SELECT o.order_id, o.customer_id
FROM orders o
LEFT JOIN customers c
  ON c.customer_id = o.customer_id
WHERE c.customer_id IS NULL;
```

안전 절차:

1. 전용 세션에서만 비활성화
2. 서비스 쓰기 격리
3. 데이터 적재
4. 고아 데이터 검증
5. FK 검사 재활성화
6. 검증 결과 기록

---

# 11. AUTO_INCREMENT

```sql
id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY
```

AUTO_INCREMENT는 연속 번호를 보장하지 않는다.

Gap 발생 원인:

- Rollback
- INSERT 실패
- `INSERT IGNORE`
- 다중 Row Insert
- 동시 삽입
- 서버 동작과 복제 설정

따라서 다음 용도로 쓰면 안 된다.

- 누락이 없어야 하는 회계 전표 번호
- 법적 문서 번호
- 전체 행 수 계산

순차 PK는 삽입 지역성이 좋지만 마지막 Leaf Page 경합과 외부 노출 시 생성량 추정 문제도 있다.

---

# 12. Generated Column을 제약 보조로 사용

## 12.1 정규화된 값의 UNIQUE

```sql
CREATE TABLE users (
    email VARCHAR(320) NOT NULL,
    normalized_email VARCHAR(320)
        GENERATED ALWAYS AS (LOWER(email)) STORED,
    UNIQUE KEY uq_normalized_email (normalized_email)
);
```

다만 Collation이 이미 대소문자를 구분하지 않는다면 중복 설계일 수 있다.

## 12.2 조건부 UNIQUE

요구사항:

```text
삭제되지 않은 사용자끼리만 이메일이 유일해야 한다.
```

```sql
CREATE TABLE users (
    user_id BIGINT UNSIGNED PRIMARY KEY,
    email VARCHAR(320) NOT NULL,
    deleted_at DATETIME NULL,

    active_email VARCHAR(320)
        GENERATED ALWAYS AS (
            CASE
                WHEN deleted_at IS NULL THEN email
                ELSE NULL
            END
        ) VIRTUAL,

    UNIQUE KEY uq_users_active_email (active_email)
);
```

활성 행은 실제 email로 UNIQUE 검증되고 삭제된 행은 NULL이 되어 여러 개가 허용될 수 있다.

## 12.3 JSON 속성

```sql
CREATE TABLE products (
    attributes JSON NOT NULL,
    sku VARCHAR(100)
        GENERATED ALWAYS AS (
            JSON_UNQUOTE(JSON_EXTRACT(attributes, '$.sku'))
        ) STORED,
    UNIQUE KEY uq_products_sku (sku)
);
```

자주 조회·JOIN·제약되는 값은 일반 컬럼으로 분리하는 편이 대체로 더 단순하다.

---

# 13. 테이블 관계와 제약

## 13.1 1:1

```sql
CREATE TABLE user_profiles (
    user_id BIGINT UNSIGNED NOT NULL,
    profile_text TEXT,

    PRIMARY KEY (user_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

`PRIMARY KEY + FOREIGN KEY` 조합으로 한 사용자당 Profile 최대 1개를 보장한다.

## 13.2 1:N

```text
customers 1 → orders N
```

자식 테이블에 부모 FK를 둔다.

## 13.3 N:M

```sql
CREATE TABLE user_roles (
    user_id BIGINT UNSIGNED NOT NULL,
    role_id BIGINT UNSIGNED NOT NULL,

    PRIMARY KEY (user_id, role_id),

    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (role_id) REFERENCES roles(role_id),

    INDEX idx_role_user (role_id, user_id)
);
```

복합 PK가 관계 중복을 막고, 반대 방향 조회를 위해 `(role_id, user_id)` 인덱스를 추가한다.

---

# 14. 애플리케이션 검증과 DB 제약

둘 다 필요하다.

## 애플리케이션

- 사용자 친화적 오류
- 복잡한 Workflow
- 외부 시스템 검증
- 요청 초기에 빠른 실패

## 데이터베이스

- 모든 쓰기 경로에 최종 적용
- 동시성 Race Condition 차단
- 관리자 SQL과 Batch에도 적용
- 잘못된 데이터 저장 자체를 방지

```text
애플리케이션: 미리 검증하고 친절하게 설명
데이터베이스: 마지막 방어선으로 강제
```

---

# 15. 제약으로 표현하기 어려운 규칙

## 15.1 시간 구간 중복 금지

```text
같은 회의실 예약 시간이 겹치면 안 된다.
```

CHECK는 다른 Row를 볼 수 없다. 트랜잭션, 적절한 인덱스, `SELECT ... FOR UPDATE`, 예약 슬롯 모델 등을 검토한다.

## 15.2 개수 제한

```text
사용자당 진행 중 주문 최대 5개
```

CHECK로 COUNT를 검증할 수 없다. Counter Row와 잠금, 트랜잭션 원자화 등을 검토한다.

## 15.3 Trigger와 비교

기본 제약으로 표현 가능한 규칙은 Trigger보다 기본 제약을 우선한다.

| 항목 | 기본 제약 | Trigger |
|---|---|---|
| 의도 파악 | 쉬움 | 숨겨질 수 있음 |
| 표준성 | 높음 | 구현 의존 |
| 복잡한 로직 | 제한적 | 가능 |
| 디버깅 | 비교적 쉬움 | 어려움 |
| 숨은 추가 DML | 적음 | 발생 가능 |

Trigger는 예상하지 못한 Lock 순서와 Deadlock, 복제·Migration 복잡도를 만들 수 있다.

---

# 16. 기존 테이블에 제약 추가

## 16.1 UNIQUE 추가 전

```sql
SELECT email, COUNT(*) AS cnt
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

## 16.2 NOT NULL 추가 전

```sql
SELECT COUNT(*)
FROM users
WHERE email IS NULL;
```

## 16.3 FK 추가 전

```sql
SELECT o.customer_id, COUNT(*)
FROM orders o
LEFT JOIN customers c
  ON c.customer_id = o.customer_id
WHERE c.customer_id IS NULL
GROUP BY o.customer_id;
```

## 16.4 CHECK 추가 전

```sql
SELECT product_id, price
FROM products
WHERE price < 0 OR price IS NULL;
```

## 16.5 온라인 DDL의 의미

```text
Online DDL
≠ Lock이 전혀 없음
≠ I/O가 적음
≠ 운영 영향 없음
```

UNIQUE 추가 시 기존 키 정렬과 중복 검사가 필요하다. PRIMARY KEY 추가는 Clustered Index 재구축 때문에 더 비싸다.

MySQL 8.4 공식 문서상 FK 추가는 `foreign_key_checks`가 켜져 있으면 COPY 방식만 지원되고, 꺼진 경우 INPLACE가 가능할 수 있다. 그러나 검사를 끄면 기존 데이터 검증 책임이 운영자에게 넘어간다.

## 16.6 Metadata Lock

DDL은 시작 또는 완료 과정에서 Metadata Lock을 획득한다. 장기 트랜잭션이 있으면 ALTER가 대기하고, 그 뒤의 쿼리까지 연쇄 대기할 수 있다.

확인 예:

```sql
SELECT *
FROM performance_schema.metadata_locks;
```

DDL 전 확인 항목:

- 장기 트랜잭션
- Idle in Transaction
- FK 연결 테이블
- 배치 작업
- Replica Lag
- 임시 디스크 공간

---

# 17. 제약 이름 규칙

자동 이름보다 명시적인 이름을 권장한다.

```text
pk_<table>
uq_<table>_<columns>
fk_<child>_<parent>
chk_<table>_<rule>
```

예:

```sql
CONSTRAINT uq_orders_external_no UNIQUE (external_order_no)
CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id)
    REFERENCES customers(customer_id)
CONSTRAINT chk_orders_amount CHECK (total_amount >= 0)
```

장점:

- 오류 로그 해석
- 마이그레이션 작성
- 스키마 Diff
- 운영 Runbook

---

# 18. 메타데이터 조회

## 18.1 전체 정의

```sql
SHOW CREATE TABLE orders\G
```

## 18.2 제약 목록

```sql
SELECT
    TABLE_SCHEMA,
    TABLE_NAME,
    CONSTRAINT_NAME,
    CONSTRAINT_TYPE,
    ENFORCED
FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS
WHERE TABLE_SCHEMA = 'app_db'
ORDER BY TABLE_NAME, CONSTRAINT_TYPE;
```

## 18.3 키 컬럼과 FK 대상

```sql
SELECT
    TABLE_NAME,
    CONSTRAINT_NAME,
    COLUMN_NAME,
    ORDINAL_POSITION,
    REFERENCED_TABLE_NAME,
    REFERENCED_COLUMN_NAME
FROM INFORMATION_SCHEMA.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = 'app_db'
ORDER BY TABLE_NAME, CONSTRAINT_NAME, ORDINAL_POSITION;
```

## 18.4 FK 동작

```sql
SELECT
    CONSTRAINT_NAME,
    TABLE_NAME,
    REFERENCED_TABLE_NAME,
    UPDATE_RULE,
    DELETE_RULE
FROM INFORMATION_SCHEMA.REFERENTIAL_CONSTRAINTS
WHERE CONSTRAINT_SCHEMA = 'app_db';
```

## 18.5 CHECK 식

```sql
SELECT
    CONSTRAINT_SCHEMA,
    CONSTRAINT_NAME,
    CHECK_CLAUSE
FROM INFORMATION_SCHEMA.CHECK_CONSTRAINTS
WHERE CONSTRAINT_SCHEMA = 'app_db';
```

---

# 19. 실전 예제

```sql
CREATE TABLE customers (
    customer_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    email VARCHAR(320) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    PRIMARY KEY (customer_id),
    CONSTRAINT uq_customers_email UNIQUE (email),
    CONSTRAINT chk_customers_status
        CHECK (status IN ('ACTIVE', 'DORMANT', 'WITHDRAWN'))
) ENGINE=InnoDB;

CREATE TABLE orders (
    order_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    customer_id BIGINT UNSIGNED NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'CREATED',
    total_amount DECIMAL(15, 2) NOT NULL,
    ordered_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    PRIMARY KEY (order_id),

    KEY idx_orders_customer_ordered (
        customer_id,
        ordered_at DESC
    ),

    CONSTRAINT fk_orders_customer
        FOREIGN KEY (customer_id)
        REFERENCES customers(customer_id)
        ON DELETE RESTRICT
        ON UPDATE RESTRICT,

    CONSTRAINT chk_orders_amount
        CHECK (total_amount >= 0),

    CONSTRAINT chk_orders_status
        CHECK (
            status IN (
                'CREATED', 'PAID', 'SHIPPED',
                'CANCELLED', 'REFUNDED'
            )
        )
) ENGINE=InnoDB;
```

주문 항목:

```sql
CREATE TABLE order_items (
    order_item_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    order_id BIGINT UNSIGNED NOT NULL,
    product_id BIGINT UNSIGNED NOT NULL,
    quantity INT UNSIGNED NOT NULL,
    unit_price DECIMAL(15, 2) NOT NULL,

    PRIMARY KEY (order_item_id),

    CONSTRAINT uq_order_items_product
        UNIQUE (order_id, product_id),

    CONSTRAINT fk_order_items_order
        FOREIGN KEY (order_id)
        REFERENCES orders(order_id)
        ON DELETE CASCADE,

    CONSTRAINT fk_order_items_product
        FOREIGN KEY (product_id)
        REFERENCES products(product_id)
        ON DELETE RESTRICT,

    CONSTRAINT chk_order_items_quantity
        CHECK (quantity > 0),

    CONSTRAINT chk_order_items_unit_price
        CHECK (unit_price >= 0)
) ENGINE=InnoDB;
```

---

# 20. 흔한 실수

1. 대리 PK만 만들고 이메일·외부 주문번호 UNIQUE를 누락한다.
2. UNIQUE 컬럼에 NULL을 허용하면서 여러 NULL이 가능함을 놓친다.
3. 부모·자식 FK 타입이나 `UNSIGNED`, Collation이 다르다.
4. 모든 FK에 CASCADE를 붙인다.
5. `foreign_key_checks=0` 후 고아 데이터 검증을 하지 않는다.
6. `CHECK (price > 0)`만 두고 `NOT NULL`을 빠뜨린다.
7. 필수값에 `DEFAULT 0`, `DEFAULT ''`를 두어 입력 누락을 숨긴다.
8. 대형 테이블의 PK·UNIQUE·FK 추가를 가벼운 DDL로 생각한다.
9. 애플리케이션 사전 검사만으로 동시성 중복을 막으려 한다.
10. Trigger로 기본 제약을 대신해 숨은 DML과 Lock 순서를 만든다.

---

# 21. 체크리스트

## PRIMARY KEY

- [ ] 모든 InnoDB 테이블에 명시적 PK가 있는가?
- [ ] PK가 짧고 안정적인가?
- [ ] 긴 복합 PK가 Secondary Index와 FK를 비대하게 하지 않는가?
- [ ] PK를 테이블 생성 시 정의했는가?

## UNIQUE

- [ ] 업무상 유일해야 하는 값에 UNIQUE가 있는가?
- [ ] NULL 허용 여부가 명확한가?
- [ ] 복합 UNIQUE의 NULL 의미를 검토했는가?
- [ ] 애플리케이션 사전 검사만 믿지 않는가?

## NOT NULL / DEFAULT

- [ ] 필수값은 NOT NULL인가?
- [ ] NULL과 빈 문자열·0을 구분했는가?
- [ ] DEFAULT가 입력 누락을 숨기지 않는가?
- [ ] Strict SQL Mode를 확인했는가?

## CHECK

- [ ] 값 범위와 상태 집합을 CHECK로 표현했는가?
- [ ] NULL이면 UNKNOWN으로 통과할 가능성을 검토했는가?
- [ ] 다른 Row·Table 규칙을 CHECK로 해결하려 하지 않는가?
- [ ] 이름이 명시적인가?

## FOREIGN KEY

- [ ] 부모·자식 타입과 부호가 같은가?
- [ ] 문자열의 Character Set과 Collation이 같은가?
- [ ] 부모 키가 PK 또는 UNIQUE인가?
- [ ] 자식 FK가 적절한 인덱스 선두 컬럼인가?
- [ ] CASCADE가 실제 생명주기와 맞는가?
- [ ] 연쇄 DML의 Lock·Redo·복제 비용을 계산했는가?
- [ ] DDL 전 FK 그래프와 Metadata Lock을 확인했는가?
- [ ] `foreign_key_checks=0` 후 검증 절차가 있는가?

## 운영

- [ ] 제약 추가 전 위반 데이터를 조회했는가?
- [ ] DDL Algorithm과 Lock 방식을 확인했는가?
- [ ] 임시 디스크 공간과 Replica Lag을 계산했는가?
- [ ] Duplicate/FK/CHECK 오류를 애플리케이션이 정상 처리하는가?

---

# 22. 핵심 요약

1. **PRIMARY KEY는 InnoDB의 물리 저장 구조를 결정한다.** Clustered Index이며 모든 Secondary Index에 포함된다.
2. **대리키가 있어도 업무상 유일한 값에는 별도 UNIQUE가 필요하다.**
3. **동시성 중복의 최종 방어선은 Unique Index다.**
4. **MySQL UNIQUE는 여러 NULL을 허용할 수 있다.** 필요하면 NOT NULL과 함께 사용한다.
5. **CHECK와 NOT NULL은 서로 대체하지 않는다.** NULL 때문에 조건이 UNKNOWN이면 CHECK를 통과할 수 있다.
6. **FK는 인덱스·Row Lock·Metadata Lock·DDL 범위에 영향을 준다.**
7. **CASCADE는 편의 기능이 아니라 연쇄 DML이다.** Undo/Redo, 잠금, Replica Lag을 계산해야 한다.
8. **`foreign_key_checks=0` 후 재활성화해도 기존 데이터는 자동 재검증되지 않는다.**
9. **제약 추가는 기존 데이터 전체를 상대로 하는 작업이다.** 대형 테이블에서는 운영 DDL 계획이 필요하다.
10. **애플리케이션은 친절한 사전 검증, DB는 최종 무결성 보장을 담당한다.**

---

# 23. 공식 참고 자료

1. MySQL 8.4 — How MySQL Deals with Constraints  
   https://dev.mysql.com/doc/refman/8.4/en/constraints.html

2. MySQL 8.4 — PRIMARY KEY and UNIQUE Index Constraints  
   https://dev.mysql.com/doc/refman/8.4/en/constraint-primary-key.html

3. MySQL 8.4 — FOREIGN KEY Constraints  
   https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html

4. MySQL 8.4 — FOREIGN KEY Constraint Differences  
   https://dev.mysql.com/doc/refman/8.4/en/ansi-diff-foreign-keys.html

5. MySQL 8.4 — CHECK Constraints  
   https://dev.mysql.com/doc/refman/8.4/en/create-table-check-constraints.html

6. MySQL 8.4 — Data Type Default Values  
   https://dev.mysql.com/doc/refman/8.4/en/data-type-defaults.html

7. MySQL 8.4 — Server SQL Modes  
   https://dev.mysql.com/doc/refman/8.4/en/sql-mode.html

8. MySQL 8.4 — CREATE TABLE  
   https://dev.mysql.com/doc/refman/8.4/en/create-table.html

9. MySQL 8.4 — ALTER TABLE  
   https://dev.mysql.com/doc/refman/8.4/en/alter-table.html

10. MySQL 8.4 — Online DDL Operations  
    https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-operations.html

11. MySQL 8.4 — Online DDL Failure Conditions  
    https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-failure-conditions.html

12. MySQL 8.4 — InnoDB Locking  
    https://dev.mysql.com/doc/refman/8.4/en/innodb-locking.html

13. MySQL 8.4 — Metadata Locking  
    https://dev.mysql.com/doc/refman/8.4/en/metadata-locking.html

14. MySQL 8.4 — TABLE_CONSTRAINTS  
    https://dev.mysql.com/doc/refman/8.4/en/information-schema-table-constraints-table.html

15. MySQL 8.4 — CHECK_CONSTRAINTS  
    https://dev.mysql.com/doc/refman/8.4/en/information-schema-check-constraints-table.html

16. MySQL 8.4 — REFERENTIAL_CONSTRAINTS  
    https://dev.mysql.com/doc/refman/8.4/en/information-schema-referential-constraints-table.html

17. MySQL 8.4 — SHOW CREATE TABLE  
    https://dev.mysql.com/doc/refman/8.4/en/show-create-table.html

18. MySQL 8.4 — Generated Columns  
    https://dev.mysql.com/doc/refman/8.4/en/create-table-generated-columns.html

19. MySQL 8.4 — Secondary Indexes and Generated Columns  
    https://dev.mysql.com/doc/refman/8.4/en/create-table-secondary-indexes.html

이 문서는 chatgpt의 도움을 받아서 작성되었습니다.