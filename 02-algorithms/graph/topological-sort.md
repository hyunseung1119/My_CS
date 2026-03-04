# 위상 정렬 (Topological Sort)

## 한 줄 정의

**방향 비순환 그래프(DAG, Directed Acyclic Graph)**에서 각 노드의 **선행 관계(의존성)**를 만족하는 선형 순서를 결정하는 알고리즘이다.

---

## 핵심 개념 (Core Concepts)

### DAG와 선행 관계

```
방향 그래프에서 A → B는 "A가 B보다 먼저 와야 함"을 의미

예) 대학 수강 과목 의존 관계:
  수학 → 선형대수 → 머신러닝
  프로그래밍 → 자료구조 → 알고리즘
              ↘
               데이터베이스

위상 정렬 가능한 순서 (여러 개 가능):
  [수학, 프로그래밍, 선형대수, 자료구조, 머신러닝, 알고리즘, 데이터베이스]
  또는
  [프로그래밍, 수학, 자료구조, 선형대수, 알고리즘, 데이터베이스, 머신러닝]
```

### 핵심 조건: 사이클이 없어야 함

```
사이클 있음 → 위상 정렬 불가능
  A → B → C → A  (A를 먼저 해야 하는데 A를 하려면 C가 필요... 순환)

사이클 없음(DAG) → 위상 정렬 가능
  A → B → C  (A, B, C 순서)
```

### 두 가지 구현 방법

```
방법 1: DFS 기반 (역방향 finish 순서)
  DFS로 탐색하면서 노드 완료 시 스택에 추가
  마지막에 스택을 역순으로 읽으면 위상 정렬 순서

방법 2: BFS 기반 Kahn's 알고리즘 (진입 차수)
  진입 차수(In-degree, 들어오는 간선 수) = 0인 노드부터 처리
  처리 후 이웃의 진입 차수 감소 → 0이 되면 큐에 추가
```

---

## 시간/공간 복잡도 (Complexity)

```
┌──────────────┬──────────────┬──────────┐
│    방법      │     시간     │   공간   │
├──────────────┼──────────────┼──────────┤
│ DFS 기반     │   O(V + E)   │   O(V)   │
│ Kahn's BFS   │   O(V + E)   │   O(V)   │
└──────────────┴──────────────┴──────────┘

V: 정점 수, E: 간선 수
두 방법 모두 동일한 시간/공간 복잡도
```

---

## 동작 과정 Step-by-Step

### 예시 그래프 (과목 의존성)

```
5 → 0
5 → 2
4 → 0
4 → 1
2 → 3
3 → 1

그래프:
  5 ──→ 0
  |     ↑
  ↓     |
  2 → 3 → 1
  ↑
  4

진입 차수(In-degree):
  0: 2 (5→0, 4→0)
  1: 2 (4→1, 3→1)
  2: 1 (5→2)
  3: 1 (2→3)
  4: 0 ← 선행 없음!
  5: 0 ← 선행 없음!
```

### 방법 1: Kahn's 알고리즘 (BFS)

