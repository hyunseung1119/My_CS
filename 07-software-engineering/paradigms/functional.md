# 함수형 프로그래밍 (Functional Programming, FP)

> "함수를 일급 시민으로 취급하고, 상태 변경과 부수 효과를 피하는 프로그래밍 패러다임"

---

## FP란 무엇인가?

```
수학의 함수 개념에서 출발:

  수학 함수: f(x) = x² + 1
    - 같은 입력 → 항상 같은 출력
    - x를 변경하지 않음
    - 외부 세계에 영향 없음

OOP vs FP:

  OOP:     객체가 상태를 가지고 메서드로 변경
           "명령형(Imperative)": 어떻게 할지 지시

  FP:      데이터를 함수에 넣으면 새 데이터가 나옴
           "선언형(Declarative)": 무엇을 원하는지 선언

비유:
  OOP = 요리사 (재료를 직접 손질하고 변형)
  FP  = 제조 라인 (원재료 → 함수 → 새 제품, 원재료 그대로)
```

---

## 1. 순수 함수 (Pure Function)

### 핵심 아이디어

> "같은 입력에 항상 같은 출력, 부수 효과(Side Effect) 없음"

```
순수 함수의 두 가지 조건:
  1. 참조 투명성: f(x) 결과가 항상 동일
  2. 부수 효과 없음: 함수 외부의 상태 변경 없음
```

```python
# 순수 함수 예시
def add(a: int, b: int) -> int:
    return a + b  # 항상 동일, 외부 영향 없음

def calculate_tax(price: float, rate: float) -> float:
    return price * rate  # 동일, 외부 변수 없음

# 순수하지 않은 함수 예시
total = 0

def add_to_total(amount: int) -> None:
    global total          # 외부 상태 변경! (부수 효과)
    total += amount

import random
def get_random_greeting() -> str:
    return f"안녕, {random.random()}"  # 같은 입력, 다른 출력!

import datetime
def get_current_hour() -> int:
    return datetime.datetime.now().hour  # 실행 시간에 따라 결과 다름
```

### 순수 함수의 장점

```
┌──────────────────────────────────────────────────────┐
│                   순수 함수 장점                     │
├──────────────────────────────────────────────────────┤
│ 테스트 용이:  입력값만 준비하면 테스트 가능           │
│ 예측 가능:   실행 순서나 컨텍스트 무관               │
│ 캐시 가능:   같은 입력 → 같은 결과 (메모이제이션)    │
│ 병렬화 가능: 공유 상태 없으므로 Race Condition 없음  │
│ 디버깅 쉬움: 함수만 보면 동작 파악 가능              │
└──────────────────────────────────────────────────────┘
```

---

## 2. 불변성 (Immutability)

> "데이터를 변경하지 않고, 항상 새로운 데이터를 반환한다"

```python
# 나쁜 예: 데이터 직접 변경 (Mutation)
def add_discount_bad(cart: list, discount: float) -> None:
    for item in cart:
        item["price"] *= (1 - discount)  # 원본 수정!

# 좋은 예: 새 데이터 반환 (Immutable)
def add_discount(cart: list, discount: float) -> list:
    return [
        {**item, "price": item["price"] * (1 - discount)}  # 새 딕셔너리
        for item in cart
    ]

# 원본 보존
original_cart = [
    {"name": "사과", "price": 1000},
    {"name": "바나나", "price": 2000},
]

discounted_cart = add_discount(original_cart, 0.1)

print(original_cart[0]["price"])    # 1000 (원본 그대로!)
print(discounted_cart[0]["price"])  # 900 (새 데이터)
```

### Python에서의 불변 자료구조

```python
# tuple: 불변 리스트
point = (3, 4)
# point[0] = 5  # TypeError!

# frozenset: 불변 집합
permissions = frozenset({"read", "write"})

# 관례적 불변 패턴: 새 버전을 만들어 반환
from dataclasses import dataclass, replace

@dataclass(frozen=True)  # frozen=True → 불변!
class User:
    name: str
    age: int
    email: str

user = User("홍길동", 30, "hong@example.com")
# user.name = "김철수"  # FrozenInstanceError!

# 수정이 필요하면 새 객체 생성
updated_user = replace(user, email="newemail@example.com")
print(user.name)          # 홍길동 (원본 그대로)
print(updated_user.email) # newemail@example.com (새 객체)
```

---

## 3. 고차 함수 (Higher-Order Functions)

> "함수를 인수로 받거나, 함수를 반환하는 함수"

```
함수가 일급 시민(First-class Citizen)이란:
  - 변수에 할당 가능
  - 함수의 인수로 전달 가능
  - 함수의 반환값이 될 수 있음
  → Python, JavaScript 등에서 함수는 일급 시민!
```

### map, filter, reduce

