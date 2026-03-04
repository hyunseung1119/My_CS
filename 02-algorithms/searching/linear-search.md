# 선형 탐색 (Linear Search)

## 한 줄 정의

배열의 첫 원소부터 마지막 원소까지 **순서대로 하나씩** 비교하며 원하는 값을 찾는 가장 단순한 탐색 알고리즘이다.

---

## 핵심 개념 (Core Concepts)

### 동작 원리

```
배열에서 목표값(target)을 찾을 때까지 왼쪽에서 오른쪽으로 순차 탐색

[3, 7, 1, 9, 4, 6]   target = 9

Step 1: 3 == 9? → NO
Step 2: 7 == 9? → NO
Step 3: 1 == 9? → NO
Step 4: 9 == 9? → YES! → 인덱스 3 반환

최선: 첫 번째 원소가 target → O(1)
최악: 마지막 원소 또는 없음 → O(n)
```

### 정렬 불필요

```
이진 탐색:  [정렬된 배열]만 사용 가능
선형 탐색:  [정렬/비정렬 모두] 사용 가능

비정렬 배열에서 탐색해야 한다면 선형 탐색이 유일한 선택
단, 같은 배열에 탐색을 n번 이상 반복한다면:
  정렬(O(n log n)) 후 이진 탐색(O(log n) × n회) = O(n log n) 총합
  선형 탐색 n회 = O(n²) → 정렬 후 이진 탐색이 더 효율적
```

---

## 시간/공간 복잡도 (Complexity)

```
┌──────────┬──────────────┬──────────────┬──────────────┬──────────┐
│          │     최선     │     평균     │     최악     │  공간    │
├──────────┼──────────────┼──────────────┼──────────────┼──────────┤
│ 선형탐색 │    O(1)      │    O(n)      │    O(n)      │   O(1)   │
└──────────┴──────────────┴──────────────┴──────────────┴──────────┘

최선 O(1): target이 첫 번째 원소
평균 O(n): target이 중간 어딘가 → 평균 n/2 비교
최악 O(n): target이 마지막이거나 없음 → n번 비교
```

---

## 동작 과정 Step-by-Step

### 예시: [3, 7, 1, 9, 4, 6], target = 4

```
초기: [3, 7, 1, 9, 4, 6]
       ^
       i=0

Step 1:
  i=0: arr[0]=3 == target=4?  NO
  [3, 7, 1, 9, 4, 6]
   X

Step 2:
  i=1: arr[1]=7 == target=4?  NO
  [3, 7, 1, 9, 4, 6]
      X

Step 3:
  i=2: arr[2]=1 == target=4?  NO
  [3, 7, 1, 9, 4, 6]
         X

Step 4:
  i=3: arr[3]=9 == target=4?  NO
  [3, 7, 1, 9, 4, 6]
            X

Step 5:
  i=4: arr[4]=4 == target=4?  YES!
  [3, 7, 1, 9, 4, 6]
               O
  → 인덱스 4 반환

총 5번 비교
```

### target이 없는 경우: target = 5

```
[3, 7, 1, 9, 4, 6]
 X  X  X  X  X  X   ← 모든 원소 비교 후 종료

→ -1 또는 None 반환 (총 6번 비교)
```

---

## 구현 예시 (Python)

```python
def linear_search(arr: list, target) -> int:
    """
    선형 탐색 (Linear Search)
    - 시간복잡도: O(n)
    - 공간복잡도: O(1)
    - 정렬 불필요

    Returns:
        target이 있는 인덱스, 없으면 -1
    """
    for i, val in enumerate(arr):
        if val == target:
            return i
    return -1


def linear_search_all(arr: list, target) -> list:
    """
    target의 모든 위치 반환 (중복 원소 처리)
    """
    return [i for i, val in enumerate(arr) if val == target]


def linear_search_2d(matrix: list, target) -> tuple:
    """
    2차원 배열에서 선형 탐색
    """
    for i, row in enumerate(matrix):
        for j, val in enumerate(row):
            if val == target:
                return (i, j)
    return (-1, -1)


# === 사용 예시 ===
if __name__ == "__main__":
    arr = [3, 7, 1, 9, 4, 6]

    print(linear_search(arr, 4))      # 4 (인덱스)
    print(linear_search(arr, 5))      # -1 (없음)

    # 중복 원소
    arr2 = [3, 1, 4, 1, 5, 9, 2, 6, 1]
    print(linear_search_all(arr2, 1)) # [1, 3, 8]

    # Python 내장 사용
    print(arr.index(4) if 4 in arr else -1)  # 4
```

---

## 선형 탐색 최적화 기법

### 1. 감시자(Sentinel) 선형 탐색

```python
def sentinel_linear_search(arr: list, target) -> int:
    """
    감시자(Sentinel) 최적화:
    배열 끝에 target을 추가 → 루프 내 범위 검사(i < n) 제거
    비교 횟수를 절반으로 줄임 (실제 속도 향상은 작음)
    """
    result = arr[:]
    n = len(result)
    result.append(target)   # 감시자 추가 → 반드시 찾음 보장

    i = 0
    while result[i] != target:   # 범위 검사 없이 target만 비교
        i += 1

    result.pop()   # 감시자 제거
    return i if i < n else -1
```

---

## 면접 포인트 (Interview Points)

### Q1. 언제 선형 탐색을 선택해야 하나?
```
1. 배열이 정렬되어 있지 않고, 정렬 비용이 탐색 횟수보다 클 때
2. 배열의 크기가 매우 작을 때 (n < 10 정도)
3. 한 번만 탐색하면 될 때 (정렬 오버헤드 없이 바로 탐색)
4. 연결 리스트에서의 탐색 (이진 탐색 불가)
```

### Q2. 선형 탐색 vs 이진 탐색 성능 비교
```
선형 탐색: O(n)      정렬 불필요
이진 탐색: O(log n)  정렬 필수

n=1000: 선형 최악 1000번 vs 이진 최악 10번 (log2(1000) ≈ 10)
n=100만: 선형 최악 100만 vs 이진 최악 20번

단, 이진 탐색을 쓰려면 정렬 비용 O(n log n) 선행 필요
탐색 1회만 한다면: 선형 O(n) vs 정렬+이진 O(n log n) → 선형 승!
탐색 k회 한다면: 선형 O(kn) vs 정렬+이진 O(n log n + k log n) → k가 크면 이진 승!
```

---

## TODO(human)

```
// TODO(human): 아래를 직접 구현해보세요

1. 선형 탐색으로 배열의 최솟값과 최댓값 동시에 찾기 (단일 순회)
   힌트: min_val, max_val 변수를 함께 추적

2. 2차원 배열에서 선형 탐색으로 행과 열 인덱스 반환
   입력: [[1,2,3],[4,5,6],[7,8,9]], target=5
   기대: (1, 1)

3. 선형 탐색 vs 이진 탐색 성능 비교 실험
   import time으로 n=100만 배열에서 탐색 시간 측정
```

---

> **더 깊이 공부할 개념**:
> 1. **이진 탐색(Binary Search)** — 정렬된 배열에서 O(log n) 탐색
> 2. **해시 탐색(Hash Search)** — 평균 O(1) 탐색, 해시맵 자료구조 활용
