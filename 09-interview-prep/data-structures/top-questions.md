# 자료구조 면접 질문 TOP 20

## 답변 형식 안내

```
각 질문의 답변 구조:
- 핵심 답변 (30초): 면접관에게 처음 던지는 간결한 답변
- 상세 설명 (2분): 원리, 비교, 사용 사례 포함
- 꼬리질문 대비: 깊은 이해를 증명하는 추가 내용
```

---

## Q1. Array(배열)와 LinkedList(연결 리스트)의 차이는?

### 핵심 답변 (30초)

배열은 연속된 메모리를 사용해 인덱스로 O(1) 접근이 가능하고, 연결 리스트는 포인터로 연결된 비연속 메모리 구조로 삽입/삭제가 O(1)입니다. 접근 패턴에 따라 선택이 달라집니다.

### 상세 설명 (2분)

```
[Array 메모리 구조]
index:  [0]  [1]  [2]  [3]  [4]
value:  [10] [20] [30] [40] [50]
addr:   100  104  108  112  116   <- 연속된 주소

[LinkedList 메모리 구조]
[10|*] --> [20|*] --> [30|*] --> [40|null]
  |            |          |
 100          550        203      <- 비연속 주소
```

**시간 복잡도 비교**:

```
+------------------+----------+---------------+
| 연산             | Array    | LinkedList    |
+------------------+----------+---------------+
| 접근 (index)     | O(1)     | O(n)          |
| 탐색             | O(n)     | O(n)          |
| 맨 앞 삽입/삭제  | O(n)     | O(1)          |
| 맨 뒤 삽입       | O(1)*    | O(1) (tail)   |
| 중간 삽입/삭제   | O(n)     | O(n) 탐색후   |
+------------------+----------+---------------+
*동적 배열의 경우 O(n) 가끔 (resizing)
```

**사용 사례**:
- Array: 인덱스 접근이 빈번, 크기 고정, 캐시 효율 필요
- LinkedList: 잦은 삽입/삭제, 크기가 동적으로 변함

### 꼬리질문 대비

**Q: 동적 배열(Dynamic Array, ArrayList)의 resizing은 어떻게 동작하나요?**

용량 초과 시 보통 2배 크기의 새 배열을 할당하고 전체를 복사합니다. 이 연산이 O(n)이지만, **분할 상각(Amortized) 분석**으로 평균 O(1)입니다. n번 삽입 시 총 복사 횟수가 n에 비례하기 때문입니다.

**Q: Cache 관점에서 배열이 유리한 이유는?**

배열은 메모리가 연속되어 있어 CPU 캐시 지역성(Cache Locality)이 좋습니다. 한 원소에 접근 시 인접 원소들이 캐시 라인에 함께 로드되어 캐시 히트율이 높습니다.

---

## Q2. Stack(스택)과 Queue(큐)의 차이와 활용 사례는?

### 핵심 답변 (30초)

스택은 LIFO(후입선출), 큐는 FIFO(선입선출) 구조입니다. 스택은 함수 호출 스택, 괄호 검사에 쓰이고, 큐는 BFS, 작업 대기열에 사용됩니다.

### 상세 설명 (2분)

```
[Stack - LIFO]

push(1) push(2) push(3)
  |
  v
+---+
| 3 | <- TOP (마지막 들어온 것이 먼저 나감)
+---+
| 2 |
+---+
| 1 |
+---+
pop() -> 3 반환

[Queue - FIFO]

enqueue(1) enqueue(2) enqueue(3)
  |
  v
FRONT -> [1][2][3] -> REAR
dequeue() -> 1 반환 (처음 들어온 것이 먼저 나감)
```

**활용 사례**:

