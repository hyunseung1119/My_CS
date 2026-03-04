# 행동 패턴 (Behavioral Patterns)

> "객체들이 어떻게 서로 협력하고 책임을 분배할 것인가?"

---

## 행동 패턴이란?

```
생성 패턴: 어떻게 만드는가?
구조 패턴: 어떻게 연결하는가?
행동 패턴: 어떻게 협력하는가?

비유: 회사 조직도(구조)와 달리,
      실제 업무 프로세스(행동)를 어떻게 설계하는가?
```

---

## 1. 옵서버 패턴 (Observer Pattern)

### 핵심 아이디어

> "한 객체의 상태 변화를 여러 객체에게 자동으로 알린다"

### 실생활 비유

```
유튜브 구독 = 옵서버 패턴

  채널 (Subject/Observable)
    - 새 영상 업로드 시 구독자들에게 알림

  구독자 (Observer)
    - 알림을 받으면 각자 다른 행동
    - 구독자 1: 이메일 알림 확인
    - 구독자 2: 앱 푸시 알림 확인
    - 구독자 3: 바로 영상 시청

  채널은 구독자가 몇 명인지, 어떻게 반응하는지 몰라도 됨!
```

### 구조 다이어그램

```
┌──────────────────────────────────┐
│          Subject (Observable)    │
│  - observers: List[Observer]     │
│  + subscribe(observer)           │
│  + unsubscribe(observer)         │
│  + notify()  ←── 상태 변화 시 호출│
└──────────────────────────────────┘
                │ notify() 호출
    ┌───────────┼───────────┐
    │           │           │
┌───┴───┐  ┌───┴───┐  ┌───┴───┐
│ Obs1  │  │ Obs2  │  │ Obs3  │
│update │  │update │  │update │
└───────┘  └───────┘  └───────┘
```

### Python 코드 예시

```python
from abc import ABC, abstractmethod
from typing import List, Any

# Observer 인터페이스
class Observer(ABC):
    @abstractmethod
    def update(self, event_data: Any) -> None:
        pass

# Subject (Observable)
class EventEmitter:
    def __init__(self):
        self._observers: List[Observer] = []

    def subscribe(self, observer: Observer) -> None:
        self._observers.append(observer)
        print(f"  [{observer.__class__.__name__}] 구독 등록")

    def unsubscribe(self, observer: Observer) -> None:
        self._observers.remove(observer)

    def _notify(self, event_data: Any) -> None:
        for observer in self._observers:
            observer.update(event_data)

# 구체 Subject: 쇼핑몰 주문 시스템
class OrderSystem(EventEmitter):
    def place_order(self, order_info: dict) -> None:
        print(f"\n주문 접수: {order_info['product']}")
        self._notify(order_info)  # 모든 옵서버에게 알림

# 구체 옵서버들
class EmailNotifier(Observer):
    def update(self, event_data: Any) -> None:
        print(f"  [이메일] '{event_data['product']}' 주문 확인 메일 발송 → {event_data['email']}")

class InventoryManager(Observer):
    def update(self, event_data: Any) -> None:
        print(f"  [재고] '{event_data['product']}' 재고 1개 감소")

class AnalyticsTracker(Observer):
    def update(self, event_data: Any) -> None:
        print(f"  [분석] 주문 이벤트 기록: {event_data['product']}")

# 사용 예시
order_system = OrderSystem()
order_system.subscribe(EmailNotifier())
order_system.subscribe(InventoryManager())
order_system.subscribe(AnalyticsTracker())

order_system.place_order({
    "product": "MacBook Pro",
    "email": "user@example.com",
    "quantity": 1,
})
# 주문 접수: MacBook Pro
#   [이메일] 'MacBook Pro' 주문 확인 메일 발송 → user@example.com
#   [재고] 'MacBook Pro' 재고 1개 감소
#   [분석] 주문 이벤트 기록: MacBook Pro
```

---

