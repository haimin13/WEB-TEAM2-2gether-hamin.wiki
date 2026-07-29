# InnoDB 인덱스, 데이터 타입, JOIN·임시 테이블, 테이블 분리 설계 가이드

> 기준 버전: MySQL 8.4 / InnoDB  
> 이 문서는 앞서 정리한 **InnoDB Page** 개념을 바탕으로, 인덱스가 실제 페이지 I/O와 잠금, JOIN, 임시 테이블, 테이블 설계에 어떤 영향을 주는지 연결해서 설명한다.

---

## 0. 먼저 기억할 핵심 관점

인덱스 설계는 단순히 `WHERE` 절에 등장하는 컬럼을 인덱스로 만드는 작업이 아니다.

다음 질문을 순서대로 판단해야 한다.

1. 이 쿼리는 몇 개의 인덱스 페이지를 읽는가?
2. Secondary Index를 읽은 뒤 Clustered Index를 다시 읽어야 하는가?
3. 읽은 레코드 수와 최종 반환 행 수의 차이는 얼마나 큰가?
4. 정렬·그룹화·중복 제거 과정에서 임시 테이블이 만들어지는가?
5. JOIN의 바깥쪽 테이블에서 몇 행이 나오고, 안쪽 테이블을 몇 번 탐색하는가?
6. 인덱스 키와 PK가 넓어서 한 페이지에 들어가는 레코드 수가 줄어들지는 않는가?
7. 이 인덱스로 인해 INSERT·UPDATE 시 추가 페이지 수정과 잠금 경합이 얼마나 늘어나는가?
8. 테이블을 나누면 I/O와 락 경합은 줄지만 JOIN과 접근 횟수는 얼마나 늘어나는가?

즉, 성능은 대략 다음과 같은 비용의 합으로 생각할 수 있다.

```text
총 비용
≈ 인덱스 탐색 비용
 + 데이터 페이지 접근 비용
 + 읽고 버리는 레코드 처리 비용
 + 정렬·임시 테이블 비용
 + 잠금 대기 비용
 + 쓰기 시 모든 관련 인덱스 유지 비용
```

---

# 1. InnoDB 인덱스의 기본 구조

## 1.1 InnoDB의 인덱스는 B+Tree 기반이다

일반적인 InnoDB 인덱스는 B+Tree 구조로 관리된다.

```text
                   [ Root Page ]
                  /      |      \
                 /       |       \
      [ Non-Leaf ] [ Non-Leaf ] [ Non-Leaf ]
           |             |             |
      [ Leaf Page ] [ Leaf Page ] [ Leaf Page ]
```

- Root Page: 탐색 시작점
- Non-Leaf Page: 하위 페이지로 이동하기 위한 키와 페이지 포인터
- Leaf Page: 실제 인덱스 엔트리 저장
- 동일 레벨의 페이지는 양방향 연결되어 있어 범위 스캔에 유리

B+Tree 탐색 비용을 흔히 `O(log N)`이라고 표현하지만, DB 성능에서는 단순 비교 횟수보다 **몇 개의 페이지를 메모리 또는 디스크에서 접근하는지**가 더 중요하다.

예를 들어 B+Tree 깊이가 3이라면 단건 탐색은 논리적으로 다음 페이지를 거칠 수 있다.

```text
Root 1회
→ Non-Leaf 1회
→ Leaf 1회
```

Root와 상위 Non-Leaf 페이지는 자주 Buffer Pool에 남아 있으므로 실제 물리 I/O는 Leaf Page 또는 데이터 페이지에서 발생할 가능성이 높다. 따라서 실행 계획의 인덱스 사용 여부만 보는 것이 아니라 Buffer Pool 적중 여부까지 함께 봐야 한다.

---

## 1.2 Clustered Index

InnoDB에서 Clustered Index의 Leaf Page는 인덱스 키만 저장하는 것이 아니라 **행 전체 데이터**를 저장한다.

일반적으로 `PRIMARY KEY`가 Clustered Index가 된다.

```text
Clustered Index Leaf
+---------------------------------------------------+
| PK | column_a | column_b | column_c | ...         |
+---------------------------------------------------+
```

Clustered Index 선택 규칙은 다음과 같다.

1. 명시적인 `PRIMARY KEY`
2. 없다면 모든 컬럼이 `NOT NULL`인 첫 번째 `UNIQUE INDEX`
3. 그것도 없다면 InnoDB가 6바이트 숨은 Row ID 기반 `GEN_CLUST_INDEX` 생성

따라서 InnoDB 테이블에는 실질적으로 항상 Clustered Index가 존재한다.

### PK 조회가 빠른 이유

```sql
SELECT *
FROM orders
WHERE order_id = 100;
```

`order_id`가 PK라면 Clustered Index Leaf Page에 도착하는 순간 행 전체를 읽을 수 있다.

```text
Clustered B+Tree 탐색
→ Leaf Page
→ Row 반환
```

별도의 데이터 페이지를 다시 찾지 않는다.

공식 문서:  
- [Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html)

---

## 1.3 Secondary Index

PK가 아닌 일반 인덱스는 Secondary Index다.

InnoDB의 Secondary Index Leaf Record에는 다음이 저장된다.

```text
Secondary Index Key + Primary Key
```

예를 들어 다음 테이블이 있다고 하자.

```sql
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    status VARCHAR(20) NOT NULL,
    amount DECIMAL(12, 2) NOT NULL,
    INDEX idx_customer (customer_id)
) ENGINE=InnoDB;
```

`idx_customer`의 Leaf Record는 개념적으로 다음과 같다.

```text
(customer_id, order_id)
```

Secondary Index가 물리적인 Row Address를 저장하지 않고 PK를 저장하는 이유는 페이지 분할이나 행 이동이 일어나도 Secondary Index의 포인터를 모두 수정하지 않도록 하기 위해서다.

---

## 1.4 Secondary Index 조회와 Bookmark Lookup

```sql
SELECT *
FROM orders
WHERE customer_id = 10;
```

이 쿼리는 대략 다음 과정으로 수행된다.

```text
1. idx_customer 탐색
2. customer_id = 10인 Secondary Index 엔트리 발견
3. 엔트리에 포함된 order_id 획득
4. order_id로 Clustered Index 재탐색
5. 실제 Row 반환
```

이를 흔히 다음 용어로 부른다.

- Bookmark Lookup
- Table Lookup
- Row Lookup
- Double Lookup

MySQL 공식 문서는 Secondary Index의 PK 값을 이용해 Clustered Index에서 행을 찾는다고 설명한다.

### 페이지 접근 관점

B+Tree 깊이가 각각 3이라고 단순 가정하면:

```text
Secondary Index: Root → Branch → Leaf
Clustered Index: Root → Branch → Leaf
```

논리적으로 최대 6개 페이지 경로를 거칠 수 있다.

하지만 다음 사항을 고려해야 한다.

- Root와 상위 Branch는 대부분 캐시될 가능성이 높다.
- Secondary Index 결과가 여러 건이면 Clustered Leaf Page 접근이 결과 행마다 반복될 수 있다.
- PK 순서와 Secondary Key 순서가 다르면 Clustered Page 접근이 랜덤하게 흩어질 수 있다.
- 같은 Clustered Page에 여러 대상 행이 있다면 Buffer Pool에서 재사용될 수 있다.

따라서 실제 비용은 단순히 `결과 행 수 × 3`으로 고정되지 않지만, 결과 행이 많아질수록 Secondary Index 후 테이블 접근 비용이 급격히 커질 수 있다.

---

# 2. Covering Index와 I/O 절감

## 2.1 Covering Index란?

쿼리에 필요한 모든 컬럼이 인덱스에 포함되어 있어 Clustered Index를 다시 읽지 않아도 되는 경우다.

```sql
CREATE INDEX idx_customer_status
ON orders (customer_id, status);
```

```sql
SELECT order_id, status
FROM orders
WHERE customer_id = 10;
```

InnoDB Secondary Index에는 선언한 컬럼과 PK가 들어 있으므로, 위 쿼리는 `idx_customer_status`만으로 결과를 반환할 수 있다.

```text
Secondary Index 탐색
→ Leaf Page에서 customer_id, status, order_id 확인
→ Clustered Index 접근 생략
```

