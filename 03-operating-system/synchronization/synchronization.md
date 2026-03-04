# 동기화 (Synchronization)

## 한 줄 정의
동기화란 여러 프로세스/스레드가 공유 자원에 동시에 접근할 때 발생하는 충돌을 방지하고, 올바른 실행 순서를 보장하는 기법이다.

> 비유: 공용 화장실(공유 자원)에 여러 사람이 몰릴 때, 잠금장치(뮤텍스)를 사용해 한 번에 한 명만 들어갈 수 있도록 하는 것.

---

## 핵심 개념

### 1. 경쟁 조건 (Race Condition)

```
  두 스레드가 공유 변수를 동시에 수정할 때 결과가 실행 순서에 따라 달라지는 현상.

  [예시] count = 0, 두 스레드가 각각 count++ 1000번씩

  기대값: 2000
  실제 결과: 1000~2000 사이 랜덤 (매 실행마다 다름!)

  [이유: count++ 는 3단계 작업]
  1. count 값 읽기  (READ)
  2. +1 계산        (ADD)
  3. 결과 저장      (WRITE)

  [경쟁 조건 발생 시나리오]
  Thread A              Thread B
  READ count = 0
                        READ count = 0   <- A가 저장하기 전에 읽음!
  ADD = 0 + 1 = 1
  WRITE count = 1
                        ADD = 0 + 1 = 1
                        WRITE count = 1  <- 1을 두 번 썼지만 최종 값은 1!

  두 번 증가했지만 결과는 1 (하나가 증발함!)

  [코드 예시]
  // Java - 안전하지 않은 예
  int count = 0;
  Thread t1 = new Thread(() -> { for(int i=0; i<1000; i++) count++; });
  Thread t2 = new Thread(() -> { for(int i=0; i<1000; i++) count++; });
  // 결과는 예측 불가!
```

### 2. 임계 영역 (Critical Section)

```
  공유 자원에 접근하는 코드 구간. 한 번에 하나의 스레드만 실행되어야 함.

  [임계 영역 구조]
  while (true) {
      // 진입 구역 (Entry Section)
      //   임계 영역 진입 허가 요청 (잠금 시도)

      // 임계 영역 (Critical Section)
      //   공유 자원 접근 코드 (이 부분이 위험!)
      count++;

      // 탈출 구역 (Exit Section)
      //   잠금 해제

      // 나머지 구역 (Remainder Section)
      //   임계 영역과 무관한 코드
  }

  [임계 영역 해결의 3가지 조건]

  1. 상호 배제 (Mutual Exclusion)
     한 번에 하나의 프로세스만 임계 영역에 진입 가능

  2. 진행 (Progress)
     임계 영역에 아무도 없을 때, 진입 원하는 프로세스는 진입 가능해야 함
     (무한 대기 불가)

  3. 한정 대기 (Bounded Waiting)
     임계 영역 진입 요청 후 유한한 시간 내에 반드시 진입 가능해야 함
     (기아 방지)
```

### 3. 뮤텍스 (Mutex - Mutual Exclusion)

```
  잠금(Lock)을 통해 임계 영역을 보호하는 기법.
  한 번에 하나의 스레드만 잠금을 획득 가능.

  [뮤텍스 동작]
  뮤텍스 상태: 잠금 해제 (Unlocked)

  Thread A: lock() 호출
  -> 뮤텍스 잠금 획득! 상태: 잠금 (Locked)
  -> 임계 영역 실행

  Thread B: lock() 호출 시도
  -> 이미 잠겨 있음 -> 대기! (블로킹)

  Thread A: unlock() 호출
  -> 뮤텍스 해제! 상태: 잠금 해제 (Unlocked)
  -> Thread B 깨어남 -> 잠금 획득 -> 실행

  [시각화]
  시간:   T1    T2    T3    T4    T5
  A: [획득]-[실행]-[해제]
  B:             [대기]--[획득]-[실행]

  [Java 예시]
  // synchronized 블록 = 뮤텍스
  class Counter {
      private int count = 0;
      private final Object lock = new Object();

      public void increment() {
          synchronized (lock) {      // 뮤텍스 잠금
              count++;               // 임계 영역
          }                          // 뮤텍스 해제 (자동)
      }
  }

  [Python 예시]
  import threading
  lock = threading.Lock()

  def increment():
      with lock:         # 잠금 획득
          count += 1     # 임계 영역
                         # 블록 종료 시 자동 해제

  [뮤텍스의 특징]
  - 소유권: 잠금을 획득한 스레드만 해제 가능
  - 재귀 뮤텍스: 같은 스레드가 여러 번 잠금 가능한 뮤텍스 (별도)
  - 데드락 주의: unlock()을 빠뜨리면 영원히 잠긴 상태
```

