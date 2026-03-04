# 최소 신장 트리 (MST, Minimum Spanning Tree)

## 한 줄 정의

가중치 비방향 그래프에서 **모든 정점을 연결**하면서 **간선 가중치 합이 최소**인 트리로, 크루스칼(Kruskal)과 프림(Prim) 알고리즘으로 구한다.

---

## 핵심 개념 (Core Concepts)

### 신장 트리 (Spanning Tree)

```
신장 트리 조건:
  1. 그래프의 모든 정점 포함
  2. V-1개의 간선만 사용 (트리이므로)
  3. 사이클 없음

예시 그래프:
  A ──2── B
  |  \    |
  3   1   4
  |    \  |
  C ──5── D

신장 트리 예시 (여러 개 가능):
  A-B, A-C, A-D (가중치 합: 2+3+1=6)   → 최솟값!
  A-B, B-D, A-C (가중치 합: 2+4+3=9)
  ...

MST = 가중치 합이 최소인 신장 트리
```

### 크루스칼 (Kruskal) — Union-Find 기반

```
접근: 간선 중심
  1. 모든 간선을 가중치 기준 오름차순 정렬
  2. 가중치가 작은 간선부터 선택
  3. 사이클이 생기면 건너뜀 (Union-Find로 판별)
  4. V-1개 간선 선택 시 완료

그리디 전략: 항상 가장 싼 간선 선택
사이클 감지: Union-Find (Disjoint Set)
```

### 프림 (Prim) — 우선순위 큐 기반

```
접근: 정점 중심 (다익스트라와 유사)
  1. 임의 정점으로 시작
  2. 현재 트리에서 연결 가능한 간선 중 최솟값 선택
  3. 선택한 간선의 반대 정점을 트리에 추가
  4. V-1번 반복

그리디 전략: 현재 트리를 확장하는 가장 싼 간선 선택
효율화: 우선순위 큐 사용
```

### Union-Find 자료구조

```
서로소 집합(Disjoint Set) — 크루스칼의 핵심

연산:
  Find(x):  x가 속한 집합의 대표(루트) 반환
  Union(x,y): x와 y의 집합을 합치기

사이클 감지:
  두 정점이 같은 집합 → 연결하면 사이클 → 건너뜀
  다른 집합 → 연결해도 사이클 없음 → 선택

최적화:
  경로 압축 (Path Compression): Find 시 부모를 루트로 직접 연결
  Union by Rank: 작은 트리를 큰 트리에 붙임
  → 두 최적화 적용 시 Find/Union ≈ O(α(n)) ≈ O(1) (역아커만 함수)
```

---

## 시간/공간 복잡도 (Complexity)

```
┌────────────┬─────────────────────┬──────────┐
│   알고리즘  │        시간         │   공간   │
├────────────┼─────────────────────┼──────────┤
│ 크루스칼   │ O(E log E) 정렬 지배 │   O(V)   │
│ 프림(힙)   │ O((V+E) log V)      │   O(V)   │
│ 프림(행렬) │ O(V²)               │   O(V²)  │
└────────────┴─────────────────────┴──────────┘

크루스칼: 희소 그래프(E ≪ V²)에서 유리 — 간선 정렬이 지배
프림(힙): 밀집 그래프(E ≈ V²)에서 유리 — 프림이 크루스칼보다 빠름
프림(행렬): 밀집 그래프, 간단 구현 시 O(V²)

선택 기준:
  희소 그래프 → 크루스칼
  밀집 그래프 → 프림 (행렬 버전도 고려)
```

---

## 동작 과정 Step-by-Step

### 예시 그래프

```
그래프 (간선 목록):
  A-B: 4,  A-C: 2,  A-D: 1
  B-D: 3,  B-E: 3
  C-D: 5,  C-F: 2
  D-E: 7
  E-F: 5

     A
    /|\
   2 1 4
  /  |  \
 C   D   B
 |\ / \  /\
 2 5   3 3  3
 | \  /\ /  \
 F   E    B   E
 \       /
  5─────

정렬된 간선:
  (1, A-D), (2, A-C), (2, C-F), (3, B-D), (3, B-E),
  (4, A-B), (5, C-D), (5, E-F), (7, D-E)
```

### 크루스칼 알고리즘 실행

