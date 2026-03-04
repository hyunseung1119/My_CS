# 인덱스 (Index)

> **한 줄 정의**: 인덱스는 데이터베이스에서 특정 열의 값을 기반으로 만든 별도의 자료구조로,
> 책의 색인처럼 전체 테이블을 스캔하지 않고 원하는 데이터를 빠르게 찾을 수 있게 해준다.

---

## 핵심 개념 (Core Concepts)

### 인덱스가 없을 때 vs 있을 때

```
[인덱스 없음 - Full Table Scan]
USERS 테이블에서 email = 'hong@example.com' 찾기

+----+--------+-------------------+-----+
|  1 | 홍길동  | hong@example.com  |  30 |  <- 확인 (일치!)
+----+--------+-------------------+-----+
|  2 | 이순신  | lee@example.com   |  45 |  <- 확인
+----+--------+-------------------+-----+
|  3 | 강감찬  | kang@example.com  |  38 |  <- 확인
+----+--------+-------------------+-----+
  ... (1,000,000 행 모두 확인) ...

시간복잡도: O(n) - 모든 행을 다 읽어야 함

[인덱스 있음 - Index Scan]
email 컬럼에 B-Tree 인덱스 생성 시:

B-Tree 인덱스 구조:
             [m@...]
            /       \
     [h@...]         [p@...]
     /     \         /     \
[h@e..]  [k@e..] [l@e..] [z@e..]
  [1]      [3]    [2]      ...

'hong@...' 검색:
  Root -> h@ -> hong@ -> 바로 위치 확인!

시간복잡도: O(log n) - 트리 높이만큼만 탐색
```

---

### B-Tree 인덱스 (B-Tree Index)

#### B-Tree 구조

```
B-Tree (Balanced Tree): 모든 리프 노드가 같은 깊이에 위치

예시: id 컬럼에 B-Tree 인덱스 (테이블 데이터: 1~9)

            [4, 7]                    <- Root Node (루트)
           /   |   \
      [1,2,3] [5,6] [8,9]            <- Internal Node (내부)
        /|\    / \    / \
       1  2  3  5  6  8  9           <- Leaf Node (리프)

실제 B+Tree (MySQL InnoDB 사용):

            [4,  7]
           /   |   \
         [1-3][5-6][7-9]             <- 리프 노드는 실제 데이터 포함
          |         |
         (1)(2)(3) <-> (4)(5)(6) <-> (7)(8)(9)
                    ^
              리프 노드끼리 연결 리스트로 연결
              -> 범위 검색(BETWEEN, >, <)에 유리!
```

#### B+Tree 내부 구조 (실제 MySQL InnoDB)

```
각 노드는 Page(페이지) 단위로 저장 (기본 16KB):

+------------------------------------------+
|              Root Page                    |
|  [key=100, ptr1] [key=200, ptr2] [ptr3]  |
+------------------------------------------+
        |              |              |
        v              v              v
+-------------+ +-------------+ +-------------+
| Leaf Page 1 | | Leaf Page 2 | | Leaf Page 3 |
| id=1, row1  | | id=101,row2 | | id=201,row3 |
| id=50, row4 | | id=150,row5 | | id=300,row6 |
| next_ptr -> | | next_ptr -> | | next_ptr -> |
+-------------+ +-------------+ +-------------+

클러스터드 인덱스 (Clustered Index):
  - PK를 기준으로 실제 데이터가 정렬되어 저장
  - 리프 노드 = 실제 행 데이터
  - 테이블당 1개만 존재
  - InnoDB는 PK가 없으면 내부적으로 rowid 생성

세컨더리 인덱스 (Secondary Index):
  - 리프 노드 = 인덱스 키 + PK 값 (실제 데이터 대신)
  - 조회 시 클러스터드 인덱스로 2차 검색 필요
  (이를 "인덱스 디버(Index Diver)" 또는 "더블 룩업(Double Lookup)"이라 함)

+----------------------------+
| Secondary Index (email)    |
| "hong@..." -> PK=1        |  -> 클러스터드 인덱스에서 PK=1 찾기
| "kang@..." -> PK=3        |  -> 클러스터드 인덱스에서 PK=3 찾기
| "lee@..."  -> PK=2        |
+----------------------------+
```

---

### Hash 인덱스 (Hash Index)

