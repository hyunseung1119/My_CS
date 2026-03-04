# 쿼리 최적화 (Query Optimization)

> **한 줄 정의**: 쿼리 최적화는 SQL 실행 속도를 높이기 위해 실행계획을 분석하고,
> 인덱스 활용, N+1 문제 해결, 적절한 페이지네이션 방식 선택,
> 샤딩과 레플리케이션을 통해 데이터베이스 전체 성능을 개선하는 과정이다.

---

## 핵심 개념 (Core Concepts)

### 쿼리 실행 흐름 (Query Execution Flow)

```
SQL 쿼리가 실행되는 과정:

  사용자 SQL
      |
      v
 +----------+
 |  Parser  |  문법 검사, AST(추상 구문 트리) 생성
 +----------+
      |
      v
 +----------+
 | Optimizer|  여러 실행 계획 생성 -> 비용(Cost) 계산 -> 최적 계획 선택
 +----------+  (통계 정보, 인덱스 유무, 행 수 등 활용)
      |
      v
 +----------+
 | Executor |  선택된 실행 계획에 따라 데이터 읽기/쓰기
 +----------+
      |
      v
 +---------------+
 | Storage Engine|  실제 디스크/메모리에서 데이터 읽기
 | (InnoDB 등)   |
 +---------------+
      |
      v
    결과 반환

옵티마이저(Optimizer)의 선택 기준:
- 테이블의 행 수 (통계 정보)
- 인덱스의 선택도 (Selectivity)
- 예상 I/O 비용
- CPU 비용
```

---

## 실행계획 읽기 (Reading Execution Plan)

### EXPLAIN 기본 사용법

```sql
-- 실행계획 확인
EXPLAIN SELECT * FROM orders WHERE user_id = 1 AND status = 'paid';

-- 더 자세한 정보 (MySQL 8.0+)
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 1;

-- 포맷 옵션 (JSON 형식으로 더 많은 정보)
EXPLAIN FORMAT=JSON SELECT * FROM orders WHERE user_id = 1;
```

### EXPLAIN 출력 컬럼 해석

```
출력 예시:
+----+-------------+--------+-------+-------------------+------------------+--------+------+-------+-------------+
| id | select_type | table  | type  | possible_keys     | key              | key_len| ref  | rows  | Extra       |
+----+-------------+--------+-------+-------------------+------------------+--------+------+-------+-------------+
|  1 | SIMPLE      | orders | ref   | idx_user,idx_comp | idx_comp         |  4     | const|  150  | Using where |
|  1 | SIMPLE      | users  | eq_ref| PRIMARY           | PRIMARY          |  4     | ...  |    1  | NULL        |
+----+-------------+--------+-------+-------------------+------------------+--------+------+-------+-------------+

각 컬럼 설명:

id:          쿼리 실행 순서 (높은 번호 먼저 실행)
             같은 id는 위에서 아래로 실행

select_type: SIMPLE        - 서브쿼리/UNION 없는 단순 SELECT
             PRIMARY       - 가장 외부 SELECT
             SUBQUERY      - FROM 절 외 서브쿼리
             DERIVED       - FROM 절 서브쿼리 (인라인 뷰)
             UNION         - UNION의 두 번째 이후 SELECT

type:        [성능 좋음] -> [성능 나쁨]
             system > const > eq_ref > ref > range > index > ALL

possible_keys: 사용 가능한 인덱스 후보
key:           실제 선택된 인덱스 (NULL이면 인덱스 미사용)
key_len:       사용된 인덱스 길이 (복합 인덱스에서 몇 컬럼 사용됐는지 추정)
rows:          예상 읽을 행 수 (추정치, 실제와 다를 수 있음)

Extra:       Using index     - 커버링 인덱스 (테이블 조회 불필요)
             Using where     - 인덱스 후 WHERE 필터링 추가
             Using filesort  - 정렬 시 추가 작업 (ORDER BY 최적화 필요)
             Using temporary - 임시 테이블 사용 (GROUP BY, DISTINCT 등)
             Using join buffer - 조인 버퍼 사용 (조인 컬럼 인덱스 없음)
```

