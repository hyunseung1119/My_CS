# 이진 탐색 (Binary Search)

## 한 줄 정의

**정렬된 배열**에서 탐색 범위를 절반씩 줄여가며 목표값을 찾는 O(log n) 탐색 알고리즘이다.

---

## 핵심 개념 (Core Concepts)

### 절반씩 줄이기

```
정렬된 배열에서 중간값(mid)과 target을 비교:
  target < mid: 오른쪽 절반 제거 → left 절반만 탐색
  target > mid: 왼쪽 절반 제거 → right 절반만 탐색
  target = mid: 찾음!

[1, 3, 5, 7, 9, 11, 13]   target = 7

        mid=7
  [1,3,5] < 7 < [9,11,13]

target = mid = 7 → 찾음! (인덱스 3)

n=128: log2(128) = 7번만에 찾음
n=10억: log2(10억) ≈ 30번만에 찾음  ← 강력!
```

### 핵심 불변식 (Invariant)

```
이진 탐색의 핵심: low, high, mid 포인터 관리

항상 유지: arr[low] <= target <= arr[high]  (target이 있다면)

예) [1, 3, 5, 7, 9],  target = 5
low=0, high=4, mid=2

arr[mid]=5 == target → 찾음!

예) [1, 3, 5, 7, 9],  target = 4
low=0, high=4, mid=2
arr[mid]=5 > 4 → high = mid-1 = 1

low=0, high=1, mid=0
arr[mid]=1 < 4 → low = mid+1 = 1

low=1, high=1, mid=1
arr[mid]=3 < 4 → low = mid+1 = 2

low=2 > high=1 → 탈출 → -1 반환 (없음)
```

### 오버플로 버그 주의

```
잘못된 mid 계산:
  mid = (low + high) // 2   ← low+high가 int 최대값 초과 시 오버플로!
  (Python은 arbitrary precision이라 상관없지만 C/Java에서 버그)

올바른 mid 계산:
  mid = low + (high - low) // 2   ← 안전한 계산

Python은 오버플로 없지만 습관적으로 안전한 방식 사용 권장
```

---

## 시간/공간 복잡도 (Complexity)

```
┌──────────┬──────────────┬──────────────┬──────────────┬────────────────┐
│          │     최선     │     평균     │     최악     │     공간       │
├──────────┼──────────────┼──────────────┼──────────────┼────────────────┤
│ 이진탐색 │    O(1)      │   O(log n)   │   O(log n)   │O(1) 반복       │
│          │              │              │              │O(log n) 재귀   │
└──────────┴──────────────┴──────────────┴──────────────┴────────────────┘

왜 O(log n)?
  매 단계: 탐색 범위 = 이전의 1/2
  n → n/2 → n/4 → ... → 1
  단계 수 = log2(n)

실제 예시:
  n=1,000,000 → log2(1,000,000) ≈ 20 단계
  n=1,000,000,000 → ≈ 30 단계

전제 조건: 반드시 정렬된 배열! (미정렬 시 동작 보장 없음)
```

---

## 동작 과정 Step-by-Step

### 예시: [1, 3, 5, 7, 9, 11, 13], target = 9

```
초기:
  arr = [1, 3, 5, 7, 9, 11, 13]
  인덱스:  0  1  2  3  4   5   6
  low=0, high=6

=== Step 1 ===
  mid = (0 + 6) // 2 = 3
  arr[3] = 7

  [1, 3, 5, 7, 9, 11, 13]
   L        M          H

  7 < target(9) → low = mid + 1 = 4

=== Step 2 ===
  low=4, high=6
  mid = (4 + 6) // 2 = 5
  arr[5] = 11

  [1, 3, 5, 7, 9, 11, 13]
              L   M   H

  11 > target(9) → high = mid - 1 = 4

=== Step 3 ===
  low=4, high=4
  mid = (4 + 4) // 2 = 4
  arr[4] = 9

  [1, 3, 5, 7, 9, 11, 13]
              L=M=H

  9 == target(9) → 인덱스 4 반환!

총 3번 비교 (n=7, log2(7) ≈ 2.8)
```