```
Stack 활용:
  - 함수 호출 스택 (Call Stack)
  - 괄호 유효성 검사 "()[]{}"
  - 뒤로 가기 (브라우저 히스토리)
  - DFS (Depth-First Search) 구현
  - 수식 계산 (후위 표기법)
  - Undo/Redo 기능

Queue 활용:
  - BFS (Breadth-First Search)
  - 프린터 대기열
  - 운영체제 프로세스 스케줄링
  - 메시지 큐 (Kafka, RabbitMQ)
  - 버퍼 (키보드 입력)
```

### 꼬리질문 대비

**Q: Deque(데크)는 무엇인가요?**

Double-Ended Queue의 약자로, 양쪽 끝에서 삽입/삭제가 모두 가능한 자료구조입니다. 스택과 큐의 기능을 모두 지원하며, 슬라이딩 윈도우 최댓값 문제에서 O(n)으로 해결할 때 유용합니다.

**Q: 스택 두 개로 큐를 구현하는 방법은?**

```
inbox  = []   (enqueue용)
outbox = []   (dequeue용)

enqueue: inbox에 push
dequeue: outbox가 비어있으면 inbox 전체를 outbox로 이동 후 pop

분할 상각 시간복잡도: O(1)
```

---

## Q3. Hash Table(해시 테이블)의 충돌(Collision) 해결 방법은?

### 핵심 답변 (30초)

해시 충돌은 서로 다른 키가 같은 해시값을 가질 때 발생합니다. 해결 방법은 체이닝(Chaining)과 개방 주소법(Open Addressing)이 있으며, 각각 연결 리스트/배열로 충돌을 처리합니다.

### 상세 설명 (2분)

```
[Chaining - 체이닝]

해시 함수: key % 5

index 0: [10] -> [15] -> null
index 1: [1]  -> null
index 2: [7]  -> [12] -> null
index 3: null
index 4: [4]  -> null

각 버킷이 연결 리스트를 가짐
충돌 시 리스트에 추가 (O(1) 삽입)
탐색: 평균 O(1), 최악 O(n) (모두 같은 버킷)

[Open Addressing - 개방 주소법]

Linear Probing (선형 탐사):
충돌 시 다음 빈 슬롯 탐색 (+1, +2, ...)

Quadratic Probing (이차 탐사):
충돌 시 (+1, +4, +9, ...) 간격으로 탐색

Double Hashing (이중 해싱):
두 번째 해시 함수로 간격 결정
```

**비교**:

```
+------------------+----------------------+----------------------+
| 기준             | Chaining             | Open Addressing      |
+------------------+----------------------+----------------------+
| 구현 복잡도      | 단순                 | 복잡                 |
| 메모리 효율      | 낮음 (포인터 오버헤드)| 높음                 |
| 로드팩터 허용치  | 1 이상 가능          | 0.7 이하 권장        |
| 캐시 효율        | 낮음                 | 높음                 |
| 삭제             | 쉬움                 | 복잡 (삭제 마커 필요) |
+------------------+----------------------+----------------------+
```

### 꼬리질문 대비

**Q: 로드 팩터(Load Factor)란?**

로드 팩터 = 저장된 항목 수 / 버킷(슬롯) 수. Java HashMap은 0.75를 임계값으로 사용. 초과 시 버킷 수를 2배로 늘리고 재해싱(Rehashing)합니다.

**Q: 좋은 해시 함수의 조건은?**

1. 결정론적 (같은 키 -> 항상 같은 해시)
2. 균등 분포 (충돌 최소화)
3. 빠른 계산 O(1)
4. 눈사태 효과 (키 1비트 변화 -> 해시 크게 변함)

---

## Q4. Binary Tree(이진 트리) 순회 3가지를 설명하세요.

### 핵심 답변 (30초)

전위(Pre-order): 루트-왼쪽-오른쪽, 중위(In-order): 왼쪽-루트-오른쪽, 후위(Post-order): 왼쪽-오른쪽-루트입니다. BST의 중위 순회는 정렬된 순서를 반환합니다.

### 상세 설명 (2분)