```python
from functools import reduce
from typing import Callable, TypeVar

T = TypeVar('T')
R = TypeVar('R')

numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# map: 각 원소에 함수 적용 → 새 리스트
squares = list(map(lambda x: x ** 2, numbers))
print(squares)  # [1, 4, 9, 16, 25, 36, 49, 64, 81, 100]

# filter: 조건에 맞는 원소만 선택
evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)    # [2, 4, 6, 8, 10]

# reduce: 리스트를 하나의 값으로 축약
total = reduce(lambda acc, x: acc + x, numbers, 0)
print(total)    # 55

# 조합: 짝수의 제곱의 합
result = reduce(
    lambda acc, x: acc + x,
    map(lambda x: x ** 2, filter(lambda x: x % 2 == 0, numbers)),
    0
)
print(result)  # 4+16+36+64+100 = 220

# 더 읽기 쉬운 버전 (list comprehension)
result2 = sum(x ** 2 for x in numbers if x % 2 == 0)
print(result2)  # 220
```

### 함수를 반환하는 고차 함수

```python
from typing import Callable

# 함수 팩토리
def make_multiplier(factor: int) -> Callable[[int], int]:
    def multiplier(x: int) -> int:
        return x * factor
    return multiplier

double = make_multiplier(2)
triple = make_multiplier(3)

print(double(5))   # 10
print(triple(5))   # 15

# 함수 합성 (Function Composition)
def compose(f: Callable, g: Callable) -> Callable:
    """g를 먼저 실행하고 그 결과를 f에 전달"""
    def composed(x):
        return f(g(x))
    return composed

add_one = lambda x: x + 1
double = lambda x: x * 2

double_then_add = compose(add_one, double)  # double 먼저, 그 다음 add_one
print(double_then_add(5))  # double(5)=10, add_one(10)=11
```

---

## 4. 클로저 (Closure)

> "함수가 자신이 정의된 환경(스코프)의 변수를 기억하는 것"

```
비유:
  편지와 배경 = 클로저

  "나는 너를 사랑해" (함수)
  편지를 쓸 때의 맥락(컨텍스트):
    - 보내는 사람: 홍길동 (자유 변수)
    - 받는 사람: 김영희 (자유 변수)

  편지(함수)가 그 맥락(환경)을 기억한다!
```

```python
def make_counter(start: int = 0, step: int = 1):
    """클로저: count와 step을 기억하는 함수를 반환"""
    count = start

    def increment() -> int:
        nonlocal count   # 외부 함수의 count를 참조
        count += step
        return count

    def reset() -> None:
        nonlocal count
        count = start

    return increment, reset

# 각 카운터는 독립적인 상태를 가짐
counter1_inc, counter1_reset = make_counter(0, 1)
counter2_inc, _ = make_counter(100, 10)

print(counter1_inc())  # 1
print(counter1_inc())  # 2
print(counter1_inc())  # 3

print(counter2_inc())  # 110
print(counter2_inc())  # 120

counter1_reset()
print(counter1_inc())  # 1 (리셋됨)

# 클로저 활용: 데코레이터
def memoize(func: Callable) -> Callable:
    """결과를 캐시하는 클로저 기반 데코레이터"""
    cache = {}  # 클로저가 기억하는 변수

    def wrapper(*args):
        if args not in cache:
            cache[args] = func(*args)
        return cache[args]

    return wrapper

@memoize
def fibonacci(n: int) -> int:
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

print(fibonacci(30))  # 빠름! (캐시 사용)
```

---

## 5. 모나드 개념 (Monad)

### 핵심 아이디어

> "실패, 없음, 비동기 등의 부수 효과를 함수형으로 다루는 컨테이너 패턴"

```
모나드 = 값을 감싸는 컨테이너 + 체이닝 방법

비유:
  조립 라인 컨베이어 벨트
  ├── 상자(컨테이너) 안에 제품(값)이 있음
  ├── 각 단계(함수)는 상자를 받아 상자를 반환
  └── 실패하면 빈 상자가 계속 전달됨 (에러 전파 없음)
```

### Maybe 모나드 (Optional 처리)

