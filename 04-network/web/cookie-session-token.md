# 인증 방식: 쿠키 vs 세션 vs JWT 토큰

## 한 줄 정의

웹 인증은 HTTP의 무상태(Stateless) 특성을 극복하여 사용자의 로그인 상태를 유지하는 메커니즘이며, 쿠키-세션 방식과 토큰(JWT) 방식이 주로 사용된다.

---

## 핵심 개념

### 왜 인증이 필요한가?

```
HTTP는 무상태(Stateless) 프로토콜:

요청1: GET /login  -> 로그인 성공
요청2: GET /mypage -> "누구세요?" <- 서버가 기억 못 함!

해결: 클라이언트가 "나 로그인한 사람이야"라는 증명을 매번 전송
```

---

### 쿠키 (Cookie)

```
[쿠키 동작 방식]

Client                          Server
  |                               |
  |-- POST /login (id, pw) ------>|
  |                               |  인증 처리
  |<-- 200 OK -------------------|
  |    Set-Cookie: user=kim123;  |  <- 쿠키 설정
  |    Path=/; HttpOnly          |
  |                               |
  |-- GET /mypage --------------->|
  |    Cookie: user=kim123       |  <- 브라우저 자동 첨부!
  |                               |
  |<-- 200 OK (마이페이지) --------|

[쿠키 속성]
이름=값; 옵션들

속성         | 의미
------------|------------------------------------------
Expires     | 만료 날짜 (없으면 세션 쿠키 -> 브라우저 닫으면 삭제)
Max-Age     | 유효 시간 (초)
Domain      | 쿠키를 전송할 도메인 (example.com이면 서브도메인도 포함)
Path        | 쿠키를 전송할 경로 (/ 이면 전체)
HttpOnly    | JavaScript에서 접근 불가 (XSS 방어)
Secure      | HTTPS에서만 전송
SameSite    | CSRF 방어 (Strict/Lax/None)

Set-Cookie: token=abc; Max-Age=3600; Path=/; HttpOnly; Secure; SameSite=Strict
```

---

### 세션 (Session)

```
[세션 기반 인증 동작 방식]

Client                    Server                  DB/Redis
  |                          |                       |
  |-- POST /login ----------->|                       |
  |   {id, pw}               |-- 사용자 조회 -------->|
  |                          |<-- 사용자 정보 --------|
  |                          |                       |
  |                          |-- 세션 생성 ---------->|
  |                          |   {sessionId: "xyz",  |
  |                          |    userId: 42,        |
  |                          |    expires: ...}      |
  |                          |<-- 저장 완료 ----------|
  |                          |                       |
  |<-- Set-Cookie: sid=xyz --|                       |
  |                          |                       |
  |-- GET /mypage ----------->|                       |
  |   Cookie: sid=xyz        |-- 세션 조회(xyz) ----->|
  |                          |<-- {userId: 42, ...} --|
  |<-- 200 OK (마이페이지) ---|                       |

[세션 저장소]
- 서버 메모리: 빠르지만 서버 재시작 시 소멸
- Redis: 빠르고 영속적, 다중 서버 공유 가능 (권장)
- DB: 느리지만 영속적

세션 ID 특징:
- 랜덤 문자열 (예측 불가능해야 함)
- 실제 사용자 정보는 서버에만 저장
- 쿠키에는 세션 ID만 저장
```

---

### JWT 토큰 (JSON Web Token)

```
[JWT 구조]

eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
.eyJ1c2VySWQiOjQyLCJuYW1lIjoi6rmA6ru87YKkIiwiaWF0IjoxNjE2MjM5MDIyLCJleHAiOjE2MTYzMjU0MjJ9
.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c

[헤더].[페이로드].[서명]

1. 헤더 (Header) - Base64 인코딩:
   {
     "alg": "HS256",  <- 서명 알고리즘
     "typ": "JWT"
   }

2. 페이로드 (Payload) - Base64 인코딩:
   {
     "userId": 42,
     "name": "김철수",
     "role": "admin",
     "iat": 1616239022,  <- 발급 시간 (issued at)
     "exp": 1616325422   <- 만료 시간 (expiration)
   }

3. 서명 (Signature):
   HMACSHA256(
     Base64(header) + "." + Base64(payload),
     SECRET_KEY           <- 서버만 아는 비밀키
   )

   서명 덕분에: 페이로드 변조 시 서명 불일치 -> 탐지!
```