```
[예시 트리]
        1
       / \
      2   3
     / \
    4   5

전위(Pre-order): 1 -> 2 -> 4 -> 5 -> 3
중위(In-order):  4 -> 2 -> 5 -> 1 -> 3
후위(Post-order): 4 -> 5 -> 2 -> 3 -> 1
레벨(Level-order): 1 -> 2 -> 3 -> 4 -> 5 (BFS)
```

```javascript
// 재귀적 구현
function preorder(node) {
  if (!node) return;
  visit(node);         // 루트 먼저
  preorder(node.left);
  preorder(node.right);
}

function inorder(node) {
  if (!node) return;
  inorder(node.left);
  visit(node);         // 중간 (BST: 정렬 순서)
  inorder(node.right);
}

function postorder(node) {
  if (!node) return;
  postorder(node.left);
  postorder(node.right);
  visit(node);         // 루트 마지막
}
```

**활용**:
- 전위: 트리 복사, 직렬화
- 중위: BST에서 정렬된 순서 출력
- 후위: 트리 삭제, 수식 트리 계산
- 레벨: BFS, 최단 경로

### 꼬리질문 대비

**Q: 재귀 없이 중위 순회를 구현하면?**

스택을 이용합니다. 현재 노드를 스택에 push하며 왼쪽으로 계속 이동. 더 이상 없으면 pop하여 방문하고 오른쪽 서브트리로 이동.

---

## Q5. BST(이진 탐색 트리)의 문제점과 해결 방법은?

### 핵심 답변 (30초)

BST는 정렬된 입력 시 한쪽으로만 치우쳐 O(n)으로 성능이 저하됩니다. 이를 해결하기 위해 AVL 트리나 Red-Black 트리 같은 자가 균형 BST를 사용합니다.

### 상세 설명 (2분)

```
[편향 BST 문제]
1, 2, 3, 4, 5 순서로 삽입:

1
 \
  2
   \
    3
     \
      4
       \
        5    <- 연결 리스트와 다름없음! O(n)

[균형 잡힌 BST]
        3
       / \
      2   4
     /     \
    1       5     <- O(log n) 보장
```

**자가 균형 BST 비교**:

```
+------------------+------------------+------------------+
| 종류             | 균형 조건        | 사용             |
+------------------+------------------+------------------+
| AVL Tree         | 높이 차이 <= 1   | 읽기 많을 때     |
| Red-Black Tree   | 느슨한 균형      | 삽입/삭제 많을 때|
| B-Tree           | 다방향 균형      | DB 인덱스        |
| B+Tree           | 리프에 데이터    | DB 인덱스 (주로) |
+------------------+------------------+------------------+
```

### 꼬리질문 대비

**Q: Red-Black Tree의 규칙은?**

1. 모든 노드는 빨간색 또는 검은색
2. 루트는 검은색
3. 빨간 노드의 자식은 검은색 (빨간-빨간 불허)
4. 모든 리프까지의 검은색 노드 수 동일

---

## Q6. Heap(힙)의 구조와 활용은?

### 핵심 답변 (30초)

힙은 완전 이진 트리로, 최대 힙은 부모가 항상 자식보다 크고, 최소 힙은 부모가 항상 자식보다 작습니다. 우선순위 큐 구현에 사용되며, 삽입/삭제가 O(log n)입니다.

### 상세 설명 (2분)

```
[최대 힙 구조]

        100
       /    \
      50      80
     /  \   /   \
    30  20  60  70

배열로 표현:
index: [0] [1] [2] [3] [4] [5] [6]
value: [100][50][80][30][20][60][70]

부모 인덱스: (i-1) / 2
왼쪽 자식: 2*i + 1
오른쪽 자식: 2*i + 2
```

**힙 연산**:

```
삽입 (Push): O(log n)
  1. 맨 끝에 추가
  2. 부모와 비교하며 위로 올림 (Heapify Up)

삭제 (Pop): O(log n)
  1. 루트 제거 (최댓값/최솟값)
  2. 맨 끝 원소를 루트로 이동
  3. 자식과 비교하며 아래로 내림 (Heapify Down)

힙 구축 (Heapify): O(n)
  배열에서 힙을 구축하는 것은 O(n)
  (O(n log n)이 아님! - 수학적 증명)
```

**활용**:
- 우선순위 큐 (Priority Queue)
- 힙 정렬 (Heap Sort) O(n log n)
- 다익스트라 최단 경로 알고리즘
- K번째 큰/작은 원소 찾기
- 중앙값 실시간 계산 (최대힙 + 최소힙)

### 꼬리질문 대비

**Q: 두 힙으로 실시간 중앙값을 어떻게 구하나요?**

최대 힙 (작은 절반) + 최소 힙 (큰 절반)을 유지합니다. 두 힙의 크기 차이가 1 이하가 되도록 조정하면 중앙값은 최대 힙의 루트입니다.

---

## Q7. Graph(그래프) BFS와 DFS의 차이는?

### 핵심 답변 (30초)

BFS는 큐를 이용해 너비 우선 탐색으로 최단 경로 보장, DFS는 스택/재귀로 깊이 우선 탐색하며 경로 탐색이나 사이클 감지에 유용합니다.

### 상세 설명 (2분)

```
[그래프]
    1
   / \
  2   3
 / \   \
4   5   6

BFS (큐 사용):
  방문 순서: 1 -> 2 -> 3 -> 4 -> 5 -> 6
  (레벨별로 탐색)

DFS (스택/재귀):
  방문 순서: 1 -> 2 -> 4 -> 5 -> 3 -> 6
  (한 경로를 끝까지 탐색)
```

```javascript
// BFS - Queue 사용
function bfs(graph, start) {
  const visited = new Set([start]);
  const queue = [start];

  while (queue.length > 0) {
    const node = queue.shift(); // dequeue
    console.log(node);

    for (const neighbor of graph[node]) {
      if (!visited.has(neighbor)) {
        visited.add(neighbor);
        queue.push(neighbor);
      }
    }
  }
}

// DFS - 재귀
function dfs(graph, node, visited = new Set()) {
  visited.add(node);
  console.log(node);

  for (const neighbor of graph[node]) {
    if (!visited.has(neighbor)) {
      dfs(graph, neighbor, visited);
    }
  }
}
```

**비교**:

```
+------------------+--------------------+--------------------+
| 기준             | BFS                | DFS                |
+------------------+--------------------+--------------------+
| 자료구조         | Queue              | Stack / 재귀       |
| 최단 경로        | 보장 (가중치 없는) | 미보장             |
| 메모리           | 많이 사용          | 적게 사용          |
| 완전성           | 완전 (유한 그래프) | 완전               |
| 최적성           | 최적               | 비최적             |
| 활용             | 최단 경로, 레벨    | 위상정렬, 사이클   |
+------------------+--------------------+--------------------+
```

**활용 사례**:
- BFS: 소셜 네트워크 친구 탐색, 미로 최단 경로, 레벨별 트리 출력
- DFS: 위상 정렬, 사이클 감지, 연결 요소, 미로 경로 존재 여부

### 꼬리질문 대비

**Q: DFS로 사이클을 감지하는 방법은?**

방문 상태를 세 가지로 구분합니다: 미방문(WHITE), 현재 경로에 있는 중(GRAY), 완료(BLACK). DFS 중 GRAY 노드를 다시 만나면 사이클 존재.

---

## Q8. Trie(트라이) 자료구조는 무엇인가요?

### 핵심 답변 (30초)

트라이는 문자열을 문자 단위로 저장하는 트리 구조로, 검색/삽입이 O(L) (L=문자열 길이)입니다. 자동완성, 사전, IP 라우팅에 사용됩니다.

### 상세 설명 (2분)

