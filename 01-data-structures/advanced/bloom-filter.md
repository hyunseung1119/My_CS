# 블룸 필터 (Bloom Filter)

## 한 줄 정의

여러 해시 함수와 비트 배열을 사용하여 원소의 집합 포함 여부를 확률적으로 판단하는 자료구조. "확실히 없다(Definitely NOT in set)" 또는 "있을 수도 있다(Possibly in set)"만을 답할 수 있으며, False Negative(있는데 없다고 함)는 절대 발생하지 않는다.

---

## 핵심 개념

### 왜 확률적인가?

일반 해시셋은 충돌 처리를 위해 실제 값을 저장한다. 블룸 필터는 값 자체를 저장하지 않고 비트 배열에 흔적(bit)만 남긴다. 따라서:
- 공간이 극도로 효율적이다 (수백만 원소를 수 KB에 표현 가능)
- 단, 해시 충돌로 인해 False Positive(없는데 있다고 오판)가 발생할 수 있다

### 구조 시각화

```
비트 배열 크기 m=10, 해시 함수 k=3개

초기 상태:
index: [0][1][2][3][4][5][6][7][8][9]
bits:   0  0  0  0  0  0  0  0  0  0

"apple" 삽입:
  hash1("apple") % 10 = 2
  hash2("apple") % 10 = 5
  hash3("apple") % 10 = 8

index: [0][1][2][3][4][5][6][7][8][9]
bits:   0  0  1  0  0  1  0  0  1  0
                ^           ^       ^

"banana" 삽입:
  hash1("banana") % 10 = 0
  hash2("banana") % 10 = 5  <- 이미 1 (apple과 공유)
  hash3("banana") % 10 = 7

index: [0][1][2][3][4][5][6][7][8][9]
bits:   1  0  1  0  0  1  0  1  1  0
        ^       ^       ^       ^  ^
```

### 검색 동작

```
query("apple"):
  hash1("apple") % 10 = 2 -> bits[2] = 1  OK
  hash2("apple") % 10 = 5 -> bits[5] = 1  OK
  hash3("apple") % 10 = 8 -> bits[8] = 1  OK
  모두 1 -> "있을 수도 있다 (Possibly in set)"

query("cherry"):  (삽입하지 않은 단어)
  hash1("cherry") % 10 = 3 -> bits[3] = 0  FAIL
  하나라도 0 -> "확실히 없다 (Definitely NOT in set)"

query("grape"):   (삽입하지 않은 단어이지만...)
  hash1("grape") % 10 = 0 -> bits[0] = 1  OK
  hash2("grape") % 10 = 5 -> bits[5] = 1  OK
  hash3("grape") % 10 = 2 -> bits[2] = 1  OK
  모두 1 -> "있을 수도 있다" <- FALSE POSITIVE! (grape는 실제로 없음)
```

### False Positive vs False Negative

```
                실제 집합에 있음   실제 집합에 없음
                +---------------+------------------+
필터: 있을수도  |  True Positive |  FALSE POSITIVE  |
                |   (정상)       |  (오판, 발생 가능)|
                +---------------+------------------+
필터: 확실히없음|  FALSE NEGATIVE|  True Negative   |
                |  (절대 불가!)  |   (정상)          |
                +---------------+------------------+

핵심 보장:
  False Negative = 0  (있는 것을 없다고 하지 않는다)
  False Positive > 0  (없는 것을 있다고 할 수 있다, 확률 제어 가능)
```

### False Positive 확률 공식

```
m = 비트 배열 크기
k = 해시 함수 개수
n = 삽입된 원소 수

False Positive 확률 ≈ (1 - e^(-kn/m))^k

예: m=100, k=3, n=10
  FP 확률 ≈ (1 - e^(-0.3))^3 ≈ 2.1%

원소가 늘어나거나(n 증가), 비트 배열이 작을수록(m 감소) FP 확률 상승.
최적 k = (m/n) * ln(2)
```

---

## 시간 복잡도