---

### JWT 인증 동작 방식

```
Client                    Server
  |                          |
  |-- POST /login ----------->|
  |   {id, pw}               |  인증 처리
  |                          |  JWT 생성 (서명)
  |<-- 200 OK + JWT token ---|
  |   {token: "eyJ..."}      |
  |                          |
  |   토큰 저장:              |
  |   localStorage 또는       |
  |   HttpOnly 쿠키           |
  |                          |
  |-- GET /mypage ----------->|
  |   Authorization: Bearer eyJ...|
  |                          |  1. 토큰 서명 검증
  |                          |  2. 만료 시간 확인
  |                          |  3. 페이로드에서 userId 추출
  |<-- 200 OK (마이페이지) ---|  DB 조회 없이 처리!
```

---

### 세 가지 방식 종합 비교

```
항목          | 쿠키(단독)          | 세션              | JWT 토큰
-------------|--------------------|--------------------|------------------
저장 위치     | 클라이언트 (브라우저)| 서버 (Redis/DB)   | 클라이언트
서버 상태     | 무상태             | 상태 유지(Stateful)| 무상태
확장성        | 높음               | 낮음(서버 공유 필요)| 높음
로그아웃      | 쿠키 삭제          | 서버 세션 삭제    | 어려움(블랙리스트)
토큰 크기     | 작음               | 작음(ID만)        | 큼 (페이로드 포함)
보안          | XSS 취약 가능      | 서버 중앙 관리     | 서명으로 무결성 보장
DB 조회      | 필요               | 필요              | 불필요 (자체 검증)
토큰 탈취 시  | 세션 무효화 가능    | 세션 무효화 가능   | 만료 전까지 유효

사용 권장:
  전통적 웹앱: 쿠키 + 세션
  SPA + REST API: JWT (또는 HttpOnly 쿠키 + 갱신 토큰)
  마이크로서비스: JWT (서비스 간 인증 간편)
```

---

### JWT 보안 고려사항

```
[토큰 저장 위치 비교]

localStorage:
  장점: 간단, 용량 큼
  단점: XSS 공격 시 토큰 탈취 가능 (JS 접근 가능)

sessionStorage:
  장점: 탭 닫으면 삭제
  단점: 마찬가지로 XSS 취약

HttpOnly 쿠키:
  장점: JS 접근 불가 -> XSS 방어
  단점: CSRF 취약 (SameSite로 완화)

권장: HttpOnly + Secure + SameSite=Lax 쿠키에 저장

[Access Token + Refresh Token 패턴]

Access Token:  짧은 수명 (15분~1시간), API 요청에 사용
Refresh Token: 긴 수명 (7일~30일), 새 Access Token 발급에만 사용

흐름:
1. 로그인 -> Access Token (15분) + Refresh Token (7일)
2. API 요청 -> Access Token 사용
3. Access Token 만료 -> Refresh Token으로 새 Access Token 발급
4. Refresh Token 만료 -> 재로그인

Access Token 탈취 시: 최대 15분간만 위험
Refresh Token 탈취 시: 서버에서 무효화 가능 (DB 저장)
```

---

### OAuth 2.0 개요

```
[OAuth 2.0: 제3자 인증/인가]

소셜 로그인 ("구글로 로그인") 구조:

사용자       우리 앱 (Client)        구글 (Authorization Server)
  |                |                         |
  |-- "구글로 로그인" -->|                    |
  |                |-- 인가 요청 ----------->|
  |                |   client_id, scope      |
  |<-- 구글 로그인 화면 ---|                  |
  |-- 구글 ID/PW -------->|                  |
  |                |<-- Authorization Code --|
  |                |                         |
  |                |-- 코드 + 시크릿 ------->|
  |                |<-- Access Token --------|
  |                |                         |
  |                |-- API 요청 (Access Token)->|
  |                |   (구글 프로필 조회)     |
  |<-- 로그인 완료 ---|                       |

[OAuth 2.0 역할]
Resource Owner: 사용자 (리소스 소유자)
Client:         우리 앱 (제3자 앱)
Authorization Server: 구글/네이버 (인가 서버)
Resource Server: 구글 API (실제 데이터 서버)

[주요 Grant Type]
Authorization Code: 웹 앱 (가장 안전, 권장)
Client Credentials: 서버-서버 통신 (사용자 없음)
Implicit:          브라우저만의 앱 (구형, 권장 안 함)
PKCE:              SPA/모바일 (Authorization Code 확장)
```

