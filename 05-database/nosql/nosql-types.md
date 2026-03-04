# NoSQL

> **한 줄 정의**: NoSQL(Not Only SQL)은 관계형 모델을 따르지 않는 데이터베이스의 총칭으로,
> 대용량, 비정형 데이터, 높은 확장성이 요구되는 환경에서 RDBMS의 한계를 극복하기 위해 사용된다.

---

## 핵심 개념 (Core Concepts)

### NoSQL 등장 배경

```
RDBMS의 한계:
+----------------------------------------+
| 수직 확장 (Scale Up)의 한계             |
| -> 더 좋은 서버 = 비용 기하급수적 증가    |
+----------------------------------------+
| 엄격한 스키마로 인한 유연성 부족          |
| -> 컬럼 추가 = ALTER TABLE (대용량 부담) |
+----------------------------------------+
| JOIN, 트랜잭션의 성능 오버헤드            |
| -> 수십억 행의 테이블에서 JOIN은 병목     |
+----------------------------------------+
| 비정형 데이터 처리 어려움                |
| -> JSON, 그래프, 시계열 등               |
+----------------------------------------+

NoSQL의 해결 방향:
- 수평 확장 (Scale Out): 서버를 여러 대로 분산
- 유연한 스키마: 스키마리스 또는 동적 스키마
- 특정 데이터 모델 최적화: 사용 목적에 맞는 구조 선택
```

---

## NoSQL 4가지 유형

### 1. Key-Value Store (키-값 저장소) - Redis

```
가장 단순한 구조: 키(Key)로 값(Value)을 저장/조회

구조:
+-----------+------------------------------------------+
|    Key    |                  Value                   |
+-----------+------------------------------------------+
| user:1    | {"name": "홍길동", "age": 30}            |
| session:  | "abc123xyz789..."                         |
| abc123    |                                           |
| counter:  | 1542                                      |
| pageview  |                                           |
| product:  | {"name": "노트북", "price": 1500000}      |
| laptop1   |                                           |
+-----------+------------------------------------------+

Redis 지원 Value 타입:
+----------+---------------------------+-------------------+
| 타입      | 예시                       | 사용 예           |
+----------+---------------------------+-------------------+
| String   | "hello", "123", JSON 문자열| 캐시, 세션       |
| List     | [1, 2, 3, 4, 5]           | 메시지 큐, 피드   |
| Set      | {A, B, C} (중복 없음)      | 태그, 좋아요      |
| ZSet     | {A:1.0, B:2.5, C:3.0}    | 랭킹, 정렬 필요   |
| Hash     | {field1: val1, field2:val2}| 사용자 정보      |
| Bitmap   | 비트 단위 저장              | 출석 체크, DAU    |
+----------+---------------------------+-------------------+
```

```
Redis 동작 방식:
  클라이언트      Redis (인메모리)     디스크
  +---------+   +--------------+   +----------+
  | GET key | ->| 메모리 조회   |   | AOF/RDB  |
  | SET key | ->| 메모리 저장   | ->| 주기 저장 |
  +---------+   +--------------+   +----------+
                 O(1) 속도!
                 마이크로초 단위 응답

주요 특징:
- 인메모리 (In-Memory): 모든 데이터를 RAM에 저장 -> 극도로 빠름
- 만료 시간 (TTL): SET key value EX 3600 (1시간 후 자동 삭제)
- 단일 스레드: 한 번에 하나의 명령만 처리 (원자성 보장)
- Pub/Sub: 메시지 발행/구독 기능

사용 사례:
- 세션 캐시, 페이지 캐시
- 실시간 랭킹 (ZADD, ZRANK)
- 분산 잠금 (SETNX)
- 메시지 큐 (List + LPUSH/RPOP)
- 중복 요청 방지 (SET NX EX)
```

---

### 2. Document Store (문서 저장소) - MongoDB

