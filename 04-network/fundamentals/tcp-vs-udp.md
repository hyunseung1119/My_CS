# TCP vs UDP

## 한 줄 정의

TCP(Transmission Control Protocol)는 신뢰성 있는 순서 보장 전송을 제공하고, UDP(User Datagram Protocol)는 빠른 전송을 위해 신뢰성을 포기한 프로토콜이다.

---

## 핵심 개념

### 한눈에 비교

```
특징          | TCP                    | UDP
-------------|------------------------|------------------------
연결 방식     | 연결 지향 (Connection)  | 비연결 (Connectionless)
신뢰성        | 보장 (재전송 있음)      | 미보장 (재전송 없음)
순서 보장     | 보장                   | 미보장
속도          | 느림                   | 빠름
오버헤드      | 큼 (헤더 20바이트+)    | 작음 (헤더 8바이트)
흐름제어      | 있음                   | 없음
혼잡제어      | 있음                   | 없음
사용 예       | HTTP, FTP, 이메일      | DNS, 게임, 스트리밍, VoIP
```

---

### TCP 3-way Handshake (연결 수립)

TCP 연결을 시작하기 전, 클라이언트와 서버는 반드시 3단계 핸드셰이크를 수행한다.

```
Client                          Server
  |                               |
  |------- SYN (seq=x) --------->|  1단계: 연결 요청
  |        "나 연결할게"           |         (SYNchronize)
  |                               |
  |<-- SYN-ACK (seq=y, ack=x+1) -|  2단계: 수락 + 연결 요청
  |    "알았어, 나도 연결할게"      |         (SYNchronize + ACKnowledge)
  |                               |
  |------- ACK (ack=y+1) ------->|  3단계: 수락 확인
  |        "확인!"                |         (ACKnowledge)
  |                               |
  |======= 데이터 전송 가능 =======|
```

- SYN: Synchronize (동기화 요청)
- ACK: Acknowledge (확인 응답)
- seq: Sequence Number (순서 번호)
- ack: Acknowledgement Number (확인 번호)

---

### TCP 4-way Handshake (연결 종료)

연결 종료는 양방향이므로 4단계가 필요하다.

```
Client                          Server
  |                               |
  |------- FIN (seq=x) --------->|  1단계: 클라이언트 종료 요청
  |        "나 이제 보낼 거 없어" |
  |                               |
  |<------ ACK (ack=x+1) --------|  2단계: 확인 (서버는 아직 데이터 보낼 수 있음)
  |                               |         [TIME_WAIT 상태 시작]
  |                               |
  |<------ FIN (seq=y) ----------|  3단계: 서버도 종료 요청
  |        "나도 이제 보낼 거 없어"|
  |                               |
  |------- ACK (ack=y+1) ------->|  4단계: 최종 확인
  |                               |
  |--- [TIME_WAIT 대기 후 종료] --|  클라이언트: 2MSL 대기 후 완전 종료
```

TIME_WAIT: 마지막 ACK가 유실될 경우 서버의 FIN 재전송에 응답하기 위해 대기한다.

---

### TCP 흐름 제어 (Flow Control)

수신자가 처리할 수 있는 속도에 맞게 송신 속도를 조절한다.

```
   수신자 버퍼 (Receive Buffer)

   +----+----+----+----+----+----+
   | D1 | D2 | D3 |    |    |    |  <- 현재 버퍼 상태
   +----+----+----+----+----+----+
   |<-- 사용 중 -->|<-- 여유 공간 -->|
          3칸                3칸

   수신자: "윈도우 크기(rwnd) = 3 남았어. 3개까지만 보내!"
   송신자: "알겠어, 3개씩만 보낼게"

   [슬라이딩 윈도우 (Sliding Window)]

   Sender: [1][2][3][4][5][6][7][8]
                ^         ^
                |         |
              ACK됨      윈도우 끝 (더 못 보냄)
```

---

### TCP 혼잡 제어 (Congestion Control)

네트워크 자체의 혼잡 상태를 감지하여 송신 속도를 조절한다.

```
전송 속도
    ^
    |                    *
    |                  *   *
    |               *        *
    |            *             * (패킷 손실 감지)
    |          *                 \
    |        *                    * (속도 급감)
    |  ssthresh=64                  *
    |      *                          *
    |    *                              *
    | * (Slow Start: 지수 증가)
    +-------------------------------------------------> 시간

단계:
1. Slow Start    : 전송량을 1부터 지수적으로 증가 (2배씩)
2. Congestion Avoidance : ssthresh 이후 선형 증가 (+1씩)
3. Fast Retransmit : 3개의 중복 ACK -> 즉시 재전송
4. Fast Recovery : 혼잡 감지 시 ssthresh 절반으로 줄임
```