```
초기: 각 노드가 각자의 집합 {A}, {B}, {C}, {D}, {E}, {F}
MST 간선: [], 총 비용: 0

=== 간선 (1, A-D) ===
  Find(A)=A, Find(D)=D → 다른 집합 → 선택!
  Union(A, D): {A,D}, {B}, {C}, {E}, {F}
  MST: [A-D], 비용: 1

=== 간선 (2, A-C) ===
  Find(A)=A집합대표, Find(C)=C → 다른 집합 → 선택!
  Union(A, C): {A,C,D}, {B}, {E}, {F}
  MST: [A-D, A-C], 비용: 3

=== 간선 (2, C-F) ===
  Find(C)=A집합대표, Find(F)=F → 다른 집합 → 선택!
  Union(C, F): {A,C,D,F}, {B}, {E}
  MST: [A-D, A-C, C-F], 비용: 5

=== 간선 (3, B-D) ===
  Find(B)=B, Find(D)=A집합대표 → 다른 집합 → 선택!
  Union(B, D): {A,B,C,D,F}, {E}
  MST: [A-D, A-C, C-F, B-D], 비용: 8

=== 간선 (3, B-E) ===
  Find(B)=A집합대표, Find(E)=E → 다른 집합 → 선택!
  Union(B, E): {A,B,C,D,E,F}
  MST: [A-D, A-C, C-F, B-D, B-E], 비용: 11

간선 수 = V-1 = 5 → 완료!

최종 MST 비용: 11
MST 간선: A-D(1), A-C(2), C-F(2), B-D(3), B-E(3)

=== 건너뛴 간선 확인 ===
  (4, A-B): Find(A)=Find(B) → 같은 집합 → 사이클 → 건너뜀
  (5, C-D): Find(C)=Find(D) → 같은 집합 → 건너뜀
  ...
```

### 프림 알고리즘 실행 (시작: A)

```
초기:
  트리 = {A}
  key = {A:0, B:∞, C:∞, D:∞, E:∞, F:∞}
  힙 = [(0,A)]

=== Step 1: (0,A) 꺼내기 ===
  A를 트리에 추가
  A의 이웃: B(4), C(2), D(1)
  key[B]=4, key[C]=2, key[D]=1 갱신
  힙 = [(1,D), (2,C), (4,B)]

=== Step 2: (1,D) 꺼내기 ===
  D를 트리에 추가 (A에 연결)
  D의 이웃: B(3), C(5), E(7)
  key[B]=min(4,3)=3 갱신, key[E]=7 갱신
  힙 = [(2,C), (3,B), (4,B구식), (5,C구식), (7,E)]

=== Step 3: (2,C) 꺼내기 ===
  C를 트리에 추가 (A에 연결)
  C의 이웃: D(5), F(2)
  D: 이미 트리에 있음, key[F]=2 갱신
  힙 = [(2,F), (3,B), ...]

=== Step 4: (2,F) 꺼내기 ===
  F를 트리에 추가 (C에 연결)
  F의 이웃: E(5)
  key[E]=min(7,5)=5 갱신

=== Step 5: (3,B) 꺼내기 ===
  B를 트리에 추가 (D에 연결)
  B의 이웃: E(3)
  key[E]=min(5,3)=3 갱신

=== Step 6: (3,E) 꺼내기 ===
  E를 트리에 추가 (B에 연결)
  모든 정점 트리에 포함 → 완료!

MST 비용: 0+1+2+2+3+3 = 11 ✓
```

---

## 구현 예시 (Python)

```python
from typing import List, Tuple

# ============================
# Union-Find 자료구조
# ============================
class UnionFind:
    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x: int) -> int:
        """경로 압축(Path Compression)"""
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        """Union by Rank — 합치고 True 반환, 이미 같은 집합이면 False"""
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False    # 이미 같은 집합 → 사이클!
        if self.rank[rx] < self.rank[ry]:
            rx, ry = ry, rx
        self.parent[ry] = rx
        if self.rank[rx] == self.rank[ry]:
            self.rank[rx] += 1
        return True


# ============================
# 크루스칼 알고리즘
# ============================
def kruskal(n: int, edges: List[Tuple[int, int, int]]) -> Tuple[int, List]:
    """
    크루스칼 MST
    - edges: [(가중치, u, v)] 리스트
    - 시간복잡도: O(E log E)

    Returns:
        (total_cost, mst_edges)
    """
    edges_sorted = sorted(edges)   # 가중치 기준 오름차순 정렬
    uf = UnionFind(n)
    mst_edges = []
    total_cost = 0

    for weight, u, v in edges_sorted:
        if uf.union(u, v):         # 사이클 아닌 경우만 선택
            mst_edges.append((weight, u, v))
            total_cost += weight
            if len(mst_edges) == n - 1:   # V-1개 간선 선택 시 완료
                break

    return total_cost, mst_edges


# ============================
# 프림 알고리즘
# ============================
import heapq

def prim(graph: dict, start) -> Tuple[int, List]:
    """
    프림 MST (인접 리스트 + 힙)
    - graph: {노드: [(이웃, 가중치)]}
    - 시간복잡도: O((V+E) log V)

    Returns:
        (total_cost, mst_edges)
    """
    visited = set()
    mst_edges = []
    total_cost = 0

    # (가중치, 현재 노드, 이전 노드)
    heap = [(0, start, None)]

    while heap and len(visited) < len(graph):
        weight, node, prev = heapq.heappop(heap)

        if node in visited:
            continue

        visited.add(node)
        total_cost += weight
        if prev is not None:
            mst_edges.append((weight, prev, node))

        for neighbor, edge_weight in graph[node]:
            if neighbor not in visited:
                heapq.heappush(heap, (edge_weight, neighbor, node))

    return total_cost, mst_edges


# === 사용 예시 ===
if __name__ == "__main__":
    # 크루스칼 사용 (0-indexed 노드)
    # A=0, B=1, C=2, D=3, E=4, F=5
    edges = [
        (4, 0, 1), (2, 0, 2), (1, 0, 3),
        (3, 1, 3), (3, 1, 4),
        (5, 2, 3), (2, 2, 5),
        (7, 3, 4), (5, 4, 5)
    ]
    cost, mst = kruskal(6, edges)
    print(f"크루스칼 MST 비용: {cost}")   # 11
    print(f"MST 간선: {mst}")

    # 프림 사용
    graph = {
        'A': [('B', 4), ('C', 2), ('D', 1)],
        'B': [('A', 4), ('D', 3), ('E', 3)],
        'C': [('A', 2), ('D', 5), ('F', 2)],
        'D': [('A', 1), ('B', 3), ('C', 5), ('E', 7)],
        'E': [('B', 3), ('D', 7), ('F', 5)],
        'F': [('C', 2), ('E', 5)]
    }
    cost2, mst2 = prim(graph, 'A')
    print(f"프림 MST 비용: {cost2}")      # 11
    print(f"MST 간선: {mst2}")
```

