# HTTP / HTTPS

## 한 줄 정의

HTTP(HyperText Transfer Protocol)는 웹에서 클라이언트와 서버가 데이터를 주고받는 요청-응답 프로토콜이며, HTTPS는 TLS로 암호화된 HTTP이다.

---

## 핵심 개념

### HTTP 요청/응답 구조

```
[HTTP 요청 (Request)]
+--------------------------------------------------+
| POST /api/users HTTP/1.1                         |  <- 요청 라인 (메서드, 경로, 버전)
| Host: example.com                                |
| Content-Type: application/json                   |  <- 헤더
| Authorization: Bearer eyJhbGci...               |
| Content-Length: 27                               |
|                                                  |  <- 빈 줄 (헤더 끝)
| {"name": "김철수", "age": 25}                    |  <- 바디 (Body)
+--------------------------------------------------+

[HTTP 응답 (Response)]
+--------------------------------------------------+
| HTTP/1.1 201 Created                             |  <- 상태 라인 (버전, 코드, 메시지)
| Content-Type: application/json                   |
| Set-Cookie: session=abc123; HttpOnly             |  <- 헤더
| Cache-Control: no-cache                          |
|                                                  |  <- 빈 줄
| {"id": 42, "name": "김철수"}                     |  <- 바디
+--------------------------------------------------+
```

---

### HTTP 메서드 (Methods)

```
메서드    | 의미          | 멱등성 | 안전성 | 바디
---------|--------------|--------|--------|------
GET      | 리소스 조회   | O      | O      | X
POST     | 리소스 생성   | X      | X      | O
PUT      | 리소스 전체 교체| O    | X      | O
PATCH    | 리소스 부분 수정| X    | X      | O
DELETE   | 리소스 삭제   | O      | X      | 선택
HEAD     | 헤더만 조회   | O      | O      | X
OPTIONS  | 허용 메서드 확인| O   | O      | X

멱등성 (Idempotent): 여러 번 요청해도 결과가 동일
안전성 (Safe): 서버 상태를 변경하지 않음
```

---

### HTTP 상태 코드 (Status Codes)

```
1xx - 정보 (Informational)
  100 Continue        : 요청 계속 진행 가능

2xx - 성공 (Success)
  200 OK              : 성공
  201 Created         : 생성 성공 (POST)
  204 No Content      : 성공, 응답 바디 없음 (DELETE)

3xx - 리다이렉션 (Redirection)
  301 Moved Permanently : 영구 이동 (캐시됨)
  302 Found             : 임시 이동
  304 Not Modified      : 캐시 사용 (If-None-Match, ETag)

4xx - 클라이언트 오류 (Client Error)
  400 Bad Request     : 잘못된 요청 (파라미터 오류)
  401 Unauthorized    : 인증 필요 (로그인 안 함)
  403 Forbidden       : 권한 없음 (로그인은 됐지만 접근 불가)
  404 Not Found       : 리소스 없음
  409 Conflict        : 충돌 (중복 생성 등)
  422 Unprocessable   : 유효성 검사 실패
  429 Too Many Requests: 요청 횟수 초과 (Rate Limiting)

5xx - 서버 오류 (Server Error)
  500 Internal Server Error : 서버 내부 오류
  502 Bad Gateway           : 게이트웨이 오류 (업스트림 실패)
  503 Service Unavailable   : 서비스 불가 (과부하, 점검)
  504 Gateway Timeout       : 게이트웨이 타임아웃
```

---

### HTTPS / TLS 핸드셰이크

TLS(Transport Layer Security)는 HTTP 데이터를 암호화하는 프로토콜이다.

```
Client                              Server
  |                                    |
  |-- ClientHello ------------------>  |  TLS 버전, 지원 암호화 목록
  |   (지원 TLS 버전, Cipher Suites)   |
  |                                    |
  |<-- ServerHello ------------------  |  선택된 암호화 방식
  |<-- Certificate ------------------  |  서버 인증서 (공개키 포함)
  |<-- ServerHelloDone --------------  |
  |                                    |
  |  [인증서 검증: CA 체인 확인]        |
  |  [서버 공개키 추출]                 |
  |                                    |
  |-- ClientKeyExchange ------------>  |  Pre-Master Secret 전송
  |   (서버 공개키로 암호화)           |  (서버만 복호화 가능)
  |-- ChangeCipherSpec ------------->  |
  |-- Finished (암호화됨) ---------->  |
  |                                    |
  |<-- ChangeCipherSpec --------------  |
  |<-- Finished (암호화됨) ----------  |
  |                                    |
  |====== 암호화된 HTTP 통신 시작 =====|

[대칭키 생성 과정]
Client Random + Server Random + Pre-Master Secret
-> Master Secret -> 세션 키 (대칭키) 생성
```

---

### HTTP 버전 비교

#### HTTP/1.1 vs HTTP/2 vs HTTP/3

