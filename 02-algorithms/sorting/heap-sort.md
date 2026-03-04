# 힙 정렬 (Heap Sort)

## 한 줄 정의

**최대 힙(Max Heap)**을 구성한 뒤 루트(최댓값)를 하나씩 꺼내어 배열 끝에 배치하는 방식으로 정렬하는, O(n log n) 성능의 제자리 정렬 알고리즘이다.

---

## 핵심 개념 (Core Concepts)

### 힙(Heap) 자료구조 복습

```
최대 힙(Max Heap): 부모 노드 >= 자식 노드 (항상)
루트: 전체 최댓값

배열 인덱스 ↔ 트리 노드 관계:
  부모 인덱스:     (i - 1) // 2
  왼쪽 자식 인덱스: 2 * i + 1
  오른쪽 자식 인덱스: 2 * i + 2

배열: [10, 7, 8, 5, 4, 3]

       10        ← 인덱스 0 (루트)
      /   \
     7     8     ← 인덱스 1, 2
    / \   /
   5   4 3       ← 인덱스 3, 4, 5

조건: 10≥7 ✓, 10≥8 ✓, 7≥5 ✓, 7≥4 ✓, 8≥3 ✓ → 최대 힙 성립
```

### Heapify (힙화) 핵심 연산

```
Heapify: 특정 노드가 힙 속성을 만족하도록 아래로 내려보내는 연산

예) 루트가 1인 경우 (1은 자식보다 작음):
       1
      / \
     7   8    ← 1의 자식 중 최댓값은 8 (인덱스 2)
    / \
   5   4

1 < 8 → 1과 8 교환:
       8
      / \
     7   1    ← 1이 내려감
    / \
   5   4

1 < (자식 없음) → 종료

결과 힙:
       8
      / \
     7   1
    / \
   5   4    ← 힙 속성 복원
```

---

## 시간/공간 복잡도 (Complexity)

```
┌──────────┬──────────────┬──────────────┬──────────────┬──────────┐
│          │     최선     │     평균     │     최악     │  공간    │
├──────────┼──────────────┼──────────────┼──────────────┼──────────┤
│ 힙 정렬  │  O(n log n)  │  O(n log n)  │  O(n log n)  │   O(1)   │
└──────────┴──────────────┴──────────────┴──────────────┴──────────┘

Build Heap 단계: O(n)   [선형 시간 힙 구성 — 직관과 반대!]
정렬 단계:       O(n log n)  [n번 루트 추출, 각 heapify O(log n)]

왜 Build Heap이 O(n)인가?
  말단 노드: heapify 불필요 → 0 비교
  한 단계 위: heapify 1레벨
  두 단계 위: heapify 2레벨
  루트:       heapify log n 레벨

  합산: Σ(각 레벨 노드수 × heapify 깊이) = O(n)
  (수학적 증명: 급수의 합 ≤ 2n)

불안정(Unstable): heapify 과정에서 같은 값 원소의 순서가 바뀔 수 있음
```

---

## 동작 과정 Step-by-Step

### 예시 배열: [5, 3, 8, 1, 2]

