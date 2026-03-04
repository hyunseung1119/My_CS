# WebSocket

## 한 줄 정의

WebSocket은 하나의 TCP 연결 위에서 클라이언트와 서버가 실시간으로 양방향 통신할 수 있는 프로토콜로, HTTP의 요청-응답 한계를 극복한다.

---

## 핵심 개념

### HTTP vs WebSocket 통신 비교

```
[HTTP - 단방향, 요청-응답]

Client          Server
  |                |
  |--- 요청1 ----->|
  |<-- 응답1 ------|
  |                |  <- 연결 종료
  |--- 요청2 ----->|  <- 새 연결
  |<-- 응답2 ------|
  |                |

문제: 서버가 먼저 데이터를 보낼 수 없음!
     클라이언트가 계속 폴링(Polling)해야 함

[WebSocket - 양방향, 지속 연결]

Client          Server
  |                |
  |=== 연결 수립 ==|  (한 번만!)
  |                |
  |--- 메시지 ---->|
  |<-- 메시지 -----|
  |<-- 메시지 -----|  <- 서버가 먼저 보낼 수 있음!
  |--- 메시지 ---->|
  |                |
  |=== 연결 유지 ==|  (계속)
```

---

### WebSocket 핸드셰이크 과정

WebSocket 연결은 HTTP 업그레이드 요청으로 시작된다.

```
Client                              Server
  |                                    |
  |--- HTTP 업그레이드 요청 ---------->|
  |                                    |
  | GET /chat HTTP/1.1                 |
  | Host: example.com                  |
  | Upgrade: websocket                 |  <- WebSocket으로 업그레이드 요청
  | Connection: Upgrade                |
  | Sec-WebSocket-Key: dGhlIHNhbXBsZQ==|  <- 클라이언트 랜덤 키 (Base64)
  | Sec-WebSocket-Version: 13          |
  |                                    |
  |<--- HTTP 101 Switching Protocols --|
  |                                    |
  | HTTP/1.1 101 Switching Protocols   |
  | Upgrade: websocket                 |
  | Connection: Upgrade                |
  | Sec-WebSocket-Accept: s3pPLMBiT....|  <- 서버 검증 응답 (SHA-1 해시)
  |                                    |
  |======= WebSocket 연결 수립 ========|
  |                                    |
  |<--- ping frame --------------------|  <- 연결 유지 확인
  |--- pong frame -------------------->|
  |                                    |
  |<--- {"type": "message", ...} ------|  <- 서버가 먼저 데이터 전송!
  |--- {"type": "chat", "msg": "안녕"} >|
  |                                    |
  |--- Close Frame ------------------->|  <- 연결 종료 요청
  |<--- Close Frame -------------------|
```

---

### WebSocket 프레임 구조

```
WebSocket 데이터 단위: 프레임 (Frame)

+--+---+---+---+-------+------+-------------------+
|F |RSV|RSV|RSV| Opcode|Mask  |    Payload        |
|I |1  |2  |3  |       |      |    Length         |
|N |   |   |   |       |      |                   |
+--+---+---+---+-------+------+-------------------+
|              Masking Key (클라이언트만 사용)      |
+---------------------------------------------------+
|              Payload Data                        |
+---------------------------------------------------+

Opcode 종류:
  0x0 = 연속 프레임 (Continuation)
  0x1 = 텍스트 프레임
  0x2 = 바이너리 프레임
  0x8 = 연결 종료
  0x9 = Ping
  0xA = Pong
```

---

### 실시간 통신 방법 비교

```
[1. 폴링 (Polling)]
Client          Server
  |--- 요청 ---->|  "새 메시지 있어?"
  |<-- 없음 -----|
  |--- 요청 ---->|  "새 메시지 있어?" (1초 후)
  |<-- 없음 -----|
  |--- 요청 ---->|  "새 메시지 있어?" (1초 후)
  |<-- 메시지 ---|  "있어!"
단점: 불필요한 요청 다수, 지연 발생

[2. 롱 폴링 (Long Polling)]
Client          Server
  |--- 요청 ---->|  "새 메시지 기다릴게" (연결 유지)
  |              |  ...(대기)...
  |<-- 메시지 ---|  (메시지 있을 때 응답)
  |--- 요청 ---->|  바로 다시 연결
단점: 서버 연결 점유, 헤더 오버헤드

[3. SSE (Server-Sent Events)]
Client          Server
  |--- GET /stream -->|  (단 한 번의 요청)
  |<--- 데이터1 ------|  서버 -> 클라이언트 (단방향)
  |<--- 데이터2 ------|
  |<--- 데이터3 ------|
  특징: HTTP 기반, 단방향, 자동 재연결 지원

[4. WebSocket]
양방향, 저지연, 바이너리 지원, 별도 프로토콜

비교표:
방식          | 방향      | 프로토콜 | 오버헤드 | 실시간성
-------------|----------|---------|---------|--------
Polling      | 단방향    | HTTP    | 높음    | 낮음
Long Polling | 단방향    | HTTP    | 중간    | 중간
SSE          | 서버->클라 | HTTP   | 낮음    | 높음
WebSocket    | 양방향    | WS/WSS  | 최소    | 최고
```

---

### WebSocket 사용처

