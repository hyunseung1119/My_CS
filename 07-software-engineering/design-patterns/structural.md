# 구조 패턴 (Structural Patterns)

> "클래스와 객체를 어떻게 조합해서 더 큰 구조를 만들 것인가?"

---

## 구조 패턴이란?

```
생성 패턴: 객체를 어떻게 만드는가?
구조 패턴: 만든 객체들을 어떻게 연결하는가?

비유:
  레고 블록 (객체)을 어떻게 조립해서 성(큰 구조)을 만드는가?
```

---

## 1. 어댑터 패턴 (Adapter Pattern)

### 핵심 아이디어

> "호환되지 않는 인터페이스를 함께 동작할 수 있게 변환한다"

### 실생활 비유

```
여행용 어댑터 = Adapter 패턴

  한국 플러그 ──▶ [어댑터] ──▶ 미국 콘센트
  (220V 2구)    (변환기)    (110V 3구)

  클라이언트 ──▶ [Adapter] ──▶ 기존 라이브러리
  (우리 코드)    (변환기)     (API가 다른 코드)
```

### 구조 다이어그램

```
┌─────────────────┐    ┌─────────────────┐
│   Client        │    │    Target       │  ← 클라이언트가 원하는 인터페이스
│  (우리 코드)     │───▶│  + request()    │
└─────────────────┘    └────────┬────────┘
                                │ 구현
                       ┌────────┴────────┐
                       │    Adapter      │
                       │  + request()    │  ← 내부에서 Adaptee 호출
                       └────────┬────────┘
                                │ 사용
                       ┌────────┴────────┐
                       │    Adaptee      │  ← 기존 라이브러리 (인터페이스 다름)
                       │  + specific()   │
                       └─────────────────┘
```

### Python 코드 예시

```python
# 우리가 원하는 인터페이스
class DataAnalyzer:
    def analyze(self, data: list) -> dict:
        raise NotImplementedError

# 기존 라이브러리 (인터페이스가 다름, 수정 불가)
class LegacyStatsLibrary:
    """외부 라이브러리 - 변경 불가"""
    def compute_statistics(self, dataset: tuple) -> tuple:
        # 구식 API: tuple을 받고 tuple을 반환
        mean = sum(dataset) / len(dataset)
        variance = sum((x - mean) ** 2 for x in dataset) / len(dataset)
        return (mean, variance, min(dataset), max(dataset))

# 어댑터: LegacyStatsLibrary를 DataAnalyzer처럼 쓸 수 있게
class LegacyStatsAdapter(DataAnalyzer):
    def __init__(self):
        self._legacy = LegacyStatsLibrary()  # 내부에서 기존 라이브러리 사용

    def analyze(self, data: list) -> dict:
        # list → tuple 변환 (Adaptee가 tuple을 원함)
        result_tuple = self._legacy.compute_statistics(tuple(data))
        mean, variance, minimum, maximum = result_tuple

        # tuple → dict 변환 (Client가 dict를 원함)
        return {
            "mean": mean,
            "variance": variance,
            "min": minimum,
            "max": maximum,
        }

# 클라이언트 코드: 어댑터를 통해 기존 라이브러리 사용
def generate_report(analyzer: DataAnalyzer, data: list) -> str:
    stats = analyzer.analyze(data)
    return (
        f"분석 결과:\n"
        f"  평균: {stats['mean']:.2f}\n"
        f"  분산: {stats['variance']:.2f}\n"
        f"  최솟값: {stats['min']}\n"
        f"  최댓값: {stats['max']}"
    )

data = [10, 20, 30, 40, 50]
adapter = LegacyStatsAdapter()
print(generate_report(adapter, data))
```

---

## 2. 데코레이터 패턴 (Decorator Pattern)

### 핵심 아이디어

> "객체에 동적으로 새로운 기능을 추가한다. 상속의 유연한 대안."

### 실생활 비유

