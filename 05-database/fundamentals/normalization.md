# 정규화 (Normalization)

> **한 줄 정의**: 정규화는 데이터 중복을 제거하고 이상현상(Anomaly)을 방지하기 위해
> 테이블을 체계적으로 분해하는 과정이며, 각 정규형(Normal Form)은 만족해야 할 규칙의 단계다.

---

## 핵심 개념 (Core Concepts)

### 이상현상 (Anomaly) - 정규화가 필요한 이유

정규화되지 않은 테이블 (예시: 학생-수강 통합 테이블):

```
STUDENT_COURSE (정규화 전 - 문제 있는 설계)
+------------+----------+--------+-----------+----------+-------+
| student_id | std_name | dept   | course_id | crs_name | grade |
+------------+----------+--------+-----------+----------+-------+
|    1001    |  홍길동   |  CS    |   C001    |  수학    |   A   |
|    1001    |  홍길동   |  CS    |   C002    |  영어    |   B   |
|    1002    |  이순신   |  ME    |   C001    |  수학    |   A+  |
|    1003    |  강감찬   |  CS    |   C003    |  과학    |   C   |
+------------+----------+--------+-----------+----------+-------+
       ^           ^        ^          ^          ^
       |           |        |          |          |
   [중복!]      [중복!]  [중복!]      [중복!]   [중복!]

문제 발생:
```

```
1. 삽입 이상 (Insertion Anomaly)
   새 강의 C004를 추가하려면 수강 학생이 없어도
   학생 정보를 같이 넣어야 한다 -> NULL 또는 가짜 데이터 필요

   INSERT INTO student_course VALUES (NULL, NULL, NULL, 'C004', '체육', NULL);
   -> student_id가 PK이면 NULL 불가 -> 삽입 불가!

2. 삭제 이상 (Deletion Anomaly)
   강감찬(1003)이 C003 수강을 취소하면
   강감찬의 정보 자체가 사라진다!

   DELETE FROM student_course WHERE student_id = 1003 AND course_id = 'C003';
   -> 강감찬이 CS학과라는 정보도 함께 소실

3. 갱신 이상 (Update Anomaly)
   홍길동의 학과를 CS -> EE로 변경하려면
   홍길동이 포함된 모든 행을 업데이트해야 한다.

   UPDATE student_course SET dept = 'EE' WHERE student_id = 1001;
   -> 일부만 바꾸면 데이터 불일치 발생!
```

---

### 정규화 단계 개요 (Normalization Steps Overview)

```
원래 테이블 (비정규 / Un-normalized)
        |
        | 원자값 보장 (반복 그룹 제거)
        v
    [1NF] 제1 정규형
        |
        | 부분 함수 종속 제거
        v
    [2NF] 제2 정규형
        |
        | 이행 함수 종속 제거
        v
    [3NF] 제3 정규형
        |
        | 결정자가 모두 후보키가 되도록
        v
   [BCNF] 보이스-코드 정규형
        |
        | 다치 종속 제거
        v
    [4NF] 제4 정규형
        |
        | 조인 종속 제거
        v
    [5NF] 제5 정규형

실무에서는 보통 3NF 또는 BCNF까지 정규화한다.
```

---

### 함수 종속 (Functional Dependency) 이해

```
함수 종속 A -> B:
"A의 값을 알면 B의 값이 유일하게 결정된다"

예시:
  student_id -> student_name   (학생ID로 이름 결정)
  student_id -> dept           (학생ID로 학과 결정)
  course_id  -> course_name    (강의ID로 강의명 결정)
  (student_id, course_id) -> grade  (학생+강의로 성적 결정)

부분 함수 종속 (Partial Dependency):
  복합 PK (A, B) -> C 에서, A -> C 또는 B -> C 가 성립하는 경우
  즉, 일부 키만으로도 결정되는 종속

  예: PK = (student_id, course_id)
      student_id -> student_name  <- 부분 종속! (course_id 없이도 결정)
      course_id  -> course_name   <- 부분 종속! (student_id 없이도 결정)

이행 함수 종속 (Transitive Dependency):
  A -> B -> C (A로 B를 알 수 있고, B로 C를 알 수 있는 경우)
  A -> C는 이행 종속

  예: student_id -> dept_id -> dept_name
      학생ID로 학과ID를, 학과ID로 학과명을 알 수 있다
      student_id -> dept_name 은 이행 종속
```

---

### 제1 정규형 (1NF - First Normal Form)

**규칙**: 모든 속성(열)은 원자값(Atomic Value)이어야 한다 - 반복 그룹, 다중값 불가