```
Hash 함수를 이용해 키를 해시 버킷(Bucket)에 매핑

key = 'hong@example.com'
hash('hong@...') = 42  -> 버킷 42에서 데이터 찾기

  키           해시값   버킷     데이터
  hong@... -> hash() -> [42] -> Row 데이터
  lee@...  -> hash() -> [17] -> Row 데이터
  kang@... -> hash() -> [42] -> Row 데이터 (충돌 처리)
                                 ^
                            체이닝(Chaining)으로 처리

장점:          단점:
O(1) 조회      범위 검색 불가 (>, <, BETWEEN)
등치 비교에    정렬 불가
  최적         해시 충돌 발생 가능
               메모리에서만 효과적

사용처: MySQL MEMORY 스토리지 엔진
        Redis의 내부 자료구조
        PostgreSQL의 해시 조인

B-Tree vs Hash:
+------------------+--------+-------+
| 연산              | B-Tree | Hash  |
+------------------+--------+-------+
| 등치 (=)          | O(logN)| O(1)  |
| 범위 (<, >, BETWEEN)| O(logN)| X     |
| 정렬 (ORDER BY)   | O(logN)| X     |
| 부분 일치 (LIKE)  | 가능   | X     |
+------------------+--------+-------+
```

---

### 복합 인덱스 (Composite Index)

```
두 개 이상의 컬럼으로 구성된 인덱스

CREATE INDEX idx_user_status ON orders (user_id, status, created_at);

인덱스 키 구성: (user_id, status, created_at)

데이터 정렬 방식:
user_id=1, status='paid',    created_at='2024-01-01'
user_id=1, status='paid',    created_at='2024-01-15'
user_id=1, status='pending', created_at='2024-01-20'
user_id=2, status='paid',    created_at='2024-02-01'
user_id=2, status='shipped', created_at='2024-02-10'

왼쪽 접두사 규칙 (Leftmost Prefix Rule):
인덱스 (A, B, C)가 있을 때 사용 가능한 조건:
  O  WHERE A = ?
  O  WHERE A = ? AND B = ?
  O  WHERE A = ? AND B = ? AND C = ?
  O  WHERE A = ? AND B BETWEEN ? AND ?
  X  WHERE B = ?              (A를 건너뜀)
  X  WHERE C = ?              (A, B를 건너뜀)
  X  WHERE A = ? AND C = ?    (B를 건너뜀 -> A만 사용)

예시로 확인:
  -- 인덱스 사용 O
  SELECT * FROM orders WHERE user_id = 1;
  SELECT * FROM orders WHERE user_id = 1 AND status = 'paid';
  SELECT * FROM orders WHERE user_id = 1 AND status = 'paid' AND created_at > '2024-01-01';

  -- 인덱스 부분 사용 (user_id만)
  SELECT * FROM orders WHERE user_id = 1 AND created_at > '2024-01-01';
  -- status를 건너뛰었으므로 created_at 조건은 인덱스 미사용

  -- 인덱스 사용 X
  SELECT * FROM orders WHERE status = 'paid';
```

---

### 커버링 인덱스 (Covering Index)

```
쿼리에 필요한 모든 컬럼이 인덱스에 포함되어
실제 테이블(클러스터드 인덱스)을 조회하지 않아도 되는 인덱스

[일반 인덱스 조회 흐름]
SELECT name FROM users WHERE email = 'hong@...';

  Secondary Index (email)
  +-----------------------+
  | email='hong@...'      |
  | PK = 1                |  -> PK로 클러스터드 인덱스 재조회
  +-----------------------+        |
                                   v
  Clustered Index (PK)            Row 데이터에서 name 추출
  +----------------------------------+
  | PK=1, name='홍길동', email='hong@'|
  +----------------------------------+

  총 2번의 인덱스 탐색 (Double Lookup)

[커버링 인덱스 조회 흐름]
CREATE INDEX idx_email_name ON users (email, name);  -- name도 포함!

SELECT name FROM users WHERE email = 'hong@...';

  Secondary Index (email, name)
  +---------------------------------+
  | email='hong@...', name='홍길동' |  -> 인덱스에 name이 있음!
  +---------------------------------+
       ^
  테이블 재조회 불필요! 인덱스에서 바로 name 반환

  총 1번의 인덱스 탐색만 필요

EXPLAIN 출력에서 확인:
  Extra: Using index  <- 커버링 인덱스 사용 중
```

---

### 인덱스를 타지 않는 경우

