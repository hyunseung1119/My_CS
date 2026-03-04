# 시스템 설계 면접 질문 TOP 10

## 시스템 설계 면접 4단계 접근법

```
[시스템 설계 면접 필수 프레임워크]

Step 1: 요구사항 명확화 (5분)
  - 기능 요구사항: "무엇을" 만드는가?
    (핵심 기능, 필수/선택 기능 구분)
  - 비기능 요구사항: "얼마나" 잘 만드는가?
    (규모, 성능, 일관성, 가용성)
  - 제약 조건: DAU, QPS, 데이터 크기, 지연시간 목표

Step 2: 고수준 설계 (High-Level Design, 10분)
  - 주요 컴포넌트 식별
  - API 설계 (엔드포인트)
  - 데이터 흐름 다이어그램
  - 대략적인 아키텍처

Step 3: 상세 설계 (Deep Dive, 15분)
  - DB 스키마 설계
  - 핵심 알고리즘/로직
  - 병목 예상 지점 식별
  - 면접관과 집중 영역 협의

Step 4: 병목 해결 및 확장 (10분)
  - 스케일링 전략 (수평/수직)
  - 캐싱 전략
  - 모니터링/알림
  - 장애 대응 (Failover)
```

---

## Q1. URL 단축 서비스(URL Shortener) 설계

### 핵심 답변 (30초)

긴 URL을 짧은 7자 코드로 변환하는 서비스입니다. Base62 인코딩으로 고유 ID를 단축 코드로 변환하고, DB에 저장 후 301/302 리다이렉트로 원본 URL로 연결합니다.

### Step 1: 요구사항 명확화

```
기능 요구사항:
  - 긴 URL -> 짧은 URL 생성
  - 단축 URL -> 원본 URL 리다이렉트
  - URL 만료 기간 설정 (선택)
  - 커스텀 별칭 (선택)

비기능 요구사항:
  - 규모: DAU 100M, 쓰기 비율:읽기 비율 = 1:100
  - 쓰기 QPS: 100M / (24*3600) ≈ 1,160 QPS
  - 읽기 QPS: 116,000 QPS
  - 저장: 10년, URL 당 500바이트 -> 100M * 365 * 10 * 500B ≈ 183TB
  - 지연시간: 리다이렉트 < 100ms
```

### Step 2: 고수준 설계

```
[URL 단축 서비스 아키텍처]

                    클라이언트
                       |
                    [DNS]
                       |
                  [로드 밸런서]
                 /             \
           [API 서버들]     [API 서버들]
                |
         +------+------+
         |             |
      [캐시]        [DB 클러스터]
      (Redis)        (MySQL)
                        |
                  [긴 URL <-> 단축 URL 매핑]

API:
  POST /api/v1/shorten  -> {longUrl} -> {shortUrl}
  GET  /{shortCode}     -> 302 Redirect
```

### Step 3: 상세 설계

```
[단축 코드 생성 전략 비교]

방법 1: 랜덤 해시 (UUID의 앞 7자)
  장점: 단순
  단점: 충돌 가능, DB 검사 필요

방법 2: Base62 인코딩 (권장)
  문자셋: [0-9, a-z, A-Z] = 62개
  7자: 62^7 = 3.5조 가지 (충분!)

  흐름:
  1. DB에서 auto-increment ID 발급 (예: 12345678)
  2. ID를 Base62로 인코딩 -> "dnh75k"
  3. DB에 저장: {id: 12345678, short: "dnh75k", long: "https://..."}

  장점: 충돌 없음 (각 ID 고유)
  단점: 분산 환경에서 ID 생성기 필요 (Snowflake ID 등)
```

```
[DB 스키마]

url_mappings:
  id          BIGINT PRIMARY KEY AUTO_INCREMENT
  short_code  VARCHAR(7) UNIQUE NOT NULL
  long_url    VARCHAR(2048) NOT NULL
  user_id     BIGINT (nullable)
  created_at  DATETIME
  expires_at  DATETIME (nullable)
  click_count BIGINT DEFAULT 0
```