```
[위반 예시 - 1NF 미충족]
+------------+--------+------------------------------+
| student_id |  name  | courses                      |
+------------+--------+------------------------------+
|    1001    | 홍길동  | 수학, 영어, 과학              | <- 다중값 (위반!)
|    1002    | 이순신  | 수학                          |
+------------+--------+------------------------------+

[1NF 적용 후]
+------------+--------+-----------+
| student_id |  name  | course    |
+------------+--------+-----------+
|    1001    | 홍길동  | 수학      |
|    1001    | 홍길동  | 영어      |  <- 행을 분리
|    1001    | 홍길동  | 과학      |
|    1002    | 이순신  | 수학      |
+------------+--------+-----------+
PK: (student_id, course)

BUT: 아직 중복 데이터(홍길동이 3번 반복) -> 부분 종속 존재 -> 2NF 필요
```

---

### 제2 정규형 (2NF - Second Normal Form)

**규칙**: 1NF를 만족하고, 기본키가 아닌 모든 속성이 기본키 전체에 **완전 함수 종속**이어야 한다 (부분 종속 제거)

```
[2NF 위반 - 부분 종속 존재]
PK = (student_id, course_id)

+------------+-----------+----------+-----------+----------+-------+
| student_id | course_id | std_name | dept      | crs_name | grade |
+------------+-----------+----------+-----------+----------+-------+
|    1001    |   C001    |  홍길동   |    CS     |  수학    |   A   |
|    1001    |   C002    |  홍길동   |    CS     |  영어    |   B   |
|    1002    |   C001    |  이순신   |    ME     |  수학    |   A+  |
+------------+-----------+----------+-----------+----------+-------+

종속 관계 분석:
  (student_id, course_id) -> grade    [완전 종속] O
  student_id -> std_name              [부분 종속] X <- 2NF 위반
  student_id -> dept                  [부분 종속] X <- 2NF 위반
  course_id  -> crs_name              [부분 종속] X <- 2NF 위반

[2NF 적용 - 부분 종속 분리]

STUDENTS                        COURSES
+------------+----------+----+  +-----------+----------+
| student_id | std_name |dept|  | course_id | crs_name |
+------------+----------+----+  +-----------+----------+
|    1001    |  홍길동  | CS |  |   C001    |  수학    |
|    1002    |  이순신  | ME |  |   C002    |  영어    |
+------------+----------+----+  +-----------+----------+

ENROLLMENTS (성적만 남음)
+------------+-----------+-------+
| student_id | course_id | grade |
+------------+-----------+-------+
|    1001    |   C001    |   A   |
|    1001    |   C002    |   B   |
|    1002    |   C001    |   A+  |
+------------+-----------+-------+

BUT: STUDENTS에서 student_id -> dept_name 이행 종속 가능 -> 3NF 필요
```

---

### 제3 정규형 (3NF - Third Normal Form)

**규칙**: 2NF를 만족하고, 기본키가 아닌 속성이 기본키에 **이행 함수 종속**이 없어야 한다

```
[3NF 위반 - 이행 종속 존재]
STUDENTS
+------------+----------+---------+-----------+
| student_id | std_name | dept_id | dept_name |
+------------+----------+---------+-----------+
|    1001    |  홍길동   |    1    |  컴퓨터공학|
|    1002    |  이순신   |    2    |  기계공학  |
|    1003    |  강감찬   |    1    |  컴퓨터공학| <- dept_name 중복!
+------------+----------+---------+-----------+

이행 종속:
  student_id -> dept_id   (완전 종속)
  dept_id    -> dept_name (이행 종속 경로)
  따라서: student_id -> dept_name  [이행 종속] <- 3NF 위반

[3NF 적용 - 이행 종속 분리]

STUDENTS                         DEPARTMENTS
+------------+----------+---------+  +---------+-----------+
| student_id | std_name | dept_id |  | dept_id | dept_name |
+------------+----------+---------+  +---------+-----------+
|    1001    |  홍길동   |    1    |  |    1    |  컴퓨터공학|
|    1002    |  이순신   |    2    |  |    2    |  기계공학  |
|    1003    |  강감찬   |    1    |  +---------+-----------+
+------------+----------+---------+
                    |                         ^
                    +-------- FK ----------->+

결과: dept_name 중복 제거, 이상현상 해소
```

---

### BCNF (Boyce-Codd Normal Form)

**규칙**: 3NF를 만족하고, 모든 결정자(Determinant)가 후보키(Candidate Key)여야 한다

