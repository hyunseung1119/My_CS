# 데이터베이스 면접 질문 TOP 15

---

## Q1. 정규화(Normalization)란? 1NF~3NF를 설명하세요.

### 핵심 답변 (30초)

정규화는 데이터 중복을 줄이고 무결성을 높이는 테이블 분해 과정입니다. 1NF는 원자값, 2NF는 부분 함수 종속 제거, 3NF는 이행적 함수 종속 제거입니다.

### 상세 설명 (2분)

**제1정규형 (1NF)**: 원자값 (Atomic Value)

```
[위반 예시]
학생ID | 이름  | 수강과목
1      | 홍길동 | 수학, 영어, 물리

[1NF 적용]
학생ID | 이름   | 수강과목
1      | 홍길동 | 수학
1      | 홍길동 | 영어
1      | 홍길동 | 물리

규칙: 각 열은 원자값(단일값)만 가져야 함
     반복 그룹 금지
```

**제2정규형 (2NF)**: 부분 함수 종속 제거

```
[위반 예시] - 복합 기본키 (학생ID, 과목ID)
학생ID | 과목ID | 성적 | 학생이름 | 과목이름
1      | A      | 90   | 홍길동   | 수학
1      | B      | 85   | 홍길동   | 영어

문제: 학생이름은 학생ID에만 종속 (부분 종속!)
     과목이름은 과목ID에만 종속 (부분 종속!)

[2NF 적용 - 테이블 분리]
수강 테이블:                 학생 테이블:
학생ID | 과목ID | 성적        학생ID | 학생이름
1      | A      | 90          1      | 홍길동
1      | B      | 85

과목 테이블:
과목ID | 과목이름
A      | 수학
```

**제3정규형 (3NF)**: 이행적 함수 종속 제거

```
[위반 예시]
학생ID -> 우편번호 -> 지역명  (이행적 종속)

학생ID | 이름   | 우편번호 | 지역명
1      | 홍길동 | 06234    | 서울
2      | 이순신 | 06234    | 서울
3      | 강감찬 | 41234    | 대구

문제: 지역명이 학생ID에 간접 종속 (우편번호 통해)

[3NF 적용]
학생 테이블:            우편번호 테이블:
학생ID | 이름 | 우편번호  우편번호 | 지역명
1      | 홍길동 | 06234    06234    | 서울
                          41234    | 대구
```

**BCNF (Boyce-Codd Normal Form)**: 결정자가 반드시 후보키

### 꼬리질문 대비

**Q: 정규화를 과도하게 하면 어떤 문제가 있나요?**

테이블이 너무 많이 분리되어 JOIN이 많아지고 쿼리가 복잡해져 성능 저하. 이를 해결하기 위해 의도적으로 반정규화(Denormalization)를 적용하기도 함. OLAP(분석) 시스템에서는 성능을 위해 반정규화가 일반적.

---

## Q2. 인덱스(Index)의 구조와 장단점은?

### 핵심 답변 (30초)

인덱스는 검색 속도를 높이는 B+Tree 구조입니다. 검색은 O(log n)으로 빨라지지만, 삽입/수정/삭제 시 인덱스도 업데이트해야 하는 오버헤드와 추가 저장공간이 단점입니다.

### 상세 설명 (2분)

**B+Tree 구조**:

```
[B+Tree 인덱스 구조]

루트 노드:      [10 | 20 | 30]
               / |   |   | \
내부 노드:   [5|8] [12|15] [22|25] [35|40]
             / \    / \    /  \    /  \
리프 노드: [데이터 포인터들...] -> [데이터 포인터들...] -> ...
           (연결 리스트로 연결 - 범위 검색 효율적!)

특징:
- 루트~리프 경로 길이 동일 (균형 트리)
- 리프 노드에만 실제 데이터 포인터
- 리프 노드는 순서대로 연결 (범위 검색 O(log n + k))
- 인덱스 검색: O(log n)
```

**인덱스 종류**:

