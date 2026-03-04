# 분할정복 기초 (Divide and Conquer Fundamentals)

## 한 줄 정의

문제를 더 작은 동일한 유형의 부분 문제로 **분할(Divide)**하고, 각 부분을 **정복(Conquer)**한 뒤, 결과를 **결합(Combine)**하여 원래 문제를 해결하는 알고리즘 패러다임이다.

---

## 핵심 개념 (Core Concepts)

### 분할정복의 3단계

```
Divide  (분할): 문제를 동일한 유형의 더 작은 부분 문제로 나눔
Conquer (정복): 각 부분 문제를 재귀적으로 해결
                 (기저 조건: 충분히 작으면 직접 해결)
Combine (결합): 부분 문제의 해를 합쳐 원래 문제의 해를 구성

시각화:
           문제(n)
          /        \
      문제(n/2)   문제(n/2)     ← 분할
       /    \      /    \
  문제(n/4) ...  문제(n/4) ...  ← 재귀
   ...                ...
  기저조건            기저조건   ← 정복 (직접 해결)
     \                 /
      결합 결합 결합 결합        ← 결합
```

### DP vs 분할정복 차이

```
분할정복:         부분 문제가 독립적 (겹치지 않음)
                   예) 병합 정렬: 왼쪽/오른쪽 완전히 독립
                   → 메모이제이션 필요 없음

DP:               부분 문제가 중복됨 (겹침)
                   예) 피보나치: F(3)이 여러 경로에서 반복 계산
                   → 메모이제이션/타뷸레이션 필요

핵심 질문: "같은 부분 문제가 여러 번 계산되는가?"
  예 → DP
  아니오 → 분할정복
```

### 마스터 정리 (Master Theorem)

```
분할정복 점화식: T(n) = a × T(n/b) + f(n)

  a: 부분 문제 수
  b: 분할 비율 (n이 n/b로 줄어듦)
  f(n): 분할과 결합에 드는 비용

경우:
  f(n) = O(n^(log_b(a) - ε)):  T(n) = O(n^log_b(a))
  f(n) = Θ(n^log_b(a)):        T(n) = O(n^log_b(a) × log n)
  f(n) = Ω(n^(log_b(a) + ε)): T(n) = O(f(n))

주요 예시:
  병합 정렬: T(n) = 2T(n/2) + O(n)
    → a=2, b=2, f(n)=O(n), n^log_2(2)=n
    → 두 번째 경우: T(n) = O(n log n)

  이진 탐색: T(n) = T(n/2) + O(1)
    → a=1, b=2, f(n)=O(1), n^log_2(1)=1
    → 두 번째 경우: T(n) = O(log n)

  카라츠바 곱셈: T(n) = 3T(n/2) + O(n)
    → a=3, b=2, n^log_2(3) ≈ n^1.585 > n=f(n)
    → 첫 번째 경우: T(n) = O(n^1.585)  [O(n²)보다 빠름!]
```

---

## 시간/공간 복잡도 (Complexity)

```
재귀 트리로 분석:

병합 정렬 T(n) = 2T(n/2) + O(n):

레벨 0:    n              → O(n) 결합 비용
레벨 1:  n/2, n/2         → 2 × O(n/2) = O(n)
레벨 2: n/4,n/4,n/4,n/4   → 4 × O(n/4) = O(n)
...
레벨 log n: [1]...[1]      → n × O(1) = O(n)

레벨 수: log n
각 레벨 비용: O(n)
총합: O(n log n)

재귀 스택 공간: O(log n) — 재귀 깊이
```

---

## 주요 알고리즘과의 관계

### 병합 정렬 (Merge Sort)

```
Divide:  배열을 반으로 나누기  → O(1)
Conquer: 각 반을 재귀 정렬     → 2T(n/2)
Combine: 두 정렬 배열 병합     → O(n)

재귀 구조:
  merge_sort(arr):
    if len(arr) <= 1: return arr        ← 기저 조건
    mid = len(arr) // 2
    left  = merge_sort(arr[:mid])       ← 분할 + 정복
    right = merge_sort(arr[mid:])       ← 분할 + 정복
    return merge(left, right)           ← 결합

분할정복 핵심: merge(left, right)가 O(n) → 전체 O(n log n)
```

### 퀵 정렬 (Quick Sort)

```
Divide:  피벗 기준으로 분할   → O(n) — 결합 비용 없음!
Conquer: 각 부분 재귀 정렬    → T(k) + T(n-k-1)
Combine: 아무것도 안 해도 됨  → O(1)

병합 정렬과 반대:
  병합 정렬: Divide O(1), Combine O(n)
  퀵 정렬:  Divide O(n), Combine O(1)

최선(균등 분할): T(n) = 2T(n/2) + O(n) → O(n log n)
최악(치우친 분할): T(n) = T(n-1) + O(n) → O(n²)
```

### 이진 탐색 (Binary Search)

