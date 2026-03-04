# Graph (그래프)

## 한 줄 정의
> **정점(Vertex)**과 **간선(Edge)**으로 관계를 표현하는 자료구조

## 핵심 용어

```
   (A)───────(B)
    |  \      |
    |   \     |
    |    \    |
   (C)───(D)──(E)

• 정점(Vertex/Node): A, B, C, D, E
• 간선(Edge): 정점 간 연결선
• 차수(Degree): 연결된 간선 수 (D의 차수 = 3)
• 경로(Path): A → D → E
• 사이클(Cycle): A → B → D → A
```

## 그래프 종류

```
무방향 그래프              방향 그래프 (Directed)
(Undirected)
A ── B                   A ──▶ B
양방향 통행               A→B만 가능

가중치 그래프              비가중치 그래프
(Weighted)
A ──5── B                A ── B
간선에 비용/가중치         모든 간선 동일
```

## 표현 방법

### 1. 인접 행렬 (Adjacency Matrix)
```
    A  B  C  D
A [ 0, 1, 1, 0 ]
B [ 1, 0, 0, 1 ]
C [ 1, 0, 0, 1 ]
D [ 0, 1, 1, 0 ]

장점: 간선 존재 확인 O(1)
단점: 공간 O(V²), 희소 그래프에서 낭비
적합: 간선이 많은 밀집 그래프
```

### 2. 인접 리스트 (Adjacency List)
```
A → [B, C]
B → [A, D]
C → [A, D]
D → [B, C]

장점: 공간 O(V + E), 이웃 순회 효율적
단점: 간선 존재 확인 O(V)
적합: 간선이 적은 희소 그래프 (대부분의 실제 그래프)
```

## 인접 행렬 vs 인접 리스트

| 연산 | 인접 행렬 | 인접 리스트 |
|------|----------|------------|
| 공간 | O(V²) | O(V + E) |
| 간선 확인 | O(1) | O(degree) |
| 이웃 순회 | O(V) | O(degree) |
| 간선 추가 | O(1) | O(1) |
| 적합한 경우 | 밀집 그래프 | 희소 그래프 |

## 그래프 탐색

### BFS (너비 우선 탐색) — 큐 사용
```
시작: A
      A
     / \
    B   C
   / \
  D   E

Queue: [A] → 방문: A
Queue: [B,C] → 방문: B
Queue: [C,D,E] → 방문: C
Queue: [D,E] → 방문: D
Queue: [E] → 방문: E

순서: A → B → C → D → E (레벨별)
용도: 최단 경로 (비가중치), 레벨별 탐색
```

### DFS (깊이 우선 탐색) — 스택/재귀 사용
```
시작: A
      A
     / \
    B   C
   / \
  D   E

Stack: [A] → 방문: A
Stack: [C,B] → 방문: B (스택이라 나중에 넣은 것 먼저)
Stack: [C,E,D] → 방문: D
Stack: [C,E] → 방문: E
Stack: [C] → 방문: C

순서: A → B → D → E → C (깊이 우선)
용도: 경로 탐색, 사이클 감지, 위상 정렬
```

### BFS vs DFS 비교

```
미로 찾기 비유:

BFS: 한 발짝씩 모든 방향으로 퍼져나감 (물 퍼지듯)
     → 최단 경로 보장!

DFS: 한 방향으로 끝까지 가고, 막히면 되돌아옴
     → 경로 존재 여부 확인에 적합
```

## 실전 사용처

| 사용처 | 그래프 종류 | 알고리즘 |
|--------|-----------|---------|
| 네비게이션 | 가중치 방향 | 다익스트라 |
| SNS 친구 추천 | 무방향 | BFS |
| 수강 순서 | 방향 (DAG) | 위상 정렬 |
| 네트워크 라우팅 | 가중치 | 최소 신장 트리 |
| 웹 크롤링 | 방향 | BFS |

## 구현 (Python)

```python
# 인접 리스트 (가장 일반적)
from collections import defaultdict, deque

class Graph:
    def __init__(self):
        self.adj = defaultdict(list)

    def add_edge(self, u, v):
        self.adj[u].append(v)
        self.adj[v].append(u)  # 무방향

    def bfs(self, start):
        visited = {start}
        queue = deque([start])
        result = []
        while queue:
            node = queue.popleft()
            result.append(node)
            for neighbor in self.adj[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)
        return result

    def dfs(self, start):
        visited = set()
        result = []
        self._dfs_helper(start, visited, result)
        return result

    def _dfs_helper(self, node, visited, result):
        visited.add(node)
        result.append(node)
        for neighbor in self.adj[node]:
            if neighbor not in visited:
                self._dfs_helper(neighbor, visited, result)
```

## 면접 포인트

1. **"BFS vs DFS?"** → BFS: 최단경로, 큐 / DFS: 경로탐색, 스택/재귀
2. **"그래프 사이클 감지?"** → DFS + 방문 상태 (미방문/진행중/완료)
3. **"인접 행렬 vs 리스트?"** → 밀집 vs 희소, 공간 O(V²) vs O(V+E)
4. **"위상 정렬?"** → DAG에서 선행 조건 순서 결정 (DFS 또는 Kahn's Algorithm)

> **TODO(human):** 방향 그래프에서 사이클을 감지하는 DFS를 구현해보세요.