### 4. 세마포어 (Semaphore)

```
  정수형 카운터를 이용해 여러 개의 자원을 관리하는 동기화 도구.
  Dijkstra가 고안. P (wait/down) 와 V (signal/up) 두 연산만 사용.

  [이진 세마포어 (Binary Semaphore) - 값: 0 또는 1]
  뮤텍스와 유사. 차이: 소유권 개념 없음 (다른 스레드가 해제 가능)

  [카운팅 세마포어 (Counting Semaphore) - 값: 0 이상의 정수]
  여러 개의 자원 동시 허용.

  예: 데이터베이스 연결 풀에 연결 5개 허용
  sem = Semaphore(5)  <- 5개 자원

  Thread가 연결 요청: sem.wait()  -> 값 5->4->3->2->1->0
  값이 0이면 기다림

  Thread가 연결 반납: sem.signal() -> 값 0->1->... 대기 중인 스레드 깨움

  [P (wait/down) 연산]
  sem.wait():
      if sem > 0:
          sem -= 1    <- 자원 가져감
      else:
          스레드를 대기 큐에 넣고 블록

  [V (signal/up) 연산]
  sem.signal():
      if 대기 중인 스레드 있음:
          스레드 깨움  <- 자원 넘겨줌
      else:
          sem += 1     <- 자원 반납

  [카운팅 세마포어 시각화]
  초기 sem = 3 (자원 3개)

  A 진입: sem=2  [A 실행]
  B 진입: sem=1  [A,B 실행]
  C 진입: sem=0  [A,B,C 실행]
  D 진입 시도: sem=0 -> 대기!
  A 종료: sem=1, D 깨어남  [B,C,D 실행]
```

### 5. 뮤텍스 vs 세마포어 비교

```
  +--------------------+------------------+------------------+
  | 항목               | 뮤텍스           | 세마포어         |
  +--------------------+------------------+------------------+
  | 값                 | 0 또는 1 (잠금)  | 0 이상 정수      |
  | 소유권             | 있음             | 없음             |
  |                    | (획득한 스레드만 |                  |
  |                    |  해제 가능)      |                  |
  | 허용 스레드 수     | 1개              | N개              |
  | 목적               | 상호 배제        | 자원 카운팅,     |
  |                    |                  | 신호(시그널링)   |
  | 사용 예            | 파일 쓰기,       | DB 연결 풀,      |
  |                    | 전역 변수 보호   | 생산자-소비자    |
  +--------------------+------------------+------------------+

  [언제 뮤텍스? 언제 세마포어?]
  뮤텍스: "이 코드는 한 번에 하나만 실행되어야 해"
  세마포어: "이 자원은 동시에 N개까지 허용해"
             "A가 완료되면 B에게 신호 보내야 해"
```

### 6. 모니터 (Monitor)

