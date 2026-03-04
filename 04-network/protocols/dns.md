# DNS (Domain Name System)

## 한 줄 정의

DNS는 사람이 읽을 수 있는 도메인 이름(예: google.com)을 컴퓨터가 통신에 사용하는 IP 주소로 변환하는 인터넷의 전화번호부이다.

---

## 핵심 개념

### DNS 계층 구조

```
                         . (루트)
                        /|\
                       / | \
                      /  |  \
                    .com .net .org .kr ...  <- 최상위 도메인 (TLD)
                   /   \
               google  naver ...           <- 2차 도메인 (SLD)
              /      \
           www       mail ...              <- 서브도메인

전체 도메인: www.google.com.
                           ^--- 루트 (보통 생략)
```

---

### DNS 조회 과정 (전체 흐름)

```
브라우저에서 www.google.com 입력

사용자 PC (리졸버)          인터넷
   |
   | 1. 브라우저 캐시 확인
   | 2. OS 캐시 확인 (/etc/hosts)
   | 3. 로컬 DNS 서버(ISP) 캐시 확인
   |
   |------ 캐시 없음! 재귀 쿼리 시작 -------->
   |
   |   [재귀적 쿼리 (Recursive Query)]
   |   로컬 DNS 서버가 대신 조회
   |
   |    로컬 DNS          루트 네임서버
   |       |                  |
   |       |--- "www.google.com?" -->|
   |       |<-- ".com 담당: a.gtld-servers.net" --|
   |       |
   |    로컬 DNS          TLD 네임서버 (.com)
   |       |                  |
   |       |--- "www.google.com?" -->|
   |       |<-- "google.com 담당: ns1.google.com" --|
   |       |
   |    로컬 DNS          권한 DNS (google.com)
   |       |                  |
   |       |--- "www.google.com?" -->|
   |       |<-- "142.250.207.4" --|
   |       |
   |<----- 142.250.207.4 ------------|
   |
사용자: 142.250.207.4로 HTTP 요청!
```

---

### 재귀 쿼리 vs 반복 쿼리

```
[재귀적 쿼리 (Recursive Query)]
클라이언트 -> 로컬 DNS: "www.google.com이 뭐야?"
로컬 DNS: "내가 다 알아볼게" -> 루트/TLD/권한 서버 순회
로컬 DNS -> 클라이언트: "142.250.207.4 야"
(클라이언트는 최종 답만 받음)

[반복적 쿼리 (Iterative Query)]
클라이언트 -> 루트: "www.google.com?"
루트 -> 클라이언트: ".com 서버에 물어봐"
클라이언트 -> .com TLD: "www.google.com?"
.com -> 클라이언트: "ns1.google.com에 물어봐"
클라이언트 -> ns1.google.com: "www.google.com?"
ns1.google.com -> 클라이언트: "142.250.207.4"

실제로는:
클라이언트 <-(재귀)-> 로컬 DNS <-(반복)-> 루트/TLD/권한서버
```

---

### DNS 캐싱 (Caching)

```
DNS 응답에는 TTL(Time To Live) 값이 포함됨

NS 레코드: TTL = 172800 (2일)
A 레코드:  TTL = 300    (5분)
MX 레코드: TTL = 3600   (1시간)

캐싱 계층:
[브라우저 캐시] -> [OS 캐시] -> [로컬 DNS 캐시] -> [상위 DNS 서버]
   (짧음)            (/etc/hosts)      (ISP)

캐시 이점: 쿼리 횟수 감소, 응답 속도 향상
캐시 문제: DNS 전파 지연 (도메인 변경 시 TTL만큼 지연)

캐시 확인:
  Windows: ipconfig /displaydns
  Linux:   systemd-resolve --statistics

캐시 삭제:
  Windows: ipconfig /flushdns
  Linux:   systemd-resolve --flush-caches
```

---

### DNS 레코드 종류

```
레코드 타입 | 의미                      | 예시
-----------|--------------------------|----------------------------------------
A          | 도메인 -> IPv4 주소        | google.com.  IN A  142.250.207.4
AAAA       | 도메인 -> IPv6 주소        | google.com.  IN AAAA  2404:6800:4004::200e
CNAME      | 도메인 -> 다른 도메인(별칭)  | www.example.com  IN CNAME  example.com
MX         | 이메일 서버 주소           | example.com  IN MX  10 mail.example.com
NS         | 권한 네임서버 주소          | example.com  IN NS  ns1.google.com
TXT        | 텍스트 정보 (SPF, 도메인 인증)| example.com IN TXT "v=spf1 include:..."
PTR        | IP -> 도메인 (역방향 조회)   | 4.207.250.142.in-addr.arpa IN PTR google.com
SOA        | 도메인 권한 정보 (시작 기록) | 도메인 관리 정보 포함
SRV        | 서비스 위치 (포트 포함)      | _http._tcp.example.com IN SRV 0 5 80 web.example.com
```

---

### CNAME vs A 레코드

