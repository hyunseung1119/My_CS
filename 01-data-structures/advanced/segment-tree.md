# 세그먼트 트리 (Segment Tree)

## 한 줄 정의

배열의 구간(segment)을 트리 노드로 표현하여, 구간 합/최솟값/최댓값 쿼리와 점(point) 업데이트를 모두 O(log n)에 처리하는 자료구조.

---

## 핵심 개념

### 문제 배경

배열 `A = [2, 4, 3, 1, 6, 7, 8, 5]`에서 다음 두 연산이 반복된다면?

- `query(l, r)` — 구간 [l, r]의 합을 구하라
- `update(i, v)` — A[i] 값을 v로 변경하라

| 방법           | query    | update |
|----------------|----------|--------|
| 단순 배열      | O(n)     | O(1)   |
| 누적 합 배열   | O(1)     | O(n)   |
| 세그먼트 트리  | O(log n) | O(log n)|

세그먼트 트리는 두 연산 모두 O(log n)으로 균형을 맞춘다.

### 트리 구조

배열 `[2, 4, 3, 1]`을 구간 합 세그먼트 트리로 구성:

```
인덱스: 0   1   2   3
배열:  [2,  4,  3,  1]

              [0..3] = 10          <- 루트: 전체 합
             /        \
       [0..1] = 6    [2..3] = 4   <- 좌/우 절반
       /     \        /    \
  [0..0]=2  [1..1]=4 [2..2]=3  [3..3]=1  <- 리프: 원소 하나

트리 배열 표현 (1-indexed):
index:  1    2    3    4    5    6    7
value: [10,  6,   4,   2,   4,   3,   1]
       root left right  |   |    |    |
                      leaf leaf leaf leaf
```

### Build (트리 구성)

```
bottom-up 방식:
1. 리프 노드(인덱스 n..2n-1)에 원소 값 채우기
2. 부모 = 왼쪽 자식 + 오른쪽 자식 (합 기준)
3. 루트(인덱스 1)까지 반복

부모 인덱스 = i // 2
왼쪽 자식   = 2 * i
오른쪽 자식 = 2 * i + 1
```

### Query (구간 쿼리)

```
query(1, 3) — 인덱스 1~3 구간 합

              [0..3]=10
             /         \
       [0..1]=6       [2..3]=4
       /    \          /    \
    [0]=2  [1]=4    [2]=3  [3]=1

탐색 규칙:
- 노드의 구간이 쿼리 구간에 완전히 포함 -> 값 사용
- 노드의 구간이 쿼리 구간과 겹침 -> 자식으로 분할
- 겹치지 않음 -> 무시(0 반환)

query(1, 3):
  [0..3] 부분 겹침 -> 분할
    [0..1] 부분 겹침 -> 분할
      [0..0] 겹치지 않음 -> 0
      [1..1] 완전 포함  -> 4
    [2..3] 완전 포함    -> 4
  결과: 0 + 4 + 4 = 8
```

### Update (점 업데이트)

```
update(index=1, value=10): A[1] = 4 -> 10

변경 전 리프 [1..1] = 4
변경 후 리프 [1..1] = 10

부모 [0..1] = 2 + 10 = 12  (갱신)
루트 [0..3] = 12 + 4 = 16  (갱신)

-> 리프에서 루트까지 O(log n)개 노드만 갱신
```

---

## 시간 복잡도

| 연산            | 시간     | 설명                              |
|-----------------|----------|-----------------------------------|
| Build           | O(n)     | 전체 트리 구성                    |
| Query(l, r)     | O(log n) | 구간을 O(log n)개 노드로 분할     |
| Update(i, v)    | O(log n) | 리프 -> 루트 경로 갱신            |
| 공간 복잡도     | O(n)     | 트리 배열 크기 4n 이하            |

---

## 실전 사용처

| 사용처                  | 설명                                              |
|-------------------------|---------------------------------------------------|
| 구간 합 (Range Sum)     | 주식 거래량 구간 합계, 로그 분석                  |
| 구간 최솟값/최댓값      | RMQ (Range Minimum Query), 슬라이딩 윈도우 최소  |
| 구간 업데이트 (Lazy)    | 게임 데미지 처리, 구간 전체에 값 더하기           |
| 코딩 테스트             | BOJ/Codeforces 구간 쿼리 문제의 표준 풀이        |
| 데이터베이스 인덱스     | 특정 범위 집계 쿼리 최적화                        |

---

## 구현 예시 (Python)

