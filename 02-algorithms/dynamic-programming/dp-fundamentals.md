# 동적 프로그래밍 기초 (Dynamic Programming Fundamentals)

## 한 줄 정의

**최적 부분 구조(Optimal Substructure)**와 **중복 부분 문제(Overlapping Subproblems)**를 가진 문제를 중간 결과를 저장하여 중복 계산을 없애는 최적화 기법이다.

---

## 핵심 개념 (Core Concepts)

### DP의 두 가지 핵심 조건

```
조건 1: 최적 부분 구조 (Optimal Substructure)
  전체 문제의 최적해가 부분 문제의 최적해로 구성됨

  예) 최단 경로: A→C의 최단경로가 A→B + B→C 최단경로로 구성
  예) 피보나치: F(n) = F(n-1) + F(n-2)

조건 2: 중복 부분 문제 (Overlapping Subproblems)
  같은 부분 문제가 여러 번 반복해서 계산됨

  피보나치 재귀 호출 트리:
         F(5)
        /    \
      F(4)   F(3)
      /  \   /  \
    F(3) F(2) F(2) F(1)
    /  \
  F(2) F(1)

  F(3)이 2번, F(2)가 3번 계산됨 → 중복!
  DP: 계산한 값을 저장 → 재계산 없음
```

### 메모이제이션 vs 타뷸레이션

```
메모이제이션 (Memoization) — 하향식 (Top-Down):
  재귀로 큰 문제 → 작은 문제로 분해
  이미 계산된 결과는 캐시에서 즉시 반환
  필요한 부분만 계산 (Lazy Evaluation)

  F(5)
   ↓ 재귀 호출
  F(4) → F(3) → F(2) → F(1) (캐시 없으면 계산, 있으면 즉시 반환)

타뷸레이션 (Tabulation) — 상향식 (Bottom-Up):
  작은 문제부터 순서대로 계산하여 테이블 채우기
  반복문 기반, 모든 부분 문제 계산
  캐시 오버헤드 없음

  F(0)=0 → F(1)=1 → F(2)=1 → F(3)=2 → F(4)=3 → F(5)=5

비교:
  메모이제이션: 자연스러운 재귀, 불필요한 계산 없음, 스택 오버헤드
  타뷸레이션:   반복문, 약간 빠름, 공간 최적화 쉬움, 순서 고려 필요
```

---

## 시간/공간 복잡도 (Complexity)

```
DP의 복잡도 = 부분 문제 수 × 부분 문제당 시간

피보나치:
  부분 문제 수: n개
  각 부분 문제 시간: O(1) (덧셈)
  총 시간: O(n)  [단순 재귀: O(2^n) → DP로 O(n)!]

0/1 배낭:
  부분 문제 수: n × W (아이템 수 × 최대 무게)
  각 부분 문제 시간: O(1)
  총 시간: O(nW)

LCS:
  부분 문제 수: m × n (두 문자열 길이)
  각 부분 문제 시간: O(1)
  총 시간: O(mn)
```

---

## 문제 1: 피보나치 수열 (Fibonacci)

### 문제 정의

```
F(0) = 0
F(1) = 1
F(n) = F(n-1) + F(n-2)  (n ≥ 2)

단순 재귀: O(2^n) — 지수 시간
DP:       O(n)   — 선형 시간
```

### 구현

```python
import sys
from functools import lru_cache

# 방법 1: 메모이제이션 (Top-Down)
@lru_cache(maxsize=None)
def fib_memo(n: int) -> int:
    if n <= 1:
        return n
    return fib_memo(n - 1) + fib_memo(n - 2)

# 방법 2: 타뷸레이션 (Bottom-Up)
def fib_tab(n: int) -> int:
    if n <= 1:
        return n
    dp = [0] * (n + 1)
    dp[0], dp[1] = 0, 1
    for i in range(2, n + 1):
        dp[i] = dp[i-1] + dp[i-2]
    return dp[n]

# 방법 3: 공간 최적화 (이전 두 값만 유지)
def fib_optimized(n: int) -> int:
    if n <= 1:
        return n
    prev2, prev1 = 0, 1
    for _ in range(2, n + 1):
        prev2, prev1 = prev1, prev1 + prev2
    return prev1

print(fib_optimized(10))   # 55
```

---

## 문제 2: 0/1 배낭 문제 (0/1 Knapsack)

### 문제 정의

```
n개의 아이템: 각각 무게(weight)와 가치(value)
배낭 최대 허용 무게: W

각 아이템은 담거나(1) 안 담거나(0)
→ 총 무게 ≤ W이면서 총 가치가 최대가 되도록

점화식:
  dp[i][w] = i번째 아이템까지 고려했을 때, 무게 한도 w에서의 최대 가치

  dp[i][w] = dp[i-1][w]                                  (i번 아이템 안 담음)
           = max(dp[i-1][w], dp[i-1][w-weight[i]] + value[i])  (담을 수 있으면)
```

