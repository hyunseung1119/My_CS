# 서브쿼리와 윈도우 함수 (Subquery & Window Functions)

> **한 줄 정의**: 서브쿼리는 SQL 문 안에 중첩된 또 다른 SELECT 문이고,
> 윈도우 함수는 현재 행과 관련된 행 집합(윈도우)에 대해 계산을 수행하는 함수로
> GROUP BY와 달리 행이 사라지지 않는다.

---

## 핵심 개념 (Core Concepts)

### 예제 테이블

```sql
EMPLOYEES
+----+----------+-----------+-------+-----------+
| id |   name   |   dept    | salary| hire_date |
+----+----------+-----------+-------+-----------+
|  1 | 홍길동   | 개발팀     | 5000  | 2020-01-15|
|  2 | 이순신   | 개발팀     | 6000  | 2019-03-20|
|  3 | 강감찬   | 개발팀     | 4500  | 2021-07-01|
|  4 | 신사임당  | 디자인팀   | 5500  | 2020-05-10|
|  5 | 장영실   | 디자인팀   | 4800  | 2022-02-14|
|  6 | 율곡이이  | 영업팀    | 7000  | 2018-11-30|
|  7 | 세종대왕  | 영업팀    | 6500  | 2019-08-25|
+----+----------+-----------+-------+-----------+

ORDERS
+----+---------+---------+------------+
| id | user_id | amount  | created_at |
+----+---------+---------+------------+
|  1 |    1    |  5000   | 2024-01-10 |
|  2 |    1    |  3000   | 2024-01-20 |
|  3 |    2    |  7000   | 2024-01-15 |
|  4 |    3    |  2000   | 2024-02-01 |
|  5 |    3    |  8000   | 2024-02-10 |
|  6 |    2    |  4000   | 2024-02-20 |
+----+---------+---------+------------+
```

---

## 서브쿼리 (Subquery)

### 1. 스칼라 서브쿼리 (Scalar Subquery)

```
단일 값(1행 1열)을 반환하는 서브쿼리.
SELECT 절이나 WHERE 절에서 사용된다.

동작 방식:
외부 쿼리의 각 행에 대해 서브쿼리가 실행되어 단일 값을 반환

SELECT 컬럼,
       (서브쿼리 -> 단일 값)
FROM 테이블;
```

```sql
-- 각 직원의 급여와 전체 평균 급여를 함께 조회
SELECT
    name,
    salary,
    (SELECT AVG(salary) FROM employees) AS avg_salary,
    salary - (SELECT AVG(salary) FROM employees) AS diff_from_avg
FROM employees;

-- 결과:
-- +----------+--------+------------+---------------+
-- | name     | salary | avg_salary | diff_from_avg |
-- +----------+--------+------------+---------------+
-- | 홍길동    |  5000  |   5614.28  |   -614.28     |
-- | 이순신    |  6000  |   5614.28  |   +385.72     |
-- | 율곡이이  |  7000  |   5614.28  |  +1385.72     |
-- ...

-- 각 직원의 부서 내 직원 수 함께 조회
SELECT
    e1.name,
    e1.dept,
    (SELECT COUNT(*) FROM employees e2 WHERE e2.dept = e1.dept) AS dept_count
FROM employees e1;
```

### 2. 인라인 뷰 (Inline View) - FROM 절 서브쿼리

```
FROM 절에 사용되는 서브쿼리.
가상 테이블처럼 동작한다.

SELECT * FROM (서브쿼리 결과) AS 별칭
WHERE 조건;

동작 방식:
  [서브쿼리 실행]         [외부 쿼리 실행]
  +----------+    -->    +----------+
  | 중간 결과 |           | 최종 결과 |
  +----------+           +----------+
  (임시 테이블)
```

```sql
-- 부서별 평균 급여를 구하고, 그 중 평균이 5500 이상인 부서만
SELECT dept, avg_salary
FROM (
    SELECT dept, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY dept
) AS dept_avg
WHERE avg_salary >= 5500;

-- 결과:
-- +---------+------------+
-- | dept    | avg_salary |
-- +---------+------------+
-- | 영업팀   |   6750.00  |
-- +---------+------------+

-- 사용자별 주문 합계를 구하고, 상위 3명 추출
SELECT user_id, total_amount
FROM (
    SELECT user_id, SUM(amount) AS total_amount
    FROM orders
    GROUP BY user_id
) AS user_totals
ORDER BY total_amount DESC
LIMIT 3;

-- CTE (Common Table Expression) - 인라인 뷰의 더 읽기 좋은 대안
WITH dept_avg AS (
    SELECT dept, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY dept
),
high_salary_dept AS (
    SELECT * FROM dept_avg WHERE avg_salary >= 5500
)
SELECT * FROM high_salary_dept;
```