실행 계획에서는 보통 `Extra: Using index`로 표시된다.

## 2.2 Covering Index의 이점

- Clustered Index 재탐색 감소
- 랜덤 페이지 접근 감소
- Buffer Pool 사용량 감소 가능
- 정렬 순서까지 맞으면 Filesort 회피 가능
- 좁은 인덱스만 순차 스캔하므로 대량 조회에 유리

## 2.3 Covering Index의 비용

Covering Index를 만들기 위해 너무 많은 컬럼을 넣으면 다음 비용이 생긴다.

- Leaf Record가 넓어짐
- 한 페이지에 들어가는 엔트리 수 감소
- 인덱스 페이지 수 증가
- B+Tree Depth 증가 가능
- INSERT 시 더 많은 페이지 수정
- 포함 컬럼 UPDATE 시 해당 인덱스도 수정
- Buffer Pool에서 인덱스가 차지하는 공간 증가
- Redo Log 및 복제 로그 처리량 증가 가능

따라서 Covering Index는 자주 실행되고 성능이 중요한 쿼리에 제한적으로 적용해야 한다.

---

# 3. 인덱스 폭과 Fan-out

## 3.1 한 페이지에 몇 개의 키가 들어가는가

대략적으로 한 Leaf Page에 들어가는 엔트리 수는 다음과 같은 관계를 가진다.

```text
페이지당 엔트리 수
≈ 사용 가능한 페이지 공간 / 인덱스 엔트리 크기
```

인덱스 엔트리가 작을수록:

- 페이지당 엔트리 수 증가
- 전체 인덱스 페이지 수 감소
- Fan-out 증가
- B+Tree Depth 감소 가능
- 동일 범위 조회 시 읽는 Leaf Page 수 감소
- Buffer Pool 적중률 개선 가능

## 3.2 PK가 모든 Secondary Index를 비대하게 만든다

```sql
PRIMARY KEY (order_id BIGINT)
INDEX idx_customer (customer_id)
INDEX idx_status (status)
INDEX idx_created_at (created_at)
```

각 Secondary Index Leaf Record에는 PK가 포함된다.

```text
idx_customer: customer_id + order_id
idx_status: status + order_id
idx_created_at: created_at + order_id
```

따라서 PK가 다음처럼 매우 길다면:

```sql
PRIMARY KEY (tenant_id, external_order_code, created_at)
```

모든 Secondary Index가 이 복합 PK를 함께 저장한다.

결과적으로:

- Secondary Index 크기 증가
- Buffer Pool 압박 증가
- Secondary Index 범위 스캔 시 더 많은 페이지 필요
- INSERT·UPDATE 시 더 많은 바이트 기록
- 캐시 효율 저하

이 때문에 InnoDB에서 PK는 보통 다음 특성이 유리하다.

- 짧다
- 변경되지 않는다
- 단조 증가하거나 삽입 분산 전략이 명확하다
- 가능한 한 단일 컬럼이다
- 업무 키와 물리 PK를 구분할 필요가 있는지 검토한다

단, 멀티테넌트 시스템에서 `(tenant_id, entity_id)`처럼 데이터 지역성과 테넌트 단위 범위 조회를 위해 복합 PK를 선택하는 전략도 가능하다. 이때는 모든 Secondary Index 폭이 증가하는 비용과 테넌트별 지역성 이점을 비교해야 한다.

---

# 4. 복합 인덱스 설계

## 4.1 Leftmost Prefix

```sql
INDEX idx_order (customer_id, status, created_at)
```

이 인덱스는 정렬된 키가 다음과 같은 형태다.

```text
customer_id
  └─ status
      └─ created_at
```

일반적으로 다음 조건들은 인덱스 시작점을 효과적으로 사용할 수 있다.

```sql
WHERE customer_id = ?
WHERE customer_id = ? AND status = ?
WHERE customer_id = ? AND status = ? AND created_at >= ?
```

반면 다음은 선두 컬럼이 빠졌기 때문에 일반적인 B+Tree 탐색 시작점으로 쓰기 어렵다.

```sql
WHERE status = ?
WHERE created_at >= ?
WHERE status = ? AND created_at >= ?
```

MySQL은 Skip Scan 등 다른 최적화를 선택할 수 있지만, 기본 설계 원칙은 여전히 선두 컬럼이 중요하다는 것이다.

