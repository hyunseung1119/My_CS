# 퀵 정렬 (Quick Sort)

## 한 줄 정의

**피벗(Pivot)**을 선택하여 작은 원소는 왼쪽, 큰 원소는 오른쪽으로 분할하고, 각 부분을 재귀적으로 정렬하는 분할정복 기반의 제자리 정렬 알고리즘이다.

---

## 핵심 개념 (Core Concepts)

### 분할(Partition)이 핵심

```
퀵 정렬의 핵심 = 분할(Partition)

피벗(Pivot) 선택 후:
  피벗보다 작은 원소  → 피벗 왼쪽
  피벗보다 큰 원소   → 피벗 오른쪽
  피벗 자신          → 올바른 위치 확정!

[3, 6, 8, 10, 1, 2, 1]   pivot = 1 (마지막 원소)
         ↓ 분할
[1] | 1 | [3, 6, 8, 10, 2]
 <1   =1       >1

분할 후 피벗은 최종 위치 확정 → 재귀로 양쪽만 정렬
```

### 피벗 선택의 중요성

```
피벗 선택에 따라 성능이 O(n log n) ↔ O(n²) 사이를 오감

나쁜 피벗 선택 (항상 최솟값 또는 최댓값 선택):
  [1, 2, 3, 4, 5]  pivot = 1

  [1] | [2, 3, 4, 5]    → 분할이 1:4로 치우침
        [2] | [3, 4, 5] → 1:3
              [3] | [4, 5] → 1:2
              ...
  → 재귀 깊이: n → O(n²)

좋은 피벗 선택 (중앙값 근처 선택):
  [1, 2, 3, 4, 5]  pivot = 3

  [1, 2] | 3 | [4, 5]   → 균등 분할 2:2
  → 재귀 깊이: log n → O(n log n)

피벗 선택 전략:
  1. 항상 첫/마지막 원소  → 정렬된 배열에서 O(n²) 위험
  2. 랜덤 피벗           → 기대 O(n log n), 최악 확률 감소
  3. Median-of-Three     → 첫/중간/마지막 중 중앙값 선택
```

### 불안정 정렬 이유

```
분할 과정에서 같은 값 원소의 상대 순서가 바뀔 수 있음

예) [3a, 1, 3b, 2]  pivot = 2

분할 후: [1, 2, 3a, 3b] 또는 [1, 2, 3b, 3a]  ← 불확정
→ 불안정(Unstable)
```

---

## 시간/공간 복잡도 (Complexity)

```
┌──────────┬──────────────┬──────────────┬──────────────┬──────────┐
│          │     최선     │     평균     │     최악     │  공간    │
├──────────┼──────────────┼──────────────┼──────────────┼──────────┤
│ 퀵 정렬  │  O(n log n)  │  O(n log n)  │    O(n²)     │O(log n)  │
└──────────┴──────────────┴──────────────┴──────────────┴──────────┘

최선 O(n log n): 피벗이 항상 중앙값 → 균등 분할
평균 O(n log n): 랜덤 입력 기준
최악 O(n²):      이미 정렬된 배열 + 첫/마지막 원소를 피벗으로 선택 시
공간 O(log n):   재귀 호출 스택 (in-place이지만 스택은 사용)
                 최악 O(n): 치우친 분할 시 재귀 깊이 n
```

---

## 동작 과정 Step-by-Step

### 예시 배열: [5, 3, 8, 1, 2], 피벗 = 마지막 원소

