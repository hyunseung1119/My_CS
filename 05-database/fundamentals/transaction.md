# 트랜잭션 (Transaction)

> **한 줄 정의**: 트랜잭션은 데이터베이스의 상태를 변환시키는 하나의 논리적 작업 단위로,
> 여러 SQL 연산이 모두 성공하거나 모두 실패해야 하는 All-or-Nothing 특성을 가진다.

---

## 핵심 개념 (Core Concepts)

### 트랜잭션이 필요한 이유

```
[계좌 이체 예시]
홍길동(잔액 10,000원) -> 이순신(잔액 5,000원) 에게 3,000원 이체

Step 1: 홍길동 잔액 -3,000원 (10,000 -> 7,000)
Step 2: 이순신 잔액 +3,000원 (5,000 -> 8,000)

만약 Step 1 완료 후 서버 장애 발생:
- 홍길동 잔액: 7,000원 (돈이 빠져나감)
- 이순신 잔액: 5,000원 (돈이 들어오지 않음)
-> 3,000원이 증발! (데이터 불일치)

트랜잭션으로 묶으면:
  BEGIN TRANSACTION;
    UPDATE accounts SET balance = balance - 3000 WHERE user = '홍길동';
    UPDATE accounts SET balance = balance + 3000 WHERE user = '이순신';
  COMMIT;

  장애 발생 시 ROLLBACK -> 두 UPDATE 모두 취소 -> 데이터 일관성 유지
```

---

### ACID 속성

```
+================================================================+
|                       ACID 속성                                |
+================================================================+
|                                                                |
|  A - Atomicity (원자성)                                         |
|  +----------------------------------------------------------+  |
|  | 트랜잭션의 모든 연산이 완전히 실행되거나 전혀 실행되지 않는다  |  |
|  | "All or Nothing"                                          |  |
|  |                                                           |  |
|  |  [성공 시]          [실패 시]                              |  |
|  |  BEGIN              BEGIN                                 |  |
|  |   SQL 1 OK           SQL 1 OK                            |  |
|  |   SQL 2 OK           SQL 2 FAIL                          |  |
|  |   SQL 3 OK            -> ROLLBACK (SQL 1도 취소)          |  |
|  |  COMMIT                                                   |  |
|  +----------------------------------------------------------+  |
|                                                                |
|  C - Consistency (일관성)                                       |
|  +----------------------------------------------------------+  |
|  | 트랜잭션 전후로 데이터베이스가 일관된 상태를 유지한다         |  |
|  | 제약조건, 무결성 규칙을 항상 만족해야 한다                   |  |
|  |                                                           |  |
|  |  이체 전: 홍길동(10,000) + 이순신(5,000) = 15,000          |  |
|  |  이체 후: 홍길동( 7,000) + 이순신(8,000) = 15,000          |  |
|  |  총합이 같다 -> 일관성 유지                                  |  |
|  +----------------------------------------------------------+  |
|                                                                |
|  I - Isolation (격리성)                                         |
|  +----------------------------------------------------------+  |
|  | 동시에 실행되는 트랜잭션은 서로 영향을 미치지 않아야 한다     |  |
|  | 각 트랜잭션은 혼자 실행되는 것처럼 보여야 한다               |  |
|  |                                                           |  |
|  |  T1: 잔액 조회 ---[1000원]---> 계산 ---> 업데이트           |  |
|  |  T2: 잔액 조회 ---[1000원]---> 계산 ---> 업데이트           |  |
|  |  -> 격리 없으면 두 트랜잭션이 같은 값 읽고 둘 다 업데이트    |  |
|  +----------------------------------------------------------+  |
|                                                                |
|  D - Durability (지속성)                                        |
|  +----------------------------------------------------------+  |
|  | COMMIT된 트랜잭션의 결과는 영구적으로 저장되어야 한다         |  |
|  | 시스템 장애가 발생해도 결과는 유지된다                       |  |
|  |                                                           |  |
|  |  COMMIT ----> 디스크에 Write-Ahead Log(WAL) 기록           |  |
|  |  서버 다운 -> 재시작 시 WAL로 복구                          |  |
|  +----------------------------------------------------------+  |
|                                                                |
+================================================================+
```

---

### 트랜잭션 상태 (Transaction States)