```
+------------------+------------------------------------------+
| 유형             | 설명                                     |
+------------------+------------------------------------------+
| 클러스터드 인덱스 | 데이터를 인덱스 순서로 물리적 정렬       |
| (Clustered)      | 테이블당 1개만 가능 (PK 기본 적용)       |
+------------------+------------------------------------------+
| 비클러스터드     | 인덱스와 데이터 별도 저장                |
| (Non-Clustered)  | 인덱스 -> 데이터 포인터 -> 데이터 접근  |
|                  | 여러 개 생성 가능                        |
+------------------+------------------------------------------+
| 복합 인덱스      | 여러 컬럼을 조합한 인덱스                |
| (Composite)      | 선두 컬럼부터 매칭                       |
+------------------+------------------------------------------+
| 커버링 인덱스    | 쿼리에 필요한 모든 컬럼이 인덱스에 포함  |
| (Covering)       | 테이블 접근 없이 인덱스만으로 답변 가능  |
+------------------+------------------------------------------+
```

**인덱스 효율적 사용**:

```sql
-- 복합 인덱스 (name, age, email)
-- 선두 컬럼부터 사용해야 인덱스 활용

-- 사용됨 (name이 선두)
SELECT * FROM users WHERE name = '홍길동';
SELECT * FROM users WHERE name = '홍길동' AND age = 25;

-- 사용 안 됨 (name 건너뜀)
SELECT * FROM users WHERE age = 25;
SELECT * FROM users WHERE email = 'test@test.com';

-- 인덱스 무력화 (함수/연산 사용)
SELECT * FROM users WHERE UPPER(name) = 'HONG';  -- 인덱스 무효
SELECT * FROM users WHERE age + 1 = 26;           -- 인덱스 무효
SELECT * FROM users WHERE name LIKE '%길%';        -- 인덱스 무효
SELECT * FROM users WHERE name LIKE '홍%';         -- 인덱스 활용!
```

### 꼬리질문 대비

**Q: 인덱스를 많이 만들면 안 좋은 이유는?**

쓰기 작업(INSERT/UPDATE/DELETE) 시 인덱스도 업데이트해야 해 성능 저하. 인덱스 저장 공간 추가. 쿼리 최적화기가 잘못된 인덱스 선택할 수도 있음.

---

## Q3. 트랜잭션(Transaction)과 ACID 속성을 설명하세요.

### 핵심 답변 (30초)

트랜잭션은 DB 작업의 논리적 단위로 ACID를 보장합니다. 원자성(전부 또는 전무), 일관성(제약 조건 유지), 격리성(동시 실행 독립), 지속성(커밋 후 영구 저장).

### 상세 설명 (2분)

```
ACID 속성 상세
+------------------+------------------------------------------+
| 속성             | 설명 + 예시                              |
+------------------+------------------------------------------+
| 원자성           | 계좌 이체: A에서 출금 + B에 입금         |
| (Atomicity)      | 두 작업이 같이 성공하거나 같이 실패      |
|                  | 반만 성공하면 안 됨                      |
+------------------+------------------------------------------+
| 일관성           | 이체 전후 총액은 동일                    |
| (Consistency)    | DB 제약 조건(PK, FK, CHECK) 유지         |
|                  | 트랜잭션 전후 데이터 무결성 보장         |
+------------------+------------------------------------------+
| 격리성           | 트랜잭션 A 실행 중 B는 중간 상태 못 봄  |
| (Isolation)      | 격리 수준에 따라 다름                    |
+------------------+------------------------------------------+
| 지속성           | 커밋된 트랜잭션은 시스템 장애 후에도 유지|
| (Durability)     | WAL (Write-Ahead Logging)으로 보장       |
+------------------+------------------------------------------+
```

**트랜잭션 격리 수준 (Isolation Level)**:

```
격리 수준 (낮음 -> 높음, 성능 좋음 -> 성능 나쁨)
+-------------------------+----------+----------+----------+
| 격리 수준               | Dirty    | Non-Rep  | Phantom  |
|                         | Read     | Read     | Read     |
+-------------------------+----------+----------+----------+
| READ UNCOMMITTED        | 발생     | 발생     | 발생     |
| READ COMMITTED (기본)   | 없음     | 발생     | 발생     |
| REPEATABLE READ (MySQL) | 없음     | 없음     | 발생*    |
| SERIALIZABLE            | 없음     | 없음     | 없음     |
+-------------------------+----------+----------+----------+
*MySQL InnoDB는 MVCC로 Phantom Read도 방지

문제 설명:
Dirty Read:    다른 트랜잭션의 미커밋 데이터 읽기
Non-Rep Read:  같은 쿼리가 다른 결과 반환 (수정됨)
Phantom Read:  같은 쿼리가 다른 행 반환 (추가/삭제됨)
```

```sql
-- 트랜잭션 사용 예시
BEGIN TRANSACTION;

  UPDATE accounts SET balance = balance - 1000 WHERE id = 1;
  UPDATE accounts SET balance = balance + 1000 WHERE id = 2;

  -- 검증
  SELECT SUM(balance) FROM accounts; -- 변동 없어야 함

COMMIT; -- 성공 시 확정
-- 또는
ROLLBACK; -- 실패 시 취소
```

### 꼬리질문 대비

**Q: MVCC(Multi-Version Concurrency Control)란?**

데이터의 여러 버전을 유지하여 읽기와 쓰기가 서로를 블로킹하지 않도록 하는 동시성 제어 방식. PostgreSQL, MySQL InnoDB에서 사용. 트랜잭션 시작 시점의 스냅샷으로 읽기 수행.

---

## Q4. JOIN의 종류를 설명하세요.

### 핵심 답변 (30초)

INNER JOIN은 두 테이블 모두에 매칭되는 행, LEFT JOIN은 왼쪽 테이블 모두 + 오른쪽 매칭 (없으면 NULL), RIGHT JOIN은 반대, FULL OUTER JOIN은 양쪽 모두입니다.

### 상세 설명 (2분)

```
[예시 테이블]
employees:                departments:
id | name  | dept_id     id | dept_name
1  | 홍길동 | 1           1  | 개발팀
2  | 이순신 | 1           2  | 마케팅팀
3  | 강감찬 | NULL (없음)  3  | 디자인팀 (사원 없음)
4  | 유관순 | 2
```

**JOIN 유형별 결과**:

```sql
-- INNER JOIN: 양쪽에 모두 있는 행만
SELECT e.name, d.dept_name
FROM employees e
INNER JOIN departments d ON e.dept_id = d.id;
-- 결과: 홍길동(개발팀), 이순신(개발팀), 유관순(마케팅팀)
-- 강감찬(dept_id 없음) 제외, 디자인팀(사원 없음) 제외

-- LEFT JOIN: 왼쪽(employees) 모두 + 오른쪽 매칭
SELECT e.name, d.dept_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id;
-- 결과: 홍길동(개발팀), 이순신(개발팀), 강감찬(NULL), 유관순(마케팅팀)

-- RIGHT JOIN: 오른쪽(departments) 모두 + 왼쪽 매칭
SELECT e.name, d.dept_name
FROM employees e
RIGHT JOIN departments d ON e.dept_id = d.id;
-- 결과: 홍길동(개발팀), 이순신(개발팀), 유관순(마케팅팀), NULL(디자인팀)

-- FULL OUTER JOIN: 양쪽 모두 (MySQL은 지원 안 함)
-- MySQL에서: LEFT JOIN UNION RIGHT JOIN
```

**다이어그램**:

```
INNER JOIN:   LEFT JOIN:    RIGHT JOIN:   FULL OUTER:
  A ∩ B        A ∪ (A∩B)    B ∪ (A∩B)    A ∪ B

 [A][A∩B][B]  [A][A∩B][ ]  [ ][A∩B][B]  [A][A∩B][B]
     ^^^^          ^^^^^^       ^^^^^^      ^^^^^^^^^^
     결과           결과          결과         결과
```

### 꼬리질문 대비

**Q: CROSS JOIN이란?**