```
[리다이렉트: 301 vs 302]

301 Permanent Redirect:
  - 브라우저가 결과를 캐시 -> 다음 접속부터 서버 미거침
  - 클릭 추적 불가 (캐시에서 직접 이동)
  - 서버 부하 감소

302 Temporary Redirect:
  - 매번 서버 거침 -> 클릭 횟수 추적 가능
  - 서버 부하 있음
  -> URL 단축 서비스: 302 사용 (분석 위해)
```

### Step 4: 병목 해결 및 확장

```
[캐싱 전략]

읽기 비율이 압도적 (100:1) -> 캐시 효율적

Redis 캐싱:
  Key: short_code
  Value: long_url
  TTL: 24시간

캐시 히트율 목표: 80%+
  -> 읽기 QPS 116,000 중 93,000은 캐시 처리
  -> DB 부하: 23,000 QPS

[확장 방법]
  수평 확장: API 서버 추가 (Stateless)
  DB 확장: 읽기 복제본 (Read Replica)
  ID 생성: Snowflake ID (분산 고유 ID)
  CDN: 정적 자원
```

### 꼬리질문 대비

- **커스텀 단축 URL 지원 방법**: 사용자 입력을 단축 코드로 직접 사용. 중복 체크 후 DB 저장.
- **단축 URL 만료 처리**: expires_at 컬럼, 주기적으로 만료된 항목 삭제 (배치 잡).

---

## Q2. 채팅 시스템(Chat System) 설계

### 핵심 답변 (30초)

WebSocket으로 실시간 양방향 통신, Redis Pub/Sub으로 서버 간 메시지 브로드캐스트, Cassandra로 대용량 메시지 저장, 오프라인 사용자는 모바일 푸시 알림으로 처리합니다.

### Step 1: 요구사항 명확화

```
기능 요구사항:
  - 1:1 채팅
  - 그룹 채팅 (최대 100명)
  - 온라인 상태 표시
  - 읽음 확인 (Read Receipt)
  - 미디어 파일 전송 (선택)

비기능 요구사항:
  - 규모: DAU 50M, 1인당 40개 메시지/일
  - 메시지 QPS: 50M * 40 / 86400 ≈ 23,000 QPS
  - 지연시간: 메시지 전달 < 500ms
  - 99.9% 가용성
  - 메시지 순서 보장
```

### Step 2: 고수준 설계

```
[채팅 시스템 아키텍처]

클라이언트 A              서버              클라이언트 B
     |                     |                     |
     |== WebSocket 연결 ==> |                     |
     |                     |<== WebSocket 연결 ==|
     |                     |                     |
     |-- 메시지 전송 -----> |                     |
     |                 메시지 저장                |
     |                 (Cassandra)                |
     |                     |-- 메시지 전달 ----> |
     |                                           |

컴포넌트:
  - Chat Server: WebSocket 연결 관리
  - Message DB: Cassandra (대용량 쓰기)
  - Presence Server: 온라인 상태
  - Notification Service: 오프라인 사용자
  - Media Storage: S3 (미디어 파일)
```

### Step 3: 상세 설계

```
[메시지 DB 스키마 - Cassandra]

messages 테이블 (채널별 파티셔닝):
  channel_id    UUID (파티션 키)
  message_id    TIMEUUID (클러스터링 키, 시간 순)
  sender_id     UUID
  content       TEXT
  message_type  TEXT ('text', 'image', 'file')
  created_at    TIMESTAMP

-> channel_id로 파티셔닝: 특정 채널의 메시지를 같은 파티션에
-> message_id (TIMEUUID): 시간 기반 정렬, 고유성 보장

[메시지 ID 설계 - Snowflake]
64비트: [41비트 타임스탬프][10비트 서버ID][12비트 시퀀스]
  - 초당 4096개 * 1024 서버 = 4M+ 메시지/초
  - 시간순 정렬 가능!
```

