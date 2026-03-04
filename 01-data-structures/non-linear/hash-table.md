# Hash Table (해시 테이블)

## 한 줄 정의
> **Key → 해시 함수 → 인덱스**로 변환하여 O(1)에 데이터를 저장/조회하는 자료구조

## 핵심 개념

```
Key "apple"  →  hash("apple")  →  인덱스 3  →  버킷[3]에 저장

┌──────────┐    ┌───────────┐    ┌─────────────┐
│  "apple"  │───▶│ hash() = 3│───▶│ bucket[3]   │
│  "banana" │───▶│ hash() = 1│───▶│ bucket[1]   │
│  "cherry" │───▶│ hash() = 5│───▶│ bucket[5]   │
└──────────┘    └───────────┘    └─────────────┘

해시 함수: 임의의 키 → 고정 크기 정수로 변환
```

## 시간복잡도

| 연산 | 평균 | 최악 |
|------|------|------|
| 삽입 | O(1) | O(n) |
| 삭제 | O(1) | O(n) |
| 탐색 | O(1) | O(n) |

> 최악: 모든 키가 같은 인덱스로 해시 → **충돌(Collision)**

## 충돌 (Collision)

```
hash("apple")  = 3  ─┐
hash("orange") = 3  ─┤  같은 인덱스! → 충돌!
                      │
                bucket[3]에 둘 다 저장해야 함
```

### 해결법 1: 체이닝 (Chaining)
```
bucket[0] → null
bucket[1] → [banana]
bucket[2] → null
bucket[3] → [apple] → [orange]  ← 연결 리스트로 연결
bucket[4] → null
bucket[5] → [cherry]

장점: 구현 간단, 삭제 쉬움
단점: 최악 시 O(n) 탐색 (한 버킷에 몰리면)
```

### 해결법 2: 개방 주소법 (Open Addressing)
```
hash("apple")  = 3 → bucket[3]에 저장
hash("orange") = 3 → bucket[3] 이미 있음 → bucket[4]에 저장

선형 탐사: 다음 칸으로 이동 (3→4→5→...)
이차 탐사: 1², 2², 3²... 칸 이동
이중 해싱: 두 번째 해시 함수로 이동 폭 결정

장점: 캐시 친화적 (연속 메모리)
단점: 클러스터링 문제, 삭제 복잡
```

## 좋은 해시 함수의 조건

```
1. 균일 분포: 버킷에 골고루 분산
2. 결정적: 같은 입력 → 항상 같은 출력
3. 빠른 계산: O(1)에 가까워야
4. 눈사태 효과: 입력 1비트 변경 → 출력 크게 변경
```

## 적재율 (Load Factor)

```
적재율 = 저장된 항목 수 / 버킷 수

적재율이 높으면 → 충돌 증가 → 성능 저하
일반적으로 0.75 이상이면 리사이징 (버킷 수 2배)

리사이징 = 모든 키를 새 버킷에 재해싱 → O(n)
           하지만 분할상환(Amortized) O(1)
```

## 실전 사용처

| 사용처 | 설명 |
|--------|------|
| Python dict / JS Object | 기본 자료구조 |
| 캐시 (Redis) | Key-Value 저장소 |
| DB 인덱스 (Hash Index) | 정확한 키 매칭 |
| 중복 검사 | 이미 존재하는지 O(1) 확인 |
| 카운팅 | 빈도수 세기 |

## HashMap vs TreeMap

| 기준 | HashMap | TreeMap |
|------|---------|---------|
| 내부 구조 | 해시 테이블 | Red-Black Tree |
| 탐색 | O(1) 평균 | O(log n) |
| 정렬 | 정렬 안 됨 | 키 정렬 유지 |
| 범위 검색 | 불가 | 가능 |
| null 키 | 허용 (1개) | 불허 |

## 구현 예시 (Python)

```python
class HashTable:
    def __init__(self, capacity=16):
        self._capacity = capacity
        self._size = 0
        self._buckets = [[] for _ in range(capacity)]
        self._load_factor_threshold = 0.75

    def _hash(self, key):
        return hash(key) % self._capacity

    def put(self, key, value):
        if self._size / self._capacity >= self._load_factor_threshold:
            self._resize()
        index = self._hash(key)
        bucket = self._buckets[index]
        for i, (k, v) in enumerate(bucket):
            if k == key:
                bucket[i] = (key, value)  # 업데이트
                return
        bucket.append((key, value))  # 새 항목
        self._size += 1

    def get(self, key):
        index = self._hash(key)
        for k, v in self._buckets[index]:
            if k == key:
                return v
        raise KeyError(key)

    def _resize(self):
        old_buckets = self._buckets
        self._capacity *= 2
        self._buckets = [[] for _ in range(self._capacity)]
        self._size = 0
        for bucket in old_buckets:
            for key, value in bucket:
                self.put(key, value)
```

## 면접 포인트

1. **"해시 충돌 해결법?"** → 체이닝 vs 개방주소법, 각각의 장단점
2. **"해시맵 시간복잡도가 O(1)인 이유?"** → 해시 함수로 인덱스 직접 계산
3. **"적재율과 리사이징?"** → 0.75 초과 시 2배 확장, 재해싱
4. **"해시맵 vs 트리맵?"** → 정렬/범위검색 필요 여부로 결정

> **TODO(human):** `delete(key)` 메서드를 구현해보세요.
