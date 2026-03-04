# 병합 정렬 (Merge Sort)

## 한 줄 정의

배열을 절반으로 **분할**하고, 각각 재귀적으로 정렬한 뒤, 두 정렬된 배열을 **병합(Merge)**하는 분할정복 기반의 정렬 알고리즘이다.

---

## 핵심 개념 (Core Concepts)

### 분할정복 구조

```
분할 (Divide)    → 반으로 나누기 (재귀)
정복 (Conquer)   → 각 부분 정렬 (재귀 기저 조건: 원소 1개)
결합 (Combine)   → 두 정렬된 배열을 하나로 병합

[8, 3, 5, 1, 9, 2]
        ↓ 분할
   [8, 3, 5]  [1, 9, 2]
        ↓           ↓
  [8, 3] [5]   [1, 9] [2]
    ↓             ↓
  [8][3]         [1][9]
    ↓             ↓
  [3, 8]         [1, 9]
    ↓             ↓
  [3, 5, 8]    [1, 2, 9]
        ↓           ↓
   [1, 2, 3, 5, 8, 9]   ← 병합
```

### 병합(Merge) 핵심 과정

```
두 정렬된 배열을 하나로 합치기:

Left:  [1, 3, 5]
Right: [2, 4, 6]
Result: []

단계:  L[0]=1 vs R[0]=2 → 1이 작음 → Result에 1 추가
       L[1]=3 vs R[0]=2 → 2가 작음 → Result에 2 추가
       L[1]=3 vs R[1]=4 → 3이 작음 → Result에 3 추가
       L[2]=5 vs R[1]=4 → 4가 작음 → Result에 4 추가
       L[2]=5 vs R[2]=6 → 5가 작음 → Result에 5 추가
       남은 R[2]=6      → Result에 6 추가

Result: [1, 2, 3, 4, 5, 6]  ✓

시간: O(n),  공간: O(n) ← 추가 배열 필요!
```

### 안정 정렬 이유

```
병합 시 같은 값이면 왼쪽 배열 원소를 먼저 선택
→ 원래 순서 유지 → 안정(Stable)

Left:  [3a, 5]    Right: [3b, 7]
비교: 3a vs 3b → 같을 때 Left 우선 → [3a, 3b, 5, 7]  ← 안정
```

---

## 시간/공간 복잡도 (Complexity)

```
┌──────────┬──────────────┬──────────────┬──────────────┬──────────┐
│          │     최선     │     평균     │     최악     │  공간    │
├──────────┼──────────────┼──────────────┼──────────────┼──────────┤
│ 병합정렬 │  O(n log n)  │  O(n log n)  │  O(n log n)  │   O(n)   │
└──────────┴──────────────┴──────────────┴──────────────┴──────────┘

왜 O(n log n)?
  분할 단계: log n 레벨 (n을 절반씩 나누면 log n번)
  병합 단계: 각 레벨에서 총 n번 비교

  레벨 0: [─────────── n ───────────]      → n번 비교
  레벨 1: [────n/2────] [────n/2────]      → n번 비교
  레벨 2: [n/4][n/4]   [n/4][n/4]         → n번 비교
  ...
  레벨 log n: [1][1][1]...[1]             → n번 비교

  총 합: n × log n = O(n log n)

공간 O(n): 병합 시 임시 배열 필요 (in-place 병합은 복잡도 증가)
```

---

## 동작 과정 Step-by-Step

### 예시 배열: [5, 3, 8, 1, 2]

```
=== 분할 단계 ===

Level 0:  [5, 3, 8, 1, 2]
               /         \
Level 1:  [5, 3]         [8, 1, 2]
           / \             /     \
Level 2: [5] [3]         [8]    [1, 2]
                                 / \
Level 3:                        [1] [2]

=== 정복(병합) 단계 ===

Level 3: [1]과 [2] 병합
  비교: 1 vs 2 → 1 먼저
  결과: [1, 2]

Level 2:
  [5]와 [3] 병합:
    비교: 5 vs 3 → 3 먼저
    나머지: 5
    결과: [3, 5]

  [8]과 [1, 2] 병합:
    비교: 8 vs 1 → 1 먼저
    비교: 8 vs 2 → 2 먼저
    나머지: 8
    결과: [1, 2, 8]

Level 1:
  [3, 5]와 [1, 2, 8] 병합:
    비교: 3 vs 1 → 1    → [1]
    비교: 3 vs 2 → 2    → [1, 2]
    비교: 3 vs 8 → 3    → [1, 2, 3]
    비교: 5 vs 8 → 5    → [1, 2, 3, 5]
    나머지: 8            → [1, 2, 3, 5, 8]

최종 결과: [1, 2, 3, 5, 8]  ✓
```

### 재귀 트리 시각화

```
         merge_sort([5, 3, 8, 1, 2])
         /                          \
   merge_sort([5, 3])          merge_sort([8, 1, 2])
   /              \             /                  \
ms([5])         ms([3])      ms([8])           ms([1, 2])
  |               |            |               /          \
 [5]             [3]          [8]           ms([1])      ms([2])
  \              /              \              |              |
   merge([5],[3])               [1]           [2]
      |                          \            /
     [3, 5]                    merge([1],[2])
       \                           |
        \                         [1, 2]
         \                       /
          merge([3,5], [8,1,2])
                   |
            [1, 2, 3, 5, 8]
```