### 3. 상관 서브쿼리 (Correlated Subquery)

```
외부 쿼리의 컬럼을 참조하는 서브쿼리.
외부 쿼리의 각 행마다 서브쿼리가 반복 실행된다.

동작 흐름:
  외부 행 1 -> 서브쿼리 실행 (외부 행 1 조건 적용) -> 결과
  외부 행 2 -> 서브쿼리 실행 (외부 행 2 조건 적용) -> 결과
  ...

성능 주의: N개 행이면 서브쿼리 N번 실행 -> N+1 문제와 유사
           큰 테이블에서는 JOIN으로 변환하는 것이 유리
```

```sql
-- 자신이 속한 부서의 평균 급여보다 높은 직원 조회
SELECT name, dept, salary
FROM employees e1
WHERE salary > (
    SELECT AVG(salary)
    FROM employees e2
    WHERE e2.dept = e1.dept  -- 외부 쿼리의 e1.dept 참조!
);

-- 실행 방식:
-- e1 = 홍길동(개발팀, 5000) -> 서브쿼리: 개발팀 평균 = 5166 -> 5000 < 5166 -> 제외
-- e1 = 이순신(개발팀, 6000) -> 서브쿼리: 개발팀 평균 = 5166 -> 6000 > 5166 -> 포함
-- ...

-- EXISTS를 사용한 상관 서브쿼리
-- 주문이 있는 사용자만 조회
SELECT name FROM employees e
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.user_id = e.id
);

-- NOT EXISTS: 한 번도 주문하지 않은 사용자
SELECT name FROM employees e
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.user_id = e.id
);
```

### 서브쿼리 vs CTE 비교

```sql
-- 복잡한 쿼리: 서브쿼리 방식 (가독성 나쁨)
SELECT name, salary
FROM employees
WHERE dept IN (
    SELECT dept
    FROM (
        SELECT dept, AVG(salary) AS avg_sal
        FROM employees
        GROUP BY dept
    ) t
    WHERE t.avg_sal > (SELECT AVG(salary) FROM employees)
);

-- 같은 쿼리: CTE 방식 (가독성 좋음)
WITH
dept_stats AS (
    SELECT dept, AVG(salary) AS avg_sal
    FROM employees
    GROUP BY dept
),
company_avg AS (
    SELECT AVG(salary) AS total_avg FROM employees
),
high_salary_depts AS (
    SELECT dept FROM dept_stats, company_avg
    WHERE avg_sal > total_avg
)
SELECT name, salary
FROM employees
WHERE dept IN (SELECT dept FROM high_salary_depts);
```

---

## 윈도우 함수 (Window Functions)

### 윈도우 함수 기본 구조

```
GROUP BY는 그룹별로 행을 집계하여 행을 줄인다.
윈도우 함수는 집계하되 행을 유지한다.

[GROUP BY]
+----+------+-------+         +---------+----------+
| id | dept | salary|  -->    | dept    | avg_sal  |  행이 줄어듦
+----+------+-------+         +---------+----------+
|  1 | 개발  | 5000  |         | 개발    |  5166    |
|  2 | 개발  | 6000  |         | 디자인  |  5150    |
|  3 | 개발  | 4500  |         | 영업    |  6750    |
|  4 | 디자인| 5500  |         +---------+----------+
|  5 | 디자인| 4800  |
|  6 | 영업  | 7000  |
|  7 | 영업  | 6500  |

[윈도우 함수]
+----+------+-------+         +----+------+-------+---------+
| id | dept | salary|  -->    | id | dept | salary| avg_sal |  행 유지!
+----+------+-------+         +----+------+-------+---------+
|  1 | 개발  | 5000  |         |  1 | 개발  | 5000  |  5166  |
|  2 | 개발  | 6000  |         |  2 | 개발  | 6000  |  5166  |
|  3 | 개발  | 4500  |         |  3 | 개발  | 4500  |  5166  |
|  4 | 디자인| 5500  |         |  4 | 디자인| 5500  |  5150  |
|  5 | 디자인| 4800  |         |  5 | 디자인| 4800  |  5150  |
+----+------+-------+         +----+------+-------+---------+
```

