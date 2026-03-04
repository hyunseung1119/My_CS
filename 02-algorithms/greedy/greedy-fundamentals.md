# 그리디 알고리즘 기초 (Greedy Algorithm Fundamentals)

## 한 줄 정의

매 단계에서 **현재 가장 좋아 보이는 선택(Local Optimum)**을 반복하여 전체 최적해(Global Optimum)에 도달하는 알고리즘이다.

---

## 핵심 개념 (Core Concepts)

### 그리디의 정확성 조건

```
그리디 알고리즘이 올바른 답을 내기 위한 조건:

1. 최적 부분 구조 (Optimal Substructure)
   전체 최적해가 부분 최적해로 구성됨

2. 그리디 선택 속성 (Greedy Choice Property)
   지역 최적 선택이 전체 최적해에 포함됨
   = "지금 최선의 선택이 나중에 후회 없음"

두 조건 모두 만족 → 그리디로 최적해 보장
하나라도 없으면 → DP 또는 다른 방법 필요
```

### 그리디 vs DP

```
                그리디                      DP
선택 방식:      매 단계 지역 최적 선택    모든 가능성 체계적 탐색
최적성 보장:    특정 조건 만족 시 보장    항상 보장
시간복잡도:     보통 빠름                 보통 느림
구현:           단순                       복잡

그리디가 안 되는 경우:
  동전: {1, 3, 4}로 6 만들기
  그리디: 4+1+1=3개
  DP:    3+3  =2개 ← 최적

동전: {1, 5, 10, 25}로 30 만들기 (한국/미국 동전계)
  그리디: 25+5=2개 ← 정답! (이 경우엔 그리디 가능)

그리디 가능 여부는 문제별로 증명 필요
```

---

## 문제 1: 활동 선택 문제 (Activity Selection)

### 문제 정의

```
n개의 활동: 각각 시작 시간(start)과 끝 시간(finish)
→ 서로 겹치지 않게 가장 많은 활동 선택하기

활동:
  A: [1, 4)
  B: [3, 5)
  C: [0, 6)
  D: [5, 7)
  E: [3, 9)
  F: [6, 10)

타임라인:
  0    2    4    6    8    10
  |    |    |    |    |    |
  C────────────|
  A────|
       B────|
            D────|
       E──────────|
                  F────|

그리디 전략: 끝 시간이 가장 빠른 활동 먼저 선택
             선택 후 겹치는 활동 제거, 반복
```

### 단계별 실행

```
끝 시간 기준 정렬:
  A(1,4), B(3,5), D(5,7), F(6,10), C(0,6), E(3,9)
  → A(4), B(5), D(7), C(6), F(10), E(9)
  → 정렬: A(4), B(5), C(6), D(7), E(9), F(10)

선택 과정:
  1. A(1,4) 선택 → last_finish=4
  2. B(3,5): start=3 < 4 → 겹침 → 건너뜀
  3. C(0,6): start=0 < 4 → 겹침 → 건너뜀
  4. D(5,7): start=5 >= 4 → 선택! last_finish=7
  5. E(3,9): start=3 < 7 → 건너뜀
  6. F(6,10): start=6 < 7 → 건너뜀

선택된 활동: {A, D}   (2개)

최대 가능? 더 많이 선택 시도:
  B(3,5), D(5,7), F(6,10) → 겹침 확인:
    B끝(5) <= D시작(5) ✓, D끝(7) > F시작(6) ✗

  A(1,4), B(3,5) → 겹침: A끝(4) > B시작(3) ✗

결론: {A, D} 또는 다른 조합도 최대 2개 (이 예에서)
```

### 구현

```python
def activity_selection(activities: list) -> list:
    """
    활동 선택 문제 (Greedy)
    - activities: [(시작, 끝)] 리스트
    - 시간복잡도: O(n log n) — 정렬 지배
    - 최적성 보장: 끝 시간 기준 그리디가 최적임이 증명됨
    """
    # 끝 시간 기준 오름차순 정렬
    sorted_activities = sorted(activities, key=lambda x: x[1])

    selected = [sorted_activities[0]]
    last_finish = sorted_activities[0][1]

    for start, finish in sorted_activities[1:]:
        if start >= last_finish:    # 이전 활동과 겹치지 않음
            selected.append((start, finish))
            last_finish = finish

    return selected


activities = [(1,4), (3,5), (0,6), (5,7), (3,9), (6,10)]
print(activity_selection(activities))
# [(1, 4), (5, 7)]
```

---

## 문제 2: 동전 교환 (Coin Change — Greedy 버전)

