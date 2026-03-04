# Deque (덱 / Double-Ended Queue)

## 한 줄 정의
> **양쪽 끝에서 삽입/삭제가 모두 가능한** 큐. 스택과 큐의 기능을 모두 갖는다.

## 동작 원리
```
addFirst ──▶ ┌────┬────┬────┬────┐ ◀── addLast
removeFirst ◀── │ A  │ B  │ C  │ D  │ ──▶ removeLast
             └────┴────┴────┴────┘
             front              rear
```

## 시간복잡도 (모두 O(1))

| 연산 | 설명 |
|------|------|
| addFirst(item) | 앞에 추가 |
| addLast(item) | 뒤에 추가 |
| removeFirst() | 앞에서 제거 |
| removeLast() | 뒤에서 제거 |
| peekFirst() | 앞 확인 |
| peekLast() | 뒤 확인 |

## 활용: 슬라이딩 윈도우 최대값

```
배열: [1, 3, -1, -3, 5, 3, 6, 7], 윈도우 크기 k=3

덱을 이용해 현재 윈도우의 최대값 인덱스를 유지:
윈도우 [1, 3, -1]  → 최대 3
윈도우 [3, -1, -3] → 최대 3
윈도우 [-1, -3, 5] → 최대 5
→ O(n) 시간에 해결 가능!
```

## 구현 (Python)

```python
from collections import deque

d = deque()
d.appendleft(1)   # addFirst
d.append(2)        # addLast
d.popleft()        # removeFirst → 1
d.pop()            # removeLast → 2
```

## 면접 포인트
1. **"덱은 언제 쓰나?"** → 양쪽 삽입/삭제 필요 시, 슬라이딩 윈도우 문제
2. **"스택/큐 대신 덱?"** → 덱 하나로 스택(뒤 삽입/삭제), 큐(뒤 삽입/앞 삭제) 모두 가능