```
JSON/BSON 형태의 문서(Document)를 저장하는 DB
스키마가 유연하여 문서마다 다른 구조 가능

구조 비교:
RDBMS (고정 스키마)          MongoDB (유연한 스키마)
+----+------+-----+------+   +---------------------------+
| id | name | age | city |   | { _id: 1,                |
+----+------+-----+------+   |   name: "홍길동",          |
|  1 | 홍길동|  30 | 서울  |   |   age: 30,               |
|  2 | 이순신|  45 | 부산  |   |   address: {             |  <- 중첩 문서
+----+------+-----+------+   |     city: "서울",          |
                              |     zip: "04524"          |
                              |   },                      |
                              |   hobbies: ["독서", "운동"]|  <- 배열
                              | }                         |
                              +---------------------------+
                              | { _id: 2,                 |
                              |   name: "이순신",           |
                              |   age: 45                 |
                              |   // address 없어도 됨!    |
                              | }                         |
                              +---------------------------+

MongoDB 계층 구조:
  Database (데이터베이스)
    |
    +-- Collection (컬렉션) = RDBMS의 테이블
          |
          +-- Document (문서) = RDBMS의 행
                |
                +-- Field (필드) = RDBMS의 열
```

```
MongoDB 쿼리 예시:

// 삽입 (Insert)
db.users.insertOne({
    name: "홍길동",
    age: 30,
    address: { city: "서울", zip: "04524" },
    tags: ["개발자", "독서광"]
});

// 조회 (Find) - SQL의 SELECT
db.users.find({ age: { $gte: 25 } });  -- age >= 25
db.users.find({ "address.city": "서울" });  -- 중첩 필드

// 집계 (Aggregation Pipeline)
db.orders.aggregate([
    { $match: { status: "completed" } },    // WHERE
    { $group: {                             // GROUP BY
        _id: "$user_id",
        total: { $sum: "$amount" }
    }},
    { $sort: { total: -1 } },               // ORDER BY
    { $limit: 10 }                          // LIMIT
]);

// 인덱스
db.users.createIndex({ email: 1 });
db.users.createIndex({ age: 1, name: 1 });  // 복합 인덱스
```

---

### 3. Column-Family Store (컬럼 패밀리) - Cassandra

```
HBase, Cassandra 등. 열 지향(Column-Oriented) 방식으로 저장.
대규모 쓰기에 최적화되고 수평 확장이 용이하다.

RDBMS (행 기반 저장):
+------+------+------+------+
| id   | name | age  | email|
+------+------+------+------+
| 1행 전체를 연속으로 디스크에 저장 |
| [1, 홍길동, 30, hong@...] |
+------+------+------+------+

Column-Family (열 기반 저장):
+------+------+------+------+
| id   |  1   |  2   |  3   |  <- id 열 연속 저장
+------+------+------+------+
| name | 홍길동| 이순신| 강감찬|  <- name 열 연속 저장
+------+------+------+------+
| age  |  30  |  45  |  38  |  <- age 열 연속 저장
+------+------+------+------+

이점: 특정 열만 읽을 때 (SELECT name FROM ...) I/O 효율적
      집계 연산 (SUM, AVG 등) 빠름

Cassandra 특징:
- 마스터 없는 링 구조 (Masterless Ring Architecture)
- 모든 노드가 동등 (Peer-to-Peer)
- 선형 확장: 노드 추가 = 성능 선형 증가

              Node1
             /     \
          Node4   Node2    <- 링 구조, 데이터 분산
             \     /
              Node3

- 쓰기 최적화: WAL + MemTable -> SSTable 방식
- CQL (Cassandra Query Language): SQL과 유사
```

```
Cassandra 설계 특징 (RDBMS와 다른 점):

1. 기본키 = Partition Key + Clustering Key
   CREATE TABLE orders (
       user_id    UUID,        -- Partition Key (데이터 분산 기준)
       order_id   TIMEUUID,    -- Clustering Key (파티션 내 정렬)
       amount     DECIMAL,
       status     TEXT,
       PRIMARY KEY (user_id, order_id)  -- (파티션키, 클러스터링키)
   );

2. 쿼리 패턴에 맞게 테이블 설계 (JOIN 없음, 비정규화 권장)
3. 이벤트 로그, IoT 시계열 데이터에 적합
```

---