```
=== 1단계: 최대 힙 구성 (Build Max Heap) ===

초기 배열: [5, 3, 8, 1, 2]
트리:
       5
      / \
     3   8
    / \
   1   2

n=5, 마지막 내부 노드 인덱스 = (5//2) - 1 = 1

Heapify(인덱스 1, 값 3):
  자식: 인덱스 3(값 1), 인덱스 4(값 2)
  3 > max(1,2)=2 → 교환 불필요

Heapify(인덱스 0, 값 5):
  자식: 인덱스 1(값 3), 인덱스 2(값 8)
  5 < max(3,8)=8 → 5와 8 교환
  배열: [8, 3, 5, 1, 2]

  Heapify(인덱스 2, 값 5):
    자식 없음 → 종료

최대 힙 완성: [8, 3, 5, 1, 2]
       8
      / \
     3   5
    / \
   1   2

=== 2단계: 정렬 ===

--- 반복 1: 힙 크기 = 5 ---
루트(최댓값 8)와 마지막 원소(2) 교환:
  [2, 3, 5, 1, 8]  ← 8이 최종 위치에 확정
       2
      / \
     3   5
    / \
   1   (8 제외)

Heapify(인덱스 0, 힙 크기 4):
  2 < max(3,5)=5 → 2와 5 교환: [5, 3, 2, 1, 8]
  Heapify(인덱스 2, 값 2): 자식 없음 → 종료

현재 힙: [5, 3, 2, 1, | 8]
        5
       / \
      3   2
     /
    1

--- 반복 2: 힙 크기 = 4 ---
루트(5)와 마지막 원소(1) 교환:
  [1, 3, 2, 5, 8]  ← 5 확정

Heapify(인덱스 0, 힙 크기 3):
  1 < max(3,2)=3 → 1과 3 교환: [3, 1, 2, 5, 8]
  Heapify(인덱스 1, 값 1): 자식 없음 → 종료

현재 힙: [3, 1, 2, | 5, 8]

--- 반복 3: 힙 크기 = 3 ---
루트(3)와 마지막(2) 교환: [2, 1, 3, 5, 8]  ← 3 확정
Heapify(인덱스 0, 힙 크기 2):
  2 > 1 → 교환 불필요

현재 힙: [2, 1, | 3, 5, 8]

--- 반복 4: 힙 크기 = 2 ---
루트(2)와 마지막(1) 교환: [1, 2, 3, 5, 8]  ← 2 확정
Heapify: 힙 크기 1 → 종료

최종 결과: [1, 2, 3, 5, 8]  ✓
```

---

## 구현 예시 (Python)

```python
def heap_sort(arr: list) -> list:
    """
    힙 정렬 (Heap Sort)
    - 불안정 정렬 (Unstable)
    - 제자리 정렬 (In-place)
    - 시간복잡도: O(n log n) 최선/평균/최악 동일
    - 공간복잡도: O(1)
    """
    result = arr[:]   # 원본 불변 (Immutability)
    n = len(result)

    # 1단계: 최대 힙 구성 (Build Max Heap) — O(n)
    # 마지막 내부 노드부터 루트까지 heapify
    for i in range(n // 2 - 1, -1, -1):
        _heapify(result, n, i)

    # 2단계: 루트(최댓값)를 끝으로 이동 후 힙 재구성 — O(n log n)
    for i in range(n - 1, 0, -1):
        result[0], result[i] = result[i], result[0]  # 최댓값을 끝으로
        _heapify(result, i, 0)                         # 줄어든 힙 재구성

    return result


def _heapify(arr: list, heap_size: int, root: int) -> None:
    """
    특정 노드(root)를 루트로 하는 부분 트리를 최대 힙으로 만들기
    자식이 더 크면 교환 후 재귀적으로 내려감 — O(log n)
    """
    largest = root                        # 현재 노드를 최댓값으로 가정
    left  = 2 * root + 1
    right = 2 * root + 2

    # 왼쪽 자식이 더 큰지 확인
    if left < heap_size and arr[left] > arr[largest]:
        largest = left

    # 오른쪽 자식이 더 큰지 확인
    if right < heap_size and arr[right] > arr[largest]:
        largest = right

    # 현재 노드가 최댓값이 아니면 교환 후 재귀
    if largest != root:
        arr[root], arr[largest] = arr[largest], arr[root]
        _heapify(arr, heap_size, largest)


# === 사용 예시 ===
if __name__ == "__main__":
    arr = [5, 3, 8, 1, 2]
    sorted_arr = heap_sort(arr)
    print(f"원본: {arr}")           # [5, 3, 8, 1, 2] 변경 없음
    print(f"정렬: {sorted_arr}")    # [1, 2, 3, 5, 8]

    # Python heapq 사용 (최소 힙 기반)
    import heapq
    arr2 = [5, 3, 8, 1, 2]
    heapq.heapify(arr2)                     # 최소 힙 구성 O(n)
    result = [heapq.heappop(arr2) for _ in range(len(arr2))]
    print(result)                           # [1, 2, 3, 5, 8]
```

