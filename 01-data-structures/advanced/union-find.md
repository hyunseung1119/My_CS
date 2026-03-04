# 유니온-파인드 (Union-Find) / 서로소 집합 (Disjoint Set Union)

## 한 줄 정의

원소들을 서로소 집합(공통 원소 없는 집합)으로 분리하고, `find`(어느 집합?)와 `union`(두 집합 합치기) 두 연산을 거의 O(1) — 정확히는 O(α(n)), α는 역아커만 함수 — 에 처리하는 자료구조.

---

## 핵심 개념

### 문제 배경

노드 5개짜리 그래프에서 "노드 A와 B가 같은 연결 컴포넌트에 있는가?"를 반복적으로 묻는다면?
BFS/DFS로 매번 탐색하면 O(V+E). 유니온-파인드는 전처리 후 거의 O(1).

### 부모 배열(parent array) 표현

```
초기 상태: 각 노드가 자기 자신의 부모 (독립 집합)

노드:    0   1   2   3   4
parent: [0,  1,  2,  3,  4]

union(0, 1):
  0의 루트 = 0, 1의 루트 = 1
  parent[1] = 0

노드:    0   1   2   3   4
parent: [0,  0,  2,  3,  4]

union(1, 2):
  1의 루트 = 0, 2의 루트 = 2
  parent[2] = 0

노드:    0   1   2   3   4
parent: [0,  0,  0,  3,  4]

이 상태에서 find(2):
  2 -> parent[2]=0 -> parent[0]=0 (루트!) -> 반환 0
```

### 경로 압축 (Path Compression) — 핵심 최적화

```
경로 압축 없이 worst case:

    0
    |
    1
    |
    2
    |
    3       find(3): 3->2->1->0 (깊이만큼 탐색)

경로 압축 후 (find(3) 한 번 호출하면):

    0
   /|\
  1 2 3      모든 노드가 루트를 직접 가리킴
              다음 find(3): 3->0 (O(1))

코드:
def find(x):
    if parent[x] != x:
        parent[x] = find(parent[x])  # 재귀 호출 결과로 부모를 루트로 직접 연결
    return parent[x]
```

### 랭크 기반 합치기 (Union by Rank) — 두 번째 최적화

```
rank = 트리의 대략적인 높이 (상한)

rank가 낮은 트리를 높은 트리 아래에 붙인다.
이렇면 트리가 한쪽으로 길게 늘어지는 현상(편향 트리)을 막는다.

union by rank 없이:          union by rank 사용:

  0                             0
  |                           / | \
  1       <-- 편향           1   2   3
  |
  2
  |
  3

rank[0]=0, rank[1]=0 일 때 union(0,1):
  같은 rank -> 하나를 루트로 선택하고 rank 증가
  parent[1] = 0, rank[0] = 1
```

### 두 최적화 합체 시 복잡도

```
경로 압축 + Union by Rank 적용 시:
  각 연산 O(α(n)) — 역아커만 함수
  실용적으로 α(n) <= 4 (n <= 10^600 범위)
  사실상 O(1)로 간주
```

---

## 시간 복잡도

| 연산              | 최적화 없음 | 경로 압축만 | 경로 압축 + 랭크 |
|-------------------|-------------|-------------|------------------|
| find(x)           | O(n)        | O(log n) amortized | O(α(n))   |
| union(x, y)       | O(n)        | O(log n) amortized | O(α(n))   |
| 공간 복잡도       | O(n)        | O(n)        | O(n)             |

α(n) = 역아커만 함수. 현실적인 n에서 4 이하 → 사실상 O(1).

---

## 실전 사용처

| 사용처                      | 설명                                              |
|-----------------------------|---------------------------------------------------|
| 크루스칼 알고리즘 (Kruskal) | MST 구성 중 사이클 검사 — 두 노드가 같은 집합이면 사이클 |
| 네트워크 연결 확인          | "두 컴퓨터가 같은 네트워크에 있는가?"             |
| 동치류 분류                 | 친구 추천, 소셜 그래프 컴포넌트 분리              |
| 퍼즐/게임                   | 미로의 영역 연결 여부, 보드 게임 섬 연결          |
| 컴파일러                    | 타입 추론 시 동일 타입 그룹 관리                  |

---

## 구현 예시 (Python)