### 4. Graph Database (그래프 데이터베이스) - Neo4j

```
노드(Node)와 엣지(Edge)로 데이터 간 관계를 표현.
소셜 네트워크, 추천 시스템, 사기 탐지에 적합.

구조:
  (홍길동) ---[팔로우]--> (이순신)
     |                      |
  [좋아요]               [작성]
     |                      |
  (포스트A) <--[리트윗]-- (포스트B)

RDBMS vs Graph DB 관계 조회:

[RDBMS - 친구의 친구 조회]
-- N단계 깊이가 깊어질수록 JOIN이 기하급수적으로 증가
SELECT DISTINCT f2.user_id
FROM friends f1
JOIN friends f2 ON f1.friend_id = f2.user_id
WHERE f1.user_id = 1 AND f2.user_id != 1;

[Neo4j - Cypher 쿼리]
-- 깊이에 무관하게 직관적으로 표현
MATCH (홍길동:Person {name: '홍길동'})-[:FRIEND*2]->(친구의친구:Person)
WHERE 친구의친구 <> 홍길동
RETURN DISTINCT 친구의친구.name;

-- 2단계든 10단계든 쿼리 형태 동일
MATCH path = (홍길동:Person)-[:FRIEND*1..6]->(other:Person)
RETURN path;

Neo4j 사용 사례:
- 소셜 그래프: 팔로우, 친구 관계
- 추천 엔진: "이 상품을 산 사람들이 산 상품"
- 사기 탐지: 의심 계좌 간 자금 흐름 추적
- 지식 그래프: 엔티티 간 관계 표현
```

---

## NoSQL 유형 비교

```
+------------------+----------+-----------+---------------+-----------+
| 항목              | Key-Value| Document  | Column-Family | Graph     |
+------------------+----------+-----------+---------------+-----------+
| 대표 DB           | Redis    | MongoDB   | Cassandra     | Neo4j     |
+------------------+----------+-----------+---------------+-----------+
| 데이터 모델        | Key:Value| JSON 문서  | 행+열 패밀리   | 노드+엣지  |
+------------------+----------+-----------+---------------+-----------+
| 쿼리 방식          | Key로만  | 필드 기반  | 파티션키 기반  | 관계 순회  |
+------------------+----------+-----------+---------------+-----------+
| 스케일링           | 수평     | 수평       | 수평 (우수)   | 제한적     |
+------------------+----------+-----------+---------------+-----------+
| 관계 표현          | 어려움   | 제한적     | 어려움        | 최적       |
+------------------+----------+-----------+---------------+-----------+
| 주요 사용 사례     | 캐시,세션 | 콘텐츠,    | 로그, IoT,   | SNS, 추천  |
|                  |          | 카탈로그   | 시계열       |            |
+------------------+----------+-----------+---------------+-----------+
```

---

## CAP 정리 (CAP Theorem)

```
에릭 브루어(Eric Brewer)가 제안한 분산 시스템의 3가지 속성.
분산 데이터베이스는 이 중 2가지만 동시에 보장할 수 있다.

              [Consistency - 일관성]
              "모든 노드가 동시에 같은 데이터를 본다"
                      /\
                     /  \
                    /    \
                   / CA   \
                  /        \
                 /    CP    \
                /      AP   \
               /------+------\
              /       |       \
  [Availability]   [Partition]  [Tolerance]
  "모든 요청에       "네트워크가
   응답 가능"       나뉘어도 동작"

CAP 2가지 조합의 의미:

+----+------------------------------------------------------+
| CA | 일관성 + 가용성 (단일 서버 RDBMS 환경)                 |
|    | 파티션 발생 시 동작 불가 (분산 시스템에서 비현실적)       |
|    | ex) PostgreSQL (단일 노드)                            |
+----+------------------------------------------------------+
| CP | 일관성 + 파티션 허용 (가용성 희생)                      |
|    | 파티션 발생 시 일부 노드 응답 거부하여 일관성 유지        |
|    | ex) HBase, Zookeeper, Redis (Cluster 모드)           |
+----+------------------------------------------------------+
| AP | 가용성 + 파티션 허용 (일관성 희생)                      |
|    | 파티션 발생 시 응답은 하되 일시적으로 다른 데이터 반환     |
|    | ex) Cassandra, CouchDB, DynamoDB                    |
+----+------------------------------------------------------+

현실: "파티션 없는 분산 시스템은 없다" -> 결국 C와 A 사이의 선택

네트워크 파티션(Partition Tolerance):
  Node1 --- X --- Node2
  (네트워크 단절이 발생해도 시스템이 동작해야 함)
```

