# JOIN

> **한 줄 정의**: JOIN은 두 개 이상의 테이블에서 관련된 행을 결합하여 하나의 결과 집합을 만드는 SQL 연산으로,
> 관계형 데이터베이스에서 분리된 테이블의 데이터를 연결하는 핵심 기능이다.

---

## 핵심 개념 (Core Concepts)

### 예제 테이블 (Sample Tables)

```sql
-- 이 파일의 모든 예시에서 사용하는 테이블

EMPLOYEES (직원)
+----+-----------+----------+
| id |   name    | dept_id  |
+----+-----------+----------+
|  1 | 홍길동     |    1     |  <- 개발팀
|  2 | 이순신     |    2     |  <- 디자인팀
|  3 | 강감찬     |    1     |  <- 개발팀
|  4 | 신사임당   |   NULL   |  <- 부서 없음 (신입)
|  5 | 장영실     |    3     |  <- 존재하지 않는 부서
+----+-----------+----------+

DEPARTMENTS (부서)
+----+-----------+
| id |   name    |
+----+-----------+
|  1 |  개발팀   |
|  2 |  디자인팀  |
|  3 |  (없음)   |  <- 직원 없는 부서
|  4 |  영업팀   |  <- 직원 없는 부서
+----+-----------+

ORDERS (주문) - 이후 예시용
+----+-----------+---------+
| id |  user_id  | amount  |
+----+-----------+---------+
|  1 |     1     |   500   |
|  2 |     1     |   300   |
|  3 |     2     |   700   |
+----+-----------+---------+
```

---

### INNER JOIN (내부 조인)

```
두 테이블에서 JOIN 조건이 일치하는 행만 반환한다.
교집합(Intersection)과 유사하다.

벤 다이어그램:
     EMPLOYEES        DEPARTMENTS
    +----------+    +----------+
    |          |    |          |
    | 신사임당  |####|  영업팀  |
    | (dept=NULL)    | (직원없음)|
    +----------+    +----------+
               ####
         (일치하는 부분만 반환)
         홍길동-개발팀
         이순신-디자인팀
         강감찬-개발팀
         장영실-??? (dept_id=3이 없으므로 제외)

결과 흐름:
  EMPLOYEES              DEPARTMENTS
  +----+------+------+   +----+--------+
  |  1 | 홍길동|  1   | ->|  1 | 개발팀  | -> 매칭!
  |  2 | 이순신|  2   | ->|  2 | 디자인팀| -> 매칭!
  |  3 | 강감찬|  1   | ->|  1 | 개발팀  | -> 매칭!
  |  4 | 신사임당|NULL| ->  (NULL이므로 조건 불일치)
  |  5 | 장영실|  3   | ->  (dept_id=3이 DEPARTMENTS에 없음)
  +----+------+------+   +----+--------+
```

```sql
-- INNER JOIN 문법 (JOIN만 써도 기본은 INNER JOIN)
SELECT
    e.id,
    e.name      AS employee_name,
    d.name      AS department_name
FROM employees e
INNER JOIN departments d ON e.dept_id = d.id;

-- 결과:
-- +----+---------------+-----------------+
-- | id | employee_name | department_name |
-- +----+---------------+-----------------+
-- |  1 | 홍길동         | 개발팀           |
-- |  2 | 이순신         | 디자인팀         |
-- |  3 | 강감찬         | 개발팀           |
-- +----+---------------+-----------------+
-- 신사임당(NULL)과 장영실(없는 부서)은 제외됨

-- 복수 테이블 INNER JOIN
SELECT
    o.id          AS order_id,
    e.name        AS employee_name,
    d.name        AS department_name,
    o.amount
FROM orders o
INNER JOIN employees e  ON o.user_id = e.id
INNER JOIN departments d ON e.dept_id = d.id;
```

---

### LEFT (OUTER) JOIN

```
왼쪽 테이블의 모든 행 + 오른쪽 테이블의 일치하는 행
오른쪽에 일치하는 행이 없으면 NULL로 채운다.

벤 다이어그램:
     EMPLOYEES        DEPARTMENTS
    +----------+    +----------+
    |          |    |          |
    | 신사임당  |####|  영업팀  |
    | 장영실    |####|          |
    +----------+    +----------+
         ^
    왼쪽(EMPLOYEES) 전부 포함

결과:
  홍길동  - 개발팀     (일치)
  이순신  - 디자인팀   (일치)
  강감찬  - 개발팀     (일치)
  신사임당 - NULL      (dept_id가 NULL -> 불일치 -> 오른쪽 NULL)
  장영실  - NULL       (dept_id=3이 없음 -> 오른쪽 NULL)
```