```
  뮤텍스보다 고수준의 동기화 추상화. 객체 + 뮤텍스 + 조건 변수의 조합.
  Java의 synchronized, Python의 threading.Condition이 모니터 구현체.

  [모니터 구조]
  +----------------------------------+
  |         Monitor                  |
  |  +----------------------------+  |
  |  |  공유 데이터 (변수들)       |  |
  |  +----------------------------+  |
  |  +----------------------------+  |
  |  |  조건 변수 (Condition Var) |  |
  |  |  - wait(): 조건 충족까지   |  |
  |  |           잠금 풀고 대기   |  |
  |  |  - notify(): 대기 스레드  |  |
  |  |           하나 깨움        |  |
  |  |  - notifyAll(): 전부 깨움 |  |
  |  +----------------------------+  |
  |  +----------------------------+  |
  |  |  메서드들                  |  | <- 한 번에 하나만 실행
  |  |  (자동으로 상호 배제)      |  |    (내장 뮤텍스)
  |  +----------------------------+  |
  +----------------------------------+

  장점: 잠금/해제를 언어/런타임이 자동 관리 -> 실수 줄어듦
  단점: 언어 지원이 필요, 세마포어보다 유연성 낮음
```

### 7. 생산자-소비자 문제 (Producer-Consumer Problem)

```
  동기화의 대표적 예시.
  생산자: 데이터 생성 후 버퍼에 넣음
  소비자: 버퍼에서 데이터 꺼내 처리
  버퍼: 고정 크기 (N개 슬롯)

  [문제 상황]
  1. 버퍼가 꽉 차면: 생산자 대기 (더 넣을 공간 없음)
  2. 버퍼가 비면: 소비자 대기 (꺼낼 데이터 없음)
  3. 생산자-소비자가 동시에 버퍼 접근하면: 경쟁 조건

  [해결 - 세마포어 사용]
  mutex = Semaphore(1)    <- 버퍼 접근 상호 배제
  empty = Semaphore(N)    <- 빈 슬롯 수 (처음 N개)
  full  = Semaphore(0)    <- 채운 슬롯 수 (처음 0개)

  Producer:                       Consumer:
  while True:                     while True:
      data = produce()                empty.signal() <- 빈 슬롯 +1
      empty.wait()  <- 빈칸 확인      mutex.wait()   <- 버퍼 잠금
      mutex.wait()  <- 버퍼 잠금      data = buffer.get()
      buffer.put(data)                mutex.signal() <- 버퍼 해제
      mutex.signal()<- 버퍼 해제      full.wait()    <- 찬 슬롯 확인
      full.signal() <- 찬칸 +1        consume(data)

  [시각화]
  버퍼: [_][_][_][_][_]  (N=5, 처음 빈 상태)

  생산자 생산:
  [A][_][_][_][_]  empty=4, full=1
  [A][B][_][_][_]  empty=3, full=2
  [A][B][C][_][_]  empty=2, full=3

  소비자 소비:
  [_][B][C][_][_]  empty=3, full=2  (A 소비)
  [_][_][C][_][_]  empty=4, full=1  (B 소비)

  실제 사용 예:
  - 웹 서버의 요청 큐
  - Kafka의 토픽 (생산자: 서비스, 소비자: 다른 서비스)
  - 비디오 스트리밍 (네트워크 수신 -> 버퍼 -> 재생)
```

---

## 스핀락 vs 블로킹 락

```
  [스핀락 (Spinlock)]
  잠금 획득 실패 시 CPU를 점유하며 반복 확인 (바쁜 대기, Busy Waiting)

  while (lock == LOCKED) {
      // 아무것도 안 하면서 계속 확인 (CPU 낭비!)
  }
  lock = LOCKED;

  장점: 잠금 대기 시간이 매우 짧을 때 효율적 (컨텍스트 스위칭 비용 없음)
  단점: CPU를 계속 소모, 대기 시간이 길면 비효율

  사용처: OS 커널 내부, 멀티코어 CPU에서 짧은 임계 구역

  ---

  [블로킹 락 (Blocking Lock = 뮤텍스)]
  잠금 획득 실패 시 스레드를 재우고 깨어날 때까지 CPU 양보

  lock() {
      if (locked) {
          sleep(); // 스레드 잠재움 (CPU 다른 작업에 양보)
      }
  }

  장점: 대기 중 CPU 낭비 없음
  단점: 컨텍스트 스위칭 비용 (sleep/wakeup)

  사용처: 대기 시간이 길 수 있는 일반적인 상황

  [요약]
  짧게 기다린다면 -> 스핀락
  오래 기다린다면 -> 뮤텍스
```