### 실행계획 분석 실습

```sql
-- 문제 쿼리 발견
EXPLAIN
SELECT u.name, COUNT(o.id) AS order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.created_at >= '2024-01-01'
GROUP BY u.id, u.name
ORDER BY order_count DESC;

-- 출력에서 확인해야 할 것:
-- 1. type: ALL이 있으면 Full Scan -> 인덱스 추가 검토
-- 2. Extra: Using filesort -> ORDER BY 컬럼에 인덱스 검토
-- 3. Extra: Using temporary -> GROUP BY 최적화 검토
-- 4. rows: 너무 많은 행을 읽는 테이블 -> WHERE 조건 개선

-- 개선 후 비교
CREATE INDEX idx_users_created ON users (created_at);
CREATE INDEX idx_orders_user   ON orders (user_id);

EXPLAIN
SELECT u.name, COUNT(o.id) AS order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.created_at >= '2024-01-01'
GROUP BY u.id, u.name
ORDER BY order_count DESC;
-- type: range (created_at 인덱스 사용), ref (user_id 인덱스 사용) 확인
```

---

## N+1 문제 (N+1 Problem)

```
ORM(Object-Relational Mapper) 환경에서 흔히 발생하는 성능 문제.
1번의 쿼리로 N개의 부모 레코드를 가져온 후,
각 레코드에 대해 N번의 추가 쿼리를 실행하는 패턴.

문제 시나리즈: 모든 주문과 각 주문의 사용자 이름 조회

[N+1 발생]
쿼리 1: SELECT * FROM orders LIMIT 100;  -- 100개 주문 조회
쿼리 2: SELECT * FROM users WHERE id = 1; -- 주문1 사용자
쿼리 3: SELECT * FROM users WHERE id = 2; -- 주문2 사용자
쿼리 4: SELECT * FROM users WHERE id = 1; -- 주문3 사용자 (중복!)
...
쿼리 101: SELECT * FROM users WHERE id = N;

총 101번의 쿼리 실행! (1 + 100)

[해결 방법 1: JOIN으로 한 번에 조회]
쿼리 1: SELECT o.*, u.name
        FROM orders o
        JOIN users u ON o.user_id = u.id
        LIMIT 100;

총 1번의 쿼리!

[해결 방법 2: IN 절로 일괄 조회]
쿼리 1: SELECT * FROM orders LIMIT 100;  -- 100개 주문
쿼리 2: SELECT * FROM users WHERE id IN (1, 2, 3, ...);  -- 관련 사용자 일괄

총 2번의 쿼리! (N+1 -> 1+1)

시각화:
N+1 문제:              최적화 후:
[Order 조회]           [Order + User JOIN]
    |                      |
+---+---+            +-----+-----+
|   |   |            |           |
[U1][U2][U3]...      [결과 한번에]
(N번 추가 쿼리)       (1번 쿼리)
```

```sql
-- ORM(TypeORM 예시)에서 N+1 발생
// N+1 발생 코드
const orders = await orderRepository.find();
for (const order of orders) {
    const user = await userRepository.findOne(order.userId);  // N번 실행!
    console.log(user.name, order.amount);
}

// 해결 1: Eager Loading (JOIN)
const orders = await orderRepository.find({
    relations: ['user']  // LEFT JOIN으로 한 번에 로드
});

// 해결 2: 배치 로딩
const orders = await orderRepository.find();
const userIds = [...new Set(orders.map(o => o.userId))];
const users = await userRepository.findByIds(userIds);  // IN 절 1번
const userMap = Object.fromEntries(users.map(u => [u.id, u]));

for (const order of orders) {
    const user = userMap[order.userId];  // 메모리에서 O(1) 조회
}

-- 순수 SQL로 N+1 해결
-- [N+1 발생 SQL 패턴]
SELECT * FROM orders LIMIT 100;
-- 루프에서:
SELECT * FROM users WHERE id = ?;  -- 100번 반복

-- [해결: JOIN]
SELECT o.id, o.amount, o.status, u.name, u.email
FROM orders o
JOIN users u ON o.user_id = u.id
LIMIT 100;
```

