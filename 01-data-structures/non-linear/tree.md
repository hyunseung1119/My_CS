# Tree (트리)

## 한 줄 정의
> **계층적 관계**를 표현하는 비선형 자료구조. 루트(root)에서 시작하여 자식 노드로 뻗어나간다.

## 핵심 용어

```
          [CEO]           ← Root (루트)
         /     \
      [CTO]   [CFO]      ← 내부 노드 (Internal Node)
      /   \      \
   [Dev] [QA]  [Finance]  ← Leaf (리프, 자식 없음)

• 부모(Parent): CTO의 부모 = CEO
• 자식(Child): CTO의 자식 = Dev, QA
• 형제(Sibling): Dev와 QA (같은 부모)
• 깊이(Depth): Root에서 해당 노드까지 거리 (Dev = 2)
• 높이(Height): 해당 노드에서 가장 먼 리프까지 거리
• 레벨(Level): 깊이와 같은 의미
• 차수(Degree): 자식 노드의 수 (CTO = 2)
```

## 트리의 종류

### 1. 이진 트리 (Binary Tree)
```
자식이 최대 2개인 트리

       [1]
      /   \
    [2]   [3]
   /  \
 [4]  [5]
```

### 2. 완전 이진 트리 (Complete Binary Tree)
```
마지막 레벨 빼고 모두 채워짐, 마지막은 왼쪽부터

   ✅ 완전        ❌ 불완전
     [1]            [1]
    /   \          /   \
  [2]   [3]      [2]   [3]
  / \              \
[4] [5]           [5]
```

### 3. 포화 이진 트리 (Perfect Binary Tree)
```
모든 레벨이 완전히 채워진 트리

     [1]          노드 수 = 2^h+1 - 1
    /   \         높이 3 → 노드 15개
  [2]   [3]
 / \   / \
[4][5][6][7]
```

### 4. 이진 탐색 트리 (BST) → 별도 문서
### 5. AVL / Red-Black Tree → 별도 문서
### 6. B-Tree → 별도 문서 (DB 인덱스)

## 트리 순회 (Traversal)

```
        [1]
       /   \
     [2]   [3]
    /  \
  [4]  [5]
```

### 전위 순회 (Pre-order): Root → Left → Right
```
방문 순서: 1 → 2 → 4 → 5 → 3
용도: 트리 복사, 직렬화
```

### 중위 순회 (In-order): Left → Root → Right
```
방문 순서: 4 → 2 → 5 → 1 → 3
용도: BST에서 정렬된 순서 출력
```

### 후위 순회 (Post-order): Left → Right → Root
```
방문 순서: 4 → 5 → 2 → 3 → 1
용도: 트리 삭제 (자식 먼저 삭제)
```

### 레벨 순회 (Level-order / BFS)
```
방문 순서: 1 → 2 → 3 → 4 → 5
용도: 레벨별 처리, 최단 경로
큐를 사용하여 구현
```

## 순회 구현 (Python)

```python
class TreeNode:
    def __init__(self, val):
        self.val = val
        self.left = None
        self.right = None

def preorder(node):
    if not node:
        return []
    return [node.val] + preorder(node.left) + preorder(node.right)

def inorder(node):
    if not node:
        return []
    return inorder(node.left) + [node.val] + inorder(node.right)

def postorder(node):
    if not node:
        return []
    return postorder(node.left) + postorder(node.right) + [node.val]

def levelorder(root):
    if not root:
        return []
    from collections import deque
    queue = deque([root])
    result = []
    while queue:
        node = queue.popleft()
        result.append(node.val)
        if node.left:
            queue.append(node.left)
        if node.right:
            queue.append(node.right)
    return result
```

## 실전 사용처

| 사용처 | 트리 종류 |
|--------|----------|
| 파일 시스템 | 일반 트리 |
| HTML DOM | 일반 트리 |
| DB 인덱스 | B-Tree, B+Tree |
| 자동완성 | Trie |
| 힙/우선순위큐 | Complete Binary Tree |
| 정렬된 데이터 | BST, AVL, Red-Black |

## 면접 포인트

1. **"트리와 그래프의 차이?"** → 트리: 사이클 없음, 루트 존재, n노드에 n-1간선
2. **"BT vs BST?"** → BST는 왼쪽 < 루트 < 오른쪽 정렬 조건
3. **"4가지 순회를 설명하세요"** → Pre/In/Post/Level + 각 용도

> **TODO(human):** 반복문(iterative)으로 전위 순회를 구현해보세요 (스택 사용).