| 연산         | 시간   | 설명                                     |
|--------------|--------|------------------------------------------|
| add(x)       | O(k)   | k개 해시 함수 계산 후 비트 set           |
| contains(x)  | O(k)   | k개 해시 함수 계산 후 비트 check         |
| 공간 복잡도  | O(m)   | m비트 배열. 해시셋 대비 10~20배 공간 절약|

k는 해시 함수 개수로 보통 3~7 (상수). 사실상 O(1).

삭제 연산은 기본 블룸 필터에서 불가능하다. (비트를 0으로 되돌리면 다른 원소의 비트도 지워질 수 있음.)

---

## 실전 사용처

| 사용처                    | 설명                                                                      |
|---------------------------|---------------------------------------------------------------------------|
| 캐시 (Cache)              | 디스크/DB 조회 전 블룸 필터로 "확실히 없으면" 즉시 miss 처리. DB 부하 감소|
| 스팸 필터 (Spam Filter)   | 수십억 개 스팸 URL/이메일을 메모리에 압축 저장, 빠른 판별                 |
| DB 조회 최적화            | Cassandra, HBase, RocksDB — SSTable 접근 전 블룸 필터로 불필요한 디스크 I/O 차단 |
| 크롤러 URL 중복 제거      | 이미 방문한 URL인지 빠르게 판별 (수억 URL을 수백 MB에 표현)               |
| 네트워크 패킷 필터링      | 악성 IP/도메인 블랙리스트를 라우터 메모리에 적재                          |
| 비밀번호 보안             | 약한 비밀번호 목록(수십억 개)을 블룸 필터로 압축 저장, 사용자 입력 즉시 판별|

---

## 구현 예시 (Python)

```python
import math
import hashlib


class BloomFilter:
    """
    확률적 집합 자료구조.
    False Negative 없음, False Positive 확률은 설정으로 제어 가능.
    """

    def __init__(self, capacity: int, false_positive_rate: float = 0.01):
        """
        capacity:           예상 삽입 원소 수
        false_positive_rate: 허용 FP 확률 (0~1). 기본 1%
        """
        self._capacity = capacity
        self._fp_rate  = false_positive_rate

        # 최적 비트 배열 크기와 해시 함수 개수 계산
        self._size     = self._optimal_size(capacity, false_positive_rate)
        self._hash_count = self._optimal_hash_count(self._size, capacity)
        self._bits     = bytearray(self._size)  # 0으로 초기화된 비트 배열

    @property
    def bit_array_size(self) -> int:
        return self._size

    @property
    def hash_count(self) -> int:
        return self._hash_count

    def add(self, item: str) -> None:
        """원소를 블룸 필터에 추가. O(k)"""
        for index in self._get_hash_indices(item):
            self._bits[index] = 1

    def contains(self, item: str) -> bool:
        """
        원소가 집합에 있는지 확률적으로 확인. O(k)
        True  -> "있을 수도 있다" (FP 가능성 있음)
        False -> "확실히 없다"
        """
        return all(self._bits[i] for i in self._get_hash_indices(item))

    # --- 내부 헬퍼 ---

    def _get_hash_indices(self, item: str) -> list[int]:
        """k개 해시 함수를 시뮬레이션하여 비트 인덱스 목록 반환."""
        indices = []
        item_bytes = item.encode("utf-8")
        for seed in range(self._hash_count):
            # 서로 다른 salt로 독립적 해시 생성
            digest = hashlib.sha256(seed.to_bytes(4, "big") + item_bytes).hexdigest()
            index = int(digest, 16) % self._size
            indices.append(index)
        return indices

    @staticmethod
    def _optimal_size(n: int, p: float) -> int:
        """최적 비트 배열 크기: m = -n*ln(p) / (ln2)^2"""
        return math.ceil(-n * math.log(p) / (math.log(2) ** 2))

    @staticmethod
    def _optimal_hash_count(m: int, n: int) -> int:
        """최적 해시 함수 개수: k = (m/n) * ln2"""
        return max(1, round((m / n) * math.log(2)))


# --- 사용 예시 ---
if __name__ == "__main__":
    bf = BloomFilter(capacity=1000, false_positive_rate=0.01)
    print(f"비트 배열 크기: {bf.bit_array_size:,} bits")
    print(f"해시 함수 개수: {bf.hash_count}")

    # 삽입
    words = ["apple", "banana", "cherry", "date", "elderberry"]
    for word in words:
        bf.add(word)

    # 검색
    print(bf.contains("apple"))       # True  (삽입됨)
    print(bf.contains("banana"))      # True  (삽입됨)
    print(bf.contains("grape"))       # False (확실히 없음) or True (FP, 드물게)
    print(bf.contains("watermelon"))  # False (확실히 없음) or True (FP, 드물게)

    # FP 실험
    inserted = set(words)
    test_words = [f"word_{i}" for i in range(10000)]
    fp_count = sum(
        1 for w in test_words
        if bf.contains(w) and w not in inserted
    )
    print(f"FP 발생: {fp_count}/10000 = {fp_count/100:.2f}%")
```

