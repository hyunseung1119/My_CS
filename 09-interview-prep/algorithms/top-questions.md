# 알고리즘 면접 질문 TOP 15

---

## Q1. 주요 정렬 알고리즘을 비교하세요.

### 핵심 답변 (30초)

퀵 정렬은 평균 O(n log n)으로 가장 빠르지만 최악 O(n²), 병합 정렬은 항상 O(n log n)이지만 O(n) 추가 공간 필요, 힙 정렬은 O(n log n) + O(1) 공간. 실무에서는 대부분 퀵 정렬(또는 개선된 TimSort)을 사용합니다.

### 상세 설명 (2분)

```
정렬 알고리즘 비교
+------------------+----------+----------+----------+--------+---------+
| 알고리즘         | 최선     | 평균     | 최악     | 공간   | 안정성  |
+------------------+----------+----------+----------+--------+---------+
| Bubble Sort      | O(n)     | O(n²)    | O(n²)    | O(1)   | 안정    |
| Selection Sort   | O(n²)    | O(n²)    | O(n²)    | O(1)   | 불안정  |
| Insertion Sort   | O(n)     | O(n²)    | O(n²)    | O(1)   | 안정    |
| Merge Sort       | O(n logn)| O(n logn)| O(n logn)| O(n)   | 안정    |
| Quick Sort       | O(n logn)| O(n logn)| O(n²)    | O(logn)| 불안정  |
| Heap Sort        | O(n logn)| O(n logn)| O(n logn)| O(1)   | 불안정  |
| Counting Sort    | O(n+k)   | O(n+k)   | O(n+k)   | O(k)   | 안정    |
| Radix Sort       | O(nk)    | O(nk)    | O(nk)    | O(n+k) | 안정    |
| TimSort          | O(n)     | O(n logn)| O(n logn)| O(n)   | 안정    |
+------------------+----------+----------+----------+--------+---------+
```

**퀵 정렬 동작 원리**:

```
[Quick Sort - Pivot 기반 분할]

배열: [3, 6, 8, 10, 1, 2, 1]
피벗: 마지막 원소 = 1

분할 후: [1] [1] [3, 6, 8, 10, 2]
              ^
           피벗 위치

재귀적으로 각 부분 배열에 적용:
최종: [1, 1, 2, 3, 6, 8, 10]
```

```javascript
function quickSort(arr, left = 0, right = arr.length - 1) {
  if (left >= right) return;

  const pivotIndex = partition(arr, left, right);
  quickSort(arr, left, pivotIndex - 1);
  quickSort(arr, pivotIndex + 1, right);
}

function partition(arr, left, right) {
  const pivot = arr[right];
  let i = left - 1;

  for (let j = left; j < right; j++) {
    if (arr[j] <= pivot) {
      i++;
      [arr[i], arr[j]] = [arr[j], arr[i]];
    }
  }
  [arr[i + 1], arr[right]] = [arr[right], arr[i + 1]];
  return i + 1;
}
```

**병합 정렬 동작 원리**:

```
[Merge Sort - 분할 정복]

[38, 27, 43, 3]
     |
   분할
  /       \
[38, 27]  [43, 3]
   |          |
 분할        분할
[38] [27]  [43] [3]
   |          |
  병합        병합
[27, 38]  [3, 43]
        |
      병합
  [3, 27, 38, 43]
```

### 꼬리질문 대비

**Q: 퀵 정렬의 최악 케이스를 어떻게 방지하나요?**

이미 정렬된 배열에서 첫/마지막 원소를 피벗으로 선택 시 O(n²). 해결책: 1) 랜덤 피벗 선택, 2) 중앙값-3 (Median-of-3), 3) 3-way partition (중복 원소가 많을 때).

**Q: 안정 정렬(Stable Sort)이 중요한 경우는?**

같은 키를 가진 원소들의 상대 순서가 유지되어야 할 때. 예: 이름으로 정렬된 데이터를 나이로 재정렬할 때 이름 순서도 유지하고 싶은 경우.

---

