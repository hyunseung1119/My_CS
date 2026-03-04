# 자료구조 (Data Structures)

## 학습 목표
- 각 자료구조의 **동작 원리**와 **시간복잡도**를 이해한다
- 상황에 맞는 자료구조를 **선택**할 수 있다
- 직접 구현할 수 있다 (면접 대비)

## 구조

```
01-data-structures/
├── linear/          # 선형 자료구조
│   ├── array.md
│   ├── linked-list.md
│   ├── stack.md
│   ├── queue.md
│   └── deque.md
├── non-linear/      # 비선형 자료구조
│   ├── tree.md
│   ├── binary-search-tree.md
│   ├── heap.md
│   ├── graph.md
│   └── hash-table.md
└── advanced/        # 고급 자료구조
    ├── trie.md
    ├── segment-tree.md
    ├── union-find.md
    └── bloom-filter.md
```

## 시간복잡도 요약표

| 자료구조 | 접근 | 탐색 | 삽입 | 삭제 | 비고 |
|---------|------|------|------|------|------|
| Array | O(1) | O(n) | O(n) | O(n) | 인덱스 접근 최강 |
| Linked List | O(n) | O(n) | O(1) | O(1) | 삽입/삭제 유리 |
| Stack | O(n) | O(n) | O(1) | O(1) | LIFO |
| Queue | O(n) | O(n) | O(1) | O(1) | FIFO |
| Hash Table | - | O(1)* | O(1)* | O(1)* | 평균, 최악 O(n) |
| BST | O(log n)* | O(log n)* | O(log n)* | O(log n)* | 균형일 때 |
| Heap | - | O(n) | O(log n) | O(log n) | 최소/최대 O(1) |

> *평균 시간복잡도

## 선택 가이드

```
데이터 접근 패턴이 뭔가?
│
├── 인덱스로 빠르게 접근 → Array
├── 앞뒤 삽입/삭제 빈번 → Deque / Linked List
├── LIFO 필요 → Stack
├── FIFO 필요 → Queue
├── Key-Value 빠른 조회 → Hash Table
├── 정렬 상태 유지 → BST / TreeMap
├── 최소/최대 빠르게 → Heap (Priority Queue)
├── 계층 구조 표현 → Tree
├── 관계 표현 → Graph
└── 문자열 접두사 검색 → Trie
```
