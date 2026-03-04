# 클린 코드 (Clean Code)

> "클린 코드란 나중에 읽는 사람이 (미래의 나를 포함해서) 쉽게 이해할 수 있는 코드"
> — Robert C. Martin (Uncle Bob)

---

## 왜 클린 코드가 중요한가?

```
코드 작성 시간 vs 읽는 시간:

  쓰는 시간:  ████ (1)
  읽는 시간:  ████████████████████ (10)

  코드를 10배 더 오래 읽는다!

비용의 증가:
  처음에 버그 발견:  $1
  개발 중 발견:      $10
  배포 후 발견:      $100~$1000

"나중에 정리하겠다"는 보통 거짓말이다.
기술 부채는 복리로 불어난다.
```

---

## 1. 네이밍 (Naming)

> "이름은 코드의 첫 번째 주석이다"

### 좋은 이름의 기준

```python
# 나쁜 이름들
d = 86400           # d가 뭔데?
def fn(a, b): ...   # fn? a, b는?
lst = []            # 뭘 담는 list?
temp = calc(x)      # temp는 임시? 온도?

# 좋은 이름들
SECONDS_PER_DAY = 86400
def calculate_shipping_cost(weight: float, distance: float): ...
active_users: list[User] = []
shipping_cost = calculate_shipping_cost(weight, distance)
```

### 네이밍 규칙

```
┌──────────────────────────────────────────────────────────────┐
│                    네이밍 가이드라인                          │
├──────────────────────┬───────────────────────────────────────┤
│ 변수/함수            │ 의도를 드러내는 이름                   │
│                      │ user_count (O) vs uc (X)             │
├──────────────────────┼───────────────────────────────────────┤
│ 불리언               │ is_, has_, can_ 접두사                │
│                      │ is_active, has_permission             │
├──────────────────────┼───────────────────────────────────────┤
│ 함수                 │ 동사로 시작                           │
│                      │ get_user(), save_order(), validate()  │
├──────────────────────┼───────────────────────────────────────┤
│ 클래스               │ 명사, 파스칼 케이스                   │
│                      │ UserRepository, EmailService          │
├──────────────────────┼───────────────────────────────────────┤
│ 상수                 │ 대문자 + 언더스코어                    │
│                      │ MAX_RETRY_COUNT, DEFAULT_TIMEOUT      │
├──────────────────────┼───────────────────────────────────────┤
│ 발음 가능            │ generate_user_id (O) vs genUsrId (X) │
├──────────────────────┼───────────────────────────────────────┤
│ 검색 가능            │ MAX_CONNECTIONS = 10 (O) vs 10 (X)  │
│                      │ 상수는 이름 붙여야 검색 가능           │
└──────────────────────┴───────────────────────────────────────┘
```

### 맥락에 따른 이름

```python
# 클래스 안에서는 중복 맥락 생략
class UserProfile:
    # 나쁨: user_profile_name (클래스명 반복)
    # 좋음: name (클래스 맥락에서 이미 'user profile'임)
    name: str
    email: str
    created_at: datetime

# 숫자에 의미 부여 (매직 넘버 금지)
# 나쁨
if response_code == 200: ...
if retry_count >= 3: ...

# 좋음
HTTP_OK = 200
MAX_RETRIES = 3

if response_code == HTTP_OK: ...
if retry_count >= MAX_RETRIES: ...
```

---

## 2. 함수 크기와 설계

### 함수는 한 가지 일만 (SRP)

```python
# 나쁜 예: 너무 많은 일
def process_user_registration(email: str, password: str):
    # 1. 유효성 검사
    if not re.match(r'^[\w.-]+@[\w.-]+\.\w+$', email):
        raise ValueError("이메일 형식 오류")
    if len(password) < 8:
        raise ValueError("비밀번호 8자 이상")

    # 2. DB 저장
    conn = psycopg2.connect("postgresql://...")
    cursor = conn.cursor()
    hashed = bcrypt.hashpw(password.encode(), bcrypt.gensalt())
    cursor.execute("INSERT INTO users ...", (email, hashed))
    conn.commit()

    # 3. 이메일 전송
    smtp = smtplib.SMTP("smtp.gmail.com")
    smtp.sendmail("noreply@app.com", email, "환영합니다!")

    # 4. 분석 기록
    analytics.track("user_registered", {"email": email})

# 좋은 예: 각 함수가 하나의 역할
def validate_registration(email: str, password: str) -> None:
    if not is_valid_email(email):
        raise ValueError("이메일 형식 오류")
    if not is_strong_password(password):
        raise ValueError("비밀번호 8자 이상")

def is_valid_email(email: str) -> bool:
    return bool(re.match(r'^[\w.-]+@[\w.-]+\.\w+$', email))

def is_strong_password(password: str) -> bool:
    return len(password) >= 8

def register_user(
    email: str,
    password: str,
    user_repo: UserRepository,
    email_service: EmailService,
    analytics: Analytics,
) -> User:
    validate_registration(email, password)
    user = user_repo.create(email, hash_password(password))
    email_service.send_welcome(user)
    analytics.track("user_registered", user)
    return user
```

