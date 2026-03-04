# 🎯 My_CS — 2026 CS 지식 저장소

> Java/Spring을 제외한 **CS 핵심 지식**을 체계적으로 정리한 학습 레포지토리
>
> 모든 문서에 **ASCII 다이어그램**, **Python 구현 예시**, **면접 포인트**를 포함합니다.

---

## 📁 레포지토리 구조

```
My_CS/
│
├── 01-data-structures/          # 자료구조
│   ├── linear/                  # 선형 자료구조
│   │   ├── array.md             #   배열 — O(1) 인덱스 접근, 동적 배열
│   │   ├── linked-list.md       #   연결 리스트 — 단일/이중/원형
│   │   ├── stack.md             #   스택 — LIFO, 콜스택
│   │   ├── queue.md             #   큐 — FIFO, 원형 큐, 우선순위 큐
│   │   └── deque.md             #   덱 — 양방향 삽입/삭제
│   ├── non-linear/              # 비선형 자료구조
│   │   ├── tree.md              #   트리 — 순회(전위/중위/후위/레벨)
│   │   ├── binary-search-tree.md#   BST — AVL, Red-Black Tree
│   │   ├── heap.md              #   힙 — 최소/최대힙, 우선순위 큐
│   │   ├── graph.md             #   그래프 — 인접행렬/리스트, BFS/DFS
│   │   └── hash-table.md        #   해시 테이블 — 충돌 해결, 적재율
│   └── advanced/                # 고급 자료구조
│       ├── trie.md              #   트라이 — 문자열 접두사 검색
│       ├── segment-tree.md      #   세그먼트 트리 — 구간 쿼리 O(log n)
│       ├── union-find.md        #   유니온 파인드 — 경로 압축, 크루스칼
│       └── bloom-filter.md      #   블룸 필터 — 확률적 멤버십 테스트
│
├── 02-algorithms/               # 알고리즘
│   ├── sorting/                 # 정렬
│   │   ├── bubble-sort.md       #   버블 정렬 — O(n²), 안정
│   │   ├── selection-sort.md    #   선택 정렬 — O(n²), 불안정
│   │   ├── insertion-sort.md    #   삽입 정렬 — 거의 정렬된 데이터에 효율
│   │   ├── merge-sort.md        #   병합 정렬 — O(n log n), 분할정복, 안정
│   │   ├── quick-sort.md        #   퀵 정렬 — O(n log n) 평균, 피벗 선택
│   │   ├── heap-sort.md         #   힙 정렬 — O(n log n), 제자리
│   │   ├── counting-sort.md     #   계수 정렬 — O(n+k), 비비교
│   │   └── radix-sort.md        #   기수 정렬 — O(d*(n+k)), 자릿수별
│   ├── searching/               # 탐색
│   │   ├── linear-search.md     #   선형 탐색 — O(n)
│   │   └── binary-search.md     #   이진 탐색 — O(log n), 정렬 필수
│   ├── graph/                   # 그래프 알고리즘
│   │   ├── bfs.md               #   BFS — 최단경로(비가중치)
│   │   ├── dfs.md               #   DFS — 경로탐색, 사이클 감지
│   │   ├── dijkstra.md          #   다익스트라 — 가중치 최단경로
│   │   ├── topological-sort.md  #   위상 정렬 — DAG 선행관계
│   │   └── minimum-spanning-tree.md # MST — 크루스칼, 프림
│   ├── dynamic-programming/     # 동적 프로그래밍
│   │   └── dp-fundamentals.md   #   DP 기초 — 피보나치/배낭/LCS/LIS
│   ├── greedy/                  # 그리디
│   │   └── greedy-fundamentals.md #  탐욕법 — 활동선택, 허프만 코딩
│   └── divide-and-conquer/      # 분할정복
│       └── dc-fundamentals.md   #   분할정복 — 마스터 정리
│
├── 03-operating-system/         # 운영체제
│   ├── process/                 # 프로세스
│   │   ├── process-vs-thread.md #   프로세스 vs 스레드 — PCB, 컨텍스트 스위칭
│   │   ├── cpu-scheduling.md    #   CPU 스케줄링 — FCFS/SJF/RR/MLFQ
│   │   └── inter-process-communication.md # IPC — 파이프/소켓/공유메모리
│   ├── memory/                  # 메모리
│   │   ├── virtual-memory.md    #   가상 메모리 — 페이지 폴트, 요구 페이징
│   │   ├── paging-segmentation.md #  페이징 vs 세그멘테이션 — 단편화
│   │   └── memory-management.md #   메모리 관리 — 계층구조, 스와핑
│   ├── filesystem/              # 파일시스템
│   │   └── file-system.md       #   파일 시스템 — inode, 저널링, ext4
│   └── synchronization/         # 동기화
│       ├── deadlock.md          #   교착 상태 — 4조건, 은행원 알고리즘
│       └── synchronization.md   #   동기화 — 뮤텍스/세마포어/모니터
│
├── 04-network/                  # 네트워크
│   ├── fundamentals/            # 기초
│   │   ├── osi-7-layer.md       #   OSI 7계층 — 각 계층 역할, TCP/IP 매핑
│   │   ├── tcp-vs-udp.md        #   TCP vs UDP — 3-way/4-way 핸드셰이크
│   │   └── ip-addressing.md     #   IP 주소 — IPv4/v6, 서브넷, NAT, CIDR
│   ├── protocols/               # 프로토콜
│   │   ├── http-https.md        #   HTTP/HTTPS — TLS, HTTP/2, HTTP/3
│   │   └── dns.md               #   DNS — 도메인 해석, 레코드 종류
│   ├── web/                     # 웹
│   │   ├── rest-api.md          #   REST API — REST vs GraphQL vs gRPC
│   │   ├── websocket.md         #   WebSocket — 양방향 통신, SSE 비교
│   │   └── cookie-session-token.md # 인증 — 쿠키/세션/JWT, OAuth 2.0
│   └── security/                # 네트워크 보안
│       └── network-security.md  #   보안 — 방화벽, VPN, SSL/TLS
│
├── 05-database/                 # 데이터베이스
│   ├── fundamentals/            # 기초
│   │   ├── rdbms-fundamentals.md#   RDBMS — 관계형 모델, PK/FK, ERD
│   │   ├── normalization.md     #   정규화 — 1NF~BCNF, 반정규화
│   │   ├── transaction.md       #   트랜잭션 — ACID, 격리 수준, MVCC
│   │   └── index.md             #   인덱스 — B+Tree, 커버링, EXPLAIN
│   ├── sql/                     # SQL
│   │   ├── join.md              #   JOIN — INNER/LEFT/RIGHT/FULL/CROSS
│   │   └── subquery-window.md   #   서브쿼리 & 윈도우 함수
│   ├── nosql/                   # NoSQL
│   │   └── nosql-types.md       #   NoSQL — Redis/MongoDB/Cassandra, CAP
│   └── optimization/            # 최적화
│       └── query-optimization.md#   쿼리 최적화 — N+1, 샤딩, 레플리케이션
│
├── 06-computer-architecture/    # 컴퓨터 구조
│   ├── cpu/                     # CPU
│   │   ├── cpu-architecture.md  #   CPU 구조 — 파이프라이닝, CISC vs RISC
│   │   └── cpu-performance.md   #   CPU 성능 — 암달의 법칙, 멀티코어
│   ├── memory/                  # 메모리
│   │   ├── cache-memory.md      #   캐시 — L1/L2/L3, 지역성, MESI
│   │   └── memory-hierarchy.md  #   메모리 계층 — SRAM/DRAM, TLB
│   └── io/                      # I/O
│       └── io-system.md         #   I/O — DMA, SSD vs HDD, RAID
│
├── 07-software-engineering/     # 소프트웨어 공학
│   ├── design-patterns/         # 디자인 패턴
│   │   ├── creational.md        #   생성 패턴 — Singleton/Factory/Builder
│   │   ├── structural.md        #   구조 패턴 — Adapter/Decorator/Proxy
│   │   └── behavioral.md        #   행동 패턴 — Observer/Strategy/Command
│   ├── paradigms/               # 프로그래밍 패러다임
│   │   ├── oop.md               #   OOP — 4대 특성, SOLID
│   │   └── functional.md        #   함수형 — 순수 함수, 불변성, 모나드
│   └── principles/              # 원칙
│       └── clean-code.md        #   클린 코드 — DRY/KISS/YAGNI, 코드 스멜
│
├── 08-security/                 # 보안
│   ├── fundamentals/            # 기초
│   │   └── security-basics.md   #   보안 기초 — CIA, STRIDE 위협 모델
│   ├── web-security/            # 웹 보안
│   │   ├── owasp-top10.md       #   OWASP Top 10 — Injection, XSS, CSRF
│   │   └── authentication.md    #   인증/인가 — JWT, OAuth 2.0, RBAC
│   └── crypto/                  # 암호학
│       └── encryption.md        #   암호화 — AES/RSA, TLS, PKI
│
└── 09-interview-prep/           # 면접 대비
    ├── data-structures/         #
    │   └── top-questions.md     #   자료구조 면접 질문 20선
    ├── algorithms/              #
    │   └── top-questions.md     #   알고리즘 면접 질문 15선
    ├── os/                      #
    │   └── top-questions.md     #   OS 면접 질문 15선
    ├── network/                 #
    │   └── top-questions.md     #   네트워크 면접 질문 15선
    ├── database/                #
    │   └── top-questions.md     #   DB 면접 질문 15선
    └── system-design/           #
        └── top-questions.md     #   시스템 설계 면접 질문 10선
```

