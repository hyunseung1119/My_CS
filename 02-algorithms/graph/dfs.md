# 깊이 우선 탐색 (DFS, Depth-First Search)

## 한 줄 정의

**스택(Stack) 또는 재귀**를 사용하여 한 방향으로 가능한 깊이까지 탐색하고 막히면 돌아오는 방식으로, **경로 탐색, 사이클 감지, 위상 정렬** 등에 활용되는 그래프 탐색 알고리즘이다.

---

## 핵심 개념 (Core Concepts)

### 깊이 우선 탐색 원리

```
미로 탐색처럼 한 길로 끝까지 → 막히면 되돌아와서(Backtrack) 다른 길 시도

         1
        / \
       2   3
      / \   \
     4   5   6
    /
   7

DFS 탐색 순서 (왼쪽 우선): 1 → 2 → 4 → 7 → 5 → 3 → 6
  1에서 시작 → 2로 깊이 → 4로 깊이 → 7로 깊이
  더 이상 없으면 백트랙 → 5로 → 백트랙 → 3으로 깊이 → 6으로
```

### 스택 기반 동작

```
핵심: 나중에 발견한 노드를 먼저 처리 (LIFO - Last In First Out)

스택에 시작 노드 삽입
while 스택이 비어있지 않음:
    현재 = 스택에서 꺼내기 (pop)
    방문 표시
    현재의 미방문 이웃들을 스택에 삽입

→ 가장 최근에 추가된 방향으로 계속 깊이 탐색
```

### DFS 타임스탬프 (Timestamp) — 중요 개념

```
각 노드에 방문 시각(discovery)과 완료 시각(finish) 기록

discovery[v]: v를 처음 방문한 시간
finish[v]:    v의 모든 자손을 탐색 완료한 시간

     1(d=1)
    / \
  2(d=2) 3(d=6)
  /  \      \
4(d=3) 5(d=5) 6(d=7)
|
7(d=4)

finish 순서:
  7(f=5), 4(f=6), 5(f=8), 2(f=9), 6(f=10), 3(f=11), 1(f=12)

위상 정렬 = finish 시간 역순!
```

---

## 시간/공간 복잡도 (Complexity)

```
┌──────┬──────────────┬──────────────┐
│      │    시간      │    공간      │
├──────┼──────────────┼──────────────┤
│ DFS  │   O(V + E)   │   O(V)       │
└──────┴──────────────┴──────────────┘

시간 O(V+E): 각 정점 1번, 각 간선 1번 처리
공간 O(V):
  방문 배열: O(V)
  재귀 스택: O(depth) ≤ O(V)  (선형 그래프에서 최악 O(V))
```

---

## 동작 과정 Step-by-Step

### 예시 그래프

```
인접 리스트:
  1: [2, 3]
  2: [1, 4, 5]
  3: [1, 6]
  4: [2]
  5: [2]
  6: [3]

시작: 1
```

### DFS 실행 추적 (재귀)

```
dfs(1):
  방문: {1}
  결과: [1]

  dfs(2):   ← 1의 첫 번째 이웃
    방문: {1, 2}
    결과: [1, 2]

    dfs(4): ← 2의 첫 번째 미방문 이웃
      방문: {1, 2, 4}
      결과: [1, 2, 4]
      이웃 [2]: 모두 방문 → 반환

    dfs(5): ← 2의 두 번째 미방문 이웃
      방문: {1, 2, 4, 5}
      결과: [1, 2, 4, 5]
      이웃 [2]: 모두 방문 → 반환

    → 2 완료, 반환

  dfs(3):   ← 1의 두 번째 이웃
    방문: {1, 2, 3, 4, 5}
    결과: [1, 2, 4, 5, 3]

    dfs(6): ← 3의 미방문 이웃
      방문: {1, 2, 3, 4, 5, 6}
      결과: [1, 2, 4, 5, 3, 6]
      이웃 [3]: 방문 → 반환

    → 3 완료, 반환

DFS 결과: [1, 2, 4, 5, 3, 6]
```