### 함수 인수 줄이기

```python
# 나쁜 예: 인수 4개 이상
def create_user(name: str, email: str, age: int, role: str, department: str):
    ...

# 좋은 예 1: 데이터 클래스로 묶기
from dataclasses import dataclass

@dataclass
class CreateUserRequest:
    name: str
    email: str
    age: int
    role: str
    department: str

def create_user(request: CreateUserRequest) -> User:
    ...

# 좋은 예 2: 빌더 패턴
user = UserBuilder().name("홍길동").email("hong@example.com").build()
```

---

## 3. 주석 (Comments)

> "좋은 코드는 주석이 거의 없어도 읽힌다. 주석이 필요하다면 코드가 불분명한 것."

```python
# 나쁜 주석: 코드를 그냥 번역
# i를 1 증가
i += 1

# 사용자 목록에서 활성 사용자를 필터링
active_users = [u for u in users if u.is_active]

# 좋은 주석: 코드가 말할 수 없는 "왜"를 설명
# 레거시 API가 0-indexed가 아닌 1-indexed를 사용해서 +1 필요
page_number = requested_page + 1

# NOTE: 이 알고리즘은 O(n²)이지만, 실제 데이터셋이 항상
# 100개 미만이므로 최적화가 불필요함 (profile 결과: PM 확인)
def find_duplicates_simple(items: list) -> list:
    ...

# TODO: 다음 스프린트에서 캐싱 추가 예정 (이슈 #342)
def get_user_stats(user_id: int) -> dict:
    ...

# FIXME: 타임존 처리가 UTC를 가정함 - 글로벌 지원 전에 수정 필요
def format_created_at(timestamp: datetime) -> str:
    ...
```

---

## 4. DRY 원칙 (Don't Repeat Yourself)

> "모든 지식은 시스템 내에서 단일하고 명확하게 표현되어야 한다"

```python
# 나쁜 예: 중복 코드
def get_user_by_id(user_id: int) -> dict:
    conn = psycopg2.connect(DB_URL)
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
    result = cursor.fetchone()
    cursor.close()
    conn.close()
    return result

def get_order_by_id(order_id: int) -> dict:
    conn = psycopg2.connect(DB_URL)  # 중복!
    cursor = conn.cursor()            # 중복!
    cursor.execute("SELECT * FROM orders WHERE id = %s", (order_id,))
    result = cursor.fetchone()
    cursor.close()                    # 중복!
    conn.close()                      # 중복!
    return result

# 좋은 예: 공통 부분 추출
from contextlib import contextmanager

@contextmanager
def get_db_cursor():
    conn = psycopg2.connect(DB_URL)
    cursor = conn.cursor()
    try:
        yield cursor
        conn.commit()
    except Exception:
        conn.rollback()
        raise
    finally:
        cursor.close()
        conn.close()

def get_user_by_id(user_id: int) -> dict:
    with get_db_cursor() as cursor:
        cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
        return cursor.fetchone()

def get_order_by_id(order_id: int) -> dict:
    with get_db_cursor() as cursor:
        cursor.execute("SELECT * FROM orders WHERE id = %s", (order_id,))
        return cursor.fetchone()
```

---

## 5. KISS 원칙 (Keep It Simple, Stupid)

> "단순하게 유지하라. 불필요한 복잡성을 피하라."

```python
# 나쁜 예: 과도하게 복잡한 설계
class AbstractUserFactoryInterface(ABC):
    @abstractmethod
    def create_user_builder(self) -> AbstractUserBuilderInterface:
        pass

class ConcreteUserFactory(AbstractUserFactoryInterface):
    def create_user_builder(self) -> AbstractUserBuilderInterface:
        return ConcreteUserBuilder()

# 실제로는 이렇게 간단해도 됨
def create_user(name: str, email: str) -> dict:
    return {"name": name, "email": email, "created_at": datetime.now()}

# 나쁜 예: 한 줄짜리 "영리한" 코드
result = [x for x in (lambda a: (a, [i**2 for i in range(a[0], a[1])]))(range_tuple) if x[0] < 100]

# 좋은 예: 읽기 쉬운 코드
def get_squares_in_range(start: int, end: int, max_value: int = 100) -> list[int]:
    return [n ** 2 for n in range(start, end) if n < max_value]
```