```python
from typing import TypeVar, Generic, Callable, Optional

T = TypeVar('T')
R = TypeVar('R')

class Maybe(Generic[T]):
    """None을 안전하게 처리하는 모나드"""

    def __init__(self, value: Optional[T]):
        self._value = value

    @classmethod
    def of(cls, value: Optional[T]) -> "Maybe[T]":
        return cls(value)

    @classmethod
    def empty(cls) -> "Maybe[None]":
        return cls(None)

    def is_empty(self) -> bool:
        return self._value is None

    def map(self, func: Callable[[T], R]) -> "Maybe[R]":
        """값이 있으면 변환, 없으면 빈 Maybe 반환"""
        if self.is_empty():
            return Maybe.empty()
        return Maybe.of(func(self._value))

    def flat_map(self, func: Callable[[T], "Maybe[R]"]) -> "Maybe[R]":
        """값이 있으면 Maybe를 반환하는 함수 적용"""
        if self.is_empty():
            return Maybe.empty()
        return func(self._value)

    def get_or_else(self, default: T) -> T:
        """값이 있으면 반환, 없으면 기본값"""
        return self._value if not self.is_empty() else default

    def __repr__(self) -> str:
        return f"Maybe({self._value})" if not self.is_empty() else "Maybe(empty)"

# 사용 예시
def find_user(user_id: int) -> Maybe:
    users = {1: {"name": "홍길동", "dept_id": 10}}
    return Maybe.of(users.get(user_id))

def find_department(dept_id: int) -> Maybe:
    depts = {10: {"name": "개발팀", "budget": 1000000}}
    return Maybe.of(depts.get(dept_id))

def get_budget(dept: dict) -> int:
    return dept["budget"]

# 체이닝: None 체크 없이 안전한 처리
budget = (
    find_user(1)
    .flat_map(lambda user: find_department(user["dept_id"]))
    .map(get_budget)
    .get_or_else(0)
)
print(f"예산: {budget}")  # 예산: 1000000

# 존재하지 않는 유저
budget2 = (
    find_user(999)      # 없는 유저 → Maybe(empty)
    .flat_map(lambda user: find_department(user["dept_id"]))  # 건너뜀
    .map(get_budget)    # 건너뜀
    .get_or_else(0)     # 기본값 반환
)
print(f"예산: {budget2}")  # 예산: 0 (중간에 None 체크 없음!)

# 기존 방식과 비교
def get_budget_imperative(user_id: int) -> int:
    user = users.get(user_id)           # None 체크 1
    if user is None:
        return 0
    dept = depts.get(user["dept_id"])   # None 체크 2
    if dept is None:
        return 0
    return dept["budget"]
```

---

## 6. FP vs OOP

```
┌──────────────────────────────────────────────────────────────┐
│                    FP vs OOP 비교                            │
├──────────────────────┬───────────────────────────────────────┤
│          FP          │              OOP                      │
├──────────────────────┼───────────────────────────────────────┤
│ 데이터: 불변          │ 데이터: 가변 (상태)                   │
├──────────────────────┼───────────────────────────────────────┤
│ 핵심: 함수 합성       │ 핵심: 객체 협력                       │
├──────────────────────┼───────────────────────────────────────┤
│ 부수 효과 최소화      │ 부수 효과 허용 (상태 변경)             │
├──────────────────────┼───────────────────────────────────────┤
│ "무엇을" (선언형)     │ "어떻게" (명령형)                     │
├──────────────────────┼───────────────────────────────────────┤
│ 병렬화 쉬움           │ 공유 상태 → 동기화 필요               │
├──────────────────────┼───────────────────────────────────────┤
│ 테스트: 쉬움          │ 테스트: 상태 설정 필요                 │
├──────────────────────┼───────────────────────────────────────┤
│ 적합: 데이터 변환,    │ 적합: 복잡한 도메인 모델링,            │
│       병렬 처리,      │       UI 컴포넌트, 시뮬레이션          │
│       수학적 연산     │                                       │
└──────────────────────┴───────────────────────────────────────┘

현실:
  대부분의 현대 언어는 FP + OOP를 혼합 사용
  Python: 둘 다 지원 (multiparadigm)
  Scala: FP + OOP 강력하게 결합
  Haskell: 순수 FP
```

---

## Python에서의 FP 실전

```python
from functools import reduce
from typing import Callable, TypeVar

# 파이프라인 패턴 (함수 합성)
def pipe(*funcs: Callable) -> Callable:
    """여러 함수를 연결해서 파이프라인 생성"""
    return reduce(lambda f, g: lambda x: g(f(x)), funcs)

# 변환 함수들 (모두 순수 함수)
def remove_nulls(items: list) -> list:
    return [x for x in items if x is not None]

def to_upper(items: list) -> list:
    return [x.upper() for x in items]

def sort_alphabetically(items: list) -> list:
    return sorted(items)

def take_first(n: int) -> Callable:
    return lambda items: items[:n]

# 파이프라인 구성
process = pipe(
    remove_nulls,
    to_upper,
    sort_alphabetically,
    take_first(3),
)

data = ["banana", None, "apple", "cherry", None, "date", "elderberry"]
result = process(data)
print(result)  # ['APPLE', 'BANANA', 'CHERRY']
```

---

## 정리

```
┌─────────────────────────────────────────────────────────────┐
│                함수형 프로그래밍 핵심 요약                   │
├────────────────────────┬────────────────────────────────────┤
│ 순수 함수               │ 같은 입력 → 같은 출력, 부수 효과 없음│
│ 불변성                  │ 데이터 변경 대신 새 데이터 반환      │
│ 고차 함수               │ 함수를 인수/반환값으로 사용          │
│ map/filter/reduce       │ 컬렉션을 함수형으로 처리            │
│ 클로저                  │ 함수가 외부 환경을 기억             │
│ 모나드                  │ None/에러 등 부수 효과를 안전하게    │
└────────────────────────┴────────────────────────────────────┘
```

---

## 더 공부할 주제

1. **Haskell**: 순수 함수형 언어로 FP 개념 완전 체험
2. **Python functools**: `partial`, `lru_cache`, `reduce` 심화
3. **RxPY**: 반응형 프로그래밍 (FP + 비동기 이벤트 스트림)