## Q2. 이진 탐색(Binary Search)과 그 변형을 설명하세요.

### 핵심 답변 (30초)

이진 탐색은 정렬된 배열에서 O(log n)으로 탐색합니다. 범위를 절반씩 줄이는 방식이며, lower_bound(첫 번째 같거나 큰 값)와 upper_bound(처음으로 큰 값) 변형이 중요합니다.

### 상세 설명 (2분)

```
[이진 탐색 동작]

배열: [1, 3, 5, 7, 9, 11, 13]  target=7
       L           M         R

Step 1: L=0, R=6, M=3, arr[3]=7 == target -> 찾음!

target=6:
Step 1: L=0, R=6, M=3, arr[3]=7 > 6 -> R=2
Step 2: L=0, R=2, M=1, arr[1]=3 < 6 -> L=2
Step 3: L=2, R=2, M=2, arr[2]=5 < 6 -> L=3
Step 4: L=3 > R=2 -> 없음!
```

```javascript
// 기본 이진 탐색
function binarySearch(arr, target) {
  let left = 0, right = arr.length - 1;

  while (left <= right) {
    const mid = Math.floor((left + right) / 2);
    // mid = left + Math.floor((right - left) / 2)  // 오버플로우 방지
    if (arr[mid] === target) return mid;
    if (arr[mid] < target) left = mid + 1;
    else right = mid - 1;
  }
  return -1;
}

// Lower Bound: target 이상인 첫 번째 인덱스
function lowerBound(arr, target) {
  let left = 0, right = arr.length;

  while (left < right) {
    const mid = Math.floor((left + right) / 2);
    if (arr[mid] < target) left = mid + 1;
    else right = mid;
  }
  return left;
}

// Upper Bound: target 초과인 첫 번째 인덱스
function upperBound(arr, target) {
  let left = 0, right = arr.length;

  while (left < right) {
    const mid = Math.floor((left + right) / 2);
    if (arr[mid] <= target) left = mid + 1;
    else right = mid;
  }
  return left;
}
```

**이진 탐색 응용 패턴 - 파라메트릭 서치**:

```
"조건을 만족하는 최솟값/최댓값을 구하라"
-> 정답 공간에 이진 탐색

예: "배달 시간이 T 이하가 되도록 할 때, 최소 배달원 수는?"
  - 배달원 수에 이진 탐색
  - check(mid): mid명으로 T시간 내 가능한가?
  -> O(log N * 검증 비용)
```

### 꼬리질문 대비

**Q: 회전된 정렬 배열에서 이진 탐색을 어떻게 하나요?**

`[4,5,6,7,0,1,2]` 같은 배열: mid를 기준으로 어느 쪽이 정렬되어 있는지 확인 후, target이 정렬된 쪽에 있으면 그쪽으로, 아니면 다른 쪽으로 이동.

---

## Q3. 동적 프로그래밍(DP)과 그리디 알고리즘을 비교하세요.

### 핵심 답변 (30초)

DP는 모든 부분 문제를 풀어 최적해를 보장하며 O(n²) 이상 소요, 그리디는 각 단계에서 최선 선택만 해 빠르지만 항상 최적이 아닙니다. 그리디 적용 조건: 탐욕 선택 속성 + 최적 부분 구조.

### 상세 설명 (2분)

```
[동전 문제로 비교]

동전: [1, 5, 6, 9], 목표: 11원

그리디 (최댓값 우선 선택):
  9 선택 -> 남은 2원
  1 선택 -> 남은 1원
  1 선택 -> 완료
  총 3개 (9 + 1 + 1)

DP (모든 경우 탐색):
  11 = 5 + 6
  총 2개 (5 + 6) <- 최적!

그리디가 틀렸다! (동전 종류에 따라)
```

**DP 적용 판단 기준**:

```
DP를 써야 할 때:
  [ ] 최적 부분 구조: 전체 최적해가 부분 최적해로 구성
  [ ] 중복 부분 문제: 같은 부분 문제가 반복 계산됨
  예: 피보나치, 배낭 문제, LCS, 최장 증가 부분 수열

그리디를 써야 할 때:
  [ ] 탐욕 선택 속성: 각 단계의 최선이 전체 최선
  [ ] 최적 부분 구조
  예: 활동 선택, 허프만 코딩, 크루스칼 MST
```

```javascript
// DP - 배낭 문제 (0/1 Knapsack)
function knapsack(weights, values, capacity) {
  const n = weights.length;
  // dp[i][w] = i번째 물건까지 고려, 용량 w에서 최대 가치
  const dp = Array(n + 1).fill(null).map(() => Array(capacity + 1).fill(0));

  for (let i = 1; i <= n; i++) {
    for (let w = 0; w <= capacity; w++) {
      // 현재 물건을 안 넣는 경우
      dp[i][w] = dp[i-1][w];

      // 현재 물건을 넣는 경우 (용량이 충분할 때)
      if (weights[i-1] <= w) {
        dp[i][w] = Math.max(dp[i][w],
          dp[i-1][w - weights[i-1]] + values[i-1]);
      }
    }
  }
  return dp[n][capacity];
}
```

### 꼬리질문 대비

**Q: 메모이제이션(Memoization)과 타뷸레이션(Tabulation)의 차이는?**

메모이제이션: 탑다운(Top-Down), 재귀 + 캐시. 필요한 부분 문제만 계산.
타뷸레이션: 바텀업(Bottom-Up), 반복문 + 배열. 모든 부분 문제 미리 계산. 실제로 타뷸레이션이 스택 오버플로우 위험이 없어 더 선호됩니다.

---

## Q4. 최장 증가 부분 수열(LIS)을 O(n log n)에 구하세요.

### 핵심 답변 (30초)

DP로 O(n²), 이진 탐색을 결합하면 O(n log n). 현재까지의 LIS 후보 배열을 유지하며, 새 원소를 이진 탐색으로 삽입할 위치를 찾습니다.

### 상세 설명 (2분)

```
[LIS O(n log n)]

배열: [10, 9, 2, 5, 3, 7, 101, 18]
tails = []  (tails[i] = 길이 i+1인 LIS의 가장 작은 마지막 원소)

10 -> tails=[10]
 9 -> tails=[9]     (10 대체)
 2 -> tails=[2]     (9 대체)
 5 -> tails=[2,5]   (추가)
 3 -> tails=[2,3]   (5 대체)
 7 -> tails=[2,3,7] (추가)
101 -> tails=[2,3,7,101]
18  -> tails=[2,3,7,18]  (101 대체)

LIS 길이 = tails 길이 = 4
```

```javascript
function lengthOfLIS(nums) {
  const tails = [];

  for (const num of nums) {
    // lower_bound: num 이상인 첫 위치
    let left = 0, right = tails.length;
    while (left < right) {
      const mid = Math.floor((left + right) / 2);
      if (tails[mid] < num) left = mid + 1;
      else right = mid;
    }
    tails[left] = num;
  }
  return tails.length;
}
```

---

## Q5. 시간복잡도 분석 - Big O 표기법을 설명하세요.

### 핵심 답변 (30초)

Big O는 입력 크기 n에 대한 알고리즘의 최악 수행 시간(또는 공간)의 점근적 상한입니다. 상수와 하위 항을 무시하고 지배적인 항만 표현합니다.

### 상세 설명 (2분)

```
Big O 복잡도 계층 (빠름 -> 느림)

O(1)        : 상수 - 배열 인덱스 접근
O(log n)    : 로그 - 이진 탐색
O(n)        : 선형 - 배열 순회
O(n log n)  : 선형로그 - 퀵정렬, 병합정렬
O(n²)       : 이차 - 버블정렬, 이중 루프
O(2^n)      : 지수 - 부분집합 생성
O(n!)       : 팩토리얼 - 순열 생성

[성능 비교 n=1000]
O(1)      -> 1 연산
O(log n)  -> 10 연산
O(n)      -> 1,000 연산
O(n log n)-> 10,000 연산
O(n²)     -> 1,000,000 연산
O(2^n)    -> 10^301 연산 (불가능!)
```