```
Divide:  중간 원소와 비교하여 절반 선택  → O(1)
Conquer: 선택된 절반 재귀 탐색           → T(n/2)
Combine: 없음 (결과 바로 반환)            → O(1)

T(n) = T(n/2) + O(1) = O(log n)

재귀 구조:
  binary_search(arr, lo, hi, target):
    if lo > hi: return -1                    ← 기저 조건
    mid = (lo + hi) // 2
    if arr[mid] == target: return mid        ← 기저 조건
    elif arr[mid] < target:
      return binary_search(arr, mid+1, hi, target)   ← 분할
    else:
      return binary_search(arr, lo, mid-1, target)   ← 분할
```

---

## 동작 과정 Step-by-Step

### 예제: 최대 부분 배열 합 (Maximum Subarray Sum)

```
문제: 배열에서 연속된 부분 배열의 최대 합 (카데인 알고리즘의 분할정복 버전)

배열: [-2, 1, -3, 4, -1, 2, 1, -5, 4]

분할정복 접근:
  1. 배열을 반으로 나눔
  2. 최대 부분배열이:
     a) 왼쪽 절반에만 있거나
     b) 오른쪽 절반에만 있거나
     c) 중간에 걸쳐 있거나

  → 세 경우 중 최댓값 선택

=== 분할 과정 ===

[-2, 1, -3, 4, -1, 2, 1, -5, 4]   (mid=4, 값=-1)
         /                    \
[-2, 1, -3, 4]              [-1, 2, 1, -5, 4]
      /     \                  /          \
[-2, 1]  [-3, 4]           [-1, 2]     [1, -5, 4]
  / \      / \              / \          /     \
[-2][1] [-3][4]          [-1][2]       [1]   [-5, 4]
                                              / \
                                           [-5] [4]

=== 기저 조건 (원소 1개): 자신이 최대 ===

=== 결합 (중간 걸친 경우 계산) ===

[-2, 1]:  왼: max(-2)=-2, 오: max(1)=1, 중간: (-2)+(1)=-1
          → max(-2, 1, -1) = 1

[-3, 4]:  왼: max(-3)=-3, 오: max(4)=4, 중간: (-3)+(4)=1
          → max(-3, 4, 1) = 4

[-2, 1, -3, 4]: 왼=1, 오=4, 중간 걸친: (1+(-3+4)) = 2
          → max(1, 4, 2) = 4

... (계속)

최종 답: 6  ([4, -1, 2, 1])
```

---

## 구현 예시 (Python)

```python
def max_subarray_dc(arr: list) -> int:
    """
    최대 부분 배열 합 — 분할정복 버전
    - 시간복잡도: T(n) = 2T(n/2) + O(n) = O(n log n)
    (카데인 알고리즘: O(n) 더 효율적이나 분할정복 연습용)
    """
    def helper(lo: int, hi: int) -> int:
        # 기저 조건: 원소 1개
        if lo == hi:
            return arr[lo]

        mid = (lo + hi) // 2

        # 왼쪽, 오른쪽 최대 부분 배열
        left_max = helper(lo, mid)
        right_max = helper(mid + 1, hi)

        # 중간 걸치는 경우: 왼쪽 끝에서부터 mid까지
        left_border = arr[mid]
        curr = arr[mid]
        for i in range(mid - 1, lo - 1, -1):
            curr += arr[i]
            left_border = max(left_border, curr)

        right_border = arr[mid + 1]
        curr = arr[mid + 1]
        for i in range(mid + 2, hi + 1):
            curr += arr[i]
            right_border = max(right_border, curr)

        cross_max = left_border + right_border

        return max(left_max, right_max, cross_max)

    return helper(0, len(arr) - 1)


def merge_sort_dc(arr: list) -> list:
    """병합 정렬 — 분할정복 패턴 명시적으로 표현"""
    # 기저 조건
    if len(arr) <= 1:
        return arr[:]

    # 분할 (Divide)
    mid = len(arr) // 2
    left_half = arr[:mid]
    right_half = arr[mid:]

    # 정복 (Conquer)
    sorted_left = merge_sort_dc(left_half)
    sorted_right = merge_sort_dc(right_half)

    # 결합 (Combine)
    return _merge(sorted_left, sorted_right)


def _merge(left: list, right: list) -> list:
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i]); i += 1
        else:
            result.append(right[j]); j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result


def binary_search_dc(arr: list, target: int, lo: int = 0, hi: int = None) -> int:
    """이진 탐색 — 분할정복 패턴으로 표현"""
    if hi is None:
        hi = len(arr) - 1

    # 기저 조건
    if lo > hi:
        return -1

    mid = (lo + hi) // 2

    # 기저 조건
    if arr[mid] == target:
        return mid

    # 분할 + 정복 (결합 없음)
    if arr[mid] < target:
        return binary_search_dc(arr, target, mid + 1, hi)
    else:
        return binary_search_dc(arr, target, lo, mid - 1)


# 역순 쌍 개수 세기 (분할정복 응용)
def count_inversions(arr: list) -> tuple:
    """
    역순 쌍(Inversion) 개수: arr[i] > arr[j]인 (i,j) 쌍의 수 (i<j)
    병합 정렬을 활용하여 O(n log n)에 계산
    """
    if len(arr) <= 1:
        return arr[:], 0

    mid = len(arr) // 2
    left, left_inv = count_inversions(arr[:mid])
    right, right_inv = count_inversions(arr[mid:])

    merged, split_inv = _merge_count(left, right)
    return merged, left_inv + right_inv + split_inv


def _merge_count(left: list, right: list) -> tuple:
    merged = []
    inversions = 0
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            merged.append(left[i]); i += 1
        else:
            # left의 남은 원소들이 right[j]보다 모두 큼 → 역순 쌍!
            inversions += len(left) - i
            merged.append(right[j]); j += 1
    merged.extend(left[i:])
    merged.extend(right[j:])
    return merged, inversions


# === 사용 예시 ===
if __name__ == "__main__":
    arr = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
    print(max_subarray_dc(arr))      # 6

    arr2 = [5, 3, 8, 1, 2]
    print(merge_sort_dc(arr2))       # [1, 2, 3, 5, 8]

    arr3 = [1, 3, 5, 7, 9]
    print(binary_search_dc(arr3, 7)) # 3

    arr4 = [2, 4, 1, 3, 5]
    _, inv = count_inversions(arr4)
    print(inv)    # 3  (2>1, 4>1, 4>3)
```