```
                    +----------+
      시작           |  Active  |  SQL 실행 중
    --------->      |  (활성)   |
                    +----+-----+
                         |
              +----------+-----------+
              |                       |
           부분 완료                 실패
              |                       |
              v                       v
     +------------------+      +----------+
     | Partially        |      |  Failed  |  오류 발생
     | Committed        |      |  (실패)   |
     | (부분 완료)        |      +----+-----+
     +--------+---------+           |
              |                    ROLLBACK
           COMMIT                   |
              |                     v
              v              +----------+
     +----------+            | Aborted  |  롤백 완료
     | Committed|            | (중단)   |  -> 재시작 or 종료
     | (완료)    |            +----------+
     +----------+

상태 전이 다이어그램:
  Active -> Partially Committed : 마지막 SQL 완료
  Active -> Failed              : 오류 발생
  Partially Committed -> Committed : COMMIT 성공
  Partially Committed -> Failed    : COMMIT 중 오류
  Failed -> Aborted               : ROLLBACK 완료
```

---

### 동시성 문제 (Concurrency Problems)

#### 1. Dirty Read (더티 리드)

```
T1이 변경 중인 (아직 COMMIT 안 된) 데이터를 T2가 읽는 문제

시간    T1 (이체)                    T2 (잔액 조회)
----    ----------------------       ----------------
 1      BEGIN
 2      UPDATE balance = 7000
        (홍길동 잔액 변경)
 3                                   SELECT balance
                                     -> 7000 읽음 (Dirty Read!)
 4      ROLLBACK  <- 이체 실패
        (다시 10000으로 복구)
 5                                   T2는 이미 7000으로 처리함
                                     -> 잘못된 데이터로 로직 수행!

해결: T2가 COMMIT된 데이터만 읽도록 격리 수준 높이기
```

#### 2. Non-Repeatable Read (반복 불가 읽기)

```
같은 트랜잭션 내에서 같은 쿼리를 두 번 실행했을 때 결과가 다른 문제
(다른 트랜잭션이 그 사이에 UPDATE/DELETE를 COMMIT했기 때문)

시간    T1 (잔액 확인)               T2 (이체)
----    ----------------------       ----------------
 1      BEGIN
 2      SELECT balance
        -> 10000 읽음
 3                                   BEGIN
                                     UPDATE balance = 7000
                                     COMMIT
 4      SELECT balance
        -> 7000 읽음 (다른 결과!)
 5      COMMIT

같은 트랜잭션에서 같은 SELECT인데 결과가 다름
-> 행(Row)이 변경되는 문제 (UPDATE/DELETE)
```

#### 3. Phantom Read (팬텀 리드)

```
같은 조건의 쿼리를 두 번 실행했을 때 두 번째에 새로운 행이 보이는 문제
(다른 트랜잭션이 그 사이에 INSERT를 COMMIT했기 때문)

시간    T1 (통계)                    T2 (가입)
----    ----------------------       ----------------
 1      BEGIN
 2      SELECT COUNT(*) FROM users
        WHERE age >= 20
        -> 10명
 3                                   BEGIN
                                     INSERT INTO users(age) VALUES (25)
                                     COMMIT
 4      SELECT COUNT(*) FROM users
        WHERE age >= 20
        -> 11명 (유령 행 등장!)
 5      COMMIT

Non-Repeatable Read: 기존 행의 값이 변경됨
Phantom Read: 새로운 행이 추가되거나 삭제됨
```

---

### 격리 수준 (Isolation Levels)

```
+========================================================+
|                  격리 수준 비교                           |
+==================+============+==============+==========+
|   격리 수준       | Dirty Read | Non-Repeat  | Phantom  |
|                  |            | able Read   | Read     |
+==================+============+==============+==========+
| Read Uncommitted | 발생        | 발생         | 발생      |
| (가장 낮음)        |            |              |          |
+------------------+------------+--------------+----------+
| Read Committed   | 방지        | 발생         | 발생      |
| (일반적 기본값)    |            |              |          |
+------------------+------------+--------------+----------+
| Repeatable Read  | 방지        | 방지         | 발생      |
| (MySQL InnoDB    |            |              | (InnoDB는 |
|  기본값)          |            |              |  방지)    |
+------------------+------------+--------------+----------+
| Serializable     | 방지        | 방지         | 방지      |
| (가장 높음)        |            |              |          |
+==================+============+==============+==========+

성능 ← 낮음                                   높음 →
격리 ← 높음                                   낮음 →
```

#### Read Uncommitted

```
  T1 ----[write 7000]----------[rollback]---->
  T2 ---------------[read 7000]------------->
                        ^
                    Dirty Read 발생
                    (커밋 안 된 데이터 읽기)

용도: 거의 사용 안 함
     집계 통계 등 약간의 오차가 허용되는 경우
```

#### Read Committed

```
  T1 ----[write 7000]----[commit]------------>
  T2 ----[read 10000]----------[read 7000]--->
                               ^
                          Non-Repeatable Read 발생
                          (커밋 후 다시 읽으면 값이 다름)

용도: Oracle, PostgreSQL 기본값
     대부분의 OLTP 시스템
```

#### Repeatable Read