```
커피 주문 = 데코레이터 패턴

  에스프레소 (기본)
    + 우유 추가    → 라떼
    + 시럽 추가    → 달콤한 라떼
    + 휘핑 추가    → 달콤한 휘핑 라떼

  각 추가는 기존 커피를 감싸서 가격/설명을 수정
  상속으로 구현하면: LaLtteWithSyrupAndWhipCoffee 같은 폭발적인 클래스 수!
```

### 구조 다이어그램

```
┌─────────────────────┐
│    Component        │  ← 공통 인터페이스
│  + operation()      │
└────────┬────────────┘
         │ 구현 또는 상속
    ┌────┴──────────────────────────────┐
    │                                   │
┌───┴──────────────┐   ┌───────────────┴──────────────┐
│ ConcreteComponent │   │       Decorator              │
│ (실제 객체)       │   │  - component: Component      │  ← 감싸는 객체 보유
│ operation()       │   │  + operation()               │
└───────────────────┘   └───────────────┬──────────────┘
                                        │ 상속
                        ┌───────────────┴──────────────┐
                        │                              │
              ┌─────────┴──────┐           ┌──────────┴──────┐
              │ DecoratorA     │           │ DecoratorB      │
              │ operation():   │           │ operation():    │
              │  super() + 추가│           │  super() + 추가 │
              └────────────────┘           └─────────────────┘
```

### Python 코드 예시

```python
from abc import ABC, abstractmethod

# 공통 인터페이스
class Coffee(ABC):
    @abstractmethod
    def cost(self) -> float:
        pass

    @abstractmethod
    def description(self) -> str:
        pass

# 기본 커피 (ConcreteComponent)
class Espresso(Coffee):
    def cost(self) -> float:
        return 2.0

    def description(self) -> str:
        return "에스프레소"

class LongBlack(Coffee):
    def cost(self) -> float:
        return 2.5

    def description(self) -> str:
        return "롱 블랙"

# 데코레이터 기반 클래스
class CoffeeDecorator(Coffee, ABC):
    def __init__(self, coffee: Coffee):
        self._coffee = coffee  # 감쌀 커피 객체

    def cost(self) -> float:
        return self._coffee.cost()  # 기본은 원래 커피 비용

    def description(self) -> str:
        return self._coffee.description()

# 구체 데코레이터들
class Milk(CoffeeDecorator):
    def cost(self) -> float:
        return self._coffee.cost() + 0.5

    def description(self) -> str:
        return self._coffee.description() + " + 우유"

class Syrup(CoffeeDecorator):
    def cost(self) -> float:
        return self._coffee.cost() + 0.3

    def description(self) -> str:
        return self._coffee.description() + " + 시럽"

class WhippedCream(CoffeeDecorator):
    def cost(self) -> float:
        return self._coffee.cost() + 0.7

    def description(self) -> str:
        return self._coffee.description() + " + 휘핑크림"

# 사용 예시 - 조합이 자유롭다!
simple = Espresso()
print(f"{simple.description()}: ${simple.cost():.1f}")
# 에스프레소: $2.0

latte = Milk(Espresso())
print(f"{latte.description()}: ${latte.cost():.1f}")
# 에스프레소 + 우유: $2.5

fancy = WhippedCream(Syrup(Milk(Espresso())))
print(f"{fancy.description()}: ${fancy.cost():.1f}")
# 에스프레소 + 우유 + 시럽 + 휘핑크림: $3.5
```

---

## 3. 프록시 패턴 (Proxy Pattern)

### 핵심 아이디어

> "실제 객체에 대한 대리자(Proxy)를 두어 접근을 제어한다"

### 실생활 비유

```
비서 = Proxy 패턴

  사장 (RealSubject)
    - 중요한 결정을 내리는 실제 주체
    - 모든 요청을 직접 받기 어렵고 비쌈

  비서 (Proxy)
    - 사장 대신 요청을 먼저 받음
    - 일상적인 건 직접 처리 (캐싱)
    - 중요한 건 사장에게 전달 (실제 호출)
    - 권한 없는 요청은 차단 (접근 제어)
```