---

## BASE vs ACID

```
ACID (RDBMS):                    BASE (NoSQL):
+---------------------------+    +---------------------------+
| Atomicity    (원자성)       |    | Basically Available       |
| - 모두 성공 또는 모두 실패   |    | - 항상 응답은 한다          |
+---------------------------+    | - 오류/지연이 있어도 응답   |
| Consistency  (일관성)       |    +---------------------------+
| - 항상 일관된 상태 유지      |    | Soft state                |
+---------------------------+    | - 상태가 계속 변할 수 있음  |
| Isolation    (격리성)       |    | - 입력 없어도 상태 변화     |
| - 트랜잭션 간 독립           |    +---------------------------+
+---------------------------+    | Eventually consistent      |
| Durability   (지속성)       |    | - 결국에는 일관성 보장      |
| - COMMIT 후 영구 저장        |    | - 즉시는 아니지만 나중엔   |
+---------------------------+    +---------------------------+

최종 일관성 (Eventual Consistency) 예시:
  사용자가 SNS에 글 작성
  -> 즉시 일부 노드에만 저장
  -> 몇 초 후 다른 노드로 복제
  -> 결국 모든 노드가 같은 데이터 보유

  이 사이에 다른 사용자가 읽으면 잠깐 다른 데이터 볼 수 있음
  (Stale Read) -> 허용 가능한 수준인지 비즈니스 판단 필요
```

---

## SQL vs NoSQL 선택 기준

```
SQL(RDBMS)를 선택해야 할 때:
+-----------------------------------------------+
| - 데이터 간 관계가 복잡하고 JOIN이 많이 필요    |
| - 트랜잭션 ACID 보장이 반드시 필요 (금융, 결제) |
| - 데이터 스키마가 명확하고 자주 변경되지 않음    |
| - 복잡한 집계, 분석 쿼리가 많음                |
| - 팀이 SQL에 익숙하고 생태계 활용 가능          |
+-----------------------------------------------+

NoSQL을 선택해야 할 때:
+-----------------------------------------------+
| - 대용량 데이터 + 빠른 수평 확장 필요           |
| - 데이터 구조가 자주 바뀌거나 비정형            |
| - 극도로 낮은 지연시간 (캐시, 실시간)           |
| - 단순한 조회 패턴 (Key 기반 조회)             |
| - 소셜 그래프, 추천 시스템 등 특수 도메인       |
+-----------------------------------------------+

실무에서는 둘 다 함께 사용 (Polyglot Persistence):
                    +------------+
                    | Application|
                    +-----+------+
         +----------+     |      +----------+
         |          v     v      v          |
    +--------+  +-------+  +-------+  +-------+
    |  MySQL |  | Redis |  |MongoDB|  |Elastic|
    | (주문  |  | (캐시  |  |(콘텐츠|  |Search |
    |  결제) |  |  세션) |  |  관리)|  |(검색) |
    +--------+  +-------+  +-------+  +-------+
```

---

## 실전 예시 (Practical Examples)

### Redis 실전 패턴

```
# 세션 저장 (TTL 포함)
SET session:user123 '{"user_id": 1, "role": "admin"}' EX 3600

# 캐시 패턴 (Cache-Aside)
GET product:laptop1
-> NULL 이면: DB에서 읽고 Redis에 SET product:laptop1 '...' EX 600
-> 있으면: Redis에서 바로 반환

# 실시간 랭킹 (Sorted Set)
ZADD leaderboard 15000 "홍길동"
ZADD leaderboard 23000 "이순신"
ZADD leaderboard 8000  "강감찬"

ZREVRANGE leaderboard 0 9 WITHSCORES  # 상위 10명

# 분산 잠금 (Distributed Lock)
SET lock:order_process unique_value NX EX 30
# NX: 없을 때만 SET, EX 30: 30초 후 자동 해제
# 작업 완료 후: DEL lock:order_process

# 중복 방지 (Set 활용)
SADD processed_emails "abc@example.com"
SISMEMBER processed_emails "abc@example.com"  # 1이면 이미 처리
```