### 문제 정의

```
특정 동전 체계에서 금액을 만드는 최소 동전 수

그리디 전략: 가장 큰 동전부터 가능한 많이 사용

그리디가 최적인 경우: 정규 동전 체계 (1, 5, 10, 25, ...)
  각 큰 동전이 작은 동전들의 조합보다 효율적일 때

그리디가 실패하는 경우: 비정규 체계 (1, 3, 4)
  6 만들기: 그리디 → 4+1+1=3개, 최적 → 3+3=2개
```

### 구현

```python
def coin_change_greedy(coins: list, amount: int) -> list:
    """
    동전 교환 (Greedy — 정규 동전 체계에서만 최적)
    - 시간복잡도: O(n) n=동전 종류 수
    """
    coins_sorted = sorted(coins, reverse=True)   # 큰 동전부터
    result = []

    for coin in coins_sorted:
        while amount >= coin:
            result.append(coin)
            amount -= coin

    return result if amount == 0 else []   # amount가 0이 되어야 성공


# 일반적으로는 DP 사용 (비정규 동전 체계 포함)
def coin_change_dp(coins: list, amount: int) -> int:
    """
    동전 교환 (DP — 항상 최적)
    - 시간복잡도: O(amount * len(coins))
    """
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0

    for i in range(1, amount + 1):
        for coin in coins:
            if coin <= i:
                dp[i] = min(dp[i], dp[i - coin] + 1)

    return dp[amount] if dp[amount] != float('inf') else -1


# 비교
print(coin_change_greedy([25, 10, 5, 1], 30))  # [25, 5] (2개, 최적)
print(coin_change_greedy([4, 3, 1], 6))         # [4, 1, 1] (3개, 비최적)
print(coin_change_dp([4, 3, 1], 6))             # 2 (3+3, 최적)
```

---

## 문제 3: 허프만 코딩 (Huffman Coding)

### 문제 정의

```
문자 빈도수에 따라 최적 이진 코드 생성
  빈도 높은 문자 → 짧은 코드
  빈도 낮은 문자 → 긴 코드

예) 문자 빈도: {A:5, B:1, C:6, D:3}

그리디 전략: 빈도 낮은 것부터 합쳐나감 (Min Heap 사용)
```

### 단계별 실행

```
초기 Min Heap (빈도, 문자):
  [(1,B), (3,D), (5,A), (6,C)]

Step 1: 최솟값 두 개 합치기
  꺼내기: B(1), D(3) → 합산: BD(4)
  힙: [(4,BD), (5,A), (6,C)]

       BD(4)
      /     \
    B(1)   D(3)

Step 2: 최솟값 두 개 합치기
  꺼내기: BD(4), A(5) → 합산: BDA(9)
  힙: [(6,C), (9,BDA)]

       BDA(9)
      /      \
   BD(4)     A(5)
  /   \
B(1)  D(3)

Step 3: 최솟값 두 개 합치기
  꺼내기: C(6), BDA(9) → 합산: CBDA(15)
  힙: [(15,CBDA)]

          CBDA(15)
         /         \
       C(6)        BDA(9)
                  /      \
               BD(4)     A(5)
              /    \
            B(1)  D(3)

코드 할당 (왼쪽=0, 오른쪽=1):
  A: 11    (길이 2, 빈도 5)
  B: 100   (길이 3, 빈도 1)
  C: 0     (길이 1, 빈도 6)
  D: 101   (길이 3, 빈도 3)

총 비트 수: 5×2 + 1×3 + 6×1 + 3×3 = 10+3+6+9 = 28 비트
고정 2비트 코드: (5+1+6+3)×2 = 30 비트 → 허프만이 더 효율적!
```

### 구현

```python
import heapq
from collections import Counter

class HuffmanNode:
    def __init__(self, char, freq):
        self.char = char
        self.freq = freq
        self.left = None
        self.right = None

    def __lt__(self, other):
        return self.freq < other.freq


def build_huffman_tree(text: str) -> HuffmanNode:
    """허프만 트리 구성 — O(n log n)"""
    freq = Counter(text)
    heap = [HuffmanNode(char, f) for char, f in freq.items()]
    heapq.heapify(heap)

    while len(heap) > 1:
        left = heapq.heappop(heap)
        right = heapq.heappop(heap)
        merged = HuffmanNode(None, left.freq + right.freq)
        merged.left = left
        merged.right = right
        heapq.heappush(heap, merged)

    return heap[0]


def get_codes(root: HuffmanNode, code: str = "", codes: dict = None) -> dict:
    """허프만 코드 추출 (트리 순회)"""
    if codes is None:
        codes = {}
    if root.char is not None:
        codes[root.char] = code or "0"   # 단일 문자면 "0"
        return codes
    get_codes(root.left, code + "0", codes)
    get_codes(root.right, code + "1", codes)
    return codes


def huffman_encode(text: str) -> tuple:
    """텍스트 허프만 인코딩"""
    root = build_huffman_tree(text)
    codes = get_codes(root)
    encoded = ''.join(codes[c] for c in text)
    return encoded, codes


# 사용 예시
text = "ABRACADABRA"
encoded, codes = huffman_encode(text)
print(f"원본: {len(text) * 8} 비트")
print(f"인코딩: {len(encoded)} 비트")
print(f"코드: {codes}")
```