```
  T1 ----[read 10000]---[read 10000]--------->
  T2 -----[write 7000][commit]--------------->
               (T1이 읽은 행은 T1이 끝날 때까지 잠금)

  But: T2가 새 행 INSERT + COMMIT 하면
  T1의 COUNT(*) 쿼리 결과는 달라질 수 있음 (Phantom)

용도: MySQL InnoDB 기본값
     (InnoDB는 Gap Lock으로 Phantom Read도 방지)
```

#### Serializable

```
  모든 트랜잭션을 순차적으로 실행한 것과 동일한 결과 보장

  T1 ---[START]----[END]---------------------->
  T2 ----------------------[START]----[END]--->

  T1과 T2가 겹치지 않음
  -> 완벽한 격리, 하지만 동시 처리 성능 매우 저하

용도: 금융 시스템, 재고 관리 등 정합성이 최우선인 경우
```

---

### Lock 메커니즘 (Lock Mechanism)

```
격리 수준 구현 방법: 잠금(Lock) 또는 MVCC

1. 잠금 기반 (Lock-based)
   +---------------------------+
   | 공유 잠금 (Shared Lock / S) |   읽기 잠금, 다른 읽기는 허용
   | 배타 잠금 (Exclusive Lock/X)|   쓰기 잠금, 모든 접근 차단
   +---------------------------+

   잠금 호환성 행렬:
   +-----+------+------+
   |     |  S   |  X   |
   +-----+------+------+
   |  S  |  O   |  X   |  (S+S: 공존, S+X: 충돌)
   +-----+------+------+
   |  X  |  X   |  X   |  (X+S: 충돌, X+X: 충돌)
   +-----+------+------+

2. MVCC (Multi-Version Concurrency Control)
   MySQL InnoDB, PostgreSQL에서 사용

   각 행의 여러 버전을 유지:
   +----+--------+-------+---------+
   | id | value  | tx_id | deleted |
   +----+--------+-------+---------+
   |  1 | 10000  |  100  |  false  |  <- T1이 읽는 버전
   |  1 |  7000  |  200  |  false  |  <- T2가 쓴 새 버전
   +----+--------+-------+---------+

   T1은 자신의 트랜잭션 ID 시작 시점 기준으로
   "스냅샷(Snapshot)"을 읽음 -> Lock 없이 읽기 가능
```

### DeadLock (교착상태)

```
두 트랜잭션이 서로 상대방이 가진 자원을 기다리며 무한 대기

시간    T1                          T2
----    ---                         ---
 1      Lock A 획득
 2                                  Lock B 획득
 3      Lock B 요청 (T2가 갖고 있음)
 4                                  Lock A 요청 (T1이 갖고 있음)
 5      T1 대기...                  T2 대기...
        (교착!)                     (교착!)

+-------+     Lock A을 갖고 B를 원함     +-------+
|  T1   | --------------------------->  |  T2   |
|       | <---------------------------  |       |
+-------+     Lock B를 갖고 A를 원함     +-------+

해결책:
1. DB가 자동으로 DeadLock 감지 -> 하나의 트랜잭션 강제 ROLLBACK
2. 예방: 항상 같은 순서로 잠금 획득 (A -> B 순서 통일)
3. 타임아웃: 일정 시간 후 자동 ROLLBACK
```

---

## 실전 예시 (Practical Examples)

### 트랜잭션 SQL 예시

```sql
-- 기본 트랜잭션 구조
BEGIN;  -- 또는 START TRANSACTION;

  -- SQL 연산들
  UPDATE accounts SET balance = balance - 3000 WHERE user_id = 1;
  UPDATE accounts SET balance = balance + 3000 WHERE user_id = 2;

  -- 잔액 검사 (음수 방지)
  -- 애플리케이션에서 확인 또는 CHECK 제약조건

COMMIT;  -- 모두 성공 시

-- 오류 발생 시
ROLLBACK;  -- 모두 취소

-- SAVEPOINT 활용
BEGIN;
  UPDATE orders SET status = 'processing' WHERE id = 1;

  SAVEPOINT before_payment;  -- 중간 저장점

  UPDATE accounts SET balance = balance - 10000 WHERE user_id = 1;

  -- 결제 실패 시 결제만 취소, 주문 상태는 유지
  ROLLBACK TO SAVEPOINT before_payment;

  -- 다른 결제 수단 시도
  UPDATE accounts SET balance = balance - 10000 WHERE user_id = 1;  -- 신용카드

COMMIT;
```

### 격리 수준 설정