```
[BCNF 위반 예시]
STUDENT_ADVISOR
+------------+-----------+---------+
| student_id | subject   | advisor |
+------------+-----------+---------+
|    1001    |  수학     |  김교수  |
|    1001    |  영어     |  이교수  |
|    1002    |  수학     |  김교수  |
|    1003    |  영어     |  이교수  |
+------------+-----------+---------+

PK: (student_id, subject)
제약 조건: 각 과목마다 담당 교수가 1명 (advisor -> subject)

종속 관계:
  (student_id, subject) -> advisor  [완전 종속] O
  advisor -> subject                [결정자이지만 후보키가 아님!] <- BCNF 위반

문제: 영어 담당을 이교수 -> 박교수로 변경하면 여러 행 수정 필요

[BCNF 적용]

STUDENT_SUBJECT              ADVISOR_SUBJECT
+------------+-----------+   +---------+-----------+
| student_id | advisor   |   | advisor | subject   |
+------------+-----------+   +---------+-----------+
|    1001    |  김교수   |   |  김교수  |  수학     |
|    1001    |  이교수   |   |  이교수  |  영어     |
|    1002    |  김교수   |   +---------+-----------+
|    1003    |  이교수   |
+------------+-----------+

주의: BCNF 적용 시 일부 함수 종속이 손실될 수 있다 (무손실 조인은 보장)
```

---

### 각 정규형 비교 요약

```
+--------+------------------------+---------------------------+
| 정규형  | 제거하는 문제            | 핵심 규칙                  |
+--------+------------------------+---------------------------+
| 1NF    | 다중값, 반복 그룹        | 모든 속성이 원자값          |
+--------+------------------------+---------------------------+
| 2NF    | 부분 함수 종속           | 완전 함수 종속만 허용        |
|        | (복합키의 일부에만 종속)   | (PK 전체에 종속)           |
+--------+------------------------+---------------------------+
| 3NF    | 이행 함수 종속           | 비키 속성 간 종속 제거       |
|        | (A->B->C 형태)           | (비키->비키 종속 불가)       |
+--------+------------------------+---------------------------+
| BCNF   | 결정자가 후보키가         | 모든 결정자 = 후보키         |
|        | 아닌 경우                |                           |
+--------+------------------------+---------------------------+
```

---

### 반정규화 (Denormalization)

```
정규화의 역방향: 성능을 위해 의도적으로 중복을 허용한다

반정규화가 필요한 상황:
+------------------------------------------+
| 조인이 너무 많아 쿼리 성능이 심각히 저하될 때|
| 집계 데이터(COUNT, SUM)를 매번 계산할 때    |
| 읽기 성능이 쓰기 성능보다 훨씬 중요할 때     |
| 데이터 웨어하우스 / 분석 시스템              |
+------------------------------------------+

반정규화 기법:

1. 컬럼 중복 (Column Redundancy)
   ORDERS 테이블에 user_name을 중복 저장
   -> 주문 조회 시 users 테이블 JOIN 불필요

   [정규화]                      [반정규화]
   ORDERS                        ORDERS
   +----+---------+              +----+---------+-----------+
   | id | user_id |  + JOIN      | id | user_id | user_name | <- 중복 저장
   +----+---------+              +----+---------+-----------+

2. 파생 컬럼 (Derived Column)
   주문 총액을 매번 계산하지 않고 저장
   ORDER_ITEMS에서 SUM 계산 대신
   ORDERS.total 컬럼에 미리 저장

3. 테이블 병합 (Table Merging)
   1:1 관계의 두 테이블을 하나로 합치기
   자주 함께 조회되는 경우

4. 집계 테이블 (Summary Table)
   일별/월별 통계를 별도 테이블로 유지
   CREATE TABLE daily_sales (
       date DATE PRIMARY KEY,
       total_orders INT,
       total_revenue DECIMAL(15,2)
   );

반정규화의 트레이드오프:
+------------------+------------------+
|      장점         |      단점         |
+------------------+------------------+
| 조회 성능 향상    | 데이터 불일치 위험 |
| 조인 감소         | 저장 공간 증가    |
| 쿼리 단순화       | 쓰기 성능 저하    |
+------------------+------------------+
```

---

## 실전 예시 (Practical Examples)

### 정규화 단계별 변환 SQL