```sql
SELECT
    e.id,
    e.name,
    d.name AS dept_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id;

-- 결과:
-- +----+-----------+-----------+
-- | id | name      | dept_name |
-- +----+-----------+-----------+
-- |  1 | 홍길동     | 개발팀    |
-- |  2 | 이순신     | 디자인팀   |
-- |  3 | 강감찬     | 개발팀    |
-- |  4 | 신사임당   | NULL      |  <- dept_id=NULL
-- |  5 | 장영실     | NULL      |  <- 부서 없음
-- +----+-----------+-----------+

-- 활용: 부서가 없는 직원만 찾기 (Anti Join)
SELECT e.*
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id
WHERE d.id IS NULL;
-- -> 신사임당, 장영실 반환

-- 실전: 주문이 없는 사용자 찾기
SELECT u.id, u.name
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE o.id IS NULL;
```

---

### RIGHT (OUTER) JOIN

```
오른쪽 테이블의 모든 행 + 왼쪽 테이블의 일치하는 행
왼쪽에 일치하는 행이 없으면 NULL로 채운다.

벤 다이어그램:
     EMPLOYEES        DEPARTMENTS
    +----------+    +----------+
    |          |    |          |
    | 신사임당  |####|  영업팀  |
    | 장영실    |####| (dept=3) |
    +----------+    +----------+
                         ^
                오른쪽(DEPARTMENTS) 전부 포함

결과:
  홍길동  - 개발팀     (일치)
  강감찬  - 개발팀     (일치)
  이순신  - 디자인팀   (일치)
  NULL   - (dept=3)   (직원 없는 부서 -> 왼쪽 NULL)
  NULL   - 영업팀      (직원 없는 부서 -> 왼쪽 NULL)
```

```sql
SELECT
    e.name,
    d.id   AS dept_id,
    d.name AS dept_name
FROM employees e
RIGHT JOIN departments d ON e.dept_id = d.id;

-- 결과:
-- +-----------+---------+-----------+
-- | name      | dept_id | dept_name |
-- +-----------+---------+-----------+
-- | 홍길동     |    1    | 개발팀    |
-- | 강감찬     |    1    | 개발팀    |
-- | 이순신     |    2    | 디자인팀   |
-- | NULL       |    3    | (없음)    |  <- 직원 없는 부서
-- | NULL       |    4    | 영업팀    |  <- 직원 없는 부서
-- +-----------+---------+-----------+

-- 실무 팁: RIGHT JOIN 대신 LEFT JOIN으로 테이블 순서를 바꿔 쓰는 경우가 많음
-- 위와 동일한 결과:
SELECT e.name, d.id, d.name
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.id;
```

---

### FULL OUTER JOIN

```
두 테이블의 모든 행을 반환. 일치하지 않는 경우 NULL로 채운다.
합집합(Union)과 유사하다.

벤 다이어그램:
     EMPLOYEES        DEPARTMENTS
    +----------+    +----------+
    |          |    |          |
    | 신사임당  |####|  영업팀  |
    | 장영실    |####| (dept=3) |
    +----------+    +----------+
    ^                          ^
    왼쪽 전부         오른쪽 전부

결과:
  홍길동  - 개발팀     (일치)
  이순신  - 디자인팀   (일치)
  강감찬  - 개발팀     (일치)
  신사임당 - NULL      (왼쪽만)
  장영실  - NULL       (왼쪽만)
  NULL   - (dept=3)   (오른쪽만)
  NULL   - 영업팀      (오른쪽만)
```

```sql
-- MySQL은 FULL OUTER JOIN 미지원 -> UNION으로 구현
SELECT e.name, d.name AS dept_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id

UNION  -- 중복 제거. UNION ALL은 중복 포함

SELECT e.name, d.name AS dept_name
FROM employees e
RIGHT JOIN departments d ON e.dept_id = d.id;

-- PostgreSQL은 직접 지원
SELECT e.name, d.name AS dept_name
FROM employees e
FULL OUTER JOIN departments d ON e.dept_id = d.id;
```

---

### CROSS JOIN (카티전 곱 / Cartesian Product)

```
두 테이블의 모든 행의 모든 조합을 반환한다.
ON 조건이 없다.

결과 행 수 = 왼쪽 테이블 행 수 * 오른쪽 테이블 행 수

예시: EMPLOYEES(5행) X DEPARTMENTS(4행) = 20행

시각화:
  E1 x D1, E1 x D2, E1 x D3, E1 x D4
  E2 x D1, E2 x D2, E2 x D3, E2 x D4
  E3 x D1, E3 x D2, E3 x D3, E3 x D4
  ...
```