```
[Trie 구조 - "cat", "car", "dog" 저장]

root
├── c
│   └── a
│       ├── t (*)  <- "cat" 완성
│       └── r (*)  <- "car" 완성
└── d
    └── o
        └── g (*)  <- "dog" 완성

(*): 단어 끝 표시
```

```javascript
class TrieNode {
  constructor() {
    this.children = {};  // 자식 노드들
    this.isEnd = false;  // 단어 끝 여부
  }
}

class Trie {
  constructor() {
    this.root = new TrieNode();
  }

  insert(word) {
    let node = this.root;
    for (const char of word) {
      if (!node.children[char]) {
        node.children[char] = new TrieNode();
      }
      node = node.children[char];
    }
    node.isEnd = true;
  }

  search(word) {
    let node = this.root;
    for (const char of word) {
      if (!node.children[char]) return false;
      node = node.children[char];
    }
    return node.isEnd;
  }

  startsWith(prefix) {
    let node = this.root;
    for (const char of prefix) {
      if (!node.children[char]) return false;
      node = node.children[char];
    }
    return true;
  }
}
```

### 꼬리질문 대비

**Q: Trie의 단점과 대안은?**

메모리 사용량이 많습니다 (각 노드가 알파벳 수만큼 자식 포인터 유지). 대안으로 Compressed Trie (Patricia Trie)를 사용하면 공통 접두사를 하나의 엣지로 압축합니다.

---

## Q9. Union-Find(유니온 파인드) 자료구조를 설명하세요.

### 핵심 답변 (30초)

Union-Find는 원소들의 집합을 관리하며, 두 원소가 같은 집합인지 O(α(n))으로 확인하고 두 집합을 합치는 자료구조입니다. 사이클 감지, MST 크루스칼 알고리즘에 사용됩니다.

### 상세 설명 (2분)

```
[Union-Find 동작]

초기: {1}, {2}, {3}, {4}, {5}
parent = [0, 1, 2, 3, 4, 5]

union(1, 2): {1,2}, {3}, {4}, {5}
union(3, 4): {1,2}, {3,4}, {5}
union(1, 3): {1,2,3,4}, {5}

find(2) == find(4)? -> 1 == 1 -> 같은 집합!
find(2) == find(5)? -> 1 != 5 -> 다른 집합!
```

```javascript
class UnionFind {
  constructor(n) {
    this.parent = Array.from({ length: n }, (_, i) => i);
    this.rank = new Array(n).fill(0);
  }

  find(x) {
    // 경로 압축 (Path Compression)
    if (this.parent[x] !== x) {
      this.parent[x] = this.find(this.parent[x]);
    }
    return this.parent[x];
  }

  union(x, y) {
    const px = this.find(x);
    const py = this.find(y);
    if (px === py) return false; // 이미 같은 집합

    // 랭크 기반 합치기 (Union by Rank)
    if (this.rank[px] < this.rank[py]) {
      this.parent[px] = py;
    } else if (this.rank[px] > this.rank[py]) {
      this.parent[py] = px;
    } else {
      this.parent[py] = px;
      this.rank[px]++;
    }
    return true;
  }
}
```

### 꼬리질문 대비

**Q: 경로 압축(Path Compression)이란?**

find 연산 중 거쳐가는 모든 노드의 부모를 루트로 직접 연결. 다음 find 시 O(1). 랭크 합치기(Union by Rank)와 함께 사용 시 시간복잡도가 O(α(n)) (사실상 상수).

---

## Q10. Stack으로 최솟값을 O(1)에 찾는 방법은?

### 핵심 답변 (30초)

보조 스택(min stack)을 두어 각 상태에서의 최솟값을 기록합니다. push 시 현재까지의 최솟값을 min 스택에도 push, pop 시 함께 pop하면 O(1)으로 현재 최솟값을 얻습니다.

### 상세 설명 (2분)

