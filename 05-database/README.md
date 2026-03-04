# 05. 데이터베이스 (Database)

> 데이터베이스는 구조화된 데이터를 저장, 관리, 검색하기 위한 시스템이다.
> 백엔드 개발자라면 SQL 작성 능력과 함께 내부 동작 원리를 반드시 이해해야 한다.

---

## 전체 구조 (Directory Structure)

```
05-database/
|
+-- fundamentals/               # 핵심 기초 개념
|   +-- rdbms-fundamentals.md   # 관계형 데이터베이스 기초
|   +-- normalization.md        # 정규화 / 반정규화
|   +-- transaction.md          # 트랜잭션 / ACID / 격리 수준
|   +-- index.md                # 인덱스 동작 원리
|
+-- sql/                        # SQL 심화
|   +-- join.md                 # JOIN 종류와 원리
|   +-- subquery-window.md      # 서브쿼리 / 윈도우 함수
|
+-- nosql/                      # NoSQL
|   +-- nosql-types.md          # NoSQL 종류 / CAP 정리 / BASE
|
+-- optimization/               # 성능 최적화
|   +-- query-optimization.md   # 쿼리 최적화 / 샤딩 / 레플리케이션
|
+-- README.md                   # 이 파일
```

---

## 학습 로드맵 (Learning Roadmap)

```
[1단계] RDBMS 기초
    |
    v
[2단계] 정규화 / 이상현상 이해
    |
    v
[3단계] 트랜잭션 / ACID / 격리 수준
    |
    v
[4단계] 인덱스 원리 (B-Tree / Hash)
    |
    v
[5단계] SQL 심화 - JOIN / 서브쿼리 / 윈도우 함수
    |
    v
[6단계] NoSQL / CAP 정리 / BASE
    |
    v
[7단계] 쿼리 최적화 / 샤딩 / 레플리케이션
```

---

## 파일별 핵심 내용 요약

| 파일 | 핵심 주제 | 면접 빈도 |
|------|----------|----------|
| `rdbms-fundamentals.md` | 관계형 모델, PK/FK, ERD | ★★★★☆ |
| `normalization.md` | 1NF~BCNF, 이상현상, 반정규화 | ★★★★★ |
| `transaction.md` | ACID, 격리 수준, 동시성 문제 | ★★★★★ |
| `index.md` | B-Tree, 실행계획, 커버링 인덱스 | ★★★★★ |
| `join.md` | INNER/OUTER/CROSS JOIN | ★★★★☆ |
| `subquery-window.md` | 서브쿼리, ROW_NUMBER, RANK | ★★★☆☆ |
| `nosql-types.md` | Redis/MongoDB/Cassandra, CAP | ★★★★☆ |
| `query-optimization.md` | N+1, 페이지네이션, 샤딩 | ★★★★☆ |

---

## 면접 필수 질문 Top 10

1. **ACID란 무엇인가? 각 속성을 설명하라.**
2. **트랜잭션 격리 수준 4가지를 설명하고 각각의 문제점은?**
3. **B-Tree 인덱스의 동작 원리를 설명하라.**
4. **정규화 1NF~3NF를 예시와 함께 설명하라.**
5. **INNER JOIN과 LEFT JOIN의 차이는?**
6. **N+1 문제란 무엇이고 어떻게 해결하는가?**
7. **SQL vs NoSQL 선택 기준은?**
8. **CAP 정리란 무엇인가?**
9. **인덱스를 타지 않는 경우는 어떤 경우인가?**
10. **샤딩(Sharding)과 레플리케이션(Replication)의 차이는?**

---

## 데이터베이스 전체 개요 다이어그램

```
+--------------------------------------------------+
|              Application Layer                   |
|         (애플리케이션 / ORM / 쿼리빌더)           |
+--------------------------------------------------+
                        |
                        v
+--------------------------------------------------+
|              Query Processing                    |
|   Parser -> Optimizer -> Executor                |
|   (파서)    (최적화기)   (실행기)                  |
+--------------------------------------------------+
                        |
                        v
+------------------------+  +---------------------+
|    Storage Engine      |  |   Buffer Pool        |
|  (InnoDB / MyISAM)     |  |  (메모리 캐시)        |
+------------------------+  +---------------------+
                        |
                        v
+--------------------------------------------------+
|              Disk Storage                        |
|   +----------+  +----------+  +----------+       |
|   | Data File|  |Index File|  | Log File |       |
|   | (.ibd)   |  | (B-Tree) |  | (redo/   |       |
|   |          |  |          |  |  undo)   |       |
|   +----------+  +----------+  +----------+       |
+--------------------------------------------------+
```

---

## 학습 팁

- SQL은 **직접 작성하고 실행**해보는 것이 가장 중요하다 (SQLite, MySQL, PostgreSQL 로컬 설치 추천)
- EXPLAIN 키워드로 실행계획을 습관적으로 확인하라
- 트랜잭션과 인덱스는 면접에서 가장 많이 나오는 주제다
- NoSQL은 "언제 쓰는가"의 판단 기준을 명확히 설명할 수 있어야 한다