```sql
-- CROSS JOIN 문법
SELECT e.name, d.name AS dept_name
FROM employees e
CROSS JOIN departments d;

-- 또는 (구식 문법)
SELECT e.name, d.name
FROM employees e, departments d;

-- 실전 사용 예: 모든 날짜 x 모든 상품 조합 생성
-- (매출 보고서에서 빈 날짜/상품 조합 채우기)
WITH dates AS (
    SELECT '2024-01-01' AS dt
    UNION SELECT '2024-01-02'
    UNION SELECT '2024-01-03'
),
products AS (
    SELECT id, name FROM products WHERE active = 1
)
SELECT d.dt, p.id, p.name, COALESCE(s.sales, 0) AS sales
FROM dates d
CROSS JOIN products p
LEFT JOIN daily_sales s ON s.date = d.dt AND s.product_id = p.id;
```

---

### SELF JOIN (자기 조인)

```
같은 테이블을 두 번 사용하여 자기 자신과 조인한다.
계층 구조(부모-자식)나 동료 관계 표현에 사용된다.

EMPLOYEES (직원과 관리자가 같은 테이블)
+----+-----------+------------+
| id |   name    | manager_id |
+----+-----------+------------+
|  1 | 이사장     |   NULL     |  <- 최상위
|  2 | 홍길동     |    1       |  <- 이사장이 관리자
|  3 | 이순신     |    1       |  <- 이사장이 관리자
|  4 | 강감찬     |    2       |  <- 홍길동이 관리자
|  5 | 신사임당   |    2       |  <- 홍길동이 관리자
+----+-----------+------------+

계층 구조:
    이사장(1)
    /      \
홍길동(2)  이순신(3)
  /    \
강감찬(4) 신사임당(5)
```

```sql
-- 직원과 그 관리자 이름 조회
SELECT
    e.name    AS employee,
    m.name    AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;

-- 결과:
-- +-----------+-----------+
-- | employee  | manager   |
-- +-----------+-----------+
-- | 이사장     | NULL      |  <- 관리자 없음
-- | 홍길동     | 이사장     |
-- | 이순신     | 이사장     |
-- | 강감찬     | 홍길동     |
-- | 신사임당   | 홍길동     |
-- +-----------+-----------+

-- 같은 부서에 근무하는 동료 조회
SELECT
    e1.name AS employee1,
    e2.name AS employee2,
    e1.dept_id
FROM employees e1
INNER JOIN employees e2 ON e1.dept_id = e2.dept_id
                       AND e1.id < e2.id;  -- 중복 제거 (A-B, B-A 방지)
```

---

### JOIN 전체 비교 다이어그램

```
각 JOIN의 결과 집합 시각화 (E=EMPLOYEES, D=DEPARTMENTS):

INNER JOIN:       LEFT JOIN:        RIGHT JOIN:       FULL OUTER JOIN:
  E | D            E | D              E | D              E | D
+-------+        +-------+          +-------+          +-------+
|  |***|  |      |**|***|  |        |  |***|**|        |**|***|**|
|  |***|  |      |**|***|  |        |  |***|**|        |**|***|**|
+-------+        +-------+          +-------+          +-------+
  교집합만         E 전부              D 전부              합집합 전부

CROSS JOIN:                          SELF JOIN:
 E  x  D                             같은 테이블 2번 사용
 5  x  4 = 20행                      계층/비교 관계 표현
```

---

## 실전 예시 (Practical Examples)

### 실무에서 자주 쓰는 JOIN 패턴