---

## 실전 예시

### Express.js 세션 vs JWT 구현 비교

```javascript
// [세션 방식]
// 서버가 상태를 기억함
app.post('/login', (req, res) => {
  const user = authenticate(req.body); // DB 조회
  req.session.userId = user.id;        // 서버 메모리/Redis에 저장
  res.json({ success: true });
});

app.get('/mypage', (req, res) => {
  if (!req.session.userId) return res.status(401);
  // req.session.userId 사용
});

// [JWT 방식]
// 서버가 상태를 기억하지 않음
app.post('/login', (req, res) => {
  const user = authenticate(req.body);
  const token = jwt.sign({ userId: user.id }, SECRET, { expiresIn: '15m' });
  res.cookie('token', token, { httpOnly: true, secure: true });
});

app.get('/mypage', (req, res) => {
  const token = req.cookies.token;
  const payload = jwt.verify(token, SECRET); // 서명 검증 + 만료 확인
  // payload.userId 사용 (DB 조회 없음!)
});
```

---

## 면접 포인트

### Q1. 세션과 JWT의 차이는?

```
세션:
  - 서버에 상태 저장 (Stateful)
  - 즉시 무효화 가능 (서버에서 삭제)
  - 수평 확장 시 세션 공유 필요 (Redis)
  - 작은 쿠키 (세션 ID만)

JWT:
  - 서버에 상태 없음 (Stateless)
  - 만료 전 무효화 어려움 (블랙리스트 필요)
  - 수평 확장 쉬움 (서버 어디서나 검증 가능)
  - 큰 토큰 (페이로드 포함)
```

### Q2. JWT 토큰이 탈취되면 어떻게 하나?

```
문제: JWT는 서버가 상태를 안 가지므로 즉시 무효화 불가

해결책:
1. 짧은 만료 시간: Access Token을 15분 이내로 설정
2. Refresh Token 교체: 사용 시마다 새 Refresh Token 발급 (Rotation)
3. 블랙리스트: 탈취된 토큰을 Redis에 저장, 검증 시 확인
4. Refresh Token 무효화: 의심스러운 활동 시 서버에서 삭제
```

### Q3. 쿠키의 SameSite 속성 옵션별 차이는?

```
SameSite=Strict:
  - 크로스 사이트 요청 시 쿠키 전송 안 함
  - CSRF 완벽 방어, 단 외부 링크 클릭 시도 쿠키 미포함 (UX 불편)

SameSite=Lax (기본값):
  - GET 요청(링크 클릭, 직접 이동)은 쿠키 전송
  - POST 등 크로스 사이트 요청은 쿠키 미포함
  - CSRF 대부분 방어, UX 무난

SameSite=None:
  - 항상 쿠키 전송 (크로스 사이트도)
  - Secure 필수 (HTTPS만)
  - 제3자 서비스 임베딩 시 사용 (광고, SSO 등)
```

### Q4. OAuth와 JWT의 관계는?

```
OAuth 2.0: 인가(Authorization) 프레임워크
  -> "누구에게 어떤 권한을 줄 것인가"
  -> Access Token 형식을 지정하지 않음

JWT: 토큰 형식/표준
  -> OAuth Access Token을 JWT로 구현 가능
  -> OAuth 없이 JWT만 쓸 수도 있음

OIDC (OpenID Connect):
  -> OAuth 2.0 위에 인증(Authentication) 레이어 추가
  -> ID Token을 JWT 형식으로 반환
  -> "구글로 로그인" = OIDC 사용
```

> 더 공부할 개념: PKCE (Proof Key for Code Exchange), Refresh Token Rotation, 패스키(Passkey) / WebAuthn, 제로 트러스트 인증