---

## 6. YAGNI 원칙 (You Aren't Gonna Need It)

> "지금 필요한 것만 구현하라. 언젠가 필요할 것 같다는 이유로 구현하지 마라."

```python
# 나쁜 예: 미래를 위한 과도한 설계
class UserService:
    # 현재 기능: 이메일로 사용자 찾기
    def find_by_email(self, email: str) -> User: ...

    # "언젠가 필요할 것 같아서" 미리 만든 메서드들
    def find_by_ssn(self, ssn: str) -> User: ...      # 아직 기획 없음
    def find_by_phone(self, phone: str) -> User: ...  # 요구사항 없음
    def export_to_xml(self) -> str: ...               # 아무도 요청 안 함
    def integrate_with_sap(self) -> None: ...         # 먼 미래의 가능성

# 좋은 예: 현재 요구사항만
class UserService:
    def find_by_email(self, email: str) -> User: ...
    # 나중에 전화번호 검색이 필요해지면 그때 추가!
```

```
YAGNI를 지키면:
  ✓ 코드베이스가 작고 단순하게 유지됨
  ✓ 불필요한 코드를 테스트하지 않아도 됨
  ✓ "아직 없는" 기능에 리소스 낭비 없음
  ✓ 요구사항이 변경될 때 버릴 코드가 적음
```

---

## 7. 코드 스멜 (Code Smell)

> "코드에서 더 깊은 문제가 있을 수 있음을 암시하는 증상들"

```
┌──────────────────────────────────────────────────────────────┐
│                    주요 코드 스멜                            │
├──────────────────────┬───────────────────────────────────────┤
│ 긴 함수               │ 50줄 이상이면 분리 신호               │
│ (Long Method)        │                                       │
├──────────────────────┼───────────────────────────────────────┤
│ 긴 매개변수 목록      │ 4개 이상이면 객체로 묶어라             │
│ (Long Param List)    │                                       │
├──────────────────────┼───────────────────────────────────────┤
│ 중복 코드             │ 비슷한 코드가 3곳 이상이면 추출        │
│ (Duplicated Code)    │ "세 번이면 리팩토링" (Rule of Three)  │
├──────────────────────┼───────────────────────────────────────┤
│ 거대한 클래스         │ 너무 많은 필드/메서드 → 분리          │
│ (God Class)          │                                       │
├──────────────────────┼───────────────────────────────────────┤
│ 산탄총 수술           │ 변경 하나가 여러 클래스를 수정 요구    │
│ (Shotgun Surgery)    │ → 관련 코드를 한 곳으로 모아야         │
├──────────────────────┼───────────────────────────────────────┤
│ Feature Envy         │ 다른 클래스의 메서드/데이터를 많이 씀  │
│                      │ → 그 코드는 그 클래스로 이동해야 함    │
├──────────────────────┼───────────────────────────────────────┤
│ 마법 숫자/문자열      │ 42, "active" 같은 하드코딩 값         │
│ (Magic Number)       │ → 이름 있는 상수로 교체                │
├──────────────────────┼───────────────────────────────────────┤
│ 과도한 주석           │ 나쁜 코드를 설명하는 주석               │
│                      │ → 주석 대신 코드를 개선해야             │
└──────────────────────┴───────────────────────────────────────┘
```

---

## 8. 기술 부채 (Technical Debt)

> "지름길을 택하면서 생기는 코드 품질 저하. 나중에 반드시 대가를 치른다."

```
기술 부채 비유:
  신용카드 부채와 같다.

  빠른 구현 = 지금 당장 돈을 씀 (편리함)
  기술 부채 = 이자가 붙기 시작함
  부채 방치 = 이자가 원금보다 커짐
  리팩토링 = 빚을 갚음

기술 부채 사분면 (Martin Fowler):

                  의도적              비의도적
              ┌─────────────────┬──────────────────┐
  분별 있음  │ "지금 출시하고  │ "지금은 이 방법  │
  (Prudent)  │  나중에 고치자" │  밖에 몰랐어"    │
              │ (계획된 부채)   │ (과거의 무지)    │
              ├─────────────────┼──────────────────┤
  분별 없음  │ "테스트 없이    │ "레이어링이 뭔지 │
  (Reckless) │  일단 배포"     │  몰랐어"         │
              │ (무책임한 부채) │ (무지한 부채)    │
              └─────────────────┴──────────────────┘
```

