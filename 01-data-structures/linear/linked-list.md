# Linked List (연결 리스트)

## 한 줄 정의
> **노드(Node)**들이 **포인터(참조)**로 연결된 자료구조. 메모리가 연속적이지 않아도 된다.

## 핵심 개념

### 구조 비교: Array vs Linked List

```
[Array] - 연속된 메모리
┌────┬────┬────┬────┬────┐
│ 10 │ 20 │ 30 │ 40 │ 50 │
└────┴────┴────┴────┴────┘
  0    1    2    3    4

[Linked List] - 흩어진 메모리, 포인터로 연결
┌────┬───┐   ┌────┬───┐   ┌────┬───┐   ┌────┬──────┐
│ 10 │ ──┼──▶│ 20 │ ──┼──▶│ 30 │ ──┼──▶│ 40 │ null │
└────┴───┘   └────┴───┘   └────┴───┘   └────┴──────┘
 (addr:200)   (addr:504)   (addr:108)   (addr:340)
```

### 노드(Node)의 구조
```
┌──────────────┬──────────────┐
│    data      │    next      │
│  (실제 값)   │ (다음 노드   │
│              │  의 주소)     │
└──────────────┴──────────────┘
```

## 종류

### 1. 단일 연결 리스트 (Singly Linked List)
```
Head
 │
 ▼
[A] ──▶ [B] ──▶ [C] ──▶ [D] ──▶ null

→ 한 방향으로만 탐색 가능
```

### 2. 이중 연결 리스트 (Doubly Linked List)
```
Head                                    Tail
 │                                       │
 ▼                                       ▼
null ◀── [A] ◀══▶ [B] ◀══▶ [C] ◀══▶ [D] ──▶ null

→ 양방향 탐색 가능, 메모리 더 사용 (prev 포인터 추가)
```

### 3. 원형 연결 리스트 (Circular Linked List)
```
    ┌──▶ [A] ──▶ [B] ──▶ [C] ──▶ [D] ──┐
    │                                     │
    └─────────────────────────────────────┘

→ 마지막 노드가 첫 노드를 가리킴
→ 사용 예: 라운드 로빈 스케줄링
```

## 시간복잡도

| 연산 | Singly | Doubly | 설명 |
|------|--------|--------|------|
| 맨 앞 삽입 | O(1) | O(1) | head 변경 |
| 맨 뒤 삽입 | O(n) / O(1)* | O(1) | *tail 포인터 있을 때 |
| 중간 삽입 | O(n) | O(n) | 탐색 후 삽입 |
| 맨 앞 삭제 | O(1) | O(1) | head 변경 |
| 맨 뒤 삭제 | O(n) | O(1) | doubly는 tail.prev |
| 탐색 | O(n) | O(n) | 순차 탐색 |

## 삽입/삭제 과정

### 중간 삽입 (B 뒤에 X 삽입)
```
Before:
[A] ──▶ [B] ──▶ [C]

Step 1: X.next = B.next (X가 C를 가리킴)
[A] ──▶ [B] ──▶ [C]
              [X] ──┘

Step 2: B.next = X (B가 X를 가리킴)
[A] ──▶ [B] ──▶ [X] ──▶ [C]

→ 포인터 2개만 변경! O(1) (위치를 이미 알 때)
```

### 삭제 (B 삭제)
```
Before:
[A] ──▶ [B] ──▶ [C]

Step 1: A.next = B.next
[A] ──────────▶ [C]
         [B] (가비지 컬렉션 대상)

→ 포인터 1개만 변경!
```

## Array vs Linked List 비교

| 기준 | Array | Linked List |
|------|-------|-------------|
| 메모리 배치 | 연속 | 불연속 |
| 인덱스 접근 | O(1) ✅ | O(n) ❌ |
| 삽입/삭제 | O(n) | O(1)* |
| 메모리 효율 | 좋음 | 포인터 추가 공간 |
| 캐시 성능 | 좋음 (locality) | 나쁨 |
| 크기 변경 | 재할당 필요 | 자유로움 |

> *위치를 이미 알고 있을 때

## 실전 사용 예시

| 사용처 | 이유 |
|--------|------|
| 브라우저 뒤로가기/앞으로 | Doubly Linked List |
| 음악 플레이리스트 반복 | Circular Linked List |
| LRU 캐시 | Doubly Linked List + HashMap |
| 다항식 연산 | 각 항을 노드로 표현 |

## 구현 예시 (Python)

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class SinglyLinkedList:
    def __init__(self):
        self.head = None

    def prepend(self, data):
        """맨 앞에 삽입 - O(1)"""
        new_node = Node(data)
        new_node.next = self.head
        self.head = new_node

    def append(self, data):
        """맨 뒤에 삽입 - O(n)"""
        new_node = Node(data)
        if not self.head:
            self.head = new_node
            return
        current = self.head
        while current.next:
            current = current.next
        current.next = new_node

    def delete(self, data):
        """값으로 삭제 - O(n)"""
        if not self.head:
            return
        if self.head.data == data:
            self.head = self.head.next
            return
        current = self.head
        while current.next:
            if current.next.data == data:
                current.next = current.next.next
                return
            current = current.next

    def display(self):
        elements = []
        current = self.head
        while current:
            elements.append(str(current.data))
            current = current.next
        return " -> ".join(elements) + " -> None"
```

> **TODO(human):** DoublyLinkedList를 구현해보세요. `prev` 포인터를 관리하는 것이 핵심입니다.

## 면접 포인트

1. **"배열 vs 링크드리스트 언제 쓰나요?"** → 접근 패턴(인덱스 vs 삽입삭제)과 캐시 성능 설명
2. **"LRU 캐시를 구현하세요"** → Doubly Linked List + HashMap (O(1) 접근+삭제)
3. **"링크드리스트 뒤집기"** → 포인터 3개(prev, curr, next) 활용
4. **"사이클 탐지"** → Floyd's Cycle Detection (토끼와 거북이)