두 테이블의 모든 행의 조합 (카테시안 곱). m행 × n행 = m*n행. 모든 조합이 필요할 때나 실수로 ON 조건을 빠뜨렸을 때 발생.

**Q: JOIN 성능을 높이는 방법은?**

1. JOIN 컬럼에 인덱스 생성
2. 작은 테이블을 구동 테이블로 (EXPLAIN 활용)
3. 불필요한 컬럼 SELECT 피하기
4. 서브쿼리보다 JOIN 선호

---

## Q5. SQL vs NoSQL을 비교하세요.

### 핵심 답변 (30초)

SQL(관계형 DB)는 구조화된 스키마, ACID 보장, 복잡한 쿼리가 강점. NoSQL은 유연한 스키마, 수평 확장, 고성능 단순 쿼리가 강점. 일관성 vs 가용성/성능 트레이드오프가 핵심입니다.

### 상세 설명 (2분)

```
SQL vs NoSQL 비교
+------------------+--------------------+--------------------+
| 기준             | SQL (RDB)          | NoSQL              |
+------------------+--------------------+--------------------+
| 스키마           | 고정 (엄격)        | 유연 (동적)        |
| 확장성           | 수직 확장 주로     | 수평 확장 용이     |
| 일관성           | 강한 일관성 (ACID) | 최종 일관성 주로   |
| 쿼리             | SQL (복잡한 조인)  | 단순 키-값, 문서   |
| 트랜잭션         | 완전 지원          | 제한적 지원        |
| 사용 사례        | 금융, ERP, 전통 앱 | SNS, 실시간, 빅데이터|
+------------------+--------------------+--------------------+
```

**NoSQL 유형**:

```
NoSQL 분류
+------------------+------------------+------------------+
| 유형             | 예시             | 사용 사례        |
+------------------+------------------+------------------+
| Document         | MongoDB          | 콘텐츠, 카탈로그  |
|                  | CouchDB          | 유연한 구조      |
+------------------+------------------+------------------+
| Key-Value        | Redis            | 캐싱, 세션       |
|                  | DynamoDB         | 단순 조회        |
+------------------+------------------+------------------+
| Column-Family    | Cassandra        | 시계열, 로그      |
|                  | HBase            | 대용량 쓰기      |
+------------------+------------------+------------------+
| Graph            | Neo4j            | SNS, 추천        |
|                  | ArangoDB         | 관계 분석        |
+------------------+------------------+------------------+
```

### 꼬리질문 대비

**Q: CAP 정리란?**

분산 시스템에서 일관성(Consistency), 가용성(Availability), 파티션 허용(Partition Tolerance) 중 2가지만 보장 가능.
- CA: 파티션 없음 (단일 노드, 전통 RDB)
- CP: 가용성 희생 (MongoDB, Zookeeper)
- AP: 일관성 희생 (Cassandra, DynamoDB)

---

## Q6. DB 인덱스가 있는데도 쿼리가 느린 이유는?

### 핵심 답변 (30초)

인덱스가 있어도 풀 테이블 스캔이 발생하는 경우들: 함수/연산으로 인덱스 컬럼 변환, LIKE '%검색어%', OR 조건, 전체 데이터의 20% 이상 접근, NOT IN, 타입 불일치 등입니다.

### 상세 설명 (2분)

```sql
-- 인덱스를 못 쓰는 쿼리들

-- 1. 컬럼에 함수 적용
SELECT * FROM users WHERE YEAR(created_at) = 2024;
-- 해결: WHERE created_at BETWEEN '2024-01-01' AND '2024-12-31'

-- 2. LIKE 앞 와일드카드
SELECT * FROM users WHERE name LIKE '%길동';
-- 해결: 전문 검색(Full-text Search) 사용

-- 3. OR 조건 (인덱스 두 개 불가)
SELECT * FROM users WHERE name = '홍' OR email = 'a@b.com';
-- 해결: UNION ALL 사용

-- 4. 묵시적 형변환
SELECT * FROM users WHERE phone = 01012345678; -- phone이 VARCHAR면 인덱스 무효
-- 해결: WHERE phone = '01012345678' (문자열로)

-- 5. NOT 연산
SELECT * FROM users WHERE status != 'active';
-- 해결: 전체에서 active를 빼거나, active가 소수면 IN('inactive', 'banned')

-- 실행 계획 확인
EXPLAIN SELECT * FROM users WHERE name = '홍길동';
-- type: ALL -> 풀 테이블 스캔 (나쁨)
-- type: ref  -> 인덱스 사용 (좋음)
```