---

### UDP 통신 과정

UDP는 별도의 연결 없이 바로 데이터를 전송한다.

```
Client                          Server
  |                               |
  |---- Datagram1 (데이터) ------>|  순서 보장 없음
  |---- Datagram3 (데이터) ------>|  손실 가능
  |---- Datagram2 (데이터) ------>|  빠름
  |                               |
  |<--- 응답 없음 / 또는 응답 ----|  응답을 기다리지 않음
```

---

### UDP 사용처

```
[게임]
  - 1ms 지연도 허용 불가
  - 패킷 하나 손실 > 재전송 기다림
  - FPS, MOBA 게임: UDP 선택

[스트리밍 (Netflix, YouTube)]
  - 약간의 화질 저하 > 버퍼링
  - 실시간 스트리밍에 적합
  - (단, YouTube는 HTTP/3 QUIC 기반 UDP 사용)

[DNS 조회]
  - 단순 요청-응답 구조
  - 실패 시 재시도 로직을 애플리케이션에서 처리
  - UDP 53번 포트 사용

[VoIP (인터넷 전화)]
  - 실시간 음성 > 패킷 손실 허용
  - TCP 재전송 대기 시 목소리 끊김
```

---

## 실전 예시

### HTTP/1.1 vs HTTP/3의 전송 계층 차이

```
HTTP/1.1, HTTP/2:
  [HTTP 요청] -> [TCP 연결 (3-way handshake)] -> [TLS 핸드셰이크]
  -> 총 2-3 RTT(왕복 시간) 지연

HTTP/3 (QUIC 기반):
  [HTTP 요청] -> [UDP + QUIC (연결+암호화 동시)]
  -> 최초: 1-2 RTT, 재연결: 0 RTT (0-RTT)
  -> 신뢰성을 UDP 위에서 QUIC이 직접 구현
```

### TCP 연결 확인 명령어

```bash
# 현재 TCP 연결 상태 확인
netstat -an

# 출력 예시:
# Proto  Local          Foreign         State
# TCP    0.0.0.0:80    0.0.0.0:0       LISTENING
# TCP    192.168.1.1:80  1.2.3.4:50123  ESTABLISHED
# TCP    192.168.1.1:80  5.6.7.8:50456  TIME_WAIT
```

---

## 면접 포인트

### Q1. TCP와 UDP의 차이를 설명하세요.

```
TCP: 전화 통화 - 연결 설정 후 양방향 통신, 끊어지면 알 수 있음
UDP: 편지 발송 - 연결 없이 전송, 도착 여부 확인 불가
```

### Q2. 3-way handshake가 왜 3번인가? 2번은 안 되나?

2번(SYN + SYN-ACK)으로는 클라이언트가 서버의 SYN-ACK를 받았는지 서버가 알 수 없다.
3번째 ACK로 "서버 -> 클라이언트" 방향 연결도 확인한다.

```
SYN:     Client -> Server 방향 연결 요청
SYN-ACK: Server -> Client 방향 연결 요청 + Client 요청 확인
ACK:     Client -> Server 방향 Server 요청 확인  (이게 없으면 서버는 클라이언트가 받았는지 모름)
```

### Q3. TIME_WAIT 상태란?

```
연결 종료 후 클라이언트가 2MSL(Maximum Segment Lifetime) 동안 대기하는 상태.
이유: 마지막 ACK 유실 시 서버가 FIN을 재전송하는데, 이에 응답하기 위해 대기.
문제: 대량의 단기 연결에서 포트 고갈 문제 발생 가능.
해결: SO_REUSEADDR 소켓 옵션, 연결 풀링(Connection Pooling).
```

### Q4. 흐름제어 vs 혼잡제어 차이는?

```
흐름제어 (Flow Control):
  - 대상: 수신자 (Receiver)
  - 문제: 수신자 버퍼가 넘치지 않도록
  - 방법: 슬라이딩 윈도우 (rwnd)

혼잡제어 (Congestion Control):
  - 대상: 네트워크 (Network)
  - 문제: 라우터/중간 노드가 혼잡해지지 않도록
  - 방법: Slow Start, AIMD (cwnd)
```

> 더 공부할 개념: QUIC 프로토콜, TCP BBR 혼잡제어 알고리즘, Nagle 알고리즘
