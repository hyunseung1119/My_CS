# RDBMS 기초 (Relational Database Management System Fundamentals)

> **한 줄 정의**: RDBMS는 데이터를 행(Row)과 열(Column)로 이루어진 테이블(Table)에 저장하고,
> 테이블 간의 관계(Relation)를 통해 데이터를 구조화하여 관리하는 데이터베이스 시스템이다.

---

## 핵심 개념 (Core Concepts)

### 1. 관계형 모델 (Relational Model)

```
관계형 모델의 핵심 아이디어:
"모든 데이터는 2차원 테이블로 표현할 수 있다"

+------------------+        +------------------+
|     USERS        |        |     ORDERS       |
+------------------+        +------------------+
| id | name | age  |        | id | user_id|amt |
+----+------+------+        +----+--------+----+
|  1 | 홍길동|  30  |        |  1 |   1    |500 |
|  2 | 이순신|  45  |        |  2 |   1    |300 |
|  3 | 강감찬|  38  |        |  3 |   2    |700 |
+----+------+------+        +----+--------+----+
        ^                            |
        |    PK (Primary Key)        | FK (Foreign Key)
        +----------------------------+
              "관계(Relation)"
```

### 2. 테이블 구성 요소 (Table Components)

```
+--------------------------------------------------------+
|                    USERS 테이블                         |
+----+----------+-----+-----------------------------------+
| id |   name   | age |  email                           |
+----+----------+-----+-----------------------------------+
| 1  |  홍길동   |  30 | hong@example.com                |  <-- Row (행 / Tuple / Record)
| 2  |  이순신   |  45 | lee@example.com                 |
| 3  |  강감찬   |  38 | kang@example.com                |
+----+----------+-----+-----------------------------------+
  ^       ^       ^     ^
  |       |       |     |
  +-------+-------+-----+-- Column (열 / Attribute / Field)

용어 정리:
  - 테이블 (Table)   = 관계 (Relation)
  - 행 (Row)         = 튜플 (Tuple) = 레코드 (Record)
  - 열 (Column)      = 속성 (Attribute) = 필드 (Field)
  - 셀 (Cell)        = 하나의 데이터 값
  - 스키마 (Schema)  = 테이블의 구조 정의 (열 이름, 타입, 제약조건)
  - 인스턴스 (Instance) = 실제 저장된 데이터 (행들의 집합)
```

### 3. 키의 종류 (Types of Keys)

```
+-------------------------------+
|         STUDENTS              |
+-------+--------+-------+------+
|student|  name  |dept_id|email |
|  _id  |        |       |      |
+-------+--------+-------+------+
|  001  | 홍길동  |  CS   |h@... |
|  002  | 이순신  |  ME   |l@... |
|  003  | 강감찬  |  CS   |k@... |
+-------+--------+-------+------+

키의 종류:
+---------------------------+-----------------------------------+
| 키 종류                    | 설명                               |
+---------------------------+-----------------------------------+
| 슈퍼키 (Super Key)         | 유일하게 식별 가능한 속성 집합         |
|                           | ex) {student_id}, {email},         |
|                           |     {student_id, name}             |
+---------------------------+-----------------------------------+
| 후보키 (Candidate Key)     | 슈퍼키 중 최소한의 속성만으로 구성     |
|                           | ex) {student_id}, {email}          |
+---------------------------+-----------------------------------+
| 기본키 (Primary Key / PK)  | 후보키 중 대표로 선택된 키            |
|                           | ex) {student_id}                   |
|                           | - NULL 불가, 중복 불가               |
+---------------------------+-----------------------------------+
| 대체키 (Alternate Key)     | 후보키 중 PK로 선택되지 않은 나머지   |
|                           | ex) {email}                        |
+---------------------------+-----------------------------------+
| 외래키 (Foreign Key / FK)  | 다른 테이블의 PK를 참조하는 키        |
|                           | ex) orders.user_id -> users.id     |
+---------------------------+-----------------------------------+
| 복합키 (Composite Key)     | 두 개 이상 속성을 조합한 PK           |
|                           | ex) (student_id, course_id)        |
+---------------------------+-----------------------------------+
```

### 4. 무결성 제약조건 (Integrity Constraints)

```
+---------------------------------------------+
|         무결성 제약조건의 종류                  |
+---------------------------------------------+

1. 개체 무결성 (Entity Integrity)
   - PK는 NULL이 될 수 없고, 중복될 수 없다

   [위반 예시]
   INSERT INTO users(id, name) VALUES (NULL, '홍길동');  -- ERROR
   INSERT INTO users(id, name) VALUES (1, '중복');       -- ERROR (id=1 이미 존재)

2. 참조 무결성 (Referential Integrity)
   - FK는 참조하는 테이블의 PK 값이거나 NULL이어야 한다

   users 테이블: id = {1, 2, 3}

   [정상]
   INSERT INTO orders(user_id) VALUES (1);   -- OK
   INSERT INTO orders(user_id) VALUES (NULL); -- OK (NULL 허용 시)

   [위반]
   INSERT INTO orders(user_id) VALUES (999); -- ERROR (user_id=999 없음)

3. 도메인 무결성 (Domain Integrity)
   - 열의 값은 정의된 도메인(타입, 범위) 내에 있어야 한다

   age INT CHECK (age >= 0 AND age <= 150)
   gender ENUM('M', 'F')

4. 고유 무결성 (Unique Integrity)
   - UNIQUE 제약조건이 있는 열은 중복값 불가 (NULL은 여러 개 허용)
```