```python
class SegmentTree:
    """구간 합 세그먼트 트리 (1-indexed 내부 배열)."""

    def __init__(self, data: list[int]):
        self._n = len(data)
        # 트리 크기: 4n이면 항상 충분
        self._tree = [0] * (4 * self._n)
        self._build(data, node=1, start=0, end=self._n - 1)

    # --- 공개 인터페이스 ---

    def query(self, left: int, right: int) -> int:
        """[left, right] 구간 합 반환. O(log n)"""
        return self._query(node=1, start=0, end=self._n - 1,
                           left=left, right=right)

    def update(self, index: int, value: int) -> None:
        """index 위치 값을 value로 변경. O(log n)"""
        self._update(node=1, start=0, end=self._n - 1,
                     index=index, value=value)

    # --- 내부 재귀 메서드 ---

    def _build(self, data: list[int], node: int, start: int, end: int) -> None:
        if start == end:
            self._tree[node] = data[start]
            return
        mid = (start + end) // 2
        self._build(data, 2 * node,     start, mid)
        self._build(data, 2 * node + 1, mid + 1, end)
        self._tree[node] = self._tree[2 * node] + self._tree[2 * node + 1]

    def _query(self, node: int, start: int, end: int,
               left: int, right: int) -> int:
        if right < start or end < left:
            return 0                           # 겹치지 않음
        if left <= start and end <= right:
            return self._tree[node]            # 완전 포함
        mid = (start + end) // 2
        left_sum  = self._query(2 * node,     start, mid,     left, right)
        right_sum = self._query(2 * node + 1, mid + 1, end,   left, right)
        return left_sum + right_sum

    def _update(self, node: int, start: int, end: int,
                index: int, value: int) -> None:
        if start == end:
            self._tree[node] = value
            return
        mid = (start + end) // 2
        if index <= mid:
            self._update(2 * node,     start, mid,     index, value)
        else:
            self._update(2 * node + 1, mid + 1, end,   index, value)
        self._tree[node] = self._tree[2 * node] + self._tree[2 * node + 1]


# --- 사용 예시 ---
if __name__ == "__main__":
    data = [2, 4, 3, 1, 6, 7, 8, 5]
    st = SegmentTree(data)

    print(st.query(0, 3))   # 10  (2+4+3+1)
    print(st.query(2, 5))   # 17  (3+1+6+7)

    st.update(3, 10)        # data[3] = 1 -> 10
    print(st.query(0, 3))   # 19  (2+4+3+10)
```

---

## 면접 포인트

**Q1. 누적 합 배열(Prefix Sum)과 세그먼트 트리의 선택 기준은?**
- 배열이 불변(read-only)이거나 업데이트가 드물다면 누적 합이 query O(1)로 유리.
- 업데이트가 빈번하면 세그먼트 트리 사용. 두 연산 모두 O(log n)으로 균형을 맞춘다.

**Q2. Lazy Propagation(지연 전파)이란?**
- 구간 전체를 한 번에 업데이트할 때(예: [l,r] 구간에 +5), 매번 모든 리프를 갱신하면 O(n).
- Lazy 태그를 노드에 저장해 실제로 필요할 때만 자식에게 전달하면 O(log n)으로 단축.

**Q3. 세그먼트 트리로 구간 최솟값(RMQ)을 구하려면?**
- `_build`와 `_query`의 집계 연산을 `+` 대신 `min()`으로 교체하면 된다.
- 구조는 동일, 집계 함수만 달라진다.

**Q4. 공간 복잡도가 4n인 이유는?**
- 완전 이진 트리는 2n 크기면 충분하지만, n이 2의 제곱수가 아닐 때 마지막 레벨 노드가 2n을 초과할 수 있어 안전하게 4n을 사용한다.

---

## TODO(human)

```
1. 구간 최솟값(RMQ) 버전을 직접 구현해보자.
   힌트: _build와 _query에서 + 를 min()으로 바꾸면 된다.
         단, query의 "겹치지 않음" 기저값은 float('inf')로 변경.

2. 아래 문제를 풀어보자 (BOJ 2042 - 구간 합 구하기):
   https://www.acmicpc.net/problem/2042
   세그먼트 트리의 표준 적용 문제다.

3. Lazy Propagation을 추가해 구간 업데이트(range update)를
   O(log n)에 처리하는 버전을 구현해보자.
   힌트: _tree 외에 _lazy 배열을 추가로 관리한다.
```

> 더 공부할 개념: Lazy Propagation (지연 전파), Fenwick Tree (Binary Indexed Tree / BIT) — 구현이 더 간결하지만 기능은 더 제한적
