# 객체지향 프로그래밍 (Object-Oriented Programming, OOP)

> "현실 세계의 개념을 객체로 모델링해서 소프트웨어를 구성하는 방식"

---

## OOP란 무엇인가?

```
절차지향 (Procedural):         객체지향 (OOP):

함수1() → 함수2() → 함수3()     객체A ←─ 메시지 ─→ 객체B
  데이터가 전역으로 흘러다님        각 객체가 자신의 데이터와
                                 행동을 캡슐화

비유:
  절차지향 = 공장의 컨베이어 벨트 (순서대로 처리)
  OOP      = 전문가들의 팀 (각자 역할을 맡아 협력)
```

---

## 1. 클래스 vs 객체 (Class vs Object)

```
클래스 (Class) = 설계도 / 틀
객체 (Object)  = 설계도로 만든 실제 물건 (인스턴스)

비유:
  붕어빵 틀  (클래스)    →   붕어빵 1개, 붕어빵 2개, 붕어빵 3개 (객체)
  자동차 설계도 (클래스) →   내 차, 네 차, 빨간 차 (객체)

  Dog 클래스:                 Dog 객체들:
  ┌────────────────────┐      ┌─────────────────┐
  │ 속성:              │      │ 이름: "멍멍이"   │
  │   이름: str        │  →   │ 나이: 3         │
  │   나이: int        │      │ bark() 가능     │
  │ 행동:              │      └─────────────────┘
  │   bark()           │
  │   eat()            │      ┌─────────────────┐
  └────────────────────┘      │ 이름: "초코"     │
                          →   │ 나이: 5         │
                              │ bark() 가능     │
                              └─────────────────┘
```

```python
class Dog:
    # 클래스 변수 (모든 인스턴스가 공유)
    species = "Canis lupus familiaris"

    def __init__(self, name: str, age: int):
        # 인스턴스 변수 (각 객체만의 데이터)
        self.name = name
        self.age = age

    def bark(self) -> str:
        return f"{self.name}: 왈왈!"

    def eat(self, food: str) -> str:
        return f"{self.name}이 {food}를 먹습니다"

# 클래스 → 객체 생성 (인스턴스화, Instantiation)
dog1 = Dog("멍멍이", 3)
dog2 = Dog("초코", 5)

print(dog1.bark())   # 멍멍이: 왈왈!
print(dog2.bark())   # 초코: 왈왈!
print(Dog.species)   # 공통: Canis lupus familiaris
```

---

## 2. OOP 4대 특성

### 특성 1: 캡슐화 (Encapsulation)

> "데이터와 행동을 하나로 묶고, 내부를 숨긴다"

```
외부에서 보이는 것 (Public):       내부에서만 (Private):
  ┌───────────────────────────┐     ┌───────────────────────┐
  │   deposit()               │     │   _balance            │
  │   withdraw()              │     │   _transaction_log    │
  │   get_balance()           │     │   _validate()         │
  └───────────────────────────┘     └───────────────────────┘

캡슐화의 장점:
  1. 내부 구현 변경 → 외부 코드 영향 없음
  2. 잘못된 접근 방지 (직접 balance 수정 불가)
  3. 유지보수 용이

비유: ATM기
  사용자: 카드 넣기, 버튼 누르기 (Public 인터페이스)
  내부:   암호화, 네트워크 통신 (Private 구현)
```