---

## 페이지네이션 (Pagination)

### Offset 기반 페이지네이션

```sql
-- 전통적인 방법: LIMIT + OFFSET
SELECT * FROM posts ORDER BY created_at DESC LIMIT 20 OFFSET 0;   -- 1페이지
SELECT * FROM posts ORDER BY created_at DESC LIMIT 20 OFFSET 20;  -- 2페이지
SELECT * FROM posts ORDER BY created_at DESC LIMIT 20 OFFSET 40;  -- 3페이지
SELECT * FROM posts ORDER BY created_at DESC LIMIT 20 OFFSET 200; -- 11페이지

-- 문제점 시각화:
OFFSET 200이면 DB 내부에서:
  1. 200 + 20 = 220개 행을 읽음
  2. 처음 200개는 버림
  3. 나머지 20개만 반환
  -> 뒤 페이지로 갈수록 읽는 행 수 증가 -> O(offset) 성능

OFFSET 1,000,000 이면:
  1,000,020개 행을 읽고 처음 1백만 개를 버림! (매우 느림)

장점: 구현 단순, 특정 페이지로 바로 이동 가능
단점: 뒤 페이지 성능 저하, 중간에 데이터 삽입/삭제 시 데이터 누락/중복
```

### Cursor 기반 페이지네이션 (Keyset Pagination)

```sql
-- 커서 기반 방법: 마지막으로 본 항목의 ID/날짜를 기준으로 다음 페이지

-- 1페이지 (처음)
SELECT id, title, created_at
FROM posts
ORDER BY created_at DESC, id DESC
LIMIT 20;
-- -> 마지막 행: created_at = '2024-01-15 10:30:00', id = 1234

-- 2페이지 (cursor 사용)
SELECT id, title, created_at
FROM posts
WHERE (created_at, id) < ('2024-01-15 10:30:00', 1234)
   -- 또는 날짜+ID 복합 비교
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- 동작 원리:
+------+------+------+------+------+------+------+
| p100 | p99  | p98  | p97  | ... | p81  | p80  |  <- 1페이지 (20개)
+------+------+------+------+------+------+------+
                                          ^
                                       cursor
+------+------+------+------+------+------+------+
| p79  | p78  | p77  | ... | p61  | p60  |       <- 2페이지 (cursor 이후)
+------+------+------+------+------+------+------+

장점: 어느 페이지든 일정한 성능 O(log n)
      데이터 삽입/삭제에도 안정적

단점: 특정 페이지로 바로 이동 불가 (이전 커서 필요)
      복잡한 정렬 조건에서 구현 어려움

Offset vs Cursor 선택 기준:
+------------------+-------------------+
| Offset 사용      | Cursor 사용       |
+------------------+-------------------+
| 페이지 번호 UI   | 무한 스크롤 UI    |
| 데이터 변경 적음  | 실시간 데이터     |
| 소량 데이터       | 대용량 데이터     |
| 관리자 페이지     | 사용자 피드       |
+------------------+-------------------+
```

```sql
-- 실전 Cursor 페이지네이션 API 구현
-- 요청: GET /api/posts?cursor=eyJpZCI6MTIzNH0&limit=20

-- cursor 디코딩: {"id": 1234, "created_at": "2024-01-15T10:30:00"}

SELECT
    id, title, content, created_at,
    -- 다음 페이지 커서 생성을 위한 값
    CONCAT(created_at, '__', id) AS cursor_value
FROM posts
WHERE (created_at < '2024-01-15 10:30:00')
   OR (created_at = '2024-01-15 10:30:00' AND id < 1234)
ORDER BY created_at DESC, id DESC
LIMIT 21  -- 1개 더 가져와서 다음 페이지 존재 여부 확인
;

-- 21개 조회됐으면 hasNextPage=true, 마지막 항목은 잘라서 반환
```