---

## 실전 예시

### Java에서 synchronized vs ReentrantLock

```java
// 방법 1: synchronized (간단, 자동 해제)
class SafeCounter {
    private int count = 0;

    public synchronized void increment() {
        count++;  // 자동으로 this 객체에 대한 뮤텍스 획득/해제
    }
}

// 방법 2: ReentrantLock (명시적, 더 많은 기능)
import java.util.concurrent.locks.ReentrantLock;

class SafeCounter {
    private int count = 0;
    private ReentrantLock lock = new ReentrantLock();

    public void increment() {
        lock.lock();  // 명시적 잠금
        try {
            count++;
        } finally {
            lock.unlock();  // 반드시 해제! (finally로 보장)
        }
    }
}

// ReentrantLock 추가 기능:
// - tryLock(): 잠금 시도, 실패 시 기다리지 않고 false 반환
// - lockInterruptibly(): 대기 중 인터럽트 가능
// - fairness: 대기 순서 보장 옵션
```

---

## 면접 포인트

**Q1. 뮤텍스와 세마포어의 차이점은?**
> 뮤텍스는 소유권 개념이 있어 잠금을 획득한 스레드만 해제할 수 있고 한 번에 하나의 스레드만 허용합니다. 세마포어는 소유권이 없고 카운터 값에 따라 N개의 스레드를 동시에 허용할 수 있습니다. 스레드 간 신호 전달에도 세마포어를 사용합니다.

**Q2. 경쟁 조건(Race Condition)이란?**
> 여러 스레드가 공유 자원에 동시에 접근하고 수정할 때, 실행 순서에 따라 결과가 달라지는 현상입니다. 예를 들어 count++ 연산은 읽기-증가-쓰기의 3단계로, 두 스레드가 동시에 수행하면 하나의 증가가 유실될 수 있습니다.

**Q3. 데드락 없이 뮤텍스를 안전하게 사용하는 방법은?**
> 항상 try-finally 또는 try-with-resources로 잠금 해제를 보장하고, 여러 잠금을 사용할 때는 항상 동일한 순서로 획득하며, 잠금 보유 시간을 최소화합니다.

**Q4. 생산자-소비자 문제를 실제로 어디서 볼 수 있나요?**
> 메시지 큐(Kafka, RabbitMQ)가 대표적입니다. API 게이트웨이(생산자)가 요청을 큐에 넣고, 워커 서비스(소비자)가 꺼내 처리합니다. 운영체제의 I/O 버퍼, 비디오 스트리밍의 재생 버퍼도 생산자-소비자 패턴입니다.

---

## TODO(human)

```
직접 실험해보기:

1. Race Condition 체험:
   Python으로 두 스레드가 count를 각각 100만번 증가시키는 코드 작성
   -> 결과가 200만이 아님을 확인
   -> threading.Lock()으로 수정 후 200만 확인

2. 생산자-소비자 구현:
   Python queue.Queue (스레드 안전한 내장 큐)를 사용해서
   생산자 2개, 소비자 3개로 실제 동작하는 코드 작성해보기

3. Deadlock 실험:
   두 스레드가 서로의 Lock을 기다리는 코드 작성 후
   프로그램이 멈추는 것 확인

4. 생각해보기:
   - Node.js는 싱글 스레드인데 왜 동기화 문제가 덜 발생하는가?
   - Python의 GIL(Global Interpreter Lock)은 무엇이고
     멀티스레딩에서 어떤 영향을 미치는가?
   - 데이터베이스의 트랜잭션 격리 수준은 동기화와 어떻게 연관되는가?
```

---

> 깊이 공부할 개념: **락 프리(Lock-Free) / 비차단(Non-blocking) 알고리즘** - CAS(Compare-And-Swap) 같은 원자적 하드웨어 명령어를 사용해 잠금 없이 스레드 안전을 보장하는 기법. Java의 AtomicInteger, ConcurrentLinkedQueue 등이 이를 활용한다. 고성능 시스템의 핵심 기술.