**분석 예시**:

```javascript
// O(n²) - 이중 루프
for (let i = 0; i < n; i++) {        // n번
  for (let j = 0; j < n; j++) {      // n번
    // O(n²)
  }
}

// O(n log n) - 루프 안에 이진 탐색
for (let i = 0; i < n; i++) {        // n번
  binarySearch(arr, arr[i]);          // log n번
  // O(n log n)
}

// O(log n) - 매 반복마다 절반으로 줄어듦
while (n > 1) {
  n = Math.floor(n / 2);             // log n번
}
```

### 꼬리질문 대비

**Q: 분할 상각(Amortized) 분석이란?**

단일 연산의 최악 대신, 일련의 연산 전체의 평균 비용을 분석. 예: 동적 배열의 push는 가끔 O(n) (resizing), 하지만 n번 push의 총 비용은 O(n) -> 분할 상각 O(1).

---

## Q6. 재귀(Recursion)와 반복(Iteration)을 비교하세요.

### 핵심 답변 (30초)

재귀는 코드가 간결하고 직관적이지만 함수 호출 오버헤드와 스택 오버플로우 위험이 있습니다. 반복은 메모리 효율적이고 빠르지만 복잡한 알고리즘은 구현이 어렵습니다.

### 상세 설명 (2분)

```
[피보나치 비교]

재귀 O(2^n) - 중복 계산!:
fib(5)
├── fib(4)
│   ├── fib(3)
│   │   ├── fib(2) ...
│   │   └── fib(1)
│   └── fib(2) ...  <- 중복!
└── fib(3) ...      <- 중복!

메모이제이션으로 O(n):
const memo = {};
function fib(n) {
  if (n <= 1) return n;
  if (memo[n]) return memo[n];
  memo[n] = fib(n-1) + fib(n-2);
  return memo[n];
}

반복 O(n), O(1) 공간:
function fib(n) {
  if (n <= 1) return n;
  let a = 0, b = 1;
  for (let i = 2; i <= n; i++) {
    [a, b] = [b, a + b];
  }
  return b;
}
```

**꼬리 재귀(Tail Recursion)**:

```javascript
// 일반 재귀 (스택 프레임 n개)
function factorial(n) {
  if (n === 0) return 1;
  return n * factorial(n - 1); // 반환 후 곱셈 필요
}

// 꼬리 재귀 (최적화 시 O(1) 스택)
function factorial(n, acc = 1) {
  if (n === 0) return acc;
  return factorial(n - 1, n * acc); // 마지막이 순수 재귀 호출
}
```

---

## Q7. 분할 정복(Divide and Conquer)을 설명하세요.

### 핵심 답변 (30초)

문제를 더 작은 부분 문제로 분할하고, 각각 해결한 후 결과를 합치는 방식입니다. 병합 정렬, 퀵 정렬, 이진 탐색, 거듭제곱 계산이 대표적입니다.

### 상세 설명 (2분)

```
[분할 정복 3단계]

1. Divide  (분할): 문제를 부분 문제로 분할
2. Conquer (정복): 각 부분 문제 재귀적으로 해결
3. Combine (합병): 해를 합쳐 전체 해 구성

[예: 거듭제곱 x^n]
일반: x * x * x * ... (n번) = O(n)
분할 정복: O(log n)

x^n = x^(n/2) * x^(n/2)        (n이 짝수)
x^n = x^(n/2) * x^(n/2) * x    (n이 홀수)
```

```javascript
function power(x, n) {
  if (n === 0) return 1;
  if (n < 0) return 1 / power(x, -n);

  if (n % 2 === 0) {
    const half = power(x, n / 2);
    return half * half;            // O(log n)
  } else {
    return x * power(x, n - 1);
  }
}
```

---

## Q8. 그래프 최단 경로 알고리즘을 비교하세요.

### 핵심 답변 (30초)