## 2. 전략 패턴 (Strategy Pattern)

### 핵심 아이디어

> "알고리즘(전략)을 캡슐화하고 런타임에 교체 가능하게 한다"

### 실생활 비유

```
길 찾기 앱 = 전략 패턴

  목적지: 서울역

  전략 1: 자동차 경로  → 30분, 주차비 5000원
  전략 2: 대중교통    → 45분, 무료
  전략 3: 자전거      → 25분, 운동됨
  전략 4: 도보        → 2시간

  앱은 어떤 전략이든 동일하게 "경로 계산" 요청
  → 전략만 바꾸면 알고리즘이 교체됨
```

### 구조 다이어그램

```
┌──────────────────────────┐
│         Context          │
│  - strategy: Strategy    │  ← 전략을 보유
│  + set_strategy()        │
│  + execute()             │  ← strategy.execute() 호출
└──────────────────────────┘
                │
         ┌──────┴───────────────────────┐
         │        Strategy (인터페이스)   │
         │  + execute(data)             │
         └──────┬────────────────────────┘
                │ 구현
    ┌───────────┼─────────────┐
    │           │             │
┌───┴────┐  ┌───┴────┐  ┌────┴───┐
│Strat A │  │Strat B │  │Strat C │
└────────┘  └────────┘  └────────┘
```

### Python 코드 예시

```python
from abc import ABC, abstractmethod
from typing import List

# 전략 인터페이스
class SortStrategy(ABC):
    @abstractmethod
    def sort(self, data: List[int]) -> List[int]:
        pass

# 구체 전략들
class BubbleSortStrategy(SortStrategy):
    def sort(self, data: List[int]) -> List[int]:
        arr = list(data)
        n = len(arr)
        for i in range(n):
            for j in range(0, n - i - 1):
                if arr[j] > arr[j + 1]:
                    arr[j], arr[j + 1] = arr[j + 1], arr[j]
        print(f"  버블 정렬 사용 (소규모에 적합)")
        return arr

class QuickSortStrategy(SortStrategy):
    def sort(self, data: List[int]) -> List[int]:
        arr = list(data)
        if len(arr) <= 1:
            return arr
        pivot = arr[len(arr) // 2]
        left = [x for x in arr if x < pivot]
        mid = [x for x in arr if x == pivot]
        right = [x for x in arr if x > pivot]
        print(f"  퀵 정렬 사용 (대규모에 적합)")
        return self.sort(left) + mid + self.sort(right)

class TimSortStrategy(SortStrategy):
    def sort(self, data: List[int]) -> List[int]:
        print(f"  팀 정렬 사용 (Python 내장, 실무에서 사용)")
        return sorted(data)  # Python의 sorted()가 TimSort 사용

# 컨텍스트: 데이터 크기에 따라 전략 선택
class DataSorter:
    def __init__(self):
        self._strategy: SortStrategy = TimSortStrategy()  # 기본 전략

    def set_strategy(self, strategy: SortStrategy) -> None:
        self._strategy = strategy

    def sort(self, data: List[int]) -> List[int]:
        return self._strategy.sort(data)

    def auto_sort(self, data: List[int]) -> List[int]:
        """데이터 크기에 따라 자동으로 전략 선택"""
        if len(data) < 10:
            self.set_strategy(BubbleSortStrategy())
        elif len(data) < 1000:
            self.set_strategy(QuickSortStrategy())
        else:
            self.set_strategy(TimSortStrategy())
        return self.sort(data)

# 사용 예시
sorter = DataSorter()
small_data = [5, 3, 8, 1, 9, 2]
print(f"입력: {small_data}")
result = sorter.auto_sort(small_data)
print(f"출력: {result}")
```

---

## 3. 커맨드 패턴 (Command Pattern)

### 핵심 아이디어

> "요청(명령)을 객체로 캡슐화한다. 실행 취소(Undo), 큐, 로깅이 가능해진다."

### 실생활 비유

