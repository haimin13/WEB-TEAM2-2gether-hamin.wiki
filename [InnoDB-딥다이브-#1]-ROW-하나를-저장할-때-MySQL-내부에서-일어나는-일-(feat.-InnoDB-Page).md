## 1. InnoDB Page란?

InnoDB Page는 InnoDB가 테이블스페이스의 데이터를 관리하는 기본 블록입니다. 기본 페이지 크기는 **16 KiB**이며, MySQL 인스턴스를 초기화할 때 `innodb_page_size`를 지정하여 4 KiB, 8 KiB, 16 KiB, 32 KiB 또는 64 KiB로 설정할 수 있습니다.[^page-size]

```text
+-------------------------------------------------------------------+
|                        InnoDB Tablespace                          |
|  +-------------------+  +-------------------+  +---------------+  |
|  |   Page 0 (16KiB)  |  |   Page 1 (16KiB)  |  | Page n (16KiB)|  |
|  +-------------------+  +-------------------+  +---------------+  |
+-------------------------------------------------------------------+
```

테이블과 인덱스 데이터는 페이지 단위로 버퍼 풀에 캐시됩니다. 행 하나를 조회할 때도 해당 행이 들어 있는 페이지가 버퍼 풀에 없다면 페이지를 읽어 와야 합니다.

다만, 다음과 같이 구분해서 이해해야 합니다.

- **버퍼 풀과 데이터 파일 사이의 데이터 페이지 I/O 단위**는 페이지입니다.
- 행 하나를 수정하더라도 버퍼 풀에서는 그 행이 포함된 페이지가 Dirty Page가 됩니다.
- 트랜잭션 커밋 때마다 수정된 16 KiB 페이지 전체를 즉시 데이터 파일에 쓰는 것은 아닙니다. 변경 내용은 먼저 Redo Log에 기록되고, Dirty Page는 백그라운드 플러시 과정에서 나중에 데이터 파일로 기록됩니다.

즉, “행 하나를 수정하면 항상 즉시 16 KiB 전체를 디스크에 쓴다”라고 이해하면 부정확합니다.

---

## 2. Page, Extent, Segment, Tablespace의 관계

페이지 위의 공간 관리 단위도 함께 알아야 합니다.

```text
Tablespace
  └─ Segment
       └─ Extent
            └─ Page
```

- **Page**: 기본 저장 및 버퍼 관리 단위
- **Extent**: 연속된 페이지 묶음
- **Segment**: 하나의 인덱스를 구성하는 페이지 집합
- **Tablespace**: 하나 이상의 데이터 파일로 구성되는 논리적 저장 공간

기본 16 KiB 페이지를 사용하는 경우 일반적인 Extent는 64개 페이지, 즉 1 MiB입니다. 다만 페이지 크기에 따라 Extent 구성은 달라질 수 있으므로 “Extent는 항상 1 MiB”라고 외우는 것보다 페이지 크기와 함께 이해해야 합니다.[^file-space]

하나의 B+ Tree 인덱스는 일반적으로 다음 공간을 별도 Segment로 관리합니다.

- Leaf Page Segment
- Non-Leaf Page Segment

클러스터드 인덱스의 Leaf Page에는 실제 행 데이터가 들어 있고, 세컨더리 인덱스의 Leaf Page에는 세컨더리 키와 해당 행의 기본 키가 들어갑니다.[^clustered]

---

## 3. InnoDB Index Page 내부 구조

아래 구조는 일반적인 **INDEX Page**를 기준으로 한 개념도입니다.

```text
+-------------------------------------------------------------------+
| File Header (FIL Header, 38 bytes)                                |
+-------------------------------------------------------------------+
| Page Header (INDEX Header, 36 bytes)                              |
+-------------------------------------------------------------------+
| Infimum / Supremum System Records                                |
+-------------------------------------------------------------------+
| User Records                                                      |
|   ↓ 아래 방향으로 증가                                            |
+-------------------------------------------------------------------+
| Free Space                                                        |
+-------------------------------------------------------------------+
| Page Directory                                                    |
|   ↑ 페이지 끝에서 위 방향으로 증가                                |
+-------------------------------------------------------------------+
| File Trailer (8 bytes)                                            |
+-------------------------------------------------------------------+
```

### 3.1 File Header

대표적으로 다음 정보를 가집니다.

- 페이지 번호
- 페이지 유형
- 페이지 LSN 관련 정보
- 같은 인덱스 레벨의 이전/다음 페이지 번호

`FIL_PAGE_PREV`와 `FIL_PAGE_NEXT`는 같은 B+ Tree 레벨의 페이지를 연결합니다. 특히 Leaf Page들은 키 순서에 따라 연결되므로 범위 스캔 시 다음 Leaf Page로 이동할 수 있습니다.

주의할 점은 이 포인터가 “모든 종류의 페이지가 무조건 B+ Tree 이중 연결 리스트를 이룬다”는 뜻은 아니라는 것입니다. INDEX Page에서 동일 레벨 페이지의 연결 관계를 설명할 때 사용하는 것이 정확합니다.

### 3.2 Page Header

INDEX Page의 내부 관리를 위한 정보를 포함합니다.

- Directory Slot 수
- Heap에 저장된 레코드 수
- 첫 Free Record 위치
- 삭제 후 재사용 가능한 Garbage 공간
- 마지막 삽입 위치 및 삽입 방향 관련 정보
- 페이지 레벨
- 인덱스 식별 정보

### 3.3 Infimum / Supremum

INDEX Page마다 존재하는 가상 경계 레코드입니다.

- `infimum`: 페이지 안의 어떤 사용자 레코드보다도 작은 값
- `supremum`: 페이지 안의 어떤 사용자 레코드보다도 큰 값

실제 사용자 데이터가 아니라 레코드 연결과 탐색 로직의 경계를 단순화하기 위한 시스템 레코드입니다.

### 3.4 User Records

실제 인덱스 레코드가 저장되는 영역입니다.

- 클러스터드 인덱스 Leaf Page: 기본 키와 실제 행 데이터
- 세컨더리 인덱스 Leaf Page: 세컨더리 인덱스 컬럼과 기본 키
- Non-Leaf Page: 하위 페이지를 찾기 위한 키와 Child Page 번호

세컨더리 인덱스는 행의 물리 주소 대신 기본 키를 저장합니다. 따라서 세컨더리 인덱스만으로 필요한 컬럼을 모두 처리하지 못하면 세컨더리 인덱스에서 기본 키를 찾은 뒤 클러스터드 인덱스를 다시 탐색합니다.[^clustered]

### 3.5 Free Space와 Garbage

두 개념은 구분해야 합니다.

- **Free Space**: 아직 레코드 저장에 사용되지 않은 연속 공간
- **Garbage Space**: 삭제 또는 갱신으로 인해 사용하지 않게 되었지만 페이지 내부에서 재사용할 수 있는 공간

레코드 삭제가 곧바로 파일 크기 감소로 이어지는 것은 아닙니다. 페이지 내부 공간으로 재사용되거나, 페이지 병합 및 테이블 재구축 같은 별도 과정이 필요할 수 있습니다.

### 3.6 Page Directory

페이지 끝부분에는 일부 레코드를 가리키는 Directory Slot 배열이 저장됩니다.

Page Directory는 모든 레코드의 포인터를 하나씩 저장하는 Dense Index가 아니라, 여러 레코드를 하나의 그룹으로 묶는 Sparse Directory입니다. 탐색 시 다음과 같은 방식이 사용됩니다.

1. Directory Slot을 이진 탐색
2. 선택된 Slot이 담당하는 소규모 레코드 그룹을 순차 탐색

따라서 “Page Directory 덕분에 페이지 내부의 모든 탐색이 순수한 이진 탐색만으로 끝난다”기보다는 **이진 탐색과 짧은 선형 탐색을 결합한다**고 이해하는 것이 정확합니다.

### 3.7 File Trailer와 Torn Page

File Trailer는 페이지 무결성 검증에 사용되는 정보를 포함합니다. 하지만 Torn Page 보호를 File Trailer만으로 설명하면 부족합니다.

InnoDB는 기본적으로 **Doublewrite Buffer**를 사용합니다. 데이터 파일의 최종 위치에 페이지를 쓰기 전에 Doublewrite 영역에 먼저 안전한 복사본을 기록합니다. 데이터 파일 쓰기 도중 장애가 발생해 페이지 일부만 기록되면, 복구 과정에서 Doublewrite Buffer의 정상 복사본을 사용할 수 있습니다.[^doublewrite]

---

## 4. 페이지 유형

InnoDB의 모든 페이지가 INDEX Page 구조를 갖는 것은 아닙니다. 주요 페이지 유형에는 다음이 있습니다.

- INDEX Page
- Undo Log Page
- Inode Page
- Insert Buffer Bitmap Page
- File Space Header Page
- Extent Descriptor Page
- Blob/Overflow Page
- Transaction System Page

따라서 38-byte File Header와 8-byte Trailer는 많은 페이지 유형에서 공통적으로 볼 수 있지만, 그 사이의 내부 구조는 페이지 유형에 따라 달라집니다.

---

## 5. 행이 페이지에 저장되는 방식과 Overflow Page

모든 컬럼 값이 반드시 클러스터드 인덱스 Leaf Page 안에 전부 저장되는 것은 아닙니다.

행이 페이지 내 허용 크기를 초과하면 `VARCHAR`, `VARBINARY`, `BLOB`, `TEXT` 같은 가변 길이 컬럼 일부가 별도의 Overflow Page에 저장될 수 있습니다.[^row-format]

### ROW_FORMAT별 차이

| ROW_FORMAT | 긴 가변 길이 컬럼의 대표적인 저장 방식 |
|---|---|
| `COMPACT`, `REDUNDANT` | 최대 768-byte Prefix를 레코드에 남기고 나머지를 Off-page에 저장할 수 있음 |
| `DYNAMIC`, `COMPRESSED` | 일반적으로 20-byte 외부 저장 포인터를 남기고 값을 Off-page에 저장할 수 있음 |

MySQL 8.4에서 지원되는 행 형식은 `REDUNDANT`, `COMPACT`, `DYNAMIC`, `COMPRESSED`입니다. `DYNAMIC`은 일반적인 기본 선택입니다.[^row-format]

---

## 6. Page 크기 선택

`innodb_page_size`는 인스턴스 초기화 전에 결정해야 하며 운영 중 온라인 변경할 수 없습니다.

```bash
mysqld --initialize --innodb-page-size=4096
```

지원되는 값은 다음과 같습니다.

- 4 KiB
- 8 KiB
- 16 KiB
- 32 KiB
- 64 KiB

### 단순한 OLTP/OLAP 구분은 위험하다

“작은 페이지는 OLTP, 큰 페이지는 OLAP”이라고 일률적으로 판단하면 안 됩니다. 실제 선택에는 다음 요소가 함께 작용합니다.

- 평균 행 크기
- 인덱스 키 크기
- Buffer Pool 크기
- 접근 지역성
- Range Scan 비율
- 저장 장치의 I/O 특성
- 압축 사용 여부
- 최대 인덱스 키 길이와 최대 행 크기 제한

### 일반적인 경향

| 작은 페이지 | 큰 페이지 |
|---|---|
| 작은 레코드의 랜덤 접근에서 읽어 오는 불필요한 바이트가 줄 수 있음 | 한 페이지에 더 많은 키를 저장해 Fan-out이 커질 수 있음 |
| 같은 Buffer Pool 용량으로 더 많은 개별 페이지를 관리해야 함 | 페이지 하나가 차지하는 Buffer Pool 공간이 큼 |
| 최대 인덱스 키 길이가 작아짐 | 큰 레코드와 큰 키에 유리할 수 있음 |
| B+ Tree 높이가 증가할 가능성 | B+ Tree 높이가 감소할 가능성 |

4 KiB와 8 KiB 페이지에서는 최대 인덱스 키 길이가 16 KiB 기준보다 비례하여 작아집니다. 반대로 32 KiB와 64 KiB 페이지는 `ROW_FORMAT=COMPRESSED` 테이블 압축을 지원하지 않는 등 기능 제약이 있습니다.[^limits][^general-tablespace]

실무에서는 특별한 이유가 없다면 기본 16 KiB를 유지하고, 변경 전 실제 데이터와 쿼리 패턴으로 벤치마크하는 것이 안전합니다.

---

## 7. Page Split

INDEX Leaf Page에 새 레코드를 삽입할 연속 공간이 부족하면 Page Reorganization 또는 Page Split이 발생할 수 있습니다.

```text
[기존 Leaf Page]
+---------------------------------------+
| 10 | 20 | 30 | 40 | ... 공간 부족     |
+---------------------------------------+
                 |
                 | 25 삽입
                 v
[분할 후]
+----------------------+    +----------------------+
| 10 | 20 | ...        |<-->| 25 | 30 | 40 | ...  |
+----------------------+    +----------------------+
```

### 무작위 키 삽입

UUIDv4처럼 키 순서가 무작위이면 기존 Leaf Page의 중간에 삽입되는 경우가 많습니다.

- 여러 Leaf Page에서 Split 발생 가능
- 페이지의 논리 순서와 물리적 배치가 멀어질 수 있음
- 캐시 지역성과 공간 활용률이 나빠질 수 있음
- 세컨더리 인덱스에도 긴 기본 키가 복제되어 저장 공간이 증가할 수 있음

### 순차 키 삽입

`AUTO_INCREMENT`처럼 계속 증가하는 키는 주로 B+ Tree의 오른쪽 끝 Leaf Page에 삽입됩니다.

- 삽입 대상이 비교적 한정됨
- 중간 페이지의 무작위 Split을 줄일 수 있음
- Leaf Page의 논리적 순서를 유지하기 쉬움

다만 다음 표현은 지나친 단정입니다.

> 순차 삽입이면 항상 기존 페이지를 100% 채워 둔 채 새 페이지에만 레코드를 넣는다.

실제 페이지 채움률은 레코드 크기, 삭제와 갱신, 페이지 재구성, 분할 시점 등에 따라 달라집니다. MySQL 공식 문서도 InnoDB B-tree의 Fill Factor가 상황에 따라 대략 50%에서 100% 사이가 될 수 있다고 설명합니다.[^defrag]

따라서 핵심은 “순차 키가 Split을 완전히 제거한다”가 아니라 **무작위 위치 삽입과 페이지 단편화를 줄이는 경향이 있다**는 것입니다.

---

## 8. Page Merge와 Fragmentation

삭제로 인해 두 인접 페이지의 사용률이 낮아지면 페이지 병합이 발생할 수 있습니다. 페이지 병합과 분할이 반복되면 구조 변경 비용이 증가할 수 있습니다.

Fragmentation은 크게 두 관점으로 볼 수 있습니다.

1. 페이지 내부에 사용하지 않는 공간이 많음
2. 논리적으로 인접한 인덱스 페이지가 파일에서 물리적으로 멀리 떨어짐

테이블을 재구축하면 단편화를 줄일 수 있지만, 큰 테이블에서는 많은 I/O, 임시 공간, 로그 및 운영 부담이 생길 수 있습니다.

```sql
ALTER TABLE orders ENGINE = InnoDB;
-- 또는
ALTER TABLE orders FORCE;
```

운영 환경에서는 단순히 파일 크기가 커 보인다는 이유만으로 정기 재구축하지 말고, 실제 쿼리 지연과 공간 회수 필요성을 확인해야 합니다.[^defrag]

---

## 9. B+ Tree 재구조화

Leaf Page가 분할되면 부모 Non-Leaf Page에 새로운 경계 키와 Child Page 포인터를 추가해야 합니다.

```text
          [Root]
         /      \
      [A]        [B]
       |
       | Leaf Split
       v
          [Root 수정]
        /      |      \
      [A]     [C]     [B]
```

부모 페이지도 가득 차 있으면 Split이 상위로 전파될 수 있고, Root Page가 분할되면 Tree Height가 1 증가합니다.

다만 B+ Tree의 Fan-out은 매우 크기 때문에 수백만~수십억 건을 저장해도 높이가 비교적 낮은 경우가 많습니다. 단건 조회 비용은 단순한 이론적 `O(log N)`뿐 아니라 다음 요소에 더 크게 좌우될 수 있습니다.

- 필요한 페이지가 Buffer Pool에 있는지
- 세컨더리 인덱스 Lookup 후 클러스터드 인덱스 재탐색이 필요한지
- 인덱스 레코드 폭과 Fan-out
- 스토리지 지연 시간
- 동시성 및 락 대기

---

## 10. Redo Log, Dirty Page, WAL

InnoDB는 Write-Ahead Logging 원칙을 사용합니다.

```text
UPDATE 실행
   ↓
Buffer Pool의 페이지 수정 → Dirty Page
   ↓
Redo Log Buffer에 변경 기록
   ↓
정책에 따라 Redo Log를 디스크에 Flush
   ↓
Page Cleaner가 Dirty Page를 데이터 파일에 비동기 Flush
```

핵심은 **데이터 페이지보다 복구에 필요한 Redo 기록이 먼저 안전하게 기록되어야 한다**는 것입니다.

커밋 내구성은 `innodb_flush_log_at_trx_commit`과 Binary Log 설정 등에도 영향을 받습니다. Dirty Page의 데이터 파일 반영 시점과 트랜잭션 커밋 시점은 동일하지 않습니다.

---

## 11. Doublewrite Buffer

Doublewrite Buffer는 Redo Log와 목적이 다릅니다.

| 기능 | 목적 |
|---|---|
| Redo Log | 논리적/물리적 변경 기록을 재적용하여 최신 상태 복구 |
| Doublewrite Buffer | 데이터 페이지 쓰기 도중 일부만 기록된 Torn Page의 정상 복사본 제공 |

페이지를 데이터 파일에 기록하기 전에 Doublewrite 영역에 먼저 기록하고 Flush합니다. 이후 최종 데이터 파일 위치에 씁니다. 최종 쓰기 도중 장애가 발생하면 정상 복사본으로 페이지를 복구할 수 있습니다.[^doublewrite]

---

## 12. Buffer Pool과 Page 관리

```text
Buffer Pool
├─ LRU List
│   ├─ New Sublist
│   └─ Old Sublist
├─ Flush List
└─ Free List
```

### 12.1 LRU List와 Midpoint Insertion

InnoDB는 엄격한 단일 LRU가 아니라 New/Old Sublist를 사용합니다.

새로 읽은 페이지는 기본적으로 LRU Tail에서 3/8 지점, 즉 Old Sublist의 Head 부근에 삽입됩니다. 공식 변수 기준으로 `innodb_old_blocks_pct` 기본값은 37입니다.[^midpoint]

또한 `innodb_old_blocks_time`은 페이지가 읽힌 직후 짧은 시간 내 재접근되었다는 이유만으로 곧바로 New Sublist로 승격되는 것을 막아 대규모 스캔의 Buffer Pool Pollution을 줄입니다.

### 12.2 Flush List

수정된 Dirty Page는 Flush List와 관련된 관리 구조를 통해 Checkpoint 진행에 맞춰 디스크로 기록됩니다.

### 12.3 Free List

새 페이지를 읽어 들일 때 사용할 수 있는 빈 Buffer Pool Frame 목록입니다. Free Frame이 부족하면 LRU Tail에서 교체 가능한 Clean Page를 제거하거나 Dirty Page를 먼저 Flush해야 할 수 있습니다.

---

## 13. Change Buffer

기존 초안에서 빠진 중요한 구조입니다.

Change Buffer는 Buffer Pool에 존재하지 않는 **세컨더리 인덱스 Leaf Page**에 대한 변경을 즉시 랜덤 I/O로 처리하지 않고 버퍼링했다가 나중에 병합하는 기능입니다.[^change-buffer]

지원 대상:

- 일반 세컨더리 인덱스

지원하지 않는 대상:

- 클러스터드 인덱스
- FULLTEXT 인덱스
- SPATIAL 인덱스

데이터 전체가 Buffer Pool에 들어가지 않고 세컨더리 인덱스 변경이 많은 환경에서는 Random I/O 감소에 도움이 될 수 있습니다. 반면 데이터가 대부분 메모리에 있거나 빠른 SSD를 사용하면 효과가 작거나 오버헤드가 될 수 있으므로 대표 워크로드로 벤치마크해야 합니다.[^change-buffer]

---

## 14. Read-Ahead

InnoDB는 순차 접근 패턴을 감지하여 필요할 것으로 예상되는 인접 페이지를 미리 읽을 수 있습니다.

- Linear Read-Ahead
- Random Read-Ahead

Read-Ahead는 Range Scan과 순차 스캔에 도움이 될 수 있지만, 예측이 빗나가면 불필요한 I/O와 Buffer Pool 점유가 발생할 수 있습니다. LRU Old Sublist 정책은 이런 일회성 페이지가 Hot Page를 밀어내는 현상을 완화합니다.

---

## 15. Page Compression

InnoDB에는 서로 다른 압축 방식이 있습니다.

### 15.1 Table Compression: `ROW_FORMAT=COMPRESSED`

```sql
CREATE TABLE compressed_orders (
    id BIGINT PRIMARY KEY,
    payload TEXT
) ENGINE=InnoDB
  ROW_FORMAT=COMPRESSED
  KEY_BLOCK_SIZE=8;
```

- InnoDB의 압축 행 형식을 사용
- 압축 페이지와 압축 해제 페이지 관리로 CPU와 메모리 비용이 발생할 수 있음
- file-per-table 또는 적절히 구성된 General Tablespace에서 사용
- 32 KiB와 64 KiB `innodb_page_size`에서는 지원되지 않음

중요하게도, MySQL 8.4 공식 문서에는 `ROW_FORMAT=COMPRESSED`가 지원되는 행 형식으로 남아 있습니다. 따라서 **“MySQL 8.0부터 Deprecated”라고 단정하면 잘못된 설명**입니다.[^row-format]

### 15.2 Page Compression: Transparent Page Compression

```sql
CREATE TABLE orders (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    payload TEXT
) ENGINE=InnoDB
  COMPRESSION='zlib';
```

- Buffer Pool에서는 일반 페이지 형식으로 사용
- 디스크에 페이지를 쓸 때 압축
- 파일 시스템의 Hole Punching 및 Sparse File 지원이 필요
- `ZLIB` 또는 `LZ4` 사용 가능
- file-per-table tablespace에서 사용할 수 있음

압축이 실제 저장 공간을 줄이는지는 파일 시스템 블록 크기와 데이터 압축률에 따라 달라집니다. 압축 결과가 충분히 작지 않으면 공간 절감이 없을 수 있습니다.[^page-compression]

어느 압축 방식이 무조건 “권장”이라고 단정하기보다 CPU 비용, Buffer Pool 크기, 스토리지 비용, 파일 시스템 지원을 바탕으로 선택해야 합니다.

---

## 16. Adaptive Hash Index

Adaptive Hash Index(AHI)는 자주 접근하는 B-tree 검색 패턴을 관찰하여 Buffer Pool의 인덱스 페이지를 대상으로 해시 기반 경로를 자동 생성합니다.

```text
WHERE id = 100
   ├─ AHI Hit  → 대상 인덱스 페이지/레코드 접근 경로 단축
   └─ AHI Miss → 일반 B+ Tree 탐색
```

AHI를 단순히 “B+ Tree의 `O(log N)`을 무조건 `O(1)`로 바꾼다”라고 표현하는 것은 지나친 단순화입니다.

- Buffer Pool에 존재하는 페이지를 대상으로 동작
- 특정 검색 패턴에서만 생성 및 적중
- 해시 구조 유지 비용이 있음
- 동시성이 높은 일부 워크로드에서 경합이 발생할 수 있음

MySQL 공식 문서는 AHI를 켠 경우와 끈 경우를 실제 워크로드로 벤치마크할 것을 권장합니다.[^ahi-benchmark]

```sql
SET GLOBAL innodb_adaptive_hash_index = OFF;
```

“Modern OLTP는 대부분 꺼야 한다”가 아니라, **AHI 경합과 적중 효과를 측정한 뒤 결정해야 한다**가 더 정확한 운영 원칙입니다.

---

## 17. 모니터링 예제

### 17.1 현재 페이지 크기

```sql
SHOW VARIABLES LIKE 'innodb_page_size';
```

### 17.2 Buffer Pool Read 상태

```sql
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_read%';
```

근사적인 Buffer Pool Hit Ratio:

```text
1 - Innodb_buffer_pool_reads
    / Innodb_buffer_pool_read_requests
```

주의:

- 서버 시작 이후 누적 값이라 관찰 구간에 따라 왜곡될 수 있음
- 높은 Hit Ratio 하나만으로 성능이 좋다고 결론 내릴 수 없음
- 실제 물리 I/O 지연, 쿼리 Latency, Working Set 변화와 함께 봐야 함

### 17.3 Dirty Page

```sql
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_pages_dirty';
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_pages_total';
```

### 17.4 InnoDB Metrics

```sql
SELECT NAME, COUNT, STATUS, COMMENT
FROM INFORMATION_SCHEMA.INNODB_METRICS
WHERE NAME LIKE '%split%'
   OR NAME LIKE '%merge%'
   OR NAME LIKE '%buffer%';
```

Metric 이름과 제공 여부는 MySQL 버전에 따라 달라질 수 있으므로 먼저 실제 목록을 확인해야 합니다.

### 17.5 InnoDB 전체 상태

```sql
SHOW ENGINE INNODB STATUS\G
```

다음 정보를 종합적으로 확인할 수 있습니다.

- Buffer Pool
- I/O
- Log
- Transactions
- Lock Wait 및 Deadlock
- Change Buffer
- AHI

### 17.6 테이블 및 인덱스 크기

```sql
SELECT
    TABLE_SCHEMA,
    TABLE_NAME,
    DATA_LENGTH,
    INDEX_LENGTH,
    DATA_FREE
FROM INFORMATION_SCHEMA.TABLES
WHERE ENGINE = 'InnoDB'
ORDER BY DATA_LENGTH + INDEX_LENGTH DESC;
```

`DATA_FREE`를 곧바로 “낭비된 공간”으로 단정해서는 안 됩니다. Tablespace 유형과 재사용 가능한 여유 공간을 고려해야 합니다.

---

## 18. 설계 및 운영 가이드

### 기본 키

- 짧고 안정적인 기본 키를 선호
- 기본 키 컬럼은 모든 세컨더리 인덱스 레코드에 포함됨
- 단조 증가 키는 무작위 Split과 캐시 분산을 줄이는 데 유리할 수 있음
- 하지만 극단적인 쓰기 집중에서는 오른쪽 끝 Leaf Page에 동시 삽입이 몰리는 Hot Spot도 고려

### UUID

UUID가 항상 나쁜 것은 아닙니다.

- UUIDv4: 인덱스 순서가 무작위라 페이지 지역성에 불리
- 시간 순서형 UUID/ULID: UUIDv4보다 삽입 지역성을 개선할 수 있음
- 문자열 UUID보다 `BINARY(16)`이 저장 공간과 비교 비용 면에서 유리할 수 있음

### 긴 컬럼

- 큰 `TEXT`/`BLOB`는 Overflow Page 접근 비용을 유발할 수 있음
- 자주 조회하지 않는 큰 컬럼은 수직 분할 고려
- `SELECT *`를 피하고 필요한 컬럼만 조회

### 압축

- 압축률만 보지 말고 CPU 사용량과 P95/P99 Latency를 함께 측정
- Transparent Page Compression 사용 전 파일 시스템 Hole Punch 지원 확인
- 백업, 복제, 스냅샷 도구가 Sparse File을 올바르게 처리하는지 확인

### 튜닝 원칙

- 기본값을 추측으로 변경하지 않음
- 단일 지표가 아니라 쿼리 지연, IOPS, Throughput, CPU, Buffer Pool, Redo 생성량을 함께 측정
- 운영 데이터와 유사한 분포 및 동시성으로 벤치마크

---

## 19. 최종 요약

1. InnoDB Page는 기본 16 KiB이며 데이터와 인덱스를 관리하는 핵심 블록이다.
2. 페이지 변경과 트랜잭션 커밋은 Redo Log, Dirty Page, 비동기 Flush를 통해 분리된다.
3. INDEX Page는 Header, System Record, User Record, Free Space, Directory, Trailer로 구성된다.
4. 클러스터드 인덱스 Leaf에는 행 데이터가, 세컨더리 인덱스 Leaf에는 세컨더리 키와 기본 키가 저장된다.
5. 긴 가변 길이 컬럼은 Overflow Page에 저장될 수 있다.
6. 순차 기본 키는 페이지 지역성과 Split 측면에서 유리하지만 Hot Spot 가능성도 있다.
7. Torn Page 보호는 Checksum뿐 아니라 Doublewrite Buffer까지 함께 이해해야 한다.
8. Buffer Pool에는 LRU, Flush, Free 관리 구조가 있으며 Midpoint Insertion으로 대규모 스캔 오염을 완화한다.
9. Change Buffer는 Buffer Pool에 없는 세컨더리 인덱스 페이지의 변경 Random I/O를 줄인다.
10. 압축, 페이지 크기, AHI 설정은 무조건적인 권장값보다 실제 벤치마크가 우선이다.

---

## 출처

[^page-size]: MySQL 8.4 Reference Manual, *File Space Management* — https://dev.mysql.com/doc/refman/8.4/en/innodb-file-space.html
[^file-space]: MySQL 8.4 Reference Manual, *File Space Management* — https://dev.mysql.com/doc/refman/8.4/en/innodb-file-space.html
[^clustered]: MySQL 8.4 Reference Manual, *Clustered and Secondary Indexes* — https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html
[^row-format]: MySQL 8.4 Reference Manual, *InnoDB Row Formats* — https://dev.mysql.com/doc/refman/8.4/en/innodb-row-format.html
[^limits]: MySQL 8.4 Reference Manual, *InnoDB Limits* — https://dev.mysql.com/doc/refman/8.4/en/innodb-limits.html
[^general-tablespace]: MySQL 8.4 Reference Manual, *General Tablespaces* — https://dev.mysql.com/doc/refman/8.4/en/general-tablespaces.html
[^defrag]: MySQL 8.4 Reference Manual, *Defragmenting a Table* — https://dev.mysql.com/doc/refman/8.4/en/innodb-file-defragmenting.html
[^doublewrite]: MySQL 8.4 Reference Manual, *InnoDB Disk I/O: Doublewrite Buffer* — https://dev.mysql.com/doc/refman/8.4/en/innodb-disk-io.html
[^midpoint]: MySQL 8.4 Reference Manual, *Making the Buffer Pool Scan Resistant* — https://dev.mysql.com/doc/refman/8.4/en/innodb-performance-midpoint_insertion.html
[^change-buffer]: MySQL 8.4 Reference Manual, *InnoDB Change Buffer FAQ* — https://dev.mysql.com/doc/refman/8.4/en/faqs-innodb-change-buffer.html
[^page-compression]: MySQL 8.0 Reference Manual, *InnoDB Page Compression* — https://dev.mysql.com/doc/refman/8.0/en/innodb-page-compression.html
[^ahi-benchmark]: MySQL 8.4 Reference Manual, *Measuring Performance (Benchmarking)* — https://dev.mysql.com/doc/refman/8.4/en/optimize-benchmarking.html

### 내부 페이지 구조 추가 참고 자료

MySQL 공식 Reference Manual은 페이지 내부의 모든 바이트 오프셋을 한 문서에서 상세히 설명하지 않습니다. File Header, Page Header, Infimum/Supremum, Page Directory의 저수준 구조를 더 깊게 확인하려면 다음 자료도 참고할 수 있습니다.

- Jeremy Cole, *The physical structure of InnoDB index pages* — https://blog.jcole.us/2013/01/07/the-physical-structure-of-innodb-index-pages/
- MySQL Server Source Code — https://github.com/mysql/mysql-server

저수준 바이트 구조는 MySQL 버전과 레코드 형식에 따라 세부 구현이 달라질 수 있으므로, 운영 버전의 소스 코드 및 페이지 분석 도구 결과와 함께 확인하는 것이 가장 정확합니다.

이 문서는 chatgpt의 도움으로 작성되었습니다.