# 계수 정렬 (Counting Sort)

## 한 줄 정의

각 원소의 **출현 횟수(Count)**를 배열에 기록한 뒤, 누적 합으로 위치를 결정하는 **비교 기반이 아닌(Non-comparison)** 정렬 알고리즘으로, 정수 범위가 제한된 경우 O(n+k) 성능을 낸다.

---

## 핵심 개념 (Core Concepts)

### 비교 기반 vs 비비교 기반

```
비교 기반 정렬 (Comparison-based):
  원소를 서로 비교 (>, <, ==)하여 순서 결정
  이론적 하한선: O(n log n) → 이보다 빠를 수 없음!

비비교 기반 정렬 (Non-comparison):
  원소의 값 자체를 인덱스로 활용
  O(n log n) 하한선을 우회 → O(n) 가능
  단, 적용 조건 제한:
    - 정수여야 함 (또는 정수로 변환 가능)
    - 값의 범위 k가 n에 비해 너무 크면 안 됨
```

### 동작 원리

```
입력: [4, 2, 2, 8, 3, 3, 1]   범위: 1~8 (k=8)

1단계: Count 배열 생성 (값 → 출현 횟수)

인덱스: [0, 1, 2, 3, 4, 5, 6, 7, 8]
Count:  [0, 1, 2, 2, 1, 0, 0, 0, 1]
              ^  ^  ^  ^              ^
              1  2  2  3  3  4        8 출현
              이  이  번  번

2단계: 누적 합 (Cumulative Sum) — 각 원소의 최종 위치 결정

Count: [0, 1, 3, 5, 6, 6, 6, 6, 7]
  count[i] = count[i-1] + count[i]
  의미: count[v] = 값 v까지의 원소 총 개수
             = 값 v의 마지막 원소가 놓일 위치 (1-indexed)

3단계: 역순으로 Output 배열 채우기 (역순 → 안정성 보장)

입력 역순: 1, 3, 3, 8, 2, 2, 4
  1: count[1]=1, output[0]=1, count[1]-- → count[1]=0
  3: count[3]=5, output[4]=3, count[3]-- → count[3]=4
  3: count[3]=4, output[3]=3, count[3]-- → count[3]=3
  8: count[8]=7, output[6]=8, count[8]-- → count[8]=6
  2: count[2]=3, output[2]=2, count[2]-- → count[2]=2
  2: count[2]=2, output[1]=2, count[2]-- → count[2]=1
  4: count[4]=6, output[5]=4, count[4]-- → count[4]=5

결과: [1, 2, 2, 3, 3, 4, 8]  ✓
```

---

## 시간/공간 복잡도 (Complexity)

```
┌──────────┬──────────────┬──────────────┬──────────────┬──────────┐
│          │     최선     │     평균     │     최악     │  공간    │
├──────────┼──────────────┼──────────────┼──────────────┼──────────┤
│ 계수정렬 │   O(n+k)     │   O(n+k)     │   O(n+k)     │   O(k)   │
└──────────┴──────────────┴──────────────┴──────────────┴──────────┘

n: 원소 수
k: 값의 범위 (max - min + 1)

효율적인 경우:  k = O(n) → O(n+k) = O(n) ← 선형 시간!
비효율적인 경우: k >> n  → O(k)가 지배 → 메모리와 시간 낭비

예시:
  n=1000, k=1000   → O(2000) = 효율적
  n=10,   k=1억    → O(1억)  = 비효율적 (메모리도 1억 필요)
```

---

## 동작 과정 Step-by-Step

### 예시 배열: [4, 2, 2, 8, 3, 3, 1], 범위 0~8