```
레스토랑 주문서 = 커맨드 패턴

  손님 (Client): "스테이크 주세요"
  웨이터 (Invoker): 주문서에 기록
  주문서 (Command): "스테이크 조리" 명령 객체
  주방 (Receiver): 실제 요리

  장점:
    - 웨이터는 요리 방법을 몰라도 됨
    - 주문 취소 → 주문서 제거 (Undo)
    - 주문 목록 확인 가능 (로깅/히스토리)
    - 나중에 일괄 처리 가능 (큐)
```

### 구조 다이어그램

```
┌──────────┐  execute()  ┌──────────┐
│ Invoker  │────────────▶│ Command  │
│(웨이터)  │             │ + exec() │
└──────────┘             │ + undo() │
                         └────┬─────┘
                              │ 호출
                         ┌────┴─────┐
                         │ Receiver │
                         │ (주방)   │
                         └──────────┘
```

### Python 코드 예시

```python
from abc import ABC, abstractmethod
from typing import List

# 커맨드 인터페이스
class Command(ABC):
    @abstractmethod
    def execute(self) -> None:
        pass

    @abstractmethod
    def undo(self) -> None:
        pass

# Receiver: 실제 작업을 하는 객체
class TextEditor:
    def __init__(self):
        self._text = ""

    def insert_text(self, text: str, position: int) -> None:
        self._text = self._text[:position] + text + self._text[position:]

    def delete_text(self, position: int, length: int) -> None:
        self._text = self._text[:position] + self._text[position + length:]

    def get_text(self) -> str:
        return self._text

# 구체 커맨드들
class InsertCommand(Command):
    def __init__(self, editor: TextEditor, text: str, position: int):
        self._editor = editor
        self._text = text
        self._position = position

    def execute(self) -> None:
        self._editor.insert_text(self._text, self._position)

    def undo(self) -> None:
        self._editor.delete_text(self._position, len(self._text))

class DeleteCommand(Command):
    def __init__(self, editor: TextEditor, position: int, length: int):
        self._editor = editor
        self._position = position
        self._length = length
        self._deleted_text = ""  # undo를 위해 저장

    def execute(self) -> None:
        text = self._editor.get_text()
        self._deleted_text = text[self._position:self._position + self._length]
        self._editor.delete_text(self._position, self._length)

    def undo(self) -> None:
        self._editor.insert_text(self._deleted_text, self._position)

# Invoker: 커맨드를 관리하고 실행
class CommandHistory:
    def __init__(self):
        self._history: List[Command] = []

    def execute(self, command: Command) -> None:
        command.execute()
        self._history.append(command)

    def undo(self) -> None:
        if self._history:
            command = self._history.pop()
            command.undo()
            print("  실행 취소!")
        else:
            print("  취소할 명령 없음")

# 사용 예시
editor = TextEditor()
history = CommandHistory()

history.execute(InsertCommand(editor, "Hello", 0))
print(f"현재: '{editor.get_text()}'")

history.execute(InsertCommand(editor, ", World", 5))
print(f"현재: '{editor.get_text()}'")

history.execute(DeleteCommand(editor, 5, 7))
print(f"현재: '{editor.get_text()}'")

history.undo()  # Delete 취소
print(f"취소 후: '{editor.get_text()}'")

history.undo()  # 두 번째 Insert 취소
print(f"취소 후: '{editor.get_text()}'")
```

---

## 4. 상태 패턴 (State Pattern)

### 핵심 아이디어

> "객체의 내부 상태에 따라 행동이 달라진다. 상태를 객체로 표현한다."

### 실생활 비유

```
자동 판매기 = 상태 패턴

  상태에 따라 같은 버튼이 다르게 동작:

  [동전 없음 상태]
    - 동전 투입 → "동전 감사합니다" (동전 있음 상태로 전환)
    - 음료 선택 → "동전을 먼저 넣어주세요"

  [동전 있음 상태]
    - 동전 투입 → "이미 동전이 있습니다"
    - 음료 선택 → "음료 제공" (동전 없음 상태로 전환)

  → if문 도배 없이 상태 객체가 행동을 결정!
```