```python
class BankAccount:
    def __init__(self, owner: str, initial_balance: float = 0):
        self._owner = owner
        self._balance = initial_balance  # _ prefix = 관례적 private
        self.__transaction_log = []       # __ prefix = name mangling (강한 private)

    def deposit(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("입금액은 0보다 커야 합니다")
        self._balance += amount
        self.__transaction_log.append(f"입금: +{amount}")

    def withdraw(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("출금액은 0보다 커야 합니다")
        if amount > self._balance:
            raise ValueError("잔액 부족")
        self._balance -= amount
        self.__transaction_log.append(f"출금: -{amount}")

    @property
    def balance(self) -> float:
        """읽기 전용 프로퍼티 (getter만 있음)"""
        return self._balance

    def get_history(self) -> list:
        return list(self.__transaction_log)  # 복사본 반환

account = BankAccount("홍길동", 1000)
account.deposit(500)
account.withdraw(200)
print(f"잔액: {account.balance}")  # 1300
# account._balance = 99999  # 가능하지만 관례 위반!
```

---

### 특성 2: 상속 (Inheritance)

> "기존 클래스의 속성과 행동을 새 클래스가 물려받는다"

```
Animal (부모)              Dog (자식)           Cat (자식)
┌──────────────┐          ┌──────────────┐    ┌──────────────┐
│ name         │          │ name     (상속)   │ name     (상속)
│ age          │ ────────▶│ age      (상속)   │ age      (상속)
│ eat()        │          │ eat()    (상속)   │ eat()    (상속)
│ sleep()      │          │ sleep()  (상속)   │ sleep()  (상속)
└──────────────┘          │ bark()   (추가)   │ meow()   (추가)
                          │ fetch()  (추가)   └──────────────┘
                          └──────────────┘

IS-A 관계: Dog IS-A Animal (개는 동물이다) ← 상속이 적합
HAS-A 관계: Car HAS-A Engine (차는 엔진을 가진다) ← 합성이 적합
```

```python
class Animal:
    def __init__(self, name: str, age: int):
        self.name = name
        self.age = age

    def eat(self, food: str) -> str:
        return f"{self.name}이 {food}를 먹습니다"

    def describe(self) -> str:
        return f"{self.name} (나이: {self.age})"

class Dog(Animal):
    def __init__(self, name: str, age: int, breed: str):
        super().__init__(name, age)  # 부모 초기화
        self.breed = breed

    def bark(self) -> str:
        return f"{self.name}: 왈왈!"

    def describe(self) -> str:  # 오버라이드 (재정의)
        return f"{super().describe()}, 품종: {self.breed}"

class GoldenRetriever(Dog):
    def fetch(self, item: str) -> str:
        return f"{self.name}이 {item}를 물어왔습니다!"

dog = GoldenRetriever("골디", 2, "골든 리트리버")
print(dog.eat("사료"))        # 부모(Animal)에서 상속
print(dog.bark())             # 부모(Dog)에서 상속
print(dog.fetch("공"))        # 자신의 메서드
print(dog.describe())         # 오버라이드된 메서드
```

---

### 특성 3: 다형성 (Polymorphism)

> "같은 인터페이스로 서로 다른 타입의 객체를 다룰 수 있다"

```
비유: 도형의 넓이 계산

  shape.area() 호출

  shape이 원이면   → 파이 × 반지름²
  shape이 사각형이면 → 가로 × 세로
  shape이 삼각형이면 → (밑변 × 높이) / 2

  호출하는 쪽은 어떤 도형인지 몰라도 됨!
  → 새 도형 추가 시 기존 코드 수정 불필요
```

