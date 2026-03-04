# 면접 준비 가이드 (Interview Preparation Guide)

## 개요

```
+----------------------------------------------------------+
|                   면접 준비 로드맵                         |
+----------------------------------------------------------+
|                                                          |
|   [기술 지식]          [문제 해결]         [커뮤니케이션] |
|   자료구조/알고리즘     코딩 테스트          STAR 기법     |
|   OS/네트워크          시스템 설계          구조화 답변    |
|   DB/보안              화이트보드 코딩       질문의 질      |
|                                                          |
+----------------------------------------------------------+
```

---

## 영역별 핵심 질문 목록

### 1. 자료구조 (Data Structures)
- [전체 질문 20개](./data-structures/top-questions.md)

```
핵심 주제:
[ ] Array vs LinkedList
[ ] Stack / Queue 활용
[ ] Hash 충돌 해결
[ ] Binary Tree 순회
[ ] Heap의 활용
[ ] Graph BFS vs DFS
[ ] Trie 자료구조
```

### 2. 알고리즘 (Algorithms)
- [전체 질문 15개](./algorithms/top-questions.md)

```
핵심 주제:
[ ] 정렬 알고리즘 비교 (Quick vs Merge vs Heap)
[ ] 이진 탐색 변형
[ ] DP vs Greedy 판단 기준
[ ] 시간/공간 복잡도 분석
[ ] 재귀 vs 반복
```

### 3. 운영체제 (Operating System)
- [전체 질문 15개](./os/top-questions.md)

```
핵심 주제:
[ ] 프로세스 vs 스레드
[ ] 데드락 (교착상태)
[ ] 가상 메모리 / 페이징
[ ] 페이지 교체 알고리즘
[ ] 동기화 (뮤텍스/세마포어)
[ ] 스케줄링 알고리즘
```

### 4. 네트워크 (Network)
- [전체 질문 15개](./network/top-questions.md)

```
핵심 주제:
[ ] TCP vs UDP
[ ] HTTP vs HTTPS
[ ] REST API 설계 원칙
[ ] DNS 동작 원리
[ ] 쿠키 vs 세션 vs JWT
[ ] CORS
```

### 5. 데이터베이스 (Database)
- [전체 질문 15개](./database/top-questions.md)

```
핵심 주제:
[ ] 정규화 (1NF~3NF)
[ ] 인덱스 구조 (B+Tree)
[ ] 트랜잭션 ACID
[ ] JOIN 유형
[ ] SQL vs NoSQL
[ ] 쿼리 최적화
```

### 6. 시스템 설계 (System Design)
- [전체 질문 10개](./system-design/top-questions.md)

```
핵심 주제:
[ ] URL 단축기 설계
[ ] 채팅 시스템 설계
[ ] 뉴스 피드 설계
[ ] 검색 엔진 설계
[ ] 결제 시스템 설계
```

---

## 면접 답변 기법

### STAR 기법 (경험형 질문)

```
STAR = Situation + Task + Action + Result

S (Situation): 상황
  "당시 우리 팀은 API 응답 시간이 3초를 넘어..."

T (Task): 과제
  "저는 API 성능을 1초 미만으로 개선해야 했습니다..."

A (Action): 행동
  "저는 먼저 프로파일링으로 병목을 찾았고,
   DB 쿼리에 N+1 문제를 발견했습니다.
   Eager Loading으로 해결하고 캐싱을 추가했습니다..."

R (Result): 결과
  "결과적으로 응답 시간이 3.2초에서 0.4초로
   87% 개선되었고, 사용자 이탈율이 30% 감소했습니다."
```

### 기술 질문 구조화 답변 (3단계)

```
[30초 핵심 답변] -> [2분 상세 설명] -> [꼬리질문 대비]

30초: "핵심 개념 + 핵심 차이점"
  예) "TCP는 연결 지향 프로토콜로 신뢰성을 보장하고,
      UDP는 비연결형으로 속도를 우선합니다."

2분: "원리 + 장단점 + 사용 사례"
  예) "TCP는 3-way handshake로 연결을 수립하고
      ACK/재전송으로 신뢰성을 보장합니다.
      따라서 HTTP/HTTPS, 이메일에 사용되고..."

꼬리질문: "깊은 이해 + 실무 경험"
  예) "HTTP/3에서는 UDP 기반의 QUIC으로 바뀌었는데,
      TCP의 HOL Blocking 문제를 해결하기 위해서입니다..."
```

---

## 학습 우선순위

### 1순위 (반드시 알아야 함)

```
자료구조: Array, LinkedList, Stack, Queue, HashMap, Binary Tree
알고리즘: 정렬(Quick/Merge), 이진탐색, BFS/DFS, 기본 DP
OS:      프로세스/스레드, 데드락, 가상메모리
네트워크: OSI/TCP-IP, TCP/UDP, HTTP/HTTPS, DNS
DB:      SQL 기초, JOIN, 인덱스, 트랜잭션 ACID
```

### 2순위 (중요)

```
자료구조: Heap, Graph, Trie, Union-Find
알고리즘: 고급 DP, 그리디, 투포인터, 슬라이딩 윈도우
OS:      스케줄링, IPC, 파일 시스템
네트워크: REST/GraphQL, 쿠키/세션/JWT, CORS, 웹소켓
DB:      정규화, NoSQL, 쿼리 최적화, 샤딩
```

### 3순위 (플러스 알파)

```
시스템 설계: URL 단축기, 채팅, 뉴스피드
보안:       OWASP Top 10, 인증/인가, 암호화
분산 시스템: CAP 정리, 일관성 모델, 로드밸런싱
```

---

## 면접 준비 타임라인

```
[4주 집중 준비 플랜]

Week 1: 기초 강화
  Mon-Tue: 자료구조 전체 복습 + 코딩 구현
  Wed-Thu: 알고리즘 (정렬/탐색/DP)
  Fri-Sun: OS + 네트워크 핵심

Week 2: 심화 + 실전
  Mon-Tue: DB + 시스템 설계 입문
  Wed-Thu: 코딩 테스트 하루 3문제
  Fri-Sun: 모의 면접 (말하는 연습!)

Week 3: 약점 보완
  약점 파악 후 집중 보완
  실전 면접 문제 풀기

Week 4: 최종 점검
  전체 복습 + 정리
  예상 질문 모의 답변
  포트폴리오/프로젝트 복습
```

---

## 면접 팁

```
기술 면접 DO / DON'T

DO:
  - 모르면 솔직하게 "잘 모르지만 이렇게 접근하겠습니다"
  - 생각하는 과정을 말로 설명
  - 시간/공간 복잡도 항상 언급
  - 엣지 케이스 고려했음을 보여주기
  - 질문을 통해 요구사항 명확히 파악

DON'T:
  - 모른다고 바로 포기
  - 침묵 속에 혼자 생각만
  - 최적화 없이 무작정 코딩
  - 면접관 말 중간에 끊기
  - 거짓으로 아는 척
```

---

## 각 영역 파일 바로가기

| 영역 | 파일 | 질문 수 |
|------|------|---------|
| 자료구조 | [data-structures/top-questions.md](./data-structures/top-questions.md) | 20개 |
| 알고리즘 | [algorithms/top-questions.md](./algorithms/top-questions.md) | 15개 |
| 운영체제 | [os/top-questions.md](./os/top-questions.md) | 15개 |
| 네트워크 | [network/top-questions.md](./network/top-questions.md) | 15개 |
| 데이터베이스 | [database/top-questions.md](./database/top-questions.md) | 15개 |
| 시스템 설계 | [system-design/top-questions.md](./system-design/top-questions.md) | 10개 |