---

## 🗺️ 학습 로드맵 (권장 Phase)

### Phase 1: 기초 다지기 (2~3주)
> 코딩 테스트와 CS 면접의 토대

```
┌─────────────────────────────────────────────┐
│  01-data-structures/linear/                 │
│  ├── array.md → linked-list.md              │
│  ├── stack.md → queue.md → deque.md         │
│                                             │
│  01-data-structures/non-linear/             │
│  ├── hash-table.md (가장 많이 쓰는 자료구조) │
│  ├── tree.md → binary-search-tree.md        │
│  └── heap.md → graph.md                     │
└─────────────────────────────────────────────┘
```

### Phase 2: 알고리즘 (3~4주)
> 정렬 → 탐색 → 그래프 → DP/그리디 순서

```
┌─────────────────────────────────────────────┐
│  02-algorithms/sorting/                     │
│  ├── 기초: bubble → selection → insertion    │
│  └── 핵심: merge → quick → heap             │
│                                             │
│  02-algorithms/searching/                   │
│  └── binary-search.md (★ 변형 문제 많음)     │
│                                             │
│  02-algorithms/graph/                       │
│  ├── bfs.md → dfs.md (★ 기본 중의 기본)      │
│  ├── dijkstra.md → topological-sort.md      │
│  └── minimum-spanning-tree.md               │
│                                             │
│  02-algorithms/dynamic-programming/         │
│  └── dp-fundamentals.md (★ 면접 단골)        │
│                                             │
│  02-algorithms/greedy/                      │
│  └── greedy-fundamentals.md                 │
└─────────────────────────────────────────────┘
```