### 5. 테이블 간의 관계 (Relationships)

#### 1:1 관계 (One-to-One)

```
하나의 사용자(User)는 하나의 프로필(Profile)만 가진다

USERS                    PROFILES
+----+--------+          +----+---------+----------+
| id |  name  |          | id | user_id | bio      |
+----+--------+          +----+---------+----------+
|  1 |  홍길동 |  <--->   |  1 |    1    | 개발자   |
|  2 |  이순신 |  <--->   |  2 |    2    | 장군     |
+----+--------+          +----+---------+----------+
                                  ^
                              FK + UNIQUE (1:1 보장)

SQL:
CREATE TABLE profiles (
    id       INT PRIMARY KEY,
    user_id  INT UNIQUE,          -- UNIQUE로 1:1 강제
    bio      TEXT,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

#### 1:N 관계 (One-to-Many) - 가장 일반적

```
하나의 사용자(User)는 여러 주문(Order)을 가질 수 있다

USERS                    ORDERS
+----+--------+          +----+---------+-------+
| id |  name  |          | id | user_id | amount|
+----+--------+          +----+---------+-------+
|  1 |  홍길동 |  <---+   |  1 |    1    |  500  |
|  2 |  이순신 |      +-- |  2 |    1    |  300  |
+----+--------+      +-- |  3 |    1    |  700  |
                     |   |  4 |    2    |  200  |
                     +---+----+---------+-------+
                         ^
                     FK (user_id)

SQL:
CREATE TABLE orders (
    id      INT PRIMARY KEY,
    user_id INT,
    amount  DECIMAL(10,2),
    FOREIGN KEY (user_id) REFERENCES users(id)
    -- UNIQUE 없음 -> 1:N 가능
);
```

#### N:M 관계 (Many-to-Many) - 중간 테이블 필요

```
학생(Student)은 여러 강의(Course)를 수강하고,
강의(Course)는 여러 학생(Student)에게 수강된다

STUDENTS         ENROLLMENTS (중간 테이블)         COURSES
+----+------+   +------------+-----------+----+   +----+--------+
| id | name |   | student_id | course_id |grade   | id | name   |
+----+------+   +------------+-----------+----+   +----+--------+
|  1 | 홍길동|   |     1      |    101    | A  |   |101 | 수학   |
|  2 | 이순신|   |     1      |    102    | B  |   |102 | 영어   |
|  3 | 강감찬|   |     2      |    101    | A+ |   |103 | 과학   |
+----+------+   |     3      |    102    | C  |   +----+--------+
                |     3      |    103    | B+ |
                +------------+-----------+----+