```
[Min Stack 동작]

main stack: []
min  stack: []

push(5): main=[5],    min=[5]
push(3): main=[5,3],  min=[5,3]   <- 3이 새 최솟값
push(7): main=[5,3,7],min=[5,3,3] <- 7>3이므로 min은 3 유지
push(1): main=[5,3,7,1],min=[5,3,3,1]

getMin() -> min 스택 top = 1

pop(): main=[5,3,7], min=[5,3,3]
getMin() -> 3
```

```javascript
class MinStack {
  constructor() {
    this.stack = [];
    this.minStack = [];
  }

  push(val) {
    this.stack.push(val);
    const currentMin = this.minStack.length > 0
      ? Math.min(val, this.minStack[this.minStack.length - 1])
      : val;
    this.minStack.push(currentMin);
  }

  pop() {
    this.stack.pop();
    this.minStack.pop();
  }

  getMin() {
    return this.minStack[this.minStack.length - 1];
  }
}
```

---

## Q11. 해시 맵(HashMap)의 시간복잡도를 설명하세요.

### 핵심 답변 (30초)

평균 O(1) 삽입/삭제/검색이지만, 해시 충돌이 많아지면 최악 O(n)이 됩니다. 좋은 해시 함수와 적절한 로드 팩터가 평균 O(1)을 보장합니다.

### 상세 설명 (2분)

```
+------------------+----------+----------+
| 연산             | 평균     | 최악     |
+------------------+----------+----------+
| 삽입             | O(1)     | O(n)     |
| 삭제             | O(1)     | O(n)     |
| 검색             | O(1)     | O(n)     |
| 공간복잡도       | O(n)     | O(n)     |
+------------------+----------+----------+

최악 O(n): 모든 키가 같은 버킷으로 해시될 때
Java 8+: 버킷 내 8개 초과 시 LinkedList -> Red-Black Tree
         -> 최악 O(n) -> O(log n)으로 개선
```

### 꼬리질문 대비

**Q: TreeMap과 HashMap의 차이는?**

HashMap은 순서 없이 O(1), TreeMap은 키를 정렬된 순서로 유지하며 O(log n). 범위 쿼리나 정렬이 필요하면 TreeMap.

---

## Q12. 이중 연결 리스트(Doubly LinkedList)는 언제 사용하나요?

### 핵심 답변 (30초)

이중 연결 리스트는 앞뒤 양방향 순회가 필요할 때, 또는 특정 노드를 O(1)에 삭제해야 할 때 사용합니다. LRU 캐시 구현에서 HashMAP + Doubly LinkedList 조합이 대표적입니다.

### 상세 설명 (2분)

```
[LRU Cache = HashMap + Doubly LinkedList]

HashMap: key -> 노드 (O(1) 접근)
Doubly LinkedList: 사용 순서 유지 (앞=최근, 뒤=오래됨)

get(key):
  1. HashMap으로 노드 O(1) 접근
  2. 노드를 리스트 앞으로 이동 (최근 사용)

put(key, value):
  1. 존재하면 값 업데이트 + 앞으로 이동
  2. 없으면 앞에 추가
  3. 용량 초과면 리스트 맨 뒤(가장 오래된 것) 삭제
     + HashMap에서도 삭제
```

---

## Q13. 배열에서 중복을 O(n) 시간, O(1) 공간으로 찾는 방법은?

### 핵심 답변 (30초)

값 범위가 1~n이고 배열 크기가 n+1이면, 플로이드 사이클 감지 알고리즘(토끼와 거북이)을 배열 인덱스로 활용하거나, 비트 XOR을 이용할 수 있습니다.

### 상세 설명 (2분)