### MongoDB 집계 파이프라인

```javascript
// 월별 카테고리별 매출 집계
db.orders.aggregate([
    // 1단계: 완료된 주문만 필터
    { $match: { status: "completed" } },

    // 2단계: 날짜에서 연월 추출
    { $addFields: {
        year_month: { $dateToString: { format: "%Y-%m", date: "$created_at" } }
    }},

    // 3단계: 상품별로 펼치기 (unwind)
    { $unwind: "$items" },

    // 4단계: 그룹화
    { $group: {
        _id: { month: "$year_month", category: "$items.category" },
        total_revenue: { $sum: { $multiply: ["$items.price", "$items.qty"] } },
        order_count: { $sum: 1 }
    }},

    // 5단계: 정렬
    { $sort: { "_id.month": -1, total_revenue: -1 } }
]);
```

---

## 면접 포인트 (Interview Points)

### Q1. CAP 정리를 설명하고 Cassandra는 어디에 속하는가?

```
CAP 정리: 분산 시스템에서 Consistency(일관성), Availability(가용성),
Partition Tolerance(파티션 허용) 세 가지를 동시에 보장할 수 없다.

Cassandra: AP 시스템
- 파티션 발생 시에도 모든 노드가 응답 (Availability 유지)
- 대신 일시적으로 다른 데이터를 반환할 수 있음 (Eventual Consistency)
- 복제 팩터(Replication Factor)와 일관성 수준(Consistency Level)으로 조절 가능
  예: QUORUM 설정으로 CP에 가깝게, ONE 설정으로 AP에 가깝게
```

### Q2. ACID vs BASE의 차이는?

```
ACID: 강한 일관성 보장, 트랜잭션 중심, 분산 환경에서 성능 저하
BASE: 최종 일관성, 가용성 우선, 분산 환경에서 높은 성능

선택 기준:
- 은행 이체, 결제: ACID 필수
- SNS 좋아요, 조회수: BASE 허용 (잠깐 다른 수치여도 무방)
```

### Q3. Redis가 빠른 이유는?

```
1. 인메모리: 디스크 I/O 없음 (RAM 접근은 디스크의 수십만 배 빠름)
2. 단순한 자료구조: 복잡한 JOIN, 파싱 없음
3. 단일 스레드: 컨텍스트 스위칭 없음, 락 불필요
4. I/O 멀티플렉싱: 비동기적으로 여러 연결 처리 (이벤트 루프)
5. 최적화된 프로토콜: RESP (Redis Serialization Protocol) 단순하고 빠름
```

### Q4. SQL vs NoSQL 선택 기준을 말하라

```
SQL 선택: 복잡한 관계, 트랜잭션 필요, 명확한 스키마, 분석 쿼리 많음
NoSQL 선택: 대용량 쓰기, 수평 확장, 유연한 스키마, 특수 데이터 모델

"은행 시스템은 ACID가 필수이므로 PostgreSQL,
상품 카탈로그는 스키마가 자주 바뀌므로 MongoDB,
세션과 캐시는 속도가 최우선이므로 Redis를 사용합니다."
```

---

## 더 공부할 개념 (Further Study)

- **PACELC 모델**: CAP의 확장 버전, 파티션 없을 때도 Latency vs Consistency 트레이드오프
- **벡터 클록 (Vector Clock)**: 분산 시스템에서 이벤트 순서를 추적하는 방법
- **Gossip Protocol**: Cassandra가 노드 상태를 전파하는 방식
- **일관성 해싱 (Consistent Hashing)**: NoSQL 수평 확장 시 데이터 분산 방법