---

## 힙 정렬 vs 다른 O(n log n) 정렬 비교

```
                힙 정렬             병합 정렬           퀵 정렬
시간 최선:     O(n log n)         O(n log n)         O(n log n)
시간 평균:     O(n log n)         O(n log n)         O(n log n)
시간 최악:     O(n log n)         O(n log n)         O(n²)
공간:          O(1) ← 유일!       O(n)               O(log n)
안정성:        불안정              안정               불안정
캐시 효율:     낮음               중간               높음

힙 정렬의 강점:
  - 최악에도 O(n log n) 보장 + O(1) 공간 (두 조건 동시 만족하는 유일한 알고리즘)
힙 정렬의 약점:
  - 실제 속도는 퀵/병합 정렬보다 느림 (캐시 미스 많음)
  - 불안정 정렬
```

---

## 면접 포인트 (Interview Points)

### Q1. Build Heap이 왜 O(n log n)이 아닌 O(n)인가?
```
직관: n개 노드에 각 log n짜리 heapify → O(n log n) 아닌가?

실제: 말단 노드(leaf)는 heapify 0 레벨
     높이 h인 노드: heapify h 레벨
     높이 h의 노드 수: n/2^(h+1)

     합계 = Σ(h=0 to log n) [n/2^(h+1) × h]
          = n × Σ(h=0 to ∞) [h/2^(h+1)]
          = n × 1 = O(n)

     (수렴하는 급수의 합이 상수)
```

### Q2. 힙 정렬이 퀵 정렬보다 이론적으로 우수하지만 실제로 느린 이유?
```
캐시 지역성(Cache Locality) 차이:
  힙 정렬: 힙 구조상 트리 레벨을 오가며 접근 → 메모리 접근 패턴 불규칙
  퀵 정렬: 연속된 배열 구간을 순차 접근 → 캐시 히트율 높음

실제로 퀵 정렬이 힙 정렬보다 2~3배 빠른 경우 많음
```

### Q3. k번째로 큰 원소를 O(n)에 찾는 법?
```
Build Max Heap: O(n)
k번 루트 추출:  O(k log n)
총합: O(n + k log n)

k가 상수면: O(n) ← 힙의 강력한 응용!
예) 최댓값(k=1): Build Heap O(n) + 루트 추출 O(log n) = O(n)
```

### Q4. 힙 정렬이 사용되는 실제 사례는?
```
1. 우선순위 큐(Priority Queue) 구현
2. Introsort의 폴백: 퀵 정렬 재귀 깊이가 O(log n) 초과 시 힙 정렬로 전환
   → C++ STL std::sort가 이 방식 사용
3. Top-K 문제: 대용량 데이터에서 상위 K개 추출
```

---

## TODO(human)

```
// TODO(human): 아래를 직접 구현해보세요

1. 최소 힙(Min Heap) 기반 힙 정렬 구현 (내림차순 정렬)
   힌트: heapify에서 smallest를 추적

2. heapq 모듈을 이용해 Top-3 원소 추출
   입력: [5, 3, 8, 1, 2, 9, 4]
   기대: [9, 8, 5]

3. 아래 배열에서 Build Heap 과정을 손으로 추적하세요
   입력: [4, 10, 3, 5, 1]
   힌트: 마지막 내부 노드 인덱스 = (5//2)-1 = 1부터 시작
```

---

> **더 깊이 공부할 개념**:
> 1. **우선순위 큐(Priority Queue)** — 힙의 핵심 응용, Dijkstra 알고리즘에도 사용
> 2. **Introsort** — 힙 정렬을 폴백으로 사용하는 C++ STL 정렬의 구조