```sql
-- [비정규화] 하나의 거대한 테이블
CREATE TABLE order_raw (
    order_id     INT,
    customer_id  INT,
    customer_nm  VARCHAR(100),  -- 고객명 중복
    customer_tel VARCHAR(20),   -- 전화번호 중복
    product_id   INT,
    product_nm   VARCHAR(200),  -- 상품명 중복
    product_price DECIMAL(10,2),-- 가격 중복
    quantity     INT,
    order_date   DATE
);

-- [1NF] 원자값 보장 (다중값 제거) - 이미 위 테이블은 원자값
-- 만약 products가 "A,B,C" 형태였다면 분리 필요

-- [2NF] 부분 종속 제거 - PK=(order_id, product_id)일 때
-- customer 정보는 order_id에만 종속 -> CUSTOMERS 분리
-- product 정보는 product_id에만 종속 -> PRODUCTS 분리

CREATE TABLE customers (
    id    INT PRIMARY KEY,
    name  VARCHAR(100) NOT NULL,
    tel   VARCHAR(20)
);

CREATE TABLE products (
    id    INT PRIMARY KEY,
    name  VARCHAR(200) NOT NULL,
    price DECIMAL(10,2)
);

-- [3NF] 이행 종속 제거 필요 시
-- 예: customer_id -> region_id -> region_name 이면
-- REGIONS 테이블 분리

CREATE TABLE regions (
    id   INT PRIMARY KEY,
    name VARCHAR(100)
);

-- customers에 region_id FK 추가
ALTER TABLE customers ADD region_id INT REFERENCES regions(id);

-- [최종 정규화 완료]
CREATE TABLE orders (
    id          INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL REFERENCES customers(id),
    order_date  DATE NOT NULL,
    status      VARCHAR(20) DEFAULT 'pending'
);

CREATE TABLE order_items (
    order_id   INT NOT NULL REFERENCES orders(id),
    product_id INT NOT NULL REFERENCES products(id),
    quantity   INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,  -- 주문 시점 가격 기록 (역사적 데이터)
    PRIMARY KEY (order_id, product_id)
);
```

### 반정규화 실전 예시

```sql
-- [반정규화 예시 1: 집계 컬럼 추가]
-- 문제: 사용자별 총 주문 수를 자주 조회
-- 매번 COUNT(*) + GROUP BY 는 느리다

ALTER TABLE users
    ADD COLUMN total_orders INT DEFAULT 0,
    ADD COLUMN total_spent  DECIMAL(15,2) DEFAULT 0;

-- 주문 생성 시 트리거나 애플리케이션 코드에서 업데이트
UPDATE users
SET total_orders = total_orders + 1,
    total_spent  = total_spent + :order_total
WHERE id = :user_id;

-- [반정규화 예시 2: 조회용 요약 테이블]
CREATE TABLE monthly_sales_summary (
    year_month CHAR(7) PRIMARY KEY,  -- '2024-01'
    total_orders   INT,
    total_revenue  DECIMAL(15,2),
    avg_order_value DECIMAL(10,2),
    updated_at     DATETIME
);
```

---

## 면접 포인트 (Interview Points)

### Q1. 정규화를 왜 하는가?

```
답변 핵심:
1. 데이터 중복 제거 -> 저장 공간 효율화
2. 이상현상 방지 (삽입/삭제/갱신 이상)
3. 데이터 일관성 보장
4. 스키마의 의미를 명확하게 함

"정규화는 데이터의 논리적 구조를 올바르게 만들기 위한 과정이며,
3NF까지 적용하면 대부분의 이상현상을 제거할 수 있습니다."
```

### Q2. 3NF와 BCNF의 차이는?

```
3NF:  비키(Non-key) 속성이 기본키에 이행 종속되면 안 된다
BCNF: 모든 결정자(비키 포함)가 후보키여야 한다

BCNF가 3NF보다 강한 조건이다.
3NF를 만족해도 BCNF를 위반할 수 있다.

차이가 발생하는 경우:
- 여러 개의 후보키가 존재하고
- 후보키들이 복합키이며
- 후보키들 사이에 공통 속성이 있을 때
```

### Q3. 반정규화는 언제 적용하는가?

```
답변 프레임:
"정규화가 기본이지만, 다음 상황에서 반정규화를 고려합니다:

1. 성능 측정 후: EXPLAIN으로 쿼리가 실제로 느린 것을 확인한 후
2. 읽기 > 쓰기: 읽기 횟수가 쓰기보다 압도적으로 많을 때
3. 복잡한 조인: 여러 테이블을 항상 함께 조회해야 할 때
4. 집계 데이터: 실시간 COUNT/SUM이 병목일 때

단, 반정규화 시에는 데이터 일관성 유지 전략(트리거, 배치 업데이트 등)을
반드시 함께 설계해야 합니다."
```

### Q4. 이상현상 3가지를 예시와 함께 설명하라

```
삽입 이상 (Insertion Anomaly):
  새 강의를 추가하려는데 수강 학생이 없으면 삽입 불가
  (학생 없이는 (student_id, course_id) PK 구성 불가)

삭제 이상 (Deletion Anomaly):
  마지막 수강 기록을 삭제하면 강의 정보 자체가 사라짐

갱신 이상 (Update Anomaly):
  교수 이름 변경 시 여러 행을 모두 업데이트해야 하고,
  일부만 바꾸면 데이터 불일치 발생
```

---

## 더 공부할 개념 (Further Study)

- **4NF, 5NF**: 다치 종속, 조인 종속 (실무에서 드물지만 개념 이해 가치 있음)
- **스타 스키마 (Star Schema)**: 데이터 웨어하우스에서 사용하는 반정규화 구조
- **함수 종속의 공리 (Armstrong's Axioms)**: 함수 종속 추론 규칙