```python
from abc import ABC, abstractmethod
import math

class Shape(ABC):
    @abstractmethod
    def area(self) -> float:
        pass

    @abstractmethod
    def perimeter(self) -> float:
        pass

    def describe(self) -> str:
        return f"{self.__class__.__name__}: 넓이={self.area():.2f}, 둘레={self.perimeter():.2f}"

class Circle(Shape):
    def __init__(self, radius: float):
        self.radius = radius

    def area(self) -> float:
        return math.pi * self.radius ** 2

    def perimeter(self) -> float:
        return 2 * math.pi * self.radius

class Rectangle(Shape):
    def __init__(self, width: float, height: float):
        self.width = width
        self.height = height

    def area(self) -> float:
        return self.width * self.height

    def perimeter(self) -> float:
        return 2 * (self.width + self.height)

class Triangle(Shape):
    def __init__(self, a: float, b: float, c: float):
        self.a, self.b, self.c = a, b, c

    def area(self) -> float:
        s = (self.a + self.b + self.c) / 2
        return math.sqrt(s * (s - self.a) * (s - self.b) * (s - self.c))

    def perimeter(self) -> float:
        return self.a + self.b + self.c

# 다형성: 같은 코드로 다른 타입 처리
shapes: list[Shape] = [Circle(5), Rectangle(4, 6), Triangle(3, 4, 5)]

print("=== 모든 도형의 정보 ===")
for shape in shapes:
    print(shape.describe())  # 각자 다른 구현이 호출됨

total_area = sum(s.area() for s in shapes)
print(f"\n총 넓이: {total_area:.2f}")
```

---

### 특성 4: 추상화 (Abstraction)

> "복잡한 내부를 숨기고, 필요한 것만 노출한다"

```
추상화 = "무엇을 하는가"만 정의, "어떻게 하는가"는 숨김

비유:
  자동차 운전
    추상화된 인터페이스: 핸들, 엑셀, 브레이크
    숨겨진 구현:         엔진 내연기관, 유압 브레이크 시스템, ...

추상 클래스 vs 인터페이스 (Python에서의 비교):

  추상 클래스 (Abstract Class):
    - 일부 구현 포함 가능
    - 단일 상속만 가능
    - "IS-A" 관계

  인터페이스 (Interface, Python은 ABC 또는 Protocol):
    - 구현 없음 (메서드 시그니처만)
    - 다중 구현 가능
    - "CAN-DO" 관계
```

```python
from abc import ABC, abstractmethod
from typing import Protocol

# 추상 클래스 방식 (일부 구현 있음)
class AbstractAnimal(ABC):
    def __init__(self, name: str):
        self.name = name

    @abstractmethod
    def speak(self) -> str:
        """서브클래스가 반드시 구현해야 함"""
        pass

    def breathe(self) -> str:
        return f"{self.name}이 숨을 쉽니다"  # 기본 구현 있음

# Protocol 방식 (인터페이스, 덕 타이핑)
class Drawable(Protocol):
    def draw(self) -> str:
        ...

    def resize(self, factor: float) -> None:
        ...

# Protocol은 명시적 상속 없이도 구현 가능 (덕 타이핑)
class Circle:
    def __init__(self, radius: float):
        self.radius = radius

    def draw(self) -> str:
        return f"○ (반지름 {self.radius})"

    def resize(self, factor: float) -> None:
        self.radius *= factor

def render(shape: Drawable) -> None:  # Drawable 타입으로 받지만
    print(shape.draw())               # 실제 상속 없어도 동작 (덕 타이핑)

circle = Circle(5)
render(circle)  # Circle이 Drawable을 명시적으로 상속 안 했지만 작동!
```

---

## 3. SOLID 원칙

좋은 OOP 설계를 위한 5가지 원칙입니다.

```
S - Single Responsibility Principle (단일 책임)
O - Open/Closed Principle (개방-폐쇄)
L - Liskov Substitution Principle (리스코프 치환)
I - Interface Segregation Principle (인터페이스 분리)
D - Dependency Inversion Principle (의존성 역전)
```

### S - 단일 책임 원칙 (SRP)

> "클래스는 하나의 이유로만 변경되어야 한다"

```python
# 나쁜 예: 하나의 클래스가 너무 많은 책임
class UserManager:
    def create_user(self, data): ...
    def validate_email(self, email): ...   # 유효성 검사
    def save_to_database(self, user): ...  # DB 저장
    def send_welcome_email(self, user): ...  # 이메일 전송
    def generate_pdf_report(self, user): ...  # PDF 생성

# 좋은 예: 각 클래스가 하나의 책임
class UserValidator:
    def validate_email(self, email: str) -> bool: ...

class UserRepository:
    def save(self, user: dict) -> None: ...

class EmailService:
    def send_welcome(self, user: dict) -> None: ...

class UserService:
    def __init__(self, validator, repository, email_service):
        self._validator = validator
        self._repo = repository
        self._email = email_service

    def create_user(self, data: dict) -> None:
        self._validator.validate_email(data["email"])
        self._repo.save(data)
        self._email.send_welcome(data)
```