---

## 그리디 알고리즘 선택 가이드

```
그리디를 먼저 고려해볼 때:
  1. "최대한 많이" 또는 "최소 비용"으로 무언가 선택하는 문제
  2. 정렬 후 앞에서/뒤에서 선택하는 패턴
  3. 활동/회의실 배치, 인터벌 문제

그리디 적용 전 확인:
  교환 논증 (Exchange Argument):
    "현재 선택한 해에서 그리디 선택으로 바꿨을 때 절대 나빠지지 않음"
    → 이를 증명할 수 있으면 그리디 최적!

그리디가 실패하면 DP로 전환:
  동전 문제: 비정규 동전 → DP
  배낭 문제: 0/1 배낭 → DP (분수 배낭은 그리디!)
```

---

## 면접 포인트 (Interview Points)

### Q1. 그리디 알고리즘의 정확성은 어떻게 증명하나?
```
주요 방법:
  1. 교환 논증 (Exchange Argument):
     임의의 최적해에서 그리디 선택 포함 안 된 부분을 바꿔도 나빠지지 않음
     → 결국 그리디 선택을 포함한 최적해 존재

  2. 귀납법:
     k번째 그리디 선택까지 최적이면 k+1번째도 최적

활동 선택 증명:
  끝 시간이 가장 빠른 활동 a를 포함하지 않는 최적해 O 존재 가정
  O에서 첫 번째 활동 x를 a로 교체 → 끝 시간이 더 빠르거나 같음
  → 나머지 활동 선택에 불이익 없음 (교체 가능)
  → a를 포함한 최적해도 존재 → 그리디 선택이 최적
```

### Q2. 분수 배낭(Fractional Knapsack) vs 0/1 배낭
```
분수 배낭: 물건을 쪼갤 수 있음 → 그리디 가능 (단위 무게당 가치로 정렬)
0/1 배낭:  물건을 쪼갤 수 없음 → 그리디 실패 → DP 필요

분수 배낭 그리디:
  단위 무게당 가치(value/weight) 기준 내림차순 정렬
  → 배낭 여유있으면 전부, 가득 차면 남은 비율만
```

### Q3. 회의실 배정 문제 — 최소 회의실 수
```
활동 선택과 다른 문제:
  활동 선택: 한 회의실에서 최대 회의 수 → 끝 시간 그리디
  최소 회의실: 동시 진행 최대 겹침 수 = 필요한 회의실 수

  그리디: 시작/끝 시간 이벤트 정렬 → 우선순위 큐로 끝 시간 추적
          현재 활동 시작 시 큐에서 끝난 회의실 재활용 또는 새 회의실
```

---

## TODO(human)

```
// TODO(human): 아래를 직접 구현해보세요

1. 최소 회의실 수 구하기
   입력: [(0,30), (5,10), (15,20)] 회의 시간
   기대: 2개 (0-30과 5-10이 겹침)
   힌트: heapq로 현재 사용 중인 회의실 끝 시간 관리

2. 분수 배낭 문제 (Fractional Knapsack) 구현
   아이템: [(무게, 가치)], 한도: W
   힌트: value/weight 기준 내림차순 정렬 후 탐욕적 선택

3. 아래 두 문제에 그리디가 적용 가능한지 판단하고 이유를 설명하세요
   문제 A: 동전 {1, 5, 10, 50}으로 100원 최소 동전
   문제 B: 동전 {1, 7, 10}으로 15원 최소 동전
   (직접 그리디와 DP를 모두 구현하여 결과 비교)
```

---

> **더 깊이 공부할 개념**:
> 1. **교환 논증(Exchange Argument)** — 그리디 정확성 증명의 표준 기법
> 2. **매트로이드(Matroid)** — 그리디가 언제 최적인지를 설명하는 대수적 구조