```
인덱스가 있어도 옵티마이저가 무시하는 경우:

1. 함수/연산 적용 시
   -- X (인덱스 사용 불가)
   SELECT * FROM users WHERE YEAR(created_at) = 2024;
   SELECT * FROM users WHERE id + 1 = 5;
   SELECT * FROM users WHERE UPPER(name) = 'HONG';

   -- O (인덱스 사용 가능)
   SELECT * FROM users WHERE created_at BETWEEN '2024-01-01' AND '2024-12-31';
   SELECT * FROM users WHERE id = 4;
   SELECT * FROM users WHERE name = 'hong';  -- 대소문자 구분 없는 collation

2. 묵시적 형변환 (Implicit Type Conversion)
   -- phone이 VARCHAR(20)인데 숫자로 검색
   SELECT * FROM users WHERE phone = 01012345678;  -- X (형변환으로 인덱스 무효)
   SELECT * FROM users WHERE phone = '01012345678'; -- O

3. LIKE에서 앞 와일드카드
   SELECT * FROM users WHERE name LIKE '%길동';  -- X (앞이 %이면 B-Tree 탐색 불가)
   SELECT * FROM users WHERE name LIKE '홍%';   -- O (앞이 고정값이면 가능)

4. OR 조건 (인덱스가 각각 있어도)
   SELECT * FROM users WHERE id = 1 OR email = 'hong@...';
   -- id 인덱스와 email 인덱스를 각각 사용 후 UNION 방식으로 처리
   -- 경우에 따라 Full Scan이 더 빠를 수 있음

5. NULL 비교
   SELECT * FROM users WHERE deleted_at IS NULL;
   -- NULL은 인덱스에 저장됨 (MySQL), 하지만 선택도가 낮으면 미사용

6. 부정 조건 (NOT, !=, <>)
   SELECT * FROM users WHERE status != 'active';
   -- 전체의 대부분을 읽어야 하므로 Full Scan이 유리할 수 있음

7. 선택도 (Selectivity)가 낮은 경우
   -- gender 컬럼 (M/F만 존재): 인덱스가 있어도 무시
   -- 50%의 데이터를 가져오는 것은 Full Scan이 더 효율적
   SELECT * FROM users WHERE gender = 'M';
```

---

### EXPLAIN으로 실행계획 분석 (Query Execution Plan)

```sql
-- 실행계획 확인 명령
EXPLAIN SELECT * FROM orders WHERE user_id = 1 AND status = 'paid';

-- 출력 예시:
+----+-------------+--------+-------+---------------+---------+------+------+----------+
| id | select_type | table  | type  | possible_keys | key     | rows | filt | Extra    |
+----+-------------+--------+-------+---------------+---------+------+------+----------+
|  1 | SIMPLE      | orders | ref   | idx_user_stat | idx_... |   5  |  20  | Using... |
+----+-------------+--------+-------+---------------+---------+------+------+----------+

주요 컬럼 해석:
```

```
type 컬럼 (접근 방식, 중요!):
+------------------+----------------------------------------------------+
| type 값           | 의미                                               |
+------------------+----------------------------------------------------+
| system           | 테이블에 행이 1개 (상수)                             |
| const            | PK나 UNIQUE로 1개 행 조회 (최상)                     |
| eq_ref           | JOIN에서 PK/UNIQUE로 조회                            |
| ref              | 인덱스로 여러 행 조회 (등치 조건)                     |
| range            | 인덱스 범위 스캔 (BETWEEN, >, < 등)                  |
| index            | 인덱스 풀 스캔 (테이블 풀 스캔보다는 빠름)              |
| ALL              | 테이블 풀 스캔 (최악, 개선 필요)                       |
+------------------+----------------------------------------------------+

성능 순서: system > const > eq_ref > ref > range > index > ALL

Extra 컬럼:
+----------------------+-----------------------------------------------+
| Extra 값              | 의미                                          |
+----------------------+-----------------------------------------------+
| Using index          | 커버링 인덱스 사용 (좋음)                        |
| Using where          | 인덱스 후 추가 필터링 (보통)                     |
| Using filesort       | 정렬 시 추가 정렬 연산 필요 (개선 고려)           |
| Using temporary      | 임시 테이블 사용 (GROUP BY 등, 개선 필요)        |
| Using index condition| ICP (Index Condition Pushdown) 사용            |
+----------------------+-----------------------------------------------+
```

---

## 실전 예시 (Practical Examples)

### 인덱스 생성과 관리

```sql
-- 단일 컬럼 인덱스
CREATE INDEX idx_users_email ON users (email);

-- 복합 인덱스 (순서 중요!)
CREATE INDEX idx_orders_user_status ON orders (user_id, status);

-- 유니크 인덱스
CREATE UNIQUE INDEX idx_users_email_uniq ON users (email);

-- 인덱스 삭제
DROP INDEX idx_users_email ON users;

-- 인덱스 목록 확인
SHOW INDEX FROM orders;

-- 인덱스 재구축 (단편화 해소)
OPTIMIZE TABLE orders;  -- MySQL
REINDEX TABLE orders;   -- PostgreSQL
```

### 실행계획 분석 실습