---

## 쿼리 캐싱 (Query Caching)

```
캐싱 계층 구조:

[클라이언트]
    |
    v
[CDN 캐시]         정적 자원, API 응답 캐시 (수분~수시간)
    |
    v
[애플리케이션 캐시]  Redis, Memcached
    |              - 조회 결과 캐시
    v              - 세션, 토큰
[DB 버퍼 풀]        InnoDB Buffer Pool
    |              - 자주 쓰는 페이지를 메모리에
    v
[디스크]

캐시 패턴:

1. Cache-Aside (Look-Aside)
   가장 일반적인 패턴

   READ:                          WRITE:
   클라이언트                      클라이언트
       |                              |
       v                              v
   [캐시 조회]                    [DB에 쓰기]
       |                              |
    Hit: 반환                     [캐시 삭제]
    Miss: DB 조회 -> 캐시 저장

2. Write-Through
   쓰기 시 DB와 캐시 동시 업데이트
   캐시 일관성 높음, 쓰기 지연 발생

3. Write-Behind (Write-Back)
   캐시에 먼저 쓰고, 나중에 DB에 반영
   쓰기 성능 높음, 데이터 유실 위험
```

```sql
-- 쿼리 캐싱 실전 패턴 (Node.js + Redis)

-- 캐시 키 설계:
-- posts:list:page:1:limit:20
-- user:1:orders:status:paid
-- product:laptop1:detail

// Cache-Aside 구현 예시 (의사 코드)
async function getProductDetail(productId) {
    const cacheKey = `product:${productId}:detail`;

    // 1. 캐시 확인
    const cached = await redis.get(cacheKey);
    if (cached) {
        return JSON.parse(cached);  // 캐시 히트
    }

    // 2. DB 조회
    const product = await db.query(
        'SELECT * FROM products WHERE id = ?',
        [productId]
    );

    // 3. 캐시 저장 (TTL: 10분)
    await redis.setEx(cacheKey, 600, JSON.stringify(product));

    return product;
}

// 캐시 무효화 (상품 수정 시)
async function updateProduct(productId, data) {
    await db.query('UPDATE products SET ... WHERE id = ?', [productId]);
    await redis.del(`product:${productId}:detail`);  // 캐시 삭제
}

-- DB 레벨 쿼리 캐시 (MySQL 8.0 이전)
-- MySQL 8.0부터 Query Cache 제거됨 (동시성 문제, 잠금 병목)
-- 현재는 애플리케이션 레벨 캐시 권장
```

---

## 샤딩 (Sharding)