### 구조 다이어그램

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   Client     │───▶│    Proxy     │───▶│ RealSubject  │
│              │    │ - realSubject│    │              │
│              │    │ + request()  │    │ + request()  │
└──────────────┘    └──────────────┘    └──────────────┘
                    ↑
                    사전/사후 처리:
                    - 접근 제어
                    - 캐싱
                    - 로깅
                    - 지연 초기화
```

### Python 코드 예시

```python
from typing import Optional, Dict

# 실제 객체 인터페이스
class ImageLoader:
    def load(self, filename: str) -> str:
        raise NotImplementedError

# 실제 이미지 로더 (느리고 비용이 큰 작업)
class RealImageLoader(ImageLoader):
    def load(self, filename: str) -> str:
        # 실제로는 파일 I/O, 네트워크 요청 등 시간이 걸림
        print(f"  [실제 로딩 중...] {filename}")
        return f"<이미지 데이터: {filename}>"

# 캐싱 프록시 (성능 최적화)
class CachingImageProxy(ImageLoader):
    def __init__(self, real_loader: RealImageLoader):
        self._real_loader = real_loader
        self._cache: Dict[str, str] = {}

    def load(self, filename: str) -> str:
        if filename not in self._cache:
            print(f"캐시 미스: {filename} → 실제 로딩")
            self._cache[filename] = self._real_loader.load(filename)
        else:
            print(f"캐시 히트: {filename} → 즉시 반환")
        return self._cache[filename]

# 접근 제어 프록시 (보안)
class ProtectedImageProxy(ImageLoader):
    def __init__(self, real_loader: ImageLoader, allowed_user: str):
        self._real_loader = real_loader
        self._allowed_user = allowed_user

    def load(self, filename: str, requesting_user: str = "") -> str:
        if requesting_user != self._allowed_user:
            return f"접근 거부: {requesting_user}는 {filename}에 접근 권한 없음"
        return self._real_loader.load(filename)

# 사용 예시
real_loader = RealImageLoader()
caching_proxy = CachingImageProxy(real_loader)

print("=== 캐싱 프록시 테스트 ===")
caching_proxy.load("profile.jpg")   # 실제 로딩
caching_proxy.load("profile.jpg")   # 캐시에서 즉시 반환
caching_proxy.load("banner.png")    # 실제 로딩
caching_proxy.load("profile.jpg")   # 캐시에서 즉시 반환
```

---

## 4. 파사드 패턴 (Facade Pattern)

### 핵심 아이디어

> "복잡한 서브시스템에 단순한 인터페이스를 제공한다"

### 실생활 비유

```
리모컨 = Facade 패턴

  TV를 켜는 실제 과정:
    1. TV 전원 ON
    2. 케이블 박스 전원 ON
    3. 앰프 전원 ON
    4. 앰프 입력 소스를 HDMI로 변경
    5. TV 입력 소스를 케이블 박스로 변경
    6. 볼륨 40으로 설정

  리모컨 "TV 켜기" 버튼 하나 → 위의 모든 과정 자동 실행!
  사용자는 내부 복잡성을 몰라도 됨.
```

### 구조 다이어그램

```
            ┌────────────────────────┐
  Client ──▶│        Facade          │
            │  + watch_movie()       │  ← 단순한 인터페이스
            │  + end_movie()         │
            └──────────┬─────────────┘
                       │ 내부에서 여러 서브시스템 조율
           ┌───────────┼───────────┐
           │           │           │
    ┌──────┴──┐  ┌─────┴───┐  ┌───┴─────────┐
    │  TV     │  │  Amp    │  │  BluRay     │
    │  on()   │  │  on()   │  │  play()     │
    │  off()  │  │  off()  │  │  stop()     │
    └─────────┘  └─────────┘  └─────────────┘
