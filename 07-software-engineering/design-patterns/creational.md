# 생성 패턴 (Creational Patterns)

> "객체를 어떻게 만들 것인가?"에 대한 검증된 해결책입니다.

---

## 왜 생성 패턴이 필요한가?

```python
# 직접 생성의 문제점

# 문제 1: 어떤 클래스를 생성할지 조건마다 다름
if shape_type == "circle":
    shape = Circle(radius)
elif shape_type == "square":
    shape = Square(side)
# → 새 도형 추가마다 이 코드를 수정해야 함! (OCP 위반)

# 문제 2: 복잡한 객체 생성 과정이 여기저기 중복
db = Database()
db.host = "localhost"
db.port = 5432
db.pool_size = 10
# → 같은 코드가 여러 곳에 반복됨! (DRY 위반)

# 문제 3: 전역 상태가 필요한데 객체가 여러 개 생성됨
config = Config()  # 파일에서 읽어야 하는데 매번 새로 읽음?
```

생성 패턴은 이런 문제를 해결합니다.

---

## 1. 싱글톤 패턴 (Singleton Pattern)

### 핵심 아이디어

> "어떤 클래스의 인스턴스가 오직 하나만 존재하도록 보장한다"

### 실생활 비유

```
대통령 = 싱글톤
- 한 나라에 대통령은 한 명
- 누가 "대통령"을 부르든 동일한 한 사람
- 임의로 새 대통령을 만들 수 없음
```

### 구조 다이어그램

```
┌─────────────────────────────────────────────────┐
│               Singleton                         │
├─────────────────────────────────────────────────┤
│ - _instance: Singleton = None  (클래스 변수)    │
├─────────────────────────────────────────────────┤
│ - __init__()                (private!)          │
│ + get_instance() -> Singleton  (static method)  │
└─────────────────────────────────────────────────┘

get_instance() 로직:
  if _instance is None:
      _instance = new Singleton()
  return _instance
```

### Python 코드 예시

```python
class DatabaseConnection:
    """
    데이터베이스 연결 싱글톤.
    애플리케이션 전체에서 하나의 연결만 사용.
    """
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            # 실제 초기화는 처음 한 번만 실행됨
            cls._instance._initialize()
        return cls._instance

    def _initialize(self):
        self.host = "localhost"
        self.port = 5432
        self.connection = self._connect()
        print("DB 연결 생성됨 (최초 1회)")

    def _connect(self):
        return f"Connection({self.host}:{self.port})"

    def query(self, sql: str):
        return f"Query: {sql} on {self.connection}"


# 사용 예시
db1 = DatabaseConnection()
db2 = DatabaseConnection()

print(db1 is db2)    # True - 같은 객체!
print(id(db1))       # 140234567890
print(id(db2))       # 140234567890 (동일!)

db1.query("SELECT * FROM users")
```

### 언제 사용하는가?

```
적합한 경우:
  - 설정 (Configuration) 객체
  - 로거 (Logger)
  - 데이터베이스 연결 풀 (Connection Pool)
  - 캐시 (Cache)

주의할 점:
  - 전역 상태 → 테스트 어려움
  - 멀티스레드 환경에서 동기화 필요
  - 과도한 사용은 안티패턴
```

---

## 2. 팩토리 메서드 패턴 (Factory Method Pattern)

### 핵심 아이디어

> "객체 생성을 서브클래스에 위임한다. 부모는 인터페이스만 정의."

### 실생활 비유

```
채용 대행사 = 팩토리 메서드
- 회사는 "개발자 1명 구해줘"라고만 말함
- 대행사가 구체적으로 어떤 개발자를 구할지 결정
- 회사는 어떻게 구하는지 몰라도 됨 (관심사 분리)
```

### 구조 다이어그램

```
┌─────────────────────────────┐
│       Creator (추상)         │
│  + create_transport()       │  ← 팩토리 메서드 (서브클래스가 구현)
│  + plan_delivery()          │  ← 이 메서드에서 create_transport() 사용
└──────────────┬──────────────┘
               │ 상속
    ┌──────────┴──────────┐
    │                     │
┌───┴──────────┐  ┌───────┴──────────┐
│ TruckCreator │  │ ShipCreator      │
│ create() →   │  │ create() →       │
│   new Truck()│  │   new Ship()     │
└──────────────┘  └──────────────────┘

┌─────────────────────────────┐
│       Transport (인터페이스) │
│  + deliver()                │
└──────────┬──────────────────┘
           │ 구현
    ┌──────┴──────┐
    │             │
┌───┴───┐     ┌───┴───┐
│ Truck │     │ Ship  │
│deliver│     │deliver│
└───────┘     └───────┘
```