```
초기:
  in_degree = {0:2, 1:2, 2:1, 3:1, 4:0, 5:0}
  큐 = [4, 5]  ← 진입 차수 0인 노드들

=== Step 1: 큐에서 4 꺼내기 ===
  결과: [4]
  4의 이웃: [0, 1]
    in_degree[0] = 2-1 = 1
    in_degree[1] = 2-1 = 1
  큐 = [5]

=== Step 2: 큐에서 5 꺼내기 ===
  결과: [4, 5]
  5의 이웃: [0, 2]
    in_degree[0] = 1-1 = 0 → 큐에 추가!
    in_degree[2] = 1-1 = 0 → 큐에 추가!
  큐 = [0, 2]

=== Step 3: 큐에서 0 꺼내기 ===
  결과: [4, 5, 0]
  0의 이웃: 없음
  큐 = [2]

=== Step 4: 큐에서 2 꺼내기 ===
  결과: [4, 5, 0, 2]
  2의 이웃: [3]
    in_degree[3] = 1-1 = 0 → 큐에 추가!
  큐 = [3]

=== Step 5: 큐에서 3 꺼내기 ===
  결과: [4, 5, 0, 2, 3]
  3의 이웃: [1]
    in_degree[1] = 1-1 = 0 → 큐에 추가!
  큐 = [1]

=== Step 6: 큐에서 1 꺼내기 ===
  결과: [4, 5, 0, 2, 3, 1]
  큐 = []

위상 정렬 결과: [4, 5, 0, 2, 3, 1]

검증:
  4 → 0 ✓ (4가 0보다 앞)
  4 → 1 ✓ (4가 1보다 앞)
  5 → 0 ✓ (5가 0보다 앞)
  5 → 2 ✓ (5가 2보다 앞)
  2 → 3 ✓ (2가 3보다 앞)
  3 → 1 ✓ (3이 1보다 앞)
```

### 방법 2: DFS 기반 위상 정렬

```
DFS 탐색 및 finish 스택:

dfs(4):
  dfs(0): → 이웃 없음 → finish 스택: [0]
  dfs(1): → 이웃 없음 → finish 스택: [0, 1]
  → finish 스택: [0, 1, 4]

dfs(5):
  dfs(0): 이미 방문 → 건너뜀
  dfs(2):
    dfs(3):
      dfs(1): 이미 방문 → 건너뜀
      → finish 스택: [0, 1, 4, 3]
    → finish 스택: [0, 1, 4, 3, 2]
  → finish 스택: [0, 1, 4, 3, 2, 5]

역순: [5, 2, 3, 4, 1, 0]

(DFS 방식은 탐색 순서에 따라 결과가 달라질 수 있음, 둘 다 유효한 위상 정렬)
```

---

## 구현 예시 (Python)

```python
from collections import deque

def topological_sort_kahn(graph: dict, num_nodes: int) -> list:
    """
    Kahn's 알고리즘: BFS 기반 위상 정렬
    - 시간복잡도: O(V + E)
    - 사이클 감지 내장: 결과 길이 < num_nodes이면 사이클 존재
    """
    # 진입 차수 계산
    in_degree = {node: 0 for node in graph}
    for node in graph:
        for neighbor in graph[node]:
            in_degree[neighbor] = in_degree.get(neighbor, 0) + 1

    # 진입 차수 0인 노드를 큐에 추가
    queue = deque([node for node in in_degree if in_degree[node] == 0])
    result = []

    while queue:
        node = queue.popleft()
        result.append(node)

        for neighbor in graph.get(node, []):
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    # 사이클 감지: 모든 노드가 처리되지 않으면 사이클 존재
    if len(result) != len(in_degree):
        raise ValueError("그래프에 사이클이 존재합니다. 위상 정렬 불가능.")

    return result


def topological_sort_dfs(graph: dict) -> list:
    """
    DFS 기반 위상 정렬
    - finish 시간 역순 = 위상 정렬 순서
    - 시간복잡도: O(V + E)
    """
    visited = set()
    temp_visited = set()    # 현재 DFS 경로 (사이클 감지용)
    stack = []

    def dfs(node):
        if node in temp_visited:
            raise ValueError(f"사이클 감지: {node}")
        if node in visited:
            return

        temp_visited.add(node)
        for neighbor in graph.get(node, []):
            dfs(neighbor)
        temp_visited.remove(node)

        visited.add(node)
        stack.append(node)   # 완료 시 스택에 추가

    for node in graph:
        if node not in visited:
            dfs(node)

    return list(reversed(stack))


# === 사용 예시 ===
if __name__ == "__main__":
    graph = {
        5: [0, 2],
        4: [0, 1],
        2: [3],
        3: [1],
        0: [],
        1: []
    }

    print("Kahn's:", topological_sort_kahn(graph, 6))
    # [4, 5, 0, 2, 3, 1] 또는 다른 유효한 순서

    print("DFS:", topological_sort_dfs(graph))
    # 유효한 위상 정렬 순서
```

