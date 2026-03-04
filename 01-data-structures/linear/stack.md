# Stack (스택)

## 한 줄 정의
> **LIFO (Last In, First Out)** — 마지막에 넣은 것을 먼저 꺼내는 자료구조

## 핵심 개념

### 동작 원리
```
push(A)   push(B)   push(C)   pop()     pop()
                                → C       → B
┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐
│     │  │     │  │  C  │  │     │  │     │
│     │  │  B  │  │  B  │  │  B  │  │     │
│  A  │  │  A  │  │  A  │  │  A  │  │  A  │
└─────┘  └─────┘  └─────┘  └─────┘  └─────┘

프링글스 통을 생각하자! 🥫
→ 마지막에 넣은 칩을 먼저 꺼낸다
```

### 주요 연산

| 연산 | 시간복잡도 | 설명 |
|------|-----------|------|
| push(item) | O(1) | 스택 맨 위에 추가 |
| pop() | O(1) | 스택 맨 위 제거 + 반환 |
| peek/top() | O(1) | 맨 위 확인 (제거 안 함) |
| isEmpty() | O(1) | 비어있는지 확인 |

## 실전 사용처

```
1. 함수 호출 스택 (Call Stack)
   ┌──────────────┐
   │  func_C()    │  ← 현재 실행 중
   │  func_B()    │
   │  func_A()    │
   │  main()      │
   └──────────────┘
   → 재귀가 깊으면 Stack Overflow!

2. 브라우저 뒤로가기
   방문: A → B → C → D
   뒤로: [A, B, C]  현재: D → pop → C

3. 실행 취소 (Undo)
   작업: 입력A → 입력B → 삭제C
   Undo: [입력A, 입력B] 삭제C 취소!

4. 괄호 검증
   "({[]})" → 유효 ✅
   "({[}])" → 무효 ❌
```

## 대표 문제: 괄호 검증

```
입력: "({[]})"

처리 과정:
'(' → push  Stack: ['(']
'{' → push  Stack: ['(', '{']
'[' → push  Stack: ['(', '{', '[']
']' → pop '[' 매칭! Stack: ['(', '{']
'}' → pop '{' 매칭! Stack: ['(']
')' → pop '(' 매칭! Stack: []

Stack이 비었으므로 → 유효! ✅
```

## 구현 예시 (Python)

```python
class Stack:
    def __init__(self):
        self._items = []

    def push(self, item):
        self._items.append(item)

    def pop(self):
        if self.is_empty():
            raise IndexError("Stack is empty")
        return self._items.pop()

    def peek(self):
        if self.is_empty():
            raise IndexError("Stack is empty")
        return self._items[-1]

    def is_empty(self):
        return len(self._items) == 0

    def size(self):
        return len(self._items)
```

## 면접 포인트

1. **"스택으로 큐를 구현하세요"** → 스택 2개 사용 (push용 + pop용)
2. **"후위 표기식 계산"** → 숫자 push, 연산자 만나면 pop 2개 후 계산 결과 push
3. **"스택 오버플로우란?"** → 함수 호출이 너무 깊어서 콜 스택 메모리 초과
4. **"min() O(1) 스택"** → 별도의 min 스택을 병렬로 유지

> **TODO(human):** 스택 2개로 큐를 구현해보세요.