```
초기: [5, 3, 8, 1, 2]   pivot = 2

=== 1단계: 분할 (Partition) ===

i = -1  (작은 원소 경계 포인터)
j = 0   (탐색 포인터)

pivot = 2

j=0: arr[0]=5 > pivot=2 → 교환 없음. i=-1
j=1: arr[1]=3 > pivot=2 → 교환 없음. i=-1
j=2: arr[2]=8 > pivot=2 → 교환 없음. i=-1
j=3: arr[3]=1 < pivot=2 → i++ → i=0, arr[0]↔arr[3]
  [1, 3, 8, 5, 2]   (5와 1 교환)
j=4: j가 pivot 위치 → 루프 종료

피벗을 i+1 위치로 이동: arr[i+1]↔arr[4]
  i+1=1, arr[1]=3, arr[4]=2
  [1, 2, 8, 5, 3]   ← pivot(2)이 인덱스 1에 확정!

분할 결과:
  Left:  [1]     (인덱스 0)    ← 2보다 작음
  Pivot: [2]     (인덱스 1)    ← 확정
  Right: [8, 5, 3] (인덱스 2~4) ← 2보다 큼

=== 2단계: 재귀 ===

Left [1]:    크기 1 → 이미 정렬됨

Right [8, 5, 3]:  pivot = 3
  j=0: 8 > 3 → 건너뜀
  j=1: 5 > 3 → 건너뜀
  피벗 3을 i+1=0 위치로: arr[0]↔arr[2]
  [3, 5, 8]  ← pivot(3)이 인덱스 0에 확정!
  Left []:   비어있음
  Right [5, 8]: pivot = 8
    j=0: 5 < 8 → i=0, arr[0]↔arr[0] (자기 자신)
    피벗 8 확정 → [5, 8]

최종: [1, 2, 3, 5, 8]  ✓
```

### 전체 재귀 트리

```
              [5, 3, 8, 1, 2]   pivot=2
                   /        \
              [1]            [8, 5, 3]   pivot=3
                              /        \
                             []        [5, 8]   pivot=8
                                        /     \
                                       [5]    []

결합 (피벗 위치 확정된 것들):
  2 → 인덱스 1
  3 → 인덱스 2
  8 → 인덱스 4

최종: [1, 2, 3, 5, 8]
```

---

## 구현 예시 (Python)

```python
def quick_sort(arr: list) -> list:
    """
    퀵 정렬 (Quick Sort) - 새 배열 반환 (불변성 유지)
    - 불안정 정렬 (Unstable)
    - 시간복잡도: O(n log n) 평균, O(n²) 최악
    - 공간복잡도: O(n) (새 배열 생성 방식)
    """
    if len(arr) <= 1:
        return arr[:]

    pivot = arr[len(arr) // 2]   # Median-of-Three 간소화: 중앙 선택
    left   = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right  = [x for x in arr if x > pivot]

    return quick_sort(left) + middle + quick_sort(right)


def quick_sort_inplace(arr: list, low: int = 0, high: int = None) -> None:
    """
    제자리(In-place) 퀵 정렬 - O(log n) 공간
    실무에서 사용하는 방식
    """
    if high is None:
        high = len(arr) - 1

    if low < high:
        pivot_idx = _partition(arr, low, high)
        quick_sort_inplace(arr, low, pivot_idx - 1)
        quick_sort_inplace(arr, pivot_idx + 1, high)


def _partition(arr: list, low: int, high: int) -> int:
    """
    Lomuto 분할 방식
    피벗을 오른쪽 끝으로 설정 후, 작은 원소를 왼쪽으로 모음
    피벗의 최종 위치(인덱스) 반환
    """
    # Median-of-Three 피벗 선택 (최악 케이스 방지)
    mid = (low + high) // 2
    if arr[low] > arr[mid]:
        arr[low], arr[mid] = arr[mid], arr[low]
    if arr[low] > arr[high]:
        arr[low], arr[high] = arr[high], arr[low]
    if arr[mid] > arr[high]:
        arr[mid], arr[high] = arr[high], arr[mid]
    # 이제 arr[mid]가 세 값의 중앙값
    arr[mid], arr[high] = arr[high], arr[mid]   # 피벗을 끝으로 이동

    pivot = arr[high]
    i = low - 1    # 작은 원소 경계

    for j in range(low, high):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]

    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    return i + 1


# === 사용 예시 ===
if __name__ == "__main__":
    arr = [5, 3, 8, 1, 2]

    # 방법 1: 새 배열 반환
    print(quick_sort(arr))       # [1, 2, 3, 5, 8]
    print(f"원본: {arr}")        # [5, 3, 8, 1, 2] 불변

    # 방법 2: 제자리 정렬
    arr2 = [5, 3, 8, 1, 2]
    quick_sort_inplace(arr2)
    print(arr2)                  # [1, 2, 3, 5, 8]
```