BFS는 가중치 없는 그래프에서 O(V+E), 다익스트라는 양의 가중치에서 O((V+E) log V), 벨만-포드는 음수 가중치도 처리하며 O(VE), 플로이드-워샬은 모든 쌍 최단 경로 O(V³).

### 상세 설명 (2분)

```
최단 경로 알고리즘 비교
+------------------+----------+----------+---------------+
| 알고리즘         | 시간     | 음수 간선| 용도          |
+------------------+----------+----------+---------------+
| BFS              | O(V+E)   | 불가     | 가중치 없는   |
| Dijkstra         | O((V+E)logV)| 불가  | 양수 가중치   |
| Bellman-Ford     | O(VE)    | 가능     | 음수 간선     |
| Floyd-Warshall   | O(V³)    | 가능     | 모든 쌍       |
+------------------+----------+----------+---------------+
```

```javascript
// 다익스트라 (최소 힙 사용)
function dijkstra(graph, start) {
  const dist = {};
  const minHeap = [[0, start]]; // [거리, 노드]
  dist[start] = 0;

  while (minHeap.length > 0) {
    const [d, u] = minHeap.shift(); // 실제론 우선순위 큐 사용
    if (d > dist[u]) continue;      // 이미 더 짧은 경로 발견

    for (const [v, weight] of graph[u]) {
      const newDist = dist[u] + weight;
      if (newDist < (dist[v] ?? Infinity)) {
        dist[v] = newDist;
        minHeap.push([newDist, v]);
      }
    }
  }
  return dist;
}
```

---

## Q9. MST(최소 신장 트리) 알고리즘을 비교하세요.

### 핵심 답변 (30초)

크루스칼(Kruskal)은 간선을 가중치 순 정렬 후 Union-Find로 사이클 체크, O(E log E). 프림(Prim)은 최소 힙으로 정점 확장, O((V+E) log V). 간선이 적으면 크루스칼, 많으면 프림.

### 상세 설명 (2분)

```
[크루스칼 알고리즘]

1. 모든 간선을 가중치 오름차순 정렬
2. 가장 작은 간선부터 선택
3. 사이클을 형성하지 않으면 MST에 추가 (Union-Find)
4. V-1개 간선 선택 시 종료

[예시]
간선: (A-B,1), (B-C,2), (A-C,3), (C-D,4)

선택: (A-B,1) -> {A,B}, {C}, {D}
선택: (B-C,2) -> {A,B,C}, {D}
선택: (A-C,3) -> 사이클! 건너뜀
선택: (C-D,4) -> {A,B,C,D} 완성!
MST 가중치 = 1+2+4 = 7
```

---

## Q10. 백트래킹(Backtracking)이란?

### 핵심 답변 (30초)

유망하지 않은 분기를 가지치기(Pruning)하여 탐색 공간을 줄이는 완전 탐색 기법입니다. N-Queens, 스도쿠, 순열/조합 생성에 사용됩니다.

### 상세 설명 (2분)

```
[N-Queens 백트래킹]

4x4 체스판에 4개의 퀸 배치 (서로 공격 안 하게)

행 1: Q _ _ _
행 2: _ _ Q _  <- 검사: 같은 열? 대각선?
행 3: _ _ _ _  <- 경우의 수 탐색
행 4: _ _ _ _

유망하지 않으면 백트래킹 (이전 행으로)

[의사 코드]
function backtrack(row):
  if row == n: solution 발견!

  for col in 0..n:
    if isValid(row, col):  <- 가지치기
      place(row, col)
      backtrack(row + 1)
      remove(row, col)     <- 백트래킹
```

```javascript
function solveNQueens(n) {
  const results = [];
  const board = Array(n).fill(-1); // board[row] = 퀸의 열

  function isValid(row, col) {
    for (let r = 0; r < row; r++) {
      const c = board[r];
      if (c === col) return false;                  // 같은 열
      if (Math.abs(r - row) === Math.abs(c - col)) // 대각선
        return false;
    }
    return true;
  }

  function backtrack(row) {
    if (row === n) {
      results.push([...board]);
      return;
    }
    for (let col = 0; col < n; col++) {
      if (isValid(row, col)) {
        board[row] = col;
        backtrack(row + 1);
        board[row] = -1; // 백트래킹
      }
    }
  }

  backtrack(0);
  return results;
}
```