### Phase 3: CS 핵심 이론 (3~4주)
> 면접에서 가장 자주 나오는 OS / 네트워크 / DB

```
┌─────────────────────────────────────────────┐
│  03-operating-system/                       │
│  ├── process-vs-thread.md (★★★ 최다 빈출)    │
│  ├── deadlock.md (★★ 교착상태 4조건)         │
│  ├── virtual-memory.md (★★ 페이징)           │
│  └── synchronization.md (★★ 뮤텍스/세마포어) │
│                                             │
│  04-network/                                │
│  ├── tcp-vs-udp.md (★★★ 최다 빈출)          │
│  ├── http-https.md (★★★ 웹 개발 필수)        │
│  ├── osi-7-layer.md (★★)                    │
│  └── cookie-session-token.md (★★)           │
│                                             │
│  05-database/                               │
│  ├── index.md (★★★ 최다 빈출)               │
│  ├── transaction.md (★★★ ACID + 격리수준)    │
│  ├── normalization.md (★★)                  │
│  └── join.md (★★)                           │
└─────────────────────────────────────────────┘
```

### Phase 4: 심화 (2~3주)
> 컴퓨터 구조 / 소프트웨어 공학 / 보안

```
┌─────────────────────────────────────────────┐
│  06-computer-architecture/                  │
│  ├── cache-memory.md (캐시 지역성 원리)       │
│  └── memory-hierarchy.md                    │
│                                             │
│  07-software-engineering/                   │
│  ├── design-patterns/ (생성/구조/행동 패턴)    │
│  ├── oop.md (★ SOLID 필수)                  │
│  └── clean-code.md                          │
│                                             │
│  08-security/                               │
│  ├── owasp-top10.md (웹 개발자 필수)          │
│  └── authentication.md (JWT, OAuth)         │
└─────────────────────────────────────────────┘
```