---

## 면접 포인트

**Q1. 블룸 필터에서 삭제가 불가능한 이유는?**
- 비트를 공유하기 때문이다. "apple"과 "banana"가 bits[5]를 공유하는데, "apple"을 삭제하려고 bits[5]=0으로 하면 "banana"에 대한 정보도 지워진다.
- 해결책: Counting Bloom Filter — 비트 대신 카운터를 사용해 삽입/삭제 횟수를 추적한다. 공간은 더 소요된다.

**Q2. False Negative가 절대 발생하지 않는 이유는?**
- add(x)는 x에 대한 k개 비트를 반드시 1로 set한다.
- contains(x)는 동일한 k개 비트가 모두 1인지 확인한다.
- 따라서 한 번 삽입된 원소는 항상 contains가 True를 반환한다. 비트는 0->1만 가능하고, 1->0으로 되돌리는 연산이 없기 때문이다.

**Q3. 적절한 비트 배열 크기(m)와 해시 함수 수(k)를 어떻게 정하는가?**
- 목표 FP 확률(p)과 예상 원소 수(n)가 주어지면: m = -n*ln(p)/(ln2)^2, k = (m/n)*ln2로 계산한다.
- 예: n=1,000,000, p=1% -> m ≈ 9,585,059 bits (약 1.14 MB), k ≈ 7

**Q4. 실제 시스템에서 블룸 필터 사용 사례는?**
- Cassandra: MemTable에 없는 키의 SSTable 조회를 블룸 필터로 차단, 불필요한 디스크 I/O 방지.
- Chrome 브라우저: 악성 URL 검사를 로컬 블룸 필터로 1차 필터링 후 서버에 확인.
- Redis: 내장 `RedisBloom` 모듈 제공.

**Q5. 블룸 필터와 해시셋의 선택 기준은?**
- 메모리가 극도로 제한적이거나 원소 수가 수억 이상이면 블룸 필터.
- FP가 허용 불가능하거나(예: 금융 트랜잭션), 삭제가 필요하면 해시셋.

---

## TODO(human)

```
1. Counting Bloom Filter를 구현해보자.
   힌트: bytearray 대신 int 배열을 사용한다.
         add() 시 +1, remove() 시 -1, contains() 시 > 0 확인.

2. FP 확률 실험을 설계해보자.
   - capacity=1000, fp_rate=0.01 필터에 실제로 1000개 삽입
   - 삽입되지 않은 10000개 단어로 contains() 호출
   - 실제 FP 발생률을 측정하고 이론값(1%)과 비교

3. 비트 배열을 bytearray 대신 Python int(bitmask)로 구현해서
   메모리 사용량을 직접 비교해보자.
   힌트: bits |= (1 << index), bits & (1 << index)
```

> 더 공부할 개념: Counting Bloom Filter (삭제 가능), Cuckoo Filter (더 공간 효율적이고 삭제 지원), HyperLogLog (원소 개수 근사 추정 자료구조)