---

## Q7. 데드락(Deadlock)이 DB에서 발생하는 이유와 해결은?

### 핵심 답변 (30초)

두 트랜잭션이 서로 상대방이 잠근 행을 기다릴 때 발생합니다. MySQL은 자동으로 탐지하여 하나를 롤백합니다. 예방으로는 일관된 잠금 순서, 트랜잭션 최소화, 적절한 인덱스 사용이 있습니다.

```sql
-- 데드락 시나리오
-- 트랜잭션 A: 계좌 1을 잠그고 계좌 2 잠금 시도
BEGIN;
UPDATE accounts SET balance = balance - 1000 WHERE id = 1; -- 1번 잠금
-- ... 잠시 후
UPDATE accounts SET balance = balance + 1000 WHERE id = 2; -- 2번 잠금 시도 -> 대기!

-- 트랜잭션 B: 계좌 2를 잠그고 계좌 1 잠금 시도
BEGIN;
UPDATE accounts SET balance = balance - 1000 WHERE id = 2; -- 2번 잠금
-- ... 잠시 후
UPDATE accounts SET balance = balance + 1000 WHERE id = 1; -- 1번 잠금 시도 -> 대기!

-- 서로 대기 -> 데드락!

-- 예방: 항상 같은 순서로 잠금 (id 오름차순)
BEGIN;
UPDATE accounts SET balance = balance - 1000 WHERE id = 1; -- 먼저 낮은 id
UPDATE accounts SET balance = balance + 1000 WHERE id = 2; -- 그다음 높은 id
COMMIT;
```

---

## Q8. 파티셔닝(Partitioning)과 샤딩(Sharding)의 차이는?

### 핵심 답변 (30초)

파티셔닝은 하나의 DB 서버 내에서 테이블을 물리적으로 분할하는 수직/수평 분할, 샤딩은 여러 DB 서버에 데이터를 분산하는 수평 확장입니다.

### 상세 설명 (2분)

```
[파티셔닝 - 한 서버 내]

단일 테이블 (users)
  |
  +-> 파티션 1: users_2022 (2022년 데이터)
  +-> 파티션 2: users_2023 (2023년 데이터)
  +-> 파티션 3: users_2024 (2024년 데이터)

범위 파티셔닝, 해시 파티셔닝, 리스트 파티셔닝

[샤딩 - 여러 서버]

샤드 1 (DB Server 1): userId 1~1000000
샤드 2 (DB Server 2): userId 1000001~2000000
샤드 3 (DB Server 3): userId 2000001~3000000

샤드 키: userId
샤드 결정: userId % 3
```

**파티셔닝 방법**:

```
수직 파티셔닝 (컬럼 분리):
원본 테이블: id | name | email | bio(대용량) | profile_image(대용량)
분리 후:
  users: id | name | email  (자주 접근)
  user_details: id | bio | profile_image  (드물게 접근)

수평 파티셔닝 (행 분리):
users_A_to_M: 이름 A~M인 사용자
users_N_to_Z: 이름 N~Z인 사용자
```

**샤딩 문제점**:

```
+------------------+------------------------------------------+
| 문제             | 설명                                     |
+------------------+------------------------------------------+
| 핫스팟           | 특정 샤드에 트래픽 집중                  |
| 리샤딩           | 샤드 추가 시 데이터 재분배 어려움        |
| 조인 불가         | 다른 샤드에 있는 데이터 조인 불가        |
| 분산 트랜잭션    | 샤드 간 트랜잭션 매우 복잡              |
+------------------+------------------------------------------+
```

---

## Q9. 쿼리 최적화 방법을 설명하세요.

### 핵심 답변 (30초)