```
[서버 간 메시지 브로드캐스트 - Redis Pub/Sub]

사용자 A (Server 1에 연결)
사용자 B (Server 2에 연결)

A -> Server1 -> Redis Channel(채팅방ID) -> Server2 -> B
                       (Pub/Sub)
```

```
[오프라인 사용자 처리]

1. 메시지 수신 시 B가 오프라인 확인
2. DB에 메시지 저장 (읽음 안 됨)
3. Push Notification 서비스에 전달
   -> Apple APNs (iOS)
   -> Google FCM (Android)
4. B가 앱 열면 읽지 않은 메시지 동기화
```

### Step 4: 병목 해결

```
[그룹 채팅 확장]

100명 그룹에 메시지 전송:
  방법 1: Fan-out on Write - 100명 각각의 큐에 저장
    장점: 읽기 빠름
    단점: 쓰기 느림, 그룹 크기 증가 시 문제

  방법 2: Fan-out on Read - 메시지 한 번 저장, 읽을 때 조회
    장점: 쓰기 빠름
    단점: 읽기 느림

  혼합: 소규모(~100명) Fan-out on Write,
       대규모 그룹은 Fan-out on Read
```

---

## Q3. 뉴스 피드(News Feed) 설계

### 핵심 답변 (30초)

사용자가 팔로우한 사람들의 최신 게시물을 시간순으로 보여주는 시스템입니다. Fan-out 전략(쓰기 시 피드 생성 vs 읽기 시 피드 생성)의 선택이 핵심이며, 대부분 하이브리드 방식을 사용합니다.

### Step 1: 요구사항 명확화

```
기능 요구사항:
  - 게시물 작성
  - 뉴스 피드 조회 (팔로우한 사람들 게시물)
  - 페이지네이션 (무한 스크롤)
  - 좋아요, 댓글 (선택)

비기능 요구사항:
  - DAU: 300M (Facebook 규모)
  - 피드 생성 지연: < 200ms
  - 게시물 QPS: 5M/일 ≈ 60 QPS
  - 피드 조회 QPS: 300M * 10 / 86400 ≈ 35,000 QPS
```

### Step 2-3: 핵심 설계

```
[Fan-out 전략 비교]

Fan-out on Write (Push Model):
  게시물 작성 시 팔로워들의 피드에 미리 삽입

  User A (팔로워 1000명) 게시 -> 1000개의 피드 업데이트

  장점: 읽기 빠름 (이미 준비된 피드)
  단점: 쓰기 느림, 셀럽(팔로워 수백만명) 게시 시 문제!

Fan-out on Read (Pull Model):
  피드 조회 시 실시간으로 팔로우 목록 조회 후 게시물 수집

  장점: 쓰기 빠름
  단점: 읽기 느림 (매번 DB 쿼리), 지연 발생

[하이브리드 (권장)]
  일반 사용자: Fan-out on Write (빠른 읽기)
  셀럽(팔로워 10만+): Fan-out on Read (쓰기 폭발 방지)
  피드 조회 시 두 방법 결과 합산
```

```
[DB 스키마]

posts:
  id, user_id, content, media_url, created_at

feeds:  (Fan-out on Write 결과물)
  user_id (파티션 키), post_id, post_created_at
  -> user_id로 파티셔닝하여 빠른 피드 조회

follows:
  follower_id, followee_id, created_at

[피드 조회 API]
GET /api/v1/me/feed?cursor=<last_post_id>&limit=20

커서 기반 페이지네이션:
  - OFFSET 방식은 O(n), 커서 방식은 O(log n)
  - created_at + id 복합 커서 (timestamp 중복 대비)
```

### Step 4: 캐싱