```
윈도우 함수 문법:
  함수명() OVER (
      [PARTITION BY 컬럼]    -- 그룹 구분 (생략 시 전체가 하나의 윈도우)
      [ORDER BY 컬럼]        -- 윈도우 내 정렬 (순위 함수에 필수)
      [ROWS/RANGE BETWEEN ...]  -- 프레임 지정
  )
```

---

### 순위 함수 (Ranking Functions)

#### ROW_NUMBER, RANK, DENSE_RANK

```
급여 기준 순위 비교:

급여:  7000  6500  6000  5500  5000  4800  4500
       율곡  세종   이순  신사   홍길  장영   강감

ROW_NUMBER():  1    2    3    4    5    6    7   (같은 값도 고유 번호)
RANK():        1    2    3    4    5    6    7   (동점 시 같은 순위, 다음 순위 건너뜀)
DENSE_RANK():  1    2    3    4    5    6    7   (동점 시 같은 순위, 다음 순위 연속)

동점이 있을 때 차이:
급여:  7000  6500  6500  5000  5000  4500
       율곡  세종   장영  홍길   강감  이순

ROW_NUMBER():  1    2    3    4    5    6   (항상 고유)
RANK():        1    2    2    4    4    6   (3위 없음, 5위 없음)
DENSE_RANK():  1    2    2    3    3    4   (연속)
```

```sql
-- 전체 급여 순위
SELECT
    name,
    dept,
    salary,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num,
    RANK()       OVER (ORDER BY salary DESC) AS rank_num,
    DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rank_num
FROM employees;

-- 부서별 급여 순위 (PARTITION BY)
SELECT
    name,
    dept,
    salary,
    RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS dept_rank
FROM employees;

-- 결과:
-- +----------+-----------+--------+-----------+
-- | name     | dept      | salary | dept_rank |
-- +----------+-----------+--------+-----------+
-- | 이순신   | 개발팀     |  6000  |     1     |
-- | 홍길동   | 개발팀     |  5000  |     2     |
-- | 강감찬   | 개발팀     |  4500  |     3     |
-- | 신사임당  | 디자인팀  |  5500  |     1     |
-- | 장영실   | 디자인팀   |  4800  |     2     |
-- | 율곡이이  | 영업팀    |  7000  |     1     |
-- | 세종대왕  | 영업팀    |  6500  |     2     |
-- +----------+-----------+--------+-----------+

-- 실전: 각 부서에서 급여 TOP 1인 직원만 추출
WITH ranked AS (
    SELECT
        *,
        RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS dept_rank
    FROM employees
)
SELECT name, dept, salary
FROM ranked
WHERE dept_rank = 1;
```

---

### 집계 윈도우 함수 (Aggregate Window Functions)

```sql
-- 누적 합계 (Running Total)
SELECT
    id,
    name,
    salary,
    SUM(salary) OVER (ORDER BY hire_date) AS running_total
FROM employees;

-- 누적 합계 시각화:
-- hire_date 순서: 율곡(2018) -> 이순신(2019) -> 세종(2019) -> 홍길동(2020) -> ...
-- running_total:  7000 -> 13000 -> 19500 -> 24500 -> ...

-- 부서별 누적 합계 (PARTITION BY + ORDER BY)
SELECT
    name,
    dept,
    salary,
    SUM(salary) OVER (
        PARTITION BY dept
        ORDER BY hire_date
    ) AS dept_running_total
FROM employees;

-- 전체 급여 대비 비율
SELECT
    name,
    dept,
    salary,
    ROUND(salary * 100.0 / SUM(salary) OVER (), 2) AS salary_pct
FROM employees;

-- 이동 평균 (Moving Average) - 프레임 사용
SELECT
    id,
    name,
    salary,
    AVG(salary) OVER (
        ORDER BY hire_date
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW  -- 현재 행 포함 이전 3행의 평균
    ) AS moving_avg_3
FROM employees;

-- 프레임 옵션 설명:
-- ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW  : 처음부터 현재까지
-- ROWS BETWEEN 2 PRECEDING AND CURRENT ROW          : 이전 2행 + 현재
-- ROWS BETWEEN CURRENT ROW AND 2 FOLLOWING          : 현재 + 이후 2행
-- ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING : 전체
```

---

### LAG / LEAD 함수 (이전/다음 행 참조)