### DP 테이블 추적

```
아이템:
  1: 무게=2, 가치=6
  2: 무게=2, 가치=10
  3: 무게=3, 가치=12
배낭 한도 W=5

dp[i][w] 테이블 (i: 아이템, w: 무게 한도):

        w=0  w=1  w=2  w=3  w=4  w=5
i=0:     0    0    0    0    0    0   (아이템 없음)
i=1:     0    0    6    6    6    6   (아이템1: 무게2, 가치6)
i=2:     0    0   10   10   16   16   (아이템2: 무게2, 가치10)
i=3:     0    0   10   12   16   22   (아이템3: 무게3, 가치12)

최적: dp[3][5] = 22 (아이템2 + 아이템3, 무게 2+3=5, 가치 10+12=22)
```

### 구현

```python
def knapsack_01(weights: list, values: list, W: int) -> int:
    """
    0/1 배낭 문제 (타뷸레이션)
    - 시간복잡도: O(n * W)
    - 공간복잡도: O(n * W) 또는 O(W) 최적화 시
    """
    n = len(weights)
    dp = [[0] * (W + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        for w in range(W + 1):
            # i번 아이템 안 담기
            dp[i][w] = dp[i-1][w]
            # i번 아이템 담기 (무게가 허용되면)
            if weights[i-1] <= w:
                dp[i][w] = max(dp[i][w],
                               dp[i-1][w - weights[i-1]] + values[i-1])

    return dp[n][W]


# 공간 최적화: O(W)
def knapsack_01_optimized(weights: list, values: list, W: int) -> int:
    dp = [0] * (W + 1)
    for i in range(len(weights)):
        # 역순으로 순회 (덮어쓰기 방지 — 이전 행 값 유지)
        for w in range(W, weights[i] - 1, -1):
            dp[w] = max(dp[w], dp[w - weights[i]] + values[i])
    return dp[W]


# 사용 예시
weights = [2, 2, 3]
values = [6, 10, 12]
W = 5
print(knapsack_01(weights, values, W))            # 22
print(knapsack_01_optimized(weights, values, W))  # 22
```

---

## 문제 3: 최장 공통 부분 수열 (LCS, Longest Common Subsequence)

### 문제 정의

```
두 문자열에서 공통으로 나타나는 가장 긴 부분 수열(연속 아님)

예) X = "ABCBDAB",  Y = "BDCAB"
    LCS = "BCAB" 또는 "BDAB" (길이 4)

점화식:
  dp[i][j] = X의 i번째, Y의 j번째까지의 LCS 길이

  X[i] == Y[j]: dp[i][j] = dp[i-1][j-1] + 1  (같은 문자 → 포함)
  X[i] != Y[j]: dp[i][j] = max(dp[i-1][j], dp[i][j-1])  (더 긴 것 선택)
```

### DP 테이블 추적

```
X = "ABCB"
Y = "BCB"

        ""  B   C   B
""       0   0   0   0
A        0   0   0   0
B        0   1   1   1
C        0   1   2   2
B        0   1   2   3

LCS 길이: dp[4][3] = 3
LCS 복원: "BCB"
```

### 구현

```python
def lcs(s1: str, s2: str) -> str:
    """
    최장 공통 부분 수열 (LCS)
    - 시간복잡도: O(m*n)
    - 공간복잡도: O(m*n)
    """
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i-1] == s2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])

    # LCS 복원 (역추적)
    result = []
    i, j = m, n
    while i > 0 and j > 0:
        if s1[i-1] == s2[j-1]:
            result.append(s1[i-1])
            i -= 1
            j -= 1
        elif dp[i-1][j] > dp[i][j-1]:
            i -= 1
        else:
            j -= 1

    return ''.join(reversed(result))


print(lcs("ABCBDAB", "BDCAB"))  # "BCAB" 또는 "BDAB"
```

---

## 문제 4: 최장 증가 부분 수열 (LIS, Longest Increasing Subsequence)

### 문제 정의

```
배열에서 원소가 순서대로 증가하는 가장 긴 부분 수열

예) [10, 9, 2, 5, 3, 7, 101, 18]
    LIS = [2, 3, 7, 101] (길이 4)
    또는 [2, 5, 7, 101]

점화식 (O(n²)):
  dp[i] = i번째 원소로 끝나는 LIS의 최대 길이
  dp[i] = max(dp[j] + 1) for j < i if arr[j] < arr[i]
```

### 구현