```
[캐시 계층]

Redis에 피드 캐싱:
  Key: "feed:{userId}"
  Value: [post_id 목록, 최근 20~200개]
  TTL: 1일

피드 업데이트 시 캐시도 업데이트 (Pub/Sub으로 무효화)

Hot Celebrity 게시물:
  게시물 자체를 Redis에 캐싱
  Key: "post:{postId}"
  TTL: 1시간
```

---

## Q4. 검색 자동완성(Typeahead) 서비스 설계

### 핵심 답변 (30초)

사용자 입력에 따라 실시간으로 검색어 추천을 제공합니다. Trie 자료구조로 접두사 기반 검색, 인기도 가중치로 상위 k개를 반환합니다. 실제로는 Trie를 Redis나 Elasticsearch로 구현합니다.

### Step 1-3: 핵심 설계

```
[Trie + 인기도 점수]

Trie 노드에 인기 검색어 캐시:
  "a" 노드 -> Top 5: ["apple", "amazon", "ai", ...]
  "ap" 노드 -> Top 5: ["apple", "app store", "apk", ...]

사용자가 "ap" 입력 -> "ap" 노드의 캐시된 Top 5 반환
 (이미 계산된 값이라 매우 빠름!)

[데이터 수집 파이프라인]
검색 로그 -> Kafka -> Spark 집계 -> 인기도 업데이트
  (실시간이 아닌 배치, 예: 1주일 집계)

[API]
GET /api/v1/search/suggestions?q=ap&limit=5
응답: ["apple", "app store", "apk download", "apex", "apollo"]

응답 시간 목표: < 100ms
  -> CDN 캐싱 (공통 접두사 쿼리)
  -> Redis에 Trie 노드 캐싱
  -> 클라이언트 디바운싱 (300ms 입력 멈춤 후 요청)
```

---

## Q5. 분산 키-값 저장소(Distributed Key-Value Store) 설계

### 핵심 답변 (30초)

Amazon Dynamo 스타일의 분산 KV 스토어입니다. 일관성 해싱으로 데이터 분산, 복제 계수로 내결함성, 버전 벡터(Vector Clock)로 충돌 해결, 가십 프로토콜로 노드 상태 동기화합니다.

### Step 1-3: 핵심 설계

```
[일관성 해싱 (Consistent Hashing)]

일반 해시 (서버 추가/삭제 시 대부분 키 재배치):
  key % n -> n이 바뀌면 모두 재배치

일관성 해싱:
  해시 링(Hash Ring)에 서버와 키를 배치
  키는 시계 방향으로 가장 가까운 서버에 배정
  서버 추가/삭제 시 인접한 키만 재배치

  가상 노드 (Virtual Nodes):
    서버당 여러 가상 노드를 링에 배치
    균등 분산 보장

[CAP 트레이드오프]
  CP 구성: 일관성 우선 -> 가용성 낮음 (Zookeeper)
  AP 구성: 가용성 우선 -> 최종 일관성 (Dynamo, Cassandra)

[복제 (Replication)]
  복제 계수 N=3: 각 키를 3개 서버에 저장
  쓰기 정족수 W: 쓰기 확인 응답 수 (W=2)
  읽기 정족수 R: 읽기 응답 수 (R=2)
  W + R > N이면 강한 일관성 보장
```

---

## Q6. 비디오 스트리밍 서비스(YouTube) 설계

### 핵심 답변 (30초)

비디오 업로드(S3 저장 + 트랜스코딩), CDN을 통한 배포, Adaptive Bitrate Streaming(ABR)으로 네트워크 상태에 맞는 품질 제공, 메타데이터는 관계형 DB, 추천은 ML 서비스로 분리합니다.

### Step 1-3: 핵심 설계