### 실전 응용: 빌드 시스템

```python
def build_order(projects: list, dependencies: list) -> list:
    """
    프로젝트 빌드 순서 결정
    dependencies: [(a, b)] → b가 a에 의존 (a를 먼저 빌드)

    예) projects = ['A', 'B', 'C', 'D', 'E']
        dependencies = [('A', 'B'), ('B', 'C'), ('A', 'C'), ('D', 'E')]
    """
    graph = {p: [] for p in projects}
    for before, after in dependencies:
        graph[before].append(after)

    return topological_sort_kahn(graph, len(projects))
```

---

## Kahn's vs DFS 비교

```
                Kahn's 알고리즘          DFS 기반
방식:           BFS (큐)               DFS (재귀/스택)
사이클 감지:     자연스러움 (결과 수)    별도 temp_visited 필요
구현 복잡도:     단순                   중간
최단 선행 수:    바로 계산 가능         계산 어려움
실시간 처리:     적합 (큐 기반)         덜 적합
선호:           빌드시스템, 스케줄링    그래프 이론, SCC 연계

Kahn's 장점: 모든 valid 위상 순서를 생성하기 쉬움
             (큐에 여러 노드 있을 때 선택에 따라 다른 결과)
```

---

## 면접 포인트 (Interview Points)

### Q1. 위상 정렬이 가능한 조건?
```
DAG (Directed Acyclic Graph) 조건:
  1. 방향 그래프(Directed)
  2. 사이클 없음(Acyclic)

무방향 그래프 → 방향성 없어 위상 정렬 의미 없음
사이클 있음 → 선행 관계가 순환 → 위상 정렬 불가능

Kahn's: len(result) < V이면 사이클 존재
DFS: temp_visited에 있는 노드를 재방문하면 사이클
```

### Q2. 위상 정렬 결과가 유일하지 않은 이유?
```
진입 차수 0인 노드가 여러 개일 때 순서 선택이 자유로움

예) A → C, B → C
    [A, B, C]와 [B, A, C] 모두 유효한 위상 정렬

사전순 최소 위상 정렬:
  → Kahn's에서 큐 대신 Min Heap(우선순위 큐) 사용
  → 항상 진입차수 0인 노드 중 가장 작은 값 선택
```

### Q3. 위상 정렬의 실제 응용 사례?
```
1. 빌드 시스템: make, Maven, Gradle (파일 의존성)
2. 수강 신청: 선수 과목 순서
3. 패키지 관리: npm, pip (패키지 의존성)
4. 스프레드시트: 셀 계산 순서 (A1이 B1을 참조하면 A1 먼저)
5. 컴파일러: 변수 선언 순서 분석
```

---

## TODO(human)

```
// TODO(human): 아래를 직접 구현해보세요

1. 사전순 최소 위상 정렬 구현
   Kahn's에서 deque 대신 heapq 사용
   입력: 과목 의존성 그래프
   기대: 여러 유효한 순서 중 사전순으로 가장 앞서는 것

2. 위상 정렬 + 최장 경로 (Critical Path)
   각 작업에 소요 시간이 있을 때 전체 완료까지 최소 시간
   힌트: 위상 정렬 순서로 DP

3. 아래 그래프의 위상 정렬 순서를 Kahn's로 손추적하세요
   과목: [수학, 물리, 화학, 생물, 컴퓨터]
   의존: 수학→물리, 수학→컴퓨터, 물리→화학, 화학→생물
```

---

> **더 깊이 공부할 개념**:
> 1. **강한 연결 요소(SCC)** — 방향 그래프에서 위상 정렬 + SCC 분리 (Kosaraju's, Tarjan's)
> 2. **Critical Path Method (CPM)** — 프로젝트 관리에서 위상 정렬 기반 최장 경로 알고리즘
