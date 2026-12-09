<div align="center">

# 📢 캠퍼스 알리미 · Campus-Notice Hub

**흩어진 학교 공지를 대신 지켜보고, 내 학과·키워드에 맞는 공지만 알려 주고,<br/>공지에 적힌 신청 기간을 캘린더로 정리해 주는 앱**

![Java](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2-6DB33F?logo=springboot&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?logo=mariadb&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-Android-02569B?logo=flutter&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-API-8E75B2?logo=googlegemini&logoColor=white)
![FCM](https://img.shields.io/badge/FCM-Push-FFCA28?logo=firebase&logoColor=black)
![Oracle Cloud](https://img.shields.io/badge/Oracle%20Cloud-Deployed-F80000?logo=oracle&logoColor=white)
![Tests](https://img.shields.io/badge/tests-139%20passed-brightgreen)

<img src="images/screen_settings.jpg" width="190"/>&nbsp;
<img src="images/screen_calendar.jpg" width="190"/>&nbsp;
<img src="images/screen_push.jpg" width="190"/>&nbsp;
<img src="images/screen_webview.jpg" width="190"/>

<sub>설정 · 저장 캘린더 · 키워드 푸시 알림 · 앱 안에서 원문 보기</sub>

</div>

---

## 왜 만들었나

| 문제 | 캠퍼스 알리미 |
|---|---|
| 공지가 전체공지·학과공지 등 여러 게시판에 흩어져 있고 알림이 없다 | 서버가 **1시간마다 대신 수집**하고, 구독 키워드에 맞는 새 공지만 **푸시** |
| 신청 기간이 공지마다 다른 곳에 있고, 본문이 **이미지**인 공지도 많다 | **AI(Gemini)** 가 본문·이미지에서 기간을 읽어 **캘린더**에 표시, **마감 전날 알림** |
| 학교 사이트가 바뀌면 크롤러는 오류 없이 "0건"을 수집한다 | 읽어낸 글 수를 평소 값과 비교하는 **크롤러 자가진단** → Discord 경보 |

> 핵심 가치는 하나, **"공지를 놓치지 않게 알려 준다."**

## 주요 기능

- 🔔 **키워드 푸시 알림** — 같은 공지는 한 번만, 방해 금지 시간엔 대기, 3건 이상은 "새 공지 N건"으로 묶어서
- 📅 **AI 기간 캘린더** — 저장한 공지의 신청 기간을 색 줄로, 마감 가까운 순 목록과 D-day, **마감 하루 전 알림**
- 🏠 **맞춤 피드** — 학교 전체 + 내 학과 게시판에서 구독 키워드가 들어간 공지만
- 🔎 **전체 공지 검색**, 📄 **앱 안 원문 보기** (이미지 본문 확대·축소)
- 🩺 **크롤러 자가진단** — 접속 실패·파싱 붕괴를 감지해 Discord로 장애·복구 경보
- 🛠 **설정 기반 파서** — 사이트 구조가 바뀌면 코드 수정·재배포 없이 읽기 규칙만 교체
- 👤 **로그인 없이** 기기 UUID로 시작 (기기 인증으로 남의 설정 접근 차단)

## 아키텍처

```mermaid
flowchart TB
  App["📱 Flutter 앱<br/>화면 · 폰 저장소"]
  subgraph Cloud["☁️ Oracle Cloud"]
    Caddy["Caddy<br/>HTTPS · 관리자 경로 차단"]
    subgraph Spring["Spring Boot"]
      API["REST API"]
      Sch["스케줄러<br/>수집 1h · 기간 추출 2m · 알림 1m"]
      Svc["수집 · 자가진단 · 매칭 · 알림 관문 · 기간 추출"]
    end
    DB[("MariaDB")]
  end
  School["🏫 학교 게시판"]
  Gemini["Gemini API"]
  FCM["Firebase Cloud Messaging"]
  Discord["Discord"]

  App -- "HTTPS + X-Device-Uuid" --> Caddy --> API --> Svc
  Sch --> Svc
  Svc <--> DB
  Svc -- "Jsoup" --> School
  Svc -- "본문·이미지" --> Gemini
  Svc -- "장애 경보" --> Discord
  Svc -- "푸시" --> FCM -. "알림" .-> App
```

앱은 화면과 폰 저장소만 맡고, 수집·분석·알림 판단은 전부 서버가 합니다. 앱이 꺼져 있어도 알림은 FCM으로 도착합니다.

## 설계 포인트

<details open>
<summary><b>1. 조용한 고장을 잡는 크롤러 자가진단</b></summary>

새 글이 없는 날과 사이트가 바뀌어 아무것도 못 읽는 날은 둘 다 "새 글 0건"입니다. 그래서 **새로 저장한 글 수가 아니라 읽어낸 글 수**를 게시판별 평소 값(최근 정상 표본)과 비교합니다.

| 조건 | 판정 |
|---|---|
| 접속 실패 / 행 0개 | `DOWN` |
| 읽어낸 비율이 평소의 50% 미만 | `DEGRADED (PARSE_COLLAPSE)` |
| 평소 값 학습 중 (12회 미만) | `LEARNING` |
| 그 외 | `HEALTHY` |

고장이 나면 **설정 기반 파서**로 대응합니다. 관리자 API로 새 규칙을 *저장 없이 미리 읽어 보고* 저장하며, 하나도 못 읽는 규칙은 저장이 거부됩니다. 게시판 주소를 일부러 바꿔 장애 → 복구 경보까지 실환경에서 검증했습니다.

<img src="images/discord_parse_collapse.jpg" width="260"/>
</details>

<details>
<summary><b>2. AI를 쓰되 믿지 않기</b></summary>

- 응답을 **JSON 스키마로 강제**하고, 날짜와 함께 원문 그대로의 **근거 문구**를 받습니다.
- 서버가 근거 문구를 실제 본문과 대조해 있으면 `CONFIRMED`, 이미지에서 읽었으면 `ESTIMATED`, 아니면 캘린더에 **보여 주지 않습니다.**
- 공지 20건 직접 채점: **정확도 95%, 틀린 날짜 0건**
- 공지당 한 번만 분석해 저장하므로 **비용은 사용자 수가 아니라 새 공지 수에 비례**합니다. 혼잡·한도 오류는 간격을 늘려 재시도하고 예비 모델로 넘어갑니다.
</details>

<details>
<summary><b>3. 믿을 수 있는 알림 — 알림 관문</b></summary>

```mermaid
flowchart LR
  A["새 공지 / 내일 마감"] --> B{"이미 보냄?"}
  B -- 예 --> X["생략"]
  B -- 아니오 --> C{"3일 지난 공지?<br/>알림 꺼 둠?"}
  C -- 예 --> Y["SKIPPED"]
  C -- 아니오 --> D{"방해 금지?"}
  D -- 예 --> Q["QUEUED → 끝나면 발송"]
  D -- 아니오 --> S["SENT (3건↑ 묶음)"]
```

같은 공지가 전체공지·학과공지에 둘 다 올라오면 번호는 달라도 제목은 같습니다. 그래서 **공백을 없앤 제목의 SHA-256**을 중복 키로 쓰고, `(device_id, dedupe_key)` **유니크 제약**으로 동시 실행에서도 한 번만 보냅니다. 모든 결정은 `push_log`에 남아 "왜 안 왔지?"를 기록으로 설명할 수 있습니다.
</details>

<details>
<summary><b>4. 운영</b></summary>

| 항목 | 구성 |
|---|---|
| 서버 | Oracle Cloud 무료 VM (1GB) · Ubuntu · **systemd** 자동 재시작 |
| HTTPS | **Caddy** (인증서 자동) + DuckDNS, 관리자 API·actuator 외부 차단 |
| 배포 | `deploy/deploy.sh` — 테스트 → 빌드 → 업로드 → 재시작 (테스트 실패 시 중단) |
| 백업 | systemd 타이머, 매일 새벽 DB 백업 7일 보관, 실패 시 Discord 경보 |
| 점검 | `deploy/status.sh` — 서비스·자원·수집 상태·오류·백업을 한 화면에 |
| 보안 | 비밀값은 서버 환경 파일에만, 80·443만 개방, SSH 키 로그인, 기기 UUID 인증 |

**운영 7일 (2026-11-25 ~ 12-02)**: 수집 340회 **100% 성공** · 자가진단 이상 0회 · 마감 하루 전 알림 실제 발송 · 운영 비용 **0원**
</details>

## 기술 스택

| 영역 | 기술 |
|---|---|
| Backend | Java 17, Spring Boot 3.2, Spring Data JPA, Jsoup, Springdoc OpenAPI |
| Database | MariaDB (테스트: H2) |
| AI · 알림 | Google Gemini API, Firebase Admin SDK (FCM), Discord Webhook |
| App | Flutter, Riverpod, Dio, Hive, WebView, firebase_messaging |
| Infra | Oracle Cloud, Caddy, systemd, DuckDNS |
| Test | JUnit 5, Mockito — **139 tests** |

## 시작하기

```bash
# 1. 서버 (Java 17, MariaDB 필요)
git clone https://github.com/Hwan028/campus-notice-hub-backend.git
cd campus-notice-hub-backend
cp src/main/resources/application-example.yml src/main/resources/application.yml  # DB 계정 입력
./gradlew test       # 139 tests
./gradlew bootRun    # http://localhost:8080  (API 문서: /swagger-ui.html)

# 2. 앱 (Flutter, Android)
git clone https://github.com/Hwan028/campus-notice-hub-frontend.git
cd campus-notice-hub-frontend
echo "API_BASE_URL=http://localhost:8080" > .env   # 실기기는 adb reverse tcp:8080 tcp:8080
flutter pub get && flutter run
```

> 푸시(FCM)·AI(Gemini)·Discord 경보는 환경변수(`FCM_ENABLED`, `GEMINI_API_KEY`, `DISCORD_WEBHOOK_URL`)가 있을 때만 켜지며, 없어도 나머지 기능은 동작합니다. 서버 배포는 [`deploy/README.md`](deploy/README.md)를 참고하세요.

## 프로젝트 구조

```
src/main/java/com/kkamar/cnh
├── controller   # REST API (공지, 피드, 기기, 키워드, 저장, 관리자)
├── service      # 인터페이스 — 수집, 매칭, 알림 관문, 기간 추출 …
│   └── impl     # Jsoup 수집기, Gemini 추출기, FCM 발송기, Discord 경보기 …
├── component    # 스케줄러, 설정 값, 관리자 토큰 검사
├── util         # 순수 로직 — HTML 파서, 자가진단 판정, 기간 검증, 키워드 매칭
├── domain       # JPA 엔티티 10개
├── repository
├── dto · enums
└── seed         # 학교·학과·게시판 목록 (seed/universities.json)
deploy/          # 서버 설치·배포·백업·점검 스크립트
```

<details>
<summary><b>ERD</b></summary>

```mermaid
erDiagram
  UNIVERSITY ||--o{ DEPARTMENT : has
  UNIVERSITY ||--o{ BOARD : has
  DEPARTMENT |o--o{ BOARD : "학과 게시판"
  DEPARTMENT |o--o{ DEVICE : "소속"
  BOARD ||--o{ NOTICE : "수집"
  BOARD ||--o{ CRAWL_LOG : "크롤 기록"
  DEVICE ||--o{ DEVICE_KEYWORD : "구독"
  KEYWORD ||--o{ DEVICE_KEYWORD : ""
  DEVICE ||--o{ SCRAP : "저장"
  NOTICE ||--o{ SCRAP : ""
  DEVICE ||--o{ PUSH_LOG : "알림 기록"
```
</details>

## 기획 대비 달라진 점

| 처음 기획 | 실제 |
|---|---|
| 카테고리별(학사·장학·취업) 전체 공지 보기 | 학교마다 분류 체계가 달라 **키워드 + 검색**으로 대체 |
| 게시판별 파싱 설정 테이블 | 게시판에 **읽기 규칙 칸 + 미리 읽기·저장 관리자 API** (설정 기반 파서) |
| 추천 키워드 19개 (4분류) | 핵심 6개(장학금·채용·공모전·인턴십·학사공지·행사) + 직접 추가 — 실제 수집 공지에서도 장학·채용·대회가 가장 많았음 |
| 신규 공지 푸시 | **중복 방지·방해 금지·묶음·마감 전날 알림**을 거치는 알림 관문 |
| — | **AI 신청 기간 추출 + 저장 캘린더** (공지 양식이 제각각이고 이미지 공지가 많아서) |
| — | **크롤러 자가진단** (지도교수 피드백 후 이번 학기 핵심 과제로 선정) |
| 로그인 없는 익명 기기 | + **기기 UUID 인증** |
| 로컬 실행 | **Oracle Cloud 배포**, HTTPS, 자동 백업, 점검 스크립트 |

## 한계와 다음 단계

- [ ] 키워드 매칭 정확도 측정 (정밀도·재현율)
- [ ] 공지 수정·삭제 추적 (본문 해시)
- [ ] 외부 감시 — 서버 전체가 멈추면 경보도 멈춤
- [ ] 학부·학과 계층 지원, iOS
- [ ] Spring Boot 버전 올리기 (3.2는 무료 지원 종료)

## 개발일지

| 주차 | 내용 |
|---|---|
| [1주차](devlog/week1.md) · [2주차](devlog/week2.md) · [3주차](devlog/week3.md) | 기획, DB 설계, 개발 환경, 크롤링 가능성 검증 |
| [4주차](devlog/week4.md) | 엔티티·크롤러·공지 API — 첫 동작 |
| [5주차](devlog/week5.md) | 기기·학과·키워드 구독, 맞춤 피드 / 리스크 분류 |
| [6주차](devlog/week6.md) · [7주차](devlog/week7.md) | 크롤러 자가진단 설계·구현, Discord 경보, 스크랩 |
| [8주차](devlog/week8.md) · [9주차](devlog/week9.md) | 앱 화면 설계·구현, 키워드 매칭 연결 |
| [10주차](devlog/week10.md) | FCM 푸시 실기기, 원문 WebView |
| [11주차](devlog/week11.md) | Gemini 기간 추출 (95%), 저장 캘린더 |
| [12주차](devlog/week12.md) | 파싱 붕괴 실환경 검증, 설정 기반 파서, 알림 관문, 기기 인증, 서버 배포 |
| [13주차](devlog/week13.md) · [14주차](devlog/week14.md) | 운영, 자동 백업·점검, 최종 발표 |

## 관련 저장소

- 📱 앱: [campus-notice-hub-frontend](https://github.com/Hwan028/campus-notice-hub-frontend)
- ⚙️ 서버: [campus-notice-hub-backend](https://github.com/Hwan028/campus-notice-hub-backend)

---

<div align="center">
<sub>인하공업전문대학 AI소프트웨어학과 · <a href="https://github.com/Hwan028">장채환</a> · 2026 SW프로젝트</sub>
</div>
