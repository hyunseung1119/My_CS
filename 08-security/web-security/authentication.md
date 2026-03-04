# 인증/인가 심화 (Authentication & Authorization)

## 1. 세션 기반 vs 토큰 기반 인증

### 세션 기반 인증 (Session-Based Authentication)

```
[세션 기반 인증 흐름]

클라이언트                    서버                      DB/메모리
    |                          |                           |
    |--- POST /login --------> |                           |
    |    {id, password}        |                           |
    |                          |--- 자격증명 검증 -------> |
    |                          |<-- 사용자 정보 ---------- |
    |                          |                           |
    |                          |--- 세션 생성 -----------> |
    |                          |    SessionID: "abc123"    |
    |                          |    userId: 42             |
    |                          |    expiry: 30min          |
    |                          |                           |
    |<-- Set-Cookie: --------- |
    |    sessionId=abc123       |
    |                          |
    |--- GET /profile -------> |
    |    Cookie: sessionId=abc123
    |                          |--- 세션 조회 -----------> |
    |                          |<-- 세션 데이터 ---------- |
    |                          |    userId: 42, 유효       |
    |<-- 200 프로필 데이터 ---- |
```

**장단점**:
```
세션 기반
+------------------------------+------------------------------+
| 장점                         | 단점                         |
+------------------------------+------------------------------+
| 즉시 세션 무효화 가능        | 서버 메모리 사용             |
| 구현이 단순                  | 수평 확장 어려움             |
| CSRF 방어 용이               | (여러 서버 간 세션 공유 필요)|
|                              | 모바일 앱과 궁합이 안 좋음   |
+------------------------------+------------------------------+
```

### 토큰 기반 인증 (Token-Based Authentication)

```
[JWT 기반 인증 흐름]

클라이언트                    서버
    |                          |
    |--- POST /login --------> |
    |    {id, password}        |
    |                          |--- 자격증명 검증
    |                          |--- JWT 생성
    |                          |    (서명 포함)
    |<-- {token: "eyJ..."} --- |
    |                          |
    |    토큰 저장 (localStorage/Cookie)
    |                          |
    |--- GET /profile -------> |
    |    Authorization:         |
    |    Bearer eyJ...         |
    |                          |--- JWT 검증
    |                          |    (서명 확인, 만료 확인)
    |<-- 200 프로필 데이터 ---- |
```

**장단점**:
```
토큰 기반 (JWT)
+------------------------------+------------------------------+
| 장점                         | 단점                         |
+------------------------------+------------------------------+
| 서버 상태 없음 (Stateless)   | 토큰 무효화 어려움           |
| 수평 확장 용이               | 토큰 크기가 큼               |
| 마이크로서비스에 적합         | XSS 공격 시 탈취 위험        |
| 모바일/SPA에 적합            | 서명 알고리즘 선택 중요      |
+------------------------------+------------------------------+
```

---

## 2. JWT 구조 (JSON Web Token)

```
JWT = Header.Payload.Signature

eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjQyLCJleHAiOjE3MDAwMDAwMDB9.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
|___________________________|.|___________________________|.|__________________________|
          Header                        Payload                     Signature
```

### Header (헤더)

```json
{
  "alg": "HS256",  // 서명 알고리즘 (HMAC SHA-256)
  "typ": "JWT"     // 토큰 타입
}
```

**알고리즘 종류**:
```
+----------+---------------+------------------------------------------+
| 알고리즘  | 유형          | 설명                                     |
+----------+---------------+------------------------------------------+
| HS256    | 대칭키        | HMAC + SHA-256. 시크릿 하나로 서명+검증  |
| RS256    | 비대칭키      | RSA + SHA-256. 개인키 서명, 공개키 검증  |
| ES256    | 비대칭키      | ECDSA + SHA-256. RS256보다 키가 짧음     |
| none     | 없음          | 서명 없음 (절대 사용 금지!)              |
+----------+---------------+------------------------------------------+
```

### Payload (페이로드)

```json
{
  // 표준 클레임 (Registered Claims)
  "iss": "https://auth.example.com",  // 발급자 (Issuer)
  "sub": "42",                         // 주체 (Subject) - 사용자 ID
  "aud": "https://api.example.com",   // 대상 (Audience)
  "exp": 1700000000,                   // 만료 시간 (Expiration)
  "iat": 1699996400,                   // 발급 시간 (Issued At)
  "jti": "unique-token-id",            // JWT ID (재사용 방지)

  // 커스텀 클레임 (Custom Claims)
  "role": "admin",
  "email": "user@example.com"
}
```

**주의**: Payload는 Base64로 인코딩만 됨 (암호화 아님! 누구나 읽을 수 있음)

### Signature (서명)