```python
def lis_dp(arr: list) -> int:
    """
    LIS — O(n²) DP
    """
    n = len(arr)
    dp = [1] * n   # 각 원소 자신만으로 이루어진 LIS = 1

    for i in range(1, n):
        for j in range(i):
            if arr[j] < arr[i]:
                dp[i] = max(dp[i], dp[j] + 1)

    return max(dp)


def lis_binary_search(arr: list) -> int:
    """
    LIS — O(n log n) 이진 탐색 최적화
    tails[i]: 길이 i+1인 증가 수열의 마지막 원소 중 최솟값
    """
    import bisect
    tails = []
    for num in arr:
        pos = bisect.bisect_left(tails, num)
        if pos == len(tails):
            tails.append(num)   # 새로운 길이 확장
        else:
            tails[pos] = num    # 더 작은 값으로 교체 (미래 확장 용이)
    return len(tails)


arr = [10, 9, 2, 5, 3, 7, 101, 18]
print(lis_dp(arr))              # 4
print(lis_binary_search(arr))   # 4
```

---

## DP 문제 풀이 프레임워크

```
1. 상태 정의:    dp[?][?] = 무엇을 나타내는가?
2. 점화식 유도:  dp[i] = f(dp[i-1], dp[i-2], ...)
3. 기저 조건:   dp[0] = ?, dp[1] = ?
4. 계산 순서:   어떤 순서로 채워야 하는가?
5. 최종 답:     dp[?]에서 답을 읽는 방법

예) LCS 설계:
  1. dp[i][j] = X[0..i]와 Y[0..j]의 LCS 길이
  2. X[i]==Y[j]: dp[i][j] = dp[i-1][j-1]+1
     else:      dp[i][j] = max(dp[i-1][j], dp[i][j-1])
  3. dp[0][j] = 0, dp[i][0] = 0
  4. i, j 오름차순으로 채움
  5. dp[m][n] = 최종 LCS 길이
```

---

## 면접 포인트 (Interview Points)

### Q1. DP와 분할정복의 차이?
```
분할정복: 부분 문제가 독립적 (중복 없음)
          예) 병합 정렬: 왼쪽/오른쪽 배열은 서로 영향 없음

DP: 부분 문제가 중복됨 → 메모이제이션/타뷸레이션으로 해결
    예) 피보나치: F(3)이 여러 번 계산됨

"DP = 분할정복 + 메모이제이션"으로 이해 가능
```

### Q2. DP와 그리디의 차이?
```
그리디: 매 단계 지역 최적 선택 → 전체 최적 (항상 보장되진 않음)
        예) 동전 교환: 큰 동전부터 선택
        예외: 동전 {1, 3, 4}로 6 만들기
              그리디: 4+1+1=3개, 최적: 3+3=2개

DP: 모든 가능성 탐색 → 전체 최적 보장
    모든 경우를 체계적으로 고려

"그리디가 통하는지 확인하려면 DP 풀이와 비교"
```

### Q3. 메모이제이션 vs 타뷸레이션 선택 기준?
```
메모이제이션 선호:
  - 모든 부분 문제가 필요하지 않을 때 (Lazy)
  - 재귀 구조가 직관적일 때
  - 트리 DP 등 방향이 복잡할 때

타뷸레이션 선호:
  - 모든 부분 문제가 필요할 때
  - 공간 최적화(O(W) 배낭) 필요할 때
  - 재귀 스택 깊이 제한 걱정될 때
```

---

## TODO(human)

```
// TODO(human): 아래를 직접 구현해보세요

1. 동전 교환 문제 (Coin Change)
   동전 종류 [1, 5, 10, 25]로 금액 N을 만들 수 있는 최소 동전 수
   점화식: dp[i] = min(dp[i], dp[i - coin] + 1) for coin in coins
   힌트: dp[0]=0, 나머지 초기값=∞

2. 최장 공통 부분 문자열 (LCSS — Longest Common SubString, 연속)
   LCS와 다르게 부분 수열이 아닌 연속된 문자열
   힌트: X[i]==Y[j]일 때만 dp[i][j]=dp[i-1][j-1]+1, 다르면 0

3. 아래 배낭 문제를 dp 테이블을 직접 채우며 풀어보세요
   아이템: [(무게=1, 가치=1), (무게=2, 가치=6), (무게=3, 가치=10), (무게=5, 가치=16)]
   배낭 한도: W=7
```

---

> **더 깊이 공부할 개념**:
> 1. **구간 DP (Interval DP)** — 행렬 연쇄 곱셈, 팰린드롬 분할
> 2. **비트마스크 DP** — 상태를 비트로 표현, 외판원 문제(TSP) 등에 활용