---

## 분할정복 응용 알고리즘

```
알고리즘                     점화식                  시간복잡도
────────────────────────────────────────────────────────────────────
이진 탐색                   T(n) = T(n/2) + O(1)   O(log n)
병합 정렬                   T(n) = 2T(n/2) + O(n)  O(n log n)
퀵 정렬 (평균)              T(n) = 2T(n/2) + O(n)  O(n log n)
큰 수 곱셈 (카라츠바)       T(n) = 3T(n/2) + O(n)  O(n^1.585)
행렬 곱셈 (스트라센)        T(n) = 7T(n/2) + O(n²) O(n^2.807)
최근접 점쌍                 T(n) = 2T(n/2) + O(n)  O(n log n)
FFT (고속 푸리에 변환)      T(n) = 2T(n/2) + O(n)  O(n log n)
```

---

## 면접 포인트 (Interview Points)

### Q1. 분할정복이 항상 효율적인가?
```
아니오. 부분 문제가 너무 많이 겹치면(중복) 지수 시간:
  예) 단순 재귀 피보나치: T(n) = 2T(n-1) + O(1) → O(2^n)
  → DP(메모이제이션)로 O(n) 개선

효율적인 경우: 부분 문제가 독립적, 분할 비율이 균등
비효율적인 경우: 부분 문제 중복 (→ DP), 분할이 불균등 (→ 최악 O(n²))
```

### Q2. 마스터 정리를 적용할 수 없는 경우?
```
적용 불가:
  1. T(n) = T(n-1) + O(n) — 감소 단계가 상수가 아님 (n → n-1)
     예) 단순 삽입 정렬 재귀 → O(n²)
  2. a < 1 (부분 문제 수가 1보다 작음)
  3. f(n)이 다항식이 아닌 경우 (예: f(n) = n log n)

직접 재귀 트리 분석 사용
```

### Q3. 이진 탐색이 분할정복인 이유?
```
Divide:  중간값 비교로 탐색 범위를 절반으로 나눔
Conquer: 해당 절반에서 재귀 탐색 (다른 절반은 버림)
Combine: 없음 (결과 바로 반환)

"Combine이 없어도 분할정복?" → 예. 결합 단계 생략 가능
이진 탐색은 한 쪽 절반만 탐색 → 단방향 분할정복
```

---

## TODO(human)

```
// TODO(human): 아래를 직접 구현해보세요

1. 카라츠바 곱셈 (Karatsuba Multiplication)
   두 n자리 수의 곱셈을 O(n²) 대신 O(n^1.585)로
   힌트:
     x = x1 * 10^(n/2) + x0
     y = y1 * 10^(n/2) + y0
     x*y = z2*10^n + (z1)*10^(n/2) + z0
     z0 = x0*y0, z2 = x1*y1
     z1 = (x1+x0)*(y1+y0) - z2 - z0  ← 핵심: 3번의 곱셈만!

2. 최근접 점쌍 (Closest Pair of Points) 알고리즘
   n개 점에서 가장 가까운 두 점 쌍을 O(n log n)으로 찾기
   힌트:
     분할: x좌표 중앙으로 두 그룹으로 나눔
     정복: 각 그룹에서 최근접 쌍 찾기
     결합: 경계에 걸친 경우 처리 (좁은 strip 내에서 탐색)

3. 아래 재귀 점화식의 시간복잡도를 마스터 정리로 구하세요
   T(n) = 4T(n/2) + O(n)
   T(n) = 2T(n/2) + O(n²)
   T(n) = T(n/3) + O(1)
```

---

> **더 깊이 공부할 개념**:
> 1. **스트라센 알고리즘(Strassen)** — 행렬 곱셈을 O(n^2.807)로 줄인 분할정복
> 2. **FFT(Fast Fourier Transform)** — 다항식 곱셈을 O(n log n)으로, 신호처리의 핵심