---

## Q11. 위상 정렬(Topological Sort)을 설명하세요.

### 핵심 답변 (30초)

DAG(방향 비순환 그래프)에서 선후 관계가 있는 작업의 실행 순서를 결정합니다. 진입 차수(In-degree) 0인 노드부터 처리하는 Kahn 알고리즘(BFS)이나 DFS 후위 순회로 구현합니다.

### 상세 설명 (2분)

```
[위상 정렬 - Kahn 알고리즘]

그래프: 수강 신청 선수과목
  A -> C (A 수강 후 C 수강 가능)
  B -> C
  B -> D
  C -> E
  D -> E

진입 차수: A=0, B=0, C=2, D=1, E=2

1. 진입 차수 0인 노드: {A, B}
2. A 처리 -> C 진입 차수 1
   {B, C? 아직 1}
3. B 처리 -> C 진입 차수 0, D 진입 차수 0
   {C, D}
4. C 처리 -> E 진입 차수 1
5. D 처리 -> E 진입 차수 0
6. E 처리

결과: A -> B -> C -> D -> E (가능한 순서 중 하나)
```

```javascript
function topologicalSort(graph, inDegree) {
  const queue = [];
  const result = [];

  // 진입 차수 0인 노드 큐에 추가
  for (let node = 0; node < inDegree.length; node++) {
    if (inDegree[node] === 0) queue.push(node);
  }

  while (queue.length > 0) {
    const node = queue.shift();
    result.push(node);

    for (const neighbor of graph[node]) {
      inDegree[neighbor]--;
      if (inDegree[neighbor] === 0) queue.push(neighbor);
    }
  }

  // 사이클 있으면 모든 노드 처리 불가
  if (result.length !== inDegree.length) return null; // 사이클 감지
  return result;
}
```

---

## Q12. 허프만 코딩(Huffman Coding)이란?

### 핵심 답변 (30초)

빈도가 높은 문자에 짧은 코드, 낮은 문자에 긴 코드를 부여하는 가변 길이 압축 알고리즘입니다. 최소 힙으로 빈도가 낮은 노드부터 합쳐 최적 접두사 코드를 생성합니다.

```
[허프만 트리 생성]

문자 빈도: a=5, b=2, c=1, d=3

최소 힙에서 시작:
  1: [c:1, b:2, d:3, a:5]
  c+b=3: [d:3, (cb):3, a:5]
  d+(cb)=6: [a:5, (d(cb)):6]
  a+(d(cb))=11: [(a(d(cb))):11]

인코딩:
  a: 0  (1비트)
  d: 10 (2비트)
  c: 110 (3비트)
  b: 111 (3비트)
```

---

## Q13. KMP 문자열 탐색 알고리즘을 설명하세요.

### 핵심 답변 (30초)

문자열 매칭에서 불일치 발생 시 처음부터 비교하는 O(nm) 대신, 패턴의 접두사-접미사 정보(failure function)를 이용해 비교 위치를 최대한 앞으로 이동시켜 O(n+m)에 해결합니다.

### 상세 설명 (2분)

```
[KMP - Failure Function (실패 함수)]

패턴: "ABCABD"
failure = [0, 0, 0, 1, 2, 0]
  (각 위치에서 일치하는 접두사-접미사의 최대 길이)

텍스트: "ABCABABCABD"
패턴:   "ABCABD"

불일치 발생 시:
  기존: 한 칸 이동
  KMP: failure 함수로 점프 -> 불필요한 비교 skip!
```

---

## Q14. 비트 조작(Bit Manipulation) 기법들을 설명하세요.

### 핵심 답변 (30초)