### Python 코드 예시

```python
from abc import ABC, abstractmethod

# 제품(Product) 인터페이스
class Notification(ABC):
    @abstractmethod
    def send(self, message: str) -> str:
        pass

# 구체 제품들
class EmailNotification(Notification):
    def __init__(self, email: str):
        self.email = email

    def send(self, message: str) -> str:
        return f"이메일 전송: {self.email} → {message}"

class SMSNotification(Notification):
    def __init__(self, phone: str):
        self.phone = phone

    def send(self, message: str) -> str:
        return f"SMS 전송: {self.phone} → {message}"

class PushNotification(Notification):
    def __init__(self, device_token: str):
        self.device_token = device_token

    def send(self, message: str) -> str:
        return f"푸시 전송: {self.device_token} → {message}"

# Creator(생성자) - 팩토리 메서드 정의
class NotificationService(ABC):
    @abstractmethod
    def create_notification(self, target: str) -> Notification:
        """팩토리 메서드: 서브클래스가 구현"""
        pass

    def notify(self, target: str, message: str) -> str:
        """공통 로직: 생성은 서브클래스에 위임"""
        notification = self.create_notification(target)
        return notification.send(message)

# 구체 Creator들
class EmailService(NotificationService):
    def create_notification(self, target: str) -> Notification:
        return EmailNotification(target)

class SMSService(NotificationService):
    def create_notification(self, target: str) -> Notification:
        return SMSNotification(target)

# 사용 예시
# TODO(human): 새로운 알림 타입 (Slack, Discord)을 직접 추가해보세요!
services = {
    "email": EmailService(),
    "sms": SMSService(),
}

service = services["email"]
print(service.notify("user@example.com", "주문 완료!"))
# 출력: 이메일 전송: user@example.com → 주문 완료!
```

---

## 3. 추상 팩토리 패턴 (Abstract Factory Pattern)

### 핵심 아이디어

> "연관된 객체들의 군(family)을 생성하는 인터페이스를 제공한다"

### 실생활 비유

```
가구 공장 = 추상 팩토리
- "모던 스타일 가구 세트 주세요" → 모던 의자 + 모던 소파 + 모던 테이블
- "클래식 스타일 가구 세트 주세요" → 클래식 의자 + 클래식 소파 + 클래식 테이블
- 스타일이 일관성 있게 맞춰짐! (팩토리 메서드는 제품 하나씩)
```

### 구조 다이어그램

```
┌──────────────────────────────────────────────────────────┐
│              AbstractUIFactory (인터페이스)               │
│  + create_button() → Button                              │
│  + create_checkbox() → Checkbox                          │
└───────────────────────────┬──────────────────────────────┘
                            │ 구현
              ┌─────────────┴──────────────┐
              │                            │
┌─────────────┴──────────┐  ┌─────────────┴──────────┐
│  WindowsUIFactory      │  │  MacUIFactory           │
│  create_button()       │  │  create_button()        │
│    → WindowsButton     │  │    → MacButton          │
│  create_checkbox()     │  │  create_checkbox()      │
│    → WindowsCheckbox   │  │    → MacCheckbox        │
└────────────────────────┘  └─────────────────────────┘
```

### Python 코드 예시