```javascript
// 방법 1: 인덱스 부호 반전 (값이 1~n일 때)
// 방문한 인덱스의 값을 음수로 표시
function findDuplicate(nums) {
  for (let i = 0; i < nums.length; i++) {
    const idx = Math.abs(nums[i]);
    if (nums[idx] < 0) return idx; // 이미 방문 = 중복!
    nums[idx] = -nums[idx];        // 방문 표시
  }
}
// 단점: 원본 배열 수정

// 방법 2: Floyd's Cycle Detection
// 배열을 연결 리스트처럼 취급 (값이 다음 인덱스)
function findDuplicateFloyd(nums) {
  let slow = nums[0], fast = nums[0];
  do {
    slow = nums[slow];
    fast = nums[nums[fast]];
  } while (slow !== fast);

  slow = nums[0];
  while (slow !== fast) {
    slow = nums[slow];
    fast = nums[fast];
  }
  return slow;
}
```

---

## Q14. 세그먼트 트리(Segment Tree)는 언제 필요한가요?

### 핵심 답변 (30초)

배열의 특정 범위에 대한 합, 최솟값, 최댓값 쿼리를 O(log n)에, 업데이트도 O(log n)에 처리해야 할 때 사용합니다. 일반 배열은 쿼리 O(n) vs 세그먼트 트리 O(log n).

### 상세 설명 (2분)

```
[배열: [1, 3, 5, 7, 9, 11]]

세그먼트 트리 (합 쿼리):
                [36] (0~5 합)
               /          \
           [9] (0~2)      [27] (3~5)
           /     \         /      \
       [4](0~1)  [5]  [16](3~4) [11]
       /     \
      [1]    [3]

범위 합 쿼리 [1~4]: O(log n)으로 해당 노드들만 합산
업데이트: 해당 원소부터 루트까지 O(log n)만 갱신
```

---

## Q15. 정렬된 배열 두 개를 합치는 방법은?

### 핵심 답변 (30초)

두 포인터를 사용해 각 배열을 순회하며 작은 쪽을 결과 배열에 추가합니다. O(n+m) 시간, O(n+m) 공간. 병합 정렬의 핵심 부분입니다.

```javascript
function mergeSortedArrays(arr1, arr2) {
  const result = [];
  let i = 0, j = 0;

  while (i < arr1.length && j < arr2.length) {
    if (arr1[i] <= arr2[j]) {
      result.push(arr1[i++]);
    } else {
      result.push(arr2[j++]);
    }
  }

  // 남은 원소 추가
  while (i < arr1.length) result.push(arr1[i++]);
  while (j < arr2.length) result.push(arr2[j++]);

  return result;
}
```

---

## Q16. 스택으로 괄호 유효성 검사를 어떻게 구현하나요?

### 핵심 답변 (30초)

여는 괄호는 스택에 push, 닫는 괄호가 나오면 스택 top과 매칭 확인. 모든 순회 후 스택이 비어있으면 유효합니다.

```javascript
function isValid(s) {
  const stack = [];
  const map = { ')': '(', ']': '[', '}': '{' };

  for (const char of s) {
    if ('([{'.includes(char)) {
      stack.push(char);
    } else {
      if (stack.pop() !== map[char]) return false;
    }
  }
  return stack.length === 0;
}
```

---

## Q17. Graph의 표현 방식을 비교하세요.

### 핵심 답변 (30초)

인접 행렬(Adjacency Matrix)은 O(1) 엣지 확인이 가능하나 O(V²) 공간, 인접 리스트(Adjacency List)는 O(V+E) 공간으로 희소 그래프에 효율적입니다.

```
[인접 행렬]
   1 2 3 4
1 [0,1,0,1]
2 [1,0,1,0]
3 [0,1,0,1]
4 [1,0,1,0]

장점: 엣지 존재 O(1) 확인
단점: 공간 O(V²), 모든 이웃 탐색 O(V)

[인접 리스트]
1: [2, 4]
2: [1, 3]
3: [2, 4]
4: [1, 3]

장점: 공간 O(V+E), 이웃 탐색 O(degree)
단점: 엣지 존재 확인 O(degree)
```

---

## Q18. Circular Queue(원형 큐)의 장점은?

### 핵심 답변 (30초)