```
[HTTP/1.1 - 1999]
요청1 -----> 응답1 -----> 요청2 -----> 응답2
|<-------- 순서대로 --------->|
- 요청/응답이 순차 처리 (HOL Blocking)
- 텍스트 기반 헤더
- Keep-Alive: 연결 재사용 가능 (but 하나씩)

[HTTP/2 - 2015]
      +---> 스트림1 (요청1/응답1)
      +---> 스트림2 (요청2/응답2)  <- 멀티플렉싱
      +---> 스트림3 (요청3/응답3)
- 하나의 TCP 연결에서 여러 스트림 동시 처리
- 바이너리 프레임 기반
- 헤더 압축 (HPACK)
- 서버 푸시 (Server Push)
- TCP 수준의 HOL Blocking은 여전히 존재

[HTTP/3 - 2022]
- UDP 기반 QUIC 프로토콜 사용
- 스트림별 독립 오류 처리 (HOL Blocking 완전 해결)
- 연결 설정: 1-RTT (재연결: 0-RTT)
- 연결 ID 기반 (IP 변경 시에도 연결 유지)
- 모바일 환경에 유리

HTTP 버전 비교표:
기반     | HTTP/1.1 | HTTP/2  | HTTP/3
--------|----------|---------|--------
전송 계층 | TCP      | TCP     | UDP(QUIC)
멀티플렉싱| X        | O       | O
헤더 압축 | X        | O(HPACK)| O(QPACK)
HOL 차단 | 있음      | TCP수준 | 없음
0-RTT    | X        | X       | O
암호화    | 선택     | 사실상필수| 필수
```

---

### Keep-Alive (연결 유지)

```
[Keep-Alive 없음 (HTTP/1.0 기본)]
연결 -> 요청 -> 응답 -> 연결 해제
연결 -> 요청 -> 응답 -> 연결 해제  <- 매번 3-way handshake!

[Keep-Alive 있음 (HTTP/1.1 기본)]
연결 -> 요청 -> 응답 -> 요청 -> 응답 -> ... -> 연결 해제
        (하나의 연결 재사용)

헤더 예시:
Connection: keep-alive
Keep-Alive: timeout=5, max=1000
```

---

### 쿠키 vs 세션 관련 헤더

```
서버 -> 클라이언트 (쿠키 설정):
Set-Cookie: session_id=abc123; Path=/; HttpOnly; Secure; SameSite=Strict
            |              |     |          |        |         |
            값             경로  JS접근불가  HTTPS만  CSRF방어  도메인제한

클라이언트 -> 서버 (쿠키 전송):
Cookie: session_id=abc123
```

---

## 실전 예시

### HTTP 요청/응답 흐름

```
브라우저: "https://api.example.com/users/42 를 GET 요청"

1. DNS 조회: api.example.com -> 1.2.3.4
2. TCP 연결: 1.2.3.4:443
3. TLS 핸드셰이크
4. HTTP 요청 전송:
   GET /users/42 HTTP/2
   Host: api.example.com
   Authorization: Bearer token123

5. 서버 응답:
   HTTP/2 200 OK
   Content-Type: application/json
   {"id": 42, "name": "김철수"}

6. 브라우저 렌더링
```

---

## 면접 포인트

### Q1. GET과 POST의 차이는?

```
GET:
  - URL에 파라미터 포함 (?key=value)
  - 데이터 노출 (북마크, 캐시 가능)
  - 멱등, 안전 -> 조회에 사용
  - 길이 제한 있음 (브라우저마다 다름)

POST:
  - 바디에 데이터 포함 (숨겨짐)
  - 캐시 안 됨
  - 멱등 X -> 생성/변경에 사용
  - 길이 제한 없음

주의: GET도 바디를 가질 수 있지만 표준적이지 않음
```

### Q2. 401과 403의 차이는?

```
401 Unauthorized: 인증(Authentication) 실패
  -> "누구세요? 로그인이 필요합니다"

403 Forbidden: 인가(Authorization) 실패
  -> "당신은 알지만 권한이 없습니다"
```

### Q3. HTTPS는 어떻게 보안을 보장하나?

```
1. 기밀성 (Confidentiality): 대칭키 암호화로 데이터 암호화
2. 무결성 (Integrity): MAC으로 데이터 변조 감지
3. 인증 (Authentication): CA 인증서로 서버 신원 확인

-> 중간자 공격(MITM) 방어
-> 도청 방어
-> 위장 방어
```

### Q4. HTTP/2 멀티플렉싱이란?

```
HTTP/1.1: 하나의 TCP 연결에서 한 번에 하나의 요청만 처리
         -> 6개 요청 = 6개 TCP 연결 (브라우저 제한)

HTTP/2: 하나의 TCP 연결에서 여러 스트림을 동시에 처리
        -> 6개 요청 = 1개 TCP 연결의 6개 스트림
        -> HOL(Head-of-Line) Blocking 완화 (애플리케이션 계층)
```

> 더 공부할 개념: TLS 1.3의 개선점, HTTP 캐시 전략 (ETag, Cache-Control), HSTS(HTTP Strict Transport Security)