```
수평 파티셔닝(Horizontal Partitioning):
데이터를 여러 서버에 분산하여 저장

샤딩 vs 레플리케이션:
  샤딩:      다른 데이터를 다른 서버에 (분산 저장)
  레플리케이션: 같은 데이터를 여러 서버에 (복제 저장)

샤딩 방식:

1. 범위 기반 샤딩 (Range-based Sharding)
   +-----------+-----------+-----------+
   |  Shard 1  |  Shard 2  |  Shard 3  |
   |  id 1-    |  id 1001- |  id 2001- |
   |    1000   |    2000   |    3000   |
   +-----------+-----------+-----------+
   장점: 범위 쿼리 효율적
   단점: 핫스팟 (최근 데이터가 특정 샤드에 몰림)

2. 해시 기반 샤딩 (Hash-based Sharding)
   shard_id = user_id % 3
   user_id=1 -> 1%3=1 -> Shard 1
   user_id=2 -> 2%3=2 -> Shard 2
   user_id=3 -> 3%3=0 -> Shard 0

   +-----------+-----------+-----------+
   |  Shard 0  |  Shard 1  |  Shard 2  |
   |  id: 3,6,9|  id: 1,4,7|  id: 2,5,8|
   +-----------+-----------+-----------+
   장점: 균등 분산
   단점: 샤드 추가 시 대규모 재분배 필요
         범위 쿼리 비효율 (여러 샤드 조회)

3. 디렉토리 기반 샤딩 (Directory-based Sharding)
   별도의 샤드 맵 테이블로 관리
   user_id -> shard 매핑을 DB에 저장
   유연하지만 샤드 맵 자체가 병목 가능

샤딩의 문제점:
  - 크로스-샤드 조인 불가
  - 분산 트랜잭션 어려움
  - 운영 복잡도 증가
  - 리샤딩(Resharding) 어려움

일관성 해싱 (Consistent Hashing) - 해시 샤딩의 개선:
  Ring(원) 위에 샤드를 배치
  샤드 추가/제거 시 일부 데이터만 이동

     0
     |
  Shard A (0-89)
     |
    90
     |
  Shard B (90-179)
     |
    180
     |
  Shard C (180-359)
     |
   360 (=0)

  Key의 해시값으로 Ring에서 위치를 찾아 다음 샤드에 저장
```

---

## 레플리케이션 (Replication)

```
같은 데이터를 여러 서버에 복제하여 가용성과 읽기 성능을 향상

Master-Slave (Primary-Replica) 구조:

   +----------+
   |  Master  |  모든 쓰기(INSERT/UPDATE/DELETE) 처리
   | (Primary)|
   +----------+
       |
    Binlog 복제 (Binary Log)
   /   |    \
  /    |     \
+------+ +------+ +------+
|Slave1| |Slave2| |Slave3|  읽기(SELECT) 처리
|(Repl)| |(Repl)| |(Repl)|  (읽기 부하 분산)
+------+ +------+ +------+

읽기/쓰기 분리 (Read/Write Splitting):
  쓰기:  app -> Master
  읽기:  app -> Slave (라운드 로빈으로 분산)

동기 vs 비동기 복제:
+----------+----------------------------------+----------------------------------+
| 방식      | 동기 (Synchronous)                | 비동기 (Asynchronous)             |
+----------+----------------------------------+----------------------------------+
| 방식      | COMMIT 시 Slave도 확인 후 응답    | COMMIT 후 Slave에 비동기 전송     |
+----------+----------------------------------+----------------------------------+
| 일관성    | 강한 일관성                       | 최종 일관성                       |
+----------+----------------------------------+----------------------------------+
| 성능      | 느림 (Slave 응답 대기)            | 빠름                              |
+----------+----------------------------------+----------------------------------+
| 데이터   | 손실 없음                         | Master 장애 시 일부 손실 가능     |
| 손실     |                                  |                                   |
+----------+----------------------------------+----------------------------------+

레플리케이션 지연 (Replication Lag):
  Master에 쓰고 바로 Slave에서 읽으면 아직 복제가 안 됐을 수 있음
  -> 중요한 읽기는 Master에서 (예: 결제 후 결과 조회)
  -> 일반 조회는 Slave에서

Failover (장애 복구):
  Master 장애 시 Slave 중 하나를 새 Master로 승격
  -> 자동: MySQL Orchestrator, ProxySQL, AWS RDS Multi-AZ
```

---

## 실전 최적화 체크리스트