### Python 코드 예시

```python
from abc import ABC, abstractmethod

class VendingMachineState(ABC):
    @abstractmethod
    def insert_coin(self, machine: "VendingMachine") -> None:
        pass

    @abstractmethod
    def select_item(self, machine: "VendingMachine", item: str) -> None:
        pass

# 구체 상태들
class NoCoinState(VendingMachineState):
    def insert_coin(self, machine: "VendingMachine") -> None:
        print("동전 감사합니다!")
        machine.set_state(machine.has_coin_state)

    def select_item(self, machine: "VendingMachine", item: str) -> None:
        print("동전을 먼저 넣어주세요!")

class HasCoinState(VendingMachineState):
    def insert_coin(self, machine: "VendingMachine") -> None:
        print("이미 동전이 있습니다.")

    def select_item(self, machine: "VendingMachine", item: str) -> None:
        if item in machine.inventory:
            print(f"'{item}' 제공합니다!")
            machine.inventory.remove(item)
            machine.set_state(machine.no_coin_state)
        else:
            print(f"'{item}'이 품절되었습니다. 동전을 반환합니다.")
            machine.set_state(machine.no_coin_state)

# Context
class VendingMachine:
    def __init__(self, items: list):
        self.inventory = list(items)
        self.no_coin_state = NoCoinState()
        self.has_coin_state = HasCoinState()
        self._state: VendingMachineState = self.no_coin_state

    def set_state(self, state: VendingMachineState) -> None:
        self._state = state

    def insert_coin(self) -> None:
        self._state.insert_coin(self)

    def select_item(self, item: str) -> None:
        self._state.select_item(self, item)

# 사용
machine = VendingMachine(["콜라", "사이다"])
machine.select_item("콜라")    # 동전 없음: 거부
machine.insert_coin()          # 동전 투입
machine.select_item("콜라")    # 음료 제공
machine.select_item("사이다")  # 다시 동전 없음: 거부
```

---

## 5. 템플릿 메서드 패턴 (Template Method Pattern)

### 핵심 아이디어

> "알고리즘의 골격을 정의하고, 일부 단계를 서브클래스가 채운다"

### 실생활 비유

```
커피/차 만들기 = 템플릿 메서드

  공통 과정 (Template):          차이점:
  1. 물 끓이기         (공통)
  2. 음료 우려내기     ← 커피: 에스프레소, 차: 찻잎 우림
  3. 컵에 붓기         (공통)
  4. 첨가물 넣기       ← 커피: 설탕+우유, 차: 레몬
```

### Python 코드 예시

```python
from abc import ABC, abstractmethod

class BeverageMaker(ABC):
    """템플릿: 음료 만드는 과정의 골격"""

    def make(self) -> None:
        """템플릿 메서드: 순서를 정의 (서브클래스가 수정 불가)"""
        self._boil_water()
        self._brew()           # 추상: 서브클래스 구현
        self._pour_in_cup()
        if self._customer_wants_condiments():  # Hook 메서드
            self._add_condiments()  # 추상: 서브클래스 구현

    def _boil_water(self) -> None:
        print("물을 끓입니다")

    def _pour_in_cup(self) -> None:
        print("컵에 붓습니다")

    @abstractmethod
    def _brew(self) -> None:
        pass

    @abstractmethod
    def _add_condiments(self) -> None:
        pass

    def _customer_wants_condiments(self) -> bool:
        """Hook 메서드: 서브클래스가 선택적으로 오버라이드"""
        return True

# 구체 클래스들
class CoffeeMaker(BeverageMaker):
    def _brew(self) -> None:
        print("에스프레소를 추출합니다")

    def _add_condiments(self) -> None:
        print("설탕과 우유를 추가합니다")

class TeaMaker(BeverageMaker):
    def _brew(self) -> None:
        print("찻잎을 우립니다 (3분)")

    def _add_condiments(self) -> None:
        print("레몬을 추가합니다")

    def _customer_wants_condiments(self) -> bool:
        return False  # 차는 기본적으로 첨가물 없이

print("=== 커피 제조 ===")
CoffeeMaker().make()

print("\n=== 차 제조 ===")
TeaMaker().make()
```