```sql
-- MySQL에서 격리 수준 설정
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SET SESSION TRANSACTION ISOLATION LEVEL SERIALIZABLE;

-- PostgreSQL에서 격리 수준 설정
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;

-- 현재 격리 수준 확인 (MySQL)
SELECT @@transaction_isolation;

-- 격리 수준별 동작 차이 확인
-- 터미널 1 (T1)
START TRANSACTION;
SELECT * FROM accounts WHERE id = 1;  -- 잔액 10000 읽음

-- 터미널 2 (T2)
START TRANSACTION;
UPDATE accounts SET balance = 7000 WHERE id = 1;
COMMIT;

-- 터미널 1 (T1 계속)
SELECT * FROM accounts WHERE id = 1;
-- READ COMMITTED:  7000 읽음 (Non-Repeatable Read 발생)
-- REPEATABLE READ: 10000 읽음 (스냅샷 유지)
COMMIT;
```

### 낙관적/비관적 잠금 (Optimistic/Pessimistic Lock)

```sql
-- 비관적 잠금 (Pessimistic Lock): 읽을 때부터 잠금
-- FOR UPDATE로 행 수준 잠금
BEGIN;
SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;  -- 배타 잠금
-- 다른 트랜잭션은 이 행을 수정 불가
UPDATE accounts SET balance = balance - 3000 WHERE id = 1;
COMMIT;

-- 낙관적 잠금 (Optimistic Lock): version 컬럼으로 충돌 감지
ALTER TABLE accounts ADD COLUMN version INT DEFAULT 0;

-- 읽을 때 version 기억
SELECT balance, version FROM accounts WHERE id = 1;
-- -> balance=10000, version=5

-- 업데이트 시 version 확인
UPDATE accounts
SET    balance = 7000,
       version = version + 1
WHERE  id = 1
AND    version = 5;  -- 다른 트랜잭션이 먼저 수정했다면 0 rows affected

-- 영향받은 행이 0이면 -> 충돌! -> 재시도 또는 오류 반환
```

---

## 면접 포인트 (Interview Points)

### Q1. ACID 각 속성을 예시와 함께 설명하라

```
원자성 (Atomicity):
  계좌 이체에서 출금과 입금이 하나의 단위.
  출금만 되고 입금이 안 되면 ROLLBACK으로 출금도 취소.

일관성 (Consistency):
  이체 전후 총 금액의 합이 동일해야 한다.
  CHECK 제약조건으로 잔액이 음수가 되지 않도록 보장.

격리성 (Isolation):
  동시에 100명이 같은 상품 재고를 조회하고 구매해도
  최종 재고는 정확히 줄어들어야 한다.

지속성 (Durability):
  COMMIT 후 서버가 꺼져도 데이터는 디스크에 남아있다.
  WAL (Write-Ahead Log)로 보장.
```

### Q2. Dirty Read, Non-Repeatable Read, Phantom Read 차이는?

```
+-------------------+------------------------------------+
| Dirty Read        | 커밋 안 된 데이터를 읽음              |
|                   | -> T1 ROLLBACK 시 T2는 잘못된 데이터  |
+-------------------+------------------------------------+
| Non-Repeatable    | 같은 행을 두 번 읽었더니 값이 다름    |
| Read              | -> 다른 T가 그 사이 UPDATE/DELETE    |
+-------------------+------------------------------------+
| Phantom Read      | 같은 조건으로 두 번 읽었더니           |
|                   | 행의 개수가 다름                     |
|                   | -> 다른 T가 그 사이 INSERT           |
+-------------------+------------------------------------+
```

### Q3. MySQL InnoDB의 기본 격리 수준은?

```
Repeatable Read

특이사항: InnoDB는 Repeatable Read에서도
Gap Lock + Next-Key Lock을 사용하여
Phantom Read를 대부분 방지한다.

Gap Lock: 인덱스 레코드 사이의 "간격"을 잠금
Next-Key Lock: 레코드 잠금 + Gap Lock의 조합
```

### Q4. 트랜잭션이 길어지면 어떤 문제가 생기는가?

```
1. Lock 점유 시간 증가 -> 다른 트랜잭션 대기 -> 처리량 감소
2. DeadLock 발생 가능성 증가
3. MVCC 버전 증가 -> undo log 용량 증가
4. 장애 복구 시간 증가

해결책:
- 트랜잭션을 최대한 짧게 유지
- 트랜잭션 내 외부 API 호출 금지
- 대량 처리는 배치로 분할
- 잠금이 필요한 연산은 트랜잭션 끝부분에 배치
```

---

## 더 공부할 개념 (Further Study)

- **WAL (Write-Ahead Logging)**: 지속성 구현의 핵심 메커니즘
- **MVCC 내부 구조**: InnoDB의 undo log, read view 동작 방식
- **2PL (Two-Phase Locking)**: 직렬성 보장을 위한 잠금 프로토콜
- **분산 트랜잭션**: 2PC (Two-Phase Commit), Saga 패턴