```
[HS256 서명 생성]

HMAC-SHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  SECRET_KEY
)

-> 서명의 목적: 데이터가 변조되지 않았음을 검증
-> 서버만 SECRET_KEY를 알기 때문에 위조 불가
```

### JWT 구현 예시

```javascript
const jwt = require('jsonwebtoken');

// 토큰 생성
function generateTokens(userId) {
  const accessToken = jwt.sign(
    {
      sub: userId,
      type: 'access'
    },
    process.env.JWT_SECRET,
    {
      expiresIn: '15m',      // 짧은 만료 시간 (15분)
      algorithm: 'HS256'
    }
  );

  const refreshToken = jwt.sign(
    {
      sub: userId,
      type: 'refresh'
    },
    process.env.JWT_REFRESH_SECRET,
    {
      expiresIn: '7d',       // 긴 만료 시간 (7일)
      algorithm: 'HS256'
    }
  );

  return { accessToken, refreshToken };
}

// 토큰 검증
function verifyToken(token) {
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    return { valid: true, payload: decoded };
  } catch (err) {
    if (err.name === 'TokenExpiredError') {
      return { valid: false, reason: 'expired' };
    }
    return { valid: false, reason: 'invalid' };
  }
}

// Refresh Token으로 Access Token 재발급
app.post('/auth/refresh', async (req, res) => {
  const { refreshToken } = req.body;

  const result = jwt.verify(refreshToken, process.env.JWT_REFRESH_SECRET);
  if (!result.valid) {
    return res.status(401).json({ error: '유효하지 않은 refresh token' });
  }

  // DB에서 refresh token이 블랙리스트에 없는지 확인
  const isBlacklisted = await TokenBlacklist.exists(refreshToken);
  if (isBlacklisted) {
    return res.status(401).json({ error: '만료된 token' });
  }

  const { accessToken } = generateTokens(result.payload.sub);
  res.json({ accessToken });
});
```

### Access Token + Refresh Token 패턴

```
[Dual Token 전략]

Access Token:
  - 짧은 만료 (15분)
  - API 요청마다 사용
  - 탈취되어도 피해 최소화

Refresh Token:
  - 긴 만료 (7일~30일)
  - Access Token 재발급에만 사용
  - HttpOnly Cookie에 저장 (XSS 방지)
  - DB에 저장하여 무효화 가능

[Token 갱신 흐름]

클라이언트              서버
    |                     |
    |-- API 요청 -------> |
    |   (Access Token)    |
    |<-- 401 Expired ---- |
    |                     |
    |-- POST /refresh --> |
    |   (Refresh Token)   |
    |-- 새 Access Token - |
    |                     |
    |-- API 요청 재시도 -> |
    |   (새 Access Token) |
    |<-- 200 성공 ------- |
```

---

## 3. OAuth 2.0 플로우

### OAuth 2.0 개념

```
OAuth 2.0의 역할
+------------------+-------------------------------------------+
| 역할              | 설명                                      |
+------------------+-------------------------------------------+
| Resource Owner   | 사용자 (데이터 소유자)                    |
| Client           | 서드파티 앱 (우리가 만드는 앱)            |
| Authorization    | 인증 서버 (Google, Kakao 등)              |
| Server           |                                           |
| Resource Server  | API 서버 (사용자 데이터를 가진 서버)       |
+------------------+-------------------------------------------+
```

### Authorization Code Flow (권장)

```
[OAuth 2.0 Authorization Code Flow]

사용자          우리 앱(Client)       인증 서버(Google)    리소스 서버
  |                  |                      |                   |
  |-- 로그인 클릭 -> |                      |                   |
  |                  |-- 302 Redirect ----> |                   |
  |                  |   client_id,         |                   |
  |                  |   redirect_uri,      |                   |
  |                  |   scope,             |                   |
  |                  |   state              |                   |
  |<----- 구글 로그인 페이지 -------------- |                   |
  |                  |                      |                   |
  |-- 구글 로그인 -> |                      |                   |
  |                  |                      |                   |
  |<----- 302 Redirect (code=abc) -------- |                   |
  |       redirect_uri?code=abc&state=xyz  |                   |
  |                  |                      |                   |
  |                  |<-- 인증 코드(abc) --- |                   |
  |                  |                      |                   |
  |                  |-- POST /token -----> |                   |
  |                  |   code=abc,          |                   |
  |                  |   client_secret      |                   |
  |                  |                      |                   |
  |                  |<-- access_token ---- |                   |
  |                  |   refresh_token      |                   |
  |                  |                      |                   |
  |                  |-- GET /userinfo -----------------------> |
  |                  |   Authorization: Bearer access_token     |
  |                  |<-- 사용자 정보 -------------------------  |
```

### PKCE (Proof Key for Code Exchange)

