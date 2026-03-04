# REST API

## 한 줄 정의

REST(Representational State Transfer)는 HTTP를 기반으로 자원(Resource)을 URI로 표현하고, HTTP 메서드로 CRUD 작업을 수행하는 아키텍처 스타일이다.

---

## 핵심 개념

### REST의 6가지 원칙

```
1. 클라이언트-서버 분리 (Client-Server)
   +----------+     HTTP 요청/응답     +----------+
   |  Client  | <------------------> |  Server  |
   | (UI 담당)|                       | (데이터 담당)|
   +----------+                       +----------+
   -> 각자 독립적으로 발전 가능

2. 무상태 (Stateless)
   요청1: [사용자 정보 포함] -> 서버 처리 -> 응답
   요청2: [사용자 정보 포함] -> 서버 처리 -> 응답  <- 서버는 이전 요청을 기억 안 함
   -> 확장성(Scalability) 향상, 서버 부담 감소

3. 캐시 가능 (Cacheable)
   GET /users/42 -> 응답 + Cache-Control: max-age=3600
   -> 클라이언트/중간서버가 캐시 가능
   -> 성능 향상, 서버 부하 감소

4. 균일한 인터페이스 (Uniform Interface)
   - 리소스 식별: URI로 자원 식별
   - 표현을 통한 조작: JSON/XML로 자원 표현
   - 자기 서술적 메시지: 요청만 보고 처리 방법 이해 가능
   - HATEOAS: 응답에 다음 행동 링크 포함

5. 계층 시스템 (Layered System)
   Client -> [로드밸런서] -> [캐시 서버] -> [API 서버] -> [DB]
   클라이언트는 직접 연결된 서버만 알면 됨

6. 코드 온 디맨드 (Code on Demand) - 선택
   서버가 클라이언트에 실행 가능한 코드 전송 (JavaScript 등)
```

---

### RESTful URI 설계 원칙

```
[좋은 URI 설계 vs 나쁜 URI 설계]

나쁜 예시 (동사 사용, RPC 스타일):
  GET  /getUsers
  POST /createUser
  POST /deleteUser?id=1
  GET  /getUserById?id=1

좋은 예시 (명사 사용, REST 스타일):
  GET    /users           <- 목록 조회
  POST   /users           <- 생성
  GET    /users/1         <- 단건 조회
  PUT    /users/1         <- 전체 수정
  PATCH  /users/1         <- 부분 수정
  DELETE /users/1         <- 삭제

[중첩 리소스]
  GET    /users/1/posts        <- 사용자 1의 게시글 목록
  GET    /users/1/posts/5      <- 사용자 1의 5번 게시글
  POST   /users/1/posts        <- 사용자 1의 게시글 생성

[필터링, 정렬, 페이지네이션]
  GET /users?role=admin&sort=name&page=2&limit=20
```

---

### HTTP 메서드 - CRUD 매핑

```
+--------+------------------+------------------+--------------------+
| 메서드 | 컬렉션(/users)   | 단일 자원(/users/1)| 응답 코드         |
+--------+------------------+------------------+--------------------+
| GET    | 목록 반환        | 단건 반환         | 200 OK             |
| POST   | 새 자원 생성     | -                | 201 Created        |
| PUT    | -                | 전체 교체        | 200 OK             |
| PATCH  | -                | 부분 수정        | 200 OK             |
| DELETE | -                | 삭제             | 204 No Content     |
+--------+------------------+------------------+--------------------+

POST /users 응답:
{
  "id": 42,
  "name": "김철수",
  "_links": {                        <- HATEOAS
    "self":  { "href": "/users/42" },
    "edit":  { "href": "/users/42", "method": "PUT" },
    "delete":{ "href": "/users/42", "method": "DELETE" }
  }
}
```

---

### 상태 코드 활용

```
[성공]
GET    -> 200 OK           (+ 응답 바디)
POST   -> 201 Created      (+ Location: /users/42)
PUT    -> 200 OK           (수정된 자원 반환)
DELETE -> 204 No Content   (바디 없음)

[클라이언트 오류]
400 Bad Request       : 요청 형식 오류, 유효성 검사 실패
401 Unauthorized      : 인증 토큰 없음/만료
403 Forbidden         : 권한 없음 (다른 사람의 자원)
404 Not Found         : 자원 없음
409 Conflict          : 충돌 (중복 이메일 등)

[서버 오류]
500 Internal Server Error : 예상치 못한 서버 오류
503 Service Unavailable   : 서비스 불가 (점검, 과부하)
```

---

### REST vs GraphQL vs gRPC 비교