```
LAG:  현재 행 기준으로 이전 N번째 행의 값을 가져옴
LEAD: 현재 행 기준으로 다음 N번째 행의 값을 가져옴

시각화:
  hire_date  salary   LAG(salary,1)  LEAD(salary,1)
  -------    -------  -------------  --------------
  2018-11    7000     NULL           6500           (LAG: 이전 없음)
  2019-03    6000     7000           6500
  2019-08    6500     6000           5000
  2020-01    5000     6500           5500
  2020-05    5500     5000           4800
  2021-07    4500     5500           4800
  2022-02    4800     4500           NULL           (LEAD: 다음 없음)
```

```sql
-- 직전 입사자와의 급여 차이 계산
SELECT
    name,
    hire_date,
    salary,
    LAG(salary, 1, 0) OVER (ORDER BY hire_date) AS prev_salary,
    salary - LAG(salary, 1, 0) OVER (ORDER BY hire_date) AS salary_diff
FROM employees;

-- LAG(컬럼, 오프셋, 기본값): 기본값은 이전 행이 없을 때 사용

-- 부서별로 전월 급여와 비교 (가상 월별 데이터 예시)
WITH monthly_sales AS (
    SELECT
        DATE_FORMAT(created_at, '%Y-%m') AS month,
        SUM(amount) AS revenue
    FROM orders
    GROUP BY month
)
SELECT
    month,
    revenue,
    LAG(revenue)  OVER (ORDER BY month) AS prev_month_revenue,
    LEAD(revenue) OVER (ORDER BY month) AS next_month_revenue,
    revenue - LAG(revenue) OVER (ORDER BY month) AS mom_change  -- Month over Month
FROM monthly_sales;

-- 결과:
-- +---------+---------+--------------------+--------------------+------------+
-- | month   | revenue | prev_month_revenue | next_month_revenue | mom_change |
-- +---------+---------+--------------------+--------------------+------------+
-- | 2024-01 |  15000  |        NULL        |       14000        |    NULL    |
-- | 2024-02 |  14000  |        15000       |        NULL        |   -1000    |
-- +---------+---------+--------------------+--------------------+------------+
```

---

### NTILE / PERCENT_RANK / CUME_DIST

```sql
-- NTILE(n): 전체를 n개의 버킷으로 분할 (사분위수 등)
SELECT
    name,
    salary,
    NTILE(4) OVER (ORDER BY salary DESC) AS quartile  -- 4분위
FROM employees;

-- quartile=1: 상위 25%, quartile=4: 하위 25%

-- PERCENT_RANK(): 0~1 사이의 상대적 순위 비율
-- (rank - 1) / (total_rows - 1)
SELECT
    name,
    salary,
    ROUND(PERCENT_RANK() OVER (ORDER BY salary), 2) AS pct_rank
FROM employees;

-- CUME_DIST(): 누적 분포 (현재 값 이하의 비율)
SELECT
    name,
    salary,
    ROUND(CUME_DIST() OVER (ORDER BY salary), 2) AS cumulative_dist
FROM employees;
```

---

### FIRST_VALUE / LAST_VALUE

```sql
-- 각 부서에서 가장 먼저 입사한 직원과 최근 입사한 직원의 이름을 함께 표시
SELECT
    name,
    dept,
    hire_date,
    FIRST_VALUE(name) OVER (
        PARTITION BY dept ORDER BY hire_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS first_hire,
    LAST_VALUE(name) OVER (
        PARTITION BY dept ORDER BY hire_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS last_hire
FROM employees;
```

---

## 실전 예시 (Practical Examples)

### 복잡한 분석 쿼리

