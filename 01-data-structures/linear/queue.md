# Queue (큐)

## 한 줄 정의
> **FIFO (First In, First Out)** — 먼저 넣은 것을 먼저 꺼내는 자료구조

## 핵심 개념

### 동작 원리
```
enqueue(A)  enqueue(B)  enqueue(C)  dequeue()  dequeue()
                                     → A        → B

  Front                      Rear
   │                          │
   ▼                          ▼
┌─────┬─────┬─────┐
│  A  │  B  │  C  │  → 줄 서기(대기열)를 생각하자!
└─────┴─────┴─────┘
  먼저 온 사람이 먼저 나간다
```

### 주요 연산

| 연산 | 시간복잡도 | 설명 |
|------|-----------|------|
| enqueue(item) | O(1) | 큐 뒤에 추가 |
| dequeue() | O(1) | 큐 앞에서 제거 + 반환 |
| front/peek() | O(1) | 앞 확인 (제거 안 함) |
| isEmpty() | O(1) | 비어있는지 확인 |

## 큐의 종류

### 1. 일반 큐 (Linear Queue)
```
enqueue → [A][B][C][D] → dequeue
          rear      front
```

### 2. 원형 큐 (Circular Queue)
```
    ┌───┬───┬───┬───┬───┐
    │   │ B │ C │ D │   │
    └───┴───┴───┴───┴───┘
      ↑               ↑
     rear            front

→ 배열 끝에 도달하면 앞으로 돌아감
→ 메모리 낭비 방지 (일반 큐는 앞 공간이 낭비됨)
```

### 3. 우선순위 큐 (Priority Queue)
```
일반 큐:    선착순  A → B → C → D
우선순위 큐: 우선순위 높은 것 먼저!

enqueue(C, 우선순위=3)
enqueue(A, 우선순위=1)  ← 가장 높은 우선순위
enqueue(B, 우선순위=2)

dequeue() → A (우선순위 1이 가장 높음)

→ 내부적으로 Heap으로 구현
```

### 4. 덱 (Deque: Double-Ended Queue)
```
앞에서 삽입 ←→ [A][B][C][D] ←→ 뒤에서 삽입
앞에서 삭제 ←→                ←→ 뒤에서 삭제

→ 양쪽 모두에서 삽입/삭제 가능
→ 스택과 큐를 모두 대체 가능
```

## 실전 사용처

| 사용처 | 큐 종류 | 설명 |
|--------|---------|------|
| 프린터 대기열 | 일반 큐 | 먼저 요청한 문서 먼저 출력 |
| CPU 스케줄링 | 원형 큐 | 라운드 로빈 방식 |
| 응급실 | 우선순위 큐 | 긴급 환자 먼저 |
| BFS 탐색 | 일반 큐 | 그래프 너비 우선 탐색 |
| 메시지 큐 (Kafka 등) | 일반 큐 | 비동기 메시지 처리 |
| 슬라이딩 윈도우 | 덱 | 최대/최소값 유지 |

## BFS에서의 큐 사용

```
그래프:
    1
   / \
  2   3
 / \   \
4   5   6

BFS (큐 사용):
Queue: [1]        → 방문: 1
Queue: [2, 3]     → 방문: 2
Queue: [3, 4, 5]  → 방문: 3
Queue: [4, 5, 6]  → 방문: 4
Queue: [5, 6]     → 방문: 5
Queue: [6]        → 방문: 6

결과: 1 → 2 → 3 → 4 → 5 → 6 (레벨 순서)
```

## 구현 예시 (Python)

```python
from collections import deque

# 파이썬에서는 deque를 큐로 사용
queue = deque()
queue.append(1)      # enqueue
queue.append(2)
queue.popleft()      # dequeue → 1

# 원형 큐 직접 구현
class CircularQueue:
    def __init__(self, capacity):
        self._data = [None] * capacity
        self._front = 0
        self._rear = 0
        self._size = 0
        self._capacity = capacity

    def enqueue(self, item):
        if self._size == self._capacity:
            raise OverflowError("Queue is full")
        self._data[self._rear] = item
        self._rear = (self._rear + 1) % self._capacity  # 핵심!
        self._size += 1

    def dequeue(self):
        if self._size == 0:
            raise IndexError("Queue is empty")
        item = self._data[self._front]
        self._front = (self._front + 1) % self._capacity  # 핵심!
        self._size -= 1
        return item
```

## 면접 포인트

1. **"큐로 스택을 구현하세요"** → 큐 2개 사용
2. **"원형 큐의 장점?"** → 일반 큐의 메모리 낭비 해결 (앞 공간 재활용)
3. **"BFS에서 큐를 쓰는 이유?"** → 레벨 순서 탐색 보장 (FIFO)
4. **"메시지 큐 설명"** → 비동기 처리, 느슨한 결합, 부하 분산

> **TODO(human):** 원형 큐에서 `isFull()`과 `isEmpty()`를 어떻게 구분하는지 생각해보세요.