### target이 없는 경우: target = 6

```
arr = [1, 3, 5, 7, 9, 11, 13]

Step 1: low=0, high=6, mid=3, arr[3]=7
  7 > 6 → high=2

Step 2: low=0, high=2, mid=1, arr[1]=3
  3 < 6 → low=2

Step 3: low=2, high=2, mid=2, arr[2]=5
  5 < 6 → low=3

low(3) > high(2) → 탈출 → -1 반환

총 3번 비교로 "없음" 확인
```

---

## 구현 예시 (Python)

```python
def binary_search(arr: list, target) -> int:
    """
    이진 탐색 (Binary Search) — 반복문 버전
    - 시간복잡도: O(log n)
    - 공간복잡도: O(1)
    - 전제: arr은 오름차순 정렬됨

    Returns:
        target의 인덱스, 없으면 -1
    """
    low, high = 0, len(arr) - 1

    while low <= high:
        mid = low + (high - low) // 2   # 오버플로 방지

        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            low = mid + 1               # 오른쪽 절반 탐색
        else:
            high = mid - 1              # 왼쪽 절반 탐색

    return -1   # 없음


def binary_search_recursive(arr: list, target, low: int = 0, high: int = None) -> int:
    """
    이진 탐색 — 재귀 버전
    - 공간복잡도: O(log n) — 재귀 호출 스택
    """
    if high is None:
        high = len(arr) - 1

    # 기저 조건
    if low > high:
        return -1

    mid = low + (high - low) // 2

    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        return binary_search_recursive(arr, target, mid + 1, high)
    else:
        return binary_search_recursive(arr, target, low, mid - 1)


# === 사용 예시 ===
if __name__ == "__main__":
    arr = [1, 3, 5, 7, 9, 11, 13]

    print(binary_search(arr, 9))   # 4
    print(binary_search(arr, 6))   # -1

    # Python bisect 모듈 활용
    import bisect
    # bisect_left: target의 왼쪽 삽입 위치 반환
    idx = bisect.bisect_left(arr, 9)
    print(idx if idx < len(arr) and arr[idx] == 9 else -1)  # 4
```

### 응용 패턴들

```python
import bisect

def lower_bound(arr: list, target) -> int:
    """
    target 이상인 첫 번째 원소의 인덱스 (C++ lower_bound)
    예) [1, 3, 5, 5, 7], target=5 → 인덱스 2
    """
    low, high = 0, len(arr)
    while low < high:
        mid = (low + high) // 2
        if arr[mid] < target:
            low = mid + 1
        else:
            high = mid
    return low


def upper_bound(arr: list, target) -> int:
    """
    target 초과인 첫 번째 원소의 인덱스 (C++ upper_bound)
    예) [1, 3, 5, 5, 7], target=5 → 인덱스 4
    """
    low, high = 0, len(arr)
    while low < high:
        mid = (low + high) // 2
        if arr[mid] <= target:
            low = mid + 1
        else:
            high = mid
    return low


def count_occurrences(arr: list, target) -> int:
    """정렬된 배열에서 target의 출현 횟수 — O(log n)"""
    return upper_bound(arr, target) - lower_bound(arr, target)


def binary_search_on_answer(lo: int, hi: int, condition) -> int:
    """
    정답에 대한 이진 탐색 (Parametric Search)
    단조성(monotone) 조건이 있을 때 정답 범위를 이진 탐색

    예) 최솟값을 최대화, 최댓값을 최소화 문제
    condition(x): x가 조건을 만족하면 True
    """
    result = lo
    while lo <= hi:
        mid = (lo + hi) // 2
        if condition(mid):
            result = mid
            lo = mid + 1    # 더 큰 값도 가능한지 탐색
        else:
            hi = mid - 1
    return result


# 예시: 배열에서 특정 값 이상인 원소 개수
arr = [1, 3, 5, 5, 7, 9]
print(count_occurrences(arr, 5))  # 2

# 예시: lower/upper bound
print(lower_bound(arr, 5))   # 2
print(upper_bound(arr, 5))   # 4
```