### Phase 5: 면접 실전 (1~2주)
> 전 영역 복습 + 시스템 설계

```
┌─────────────────────────────────────────────┐
│  09-interview-prep/                         │
│  ├── data-structures/top-questions.md (20문) │
│  ├── algorithms/top-questions.md (15문)      │
│  ├── os/top-questions.md (15문)              │
│  ├── network/top-questions.md (15문)         │
│  ├── database/top-questions.md (15문)        │
│  └── system-design/top-questions.md (10문)   │
│                                             │
│  총 90개 핵심 질문 + 모범답변 + 꼬리질문 대비  │
└─────────────────────────────────────────────┘
```

---

## ⭐ 면접 빈출 TOP 10

| 순위 | 주제 | 파일 위치 |
|------|------|----------|
| 1 | 프로세스 vs 스레드 | `03-operating-system/process/process-vs-thread.md` |
| 2 | TCP vs UDP (3-way handshake) | `04-network/fundamentals/tcp-vs-udp.md` |
| 3 | DB 인덱스 동작 원리 | `05-database/fundamentals/index.md` |
| 4 | HTTP vs HTTPS | `04-network/protocols/http-https.md` |
| 5 | 트랜잭션 ACID & 격리 수준 | `05-database/fundamentals/transaction.md` |
| 6 | 가상 메모리 & 페이징 | `03-operating-system/memory/virtual-memory.md` |
| 7 | 해시 테이블 충돌 해결 | `01-data-structures/non-linear/hash-table.md` |
| 8 | 교착 상태 (Deadlock) | `03-operating-system/synchronization/deadlock.md` |
| 9 | REST API 설계 원칙 | `04-network/web/rest-api.md` |
| 10 | OOP & SOLID 원칙 | `07-software-engineering/paradigms/oop.md` |

---

## 📊 전체 통계

| 섹션 | 파일 수 | 핵심 키워드 |
|------|---------|-----------|
| 01-자료구조 | 15 | Array, LinkedList, Stack, Queue, Tree, Heap, Graph, Hash, Trie |
| 02-알고리즘 | 19 | 정렬 8종, 이진탐색, BFS/DFS, 다익스트라, DP, 그리디 |
| 03-운영체제 | 10 | 프로세스, 스레드, 가상메모리, 데드락, 동기화 |
| 04-네트워크 | 10 | OSI, TCP/UDP, HTTP, DNS, REST, WebSocket, JWT |
| 05-데이터베이스 | 9 | 정규화, 인덱스, 트랜잭션, JOIN, NoSQL, 쿼리 최적화 |
| 06-컴퓨터 구조 | 6 | CPU, 캐시, 메모리 계층, I/O, RAID |
| 07-소프트웨어 공학 | 7 | GoF 패턴, OOP, FP, SOLID, 클린 코드 |
| 08-보안 | 5 | OWASP, JWT, OAuth, AES/RSA, TLS |
| 09-면접 대비 | 7 | 90개 핵심 질문 + 모범답변 |
| **합계** | **88+** | |

---

## 📌 사용 가이드

### 각 문서 구성
모든 CS 문서는 아래 구조를 따릅니다:

```
1. 한 줄 정의 — 핵심을 한 문장으로
2. 핵심 개념 — ASCII 다이어그램으로 시각화
3. 시간/공간 복잡도 — 비교 표
4. 실전 사용처 — 어디서 쓰이는가
5. 구현 예시 — Python 코드
6. 면접 포인트 — Q&A 형식
7. TODO(human) — 직접 구현해볼 과제
```

### 학습 팁
- **처음 학습**: Phase 순서대로 진행
- **면접 직전**: `09-interview-prep/` 집중
- **코딩 테스트**: `01-data-structures/` + `02-algorithms/` 반복
- **실무 대비**: `04-network/web/` + `05-database/optimization/` + `08-security/`

---

## 🔧 기여 & 업데이트

이 레포지토리는 지속적으로 업데이트됩니다.

- 새로운 CS 주제 추가
- 면접 질문 업데이트
- 코드 예시 추가 (다른 언어 포함)

---

> **"CS 지식은 유행이 아닌 기본기다. 기본기가 탄탄하면 어떤 기술이 와도 흔들리지 않는다."**