---

## 크루스칼 vs 프림 비교

```
                크루스칼                프림
핵심 자료구조:   Union-Find              우선순위 큐
접근:           간선 중심               정점 중심
알고리즘 유형:   그리디 (간선 정렬)      그리디 (확장)
시간복잡도:     O(E log E)             O((V+E) log V)
희소 그래프:    효율적 ✓                불리
밀집 그래프:    비효율                 효율적 ✓
구현 난이도:    중간 (Union-Find 필요)  중간 (다익스트라 유사)
병렬화:         간선 정렬 병렬 가능      어려움
사이클 감지:    Union-Find             방문 집합

실무 선택:
  E ≪ V²: 크루스칼
  E ≈ V²: 프림
  구현 간단히: 크루스칼 (Union-Find 익숙하다면)
```

---

## 면접 포인트 (Interview Points)

### Q1. MST의 응용 사례?
```
1. 네트워크 설계: 최소 비용으로 모든 도시 연결
2. 클러스터링: 최대 간선 제거로 k개 클러스터 생성
3. 이미지 세분화: 픽셀 그래프의 MST
4. 근사 알고리즘: TSP(외판원 문제)의 2-근사 알고리즘
5. 전력망 설계: 최소 비용 배선
```

### Q2. MST가 유일하지 않을 수 있는 경우?
```
같은 가중치를 가진 간선이 여러 개 있을 때 MST가 여러 개 가능

예) A-B: 1, A-C: 1, B-C: 2
    MST1: A-B, A-C (비용 2)
    MST2: A-B, B-C (비용 3) ← 이건 MST 아님
    → 이 경우 MST 유일

예2) A-B: 1, B-C: 1, A-C: 1
    MST1: A-B, B-C (비용 2)
    MST2: A-B, A-C (비용 2)
    → 두 개 다 MST, 비용 동일

비용 동일한 간선 없으면 MST 유일
```

### Q3. Union-Find의 시간복잡도가 거의 O(1)인 이유?
```
경로 압축 + Union by Rank 동시 적용 시:
  단일 연산 시간: O(α(n)) — 역아커만 함수

역아커만(Inverse Ackermann): α(10^80) ≤ 5
→ 현실적으로 항상 5 이하 → 사실상 O(1) 상수 시간

이론적으로는 O(α(n))이지만 실제로는 O(1)처럼 동작
```

---

## TODO(human)

```
// TODO(human): 아래를 직접 구현해보세요

1. Union-Find 클래스를 직접 구현하세요 (경로 압축 + Union by Rank)
   union 메서드가 사이클이면 False, 아니면 True 반환

2. 크루스칼로 아래 그래프의 MST를 손으로 추적하세요
   정점: 1, 2, 3, 4, 5
   간선: (1-2:3), (1-3:1), (2-3:3), (2-4:6), (3-4:5), (3-5:4), (4-5:2)
   각 간선 처리 단계에서 Union-Find 상태를 기록하세요

3. MST를 이용한 클러스터링:
   n개 점의 좌표가 주어질 때, 거리를 가중치로 완전 그래프 구성 후
   MST의 가장 큰 k-1개 간선을 제거하여 k개 클러스터 만들기
```

---

> **더 깊이 공부할 개념**:
> 1. **Boruvka 알고리즘** — 병렬 MST 알고리즘 (각 컴포넌트의 최소 간선 동시 선택)
> 2. **TSP 2-근사 알고리즘** — MST 기반으로 외판원 문제를 최적해의 2배 이내로 근사