```python
# 기술 부채 표시 방법 (TODO/FIXME/HACK 주석)
# FIXME: 이 구현은 동시성 문제가 있음, 뮤텍스 추가 필요 (이슈 #123)
def increment_counter():
    counter = read_counter()
    write_counter(counter + 1)

# TODO: 성능 프로파일링 후 필요하면 캐싱 추가 (PR #456 참조)
def get_user_recommendations(user_id: int) -> list:
    ...

# HACK: 레거시 API가 잘못된 타임존 반환, 다음 버전에서 수정 예정
def parse_legacy_date(date_str: str) -> datetime:
    return datetime.fromisoformat(date_str) + timedelta(hours=9)
```

---

## 9. 리팩토링 (Refactoring)

> "외부 동작은 변경하지 않으면서 내부 구조를 개선하는 과정"

### 리팩토링 전 원칙

```
리팩토링 전 반드시:
  1. 테스트가 있어야 한다 (동작 보장)
  2. 작은 단계로 진행한다
  3. 각 단계마다 테스트를 실행한다
  4. 커밋을 자주 한다
```

### 주요 리팩토링 기법

```python
# 1. 함수 추출 (Extract Function)
# Before
def process_order(order: dict) -> float:
    # 세금 계산
    subtotal = sum(item["price"] * item["qty"] for item in order["items"])
    tax_rate = 0.1 if order["country"] == "KR" else 0.2
    tax = subtotal * tax_rate
    # 배송비 계산
    weight = sum(item["weight"] for item in order["items"])
    shipping = 0 if weight < 5 else 5000
    return subtotal + tax + shipping

# After
def calculate_subtotal(items: list) -> float:
    return sum(item["price"] * item["qty"] for item in items)

def calculate_tax(subtotal: float, country: str) -> float:
    tax_rate = 0.1 if country == "KR" else 0.2
    return subtotal * tax_rate

def calculate_shipping(items: list) -> float:
    total_weight = sum(item["weight"] for item in items)
    return 0 if total_weight < 5 else 5000

def process_order(order: dict) -> float:
    subtotal = calculate_subtotal(order["items"])
    tax = calculate_tax(subtotal, order["country"])
    shipping = calculate_shipping(order["items"])
    return subtotal + tax + shipping

# 2. 조건식 단순화 (Simplify Conditional)
# Before
def get_user_status(user: dict) -> str:
    if user["is_active"] == True:
        if user["subscription"] != None:
            if user["subscription"]["expires_at"] > datetime.now():
                return "premium"
            else:
                return "expired"
        else:
            return "free"
    else:
        return "inactive"

# After (Early Return 패턴)
def get_user_status(user: dict) -> str:
    if not user["is_active"]:
        return "inactive"
    if user.get("subscription") is None:
        return "free"
    if user["subscription"]["expires_at"] <= datetime.now():
        return "expired"
    return "premium"
```

---

## 클린 코드 체크리스트

```
코드 리뷰 전 확인:

네이밍:
  [ ] 모든 변수/함수/클래스 이름이 의도를 명확히 표현하는가?
  [ ] 축약어나 약어가 없는가 (도메인 표준 제외)?
  [ ] 매직 넘버/문자열이 상수로 정의되어 있는가?

함수:
  [ ] 함수가 50줄 이하인가?
  [ ] 함수가 한 가지 일만 하는가?
  [ ] 인수가 3개 이하인가?
  [ ] 부수 효과(Side Effect)가 있다면 명확히 표시했는가?

코드 구조:
  [ ] 중복 코드가 없는가?
  [ ] 중첩이 4단계 이하인가?
  [ ] SRP를 지키는가?

주석:
  [ ] 불필요한 주석이 없는가?
  [ ] "왜"를 설명하는 주석이 있는가?
  [ ] TODO/FIXME가 이슈 번호와 함께 있는가?
```

---

## 정리

```
┌─────────────────────────────────────────────────────────────┐
│                  클린 코드 핵심 원칙                        │
├────────────────────────┬────────────────────────────────────┤
│ 의미 있는 이름          │ 의도가 드러나야 함                  │
│ 작은 함수               │ 한 가지 일만, 50줄 이하            │
│ SRP                     │ 클래스는 하나의 책임               │
│ DRY                     │ 중복 제거, 지식은 한 곳에           │
│ KISS                    │ 불필요한 복잡성 피하기              │
│ YAGNI                   │ 지금 필요한 것만 구현              │
│ 기술 부채               │ 인식하고 계획적으로 관리            │
│ 리팩토링                │ 작은 단계로, 테스트와 함께          │
└────────────────────────┴────────────────────────────────────┘
```

---

## 더 공부할 주제

1. **"Clean Code" (Robert C. Martin)**: 클린 코드의 바이블
2. **"Refactoring" (Martin Fowler)**: 리팩토링 카탈로그
3. **"The Pragmatic Programmer"**: 실용적인 개발자 마인드셋