일반 배열 큐에서 앞 원소 삭제 시 빈 공간이 낭비됩니다. 원형 큐는 포인터를 모듈러 연산으로 순환시켜 배열을 재사용합니다.

```
[일반 큐 문제]
초기:   [_][_][_][_]
enqueue: [A][B][C][_]
dequeue: [_][_][C][_] <- A 공간 낭비!
enqueue: 꽉 찼다고 판단 (실제론 공간 있음)

[원형 큐 해결]
head, tail 포인터를 % size로 순환
tail = (tail + 1) % size
head = (head + 1) % size
```

---

## Q19. 투 포인터(Two Pointer) 기법이란?

### 핵심 답변 (30초)

정렬된 배열에서 두 포인터를 양 끝이나 같은 방향으로 이동시켜 O(n²) 문제를 O(n)으로 해결하는 기법입니다. 합이 target인 쌍 찾기, 중복 제거 등에 활용됩니다.

```javascript
// 합이 target인 두 수 찾기 (정렬된 배열)
function twoSum(arr, target) {
  let left = 0, right = arr.length - 1;

  while (left < right) {
    const sum = arr[left] + arr[right];
    if (sum === target) return [left, right];
    if (sum < target) left++;    // 합 키우기
    else right--;                 // 합 줄이기
  }
  return null;
}
// O(n) 시간, O(1) 공간
```

---

## Q20. 슬라이딩 윈도우(Sliding Window)를 설명하세요.

### 핵심 답변 (30초)

배열에서 특정 크기의 연속 구간(윈도우)을 한 칸씩 이동시켜 O(n²)을 O(n)으로 줄이는 기법입니다. 연속 부분 배열의 최댓값 합, 최장 부분 문자열 등에 활용됩니다.

### 상세 설명 (2분)

```javascript
// 크기 k인 윈도우의 최대 합
function maxSumSubarray(arr, k) {
  let windowSum = arr.slice(0, k).reduce((a, b) => a + b, 0);
  let maxSum = windowSum;

  for (let i = k; i < arr.length; i++) {
    windowSum += arr[i] - arr[i - k]; // 새 원소 추가, 이전 원소 제거
    maxSum = Math.max(maxSum, windowSum);
  }
  return maxSum;
}

// 가변 크기 윈도우: 조건을 만족하는 최장 부분 문자열
function longestUniqueSubstring(s) {
  const charSet = new Set();
  let left = 0, maxLen = 0;

  for (let right = 0; right < s.length; right++) {
    while (charSet.has(s[right])) {
      charSet.delete(s[left++]);
    }
    charSet.add(s[right]);
    maxLen = Math.max(maxLen, right - left + 1);
  }
  return maxLen;
}
```

### 꼬리질문 대비

**Q: 슬라이딩 윈도우로 최솟값을 O(n)에 구하는 방법은?**

Monotonic Deque(단조 덱)를 사용합니다. 덱에는 현재 윈도우에서 유용한(최솟값 후보) 인덱스만 유지합니다. 새 원소보다 큰 덱의 뒤쪽 원소들을 제거하면 덱의 앞이 항상 최솟값.

---

## 전체 요약

```
자료구조 시간복잡도 요약
+------------------+--------+--------+--------+--------+
| 자료구조         | 접근   | 탐색   | 삽입   | 삭제   |
+------------------+--------+--------+--------+--------+
| Array            | O(1)   | O(n)   | O(n)   | O(n)   |
| LinkedList       | O(n)   | O(n)   | O(1)   | O(1)   |
| Stack/Queue      | O(n)   | O(n)   | O(1)   | O(1)   |
| HashMap          | N/A    | O(1)   | O(1)   | O(1)   |
| Binary Tree      | O(log n)| O(log n)| O(log n)| O(log n)|
| Heap (최댓값)    | O(1)   | O(n)   | O(log n)| O(log n)|
| Trie             | O(L)   | O(L)   | O(L)   | O(L)   |
+------------------+--------+--------+--------+--------+
L = 문자열 길이
```