---

## 구현 예시 (Python)

```python
def merge_sort(arr: list) -> list:
    """
    병합 정렬 (Merge Sort)
    - 안정 정렬 (Stable)
    - 추가 공간 O(n) 필요 (Not in-place)
    - 시간복잡도: O(n log n) 최선/평균/최악 동일
    """
    # 기저 조건: 원소가 1개 이하면 이미 정렬됨
    if len(arr) <= 1:
        return arr[:]

    mid = len(arr) // 2
    left = merge_sort(arr[:mid])    # 왼쪽 재귀 정렬
    right = merge_sort(arr[mid:])   # 오른쪽 재귀 정렬

    return _merge(left, right)


def _merge(left: list, right: list) -> list:
    """두 정렬된 배열을 하나로 병합 — O(n)"""
    result = []
    i = j = 0

    # 두 배열에서 더 작은 원소를 순서대로 선택
    while i < len(left) and j < len(right):
        # 같을 때 left 우선 → 안정성(Stability) 보장
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1

    # 남은 원소 추가
    result.extend(left[i:])
    result.extend(right[j:])
    return result


# === 사용 예시 ===
if __name__ == "__main__":
    arr = [5, 3, 8, 1, 2]
    sorted_arr = merge_sort(arr)
    print(f"원본: {arr}")           # [5, 3, 8, 1, 2] 변경 없음
    print(f"정렬: {sorted_arr}")    # [1, 2, 3, 5, 8]
```

### 반복문 버전 (Bottom-Up Merge Sort)

```python
def merge_sort_iterative(arr: list) -> list:
    """
    상향식(Bottom-Up) 병합 정렬: 재귀 없이 반복문으로 구현
    재귀 스택 오버헤드 없음
    """
    result = arr[:]
    n = len(result)
    size = 1     # 병합할 구간 크기 (1, 2, 4, 8, ...)

    while size < n:
        for start in range(0, n, size * 2):
            mid = min(start + size, n)
            end = min(start + size * 2, n)

            if mid < end:
                merged = _merge(result[start:mid], result[mid:end])
                result[start:end] = merged

        size *= 2   # 구간 크기를 2배로

    return result
```

---

## 병합 정렬 vs 퀵 정렬 비교

```
                병합 정렬               퀵 정렬
시간 (최선):   O(n log n)             O(n log n)
시간 (평균):   O(n log n)             O(n log n)
시간 (최악):   O(n log n)             O(n²)
공간:          O(n)                   O(log n)
안정성:        안정(Stable)            불안정(Unstable)
캐시 효율:     낮음(분산 접근)          높음(지역성 좋음)
외부 정렬:     유리 (HDD, 네트워크)     불리
실무 사용:     연결 리스트, 외부 정렬   일반 배열
```

---

## 면접 포인트 (Interview Points)

### Q1. 병합 정렬의 시간복잡도가 항상 O(n log n)인 이유?
```
분할은 항상 절반: log n 레벨 고정
각 레벨 병합은 정확히 n번 비교
→ 어떤 입력이든 n × log n = O(n log n)
(퀵 정렬과 달리 피벗 선택에 영향 없음)
```

### Q2. 병합 정렬이 연결 리스트에서 퀵 정렬보다 나은 이유?
```
연결 리스트: 인덱스 접근이 O(n) (배열처럼 O(1) 불가)
퀵 정렬: 임의 인덱스 접근 필요 (피벗 기준 분할) → 연결 리스트에 불리
병합 정렬: 순차 접근만으로 동작 → 연결 리스트에 자연스럽게 적용
→ 연결 리스트 정렬 시 병합 정렬 선호
```

### Q3. 병합 정렬의 공간복잡도를 O(1)로 줄일 수 있는가?
```
이론상 in-place 병합 정렬 가능하지만:
→ 구현이 매우 복잡
→ 상수 factor가 커져 실제로는 느림
→ 실무에서 거의 사용 안 함
```

### Q4. 외부 정렬(External Sort)에서 병합 정렬을 쓰는 이유?
```
외부 정렬: 데이터가 RAM에 다 안 들어갈 때 (HDD/SSD 사용)
병합 정렬: 순차 접근(Sequential Access) 패턴
→ 디스크 I/O는 순차 접근이 임의 접근보다 훨씬 빠름
→ 파일을 청크(Chunk)로 나눠 정렬 후 병합하는 방식 자연스러움
```

---

## TODO(human)

```
// TODO(human): 아래를 직접 구현해보세요

1. merge 함수를 직접 구현해보세요 (힌트 없이)
   입력: left=[1, 3, 5], right=[2, 4, 6]
   기대: [1, 2, 3, 4, 5, 6]

2. 병합 정렬로 연결 리스트(Linked List) 정렬 구현
   힌트: 중간 노드를 찾는 slow/fast 포인터 기법 사용

3. 아래 재귀 트리를 직접 그려보세요
   입력: [4, 2, 7, 1, 9, 3, 6]
   각 단계의 분할과 병합 결과를 기록하세요
```

---

> **더 깊이 공부할 개념**:
> 1. **외부 정렬(External Sort)** — 대용량 데이터를 디스크 I/O로 정렬하는 방법
> 2. **마스터 정리(Master Theorem)** — T(n) = 2T(n/2) + O(n) = O(n log n) 유도
