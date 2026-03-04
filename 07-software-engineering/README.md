# 소프트웨어 공학 (Software Engineering)

좋은 소프트웨어를 체계적으로 만드는 방법을 다루는 학문입니다.

---

## 왜 소프트웨어 공학을 배워야 하는가?

> "동작하는 코드"와 "좋은 코드"는 다릅니다.

- 수개월 후 내 코드를 읽을 수 있는가?
- 다른 개발자가 빠르게 이해하고 기여할 수 있는가?
- 새로운 요구사항에 유연하게 대응할 수 있는가?
- 버그가 생겼을 때 빠르게 찾고 고칠 수 있는가?

소프트웨어 공학은 이 질문들에 답하는 방법론과 패턴을 제공합니다.

---

## 학습 로드맵

```
[디자인 패턴]
  생성 패턴: Singleton, Factory, Builder, Prototype
  구조 패턴: Adapter, Decorator, Proxy, Facade
  행동 패턴: Observer, Strategy, Command, State

[프로그래밍 패러다임]
  OOP: 4대 특성, SOLID 원칙
  FP: 순수 함수, 불변성, 고차 함수

[원칙과 실천]
  클린 코드: 네이밍, 함수 크기, 리팩토링
  DRY, KISS, YAGNI, 기술 부채
```

---

## 목차

| 파일 | 주제 | 핵심 키워드 |
|------|------|-------------|
| [design-patterns/creational.md](design-patterns/creational.md) | 생성 패턴 | Singleton, Factory, Builder |
| [design-patterns/structural.md](design-patterns/structural.md) | 구조 패턴 | Adapter, Decorator, Proxy |
| [design-patterns/behavioral.md](design-patterns/behavioral.md) | 행동 패턴 | Observer, Strategy, Command |
| [paradigms/oop.md](paradigms/oop.md) | OOP | 캡슐화, SOLID, 다형성 |
| [paradigms/functional.md](paradigms/functional.md) | 함수형 프로그래밍 | 순수 함수, 불변성, 모나드 |
| [principles/clean-code.md](principles/clean-code.md) | 클린 코드 | DRY, KISS, 기술 부채 |

---

## 디자인 패턴이란?

```
패턴 = 반복적으로 나타나는 문제에 대한 검증된 해결책

  문제 → [패턴 적용] → 해결

비유: 요리 레시피
  - 레시피 = 패턴 (검증된 방법)
  - 재료 = 코드 (내 상황에 맞게 조절)
  - 요리 = 솔루션
```

### GoF 패턴 분류 (Gang of Four)

```
┌──────────────────────────────────────────────────────────────┐
│                     23가지 디자인 패턴                       │
├──────────────────┬───────────────────────────────────────────┤
│  생성 (Creational)│ 객체를 어떻게 만들 것인가?               │
│                  │ Singleton, Factory, Builder, Prototype    │
├──────────────────┼───────────────────────────────────────────┤
│  구조 (Structural)│ 클래스/객체를 어떻게 조합할 것인가?       │
│                  │ Adapter, Decorator, Proxy, Facade         │
├──────────────────┼───────────────────────────────────────────┤
│  행동 (Behavioral)│ 객체 간 협력을 어떻게 할 것인가?          │
│                  │ Observer, Strategy, Command, State        │
└──────────────────┴───────────────────────────────────────────┘
```

---

## 핵심 원칙 한눈에 보기

```
┌─────────────────────────────────────────────────────────────┐
│                   핵심 소프트웨어 원칙                       │
├──────────┬──────────────────────────────────────────────────┤
│ SOLID    │ 5가지 OOP 설계 원칙 (단일 책임, 개방-폐쇄 등)    │
│ DRY      │ Don't Repeat Yourself - 중복 제거               │
│ KISS     │ Keep It Simple, Stupid - 단순하게 유지           │
│ YAGNI    │ You Aren't Gonna Need It - 지금 필요한 것만      │
│ SoC      │ Separation of Concerns - 관심사 분리             │
└──────────┴──────────────────────────────────────────────────┘
```

---

## 학습 후 더 깊이 볼 주제

- **아키텍처 패턴**: MVC, MVVM, 헥사고날, 클린 아키텍처
- **도메인 주도 설계 (DDD)**: 복잡한 비즈니스 로직 설계
- **테스트 주도 개발 (TDD)**: 테스트 먼저 작성하는 개발 방법
- **리팩토링**: Martin Fowler의 책 참고