```python
from abc import ABC, abstractmethod

# 추상 제품들
class Button(ABC):
    @abstractmethod
    def render(self) -> str:
        pass

class Checkbox(ABC):
    @abstractmethod
    def render(self) -> str:
        pass

# 구체 제품: Windows 스타일
class WindowsButton(Button):
    def render(self) -> str:
        return "[Windows Button ▶]"

class WindowsCheckbox(Checkbox):
    def render(self) -> str:
        return "[x] Windows Checkbox"

# 구체 제품: Mac 스타일
class MacButton(Button):
    def render(self) -> str:
        return "(● Mac Button)"

class MacCheckbox(Checkbox):
    def render(self) -> str:
        return "(✓) Mac Checkbox"

# 추상 팩토리
class UIFactory(ABC):
    @abstractmethod
    def create_button(self) -> Button:
        pass

    @abstractmethod
    def create_checkbox(self) -> Checkbox:
        pass

# 구체 팩토리들
class WindowsUIFactory(UIFactory):
    def create_button(self) -> Button:
        return WindowsButton()

    def create_checkbox(self) -> Checkbox:
        return WindowsCheckbox()

class MacUIFactory(UIFactory):
    def create_button(self) -> Button:
        return MacButton()

    def create_checkbox(self) -> Checkbox:
        return MacCheckbox()

# 클라이언트 코드 (팩토리만 교체하면 전체 UI 스타일 변경!)
def render_ui(factory: UIFactory):
    button = factory.create_button()
    checkbox = factory.create_checkbox()
    print(button.render())
    print(checkbox.render())

# OS에 따라 팩토리 선택
import platform
factory = MacUIFactory() if platform.system() == "Darwin" else WindowsUIFactory()
render_ui(factory)
```

---

## 4. 빌더 패턴 (Builder Pattern)

### 핵심 아이디어

> "복잡한 객체 생성 과정을 단계별로 분리한다"

### 실생활 비유

```
버거 주문 = 빌더 패턴
- "번 → 패티 → 치즈 → 상추 → 소스" 순서로 조립
- 각 단계를 선택적으로 추가/제외 가능
- 완성된 버거(제품)를 최종적으로 받음

직접 생성의 문제:
  Burger(bun, patty, cheese, lettuce, tomato, sauce, pickles, onions)
  → 인수가 너무 많고 순서 혼동 위험!
```

### 구조 다이어그램

```
┌─────────────────────────┐      ┌─────────────────────────┐
│       Director          │ ────▶│       Builder           │
│ construct(builder)      │      │ + set_patty()           │
│                         │      │ + set_cheese()          │
└─────────────────────────┘      │ + set_sauce()           │
                                 │ + build() → Product     │
                                 └────────────┬────────────┘
                                              │ 구현
                              ┌───────────────┴──────────────┐
                              │                              │
                   ┌──────────┴───────┐          ┌──────────┴───────┐
                   │ BasicBurgerBuilder│          │ VeganBurgerBuilder│
                   └──────────────────┘          └──────────────────┘
```

### Python 코드 예시

```python
from dataclasses import dataclass, field
from typing import List, Optional

@dataclass
class Burger:
    """최종 제품 - 불변 객체"""
    bun: str
    patty: str
    cheese: Optional[str]
    vegetables: List[str]
    sauce: str

    def __str__(self) -> str:
        vegs = ", ".join(self.vegetables) if self.vegetables else "없음"
        cheese = self.cheese or "없음"
        return (
            f"[버거]\n"
            f"  번: {self.bun}\n"
            f"  패티: {self.patty}\n"
            f"  치즈: {cheese}\n"
            f"  채소: {vegs}\n"
            f"  소스: {self.sauce}"
        )

class BurgerBuilder:
    """빌더: 단계적으로 버거를 조립"""

    def __init__(self):
        self._bun = "세서미 번"         # 기본값
        self._patty = "비프 패티"       # 기본값
        self._cheese = None
        self._vegetables: List[str] = []
        self._sauce = "케첩"            # 기본값

    def bun(self, bun: str) -> "BurgerBuilder":
        self._bun = bun
        return self  # 메서드 체이닝을 위해 self 반환

    def patty(self, patty: str) -> "BurgerBuilder":
        self._patty = patty
        return self

    def cheese(self, cheese: str) -> "BurgerBuilder":
        self._cheese = cheese
        return self

    def add_vegetable(self, vegetable: str) -> "BurgerBuilder":
        self._vegetables.append(vegetable)
        return self

    def sauce(self, sauce: str) -> "BurgerBuilder":
        self._sauce = sauce
        return self

    def build(self) -> Burger:
        """최종 객체 생성"""
        return Burger(
            bun=self._bun,
            patty=self._patty,
            cheese=self._cheese,
            vegetables=list(self._vegetables),
            sauce=self._sauce,
        )

# 사용 예시: 메서드 체이닝으로 가독성 UP
classic_burger = (
    BurgerBuilder()
    .bun("세서미 번")
    .patty("비프 패티")
    .cheese("체다 치즈")
    .add_vegetable("양상추")
    .add_vegetable("토마토")
    .sauce("케첩")
    .build()
)

vegan_burger = (
    BurgerBuilder()
    .patty("콩 패티")
    .add_vegetable("아보카도")
    .add_vegetable("양파")
    .sauce("머스타드")
    .build()
)

print(classic_burger)
print()
print(vegan_burger)
```