공식 문서:  
- [Multiple-Column Indexes](https://dev.mysql.com/doc/refman/8.4/en/multiple-column-indexes.html)

---

## 4.2 복합 인덱스 컬럼 순서

다음 요소를 함께 고려한다.

1. 자주 사용하는 동등 조건
2. JOIN 조건
3. 범위 조건
4. ORDER BY / GROUP BY
5. 선택도
6. Covering 가능성
7. 인덱스 재사용성
8. 쓰기 비용

단순히 “선택도가 높은 컬럼을 무조건 앞에 둔다”는 규칙은 불완전하다.

예를 들어:

```sql
WHERE tenant_id = ?
  AND status = ?
  AND created_at >= ?
ORDER BY created_at DESC
LIMIT 20;
```

다음 인덱스가 유력하다.

```sql
INDEX idx_feed (tenant_id, status, created_at DESC)
```

`tenant_id`의 전체 선택도가 낮더라도 거의 모든 쿼리가 특정 테넌트 내부에서 수행된다면 선두 컬럼이 되는 것이 자연스럽다.

---

## 4.3 Equality 조건 뒤 Range 조건

```sql
INDEX idx_a_b_c (a, b, c)
```

```sql
WHERE a = 10
  AND b >= 20
  AND c = 30
```

일반적으로 B+Tree의 탐색 범위 결정은 `a = 10`, `b >= 20`까지 효과적으로 이어지고, `c = 30`은 범위 안에서 추가 필터로 평가될 수 있다.

다만 Index Condition Pushdown이 적용되면 Storage Engine이 인덱스 엔트리 단계에서 `c = 30`을 검사하여 불필요한 Clustered Index 접근을 줄일 수 있다.

---

## 4.4 Index Condition Pushdown

ICP가 없으면:

```text
Secondary Index 범위 엔트리 발견
→ Clustered Index에서 Row 읽기
→ Server가 나머지 WHERE 조건 평가
```

ICP가 있으면:

```text
Secondary Index 범위 엔트리 발견
→ 인덱스에 포함된 조건을 Storage Engine이 먼저 평가
→ 통과한 엔트리만 Clustered Index 조회
```

예시:

```sql
INDEX idx_customer_status (customer_id, status)
```

```sql
SELECT *
FROM orders
WHERE customer_id BETWEEN 100 AND 200
  AND status = 'PAID';
```

`status`가 범위 결정의 선두 조건으로 쓰이지 못하더라도 인덱스 안에 있으므로 ICP로 Row Lookup 수를 줄일 수 있다.

실행 계획에서는 `Using index condition`으로 표시될 수 있다.

공식 문서:  
- [Index Condition Pushdown Optimization](https://dev.mysql.com/doc/refman/8.4/en/index-condition-pushdown-optimization.html)

---

## 4.5 ORDER BY를 위한 인덱스

```sql
SELECT *
FROM orders
WHERE customer_id = 10
ORDER BY created_at DESC
LIMIT 20;
```

적절한 인덱스:

```sql
INDEX idx_customer_created (customer_id, created_at DESC)
```

이 경우 인덱스 자체가 원하는 순서로 정렬되어 있으므로 상위 20건을 빠르게 읽고 중단할 수 있다.

부적절한 인덱스만 있다면:

```text
조건에 맞는 행 탐색
→ 결과 후보 수집
→ 정렬
→ LIMIT 20
```

즉 `LIMIT 20`이라고 해서 항상 20개만 읽는 것이 아니다. 정렬을 위해 수천·수백만 행을 읽은 뒤 20개만 반환할 수도 있다.

---

# 5. 선택도와 Cardinality

## 5.1 선택도

```text
선택도 = 고유 값 수 / 전체 행 수
```

예:

```text
성별: 고유 값 2개 / 10,000,000행
주문 ID: 고유 값 10,000,000개 / 10,000,000행
```

주문 ID의 선택도가 훨씬 높다.

그러나 선택도가 낮다고 인덱스가 무조건 무의미한 것은 아니다.

```sql
WHERE status = 'READY'
ORDER BY created_at
LIMIT 100;
```

전체 주문 중 `READY`가 0.1%라면 status 값의 종류가 적어도 특정 값이 충분히 희소하여 인덱스가 유용할 수 있다.

또 다음과 같은 복합 인덱스에서는 낮은 선택도의 컬럼도 중요할 수 있다.

```sql
INDEX idx_status_created (status, created_at)
```

---

## 5.2 옵티마이저 통계와 Histogram

MySQL 옵티마이저는 인덱스 Cardinality와 통계를 이용해 비용을 추정한다.

데이터 분포가 크게 치우쳤다면 단순 고유 값 수만으로는 추정이 틀릴 수 있다.

```sql
ANALYZE TABLE orders
UPDATE HISTOGRAM ON status WITH 32 BUCKETS;
```

Histogram은 비인덱스 컬럼 또는 데이터 분포가 치우친 컬럼의 조건 선택도 추정에 도움을 줄 수 있다.

단, Histogram은 인덱스 자체를 대체하지 않는다. 옵티마이저가 더 나은 실행 계획을 선택하도록 통계 정보를 제공하는 기능이다.

공식 문서:  
- [ANALYZE TABLE](https://dev.mysql.com/doc/refman/8.4/en/analyze-table.html)

---

# 6. 인덱스와 실제 I/O 횟수

## 6.1 논리적 페이지 접근과 물리 I/O 구분

`EXPLAIN`의 인덱스 사용 여부가 물리 디스크 I/O 횟수를 직접 의미하지는 않는다.

- Logical Read: Buffer Pool에 있는 페이지 접근
- Physical Read: Buffer Pool Miss로 디스크에서 페이지 읽기

같은 쿼리도 첫 실행과 반복 실행의 시간이 크게 다를 수 있다.

```text
첫 실행:
디스크 → Buffer Pool → 쿼리

반복 실행:
Buffer Pool → 쿼리
```

따라서 인덱스의 목적은 단순히 디스크 I/O만 줄이는 것이 아니라 다음을 함께 줄이는 것이다.

- 방문하는 페이지 수
- 검사하는 레코드 수
- Row Lookup 수
- 메모리 대역폭
- CPU 비교 연산
- 잠금 대상 레코드와 범위

---

## 6.2 단건 PK 조회

```sql
SELECT *
FROM orders
WHERE order_id = ?;
```

개념적 비용:

```text
Clustered Index 경로 1회
```

상위 페이지가 캐시되어 있다면 주로 대상 Leaf Page 접근이 핵심이다.

---

## 6.3 Secondary Index 단건 조회

```sql
SELECT *
FROM users
WHERE email = ?;
```

`email`에 UNIQUE Secondary Index가 있다면:

```text
Secondary Leaf 접근
+ Clustered Leaf 접근
```

그러나 쿼리가 PK와 email만 요청하고 둘 다 Secondary Index에 존재한다면 Covering이 되어 Clustered 접근이 생략될 수 있다.

---

## 6.4 Secondary Index 다건 조회

```sql
SELECT *
FROM orders
WHERE status = 'PAID';
```

`PAID`가 1,000,000건이라면 Secondary Index를 사용하는 것이 오히려 비효율적일 수 있다.

```text
Secondary Leaf Page 다수 순차 읽기
+ PK 1,000,000개에 대한 Clustered Page 접근
```

Clustered Page 접근이 랜덤하게 분산되면 Full Table Scan보다 더 비쌀 수 있다.

옵티마이저는 예상 결과 비율이 높으면 인덱스 대신 테이블 전체 스캔을 선택할 수 있다.

---

## 6.5 Multi-Range Read

Secondary Index에서 여러 PK를 얻은 뒤 바로 하나씩 Clustered Index를 조회하면 랜덤 I/O가 많아질 수 있다.

MRR은 대략 다음 전략을 사용할 수 있다.

```text
Secondary Index에서 Row ID/PK 수집
→ PK 순서 또는 데이터 페이지 접근에 유리한 순서로 정렬
→ Clustered Page를 순차성 높게 접근
```

목적은 랜덤 접근을 줄이고 같은 데이터 페이지의 재사용 가능성을 높이는 것이다.

공식 문서:  
- [Multi-Range Read Optimization](https://dev.mysql.com/doc/refman/8.4/en/mrr-optimization.html)

---

# 7. 데이터 타입이 중요한 이유

데이터 타입은 단순히 저장 가능한 값의 범위를 정하는 것이 아니다.

다음 모두에 영향을 준다.

- Row 크기
- Clustered Index 크기
- Secondary Index 크기
- 페이지당 레코드 수
- B+Tree Depth
- Buffer Pool 적중률
- 비교 비용
- 정렬 버퍼와 임시 테이블 크기
- JOIN 키 비교와 인덱스 사용 가능성
- 네트워크 전송량
- Redo/Undo 양
- 복제 처리량
- 잠금 유지 시간

공식 문서:  
- [Data Type Storage Requirements](https://dev.mysql.com/doc/refman/8.4/en/storage-requirements.html)
- [Optimizing Database Structure](https://dev.mysql.com/doc/refman/8.4/en/optimizing-database-structure.html)

---

## 7.1 INT와 BIGINT

정수 타입의 대표적인 저장 크기:

| 타입 | 저장 크기 |
|---|---:|
| `TINYINT` | 1 byte |
| `SMALLINT` | 2 bytes |
| `MEDIUMINT` | 3 bytes |
| `INT` | 4 bytes |
| `BIGINT` | 8 bytes |

단일 컬럼에서 4바이트 차이는 작아 보이지만 PK라면 모든 Secondary Index에 반복 저장된다.

예를 들어 1억 행, Secondary Index 5개인 테이블에서 PK를 `INT` 대신 `BIGINT`로 사용하면 PK 값 부분만 단순 계산해도 추가 바이트는 다음과 같다.

```text
Clustered Index: 4 bytes × 100,000,000
Secondary Index 5개: 4 bytes × 100,000,000 × 5
```

실제 인덱스 크기는 페이지 헤더, 레코드 헤더, 정렬과 Fragmentation 등이 추가되므로 더 크다.

그렇다고 범위가 부족한 타입을 선택해서는 안 된다. 핵심은 “가장 작은 타입”이 아니라 **업무 수명 동안 안전한 범위를 만족하는 가장 적절한 타입**이다.

---

## 7.2 SIGNED와 UNSIGNED

음수가 필요 없는 식별자나 카운트라면 `UNSIGNED`로 양수 범위를 늘릴 수 있다.

```sql
INT UNSIGNED
```

하지만 JOIN하는 FK 컬럼은 부모 PK와 타입 및 signedness를 동일하게 맞추는 것이 좋다.

```sql
users.id          BIGINT UNSIGNED
orders.user_id    BIGINT UNSIGNED
```

한쪽은 `SIGNED`, 다른 쪽은 `UNSIGNED`로 설계하면 의미가 어긋나고 제약조건 및 비교에서 문제를 만들 수 있다.

---

## 7.3 CHAR와 VARCHAR

### CHAR

- 고정 길이 의미가 강한 데이터에 적합
- 예: 국가 코드, 고정 형식 코드
- 선언 길이에 따라 고정 길이로 취급
- 문자셋에 따라 문자당 최대 바이트가 달라짐

```sql
country_code CHAR(2)
```

### VARCHAR

- 실제 길이가 가변적인 문자열
- 길이 정보 저장 필요
- 최대 길이와 문자셋이 인덱스 길이 및 임시 테이블 행 크기에 영향

```sql
email VARCHAR(255)
```

`VARCHAR(255)`를 습관적으로 사용하는 것은 좋지 않다.

- 최대 행 크기 계산에 영향
- 내부 임시 테이블에서 가변 길이 컬럼의 메모리 사용량에 영향
- 인덱스 키 길이 증가 가능
- 애플리케이션 검증 범위가 불명확해짐

업무적으로 최대 30자인 코드라면 `VARCHAR(30)`처럼 실제 제약을 반영하는 편이 낫다.

---

## 7.4 문자셋과 Collation

`utf8mb4`는 문자당 최대 4바이트를 사용할 수 있다.

```sql
VARCHAR(255) CHARACTER SET utf8mb4
```

인덱스 크기는 단순히 255바이트가 아니라 문자셋의 최대 바이트 수와 Collation 처리까지 고려해야 한다.

Collation은 다음에 영향을 준다.

- 대소문자 구분
- 악센트 구분
- 문자열 비교 순서
- 인덱스 정렬 순서
- JOIN 및 WHERE 비교 의미
- UNIQUE 판정

예를 들어 case-insensitive Collation에서는 다음 두 값이 동일하다고 판단될 수 있다.

```text
ABC
abc
```

식별자나 해시, 토큰처럼 바이트 단위 비교가 필요하면 Binary Collation 또는 `BINARY` 계열 타입을 검토해야 한다.

---

## 7.5 문자열 PK의 비용

UUID 문자열을 다음처럼 저장한다고 하자.

```sql
id CHAR(36) PRIMARY KEY
```

이 방식은 다음 비용이 있다.

- PK가 넓음
- 모든 Secondary Index가 36자 PK를 포함
- 문자열 비교 비용
- 페이지당 엔트리 수 감소
- 랜덤 UUID라면 Clustered Index 삽입 위치 분산
- Page Split 및 Cache Locality 악화 가능

가능한 대안:

```sql
id BINARY(16) PRIMARY KEY
```

또는 시간 순서를 고려한 UUID 저장 전략, 별도 `BIGINT` 물리 PK + UUID UNIQUE 인덱스 전략 등을 비교할 수 있다.

다만 별도 BIGINT PK를 추가하면 UUID 조회 시 Secondary → Clustered Lookup이 필요하다. 따라서 쓰기 비용, 조회 패턴, 외부 공개 식별자 요구를 함께 판단해야 한다.

---

## 7.6 DECIMAL과 FLOAT/DOUBLE

금액처럼 정확한 십진 계산이 필요하면 `DECIMAL`이 일반적으로 적합하다.

```sql
amount DECIMAL(15, 2)
```

`FLOAT`와 `DOUBLE`은 이진 부동소수점 근사값이므로 정확한 일치 비교와 금액 계산에 주의해야 한다.

데이터 타입 선택은 인덱스 조건에도 영향을 준다.

```sql
WHERE amount = 0.1
```

근사형 타입에서는 기대와 다른 비교 결과가 생길 수 있다.

---

## 7.7 날짜를 문자열로 저장하지 않는 이유

나쁜 예:

```sql
created_at VARCHAR(19)
```

권장 예:

```sql
created_at DATETIME
```

문자열 날짜의 문제:

- 형식 일관성 보장 어려움
- 잘못된 날짜 저장 가능
- 정렬과 범위 조건이 포맷에 의존
- 저장 공간 증가 가능
- 날짜 함수 사용 시 변환 비용
- 인덱스 Sargability 저하 가능

날짜 의미에 따라 `DATE`, `DATETIME`, `TIMESTAMP`를 선택한다.

`TIMESTAMP`와 `DATETIME`은 범위, 시간대 변환 의미, 저장 크기와 운영 정책이 다르므로 단순히 더 작은 타입만 보고 고르면 안 된다.

공식 문서:  
- [DATE, DATETIME, and TIMESTAMP Types](https://dev.mysql.com/doc/refman/8.4/en/datetime.html)

---

## 7.8 NULL의 의미와 비용

`NULL`은 “빈 문자열” 또는 “0”이 아니라 값이 없거나 알 수 없음을 의미한다.

설계 관점에서:

- 불필요한 Nullable 컬럼은 데이터 품질을 떨어뜨릴 수 있음
- 비교 시 3-valued logic 사용
- 인덱스에도 NULL 값이 저장될 수 있음
- 복합 UNIQUE 인덱스에서 NULL 의미를 주의해야 함
- 쿼리 조건이 `IS NULL`과 `=`로 분리됨

가능하면 필수값은 `NOT NULL`로 선언하는 것이 좋지만, 존재하지 않음을 표현해야 하는 업무 의미까지 억지 기본값으로 대체해서는 안 된다.

---

# 8. 데이터 타입과 JOIN

## 8.1 JOIN 키의 타입은 동일하게 맞춘다

```sql
customers.customer_id BIGINT UNSIGNED
orders.customer_id    BIGINT UNSIGNED
```

다음 항목을 맞추는 것이 좋다.

- 데이터 타입
- 크기
- SIGNED / UNSIGNED
- 문자 타입이면 문자셋
- Collation
- 의미 단위

문자열 JOIN에서 Collation이 다르면 변환 또는 비교 방식 차이로 인해 인덱스 활용과 성능에 악영향을 줄 수 있다.

---

## 8.2 암시적 형 변환과 인덱스

예:

```sql
CREATE TABLE users (
    user_code VARCHAR(20) PRIMARY KEY
);
```

```sql
SELECT *
FROM users
WHERE user_code = 12345;
```

컬럼은 문자열인데 숫자 리터럴과 비교한다.

MySQL의 형 변환 규칙에 따라 비교가 수행되며, 표현식 형태와 타입에 따라 인덱스를 효과적으로 사용하지 못하거나 예상하지 못한 비교 결과가 나올 수 있다.

안전한 방식:

```sql
WHERE user_code = '12345'
```

JOIN도 동일하다.

```sql
-- 좋지 않은 구조
a.user_id VARCHAR(20)
b.user_id BIGINT
```

```sql
SELECT ...
FROM a
JOIN b ON a.user_id = b.user_id;
```

각 행 비교 시 변환 비용이 발생할 수 있고, 변환 대상 컬럼에는 인덱스 접근이 제한될 수 있다.

---

## 8.3 컬럼에 함수를 적용하면 Sargability가 깨질 수 있다

```sql
WHERE DATE(created_at) = '2026-07-26'
```

`created_at`에 일반 B+Tree 인덱스가 있어도 컬럼 값에 함수를 적용하므로 원래 정렬된 키 범위를 직접 찾기 어렵다.

개선:

```sql
WHERE created_at >= '2026-07-26 00:00:00'
  AND created_at <  '2026-07-27 00:00:00'
```

JOIN에서도 마찬가지다.

```sql
ON CAST(a.user_id AS CHAR) = b.user_code
```

이러한 런타임 변환은 CPU 비용뿐 아니라 인덱스 사용성을 해칠 수 있다.

필요하다면:

- 데이터 모델 타입 통일
- Generated Column
- Functional Index

를 검토한다.

---

## 8.4 Nested Loop 관점의 JOIN 비용

개념적으로 다음 쿼리를 보자.

```sql
SELECT *
FROM customers c
JOIN orders o
  ON o.customer_id = c.customer_id
WHERE c.grade = 'VIP';
```

Nested Loop 방식이라면:

```text
1. customers에서 VIP 고객 N명 탐색
2. 각 고객마다 orders.customer_id 인덱스 탐색
```

대략적인 안쪽 인덱스 탐색 횟수는 바깥쪽 결과 행 수에 비례한다.

```text
Inner Index Probe 횟수 ≈ Outer Result Rows
```

VIP 고객이 100명이면 orders 인덱스 탐색 약 100회, 100만 명이면 약 100만 회가 될 수 있다.

따라서 JOIN 성능에서 중요한 것은:

- 바깥쪽 테이블을 얼마나 일찍 줄이는가
- 안쪽 JOIN 컬럼에 적절한 인덱스가 있는가
- JOIN 후 필요한 컬럼이 Covering되는가
- 안쪽에서 한 번 탐색할 때 평균 몇 행이 나오는가
- 데이터 타입 불일치로 인덱스 Probe가 깨지지 않는가

---

## 8.5 Hash Join

MySQL은 조건과 실행 계획에 따라 Hash Join을 사용할 수 있다.

개념적으로:

```text
작은 입력으로 Hash Table 생성
→ 큰 입력을 스캔하며 Hash Probe
```

인덱스 Nested Loop가 항상 최선은 아니다.

- 양쪽에서 많은 행을 읽어야 함
- 적절한 인덱스가 없음
- 동등 JOIN
- 한쪽 입력이 메모리에 구축 가능한 크기

등의 상황에서는 Hash Join이 유리할 수 있다.

그러나 Hash Table이 커지면 메모리와 임시 공간 사용이 증가하므로 실행 계획과 실제 실행 통계를 확인해야 한다.

공식 문서:  
- [Hash Join Optimization](https://dev.mysql.com/doc/refman/8.4/en/hash-join-optimization.html)

---

# 9. 임시 테이블과 데이터 타입

## 9.1 내부 임시 테이블이 생기는 경우

MySQL은 다음 연산에서 내부 임시 테이블을 사용할 수 있다.

- 일부 `GROUP BY`
- `ORDER BY`와 `GROUP BY` 컬럼 조합이 다름
- `DISTINCT`
- `UNION`
- Derived Table / CTE Materialization
- Window Function 처리
- 일부 복잡한 쿼리

`EXPLAIN`에서 다음 표시를 확인할 수 있다.

```text
Using temporary
Using filesort
```

`Using temporary`가 무조건 나쁜 것은 아니지만, 처리 행 수가 크고 디스크로 Spill되면 비용이 커질 수 있다.

공식 문서:  
- [Internal Temporary Table Use in MySQL](https://dev.mysql.com/doc/refman/8.4/en/internal-temporary-tables.html)
- [EXPLAIN Output Format](https://dev.mysql.com/doc/refman/8.4/en/explain-output.html)

---

## 9.2 넓은 데이터 타입이 임시 테이블에 미치는 영향

```sql
SELECT customer_id, MAX(order_notes)
FROM orders
GROUP BY customer_id;
```

`order_notes`가 큰 `TEXT`라면 내부 처리 행 폭이 커진다.

행 폭이 커질수록:

- 메모리 임시 테이블에 들어가는 행 수 감소
- 임시 테이블 총 메모리 사용 증가
- 디스크 임시 테이블 전환 가능성 증가
- 정렬 시 복사되는 데이터 증가
- CPU Cache 효율 저하
- I/O 증가

따라서 중간 처리에서는 필요한 컬럼만 선택하는 것이 중요하다.

나쁜 예:

```sql
SELECT *
FROM (
    SELECT *
    FROM orders
    WHERE created_at >= CURRENT_DATE - INTERVAL 30 DAY
) x
GROUP BY x.customer_id;
```

개선 방향:

```sql
SELECT customer_id, COUNT(*)
FROM orders
WHERE created_at >= CURRENT_DATE - INTERVAL 30 DAY
GROUP BY customer_id;
```

---

## 9.3 SELECT *의 숨은 비용

`SELECT *`는 단순 네트워크 전송량 문제만이 아니다.

- Covering Index 기회 상실
- Clustered Index Lookup 증가
- 더 넓은 임시 테이블
- 정렬 버퍼에 복사되는 데이터 증가
- BLOB/TEXT Overflow Page 접근 가능
- 애플리케이션 객체 생성 및 GC 증가
- 스키마 변경 시 불필요한 컬럼 전송

따라서 읽는 컬럼을 명시해야 한다.

---

## 9.4 BLOB/TEXT와 임시 테이블

큰 문자열이나 바이너리 컬럼은 다음 작업에 특히 불리하다.

- `DISTINCT`
- `GROUP BY`
- `ORDER BY`
- Materialized Derived Table
- Hash Join Build Side
- 대량 네트워크 반환

필요한 경우 먼저 식별자만 추출하고 마지막 단계에서 본문을 조회하는 2단계 접근이 유리할 수 있다.

```sql
SELECT o.order_id
FROM orders o
WHERE ...
ORDER BY ...
LIMIT 100;
```

그 후:

```sql
SELECT order_id, order_notes
FROM orders
WHERE order_id IN (...);
```

단, 애플리케이션 왕복 횟수와 일관성 요구를 함께 고려해야 한다. 하나의 SQL에서 Derived Table과 JOIN으로 구현할 수도 있다.

---

# 10. 인덱스와 락

## 10.1 InnoDB의 Row Lock은 인덱스 레코드에 걸린다

InnoDB의 행 수준 잠금은 추상적인 “행 객체”가 아니라 **스캔한 인덱스 레코드**를 기준으로 관리된다.

따라서 적절한 인덱스가 없으면 UPDATE가 많은 레코드를 스캔하고 잠글 수 있다.

```sql
UPDATE orders
SET status = 'EXPIRED'
WHERE expires_at < NOW()
  AND status = 'READY';
```

적절한 인덱스가 없다면 많은 행을 검사하면서 잠금 범위와 유지 시간이 커질 수 있다.

```sql
INDEX idx_expire (status, expires_at)
```

조건과 작업 방식에 맞는 인덱스가 있으면 대상 범위를 더 정확히 찾을 수 있다.

공식 문서:  
- [InnoDB Locking](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking.html)

---

## 10.2 Record Lock, Gap Lock, Next-Key Lock

### Record Lock

특정 인덱스 레코드를 잠근다.

### Gap Lock

인덱스 레코드 사이의 간격을 잠근다.

### Next-Key Lock

```text
Record Lock + 앞쪽 Gap Lock
```

`REPEATABLE READ`에서 범위 조건을 잠금 읽기하거나 수정할 때 Phantom 방지를 위해 Next-Key Lock이 사용될 수 있다.

```sql
SELECT *
FROM orders
WHERE amount BETWEEN 10000 AND 20000
FOR UPDATE;
```

`amount` 인덱스가 있다면 해당 인덱스 범위와 Gap이 잠길 수 있다.

---

## 10.3 인덱스가 없을 때 잠금 범위

```sql
UPDATE users
SET grade = 'DORMANT'
WHERE last_login_at < '2025-01-01';
```

`last_login_at` 인덱스가 없으면 Clustered Index 전체를 스캔할 수 있다.

그 결과:

- 많은 레코드 검사
- 더 많은 페이지 접근
- 더 오랜 트랜잭션 시간
- 다른 트랜잭션과 경합 증가
- Deadlock 가능성 증가

단, 인덱스를 추가한다고 수정 대상 행 수 자체가 줄어드는 것은 아니다. 대상이 전체의 대부분이라면 결국 많은 Row를 잠가야 한다.

---

## 10.4 UNIQUE 인덱스와 잠금 범위

모든 컬럼이 정확히 지정된 UNIQUE 인덱스로 단건을 탐색하면 불필요한 Gap Lock을 줄일 수 있는 경우가 있다.

```sql
SELECT *
FROM users
WHERE email = 'a@example.com'
FOR UPDATE;
```

`email`이 UNIQUE라면 하나의 레코드를 정확히 식별할 수 있다.

반대로 비고유 인덱스나 범위 조건은 더 넓은 범위를 잠글 수 있다.

---

## 10.5 인덱스가 많을수록 쓰기 잠금 대상도 늘어난다

```sql
UPDATE orders
SET status = 'PAID'
WHERE order_id = ?;
```

`status`가 포함된 Secondary Index가 여러 개라면 각 인덱스 엔트리를 수정해야 한다.

```text
Clustered Index Row 수정
+ idx_status 수정
+ idx_status_created 수정
+ idx_customer_status 수정
```

즉 읽기 최적화를 위해 만든 인덱스가 쓰기 비용과 래치·페이지 경합을 증가시킨다.

---

# 11. 과도한 인덱스의 비용

인덱스 하나를 추가할 때마다 다음 비용을 지불한다.

- INSERT 시 인덱스 엔트리 추가
- DELETE 시 인덱스 엔트리 제거 또는 삭제 마킹
- 인덱스 컬럼 UPDATE 시 기존 엔트리 삭제 + 새 엔트리 삽입
- Page Split 가능성 증가
- Buffer Pool 점유
- Redo Log 증가
- 백업 크기 증가
- 복제 및 복구 시간 증가
- 옵티마이저가 비교해야 할 후보 증가
- DDL 시간과 공간 증가

다음과 같이 중복되는 인덱스를 주의한다.

```sql
INDEX idx_a (a)
INDEX idx_a_b (a, b)
```

`idx_a_b`가 `a` 단독 조건에도 활용될 수 있으므로 `idx_a`가 완전히 중복될 수 있다.

그러나 다음 경우에는 단일 인덱스를 유지할 이유가 있을 수 있다.

- `idx_a_b`가 매우 넓어 `idx_a`가 훨씬 작음
- 단일 컬럼 인덱스가 특정 쿼리에 더 낮은 비용
- FK 제약 또는 실행 계획 안정성
- 서로 다른 정렬 요구
- 실제 통계상 성능 차이

삭제 전에는 Invisible Index로 시험할 수 있다.

```sql
ALTER TABLE orders
ALTER INDEX idx_a INVISIBLE;
```

Invisible Index는 옵티마이저의 일반 실행 계획 후보에서 제외하면서 물리적으로는 유지할 수 있어 영향 검증에 유용하다.

공식 문서:  
- [Invisible Indexes](https://dev.mysql.com/doc/refman/8.4/en/invisible-indexes.html)

---

# 12. 테이블을 나누는 기준

정규화만으로 테이블 분리를 결정하면 운영 성능과 트랜잭션 특성을 놓칠 수 있다.

테이블 분리는 다음 관점에서 판단한다.

1. 변경 주기
2. 접근 주기
3. Row 폭
4. Lock 경합
5. 트랜잭션 경계
6. 생명주기와 보존 정책
7. 보안 및 권한
8. 조회 시 JOIN 횟수
9. 쓰기 원자성
10. 캐시 지역성
11. 인덱스 크기
12. 운영 및 배포 독립성

---

## 12.1 자주 읽는 Hot Column과 드물게 읽는 Cold Column 분리

예:

```sql
users
- user_id
- email
- status
- nickname
- last_login_at
- profile_text
- profile_image_url
- preferences_json
```

목록과 인증에서는 앞쪽 컬럼만 자주 필요하고, `profile_text`, 이미지 URL, 큰 JSON은 드물게 사용될 수 있다.

분리:

```sql
users
- user_id
- email
- status
- nickname
- last_login_at

user_profiles
- user_id
- profile_text
- profile_image_url
- preferences_json
```

### 장점

- 핵심 테이블 Row 폭 감소
- Clustered Leaf Page당 행 수 증가
- 목록 조회 시 읽는 페이지 수 감소
- 핵심 인덱스와 데이터의 Buffer Pool 효율 증가
- 큰 컬럼 수정으로 핵심 Row가 Dirty Page가 되는 현상 감소
- 프로필 수정과 계정 상태 수정의 경합 감소 가능

### 단점

- 상세 조회 시 JOIN 또는 추가 쿼리 필요
- 두 테이블 동시 수정 시 트랜잭션 범위 확대
- 네트워크 왕복을 잘못 설계하면 N+1 발생
- FK 및 데이터 삭제 순서 관리 필요

분리 기준은 “컬럼이 많다”가 아니라 **자주 함께 읽고 함께 변경되는가**다.

---

## 12.2 변경 빈도가 다른 컬럼 분리

예:

```text
products
- name
- description
- category_id
- view_count
- like_count
```

`view_count`가 매우 자주 갱신된다면 상품 본문과 같은 Row를 계속 수정하게 된다.

가능한 분리:

```text
products
product_counters
```

### 기대 효과

- 자주 변경되는 Counter Page와 거의 불변인 상품 Page 분리
- Dirty Page 범위 분리
- 상품 정보 수정과 Counter 갱신의 Row Lock 경합 감소
- Redo/Undo 및 Buffer Pool 오염 패턴 분리

### 주의

단순 분리만으로 Counter의 단일 Row Hotspot 문제는 해결되지 않는다.

조회 수가 극단적으로 높다면:

- Redis 등 외부 Counter
- Sharded Counter
- 비동기 집계
- Append-only Event
- 일정 주기 Batch 반영

등을 검토해야 한다.

---

## 12.3 선택적 속성 분리

대부분의 행에서 NULL인 큰 컬럼은 별도 테이블이 유리할 수 있다.

```text
orders
order_refund_details
```

환불된 주문만 Refund Detail Row를 가진다.

### 장점

- 기본 주문 Row 폭 감소
- 대부분의 조회가 불필요한 컬럼을 읽지 않음
- 환불 업무의 인덱스와 잠금 분리
- 민감 정보 권한 분리 가능

### 단점

- 존재 여부 확인을 위한 JOIN
- 업무 로직 복잡도 증가
- 1:1 관계의 일관성 관리 필요

---

## 12.4 락 경합을 줄이기 위한 분리

예:

```text
accounts
- account_id
- profile fields
- balance
```

프로필 수정과 잔액 갱신이 같은 Row에 있으면 서로 다른 업무가 동일 레코드 락을 두고 경쟁할 수 있다.

분리:

```text
accounts
account_balances
```

이제 프로필 수정과 잔액 수정이 서로 다른 Row를 잠근다.

하지만 다음을 반드시 확인해야 한다.

- 두 값이 항상 원자적으로 변경되어야 하는가?
- 분리 후 트랜잭션이 두 테이블을 항상 같이 잠그게 되는가?
- 락 순서가 일관적인가?
- JOIN 비용이 핵심 조회에 과도하지 않은가?
- 잔액처럼 강한 정합성이 필요한 데이터에 캐시나 비동기 반영을 잘못 적용하지 않았는가?

---

## 12.5 테이블 접근 횟수 관점

### 하나의 넓은 테이블

```text
1번의 Clustered Index Lookup
→ 필요한 모든 컬럼 획득
```

장점:

- JOIN 없음
- 단건 상세 조회 단순
- 한 Row Lock으로 원자적 수정 가능

단점:

- Row가 넓어 페이지당 행 수 감소
- 목록 조회도 큰 Row Page를 읽음
- 서로 무관한 수정이 같은 Row Lock에서 경합
- 모든 Secondary Index의 PK Lookup 대상 데이터 페이지가 큼
- 큰 컬럼 때문에 Overflow Page 추가 접근 가능

### 여러 개의 좁은 테이블

```text
기본 테이블 Lookup
+ 상세 테이블 Lookup
+ 부가 테이블 Lookup
```

장점:

- 필요한 데이터만 읽음
- 각 테이블의 Row가 좁음
- Buffer Pool Locality 개선 가능
- 락과 변경 주기 분리
- 보존·백업·권한 정책 분리

단점:

- JOIN 또는 추가 Index Lookup 증가
- Nested Loop 반복 비용
- N+1 위험
- 트랜잭션과 Deadlock 순서 복잡
- 데이터 일관성 관리 비용

따라서 분리는 “접근 횟수를 무조건 줄이는 것”과 “각 접근에서 읽는 페이지와 경합을 줄이는 것” 사이의 교환이다.

---

## 12.6 같이 읽히는 컬럼은 같이 둔다

다음 컬럼이 거의 모든 요청에서 함께 필요하다면 무리하게 분리할 이유가 없다.

```text
orders
- order_id
- customer_id
- status
- ordered_at
- total_amount
```

이들을 각각 분리하면 매 요청마다 여러 JOIN이 필요하고, Lock 순서와 트랜잭션이 복잡해진다.

테이블 분리의 기본 질문:

```text
이 데이터는 같은 시점에 생성되는가?
같이 읽히는가?
같이 변경되는가?
같이 잠겨야 하는가?
같이 삭제되는가?
같은 보존 기간을 가지는가?
```

대부분 “예”라면 같은 테이블이 자연스럽다.

---

## 12.7 생명주기와 보존 기간이 다르면 분리

예:

```text
orders                영구 보존
order_access_logs     90일 보존
order_events          2년 보존
```

분리하면 다음 운영이 쉬워진다.

- 오래된 데이터 삭제
- Archive
- Partition Drop
- 압축 정책
- 백업 주기
- 개인정보 파기
- 권한 분리

수억 건의 로그를 핵심 주문 Row에 붙여 넣는 구조는 정규화 여부를 떠나 생명주기 관점에서 부적절하다.

---

## 12.8 대량 증가하는 1:N 데이터는 분리

다음은 별도 테이블이 자연스럽다.

- 주문과 주문 이력
- 사용자와 로그인 기록
- 게시물과 댓글
- 계정과 거래 내역
- 작업과 실행 로그

한 행에 JSON Array로 누적하면:

- 부분 수정이 어려움
- 전체 JSON 재기록 가능
- Row 크기 증가
- 인덱싱 제한
- 잠금 범위 확대
- 동시 추가 충돌
- 개별 항목 보존·삭제 어려움

---

## 12.9 테이블을 너무 많이 나누는 문제

지나친 수직 분할은 다음 문제를 만든다.

```text
users
user_names
user_emails
user_status
user_preferences
user_profile_images
```

- 모든 조회가 JOIN 체인
- 옵티마이저의 Join Order 복잡도 증가
- FK와 DDL 관리 비용
- 애플리케이션 N+1
- 여러 테이블 Lock 순서에 따른 Deadlock
- 데이터 이관과 장애 복구 복잡
- 변경 한 번에 많은 인덱스 Probe

MySQL은 많은 테이블을 운영할 수 있지만, 테이블 수가 많아지면 Table Cache, 파일 디스크립터, Metadata Lock, DDL 관리 비용도 증가한다.

공식 문서:  
- [Optimizing for Many Tables](https://dev.mysql.com/doc/refman/8.4/en/optimizing-for-many-tables.html)
- [Metadata Locking](https://dev.mysql.com/doc/refman/8.4/en/metadata-locking.html)

---

# 13. 테이블 분리와 Deadlock

분리 전:

```sql
UPDATE accounts
SET balance = balance - 1000,
    updated_at = NOW()
WHERE account_id = 1;
```

한 Row만 잠글 수 있다.

분리 후:

```text
accounts
account_balances
account_audit_summary
```

하나의 업무가 세 테이블을 갱신하면 여러 Row Lock을 획득한다.

트랜잭션 A:

```text
accounts → account_balances
```

트랜잭션 B:

```text
account_balances → accounts
```

서로 반대 순서라면 Deadlock 가능성이 생긴다.

따라서 테이블 분리 후에는 다음이 중요하다.

- 모든 코드 경로에서 동일한 테이블 접근 순서
- 동일 테이블 안에서도 PK 정렬 순서로 잠금
- 트랜잭션을 짧게 유지
- 사용자 입력이나 외부 API를 트랜잭션 안에서 기다리지 않음
- 대량 수정은 작은 Batch로 분할
- Deadlock Retry 구현

공식 문서:  
- [Deadlocks in InnoDB](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks.html)

---

# 14. 분할과 파티셔닝은 다르다

## 14.1 테이블 분할

서로 다른 의미 또는 접근 특성의 컬럼·행을 별도 테이블로 만드는 논리 설계다.

```text
users
user_profiles
```

## 14.2 파티셔닝

하나의 논리 테이블을 파티션 키에 따라 여러 물리 영역으로 나눈다.

```text
order_logs
├─ p2025
├─ p2026
└─ p2027
```

파티셔닝의 핵심 이점은 다음과 같은 경우다.

- Partition Pruning
- 기간 단위 대량 삭제
- 데이터 생명주기 관리
- 관리 작업 범위 축소

파티셔닝이 인덱스를 자동으로 더 좋은 구조로 만들어 주는 것은 아니다. 쿼리 조건에 파티션 키가 없거나 Pruning이 안 되면 여러 파티션을 모두 접근할 수 있다.

공식 문서:  
- [Partitioning Types](https://dev.mysql.com/doc/refman/8.4/en/partitioning-types.html)

---

# 15. 실전 인덱스 설계 예제

## 15.1 주문 목록

요구사항:

```sql
SELECT order_id, status, total_amount, created_at
FROM orders
WHERE customer_id = ?
  AND status = ?
ORDER BY created_at DESC
LIMIT 20;
```

후보 인덱스:

```sql
INDEX idx_customer_status_created (
    customer_id,
    status,
    created_at DESC
)
```

InnoDB Secondary Index에는 PK가 포함되지만 `total_amount`는 없다.

Clustered Lookup을 제거하려면:

```sql
INDEX idx_customer_status_created_amount (
    customer_id,
    status,
    created_at DESC,
    total_amount
)
```

판단:

- 쿼리 빈도
- 고객당 주문 건수
- `total_amount` 추가로 늘어나는 인덱스 크기
- 주문 INSERT 처리량
- 상태 변경 빈도
- 기존 인덱스와 중복 여부

상태가 자주 변경된다면 `status` 포함 인덱스 유지 비용이 클 수 있다.

---

## 15.2 작업 큐

```sql
SELECT job_id
FROM jobs
WHERE status = 'READY'
  AND scheduled_at <= NOW()
ORDER BY scheduled_at
LIMIT 100
FOR UPDATE SKIP LOCKED;
```

후보 인덱스:

```sql
INDEX idx_queue (status, scheduled_at, job_id)
```

효과:

- READY 범위에서 실행 시간이 지난 작업만 순서대로 탐색
- 정렬 회피
- 빠르게 LIMIT 도달
- 스캔 및 잠금 범위 감소
- PK인 `job_id`는 Secondary Index에 이미 포함될 수 있음

주의:

- 모든 Worker가 같은 선두 Leaf Page를 경쟁할 수 있음
- READY 상태로의 변경이 집중됨
- 완료 후 인덱스 엔트리 이동
- Queue 규모와 동시성에 따라 샤딩 키 추가 검토

---

## 15.3 Soft Delete

```sql
WHERE tenant_id = ?
  AND deleted_at IS NULL
  AND created_at >= ?
```

후보:

```sql
INDEX idx_active (
    tenant_id,
    deleted_at,
    created_at
)
```

그러나 대부분의 행이 `deleted_at IS NULL`이라면 `deleted_at`의 필터 효과는 낮다.

판단 요소:

- 삭제된 행의 비율
- 테넌트당 행 수
- 정렬 요구
- 실제 조회 기간
- 삭제된 행의 물리 제거·Archive 정책
- 인덱스 크기

Soft Delete는 모든 인덱스와 쿼리에 조건을 추가하고 데이터가 계속 누적되므로, 장기적으로 Archive Table 또는 Partition 전략을 함께 검토한다.

---

# 16. 실행 계획에서 확인할 항목

## 16.1 EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE
SELECT ...
```

확인할 핵심:

- 실제 실행 시간
- 실제 Loop 횟수
- 예상 Row와 실제 Row 차이
- Index Lookup 반복 횟수
- Filter 후 남는 비율
- Sort와 Temporary Table
- Join 순서
- Materialization

특히 다음 관계를 본다.

```text
Rows Read ≫ Rows Returned
```

차이가 크다면:

- 인덱스 선두 컬럼 부적절
- 선택도 추정 오류
- ICP로도 너무 많은 엔트리 검사
- 함수·형 변환으로 인덱스 범위 사용 불가
- 불필요한 Join
- 너무 늦게 적용되는 조건

등을 의심할 수 있다.

---

## 16.2 Handler Status

세션 또는 전역 상태를 통해 접근 패턴을 간접 확인할 수 있다.

```sql
SHOW SESSION STATUS LIKE 'Handler_read%';
```

대표적으로:

- `Handler_read_key`: 키 기반 조회
- `Handler_read_next`: 인덱스 순방향 스캔
- `Handler_read_rnd_next`: 테이블 또는 임시 결과 순차 접근과 연관
- `Handler_read_rnd`: 정렬 후 Row 접근 등과 연관

단일 지표만으로 결론 내리지 말고 쿼리 전후 Delta와 실행 계획을 함께 본다.

---

## 16.3 임시 테이블 상태

```sql
SHOW GLOBAL STATUS LIKE 'Created_tmp%';
```

대표 지표:

- `Created_tmp_tables`
- `Created_tmp_disk_tables`

디스크 임시 테이블 비율이 높으면 다음을 확인한다.

- GROUP BY / ORDER BY 인덱스 정렬 가능성
- SELECT 컬럼 폭
- BLOB/TEXT 포함 여부
- Derived Table Materialization
- DISTINCT
- Window Function
- TempTable 관련 메모리 설정
- 한 쿼리의 실제 중간 결과 크기

설정값을 키우기 전에 쿼리와 Row 폭을 먼저 줄이는 것이 우선이다.

---

## 16.4 Index 사용량

```sql
SELECT *
FROM sys.schema_unused_indexes;
```

주의:

- 서버 재시작 후 통계 기간이 짧을 수 있음
- 월말·배치·장애 대응 쿼리는 평소 사용되지 않을 수 있음
- UNIQUE/FK 인덱스의 의미
- 쓰기 비용과 읽기 이점 비교 필요

사용되지 않는 것으로 보인다면 바로 삭제하지 말고 Invisible Index로 검증한다.

---

# 17. 설계 체크리스트

## 17.1 인덱스

- [ ] PK가 짧고 안정적인가?
- [ ] 긴 복합 PK가 모든 Secondary Index를 키우고 있지 않은가?
- [ ] `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`를 한 인덱스로 연결할 수 있는가?
- [ ] Equality 조건 뒤에 Range·정렬 컬럼을 배치했는가?
- [ ] 결과 행이 많아 Row Lookup 폭증이 발생하지 않는가?
- [ ] Covering Index의 읽기 이득이 쓰기 비용보다 큰가?
- [ ] 중복·포함 관계 인덱스가 있는가?
- [ ] 낮은 선택도 컬럼을 단독으로 무의미하게 인덱싱하지 않았는가?
- [ ] 컬럼 함수나 암시적 형 변환으로 Sargability를 깨지 않았는가?
- [ ] UPDATE/DELETE의 탐색 인덱스가 잠금 범위를 줄이는가?

## 17.2 데이터 타입

- [ ] FK와 PK 타입, 크기, signedness가 같은가?
- [ ] 문자열 JOIN 컬럼의 문자셋과 Collation이 같은가?
- [ ] 날짜를 문자열로 저장하지 않았는가?
- [ ] 금액을 부동소수점으로 저장하지 않았는가?
- [ ] 습관적인 `VARCHAR(255)`가 과도하지 않은가?
- [ ] UUID를 `CHAR(36)` PK로 둘 때 전체 Secondary Index 비용을 계산했는가?
- [ ] `BIGINT`가 정말 필요한가?
- [ ] NULL의 업무 의미가 명확한가?
- [ ] 큰 BLOB/TEXT/JSON이 자주 읽는 Row를 비대하게 하지 않는가?

## 17.3 JOIN과 임시 테이블

- [ ] Outer 입력을 충분히 줄인 뒤 JOIN하는가?
- [ ] Inner Join Key에 적절한 인덱스가 있는가?
- [ ] 실제 Loop 횟수가 과도하지 않은가?
- [ ] JOIN 키에 함수나 CAST가 적용되지 않는가?
- [ ] `SELECT *` 때문에 Covering과 임시 테이블 크기가 악화되지 않는가?
- [ ] GROUP BY와 ORDER BY가 같은 인덱스 순서를 활용할 수 있는가?
- [ ] Materialization되는 Derived Table/CTE가 너무 넓지 않은가?
- [ ] 디스크 임시 테이블이 많이 만들어지는가?

## 17.4 테이블 분리

- [ ] 컬럼들이 실제로 같이 읽히는가?
- [ ] 같이 변경되는가?
- [ ] 같은 Row Lock으로 묶여야 하는가?
- [ ] 큰 Cold Column이 Hot Row를 비대하게 하는가?
- [ ] 변경 빈도가 높은 Counter가 핵심 Row와 경합하는가?
- [ ] 생명주기와 보존 기간이 다른가?
- [ ] 분리 후 JOIN과 Index Probe 수가 얼마나 증가하는가?
- [ ] 분리 후 트랜잭션이 여러 테이블을 잠그며 Deadlock이 늘지 않는가?
- [ ] 모든 코드에서 잠금 순서를 일관되게 유지할 수 있는가?
- [ ] 분리가 실제 병목 측정에 근거한 것인가?

---

# 18. 핵심 결론

1. **InnoDB Secondary Index는 PK를 포함한다.**  
   따라서 PK의 폭은 모든 Secondary Index의 크기와 Buffer Pool 효율에 영향을 준다.

2. **Secondary Index 조회는 끝이 아닐 수 있다.**  
   필요한 컬럼이 인덱스에 없으면 PK를 이용해 Clustered Index를 다시 탐색한다.

3. **Covering Index는 Row Lookup을 줄이지만 공짜가 아니다.**  
   인덱스가 넓어져 쓰기, 메모리, 페이지 수, Redo 비용이 증가한다.

4. **데이터 타입은 페이지당 레코드 수를 결정한다.**  
   작은 차이가 수억 행과 여러 Secondary Index에서 큰 저장·I/O 차이로 확대된다.

5. **JOIN 키 타입은 일치시켜야 한다.**  
   타입·signedness·문자셋·Collation 불일치는 변환 비용과 인덱스 사용성 문제를 만든다.

6. **임시 테이블 비용은 행 수와 행 폭에 좌우된다.**  
   `SELECT *`, 긴 문자열, BLOB/TEXT, 불필요한 Materialization은 Memory Spill과 디스크 I/O를 증가시킨다.

7. **인덱스는 락 범위에도 영향을 준다.**  
   InnoDB는 스캔한 인덱스 레코드를 기준으로 잠그므로, 부적절한 인덱스는 더 많은 레코드와 Gap을 건드릴 수 있다.

8. **테이블 분리는 정규화만의 문제가 아니다.**  
   Row 폭, Cache Locality, 변경 빈도, Lock 경합, 생명주기, 접근 횟수와 트랜잭션 원자성을 함께 판단해야 한다.

9. **테이블을 나누면 한 번의 접근은 가벼워질 수 있지만 접근 횟수는 늘어난다.**  
   핵심은 JOIN 횟수 자체가 아니라 전체 페이지 접근량과 경합, 시스템 복잡도가 실제로 줄어드는지다.

10. **최종 판단은 EXPLAIN ANALYZE와 운영 지표로 해야 한다.**  
    일반 원칙은 후보를 만드는 도구이고, 실제 데이터 분포와 쿼리 패턴이 결론을 결정한다.

---

# 19. 공식 참고 자료

1. MySQL 8.4 Reference Manual — Clustered and Secondary Indexes  
   https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html

2. MySQL 8.4 Reference Manual — The Physical Structure of an InnoDB Index  
   https://dev.mysql.com/doc/refman/8.4/en/innodb-physical-structure.html

3. MySQL 8.4 Reference Manual — Multiple-Column Indexes  
   https://dev.mysql.com/doc/refman/8.4/en/multiple-column-indexes.html

4. MySQL 8.4 Reference Manual — How MySQL Uses Indexes  
   https://dev.mysql.com/doc/refman/8.4/en/mysql-indexes.html

5. MySQL 8.4 Reference Manual — Index Condition Pushdown Optimization  
   https://dev.mysql.com/doc/refman/8.4/en/index-condition-pushdown-optimization.html

6. MySQL 8.4 Reference Manual — Multi-Range Read Optimization  
   https://dev.mysql.com/doc/refman/8.4/en/mrr-optimization.html

7. MySQL 8.4 Reference Manual — Internal Temporary Table Use  
   https://dev.mysql.com/doc/refman/8.4/en/internal-temporary-tables.html

8. MySQL 8.4 Reference Manual — Data Type Storage Requirements  
   https://dev.mysql.com/doc/refman/8.4/en/storage-requirements.html

9. MySQL 8.4 Reference Manual — Optimizing Database Structure  
   https://dev.mysql.com/doc/refman/8.4/en/optimizing-database-structure.html

10. MySQL 8.4 Reference Manual — InnoDB Locking  
    https://dev.mysql.com/doc/refman/8.4/en/innodb-locking.html

11. MySQL 8.4 Reference Manual — Deadlocks in InnoDB  
    https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks.html

12. MySQL 8.4 Reference Manual — EXPLAIN Output Format  
    https://dev.mysql.com/doc/refman/8.4/en/explain-output.html

13. MySQL 8.4 Reference Manual — Hash Join Optimization  
    https://dev.mysql.com/doc/refman/8.4/en/hash-join-optimization.html

14. MySQL 8.4 Reference Manual — Invisible Indexes  
    https://dev.mysql.com/doc/refman/8.4/en/invisible-indexes.html

15. MySQL 8.4 Reference Manual — Metadata Locking  
    https://dev.mysql.com/doc/refman/8.4/en/metadata-locking.html

16. MySQL 8.4 Reference Manual — Partitioning Types  
    https://dev.mysql.com/doc/refman/8.4/en/partitioning-types.html

이 문서는 chatgpt의 도움을 받아서 작성되었습니다.