```
[비디오 업로드 파이프라인]

사용자 -> 원본 비디오 업로드 -> S3 (원본 저장)
                                    |
                               [트랜스코딩 워커들]
                               (비동기 처리, SQS 큐)
                                    |
                              여러 해상도로 인코딩:
                              360p, 480p, 720p, 1080p, 4K
                              HLS/DASH 세그먼트 생성 (.m3u8)
                                    |
                              S3에 저장 + CDN 배포

[스트리밍: Adaptive Bitrate (ABR)]
  클라이언트: 현재 네트워크 속도 측정
  낮은 대역폭 -> 360p 세그먼트 요청
  높은 대역폭 -> 1080p 세그먼트 요청
  자동으로 품질 전환!

[CDN 전략]
  인기 비디오: 여러 CDN 엣지에 캐싱 (미리 배포)
  롱테일 비디오: 최초 요청 시 CDN에 캐싱 (지연 배포)
```

---

## Q7. 분산 메시지 큐(Kafka) 설계

### 핵심 답변 (30초)

생산자가 메시지를 토픽의 파티션에 쓰고, 소비자 그룹이 파티션을 나눠 병렬 소비합니다. 오프셋으로 소비 위치를 추적하고, 디스크 기반 로그로 메시지를 내구성 있게 저장합니다.

### Step 1-3: 핵심 설계

```
[Kafka 아키텍처]

Producer --> [토픽: orders]  --> Consumer Group
             파티션 0        --> Consumer A (파티션 0 담당)
             파티션 1        --> Consumer B (파티션 1 담당)
             파티션 2        --> Consumer C (파티션 2 담당)

파티션 키: 주문자 ID -> 같은 주문자의 메시지는 같은 파티션
           -> 순서 보장!

오프셋: Consumer가 어디까지 읽었는지 추적
  파티션 0: 오프셋 150 (150번째 메시지까지 처리 완료)
  파티션 1: 오프셋 202

[메시지 내구성]
  replication.factor=3 -> 3개 복제본 (1개 리더 + 2개 팔로워)
  min.insync.replicas=2 -> 최소 2개 복제 후 응답
```

---

## Q8. 결제 시스템(Payment System) 설계

### 핵심 답변 (30초)

결제 시스템의 핵심은 정확성(Exactly-once 처리)과 신뢰성(재시도 안전)입니다. 멱등성 키(Idempotency Key)로 중복 결제 방지, 분산 트랜잭션은 2-Phase Commit 또는 Saga 패턴으로 처리합니다.

### Step 1-3: 핵심 설계

```
[결제 흐름]

클라이언트                 결제 서비스              결제 PSP
    |                           |                     (Stripe)
    |-- POST /payments -------> |                       |
    |   {idempotency_key:       |                       |
    |    "unique-uuid-per-req"} |                       |
    |                           |-- 중복 확인 ----------|
    |                           |   (idempotency_key   |
    |                           |    이미 있으면 이전    |
    |                           |    결과 반환)          |
    |                           |                       |
    |                           |-- PSP 결제 요청 -----> |
    |                           |<-- 결제 결과 --------- |
    |                           |                       |
    |                           |-- DB에 기록 (ACID)    |
    |<-- 결제 완료 응답 --------|

[Saga 패턴 - 분산 트랜잭션]

주문 생성 -> 재고 확인 -> 결제 처리 -> 배송 시작

각 단계가 실패하면 역방향 보상 트랜잭션:
  배송 실패 -> 결제 환불 -> 재고 복구 -> 주문 취소

Choreography Saga: 각 서비스가 이벤트로 소통 (느슨한 결합)
Orchestration Saga: 오케스트레이터가 순서 지시 (중앙 제어)
```

---

## Q9. 알림 시스템(Notification System) 설계

### 핵심 답변 (30초)

다양한 채널(푸시, SMS, 이메일)을 지원하는 알림 시스템입니다. 알림 요청을 메시지 큐에 넣고, 채널별 워커가 비동기로 처리합니다. 사용자의 알림 설정을 존중하고, 실패 시 재시도 큐를 사용합니다.

### Step 1-3: 핵심 설계