EXPLAIN으로 실행 계획 분석 후 풀 테이블 스캔을 인덱스 스캔으로 변경, N+1 문제 해결, 불필요한 데이터 SELECT 줄이기, 적절한 인덱스 추가가 핵심입니다.

### 상세 설명 (2분)

```sql
-- 1. EXPLAIN 활용
EXPLAIN SELECT * FROM orders
WHERE user_id = 123 AND status = 'pending';

-- key: NULL -> 인덱스 미사용! (문제)
-- key: idx_user_status -> 인덱스 사용 (좋음)
-- rows: 100000 -> 많이 스캔 (나쁨)
-- rows: 10 -> 적게 스캔 (좋음)

-- 2. SELECT * 대신 필요한 컬럼만
-- 나쁨:
SELECT * FROM users WHERE id = 123;
-- 좋음:
SELECT id, name, email FROM users WHERE id = 123;

-- 3. 서브쿼리 -> JOIN으로 변환
-- 나쁨: 상관 서브쿼리 (매 행마다 실행)
SELECT * FROM users u
WHERE u.id IN (SELECT user_id FROM orders WHERE amount > 1000);

-- 좋음: JOIN
SELECT DISTINCT u.*
FROM users u
INNER JOIN orders o ON u.id = o.user_id
WHERE o.amount > 1000;

-- 4. 페이지네이션 최적화
-- 나쁨: OFFSET이 크면 앞의 모든 행을 읽고 버림
SELECT * FROM posts ORDER BY id LIMIT 10 OFFSET 100000;

-- 좋음: 커서 기반 페이지네이션
SELECT * FROM posts WHERE id > 100010 ORDER BY id LIMIT 10;

-- 5. N+1 문제 해결
-- 나쁨: 사용자마다 주문 조회 (N+1번 쿼리)
SELECT * FROM users; -- 1번
for each user:
  SELECT * FROM orders WHERE user_id = user.id; -- N번

-- 좋음: JOIN으로 한 번에 (또는 IN 절)
SELECT u.*, o.*
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;
```

---

## Q10. 데이터베이스 복제(Replication)란?

### 핵심 답변 (30초)

마스터 DB의 데이터를 하나 이상의 슬레이브 DB에 복제하는 기술입니다. 읽기 부하 분산, 고가용성(HA), 재해 복구가 목적입니다. 일반적으로 쓰기는 마스터, 읽기는 슬레이브로 분산합니다.

```
[Master-Slave 복제]

애플리케이션
  |
  +--쓰기(INSERT/UPDATE/DELETE)--> [Master DB]
  |                                     |
  +--읽기(SELECT)----------------> [Slave DB 1]  <- Replication
                                   [Slave DB 2]  <- Replication
                                   [Slave DB 3]  <- Replication

동기식 복제: 모든 슬레이브 완료 후 응답 (일관성 보장, 느림)
비동기식 복제: 마스터만 완료 후 응답 (빠름, 슬레이브 지연 가능)
```

---

## Q11. 뷰(View)의 특성과 활용은?

### 핵심 답변 (30초)

뷰는 하나 이상의 테이블에서 파생된 가상 테이블입니다. 복잡한 쿼리를 단순화하고, 보안을 위해 특정 컬럼/행만 노출하며, 논리적 독립성을 제공합니다.

```sql
-- 민감 정보를 제외한 사용자 뷰
CREATE VIEW public_users AS
SELECT id, name, department
FROM users
WHERE is_active = true;
-- email, password, ssn 등은 제외

-- 이제 SELECT * FROM public_users는 안전!
```

---

## Q12. 저장 프로시저(Stored Procedure) vs ORM의 차이는?

### 핵심 답변 (30초)

저장 프로시저는 DB에 저장된 SQL 코드 블록으로 성능이 좋지만 유지보수가 어렵고 이식성 낮음. ORM은 객체-관계 매핑으로 개발 생산성이 높고 DB 독립적이지만 복잡한 쿼리에서 성능 이슈 가능.