```
1단계: 문제 쿼리 발견
   - slow_query_log 활성화 (long_query_time = 1초)
   - 애플리케이션 APM (Application Performance Monitoring)
   - SHOW PROCESSLIST로 현재 실행 중인 쿼리 확인

2단계: 실행계획 분석
   - EXPLAIN으로 type, key, rows, Extra 확인
   - type: ALL이면 Full Scan -> 인덱스 추가
   - Extra: Using filesort -> ORDER BY + 인덱스
   - Extra: Using temporary -> GROUP BY 최적화

3단계: 인덱스 최적화
   - WHERE, JOIN ON, ORDER BY 컬럼에 인덱스
   - 복합 인덱스 순서 최적화 (선택도 높은 컬럼 먼저)
   - 불필요한 인덱스 제거

4단계: 쿼리 구조 개선
   - SELECT * -> 필요한 컬럼만 명시
   - N+1 -> JOIN 또는 IN 절로 일괄 조회
   - 서브쿼리 -> JOIN 또는 CTE로 변환
   - OFFSET 페이지네이션 -> Cursor 방식으로

5단계: 캐싱
   - Redis로 자주 조회되는 데이터 캐시
   - 읽기/쓰기 패턴에 맞는 캐시 전략 선택

6단계: 인프라
   - 읽기 부하: Replica 추가 + Read/Write Split
   - 쓰기 부하: 샤딩 검토
   - 연결 수: Connection Pool 최적화
```

---

## 실전 예시 (Practical Examples)

### 느린 쿼리 최적화 실습

```sql
-- 시나리오: 게시물 목록 조회가 느림
-- 원본 쿼리 (문제 있음)
SELECT p.*, u.name AS author_name, COUNT(c.id) AS comment_count
FROM posts p
JOIN users u ON p.user_id = u.id
LEFT JOIN comments c ON p.id = c.post_id
WHERE p.status = 'published'
  AND p.created_at >= DATE_SUB(NOW(), INTERVAL 30 DAY)
GROUP BY p.id
ORDER BY p.created_at DESC
LIMIT 20 OFFSET 1000;  -- 51페이지

-- 문제 분석:
-- 1. OFFSET 1000 -> 1020행 읽고 1000개 버림
-- 2. LEFT JOIN comments + COUNT -> 매 쿼리마다 집계
-- 3. 인덱스가 없으면 Full Scan

-- EXPLAIN 실행:
EXPLAIN [위 쿼리];
-- type: ALL (posts 테이블 Full Scan)
-- Extra: Using filesort, Using temporary

-- 해결책 1: 인덱스 추가
CREATE INDEX idx_posts_status_created ON posts (status, created_at);
-- (status='published' AND created_at >= ?) 조건에 최적화

-- 해결책 2: Cursor 페이지네이션
SELECT p.id, p.title, p.created_at, u.name AS author_name,
       p.comment_count  -- 반정규화: 댓글 수를 posts에 저장
FROM posts p
JOIN users u ON p.user_id = u.id
WHERE p.status = 'published'
  AND p.created_at >= DATE_SUB(NOW(), INTERVAL 30 DAY)
  AND (p.created_at, p.id) < ('2024-01-15 10:00:00', 5678)  -- cursor
ORDER BY p.created_at DESC, p.id DESC
LIMIT 20;

-- 해결책 3: 댓글 수 반정규화 (별도 집계 제거)
ALTER TABLE posts ADD COLUMN comment_count INT DEFAULT 0;

-- 댓글 작성 시 트리거 또는 애플리케이션에서 업데이트
UPDATE posts SET comment_count = comment_count + 1 WHERE id = ?;

-- 해결책 4: 커버링 인덱스로 최적화
CREATE INDEX idx_posts_cover ON posts (status, created_at, id, user_id, title, comment_count);
-- SELECT에 필요한 컬럼이 모두 인덱스에 있으면 테이블 조회 불필요
```

### 연결 풀 최적화 (Connection Pool)