```
초기: [4, 2, 2, 8, 3, 3, 1]

=== 1단계: Count 배열 초기화 ===
Count = [0] * 9   # 인덱스 0~8

=== 2단계: 각 원소 출현 횟수 세기 ===

원소 4: Count[4]++ → Count[4]=1
원소 2: Count[2]++ → Count[2]=1
원소 2: Count[2]++ → Count[2]=2
원소 8: Count[8]++ → Count[8]=1
원소 3: Count[3]++ → Count[3]=1
원소 3: Count[3]++ → Count[3]=2
원소 1: Count[1]++ → Count[1]=1

Count = [0, 1, 2, 2, 1, 0, 0, 0, 1]
인덱스:  0  1  2  3  4  5  6  7  8

=== 3단계: 누적 합 계산 ===

Count[1] = Count[1] + Count[0] = 1+0 = 1
Count[2] = Count[2] + Count[1] = 2+1 = 3
Count[3] = Count[3] + Count[2] = 2+3 = 5
Count[4] = Count[4] + Count[3] = 1+5 = 6
Count[5] = 0+6 = 6
Count[6] = 0+6 = 6
Count[7] = 0+6 = 6
Count[8] = Count[8] + Count[7] = 1+6 = 7

Count = [0, 1, 3, 5, 6, 6, 6, 6, 7]

의미: Count[v] = 값이 v인 원소의 마지막 위치 (1-based index)

=== 4단계: Output 배열 채우기 (입력 역순으로 → 안정성 보장) ===

Output = [_, _, _, _, _, _, _]   (크기 7)

입력 역순: [1, 3, 3, 8, 2, 2, 4]

값 1: Count[1]=1 → Output[1-1]=Output[0]=1, Count[1]-- → 0
  Output: [1, _, _, _, _, _, _]

값 3: Count[3]=5 → Output[4]=3, Count[3]-- → 4
  Output: [1, _, _, _, 3, _, _]

값 3: Count[3]=4 → Output[3]=3, Count[3]-- → 3
  Output: [1, _, _, 3, 3, _, _]

값 8: Count[8]=7 → Output[6]=8, Count[8]-- → 6
  Output: [1, _, _, 3, 3, _, 8]

값 2: Count[2]=3 → Output[2]=2, Count[2]-- → 2
  Output: [1, _, 2, 3, 3, _, 8]

값 2: Count[2]=2 → Output[1]=2, Count[2]-- → 1
  Output: [1, 2, 2, 3, 3, _, 8]

값 4: Count[4]=6 → Output[5]=4, Count[4]-- → 5
  Output: [1, 2, 2, 3, 3, 4, 8]

최종 결과: [1, 2, 2, 3, 3, 4, 8]  ✓
```

---

## 구현 예시 (Python)

```python
def counting_sort(arr: list) -> list:
    """
    계수 정렬 (Counting Sort)
    - 안정 정렬 (Stable) — 역순 처리 덕분
    - 비비교 정렬 (Non-comparison)
    - 시간복잡도: O(n+k)
    - 공간복잡도: O(n+k) — count 배열 + output 배열

    조건: 정수만 가능, k(값의 범위)가 너무 크지 않아야 함
    """
    if not arr:
        return []

    min_val = min(arr)
    max_val = max(arr)
    k = max_val - min_val + 1   # 값의 범위

    # 1단계: count 배열 초기화 및 출현 횟수 기록
    count = [0] * k
    for val in arr:
        count[val - min_val] += 1

    # 2단계: 누적 합 (각 값의 마지막 위치 계산)
    for i in range(1, k):
        count[i] += count[i - 1]

    # 3단계: output 배열 채우기 (역순으로 → 안정성 보장)
    output = [0] * len(arr)
    for val in reversed(arr):
        idx = val - min_val
        count[idx] -= 1
        output[count[idx]] = val

    return output


# === 사용 예시 ===
if __name__ == "__main__":
    arr = [4, 2, 2, 8, 3, 3, 1]
    print(counting_sort(arr))    # [1, 2, 2, 3, 3, 4, 8]

    # 음수 포함 가능
    arr2 = [-3, 1, -1, 0, 2]
    print(counting_sort(arr2))   # [-3, -1, 0, 1, 2]

    # 비효율 케이스 경고
    def counting_sort_safe(arr: list, max_k: int = 100_000) -> list:
        if not arr:
            return []
        k = max(arr) - min(arr) + 1
        if k > max_k:
            raise ValueError(f"범위 k={k}가 너무 큼. 다른 정렬 알고리즘을 사용하세요.")
        return counting_sort(arr)
```