```
+------------------+--------------------+--------------------+
| 기준             | 저장 프로시저       | ORM                |
+------------------+--------------------+--------------------+
| 성능             | 높음 (미리 컴파일)  | 중간               |
| 개발 생산성      | 낮음               | 높음               |
| 유지보수         | 어려움             | 쉬움               |
| DB 독립성        | 낮음               | 높음               |
| 복잡한 쿼리      | 잘 처리            | N+1, 비효율 주의   |
+------------------+--------------------+--------------------+
```

---

## Q13. 트리거(Trigger)란?

### 핵심 답변 (30초)

특정 테이블에 INSERT/UPDATE/DELETE가 발생할 때 자동으로 실행되는 DB 코드입니다. 감사 로그, 데이터 무결성, 연쇄 작업에 사용되지만 남용 시 디버깅이 어렵습니다.

```sql
-- 삭제 전 감사 로그 기록
CREATE TRIGGER before_user_delete
BEFORE DELETE ON users
FOR EACH ROW
BEGIN
  INSERT INTO audit_log (action, user_id, deleted_at)
  VALUES ('DELETE', OLD.id, NOW());
END;
```

---

## Q14. 데이터베이스 백업 전략을 설명하세요.

### 핵심 답변 (30초)

전체 백업(Full), 증분 백업(Incremental, 마지막 백업 이후 변경분), 차등 백업(Differential, 마지막 전체 백업 이후 변경분)으로 구분됩니다. 3-2-1 원칙: 3개 복사본, 2가지 다른 매체, 1개 오프사이트.

```
백업 전략 비교
+------------------+----------+----------+----------+
| 기준             | 전체 백업 | 증분 백업 | 차등 백업 |
+------------------+----------+----------+----------+
| 백업 시간        | 느림     | 빠름     | 중간     |
| 백업 크기        | 큼       | 작음     | 중간     |
| 복구 시간        | 빠름     | 느림     | 중간     |
| 복구 복잡도      | 단순     | 복잡     | 중간     |
+------------------+----------+----------+----------+
```

---

## Q15. SQL 집계 함수와 GROUP BY, HAVING을 설명하세요.

### 핵심 답변 (30초)

집계 함수(COUNT, SUM, AVG, MAX, MIN)는 GROUP BY와 함께 그룹별 집계, HAVING은 집계 결과에 대한 필터링(WHERE는 집계 전, HAVING은 집계 후)입니다.

### 상세 설명 (2분)

```sql
-- 부서별 직원 수, 평균 급여
SELECT
  department_id,
  COUNT(*) AS employee_count,
  AVG(salary) AS avg_salary,
  MAX(salary) AS max_salary,
  MIN(salary) AS min_salary
FROM employees
WHERE hire_date > '2020-01-01'   -- 집계 전 필터 (WHERE)
GROUP BY department_id
HAVING COUNT(*) > 5               -- 집계 후 필터 (HAVING, 5명 초과 부서만)
ORDER BY avg_salary DESC;

-- 쿼리 실행 순서:
-- FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> ORDER BY -> LIMIT

-- 윈도우 함수 (집계 + 행 유지)
SELECT
  name,
  salary,
  department_id,
  RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS dept_rank,
  SUM(salary) OVER (PARTITION BY department_id) AS dept_total_salary
FROM employees;
```

---

## DB 핵심 요약

```
+------------------+------------------------------------------+
| 개념             | 핵심 포인트                              |
+------------------+------------------------------------------+
| 정규화           | 1NF(원자값) 2NF(부분종속제거) 3NF(이행종속)|
| 인덱스           | B+Tree, 빠른 검색 O(log n), 쓰기 오버헤드 |
| ACID             | 원자성, 일관성, 격리성, 지속성            |
| JOIN             | INNER/LEFT/RIGHT/FULL OUTER              |
| SQL vs NoSQL     | 일관성 vs 확장성 트레이드오프             |
| 격리 수준        | 낮을수록 빠름, 높을수록 일관성            |
| 샤딩             | 수평 확장, 핫스팟/리샤딩이 단점          |
+------------------+------------------------------------------+
```