```
+------------+----------------+----------------+------------------+
| 항목        | REST           | GraphQL        | gRPC             |
+------------+----------------+----------------+------------------+
| 데이터 형식 | JSON/XML       | JSON           | Protocol Buffers |
| 엔드포인트  | 여러 개        | 단일 (/graphql)| 메서드 기반      |
| 오버패칭    | 있음           | 없음 (원하는  | 없음             |
|            |                | 필드만 요청)   |                  |
| 언더패칭    | 있음           | 없음           | 없음             |
| 버전 관리   | /v1/, /v2/     | 스키마 진화    | 패키지 버전      |
| 캐싱        | HTTP 캐시 사용  | 복잡 (POST)   | 어려움           |
| 실시간      | Polling/SSE/WS | Subscription  | Streaming RPC    |
| 사용처      | 일반 API       | 복잡한 쿼리   | 마이크로서비스   |
|            |                | 모바일 최적화  | 내부 통신        |
+------------+----------------+----------------+------------------+

[REST 오버패칭 예시]
GET /users/1
-> { "id": 1, "name": "김철수", "email": "...", "address": "...", ... }
-> 이름만 필요한데 전체 응답 옴

[GraphQL 해결]
query { user(id: 1) { name } }
-> { "data": { "user": { "name": "김철수" } } }
-> 필요한 필드만 반환

[gRPC 특징]
syntax = "proto3";
message User { int32 id = 1; string name = 2; }
service UserService { rpc GetUser(UserRequest) returns (User); }
-> 강타입, 빠른 직렬화, HTTP/2 기반
```

---

## 실전 예시

### RESTful API 설계 예시 (블로그)

```
[자원 정의]
- 게시글: /posts
- 댓글:   /posts/{postId}/comments
- 태그:   /posts/{postId}/tags

[API 목록]
GET    /posts                    게시글 목록 (페이지네이션)
POST   /posts                    게시글 작성
GET    /posts/{id}               게시글 상세
PUT    /posts/{id}               게시글 수정
DELETE /posts/{id}               게시글 삭제
GET    /posts/{id}/comments      댓글 목록
POST   /posts/{id}/comments      댓글 작성
DELETE /posts/{id}/comments/{cid} 댓글 삭제
GET    /posts?tag=nodejs&sort=created_at&order=desc  필터+정렬

[버전 관리]
URI 버전:    /v1/posts, /v2/posts (명확, 캐시 용이)
헤더 버전:   Accept: application/vnd.api+json;version=1
```

### API 응답 구조 표준화

```json
{
  "success": true,
  "data": {
    "id": 1,
    "title": "REST API 완전정복"
  },
  "meta": {
    "page": 1,
    "total": 100,
    "perPage": 20
  },
  "errors": null
}
```

---

## 면접 포인트

### Q1. REST의 무상태(Stateless)가 왜 중요한가?

```
서버가 세션을 저장하지 않으므로:
- 어떤 서버가 요청을 받아도 처리 가능
- 수평 확장(Scale-out) 용이
- 서버 장애 시 다른 서버로 즉시 전환

단점:
- 매 요청에 인증 정보 포함 필요 (토큰 크기 증가)
- 세션 기반보다 복잡한 인증 로직
```

### Q2. PUT vs PATCH 차이는?

```
PUT: 자원 전체 교체
  PUT /users/1 { "name": "김철수" }
  -> email, address 등 미포함 필드는 null로 초기화

PATCH: 자원 부분 수정
  PATCH /users/1 { "name": "김철수" }
  -> name만 변경, 나머지 필드 유지

멱등성:
  PUT: 멱등 (여러 번 실행해도 결과 동일)
  PATCH: 멱등이 아닐 수 있음 (구현에 따라 다름)
```

### Q3. REST API 버전 관리 방법은?

```
1. URI 버전:     GET /v1/users      (가장 명확, 캐시 용이)
2. 쿼리 파라미터: GET /users?version=1
3. 헤더 버전:    Accept: application/vnd.company.v1+json
4. 커스텀 헤더:  X-API-Version: 1

권장: URI 버전 (직관적, 브라우저에서도 접근 가능)
```

### Q4. REST vs GraphQL 언제 어떤 걸 써야 하나?

```
REST 선택:
  - 단순 CRUD API
  - 공개 API (캐싱 중요)
  - 팀이 REST에 익숙

GraphQL 선택:
  - 클라이언트별 데이터 요구사항이 다를 때
  - 모바일 앱 (오버패칭 최소화 -> 데이터 절약)
  - 복잡한 관계 데이터 (한 번의 요청으로 조회)
```

> 더 공부할 개념: HATEOAS 구현, OpenAPI(Swagger) 스펙, API Gateway 패턴, Rate Limiting 구현
