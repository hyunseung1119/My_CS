# Binary Search Tree (이진 탐색 트리, BST)

## 한 줄 정의
> **왼쪽 < 부모 < 오른쪽** 규칙을 만족하는 이진 트리. 이진 탐색을 트리 구조로 구현한 것.

## 핵심 규칙

```
        [8]
       /   \
     [3]   [10]
    /  \      \
  [1]  [6]   [14]
      /  \   /
    [4] [7] [13]

규칙: 모든 노드에서
  • 왼쪽 서브트리의 모든 값 < 현재 노드
  • 오른쪽 서브트리의 모든 값 > 현재 노드

중위 순회 결과: 1, 3, 4, 6, 7, 8, 10, 13, 14 (정렬!)
```

## 시간복잡도

| 연산 | 평균 | 최악 (편향) |
|------|------|------------|
| 탐색 | O(log n) | O(n) |
| 삽입 | O(log n) | O(n) |
| 삭제 | O(log n) | O(n) |

### 왜 최악이 O(n)?

```
균형 BST (높이 = log n)      편향 BST (높이 = n)
        [4]                   [1]
       /   \                    \
     [2]   [6]                  [2]
    / \   / \                     \
  [1][3][5][7]                    [3]
                                    \
                                    [4]  ← 링크드리스트와 같음!

→ 이것을 해결하기 위해 AVL, Red-Black Tree 등장
```

## 주요 연산

### 탐색
```
찾기: 6

[8]  → 6 < 8, 왼쪽으로
[3]  → 6 > 3, 오른쪽으로
[6]  → 찾았다!

→ 매 단계마다 절반을 제거 (이진 탐색과 같은 원리)
```

### 삽입
```
삽입: 5

[8] → 5 < 8, 왼쪽
[3] → 5 > 3, 오른쪽
[6] → 5 < 6, 왼쪽
[4] → 5 > 4, 오른쪽
→ [4]의 오른쪽에 [5] 삽입

→ 항상 리프 노드에 삽입
```

### 삭제 (3가지 경우)

```
Case 1: 리프 노드 삭제 → 그냥 삭제
  [3]          [3]
 /  \    →    /
[1] [6]      [1]
  (6 삭제)

Case 2: 자식 1개 → 자식이 부모 자리 대체
  [3]          [6]
    \    →    /
    [6]     [4]
   /
 [4]
  (3 삭제, 6이 올라감)

Case 3: 자식 2개 → 중위 후속자(inorder successor)로 대체
  [3]                [4]
 /  \      →        /  \
[1] [6]            [1] [6]
   /  \               /  \
 [4] [7]            [5] [7]
  \
  [5]
  (3 삭제 → 중위후속자 4로 대체)
  중위 후속자 = 오른쪽 서브트리의 최솟값
```

## 균형 BST

### AVL Tree
- 모든 노드에서 |왼쪽 높이 - 오른쪽 높이| ≤ 1
- 삽입/삭제 시 회전(rotation)으로 균형 유지
- 탐색이 빈번할 때 유리 (더 엄격한 균형)

### Red-Black Tree
- 각 노드가 빨강 또는 검정
- 루트와 리프(NIL)는 검정
- 빨강 노드의 자식은 검정
- 루트→리프 경로의 검정 노드 수 동일
- 삽입/삭제가 빈번할 때 유리 (회전 적음)

```
실전 사용:
• TreeMap, TreeSet (Java) → Red-Black Tree
• C++ std::map → Red-Black Tree
• DB 인덱스 → B-Tree (디스크 최적화 버전)
```

## 구현 예시 (Python)

```python
class BSTNode:
    def __init__(self, val):
        self.val = val
        self.left = None
        self.right = None

class BST:
    def __init__(self):
        self.root = None

    def insert(self, val):
        self.root = self._insert(self.root, val)

    def _insert(self, node, val):
        if not node:
            return BSTNode(val)
        if val < node.val:
            node.left = self._insert(node.left, val)
        elif val > node.val:
            node.right = self._insert(node.right, val)
        return node

    def search(self, val):
        return self._search(self.root, val)

    def _search(self, node, val):
        if not node or node.val == val:
            return node
        if val < node.val:
            return self._search(node.left, val)
        return self._search(node.right, val)
```

## 면접 포인트

1. **"BST vs Hash Table?"** → BST: 정렬 순서 유지, 범위 검색 가능 / Hash: O(1) 탐색
2. **"BST 삭제에서 중위 후속자란?"** → 오른쪽 서브트리의 최솟값, 삭제 노드 대체
3. **"AVL vs Red-Black?"** → AVL: 탐색 빠름(엄격 균형) / RB: 삽입삭제 빠름(느슨 균형)
4. **"BST에서 k번째 작은 값?"** → 중위 순회로 k번째 방문한 노드

> **TODO(human):** BST의 `delete` 메서드를 3가지 경우를 모두 처리하도록 구현해보세요.