### O - 개방-폐쇄 원칙 (OCP)

> "확장에는 열려 있고, 수정에는 닫혀 있어야 한다"

```python
# 나쁜 예: 새 할인 추가 시 기존 코드 수정 필요
def calculate_discount(price: float, customer_type: str) -> float:
    if customer_type == "vip":
        return price * 0.8
    elif customer_type == "member":
        return price * 0.9
    # 새 타입 추가 시 여기를 수정해야 함!

# 좋은 예: 새 할인 클래스만 추가 (기존 코드 수정 없음)
from abc import ABC, abstractmethod

class DiscountPolicy(ABC):
    @abstractmethod
    def apply(self, price: float) -> float:
        pass

class VIPDiscount(DiscountPolicy):
    def apply(self, price: float) -> float:
        return price * 0.8

class MemberDiscount(DiscountPolicy):
    def apply(self, price: float) -> float:
        return price * 0.9

class StudentDiscount(DiscountPolicy):  # 새 클래스만 추가!
    def apply(self, price: float) -> float:
        return price * 0.85

def calculate_discount(price: float, policy: DiscountPolicy) -> float:
    return policy.apply(price)
```

### L - 리스코프 치환 원칙 (LSP)

> "자식 클래스는 부모 클래스를 완전히 대체할 수 있어야 한다"

```python
# 나쁜 예: 정사각형은 직사각형의 자식? LSP 위반!
class Rectangle:
    def __init__(self, width: float, height: float):
        self._width = width
        self._height = height

    def set_width(self, w: float) -> None: self._width = w
    def set_height(self, h: float) -> None: self._height = h
    def area(self) -> float: return self._width * self._height

class Square(Rectangle):
    def set_width(self, w: float) -> None:
        self._width = w
        self._height = w  # 정사각형은 w=h 유지

    def set_height(self, h: float) -> None:
        self._width = h
        self._height = h

# 이 함수가 Square로 Rectangle을 대체하면 기대와 다른 동작!
def test_rectangle(rect: Rectangle):
    rect.set_width(5)
    rect.set_height(3)
    assert rect.area() == 15  # Square면 9가 됨! LSP 위반
```

### I - 인터페이스 분리 원칙 (ISP)

> "클라이언트가 사용하지 않는 인터페이스에 의존하지 않아야 한다"

```python
# 나쁜 예: 하나의 거대한 인터페이스
class Animal(ABC):
    @abstractmethod
    def eat(self): pass
    @abstractmethod
    def fly(self): pass    # 모든 동물이 날지 않음!
    @abstractmethod
    def swim(self): pass   # 모든 동물이 수영하지 않음!

# 좋은 예: 작은 인터페이스로 분리
class Eater(Protocol):
    def eat(self) -> None: ...

class Flyer(Protocol):
    def fly(self) -> None: ...

class Swimmer(Protocol):
    def swim(self) -> None: ...

class Duck:  # 오리는 먹고, 날고, 수영 모두 가능
    def eat(self) -> None: print("오리 먹기")
    def fly(self) -> None: print("오리 날기")
    def swim(self) -> None: print("오리 수영")

class Dog:   # 개는 먹고 수영만
    def eat(self) -> None: print("개 먹기")
    def swim(self) -> None: print("개 수영")
```

### D - 의존성 역전 원칙 (DIP)

> "고수준 모듈이 저수준 모듈에 의존하지 말고, 둘 다 추상화에 의존해야 한다"