```sql
-- 1. Full Table Scan 확인
EXPLAIN SELECT * FROM users WHERE name = '홍길동';
-- type: ALL -> name 컬럼에 인덱스 없음

-- 2. 인덱스 생성 후 비교
CREATE INDEX idx_users_name ON users (name);
EXPLAIN SELECT * FROM users WHERE name = '홍길동';
-- type: ref -> 인덱스 사용!

-- 3. 커버링 인덱스 확인
EXPLAIN SELECT id, email FROM users WHERE email = 'hong@example.com';
-- Extra: Using index (커버링 인덱스)

-- 4. 인덱스를 타지 않는 경우 확인
EXPLAIN SELECT * FROM users WHERE YEAR(created_at) = 2024;
-- type: ALL -> 함수 적용으로 인덱스 미사용

-- 개선:
EXPLAIN SELECT * FROM users
WHERE created_at BETWEEN '2024-01-01' AND '2024-12-31 23:59:59';
-- type: range -> 범위 인덱스 사용

-- 5. 복합 인덱스 leftmost prefix 확인
CREATE INDEX idx_orders_composite ON orders (user_id, status, created_at);

EXPLAIN SELECT * FROM orders WHERE user_id = 1;
-- key_len 확인: user_id 크기만큼 (status, created_at 미사용)

EXPLAIN SELECT * FROM orders WHERE user_id = 1 AND status = 'paid';
-- key_len: user_id + status 크기 (created_at 미사용)

EXPLAIN SELECT * FROM orders WHERE status = 'paid';
-- type: ALL (user_id를 건너뜀 -> 인덱스 사용 불가)
```

### 인덱스 최적화 전략

```sql
-- 선택도 높은 컬럼에 인덱스 (카디널리티가 높을수록 유리)
-- 좋음: email (고유값 많음), created_at (날짜값 다양)
-- 나쁨: gender (M/F만), boolean 컬럼

-- 카디널리티 확인
SELECT COUNT(DISTINCT column_name) / COUNT(*) AS selectivity
FROM table_name;
-- 1에 가까울수록 선택도 높음 -> 인덱스 효과적

-- 인덱스 힌트 (옵티마이저가 잘못된 인덱스를 선택할 때)
SELECT * FROM orders USE INDEX (idx_orders_user_status)
WHERE user_id = 1;

SELECT * FROM orders FORCE INDEX (idx_orders_user_status)
WHERE user_id = 1;

SELECT * FROM orders IGNORE INDEX (idx_orders_created)
WHERE user_id = 1;
```

---

## 면접 포인트 (Interview Points)

### Q1. B-Tree 인덱스의 동작 원리를 설명하라

```
"B+Tree 구조로 구현되며, 루트 -> 내부 노드 -> 리프 노드 순서로
O(log n) 시간복잡도로 데이터를 탐색합니다.

리프 노드끼리 연결 리스트로 연결되어 있어 범위 검색이 효율적입니다.

InnoDB의 클러스터드 인덱스는 리프 노드에 실제 행 데이터를 저장하고,
세컨더리 인덱스는 리프 노드에 PK 값을 저장하여 추가 조회가 필요합니다."
```

### Q2. 인덱스가 많으면 무조건 좋은가?

```
아니다. 인덱스의 단점:
1. 쓰기 성능 저하: INSERT/UPDATE/DELETE 시마다 인덱스도 업데이트
2. 저장 공간 증가: 인덱스 자체가 디스크 공간 차지
3. 옵티마이저 혼란: 인덱스가 너무 많으면 실행계획 선택이 어려워짐

적정 인덱스 전략:
- WHERE, JOIN ON, ORDER BY 절에 자주 쓰이는 컬럼
- 선택도(Selectivity)가 높은 컬럼
- 쓰기보다 읽기가 훨씬 많은 컬럼
```

### Q3. 클러스터드 인덱스와 세컨더리 인덱스의 차이는?

```
클러스터드 인덱스 (Clustered Index):
- 테이블당 1개
- PK 기준으로 실제 데이터가 물리적으로 정렬 저장
- 리프 노드 = 행 데이터 자체

세컨더리 인덱스 (Non-Clustered Index):
- 여러 개 생성 가능
- 리프 노드에 인덱스 키 + PK 저장
- 조회 시 클러스터드 인덱스로 2차 조회 필요 (Double Lookup)
- 커버링 인덱스로 Double Lookup 방지 가능
```

### Q4. 인덱스를 타지 않는 경우 3가지를 말하라

```
1. 컬럼에 함수/연산 적용: WHERE YEAR(created_at) = 2024
2. 묵시적 형변환: VARCHAR 컬럼에 숫자로 비교
3. LIKE 앞 와일드카드: WHERE name LIKE '%길동'
4. 낮은 선택도: gender = 'M' (전체의 50%)
5. 인덱스 컬럼의 부정 조건: WHERE status != 'active'
```

---

## 더 공부할 개념 (Further Study)

- **InnoDB Buffer Pool**: 자주 사용하는 페이지를 메모리에 캐시하는 구조
- **인덱스 단편화 (Index Fragmentation)**: 시간이 지나면서 B-Tree가 불균형해지는 문제
- **부분 인덱스 (Partial Index)**: PostgreSQL에서 특정 조건의 행에만 인덱스 생성
- **함수 기반 인덱스 (Function-based Index)**: `CREATE INDEX ON users (LOWER(email))`