```
[PKCE - 모바일/SPA에서 Authorization Code 보안 강화]

클라이언트 측:
  1. code_verifier 생성 (랜덤 문자열)
  2. code_challenge = SHA256(code_verifier) - BASE64URL 인코딩

인증 요청:
  /authorize?
    code_challenge=xxxx&
    code_challenge_method=S256

토큰 요청:
  /token?
    code=abc&
    code_verifier=yyyy    <- 원본값 전송

서버 검증:
  SHA256(code_verifier) === code_challenge? -> 코드 탈취 방지!
```

### OAuth 2.0 Grant Types

```
Grant Types 비교
+--------------------+--------------------------------------------+----------+
| Grant Type         | 사용 시나리오                              | 보안     |
+--------------------+--------------------------------------------+----------+
| Authorization Code | 웹 앱, 서버 있는 경우                      | 높음     |
| + PKCE             | SPA, 모바일 앱                             | 높음     |
| Client Credentials | 서버 간 통신 (M2M)                        | 높음     |
| Implicit           | (구버전 SPA - 더 이상 권장 안 함)          | 낮음     |
| Resource Owner     | 직접 자격증명 수집 (레거시)                | 낮음     |
| Password           | (OAuth 2.1에서 제거됨)                     |          |
+--------------------+--------------------------------------------+----------+
```

---

## 4. RBAC vs ABAC

### RBAC (Role-Based Access Control)

```
[RBAC 구조]

사용자(User)
    |
    v
역할(Role)
    |
    v
권한(Permission)
    |
    v
리소스(Resource)

예시:
Alice -> [Admin 역할] -> [users:read, users:write, users:delete]
Bob   -> [User 역할]  -> [users:read]
Carol -> [Manager 역할] -> [users:read, reports:read]
```

```javascript
// RBAC 구현 예시
const roles = {
  admin: ['users:read', 'users:write', 'users:delete', 'reports:read'],
  manager: ['users:read', 'reports:read'],
  user: ['users:read:own'],  // 자신의 데이터만
};

function checkPermission(userRole, requiredPermission) {
  const permissions = roles[userRole] || [];
  return permissions.includes(requiredPermission);
}

// 미들웨어
function authorize(permission) {
  return (req, res, next) => {
    if (!checkPermission(req.user.role, permission)) {
      return res.status(403).json({ error: '권한 없음' });
    }
    next();
  };
}

app.delete('/api/users/:id', authenticate, authorize('users:delete'), deleteUser);
```

### ABAC (Attribute-Based Access Control)

```
[ABAC 구조]

접근 결정 = f(주체 속성, 객체 속성, 환경 속성, 정책)

주체 속성: 부서=IT, 직급=시니어, 국가=KR
객체 속성: 분류=기밀, 부서=IT, 소유자=Alice
환경 속성: 시간=09:00-18:00, 위치=사내IP, 요일=평일

정책:
"IT 부서 + 시니어 이상 + 사내 접근 -> 기밀 문서 읽기 허용"
```

```javascript
// ABAC 정책 엔진
function evaluatePolicy(subject, resource, environment, action) {
  // 정책 목록
  const policies = [
    {
      description: 'IT 부서 직원은 사내에서 기밀 문서 읽기 가능',
      condition: (s, r, e) =>
        s.department === r.department &&
        r.classification === 'confidential' &&
        e.isOfficeNetwork &&
        action === 'read',
      effect: 'allow'
    },
    {
      description: '주말 외부 접근 차단',
      condition: (s, r, e) =>
        !e.isOfficeNetwork && e.isWeekend,
      effect: 'deny'
    }
  ];

  // deny가 allow보다 우선
  for (const policy of policies) {
    if (policy.condition(subject, resource, environment)) {
      if (policy.effect === 'deny') return false;
    }
  }

  return policies.some(p =>
    p.effect === 'allow' && p.condition(subject, resource, environment)
  );
}
```

### RBAC vs ABAC 비교

```
+------------------+----------------------+----------------------+
| 기준             | RBAC                 | ABAC                 |
+------------------+----------------------+----------------------+
| 복잡성           | 단순                 | 복잡                 |
| 유연성           | 낮음                 | 높음                 |
| 성능             | 빠름                 | 느림 (정책 평가)     |
| 관리             | 역할 관리만          | 속성+정책 관리       |
| 적합한 규모      | 소~중규모            | 대규모, 복잡한 규칙  |
| 사용 예          | 일반 웹앱            | 금융, 의료, 정부     |
+------------------+----------------------+----------------------+
```

---

## 5. 비밀번호 해싱 (Password Hashing)

### 왜 단순 해시는 안 되는가?

