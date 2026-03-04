# 04. 네트워크 (Network)

네트워크는 컴퓨터들이 서로 통신하기 위한 규칙과 구조의 집합이다.
인터넷, 웹, API, 보안 모두 네트워크 개념 위에 구축된다.

---

## 전체 구조

```
04-network/
|
+-- fundamentals/          # 네트워크 기초
|   +-- osi-7-layer.md    # OSI 7계층 모델
|   +-- tcp-vs-udp.md     # TCP vs UDP
|   +-- ip-addressing.md  # IP 주소 체계
|
+-- protocols/             # 주요 프로토콜
|   +-- http-https.md     # HTTP / HTTPS
|   +-- dns.md            # DNS
|
+-- web/                   # 웹 통신
|   +-- rest-api.md       # REST API
|   +-- websocket.md      # WebSocket
|   +-- cookie-session-token.md  # 인증 방식
|
+-- security/              # 네트워크 보안
    +-- network-security.md
```

---

## 학습 로드맵

```
[1단계: 기초]
OSI 7계층 --> TCP/UDP --> IP 주소
     |              |
     v              v
[2단계: 프로토콜]
HTTP/HTTPS --> DNS --> REST API
     |
     v
[3단계: 웹 통신]
WebSocket --> 쿠키/세션/JWT
     |
     v
[4단계: 보안]
SSL/TLS --> 방화벽 --> 취약점
```

---

## 핵심 토픽 요약

| 파일 | 핵심 키워드 | 면접 빈출도 |
|------|------------|------------|
| OSI 7계층 | PDU, 캡슐화, 디캡슐화 | ★★★★★ |
| TCP vs UDP | 3-way handshake, 신뢰성 | ★★★★★ |
| IP 주소 | 서브넷, NAT, CIDR | ★★★★☆ |
| HTTP/HTTPS | TLS, 상태코드, HTTP/2 | ★★★★★ |
| DNS | 재귀 쿼리, A레코드 | ★★★★☆ |
| REST API | 무상태, GraphQL 비교 | ★★★★★ |
| WebSocket | 양방향, SSE 비교 | ★★★★☆ |
| 쿠키/세션/JWT | OAuth 2.0 | ★★★★★ |
| 네트워크 보안 | CORS, XSS, CSRF | ★★★★☆ |

---

## 네트워크 전체 그림

```
사용자 브라우저
      |
      | HTTPS (TLS)
      v
  [DNS 조회] --> 도메인을 IP로 변환
      |
      v
  [인터넷 라우팅] --> IP + TCP 패킷 전달
      |
      v
  [서버 방화벽/로드밸런서]
      |
      v
  [웹 서버] --> HTTP 요청 처리
      |
      v
  [REST API / WebSocket]
      |
      v
  [인증: 쿠키 / 세션 / JWT]
```

---

## 면접 단골 질문 TOP 10

1. OSI 7계층을 설명하고, TCP/IP와의 차이는?
2. TCP 3-way handshake 과정을 그려보세요
3. HTTP vs HTTPS 차이와 TLS 동작 방식은?
4. DNS 조회 과정을 단계별로 설명하세요
5. REST의 6가지 원칙은?
6. 쿠키 vs 세션 vs JWT 토큰의 차이는?
7. WebSocket과 HTTP의 차이는?
8. CORS란 무엇이고 왜 필요한가?
9. 대칭키 vs 비대칭키 암호화 차이는?
10. TCP 흐름제어와 혼잡제어 차이는?

---

## 빠른 참고

- **포트 번호**: HTTP=80, HTTPS=443, DNS=53, SSH=22, FTP=21
- **IP 사설 대역**: 10.x.x.x / 172.16-31.x.x / 192.168.x.x
- **루프백**: 127.0.0.1 (localhost)
- **브로드캐스트**: 255.255.255.255