```
[채팅 애플리케이션]
  사용자A ---[WS]--> 서버 ---[WS]--> 사용자B
  -> 메시지를 즉시 전달, 폴링 불필요

[실시간 알림]
  서버 이벤트 --> 사용자 브라우저 즉시 알림
  (새 주문, 배송 상태 변경 등)

[협업 도구]
  Google Docs: 여러 명이 동시 편집 -> 변경사항 즉시 동기화

[온라인 게임]
  플레이어 위치, 상태를 실시간 동기화
  (단, FPS 게임은 지연에 민감해 UDP 선호)

[주식/코인 시세]
  가격 변동을 실시간으로 푸시

[IoT 모니터링]
  센서 데이터를 실시간 대시보드에 표시
```

---

### Socket.IO

WebSocket의 추상화 라이브러리로, 자동 폴백과 편의 기능을 제공한다.

```
[Socket.IO 특징]

WebSocket 지원 -> WebSocket 사용
WebSocket 미지원 -> 롱 폴링으로 자동 폴백

추가 기능:
- 룸(Room): 특정 그룹에만 메시지 전송
- 네임스페이스: /chat, /game 으로 채널 분리
- 자동 재연결 (Reconnection)
- 이벤트 기반 API

[서버 코드 예시 - Node.js]
io.on('connection', (socket) => {
  socket.join('room1');                    // 룸 참가
  socket.emit('welcome', '연결됨!');       // 해당 클라이언트에만
  socket.to('room1').emit('new-user', {}); // room1의 다른 사람에게
  io.to('room1').emit('broadcast', {});    // room1 전체에게
});

[클라이언트 코드 예시]
const socket = io('https://example.com');
socket.on('welcome', (msg) => console.log(msg));
socket.emit('chat', { text: '안녕하세요' });
```

---

## 실전 예시

### 채팅방 메시지 흐름

```
사용자A          서버 (Node.js + Socket.IO)       사용자B
  |                        |                         |
  |-- WS 연결 ------------>|                         |
  |                        |<-- WS 연결 -------------|
  |                        |                         |
  |-- join 'room1' ------->|                         |
  |                        |<-- join 'room1' --------|
  |                        |                         |
  |-- msg: "안녕하세요" --->|                         |
  |                        |-- "안녕하세요" (broadcast)>|
  |                        |                         |
  |<-- "반가워요" ----------|<-- msg: "반가워요" ------|
```

### 연결 상태 관리

```
[클라이언트 상태 머신]

CONNECTING -> OPEN -> CLOSING -> CLOSED
    |           |         ^
    |           |---------|
    |         (close 이벤트)
    |
    v
  재연결 로직:
  - 지수 백오프 (1초 -> 2초 -> 4초 -> 8초...)
  - 최대 재시도 횟수 제한
  - 네트워크 복구 감지 후 재연결

WebSocket 상태 코드:
  ws.readyState:
  0 = CONNECTING
  1 = OPEN
  2 = CLOSING
  3 = CLOSED
```

---

## 면접 포인트

### Q1. WebSocket과 HTTP의 차이는?

```
HTTP:
  - 단방향: 클라이언트만 요청 가능
  - 비연속: 매 요청마다 연결 (Keep-Alive로 재사용 가능)
  - 무상태: 서버가 클라이언트 상태를 기억하지 않음
  - 오버헤드: 매 요청마다 헤더 전송

WebSocket:
  - 양방향: 서버도 먼저 데이터 전송 가능
  - 지속 연결: 한 번 연결 후 계속 유지
  - 상태 유지: 연결 상태 지속
  - 효율적: 프레임 헤더가 작음 (2~14바이트)
```

### Q2. SSE vs WebSocket 언제 어떤 걸 쓰나?

```
SSE (Server-Sent Events):
  - 서버 -> 클라이언트 단방향으로 충분할 때
  - 알림, 뉴스피드, 진행 상황 표시
  - HTTP 기반 -> 기존 인프라 그대로 사용
  - 자동 재연결 내장

WebSocket:
  - 양방향 통신이 필요할 때
  - 채팅, 게임, 협업 도구
  - 바이너리 데이터 전송 필요 시
  - 더 낮은 지연이 필요할 때
```

### Q3. WebSocket의 보안 고려사항은?

```
1. WSS(WebSocket Secure) 사용: TLS 암호화
2. 인증 토큰 검증: 연결 시 토큰 확인 (쿠키 또는 쿼리 파라미터)
3. Origin 검증: 허가된 도메인만 연결 허용
4. 메시지 유효성 검사: 수신 데이터 검증 (XSS 방지)
5. Rate Limiting: 메시지 전송 횟수 제한
6. DoS 방지: 연결 수, 메시지 크기 제한
```

### Q4. 수만 명의 WebSocket 연결을 어떻게 처리하나?

```
[스케일링 문제]
서버 A: 사용자1, 사용자2 연결
서버 B: 사용자3, 사용자4 연결
사용자1이 사용자3에게 메시지 -> 서버 A에서 서버 B로?

[해결책]
1. 메시지 브로커 (Redis Pub/Sub, Kafka)
   서버 A -> Redis 발행 -> 서버 B 구독 -> 사용자3에게 전달

2. Sticky Session (Nginx ip_hash)
   같은 사용자는 항상 같은 서버로 라우팅

3. 수평 확장 + Pub/Sub 조합이 실무 표준
```

> 더 공부할 개념: WebRTC(P2P 실시간 통신), STOMP 프로토콜(WebSocket 위 메시지 형식), Socket.IO 내부 동작 원리