```
[레인보우 테이블 공격]

사전에 미리 계산된 해시값 테이블:
"password"  -> "5f4dcc3b5aa765d61d8327de..."
"123456"    -> "e10adc3949ba59abbe56e057..."
"qwerty"    -> "d8578edf8458ce06fbc5bb76..."

DB에서 해시 탈취 -> 레인보우 테이블 비교 -> 즉시 원문 확인!

[솔트(Salt)로 방어]

솔트: 각 사용자마다 고유한 랜덤 값

Hash("password" + "랜덤솔트ABC") = "전혀다른해시값1"
Hash("password" + "랜덤솔트XYZ") = "전혀다른해시값2"

같은 비밀번호도 솔트가 다르면 해시값이 완전히 다름!
-> 레인보우 테이블 무력화
```

### bcrypt vs argon2

```
비밀번호 해싱 알고리즘 비교
+----------+---------------+------------------------------------------+
| 알고리즘  | 특징          | 권장 설정                                |
+----------+---------------+------------------------------------------+
| bcrypt   | 시간 검증됨   | cost=12 (로그인 0.5초 정도)              |
|          | 최대 72바이트 |                                          |
|          | 솔트 자동 생성|                                          |
+----------+---------------+------------------------------------------+
| argon2id | 최신 권장     | memory=64MB, iterations=3, parallelism=4 |
|          | 메모리 집약적 | (2015 PHC 우승)                          |
|          | GPU 공격 저항 |                                          |
+----------+---------------+------------------------------------------+
| scrypt   | 메모리 집약적 | N=32768, r=8, p=1                        |
|          | (중간 정도)   |                                          |
+----------+---------------+------------------------------------------+
```

### bcrypt 구현

```javascript
const bcrypt = require('bcrypt');

// 비밀번호 저장 (회원가입)
async function hashPassword(plainPassword) {
  const saltRounds = 12; // 2^12 = 4096 iterations
  const hash = await bcrypt.hash(plainPassword, saltRounds);
  // 해시에 솔트 포함됨: "$2b$12$솔트값해시값"
  return hash;
}

// 비밀번호 검증 (로그인)
async function verifyPassword(plainPassword, storedHash) {
  const isMatch = await bcrypt.compare(plainPassword, storedHash);
  return isMatch;
}

// 사용 예시
async function register(email, password) {
  // 비밀번호 강도 검증
  if (password.length < 8) {
    throw new Error('비밀번호는 8자 이상이어야 합니다');
  }

  const hashedPassword = await hashPassword(password);

  await User.create({
    email,
    password: hashedPassword,  // 해시만 저장, 평문 절대 저장 금지!
  });
}
```

### argon2 구현

```javascript
const argon2 = require('argon2');

async function hashPassword(password) {
  return argon2.hash(password, {
    type: argon2.argon2id,        // argon2id 권장 (i+d 혼합)
    memoryCost: 2 ** 16,          // 64MB
    timeCost: 3,                   // 반복 횟수
    parallelism: 1,               // 병렬 처리
  });
}

async function verifyPassword(hash, password) {
  return argon2.verify(hash, password);
}
```

---

## 6. 완전한 인증 시스템 설계

```
[프로덕션 레벨 인증 아키텍처]

클라이언트
    |
    v
[Rate Limiter] - 로그인 5회/15분 제한
    |
    v
[인증 엔드포인트 POST /auth/login]
    |
    +-- 입력 검증 (zod)
    |   email: 이메일 형식
    |   password: 최소 8자
    |
    +-- 사용자 조회 (이메일로)
    |   -> 없으면 "자격증명이 올바르지 않습니다" (사용자 존재 유출 방지)
    |
    +-- bcrypt.compare(입력 비밀번호, DB 해시)
    |   -> 실패 시 로그인 실패 횟수 증가
    |   -> 5회 실패 시 계정 잠금 + 이메일 알림
    |
    +-- 성공 시:
    |   - Access Token 생성 (15분, Payload: {sub, role})
    |   - Refresh Token 생성 (7일, DB에도 저장)
    |   - Refresh Token -> HttpOnly Cookie
    |   - Access Token -> 응답 Body
    |
    v
[클라이언트]
    - Access Token: 메모리에만 저장 (localStorage X)
    - Refresh Token: HttpOnly Cookie (자동 관리)
```

## 학습 포인트

1. **JWT Payload는 암호화 아님**: Base64 디코딩으로 누구나 읽을 수 있다. 민감 정보 절대 포함 금지.
2. **Refresh Token의 존재 이유**: Access Token을 짧게 유지하면서도 사용자 경험을 해치지 않기 위함.
3. **bcrypt cost factor**: 서버 성능에 맞게 조정. 로그인당 0.1~0.5초가 적당.

> 다음 학습: [암호화 심화](../crypto/encryption.md)