SQL:
CREATE TABLE enrollments (
    student_id INT,
    course_id  INT,
    grade      CHAR(2),
    PRIMARY KEY (student_id, course_id),  -- 복합 PK
    FOREIGN KEY (student_id) REFERENCES students(id),
    FOREIGN KEY (course_id)  REFERENCES courses(id)
);
```

### 6. ERD 기본 (Entity-Relationship Diagram)

```
ERD 표기법 (까마귀 발 표기법 / Crow's Foot Notation):

관계 기호:
  ||    = 정확히 하나 (exactly one)
  |o    = 0 또는 하나 (zero or one)
  |<    = 하나 이상 (one or more)
  o<    = 0 또는 그 이상 (zero or more)

예시 ERD:

  USERS            ORDERS              ORDER_ITEMS          PRODUCTS
  +--------+       +-----------+       +-------------+      +----------+
  | id  PK |       | id     PK |       | order_id FK |      | id    PK |
  | name   | ||--o<| user_id FK|  ||--o<| product_idFK| >o--|| name    |
  | email  |       | status    |       | quantity    |      | price    |
  | created|       | total     |       | unit_price  |      | stock    |
  +--------+       +-----------+       +-------------+      +----------+

  해석:
  - 1명의 User는 0개 이상의 Order를 가질 수 있다 (||--o<)
  - 1개의 Order는 1개 이상의 OrderItem을 가진다 (||--|<)
  - 1개의 Product는 0개 이상의 OrderItem에 포함된다 (||--o<)
```

---

## 실전 예시 (Practical Examples)

### 쇼핑몰 데이터베이스 설계

```sql
-- 사용자 테이블
CREATE TABLE users (
    id         INT          PRIMARY KEY AUTO_INCREMENT,
    email      VARCHAR(255) UNIQUE NOT NULL,
    name       VARCHAR(100) NOT NULL,
    created_at DATETIME     DEFAULT CURRENT_TIMESTAMP
);

-- 상품 테이블
CREATE TABLE products (
    id          INT            PRIMARY KEY AUTO_INCREMENT,
    name        VARCHAR(255)   NOT NULL,
    price       DECIMAL(10, 2) NOT NULL CHECK (price >= 0),
    stock       INT            NOT NULL DEFAULT 0 CHECK (stock >= 0),
    category_id INT,
    FOREIGN KEY (category_id) REFERENCES categories(id)
);

-- 주문 테이블 (users와 1:N 관계)
CREATE TABLE orders (
    id         INT     PRIMARY KEY AUTO_INCREMENT,
    user_id    INT     NOT NULL,
    status     ENUM('pending', 'paid', 'shipped', 'delivered', 'cancelled')
               DEFAULT 'pending',
    total      DECIMAL(10, 2) NOT NULL DEFAULT 0,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- 주문 상세 테이블 (orders:products = N:M 중간 테이블)
CREATE TABLE order_items (
    order_id   INT            NOT NULL,
    product_id INT            NOT NULL,
    quantity   INT            NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(10, 2) NOT NULL,
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id)   REFERENCES orders(id)   ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE RESTRICT
);
```

### FK 옵션 (ON DELETE / ON UPDATE)

```sql
-- ON DELETE 옵션:
-- CASCADE    : 부모 삭제 시 자식도 함께 삭제
-- SET NULL   : 부모 삭제 시 자식의 FK를 NULL로 설정
-- SET DEFAULT: 부모 삭제 시 자식의 FK를 기본값으로 설정
-- RESTRICT   : 자식이 있으면 부모 삭제 불가 (기본값)
-- NO ACTION  : RESTRICT와 동일 (표준 SQL)

-- 예시: 사용자 삭제 시 주문도 삭제 (CASCADE)
FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE

-- 예시: 카테고리 삭제 시 상품의 카테고리를 NULL로 (SET NULL)
FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE SET NULL

-- 예시: 상품 삭제 시 주문 상세가 있으면 막기 (RESTRICT)
FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE RESTRICT
```

---

## 면접 포인트 (Interview Points)

### Q1. PK와 UNIQUE의 차이는?

```
+------------------+------------------+
|        PK        |     UNIQUE       |
+------------------+------------------+
| NULL 불가         | NULL 허용 (여러개)|
| 테이블당 1개      | 여러 개 가능      |
| 자동으로 인덱스   | 자동으로 인덱스   |
| 식별자 역할       | 중복 방지 역할    |
+------------------+------------------+

답변 예시:
"PK는 테이블의 각 행을 유일하게 식별하는 주 식별자로,
NULL이 불가능하고 테이블당 하나만 존재합니다.
UNIQUE는 중복을 방지하지만 NULL을 허용하고 여러 개 설정 가능합니다."
```

### Q2. 외래키(FK)를 실무에서 사용하지 않는 이유는?

```
실무에서 FK를 사용하지 않는 이유:
1. 성능: 모든 INSERT/UPDATE/DELETE 시 FK 검사 오버헤드 발생
2. 유연성: 마이크로서비스에서 테이블이 다른 DB에 분산되면 FK 불가
3. 마이그레이션: 스키마 변경 시 FK 때문에 순서가 복잡해짐
4. 대량 데이터 처리: 배치 처리 시 FK 검사가 병목

대신: 애플리케이션 레벨에서 무결성 보장 (ORM 제약조건 + 검증 로직)
```

### Q3. 1:N 관계에서 FK는 어느 테이블에 두는가?

```
항상 "N" 쪽(자식 테이블)에 FK를 둔다.

이유:
- "1" 쪽에 FK를 두면 배열이 필요 (관계형 모델 위반)
- "N" 쪽에 FK를 두면 각 행이 단일 값으로 부모를 참조 가능

[잘못된 설계]               [올바른 설계]
USERS                       USERS
+----+----------+           +----+----------+
| id | order_ids|           | id | name     |
+----+----------+           +----+----------+
|  1 | [1,2,3]  |  X        |  1 | 홍길동   |  O
+----+----------+           +----+----------+

                            ORDERS
                            +----+---------+
                            | id | user_id |  <- FK는 N쪽에
                            +----+---------+
                            |  1 |    1    |
                            |  2 |    1    |
                            |  3 |    1    |
                            +----+---------+
```

### Q4. N:M 관계를 직접 표현할 수 없는 이유?

```
관계형 데이터베이스는 하나의 셀에 배열을 저장할 수 없다.
(제1 정규형 위반)

따라서 중간 테이블(Junction Table / Bridge Table / 연결 테이블)을 만들어
1:N 두 개로 분해한다.

  STUDENTS ----(1:N)---- ENROLLMENTS ----(N:1)---- COURSES
```

---

## 더 공부할 개념 (Further Study)

- **관계 대수 (Relational Algebra)**: Select, Project, Join, Union, Difference 연산
- **뷰 (View)**: 가상 테이블, 보안과 복잡한 쿼리 단순화
- **저장 프로시저 (Stored Procedure)**: DB 내부에서 실행되는 프로그램
- **트리거 (Trigger)**: 특정 이벤트 발생 시 자동으로 실행되는 로직