---

## 6. 이터레이터 패턴 (Iterator Pattern)

### 핵심 아이디어

> "컬렉션의 내부 구조를 노출하지 않고 순차적으로 접근하는 방법을 제공한다"

### 실생활 비유

```
TV 채널 리모컨의 다음/이전 버튼 = 이터레이터

  TV 내부에 채널이 어떻게 저장되어 있는지 몰라도
  "다음 채널" 버튼 하나로 순서대로 탐색 가능
```

### Python 코드 예시

```python
from typing import Generic, TypeVar, List, Iterator as TypingIterator

T = TypeVar('T')

class TreeNode:
    """이진 트리 노드"""
    def __init__(self, value: int):
        self.value = value
        self.left: "TreeNode | None" = None
        self.right: "TreeNode | None" = None

class InOrderIterator:
    """이진 트리의 중위 순회(In-order) 이터레이터"""
    def __init__(self, root: TreeNode | None):
        self._stack: List[TreeNode] = []
        self._push_left(root)

    def _push_left(self, node: TreeNode | None) -> None:
        while node:
            self._stack.append(node)
            node = node.left

    def __iter__(self) -> "InOrderIterator":
        return self

    def __next__(self) -> int:
        if not self._stack:
            raise StopIteration
        node = self._stack.pop()
        self._push_left(node.right)
        return node.value

class BinarySearchTree:
    """이진 탐색 트리 - 이터레이터 패턴 적용"""
    def __init__(self):
        self._root: TreeNode | None = None

    def insert(self, value: int) -> None:
        if not self._root:
            self._root = TreeNode(value)
            return
        node = self._root
        while True:
            if value < node.value:
                if node.left is None:
                    node.left = TreeNode(value)
                    return
                node = node.left
            else:
                if node.right is None:
                    node.right = TreeNode(value)
                    return
                node = node.right

    def __iter__(self) -> InOrderIterator:
        return InOrderIterator(self._root)

# 사용: 내부 트리 구조 몰라도 순회 가능
bst = BinarySearchTree()
for val in [5, 3, 7, 1, 4, 6, 8]:
    bst.insert(val)

print("중위 순회 (오름차순):", list(bst))
# [1, 3, 4, 5, 6, 7, 8]

# Python의 for문이 이터레이터 패턴을 사용함!
for value in bst:
    print(value, end=" ")
```

---

## 패턴 요약

```
┌──────────────────────────────────────────────────────────────┐
│                  행동 패턴 한눈에 보기                       │
├──────────────────┬───────────────────────────────────────────┤
│ Observer         │ 이벤트 발생 시 여러 구독자에게 알림       │
│ Strategy         │ 알고리즘을 교체 가능하게 캡슐화           │
│ Command          │ 요청을 객체화, Undo/큐/로깅 가능          │
│ State            │ 상태에 따라 객체 행동이 달라짐            │
│ Template Method  │ 알고리즘 골격 정의, 세부는 서브클래스     │
│ Iterator         │ 컬렉션 내부 노출 없이 순차 접근           │
└──────────────────┴───────────────────────────────────────────┘
```

---

## 더 공부할 주제

1. **RxPY / RxJS**: 옵서버 패턴의 현대적 발전형 (반응형 프로그래밍)
2. **Python의 이터레이터 프로토콜**: `__iter__`, `__next__` 직접 구현
3. **커맨드 패턴 + 이벤트 소싱**: CQRS 아키텍처 패턴