```

### Python 코드 예시

```python
# 복잡한 서브시스템들
class TV:
    def on(self): print("  TV 전원 ON")
    def off(self): print("  TV 전원 OFF")
    def set_input(self, source: str): print(f"  TV 입력: {source}")

class Amplifier:
    def on(self): print("  앰프 전원 ON")
    def off(self): print("  앰프 전원 OFF")
    def set_volume(self, level: int): print(f"  앰프 볼륨: {level}")
    def set_input(self, source: str): print(f"  앰프 입력: {source}")

class BluRayPlayer:
    def on(self): print("  블루레이 전원 ON")
    def off(self): print("  블루레이 전원 OFF")
    def play(self, movie: str): print(f"  재생: {movie}")
    def stop(self): print("  정지")
    def eject(self): print("  디스크 꺼냄")

# 파사드: 복잡한 과정을 단순화
class HomeTheaterFacade:
    def __init__(self):
        self._tv = TV()
        self._amp = Amplifier()
        self._player = BluRayPlayer()

    def watch_movie(self, movie: str):
        print(f"홈 씨어터 시작: '{movie}'")
        self._tv.on()
        self._amp.on()
        self._player.on()
        self._amp.set_input("블루레이")
        self._amp.set_volume(40)
        self._tv.set_input("HDMI")
        self._player.play(movie)
        print("즐거운 영화 시청 되세요!")

    def end_movie(self):
        print("홈 씨어터 종료")
        self._player.stop()
        self._player.eject()
        self._player.off()
        self._amp.off()
        self._tv.off()
        print("종료 완료")

# 사용: 단 두 줄!
theater = HomeTheaterFacade()
theater.watch_movie("인터스텔라")
print()
theater.end_movie()
```

---

## 5. 컴포지트 패턴 (Composite Pattern)

### 핵심 아이디어

> "단일 객체와 복합 객체를 동일하게 다룬다. 트리 구조 표현에 사용."

### 실생활 비유

```
파일 시스템 = 컴포지트 패턴

  폴더 (Composite)        파일 (Leaf)
  ├── Documents/          ├── resume.pdf
  │   ├── 2024/           ├── photo.jpg
  │   │   └── report.pdf
  │   └── notes.txt
  └── Music/
      └── song.mp3

  "크기 계산하기"
    - 파일: 자신의 크기 반환
    - 폴더: 안의 모든 파일/폴더 크기의 합 반환
    → 같은 인터페이스 (get_size())로 동일하게 처리!
```

### Python 코드 예시

```python
from abc import ABC, abstractmethod
from typing import List

# 공통 인터페이스
class FileSystemItem(ABC):
    def __init__(self, name: str):
        self.name = name

    @abstractmethod
    def get_size(self) -> int:
        pass

    @abstractmethod
    def display(self, indent: int = 0) -> None:
        pass

# Leaf (단일 객체)
class File(FileSystemItem):
    def __init__(self, name: str, size: int):
        super().__init__(name)
        self.size = size

    def get_size(self) -> int:
        return self.size

    def display(self, indent: int = 0) -> None:
        print(f"{'  ' * indent}📄 {self.name} ({self.size}KB)")

# Composite (복합 객체)
class Folder(FileSystemItem):
    def __init__(self, name: str):
        super().__init__(name)
        self._children: List[FileSystemItem] = []

    def add(self, item: FileSystemItem) -> "Folder":
        self._children.append(item)
        return self

    def get_size(self) -> int:
        return sum(child.get_size() for child in self._children)

    def display(self, indent: int = 0) -> None:
        print(f"{'  ' * indent}📁 {self.name}/ ({self.get_size()}KB)")
        for child in self._children:
            child.display(indent + 1)

# 사용 예시
root = Folder("root")
docs = Folder("Documents")
music = Folder("Music")

docs.add(File("resume.pdf", 100))
docs.add(File("notes.txt", 10))
music.add(File("song.mp3", 5000))
music.add(File("album.mp3", 6000))