---

## 이진 탐색 응용 (Binary Search on Answer)

```
"정답에 대한 이진 탐색" — 매우 강력한 패턴

문제: 1~10억 사이에서 어떤 조건을 만족하는 최솟값 찾기
      → 1~10억을 선형으로 탐색하면 O(10억)
      → 이진 탐색으로 탐색하면 O(log 10억) ≈ O(30)

조건: 단조성(Monotonicity) 필요
  "x가 조건을 만족하면 x+1도 만족" (또는 반대)

예) 적어도 k개의 로프를 얻기 위한 최대 절단 길이?
    길이 L로 절단 가능한 개수: n/L
    L이 클수록 개수 줄어듦 (단조 감소)
    → 이진 탐색으로 최대 L 찾기 가능

실전 문제 유형:
  - 나무 자르기 (BOJ 2805)
  - 공유기 설치 (BOJ 1689)
  - 랜선 자르기 (BOJ 1654)
```

---

## 면접 포인트 (Interview Points)

### Q1. 이진 탐색의 전제 조건은?
```
반드시 정렬된 배열(Sorted Array)이어야 함
정렬 안 된 배열에 적용 시: 잘못된 결과 반환
→ 탐색 전 정렬 여부 확인 필수
```

### Q2. 무한 루프 없이 이진 탐색을 작성하는 법?
```
핵심 규칙:
  1. low <= high 조건 사용 (low < high 아님)
  2. low = mid + 1  (mid 포함하지 않음)
  3. high = mid - 1 (mid 포함하지 않음)
  4. mid = low + (high - low) // 2

이를 지키면 반드시 수렴 (low > high로 종료)
```

### Q3. Python에서 이진 탐색을 간단히 구현하는 법?
```python
import bisect

arr = [1, 3, 5, 7, 9]
# 존재 여부 확인
idx = bisect.bisect_left(arr, 5)
exists = idx < len(arr) and arr[idx] == 5   # True

# bisect_left:  삽입 위치 (동일 값은 왼쪽)
# bisect_right: 삽입 위치 (동일 값은 오른쪽)
# insort:       정렬 유지하며 삽입
```

### Q4. 이진 탐색이 연결 리스트에서 효율적이지 않은 이유?
```
이진 탐색: mid 인덱스 원소에 O(1) 접근 필요
배열:       arr[mid] → O(1) 접근 ✓
연결 리스트: n번째 노드까지 O(n) 순차 접근 → 이진 탐색 적용 시 O(n log n)
→ 연결 리스트에서는 선형 탐색이 더 효율적 (O(n))
```

---

## TODO(human)

```
// TODO(human): 아래를 직접 구현해보세요

1. 회전된 정렬 배열에서 이진 탐색 구현
   예) [4, 5, 6, 7, 0, 1, 2]에서 0 찾기
   힌트: mid 기준으로 정렬된 절반을 판별하여 탐색 범위 결정

2. 실수(float) 배열에서 이진 탐색
   예) [1.1, 2.2, 3.3, 4.4, 5.5], target=3.3
   힌트: 실수 비교 시 eps(엡실론) 고려

3. "정답에 대한 이진 탐색" 구현:
   n개의 로프 중에서 k개 이상을 얻을 수 있는 최대 절단 길이
   입력: ropes=[802, 743, 457, 539], k=2
   힌트: condition(L) = sum(r//L for r in ropes) >= k
```

---

> **더 깊이 공부할 개념**:
> 1. **Parametric Search (매개변수 탐색)** — 이진 탐색의 강력한 응용 패턴
> 2. **Exponential Search** — 정렬된 무한 배열에서 탐색 범위를 점진적으로 찾는 기법