```sql
-- 패턴 1: 주문한 사용자 정보와 주문 목록 (LEFT JOIN으로 주문 없는 사용자도 포함)
SELECT
    u.id,
    u.name,
    COUNT(o.id)    AS order_count,
    SUM(o.amount)  AS total_spent
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id, u.name
ORDER BY total_spent DESC;

-- 패턴 2: 최근 주문 1건만 가져오기 (상관 서브쿼리 또는 윈도우 함수 활용)
SELECT u.name, o.amount, o.created_at
FROM users u
INNER JOIN orders o ON u.id = o.user_id
INNER JOIN (
    SELECT user_id, MAX(created_at) AS max_date
    FROM orders
    GROUP BY user_id
) latest ON o.user_id = latest.user_id AND o.created_at = latest.max_date;

-- 패턴 3: 3개 테이블 JOIN
SELECT
    u.name    AS customer,
    p.name    AS product,
    oi.quantity,
    oi.unit_price
FROM users u
INNER JOIN orders     o  ON u.id       = o.user_id
INNER JOIN order_items oi ON o.id      = oi.order_id
INNER JOIN products   p  ON oi.product_id = p.id
WHERE o.status = 'delivered'
ORDER BY o.created_at DESC;

-- 패턴 4: Anti JOIN (한쪽에만 있는 데이터 찾기)
-- 주문을 한 번도 하지 않은 사용자
SELECT u.id, u.name
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE o.id IS NULL;

-- 같은 결과를 NOT IN으로도 가능 (NULL 주의)
SELECT id, name
FROM users
WHERE id NOT IN (SELECT DISTINCT user_id FROM orders WHERE user_id IS NOT NULL);

-- NOT EXISTS (성능이 더 좋은 경우 많음)
SELECT u.id, u.name
FROM users u
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.user_id = u.id
);
```

### JOIN 성능 고려사항

```sql
-- 드라이빙 테이블 (Driving Table): 먼저 읽히는 테이블
-- 작은 테이블이 드라이빙 테이블이 되는 것이 유리

-- EXPLAIN으로 드라이빙 테이블 확인
EXPLAIN
SELECT u.name, o.amount
FROM orders o          -- 큰 테이블
INNER JOIN users u ON o.user_id = u.id;  -- 작은 테이블

-- 옵티마이저가 자동 선택하지만
-- STRAIGHT_JOIN으로 순서 강제 가능 (MySQL)
SELECT STRAIGHT_JOIN u.name, o.amount
FROM users u           -- 먼저 읽힘
INNER JOIN orders o ON u.id = o.user_id;

-- JOIN 컬럼에는 반드시 인덱스가 있어야 함
-- ON e.dept_id = d.id 에서 dept_id와 id 모두 인덱스 확인

SHOW INDEX FROM employees;  -- dept_id 인덱스 확인
SHOW INDEX FROM departments; -- id (PK) 확인
```

---

## 면접 포인트 (Interview Points)

### Q1. INNER JOIN과 LEFT JOIN의 차이는?

```
INNER JOIN: 양쪽 테이블 모두에 일치하는 행만 반환
            불일치 행은 결과에서 제외

LEFT JOIN:  왼쪽 테이블은 전부, 오른쪽은 일치하는 행
            오른쪽에 없으면 NULL로 채워서 반환

선택 기준:
- 반드시 연관 데이터가 있을 때: INNER JOIN
- 연관 데이터가 없어도 왼쪽 데이터를 보고 싶을 때: LEFT JOIN
- 연관 데이터가 없는 행을 찾고 싶을 때: LEFT JOIN + WHERE 오른쪽.id IS NULL
```

### Q2. N개 테이블을 JOIN할 때 성능 최적화 방법은?

```
1. JOIN 컬럼에 인덱스 생성 (ON 조건 컬럼)
2. WHERE 조건으로 먼저 데이터를 줄이고 JOIN
3. 필요한 컬럼만 SELECT (SELECT * 지양)
4. 작은 테이블이 드라이빙 테이블이 되도록
5. EXPLAIN으로 실행계획 확인 후 최적화
```

### Q3. CROSS JOIN이 실제로 쓰이는 경우는?

```
1. 테스트 데이터 생성 (모든 조합 만들기)
2. 날짜 x 상품 등 모든 조합이 필요한 보고서
3. N x M 조합 테이블이 필요한 경우
4. 단, 행 수가 기하급수적으로 늘어나므로 대용량 테이블에 주의
```

### Q4. SELF JOIN의 대표적인 사용 사례는?

```
1. 조직도 (상사-부하 관계): manager_id가 같은 테이블의 id를 참조
2. 카테고리 계층 구조: parent_id가 같은 테이블의 id를 참조
3. 친구 관계 테이블: (user_id, friend_id) 모두 users.id 참조
4. 제품 비교: 같은 카테고리의 다른 제품들과 가격 비교
```

---

## 더 공부할 개념 (Further Study)

- **해시 조인 (Hash Join)**: 대용량 테이블 조인 시 옵티마이저가 선택하는 조인 알고리즘
- **중첩 루프 조인 (Nested Loop Join)**: 작은 테이블 + 인덱스가 있을 때 효율적인 조인 방식
- **정렬 병합 조인 (Sort Merge Join)**: 양쪽 테이블을 정렬 후 병합하는 방식
- **Lateral Join**: PostgreSQL의 LATERAL 키워드로 행별 서브쿼리 실행
