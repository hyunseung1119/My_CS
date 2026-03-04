# 너비 우선 탐색 (BFS, Breadth-First Search)

## 한 줄 정의

**큐(Queue)**를 사용하여 시작 노드에서 가까운 노드(같은 레벨)부터 순서대로 탐색하며, 비가중치 그래프에서 **최단 경로**를 보장하는 그래프 탐색 알고리즘이다.

---

## 핵심 개념 (Core Concepts)

### 레벨별 탐색

```
BFS는 물결이 퍼지는 것처럼 레벨별로 탐색

         1         ← Level 0 (시작)
        / \
       2   3       ← Level 1
      / \   \
     4   5   6     ← Level 2
    /
   7               ← Level 3

BFS 탐색 순서: 1 → 2 → 3 → 4 → 5 → 6 → 7
              ↑레벨0  ↑─레벨1─↑  ↑──레벨2──↑  ↑레벨3
```

### 큐(Queue) 기반 동작

```
핵심: 먼저 발견한 노드를 먼저 처리 (FIFO - First In First Out)

큐에 시작 노드 삽입
while 큐가 비어있지 않음:
    현재 = 큐에서 꺼내기 (dequeue)
    현재의 미방문 이웃들을 모두 큐에 삽입
    방문 표시

→ 레벨별로 순차 처리됨을 보장
```

### 최단 경로 보장 원리

```
비가중치 그래프에서 BFS가 최단 경로를 보장하는 이유:

레벨 k의 노드들은 모두 시작점에서 k개의 간선만큼 떨어져 있음
레벨 k+1의 노드들은 레벨 k 노드들을 통해서만 도달 가능
→ BFS가 처음 노드를 방문할 때의 경로가 항상 최단 경로

주의: 가중치 그래프에서는 최단 경로 보장 안 됨
      → 가중치 있으면 다익스트라(Dijkstra) 사용!
```

---

## 시간/공간 복잡도 (Complexity)

```
┌──────┬──────────────┬──────────┐
│      │    시간      │   공간   │
├──────┼──────────────┼──────────┤
│ BFS  │   O(V + E)   │   O(V)   │
└──────┴──────────────┴──────────┘

V: 정점(Vertex) 수
E: 간선(Edge) 수

시간 O(V+E):
  각 정점 1번씩 방문: O(V)
  각 간선 1번씩 탐색: O(E)
  (인접 리스트 기준)

공간 O(V):
  방문 배열: O(V)
  큐 최대 크기: O(V) (최악: 모든 정점이 한 번에 큐에 들어갈 때)
```

---

## 동작 과정 Step-by-Step

### 예시 그래프

```
그래프 (인접 리스트):
1 — 2
|   |
4 — 3
    |
    5

인접 리스트:
  1: [2, 4]
  2: [1, 3]
  3: [2, 4, 5]
  4: [1, 3]
  5: [3]

시작 노드: 1
```

### BFS 실행 추적

```
초기:
  방문: {1}
  큐: [1]
  결과: []

=== Step 1: 큐에서 1 꺼내기 ===
  처리: 1
  이웃: [2, 4] → 미방문 → 큐에 추가, 방문 표시
  방문: {1, 2, 4}
  큐: [2, 4]
  결과: [1]

=== Step 2: 큐에서 2 꺼내기 ===
  처리: 2
  이웃: [1, 3] → 1: 이미 방문, 3: 미방문 → 3을 큐에 추가
  방문: {1, 2, 3, 4}
  큐: [4, 3]
  결과: [1, 2]

=== Step 3: 큐에서 4 꺼내기 ===
  처리: 4
  이웃: [1, 3] → 1: 방문, 3: 방문 → 추가 없음
  방문: {1, 2, 3, 4}
  큐: [3]
  결과: [1, 2, 4]

=== Step 4: 큐에서 3 꺼내기 ===
  처리: 3
  이웃: [2, 4, 5] → 2: 방문, 4: 방문, 5: 미방문 → 5 추가
  방문: {1, 2, 3, 4, 5}
  큐: [5]
  결과: [1, 2, 4, 3]

=== Step 5: 큐에서 5 꺼내기 ===
  처리: 5
  이웃: [3] → 3: 방문 → 추가 없음
  방문: {1, 2, 3, 4, 5}
  큐: []  (빈 큐 → 종료)
  결과: [1, 2, 4, 3, 5]

BFS 탐색 순서: [1, 2, 4, 3, 5]
레벨 0: 1
레벨 1: 2, 4
레벨 2: 3
레벨 3: 5
```

### 최단 경로 추적

```
시작: 1, 목표: 5

BFS 실행하면서 각 노드의 부모(parent) 기록:
  방문 1: parent[1] = None
  방문 2: parent[2] = 1
  방문 4: parent[4] = 1
  방문 3: parent[3] = 2
  방문 5: parent[5] = 3

경로 역추적:
  5 → parent[5]=3 → parent[3]=2 → parent[2]=1 → None
  경로: 1 → 2 → 3 → 5  (거리 3)
```

---

## 구현 예시 (Python)