### 간선 분류 (Edge Classification)

```
DFS 중 발견하는 간선의 종류:

1. 트리 간선 (Tree Edge): DFS 트리를 구성하는 간선
   (u → v: v가 u를 통해 처음 방문됨)

2. 역방향 간선 (Back Edge): 조상 노드로 가는 간선
   (u → v: v가 이미 방문됨 + u의 조상)
   → 사이클(Cycle) 존재 증거!

3. 순방향 간선 (Forward Edge): 자손 노드로 가는 비트리 간선
   (방향 그래프에서만 발생)

4. 교차 간선 (Cross Edge): 다른 DFS 트리 간의 간선
   (방향 그래프에서만 발생)

간선 분류로 알 수 있는 것:
  Back Edge 있음 → 사이클 있음
  Back Edge 없음 → DAG (위상 정렬 가능)
```

---

## 구현 예시 (Python)

```python
def dfs_recursive(graph: dict, start, visited: set = None) -> list:
    """
    DFS 재귀 구현
    - 시간복잡도: O(V + E)
    - 공간복잡도: O(V) — 재귀 스택 포함
    """
    if visited is None:
        visited = set()

    visited.add(start)
    result = [start]

    for neighbor in graph[start]:
        if neighbor not in visited:
            result.extend(dfs_recursive(graph, neighbor, visited))

    return result


def dfs_iterative(graph: dict, start) -> list:
    """
    DFS 반복문(스택) 구현
    - 재귀 깊이 제한 없음 (깊은 그래프에서 안전)
    - 탐색 순서가 재귀 버전과 다를 수 있음
    """
    visited = set()
    stack = [start]
    result = []

    while stack:
        node = stack.pop()
        if node not in visited:
            visited.add(node)
            result.append(node)
            # 역순으로 삽입 → 재귀와 같은 순서 유지
            for neighbor in reversed(graph[node]):
                if neighbor not in visited:
                    stack.append(neighbor)

    return result


def dfs_cycle_detection(graph: dict, n: int) -> bool:
    """
    방향 그래프에서 사이클 감지
    재귀 스택(rec_stack)으로 현재 DFS 경로 추적
    Back Edge 발견 시 사이클 존재
    """
    visited = set()
    rec_stack = set()   # 현재 DFS 재귀 경로

    def dfs(node) -> bool:
        visited.add(node)
        rec_stack.add(node)

        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                if dfs(neighbor):
                    return True
            elif neighbor in rec_stack:
                return True   # Back Edge 발견 → 사이클!

        rec_stack.remove(node)   # 현재 경로에서 제거 (백트랙)
        return False

    for node in range(n):
        if node not in visited:
            if dfs(node):
                return True
    return False


def dfs_topological_sort(graph: dict) -> list:
    """
    DFS 기반 위상 정렬 (DAG에서만 유효)
    finish 시간 역순 = 위상 정렬 순서
    """
    visited = set()
    finish_stack = []

    def dfs(node):
        visited.add(node)
        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                dfs(neighbor)
        finish_stack.append(node)   # 완료 시 스택에 추가

    for node in graph:
        if node not in visited:
            dfs(node)

    return list(reversed(finish_stack))   # 역순이 위상 순서


# === 사용 예시 ===
if __name__ == "__main__":
    graph = {
        1: [2, 3],
        2: [1, 4, 5],
        3: [1, 6],
        4: [2],
        5: [2],
        6: [3]
    }

    print(dfs_recursive(graph, 1))    # [1, 2, 4, 5, 3, 6]
    print(dfs_iterative(graph, 1))    # [1, 2, 4, 5, 3, 6]

    # 사이클 감지
    dag = {0: [1, 2], 1: [3], 2: [3], 3: []}
    cycle_graph = {0: [1], 1: [2], 2: [0]}
    print(dfs_cycle_detection(dag, 4))          # False
    print(dfs_cycle_detection(cycle_graph, 3))  # True
```

---

## DFS 응용 패턴