---

## 5. 프로토타입 패턴 (Prototype Pattern)

### 핵심 아이디어

> "기존 객체를 복사(Clone)해서 새 객체를 만든다"

### 실생활 비유

```
복사기 = 프로토타입 패턴
- 원본 문서(프로토타입)를 복사해서 새 문서 생성
- 복사본을 수정해도 원본은 그대로
- 처음부터 만드는 것보다 빠름 (복잡한 초기화 과정 생략)
```

### 구조 다이어그램

```
┌────────────────────────────────┐
│          Prototype             │
│  + clone() → Prototype         │  ← 이 메서드가 핵심
└────────────────────────────────┘
                │ 구현
    ┌───────────┴───────────┐
    │                       │
┌───┴──────────┐   ┌────────┴──────────┐
│ ConcreteA    │   │ ConcreteB         │
│ clone()      │   │ clone()           │
│  → copy(self)│   │  → copy(self)     │
└──────────────┘   └───────────────────┘
```

### Python 코드 예시

```python
import copy
from typing import Dict, List

class GameCharacter:
    """게임 캐릭터 - 프로토타입"""

    def __init__(self, name: str, level: int, skills: List[str], stats: Dict[str, int]):
        self.name = name
        self.level = level
        self.skills = skills      # 리스트 (참조 타입!)
        self.stats = stats        # 딕셔너리 (참조 타입!)

    def clone(self) -> "GameCharacter":
        """깊은 복사(Deep Copy)로 완전히 독립적인 객체 생성"""
        return copy.deepcopy(self)

    def __str__(self) -> str:
        return (
            f"캐릭터: {self.name} (Lv.{self.level})\n"
            f"  스킬: {self.skills}\n"
            f"  스탯: {self.stats}"
        )

# 기본 캐릭터 템플릿 (프로토타입)
warrior_template = GameCharacter(
    name="전사 템플릿",
    level=1,
    skills=["검격", "방어"],
    stats={"hp": 100, "attack": 20, "defense": 15}
)

# 복사해서 개별 플레이어 캐릭터 생성
player1_char = warrior_template.clone()
player1_char.name = "플레이어1의 전사"
player1_char.skills.append("슬래시")  # 원본에 영향 없음

player2_char = warrior_template.clone()
player2_char.name = "플레이어2의 전사"
player2_char.stats["hp"] = 150       # 원본에 영향 없음

print(warrior_template)
print()
print(player1_char)    # 슬래시 스킬 있음
print()
print(player2_char)    # HP 150, 슬래시 스킬 없음
```

---

## 패턴 선택 가이드

```
┌──────────────────────────────────────────────────────────────┐
│                 어떤 패턴을 써야 할까?                       │
├──────────────────────┬───────────────────────────────────────┤
│ 상황                 │ 추천 패턴                             │
├──────────────────────┼───────────────────────────────────────┤
│ 전역 단일 인스턴스   │ Singleton                            │
│ 필요 (로거, 설정)    │                                       │
├──────────────────────┼───────────────────────────────────────┤
│ 어떤 클래스를 생성할 │ Factory Method                       │
│ 지 서브클래스에 맡김 │                                       │
├──────────────────────┼───────────────────────────────────────┤
│ 연관된 객체들을 함께 │ Abstract Factory                     │
│ 생성 (UI 테마 등)    │                                       │
├──────────────────────┼───────────────────────────────────────┤
│ 선택적 옵션이 많고   │ Builder                              │
│ 복잡한 객체 생성     │                                       │
├──────────────────────┼───────────────────────────────────────┤
│ 비슷한 객체를 많이   │ Prototype                            │
│ 만들어야 할 때       │                                       │
└──────────────────────┴───────────────────────────────────────┘
```

---

## 더 공부할 주제

1. **의존성 주입 (Dependency Injection)**: 팩토리 패턴의 현대적 발전형
2. **객체 풀 (Object Pool)**: 싱글톤의 변형, 여러 인스턴스를 재활용
3. **불변 객체 (Immutable Object)**: 빌더 패턴으로 생성 후 불변으로 유지