root.add(docs).add(music).add(File("readme.txt", 5))

root.display()
print(f"\n전체 크기: {root.get_size()}KB")
```

---

## 6. 브릿지 패턴 (Bridge Pattern)

### 핵심 아이디어

> "추상화(Abstraction)와 구현(Implementation)을 분리해서 독립적으로 확장한다"

### 실생활 비유

```
TV 리모컨 = 브릿지 패턴

  리모컨 (추상화)         TV 브랜드 (구현)
  ├── BasicRemote    × ── SamsungTV
  └── AdvancedRemote × ── LGTV

  리모컨 2가지 × TV 2가지 = 4가지 조합
  (상속으로 하면: SamsungBasicRemote, SamsungAdvancedRemote,
                 LGBasicRemote, LGAdvancedRemote → 조합 폭발!)
```

### Python 코드 예시

```python
from abc import ABC, abstractmethod

# 구현(Implementation) 인터페이스
class Device(ABC):
    @abstractmethod
    def is_enabled(self) -> bool:
        pass

    @abstractmethod
    def enable(self) -> None:
        pass

    @abstractmethod
    def set_volume(self, percent: int) -> None:
        pass

    @abstractmethod
    def get_volume(self) -> int:
        pass

# 구체 구현들
class SamsungTV(Device):
    def __init__(self):
        self._on = False
        self._volume = 30

    def is_enabled(self) -> bool:
        return self._on

    def enable(self) -> None:
        self._on = True
        print("삼성 TV 켜짐")

    def set_volume(self, percent: int) -> None:
        self._volume = max(0, min(100, percent))

    def get_volume(self) -> int:
        return self._volume

class LGTV(Device):
    def __init__(self):
        self._on = False
        self._volume = 20

    def is_enabled(self) -> bool:
        return self._on

    def enable(self) -> None:
        self._on = True
        print("LG TV 켜짐")

    def set_volume(self, percent: int) -> None:
        self._volume = max(0, min(100, percent))

    def get_volume(self) -> int:
        return self._volume

# 추상화(Abstraction)
class Remote:
    def __init__(self, device: Device):
        self._device = device  # 브릿지! 구현을 참조

    def toggle_power(self) -> None:
        if self._device.is_enabled():
            print("전원 OFF")
        else:
            self._device.enable()

    def volume_up(self) -> None:
        self._device.set_volume(self._device.get_volume() + 10)

# 정교한 추상화
class AdvancedRemote(Remote):
    def mute(self) -> None:
        self._device.set_volume(0)
        print("음소거")

# 사용: 추상화와 구현을 독립적으로 교체 가능!
samsung = SamsungTV()
lg = LGTV()

remote1 = Remote(samsung)
remote2 = AdvancedRemote(lg)

remote1.toggle_power()
remote1.volume_up()

remote2.toggle_power()
remote2.mute()
```

---

## 패턴 요약

```
┌──────────────────────────────────────────────────────────────┐
│                  구조 패턴 한눈에 보기                       │
├──────────────┬───────────────────────────────────────────────┤
│ Adapter      │ 인터페이스 변환 ("돼지코 어댑터")             │
│ Decorator    │ 기능 동적 추가 ("커피에 샷 추가")             │
│ Proxy        │ 접근 제어/캐싱 ("비서")                      │
│ Facade       │ 복잡성 숨김 ("리모컨")                       │
│ Composite    │ 트리 구조 ("파일시스템")                      │
│ Bridge       │ 추상화/구현 분리 ("리모컨 × TV 조합")         │
└──────────────┴───────────────────────────────────────────────┘
```

---

## 더 공부할 주제

1. **Flyweight 패턴**: 많은 유사 객체를 공유해서 메모리 절약
2. **Python의 데코레이터**: `@decorator` 문법은 데코레이터 패턴의 구현
3. **ORM의 Proxy**: SQLAlchemy의 지연 로딩이 프록시 패턴 사용