---

## 최악 케이스 시각화

```
이미 정렬된 배열 + 마지막 원소를 피벗으로:

[1, 2, 3, 4, 5]  pivot = 5
[1, 2, 3, 4] | 5 |       → 분할 4:0

[1, 2, 3, 4]     pivot = 4
[1, 2, 3] | 4 |           → 분할 3:0

[1, 2, 3]        pivot = 3
...

재귀 깊이 = n → 각 단계 n번 비교 → O(n²)

해결: Median-of-Three 또는 랜덤 피벗 → 균등 분할 유도
```

---

## 면접 포인트 (Interview Points)

### Q1. 퀵 정렬이 실제로 빠른 이유?
```
평균 O(n log n)이지만 상수 계수(Constant Factor)가 작음
→ 캐시 지역성(Cache Locality) 우수: in-place로 연속 메모리 접근
→ 분기 예측(Branch Prediction) 효율적
→ 실제 벤치마크에서 병합 정렬보다 빠른 경우 많음
```

### Q2. 퀵 정렬의 최악 케이스 O(n²)를 방지하는 방법?
```
1. 랜덤 피벗(Randomized Pivot): 랜덤으로 피벗 선택
   → 최악 케이스 확률을 극도로 낮춤

2. Median-of-Three: 첫/중간/마지막 원소 중 중앙값
   → 정렬된 배열 케이스 방지

3. Introsort: 퀵 정렬 + 재귀 깊이 제한
   → 일정 깊이 초과 시 힙 정렬로 전환 (C++ STL sort)
```

### Q3. 퀵 정렬 vs 병합 정렬: 언제 무엇을 쓰나?
```
퀵 정렬:  일반 배열, 메모리 제한 있음, 안정성 불필요
병합 정렬: 연결 리스트, 안정성 필요, 최악 성능 보장 필요
외부 정렬: 병합 정렬 (순차 접근)

Python/Java 내장: Tim Sort (병합 + 삽입 정렬 하이브리드)
C++ STL sort:     Introsort (퀵 + 힙 + 삽입 정렬 하이브리드)
```

### Q4. Lomuto vs Hoare 분할 방식 차이?
```
Lomuto: 구현 단순, 피벗이 끝에 위치, 교환 횟수 많음
Hoare:  구현 복잡, 피벗이 중앙부터, 교환 횟수 적음 (약 3배 빠름)

Hoare 분할 (원래 퀵 정렬 방식):
  left 포인터: 피벗보다 큰 원소 찾아 우→
  right 포인터: 피벗보다 작은 원소 찾아 ←좌
  교차 시까지 교환 반복
```

---

## TODO(human)

```
// TODO(human): 아래를 직접 구현해보세요

1. Hoare 분할 방식의 퀵 정렬 구현
   힌트:
   def hoare_partition(arr, low, high):
       pivot = arr[low]
       i = low - 1
       j = high + 1
       while True:
           i += 1
           while arr[i] < pivot: i += 1
           j -= 1
           while arr[j] > pivot: j -= 1
           if i >= j: return j
           arr[i], arr[j] = arr[j], arr[i]

2. 랜덤 피벗 퀵 정렬 구현
   힌트: import random; pivot_idx = random.randint(low, high)
   피벗을 랜덤하게 선택 후 high 위치로 이동

3. 아래 배열에서 Lomuto 분할의 i, j 포인터 이동을 손으로 추적하세요
   [3, 6, 8, 10, 1, 2, 1]   pivot = arr[-1] = 1
```

---

> **더 깊이 공부할 개념**:
> 1. **Introsort** — C++ STL `std::sort`가 사용하는 하이브리드 알고리즘
> 2. **Three-way Quicksort (Dutch National Flag)** — 중복 원소가 많을 때 O(n log n) 보장