비트 연산으로 상수 시간에 다양한 수학적 연산을 수행합니다. XOR의 자기 자신과 XOR이 0이 되는 성질, AND로 비트 확인, 비트 시프트로 2의 거듭제곱 계산이 자주 면접에 나옵니다.

### 상세 설명 (2분)

```javascript
// 자주 나오는 비트 트릭들

// 짝수/홀수 판별
const isEven = n => (n & 1) === 0;

// 2의 거듭제곱 확인
const isPowerOfTwo = n => n > 0 && (n & (n - 1)) === 0;
// 2^k는 이진수로 10...0, 2^k - 1은 01...1
// & 하면 항상 0

// i번째 비트 확인
const getBit = (n, i) => (n >> i) & 1;

// i번째 비트 설정 (1로)
const setBit = (n, i) => n | (1 << i);

// i번째 비트 클리어 (0으로)
const clearBit = (n, i) => n & ~(1 << i);

// XOR: 배열에서 하나만 홀수 번 등장하는 원소 찾기
function findSingle(nums) {
  return nums.reduce((xor, num) => xor ^ num, 0);
  // a ^ a = 0, a ^ 0 = a
  // [2,3,2,4,4] -> 2^3^2^4^4 = 3
}

// 비트 개수 세기 (Brian Kernighan)
function countBits(n) {
  let count = 0;
  while (n) {
    n = n & (n - 1); // 가장 낮은 비트 제거
    count++;
  }
  return count;
}
```

---

## Q15. 투 포인터와 슬라이딩 윈도우로 풀 수 있는 문제 유형은?

### 핵심 답변 (30초)

투 포인터: 정렬된 배열에서 합/차 조건의 쌍 찾기. 슬라이딩 윈도우: 연속 부분 배열/문자열에서 최적값 찾기. 둘 다 O(n²)을 O(n)으로 줄입니다.

### 상세 설명 (2분)

```
[문제 유형 분류]

투 포인터:
  - 정렬된 배열에서 합이 target인 쌍
  - 세 수의 합이 0인 경우 (3Sum)
  - 팰린드롬 검사
  - 두 배열 병합

슬라이딩 윈도우:
  - 크기 k인 부분 배열의 최대 합
  - 중복 없는 가장 긴 부분 문자열
  - 특정 문자를 포함하는 최소 윈도우

[선택 기준]
고정 크기 윈도우 -> 슬라이딩 윈도우 (fixed)
가변 크기 + 조건 -> 슬라이딩 윈도우 (variable)
정렬된 배열 + 쌍 탐색 -> 투 포인터
```

```javascript
// 최소 크기 부분 배열 합 >= target
function minSubArrayLen(target, nums) {
  let left = 0, sum = 0, minLen = Infinity;

  for (let right = 0; right < nums.length; right++) {
    sum += nums[right];

    while (sum >= target) {
      minLen = Math.min(minLen, right - left + 1);
      sum -= nums[left++];
    }
  }
  return minLen === Infinity ? 0 : minLen;
}
```

---

## 알고리즘 선택 가이드

```
문제 유형별 알고리즘 선택
+----------------------------+----------------------------------+
| 문제 유형                  | 알고리즘/자료구조               |
+----------------------------+----------------------------------+
| 정렬                       | 상황에 따라 (안정성, 범위 고려) |
| 탐색 (정렬된 배열)         | 이진 탐색                       |
| 최단 경로 (가중치 없음)    | BFS                             |
| 최단 경로 (양수 가중치)    | 다익스트라                      |
| 최단 경로 (음수 포함)      | 벨만-포드                       |
| MST                        | 크루스칼 또는 프림              |
| 연속 구간 최적              | 슬라이딩 윈도우                 |
| 정렬 배열에서 쌍 찾기       | 투 포인터                       |
| 최적화 문제 (중복 부분문제) | DP                              |
| 탐욕 선택으로 최적 가능     | 그리디                          |
| 모든 경우 탐색              | 백트래킹                        |
| 집합 관리 / 사이클 감지     | Union-Find                      |
| 선수 관계 순서              | 위상 정렬                       |
+----------------------------+----------------------------------+
```