---

## 계수 정렬이 효율적인 경우와 아닌 경우

```
효율적인 케이스:
  - 성적 정렬: [0~100] → k=101, n=학생 수
  - 나이 정렬: [0~150] → k=151
  - 문자 정렬: [a~z] → k=26
  - 기수 정렬의 서브루틴으로 사용

비효율적인 케이스:
  n=10, arr=[1, 100000] → k=100000 → 메모리 낭비
  → 이 경우 병합/퀵 정렬이 나음

메모리 계산:
  k=256 (바이트): count 배열 256바이트 → 작음
  k=1백만:       count 배열 4MB → 허용 가능
  k=10억:        count 배열 4GB → 불가
```

---

## 면접 포인트 (Interview Points)

### Q1. 비교 기반 정렬의 이론적 하한선이 O(n log n)인 이유?
```
비교 기반 정렬은 결정 트리(Decision Tree)로 모델링 가능
n개 원소의 가능한 순열 수 = n!
결정 트리의 높이 ≥ log(n!) ≈ n log n (스털링 근사)
→ 어떤 비교 기반 정렬도 최악 O(n log n)보다 빠를 수 없음

계수 정렬은 비교를 안 함 → 이 하한 우회 가능
```

### Q2. 역순으로 처리해야 안정 정렬인 이유?
```
같은 값의 원소: 입력에서 나중에 나온 것이 output에서 뒤에 가야 안정

[2a, 2b] 정렬 시 count[2]=3 (2가 인덱스 2까지 들어갈 수 있음)
역순 처리:
  2b: count[2]=3 → output[2]=2b, count[2]=2
  2a: count[2]=2 → output[1]=2a, count[2]=1
결과: [?, 2a, 2b, ...]  ← 2a가 앞 → 원래 순서 유지 ✓

순방향 처리 시:
  2a → output[2], 2b → output[1]
  결과: [?, 2b, 2a, ...]  ← 순서 역전 → 불안정 ✗
```

### Q3. 계수 정렬 vs 기수 정렬 차이?
```
계수 정렬: 값 범위가 작을 때 단독 사용
기수 정렬: 자릿수별로 계수 정렬 반복 → 큰 수도 정렬 가능
           기수 정렬의 내부에서 계수 정렬을 서브루틴으로 사용
```

---

## TODO(human)

```
// TODO(human): 아래를 직접 구현해보세요

1. 문자열 배열을 계수 정렬로 정렬
   입력: ["banana", "apple", "cherry", "apple"]
   힌트: 각 문자(a~z)의 아스키 값을 인덱스로 활용
         (단, 첫 글자 기준 정렬로 단순화해도 됨)

2. 계수 정렬의 안정성을 확인하는 테스트 작성
   입력: [("A", 3), ("B", 1), ("C", 3), ("D", 1)]
   기준: 두 번째 값(숫자) 기준 정렬
   기대: [("B", 1), ("D", 1), ("A", 3), ("C", 3)]  ← B,D 순서 유지

3. 아래 상황에서 계수 정렬을 사용해야 하는지 판단하세요
   상황 A: 10만 명 학생의 성적(0~100) 정렬
   상황 B: 10개의 전화번호(1e10 범위) 정렬
   상황 C: 1만 개 단어를 사전순 정렬
```

---

> **더 깊이 공부할 개념**:
> 1. **결정 트리(Decision Tree)** — 비교 기반 정렬의 O(n log n) 하한선 증명
> 2. **기수 정렬(Radix Sort)** — 계수 정렬을 자릿수별로 반복하는 확장 알고리즘