```
[알림 시스템 아키텍처]

트리거 서비스들 (주문, 프로모션, 뉴스 등)
    |
    v
[알림 서버]
  - 알림 요청 수신
  - 사용자 알림 설정 조회 (수신 동의?)
  - 채널 선택 (푸시/SMS/이메일)
    |
    v
[Kafka / 메시지 큐]
    |
    +------> [iOS Push Worker] -> APNs
    +------> [Android Push Worker] -> FCM
    +------> [SMS Worker] -> Twilio
    +------> [Email Worker] -> SendGrid
    |
    v
[재시도 큐] (실패한 알림 재시도)

[알림 템플릿 서비스]
  - 알림 내용 개인화
  - 다국어 지원
  - 고객당 알림 빈도 제한 (Rate Limiting)

DB 스키마:
  notification_settings:
    user_id, channel (push/sms/email), enabled
  notification_log:
    id, user_id, channel, content, status, created_at
```

---

## Q10. 웹 크롤러(Web Crawler) 설계

### 핵심 답변 (30초)

URL 프론티어에서 URL을 가져와 HTML을 다운로드하고 파싱하여 새 URL을 발견, 다시 프론티어에 추가하는 BFS 방식입니다. 예의 바른 크롤링(Robots.txt 준수, 요청 간격), 중복 방지(Bloom Filter)가 핵심입니다.

### Step 1-3: 핵심 설계

```
[웹 크롤러 아키텍처]

[URL Frontier (우선순위 큐)]
    |
    v
[URL 다운로더]
    |-- DNS 조회 (캐싱)
    |-- robots.txt 확인
    |-- HTML 다운로드
    |
    v
[HTML 파서]
    |-- URL 추출
    |-- 콘텐츠 저장 (S3)
    |-- 중복 콘텐츠 감지 (SimHash)
    |
    v
[URL 필터]
    |-- 이미 방문? (Bloom Filter로 빠른 확인)
    |-- 블랙리스트 확인
    |-- robots.txt 규칙 준수
    |
    v
[URL Frontier] (다시 추가)

[URL 우선순위 결정]
  - PageRank
  - 트래픽 양
  - 업데이트 빈도

[예의 바른 크롤링]
  같은 도메인 요청 간격: 1초 이상
  robots.txt 준수
  Crawl-delay 헤더 준수

[Bloom Filter - 방문 여부 확인]
  O(1) 확인, 공간 효율적
  단점: False Positive 가능 (방문 안 했는데 방문한 것으로)
  -> 실제 구현에서 허용 가능한 수준 (URL 재방문 정도)
```

---

## 시스템 설계 핵심 개념 요약

```
자주 사용하는 컴포넌트들
+--------------------+------------------------------------------+
| 컴포넌트           | 사용 사례                                |
+--------------------+------------------------------------------+
| Redis              | 캐싱, 세션, 분산 락, Pub/Sub             |
| Kafka              | 메시지 큐, 이벤트 스트리밍               |
| CDN                | 정적 자원, 미디어 파일                   |
| Cassandra          | 대용량 쓰기, 시계열 데이터               |
| Elasticsearch      | 전문 검색, 로그 분석                    |
| S3                 | 파일/이미지/비디오 저장                  |
| Nginx              | 로드 밸런서, 리버스 프록시               |
| Zookeeper          | 분산 조정, 설정 관리                    |
+--------------------+------------------------------------------+

규모 추정 빠른 계산
+--------------------+------------------------------------------+
| 기준               | 수치                                    |
+--------------------+------------------------------------------+
| DAU 1M             | QPS ≈ 12 (1M / 86400 ≈ 12)             |
| 1MB 파일           | 초당 10GB = 10,000 파일/초 처리         |
| DB 1행 크기        | 1KB로 가정                              |
| 1년 데이터         | 365 * 24 * 3600 ≈ 31.5M초              |
| 1TB                | 10억 KB = 10억 1KB 레코드               |
+--------------------+------------------------------------------+
```