```python
from collections import deque

def bfs(graph: dict, start) -> list:
    """
    BFS 기본 구현
    - 시간복잡도: O(V + E)
    - 공간복잡도: O(V)

    graph: {노드: [이웃 노드 리스트]} 형태의 인접 리스트
    """
    visited = {start}
    queue = deque([start])
    order = []

    while queue:
        node = queue.popleft()   # O(1) — deque 사용 이유!
        order.append(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return order


def bfs_shortest_path(graph: dict, start, end) -> list:
    """
    BFS로 최단 경로 찾기 (비가중치 그래프)
    경로가 없으면 [] 반환
    """
    if start == end:
        return [start]

    visited = {start}
    parent = {start: None}
    queue = deque([start])

    while queue:
        node = queue.popleft()

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                parent[neighbor] = node
                queue.append(neighbor)

                if neighbor == end:
                    # 목표 도달 → 경로 역추적
                    return _reconstruct_path(parent, start, end)

    return []   # 경로 없음


def _reconstruct_path(parent: dict, start, end) -> list:
    """parent 딕셔너리로 경로 역추적"""
    path = []
    node = end
    while node is not None:
        path.append(node)
        node = parent[node]
    return list(reversed(path))


def bfs_level(graph: dict, start) -> dict:
    """
    각 노드까지의 최단 거리(레벨) 반환
    """
    distance = {start: 0}
    queue = deque([start])

    while queue:
        node = queue.popleft()
        for neighbor in graph[node]:
            if neighbor not in distance:
                distance[neighbor] = distance[node] + 1
                queue.append(neighbor)

    return distance


# === 사용 예시 ===
if __name__ == "__main__":
    graph = {
        1: [2, 4],
        2: [1, 3],
        3: [2, 4, 5],
        4: [1, 3],
        5: [3]
    }

    print(bfs(graph, 1))                      # [1, 2, 4, 3, 5]
    print(bfs_shortest_path(graph, 1, 5))     # [1, 2, 3, 5]
    print(bfs_level(graph, 1))                # {1:0, 2:1, 4:1, 3:2, 5:3}
```

### 2D 격자(Grid) BFS

```python
def bfs_grid(grid: list, start: tuple, end: tuple) -> int:
    """
    2D 격자에서 BFS 최단 경로 탐색
    0: 이동 가능, 1: 벽
    Returns: 최단 경로 길이 (불가능하면 -1)
    """
    rows, cols = len(grid), len(grid[0])
    directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]  # 상하좌우

    sr, sc = start
    er, ec = end

    if grid[sr][sc] == 1 or grid[er][ec] == 1:
        return -1

    visited = {start}
    queue = deque([(sr, sc, 0)])   # (행, 열, 거리)

    while queue:
        r, c, dist = queue.popleft()

        if (r, c) == end:
            return dist

        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if (0 <= nr < rows and 0 <= nc < cols
                    and grid[nr][nc] == 0
                    and (nr, nc) not in visited):
                visited.add((nr, nc))
                queue.append((nr, nc, dist + 1))

    return -1
```

---

## BFS vs DFS 비교

```
                BFS                     DFS
자료구조:       큐 (Queue)              스택 (Stack) / 재귀
탐색 방식:      레벨 순서               가능한 깊이까지
최단 경로:      보장 (비가중치)         보장 안 됨
완전성:         완전 (유한 그래프)       완전
메모리:         O(V) 최악 많음          O(depth) 적을 수 있음

BFS 적합:
  - 최단 경로 (비가중치)
  - 레벨별 처리 필요
  - 목표가 시작에 가까울 때

DFS 적합:
  - 경로 존재 여부
  - 사이클 감지
  - 위상 정렬
  - 메모리 제한 있을 때
  - 목표가 깊이 있을 때
```

---

## 면접 포인트 (Interview Points)

### Q1. BFS에서 list 대신 deque를 쓰는 이유?
```
list.pop(0): O(n) — 앞 원소 제거 시 나머지를 모두 앞으로 이동
deque.popleft(): O(1) — 양방향 연결 리스트 기반, 앞 제거가 O(1)

BFS는 popleft를 n번 호출 → list 사용 시 O(n²), deque 사용 시 O(n)
```

### Q2. 가중치 그래프에서 BFS로 최단 경로를 찾을 수 없는 이유?
```
BFS는 "간선 수" 기준 최단 경로를 찾음
가중치 그래프: 간선 수가 적어도 가중치 합이 더 클 수 있음

예) A→B: 비용 1 (1개 간선)
    A→C→B: 비용 0.5+0.5=1 이지만 2개 간선
    BFS: A→B 선택 (간선 1개)
    실제 최단 경로: A→C→B (비용 1, 같음)
    → 가중치가 다르면 더 큰 차이 발생

해결: 다익스트라(Dijkstra), 벨만-포드(Bellman-Ford)
```

### Q3. 이진 트리 레벨 순서 출력을 BFS로 구현하는 법?
```python
from collections import deque

def level_order(root):
    if not root:
        return []
    result = []
    queue = deque([root])
    while queue:
        level_size = len(queue)     # 현재 레벨의 노드 수
        level = []
        for _ in range(level_size):
            node = queue.popleft()
            level.append(node.val)
            if node.left:  queue.append(node.left)
            if node.right: queue.append(node.right)
        result.append(level)
    return result
```

---

## TODO(human)

```
// TODO(human): 아래를 직접 구현해보세요

1. 방향 그래프(Directed Graph)에서 BFS 구현
   시작점 A에서 도달 가능한 모든 노드 목록 반환

2. 미로 탈출 문제
   5×5 격자에서 S(시작)에서 E(도착)까지 최단 경로 찾기
   S _ _ 1 _
   1 1 _ 1 _
   _ _ _ _ _
   _ 1 1 1 _
   _ _ _ _ E

3. 소셜 네트워크에서 "6단계 분리" 확인
   두 사람 사이의 최단 연결 거리(degree of separation) 계산
```

---

> **더 깊이 공부할 개념**:
> 1. **양방향 BFS(Bidirectional BFS)** — 시작과 끝에서 동시에 BFS하여 탐색 공간 절반으로 줄이기
> 2. **0-1 BFS** — 가중치가 0 또는 1인 그래프에서 deque 기반 O(V+E) 최단경로