```
A 레코드 사용 (직접):
  api.example.com  ->  1.2.3.4
  www.example.com  ->  1.2.3.4
  (IP 변경 시 모두 수정 필요)

CNAME 사용 (별칭):
  api.example.com   ->  CNAME  -> origin.example.com
  www.example.com   ->  CNAME  -> origin.example.com
  origin.example.com ->  A     -> 1.2.3.4
  (IP 변경 시 A 레코드 하나만 수정)

주의: CNAME은 루트 도메인(@)에 사용 불가
  example.com -> CNAME -> ... (X)  <- 불가
  example.com -> A     -> IP   (O) <- 가능
```

---

### DNS 보안 (DNSSEC)

```
[DNS 스푸핑 (DNS Spoofing / Cache Poisoning) 공격]

공격자: 가짜 DNS 응답을 캐시에 주입
  조회: bank.com -> 정상 IP: 1.2.3.4
  공격: bank.com -> 해커 IP: 9.9.9.9 (피싱 사이트)

[DNSSEC - DNS Security Extensions]

권한 DNS 서버가 응답에 디지털 서명을 추가:

  DNS 응답 + RRSIG (서명)
      |
  DNSKEY (공개키)로 서명 검증
      |
  DS 레코드 (상위 도메인이 하위 공개키 해시 보유)

검증 체인:
  루트 서버 (신뢰 앵커) -> .com TLD -> google.com -> www.google.com
  각 단계에서 서명 검증 -> 변조 불가

한계: DNSSEC는 응답 변조를 방지하지만 암호화하지는 않음
해결: DoH (DNS over HTTPS), DoT (DNS over TLS) 사용
```

---

## 실전 예시

### DNS 조회 명령어

```bash
# A 레코드 조회
nslookup google.com
dig google.com A

# 특정 타입 레코드 조회
dig google.com MX    # 메일 서버
dig google.com NS    # 네임서버
dig google.com TXT   # TXT 레코드

# 역방향 조회 (IP -> 도메인)
dig -x 8.8.8.8

# 특정 DNS 서버로 조회
dig @8.8.8.8 google.com

# TTL 포함 상세 조회
dig +ttl google.com
```

### 로드밸런싱을 위한 Round-Robin DNS

```
여러 A 레코드를 같은 도메인에 등록:

api.example.com  IN A  1.2.3.4
api.example.com  IN A  1.2.3.5
api.example.com  IN A  1.2.3.6

DNS 서버가 순서를 바꿔가며 응답:
요청1 -> 1.2.3.4
요청2 -> 1.2.3.5
요청3 -> 1.2.3.6
요청4 -> 1.2.3.4 (반복)

한계: 서버 장애 시 자동 제거 불가 (헬스체크 없음)
-> 실제 프로덕션: L4/L7 로드밸런서 + DNS 조합
```

---

## 면접 포인트

### Q1. DNS 조회 과정을 단계별로 설명하세요.

```
1. 브라우저 캐시 확인
2. OS 캐시 (/etc/hosts) 확인
3. 로컬 DNS 서버(ISP)에 재귀 쿼리
4. 로컬 DNS -> 루트 네임서버 (반복 쿼리)
5. 루트 -> TLD 서버 정보 응답
6. 로컬 DNS -> TLD 서버 쿼리
7. TLD -> 권한 DNS 서버 정보 응답
8. 로컬 DNS -> 권한 DNS 쿼리
9. 권한 DNS -> IP 주소 응답
10. 로컬 DNS가 캐시 저장 후 클라이언트에 반환
```

### Q2. CNAME과 A 레코드의 차이는?

```
A 레코드: 도메인을 IP 주소로 직접 매핑
CNAME: 도메인을 다른 도메인으로 매핑 (별칭)

CNAME 체인: www -> origin -> 1.2.3.4 (추가 조회 발생)
A 레코드: www -> 1.2.3.4 (한 번에 해결)
```

### Q3. TTL이 너무 낮으면/높으면 어떤 문제가?

```
TTL 너무 낮음 (예: 1초):
  - DNS 서버 부하 증가
  - 매 요청마다 조회 -> 지연 증가

TTL 너무 높음 (예: 1주일):
  - IP 변경 시 전파 지연 (기존 캐시가 오랫동안 유지)
  - 서버 이전 시 구 IP로 계속 연결

권장:
  - 평소: 3600 ~ 86400 (1시간 ~ 1일)
  - 이전 계획 시: 미리 TTL을 300 (5분)으로 낮춤
```

### Q4. DNS 캐시 포이즈닝(Cache Poisoning)이란?

```
공격자가 가짜 DNS 응답을 로컬 DNS 서버 캐시에 주입하는 공격.
사용자는 정상 도메인을 입력해도 악성 사이트로 연결됨.

방어:
- DNSSEC: 응답 서명으로 변조 감지
- DNS over HTTPS (DoH): 암호화로 중간 변조 방지
- 랜덤 포트 / 트랜잭션 ID 사용
```

> 더 공부할 개념: DNS over HTTPS(DoH), GeoDNS(지역 기반 라우팅), Anycast DNS, CDN과 DNS의 관계