### 연결 요소 (Connected Components) 찾기

```python
def find_connected_components(graph: dict) -> list:
    """비방향 그래프에서 모든 연결 요소 반환"""
    visited = set()
    components = []

    for node in graph:
        if node not in visited:
            component = dfs_recursive(graph, node, visited)
            components.append(component)

    return components
```

### 백트래킹 (Backtracking)

```python
def find_all_paths(graph: dict, start, end) -> list:
    """시작에서 끝까지 모든 경로 찾기 (백트래킹)"""
    all_paths = []

    def dfs(node, path, visited):
        if node == end:
            all_paths.append(path[:])
            return

        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                visited.add(neighbor)
                path.append(neighbor)
                dfs(neighbor, path, visited)
                path.pop()          # 백트랙: 경로에서 제거
                visited.remove(neighbor)  # 백트랙: 방문 해제

    dfs(start, [start], {start})
    return all_paths
```

---

## BFS vs DFS 상세 비교

```
상황                        BFS         DFS
────────────────────────────────────────────────────
최단 경로 (비가중치):        적합         부적합
레벨별 처리:                적합         부적합
경로 존재 여부:              가능         가능
사이클 감지:                가능         더 자연스러움
위상 정렬:                  가능(Kahn's) 더 자연스러움
트리 재구성:                가능         가능
메모리 효율:                 낮음          높음 (depth가 작을 때)
재귀 구현:                  어색함        자연스러움
목표가 깊이 있을 때:         비효율         효율적
목표가 루트에 가까울 때:      효율적         비효율
```

---

## 면접 포인트 (Interview Points)

### Q1. DFS로 위상 정렬이 가능한 이유?
```
DFS에서 노드 완료(finish) 시간이 위상 정렬 역순과 일치
이유: 노드 v가 완료되었다는 것 = v에서 도달 가능한 모든 노드가 이미 처리됨
→ v는 자신에게 의존하는 모든 노드보다 나중에 완료
→ finish 역순 = 의존 순서 = 위상 정렬
```

### Q2. 재귀 DFS의 최대 재귀 깊이 문제는?
```
Python 기본 재귀 한도: 1000
그래프 크기가 크면 RecursionError 발생

해결:
  1. sys.setrecursionlimit(10**6) — 한도 늘리기
  2. 반복문(스택) DFS로 변환 — 재귀 제거
  3. 트램펄린(Trampoline) 기법
```

### Q3. 무방향 그래프의 사이클 감지는 방향 그래프와 어떻게 다른가?
```
방향 그래프: rec_stack(현재 DFS 경로)에 있는 노드를 재방문 시 사이클
무방향 그래프: 부모 노드가 아닌 이미 방문한 노드를 만나면 사이클

무방향 그래프 사이클 감지:
def dfs(node, parent):
    visited.add(node)
    for neighbor in graph[node]:
        if neighbor not in visited:
            if dfs(neighbor, node):
                return True
        elif neighbor != parent:  ← 부모는 제외
            return True           ← Back Edge → 사이클!
    return False
```

---

## TODO(human)

```
// TODO(human): 아래를 직접 구현해보세요

1. DFS로 섬(Island)의 개수 세기
   격자에서 1은 육지, 0은 바다
   [[1,1,0,0,0],
    [1,1,0,0,0],
    [0,0,1,0,0],
    [0,0,0,1,1]]
   → 섬 3개

2. 모든 경로에서 합이 target인 경로 찾기 (백트래킹)
   이진 트리에서 루트→리프 경로 중 합이 target인 경로 모두 출력

3. DFS 타임스탬프를 이용해 간선 분류 구현
   각 간선을 Tree/Back/Forward/Cross 중 하나로 분류
```

---

> **더 깊이 공부할 개념**:
> 1. **강한 연결 요소(SCC, Strongly Connected Component)** — Tarjan's, Kosaraju's 알고리즘
> 2. **아티큘레이션 포인트(Articulation Point)** — 제거 시 그래프가 분리되는 핵심 노드 찾기