```sql
-- 실전 1: 월별 매출과 전월 대비 성장률 + 누적 매출
WITH monthly AS (
    SELECT
        DATE_FORMAT(created_at, '%Y-%m') AS month,
        SUM(amount) AS revenue
    FROM orders
    GROUP BY month
)
SELECT
    month,
    revenue,
    LAG(revenue) OVER (ORDER BY month)  AS prev_revenue,
    ROUND(
        (revenue - LAG(revenue) OVER (ORDER BY month)) * 100.0
        / LAG(revenue) OVER (ORDER BY month),
        2
    ) AS growth_rate_pct,
    SUM(revenue) OVER (ORDER BY month)  AS cumulative_revenue
FROM monthly;

-- 실전 2: 각 부서에서 급여 상위 30% 직원 추출
WITH ranked AS (
    SELECT
        *,
        PERCENT_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS pct_rank
    FROM employees
)
SELECT name, dept, salary
FROM ranked
WHERE pct_rank <= 0.3;

-- 실전 3: 연속된 날짜 그룹 찾기 (섬 문제 / Island Problem)
-- 각 사용자의 연속 로그인 기간 그룹화
WITH login_data AS (
    SELECT user_id, login_date,
           ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) AS rn
    FROM user_logins
),
grouped AS (
    SELECT user_id, login_date,
           DATE_SUB(login_date, INTERVAL rn DAY) AS grp  -- 연속이면 같은 값
    FROM login_data
)
SELECT
    user_id,
    MIN(login_date) AS streak_start,
    MAX(login_date) AS streak_end,
    COUNT(*)        AS streak_length
FROM grouped
GROUP BY user_id, grp
ORDER BY user_id, streak_start;

-- 실전 4: N번째 최대값 찾기
-- 각 부서의 2번째로 높은 급여
WITH ranked AS (
    SELECT
        dept,
        salary,
        DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT dept, salary AS second_highest_salary
FROM ranked
WHERE rnk = 2;
```

### GROUP BY vs 윈도우 함수 비교

```sql
-- 목표: 각 직원의 급여와 소속 부서 평균 급여를 함께 보여주기

-- [방법 1: GROUP BY + JOIN] - 복잡하고 행이 줄었다 늘어남
SELECT e.name, e.salary, g.avg_salary
FROM employees e
JOIN (
    SELECT dept, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY dept
) g ON e.dept = g.dept;

-- [방법 2: 윈도우 함수] - 간결하고 명확
SELECT
    name,
    salary,
    AVG(salary) OVER (PARTITION BY dept) AS dept_avg_salary
FROM employees;
```

---

## 면접 포인트 (Interview Points)

### Q1. 서브쿼리 종류 3가지를 설명하라

```
1. 스칼라 서브쿼리:
   - 단일 값(1행 1열) 반환
   - SELECT 절, WHERE 절에서 사용
   - 각 행마다 실행됨 (성능 주의)

2. 인라인 뷰:
   - FROM 절에서 사용
   - 가상 테이블처럼 동작
   - CTE로 대체 가능 (가독성 향상)

3. 상관 서브쿼리:
   - 외부 쿼리의 컬럼을 참조
   - 외부 쿼리 행마다 서브쿼리 실행 (N번 실행)
   - 성능 이슈 있으면 JOIN으로 변환 검토
```

### Q2. RANK와 DENSE_RANK의 차이는?

```
RANK:        동점 시 같은 순위, 다음 순위를 건너뜀
             1위, 2위, 2위, 4위 (3위 없음)

DENSE_RANK:  동점 시 같은 순위, 다음 순위는 연속
             1위, 2위, 2위, 3위

사용 기준:
- 전체 N명 중 몇 번째인지 중요하면: RANK
- 실제 등급(1등급, 2등급)이 중요하면: DENSE_RANK
- 단순 번호 매기기: ROW_NUMBER
```

### Q3. PARTITION BY와 GROUP BY의 차이는?

```
GROUP BY:
- 집계 후 행이 줄어듦 (그룹당 1행)
- 집계 컬럼만 SELECT 가능

PARTITION BY (윈도우 함수):
- 집계해도 행이 유지됨
- 모든 컬럼 SELECT 가능
- 각 행에 집계값이 추가됨

예:
GROUP BY dept -> 부서별 1행씩
PARTITION BY dept -> 모든 직원 행 유지, 각 행에 부서 집계값 추가
```

### Q4. LAG/LEAD 실제 사용 예시는?

```
1. 전월 대비 매출 증감: revenue - LAG(revenue) OVER (ORDER BY month)
2. 로그인 세션 분석: 이전 로그아웃과 현재 로그인 시간 차이
3. 주식 가격 변화: 전일 종가 대비 등락
4. 직원 승진 분석: 이전 직급과 현재 직급 비교
```

---

## 더 공부할 개념 (Further Study)

- **CTE (Common Table Expression)**: WITH 절로 복잡한 쿼리를 단계별로 분리
- **재귀 CTE (Recursive CTE)**: 계층 구조 데이터 조회 (카테고리 트리, 조직도)
- **프레임 절 (ROWS vs RANGE)**: 이동 평균, 이동 합계 계산 시 프레임 범위 차이
- **PIVOT / UNPIVOT**: 행을 열로, 열을 행으로 변환하는 집계 기법