```python
# 나쁜 예: 고수준이 저수준에 직접 의존
class MySQLDatabase:
    def save(self, data): print(f"MySQL에 저장: {data}")

class OrderService:
    def __init__(self):
        self._db = MySQLDatabase()  # 직접 의존! MySQL 교체 불가

# 좋은 예: 추상화에 의존
class Database(ABC):
    @abstractmethod
    def save(self, data: dict) -> None:
        pass

class MySQLDatabase(Database):
    def save(self, data: dict) -> None:
        print(f"MySQL에 저장: {data}")

class MongoDatabase(Database):
    def save(self, data: dict) -> None:
        print(f"MongoDB에 저장: {data}")

class OrderService:
    def __init__(self, db: Database):  # 추상화에 의존
        self._db = db

    def create_order(self, order: dict) -> None:
        self._db.save(order)  # 어떤 DB든 교체 가능!

# 의존성 주입 (DI)
service = OrderService(MySQLDatabase())   # MySQL 사용
service = OrderService(MongoDatabase())   # MongoDB로 교체 (코드 변경 없음!)
```

---

## 4. 합성 vs 상속 (Composition vs Inheritance)

```
상속 (Inheritance):
  장점: 코드 재사용, IS-A 관계에 자연스러움
  단점: 강한 결합, 변경에 취약, 다이아몬드 문제

합성 (Composition, HAS-A):
  장점: 유연한 설계, 런타임에 교체 가능, 느슨한 결합
  단점: 더 많은 코드 필요

원칙: "상속보다 합성을 우선하라 (Favor Composition over Inheritance)"
```

```python
# 상속으로 구현 (문제 있음)
class Bird:
    def fly(self): print("날기")
    def eat(self): print("먹기")

class Penguin(Bird):
    def fly(self):  # 펭귄은 못 날아! 강제로 오버라이드
        raise NotImplementedError("펭귄은 날 수 없습니다")

# 합성으로 구현 (더 유연함)
class FlyBehavior(Protocol):
    def fly(self) -> None: ...

class CanFly:
    def fly(self) -> None: print("날개로 납니다")

class CannotFly:
    def fly(self) -> None: print("날지 못합니다")

class Bird:
    def __init__(self, name: str, fly_behavior: FlyBehavior):
        self.name = name
        self._fly_behavior = fly_behavior

    def fly(self) -> None:
        self._fly_behavior.fly()

    def eat(self) -> None:
        print(f"{self.name}이 먹습니다")

eagle = Bird("독수리", CanFly())
penguin = Bird("펭귄", CannotFly())

eagle.fly()    # 날개로 납니다
penguin.fly()  # 날지 못합니다
```

---

## 정리

```
┌─────────────────────────────────────────────────────────────┐
│                   OOP 핵심 요약                             │
├────────────────────────┬────────────────────────────────────┤
│ 캡슐화                  │ 데이터+행동 묶기, 내부 숨기기       │
│ 상속                    │ 부모 → 자식, IS-A 관계              │
│ 다형성                  │ 같은 인터페이스, 다른 구현           │
│ 추상화                  │ 무엇을 정의, 어떻게는 숨김           │
├────────────────────────┼────────────────────────────────────┤
│ SRP                     │ 클래스 = 하나의 책임                 │
│ OCP                     │ 확장 열림, 수정 닫힘                │
│ LSP                     │ 자식이 부모를 대체 가능              │
│ ISP                     │ 작은 인터페이스로 분리               │
│ DIP                     │ 추상화에 의존                        │
└────────────────────────┴────────────────────────────────────┘
```

---

## 더 공부할 주제

1. **디자인 패턴**: SOLID를 실제로 적용한 사례
2. **도메인 주도 설계 (DDD)**: OOP를 비즈니스 도메인에 적용
3. **파이썬의 덕 타이핑**: 명시적 상속 없는 다형성