```python
class UnionFind:
    """경로 압축 + 랭크 기반 합치기를 적용한 서로소 집합."""

    def __init__(self, n: int):
        self._parent = list(range(n))   # 초기: 자기 자신이 루트
        self._rank   = [0] * n          # 초기: 모든 트리 높이 0
        self._components = n            # 현재 독립 집합의 수

    @property
    def components(self) -> int:
        """현재 서로소 집합의 개수."""
        return self._components

    def find(self, x: int) -> int:
        """x가 속한 집합의 루트 반환. 경로 압축 적용. O(α(n))"""
        if self._parent[x] != x:
            self._parent[x] = self.find(self._parent[x])  # 경로 압축
        return self._parent[x]

    def union(self, x: int, y: int) -> bool:
        """x와 y의 집합을 합친다. 이미 같은 집합이면 False 반환. O(α(n))"""
        root_x = self.find(x)
        root_y = self.find(y)

        if root_x == root_y:
            return False  # 이미 같은 집합 (사이클 감지!)

        # 랭크가 낮은 쪽을 높은 쪽 아래에 붙임
        if self._rank[root_x] < self._rank[root_y]:
            root_x, root_y = root_y, root_x

        self._parent[root_y] = root_x
        if self._rank[root_x] == self._rank[root_y]:
            self._rank[root_x] += 1

        self._components -= 1
        return True

    def connected(self, x: int, y: int) -> bool:
        """x와 y가 같은 집합에 속하는지 확인. O(α(n))"""
        return self.find(x) == self.find(y)


# --- 크루스칼 알고리즘 예시 (MST) ---
def kruskal_mst(n: int, edges: list[tuple[int, int, int]]) -> int:
    """
    n개 노드, edges = [(비용, 노드u, 노드v)] 형태.
    최소 신장 트리의 총 비용 반환.
    """
    uf = UnionFind(n)
    total_cost = 0

    for cost, u, v in sorted(edges):    # 비용 기준 오름차순 정렬
        if uf.union(u, v):              # union 성공 = 사이클 없음
            total_cost += cost
            if uf.components == 1:      # 모든 노드 연결 완료
                break

    return total_cost


# --- 사용 예시 ---
if __name__ == "__main__":
    uf = UnionFind(5)

    uf.union(0, 1)
    uf.union(1, 2)
    print(uf.connected(0, 2))   # True
    print(uf.connected(0, 3))   # False
    print(uf.components)        # 3  (집합: {0,1,2}, {3}, {4})

    is_cycle = not uf.union(0, 2)   # 이미 같은 집합
    print(is_cycle)             # True (사이클 감지)

    # MST 예시
    edges = [(1, 0, 1), (3, 1, 2), (2, 0, 2), (4, 1, 3), (5, 2, 3)]
    print(kruskal_mst(4, edges))  # 7  (0-1: 1, 0-2: 2, 1-3: 4)
```

---

## 면접 포인트

**Q1. 경로 압축(Path Compression)의 동작 원리는?**
- find(x)를 호출할 때, 루트까지 재귀적으로 올라간 뒤 돌아오면서 경로 위의 모든 노드의 부모를 루트로 직접 연결한다.
- 이후 같은 경로를 탐색할 때 O(1)로 단축된다.

**Q2. Union by Rank vs Union by Size 차이는?**
- Rank: 트리 높이의 상한을 기준으로 합친다. 정확한 높이 추적은 경로 압축 시 불가능해 "상한"을 쓴다.
- Size: 집합의 원소 수를 기준으로 합친다. 더 직관적이며 실무에서 자주 쓰인다.
- 두 방법 모두 O(α(n)) 복잡도는 동일하다.

**Q3. 크루스칼에서 union-find를 쓰는 이유는?**
- 간선을 하나씩 추가할 때 사이클이 생기는지 빠르게 판단해야 한다.
- `union(u, v)`가 False를 반환하면 두 노드가 이미 같은 컴포넌트 → 사이클 → 해당 간선 스킵.

**Q4. α(n)(역아커만 함수)이란?**
- 아커만 함수의 역함수로, 극도로 느리게 증가한다.
- 현실적인 모든 n에서 α(n) <= 4이므로 사실상 상수로 취급한다.

---

## TODO(human)

```
1. union by size 버전을 직접 구현해보자.
   힌트: _rank 대신 _size 배열을 사용한다.
         더 작은 집합을 더 큰 집합 아래에 붙이고 size를 누적한다.

2. "섬의 개수" 문제를 유니온-파인드로 풀어보자 (BOJ 4196 또는 LeetCode 200).
   힌트: 2D 그리드의 인접한 '1'들을 union으로 합치고
         마지막 components 수가 답이다.

3. 경로 압축을 재귀 대신 반복문(iterative)으로 구현해보자.
   힌트: while 루프로 루트를 찾은 뒤, 다시 처음부터 순회하며
         경로 위 모든 노드의 parent를 루트로 갱신한다.
```

> 더 공부할 개념: 크루스칼 알고리즘 (Kruskal's MST), 프림 알고리즘과의 비교, 아커만 함수 (Ackermann Function)와 역함수의 수학적 배경