```
DB 연결은 비용이 크다:
  TCP 연결 + 인증 + 세션 초기화 = 수십~수백 ms

Connection Pool:
  미리 연결을 만들어두고 재사용

+-------------------+
| Connection Pool   |
| +---+ +---+ +---+ |
| |연결| |연결| |연결| |
| | 1 | | 2 | | 3 | |
| +---+ +---+ +---+ |
|  [사용중] [대기] [대기]|
+-------------------+

최적 풀 사이즈 공식 (경험칙):
  pool_size = (core_count * 2) + effective_spindle_count

PostgreSQL 권장:
  pool_size = number_of_cores * 2

과도한 연결의 문제:
  MySQL 기본 max_connections = 151
  연결당 메모리 사용 (256KB ~ 몇 MB)
  컨텍스트 스위칭 오버헤드

-- HikariCP 설정 예시 (Java/Spring)
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000  // 30초
spring.datasource.hikari.idle-timeout=600000       // 10분
spring.datasource.hikari.max-lifetime=1800000      // 30분
```

---

## 면접 포인트 (Interview Points)

### Q1. N+1 문제가 무엇이고 어떻게 해결하는가?

```
N+1 문제:
N개의 레코드를 조회하기 위해 1개의 쿼리 + N개의 추가 쿼리가 실행되는 문제.
ORM 사용 시 자주 발생 (Lazy Loading).

해결 방법:
1. JOIN: 한 번의 쿼리로 관련 데이터 함께 조회
2. IN 절: user_id IN (1, 2, 3, ...) 으로 일괄 조회
3. ORM Eager Loading: `relations: ['user']`, `.include(:user)`
4. GraphQL DataLoader: 요청 배치(batch) 처리

실무 팁:
"쿼리 로그를 활성화하고 실제 실행되는 쿼리 수를 모니터링한다.
N개의 쿼리가 반복되는 패턴이 보이면 N+1 의심."
```

### Q2. Offset 페이지네이션 vs Cursor 페이지네이션 비교

```
Offset:
- 구현 단순, 특정 페이지 직접 이동 가능
- 대용량에서 느림: OFFSET N = N행을 읽고 버림
- 데이터 변경 시 페이지 불안정 (중복/누락)

Cursor:
- 어느 페이지든 O(log n) 일정한 성능
- 데이터 변경에 안정적
- 특정 페이지 직접 이동 불가, 구현 복잡

선택:
- 관리자 게시판, 소량 데이터: Offset
- 무한 스크롤, 대용량, 실시간 데이터: Cursor
```

### Q3. 샤딩과 레플리케이션의 차이는?

```
샤딩 (Sharding):
- 데이터를 분할해서 다른 서버에 저장 (수평 파티셔닝)
- 목적: 쓰기 성능 확장, 대용량 데이터 저장
- 문제: 크로스-샤드 쿼리, 재샤딩, 운영 복잡도

레플리케이션 (Replication):
- 같은 데이터를 여러 서버에 복제
- 목적: 읽기 성능 확장, 고가용성(HA), 장애 복구
- 문제: 복제 지연, 쓰기는 여전히 Master 하나

함께 사용:
- 각 샤드에 Master + Replica 구성
- 쓰기는 샤드별 Master, 읽기는 샤드별 Replica로 분산
```

### Q4. EXPLAIN에서 가장 먼저 확인해야 할 것은?

```
1. type 컬럼: ALL이 있으면 Full Scan -> 즉시 인덱스 검토
2. rows 컬럼: 예상 읽을 행 수 -> 많으면 조건 최적화
3. Extra 컬럼:
   - Using filesort: ORDER BY 최적화 필요
   - Using temporary: GROUP BY/DISTINCT 최적화 필요
4. key 컬럼: NULL이면 인덱스 미사용

"type=ALL + rows=수백만이면 반드시 개선해야 한다."
```

---

## 더 공부할 개념 (Further Study)

- **파티셔닝 (Partitioning)**: 단일 DB 내에서 테이블을 물리적으로 분할 (Range, List, Hash)
- **읽기/쓰기 분리 (CQRS)**: 명령(Command)과 조회(Query)를 다른 모델로 분리하는 패턴
- **데이터베이스 커넥션 프록시**: ProxySQL, pgBouncer로 연결 풀링 및 라우팅 관리
- **변경 데이터 캡처 (CDC)**: Debezium으로 DB 변경사항을 스트리밍하는 패턴
