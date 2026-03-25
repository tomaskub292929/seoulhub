# SeoulHub PRD (Product Requirements Document)
## 서울 거주 외국인을 위한 프리미엄 로컬 커뮤니티 & 마켓플레이스

**문서 버전**: 2.0
**작성일**: 2026-03-25
**최종 수정**: 2026-03-25 (디자인 레퍼런스 분석 추가)
**상태**: Draft

---

## 1. 제품 개요

### 1.1 비전
> Craigslist Seoul이 방치한 서울 거주 외국인 시장을 현대적 UI와 신뢰 시스템으로 재해석한 올인원 로컬 플랫폼

### 1.2 미션
서울에 사는 외국인이 집을 구하고, 일자리를 찾고, 물건을 사고팔고, 커뮤니티에 참여하는 모든 과정을 **하나의 플랫폼**에서 안전하고 편리하게 해결할 수 있도록 한다.

### 1.3 타겟 시장

| 세그먼트 | 규모 | 특성 |
|----------|------|------|
| 서울 거주 외국인 | ~400,000명 | 영어교사, 유학생, 주재원, 디지털노마드 |
| 한국 내 외국인 전체 | ~2,500,000명 | 전국 거주 외국인 |
| 한국 방문 관광객 | ~15,000,000명/년 | 단기 체류, 숙소/서비스 수요 |
| 외국인 대상 B2B | ~5,000개 사업체 | 어학원, 부동산, 이동통신, 보험 |

### 1.4 핵심 경쟁사 분석

| 플랫폼 | 타겟 | 강점 | 약점 | SeoulHub 차별화 |
|---------|------|------|------|----------------|
| Craigslist Seoul | 외국인 | 브랜드 인지도 | 1999년 UI, 사기 방치, 현지화 없음 | 모던 UI + 신뢰 시스템 |
| 당근마켓 | 한국 내국인 | 하이퍼로컬, MAU 2천만 | 한국어 전용, 외국인 소외 | 다국어 + 외국인 특화 |
| KOWORK | 외국인 취업 | 외국인 채용 특화 | 채용만 가능, 범위 협소 | 올인원 (채용+주거+거래+커뮤니티) |
| Expat.com | 해외 거주자 | 글로벌 네트워크 | 한국 특화 부족 | 서울/한국 딥 로컬라이징 |
| 번개장터 | MZ세대 | 안전결제 | 구인구직 없음, 한국어 전용 | 전 카테고리 + 다국어 |

---

## 2. 기술 스택

### 2.1 백엔드

| 항목 | 기술 | 버전 | 선정 이유 |
|------|------|------|-----------|
| 언어 | Ruby | 3.3+ | 빠른 개발 속도, 생산성 |
| 프레임워크 | Ruby on Rails | 8.0+ | Convention over Configuration, 풀스택 |
| DB | PostgreSQL | 16+ | PostGIS(지도), Full-text search, JSON |
| 검색 | pg_search + PostgreSQL FTS | - | 초기 단계 별도 검색엔진 불필요 |
| 캐시 | Redis | 7+ | 세션, 캐시, ActionCable |
| 백그라운드 잡 | Solid Queue | - | Rails 8 기본, DB 기반 큐 |
| 파일 스토리지 | Active Storage + S3 | - | 이미지 업로드 |
| 실시간 통신 | ActionCable (WebSocket) | - | 채팅, 알림 |

### 2.2 프론트엔드

| 항목 | 기술 | 선정 이유 |
|------|------|-----------|
| 뷰 렌더링 | Hotwire (Turbo + Stimulus) | Rails 네이티브, SPA급 UX |
| CSS | Tailwind CSS 4.0 | 유틸리티 퍼스트, 빠른 UI 개발 |
| 컴포넌트 | ViewComponent | 재사용 가능한 서버 컴포넌트 |
| 아이콘 | Heroicons | Tailwind 생태계 통합 |
| 애니메이션 | CSS Transitions + Stimulus | 경량, 네이티브 |

### 2.3 인프라 & 배포

| 항목 | 기술 | 선정 이유 |
|------|------|-----------|
| 배포 | Kamal 2 | Rails 8 기본 배포 도구, Docker 기반 |
| 서버 | AWS EC2 (ap-northeast-2) | 서울 리전, 저지연 |
| CDN | CloudFront | 정적 파일 가속 |
| DNS | Route 53 | AWS 통합 |
| SSL | Let's Encrypt | 무료 자동 갱신 |
| 모니터링 | Sentry + Rails 기본 로깅 | 에러 트래킹 |

### 2.4 외부 서비스 연동

| 서비스 | 용도 | API |
|--------|------|-----|
| Toss Payments | 국내 결제 (안전결제, 에스크로) | Toss Payments API |
| Kakao Map | 지도 기반 검색, 위치 표시 | Kakao Maps JavaScript API |
| DeepL | 자동 번역 (한↔영↔일↔중) | DeepL API |
| Claude API | 사기 탐지, 게시글 분류 | Anthropic API |
| AWS SES | 이메일 발송 | SES API |
| Firebase FCM | 푸시 알림 (모바일 웹) | FCM API |

---

## 3. 정보 구조 (Information Architecture)

### 3.1 사이트맵

```
SeoulHub
├── / (홈 — 지역 기반 피드)
├── /jobs (채용)
│   ├── /jobs?category=teaching (교육)
│   ├── /jobs?category=tech (IT/기술)
│   ├── /jobs?category=hospitality (서비스업)
│   ├── /jobs?category=labor (일반노동)
│   ├── /jobs?category=office (사무직)
│   └── /jobs/:id (채용 상세)
├── /housing (주거)
│   ├── /housing?type=apartment (아파트)
│   ├── /housing?type=room (원룸/쉐어)
│   ├── /housing?type=short_term (단기)
│   └── /housing/:id (매물 상세)
├── /market (중고거래)
│   ├── /market?category=electronics (전자기기)
│   ├── /market?category=furniture (가구)
│   ├── /market?category=free (무료나눔)
│   └── /market/:id (상품 상세)
├── /services (서비스)
│   ├── /services?category=moving (이사)
│   ├── /services?category=translation (통역/번역)
│   ├── /services?category=visa (비자 대행)
│   └── /services/:id (서비스 상세)
├── /community (커뮤니티)
│   ├── /community/events (이벤트)
│   ├── /community/language-exchange (언어교환)
│   ├── /community/groups (동호회)
│   └── /community/:id (게시글 상세)
├── /messages (채팅)
│   └── /messages/:conversation_id
├── /auth
│   ├── /auth/signup (회원가입)
│   ├── /auth/login (로그인)
│   └── /auth/verify (인증)
├── /profile
│   ├── /profile/edit (프로필 수정)
│   ├── /profile/listings (내 게시글)
│   ├── /profile/favorites (즐겨찾기)
│   └── /profile/settings (설정)
├── /dashboard (Pro 회원/비즈니스 대시보드)
└── /admin (관리자)
    ├── /admin/users
    ├── /admin/listings
    ├── /admin/reports
    └── /admin/analytics
```

### 3.2 데이터 모델 (ERD)

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│    users      │     │   listings    │     │    categories     │
├──────────────┤     ├──────────────┤     ├──────────────────┤
│ id           │──┐  │ id           │  ┌──│ id               │
│ email        │  │  │ title        │  │  │ name             │
│ password_hash│  │  │ body         │  │  │ slug             │
│ name         │  ├─→│ user_id (FK) │  │  │ section          │
│ locale       │  │  │ category_id  │←─┘  │ parent_id (FK)   │
│ avatar       │  │  │ listing_type │     │ icon             │
│ phone        │  │  │ status       │     └──────────────────┘
│ bio          │  │  │ price        │
│ visa_type    │  │  │ currency     │     ┌──────────────────┐
│ verified     │  │  │ latitude     │     │  conversations    │
│ verified_at  │  │  │ longitude    │     ├──────────────────┤
│ role         │  │  │ district     │     │ id               │
│ pro_member   │  │  │ address      │  ┌──│ listing_id (FK)  │
│ locale_pref  │  │  │ boosted      │  │  │ created_at       │
│ created_at   │  │  │ boosted_until│  │  └──────────────────┘
│ updated_at   │  │  │ expires_at   │  │          │
└──────────────┘  │  │ views_count  │  │          │ has_many
       │          │  │ created_at   │  │          ▼
       │          │  │ updated_at   │  │  ┌──────────────────┐
       │ has_many │  └──────────────┘  │  │    messages       │
       │          │         │          │  ├──────────────────┤
       │          │         │ has_many  │  │ id               │
       │          │         ▼          │  │ conversation_id  │
       │          │  ┌──────────────┐  │  │ sender_id (FK)   │
       │          │  │   images      │  │  │ body             │
       │          │  ├──────────────┤  │  │ translated_body  │
       │          │  │ id           │  │  │ read_at          │
       │          │  │ listing_id   │  │  │ created_at       │
       │          │  │ file (AS)    │  │  └──────────────────┘
       │          │  │ position     │  │
       │          │  └──────────────┘  │  ┌──────────────────┐
       │          │                    │  │ conversation_    │
       │          │  ┌──────────────┐  │  │ participants     │
       │          │  │   reviews     │  │  ├──────────────────┤
       │          │  ├──────────────┤  │  │ conversation_id  │
       │          └─→│ reviewer_id  │  │  │ user_id          │
       │             │ reviewee_id  │  │  └──────────────────┘
       │             │ listing_id   │←─┘
       │             │ rating       │     ┌──────────────────┐
       │             │ body         │     │   favorites       │
       │             │ created_at   │     ├──────────────────┤
       │             └──────────────┘     │ user_id (FK)     │
       │                                  │ listing_id (FK)  │
       ├─────────────────────────────────→│ created_at       │
       │                                  └──────────────────┘
       │
       │             ┌──────────────┐     ┌──────────────────┐
       │             │  payments     │     │   reports         │
       │             ├──────────────┤     ├──────────────────┤
       └────────────→│ user_id      │     │ id               │
                     │ listing_id   │     │ reporter_id (FK) │
                     │ payment_type │     │ listing_id (FK)  │
                     │ amount       │     │ reason           │
                     │ currency     │     │ description      │
                     │ status       │     │ status           │
                     │ provider     │     │ resolved_at      │
                     │ provider_id  │     │ created_at       │
                     │ created_at   │     └──────────────────┘
                     └──────────────┘

┌──────────────────┐
│   boosts          │
├──────────────────┤
│ id               │
│ listing_id (FK)  │
│ user_id (FK)     │
│ boost_type       │
│ started_at       │
│ expires_at       │
│ payment_id (FK)  │
└──────────────────┘
```

### 3.3 핵심 Enum 값

```ruby
# listing_type
enum :listing_type, {
  job: "job",
  housing: "housing",
  market: "market",
  service: "service",
  community: "community"
}

# status
enum :status, {
  draft: "draft",
  active: "active",
  expired: "expired",
  sold: "sold",
  filled: "filled",
  removed: "removed",
  flagged: "flagged"
}

# visa_type (사용자 비자)
enum :visa_type, {
  tourist: "tourist",       # 관광 (B-1/B-2)
  student: "student",       # 유학 (D-2)
  teaching: "teaching",     # 영어교사 (E-2)
  professional: "professional", # 전문직 (E-7)
  resident: "resident",     # 거주 (F-2/F-5/F-6)
  working_holiday: "working_holiday", # 워킹홀리데이 (H-1)
  digital_nomad: "digital_nomad",     # 디지털노마드 (F-1-D)
  other: "other"
}

# role
enum :role, {
  user: "user",
  pro: "pro",
  business: "business",
  admin: "admin"
}

# payment_type
enum :payment_type, {
  boost: "boost",
  job_posting: "job_posting",
  pro_subscription: "pro_subscription",
  escrow: "escrow",
  sponsorship: "sponsorship"
}

# section (카테고리 섹션)
enum :section, {
  jobs: "jobs",
  housing: "housing",
  market: "market",
  services: "services",
  community: "community"
}
```

---

## 4. 기능 요구사항

### 4.1 Phase 1 — MVP (런칭 목표: 8주)

#### F1. 사용자 인증 & 프로필
| ID | 요구사항 | 우선순위 | 상세 |
|----|----------|:--------:|------|
| F1.1 | 이메일 회원가입/로그인 | P0 | Devise 기반 |
| F1.2 | 소셜 로그인 (Google, Kakao) | P0 | OmniAuth |
| F1.3 | 프로필 설정 (이름, 사진, 자기소개) | P0 | Active Storage 이미지 |
| F1.4 | 언어 설정 (en/ko/ja/zh) | P0 | Rails I18n |
| F1.5 | 비자 타입 선택 (선택사항) | P1 | 인증 배지 연동 |

#### F2. 게시글 (Listings) CRUD
| ID | 요구사항 | 우선순위 | 상세 |
|----|----------|:--------:|------|
| F2.1 | 게시글 작성 (제목, 본문, 카테고리, 가격, 위치) | P0 | Turbo Frame 폼 |
| F2.2 | 이미지 다중 업로드 (최대 10장) | P0 | Active Storage + S3, 드래그앤드롭 |
| F2.3 | 게시글 수정/삭제 | P0 | 본인 게시글만 |
| F2.4 | 게시글 목록 (카드형 그리드) | P0 | Turbo Frame 무한스크롤 |
| F2.5 | 게시글 상세 페이지 | P0 | 이미지 갤러리, 지도, 작성자 정보 |
| F2.6 | 카테고리 필터링 | P0 | Turbo Frame 동적 필터 |
| F2.7 | 검색 (제목 + 본문 풀텍스트) | P0 | pg_search gem |
| F2.8 | 지역(구) 기반 필터 | P0 | 서울 25개 구 선택 |
| F2.9 | 즐겨찾기 (찜) | P0 | Stimulus 토글 |
| F2.10 | 게시글 조회수 카운트 | P1 | Counter cache |

#### F3. 채팅 (Messaging)
| ID | 요구사항 | 우선순위 | 상세 |
|----|----------|:--------:|------|
| F3.1 | 1:1 실시간 채팅 | P0 | ActionCable WebSocket |
| F3.2 | 게시글에서 바로 채팅 시작 | P0 | "메시지 보내기" 버튼 |
| F3.3 | 채팅 목록 (최근 순) | P0 | 읽지 않은 메시지 표시 |
| F3.4 | 자동 번역 (한↔영) | P1 | DeepL API, 원문/번역 토글 |
| F3.5 | 읽음 표시 | P1 | read_at 타임스탬프 |

#### F4. 지도 기반 기능
| ID | 요구사항 | 우선순위 | 상세 |
|----|----------|:--------:|------|
| F4.1 | 게시글 작성 시 위치 선택 (지도 핀) | P0 | Kakao Map API |
| F4.2 | 목록 페이지 지도 뷰 | P1 | 리스트 ↔ 지도 토글 |
| F4.3 | 내 주변 검색 (반경 설정) | P1 | PostGIS ST_DWithin |

#### F5. 신고 & 안전
| ID | 요구사항 | 우선순위 | 상세 |
|----|----------|:--------:|------|
| F5.1 | 게시글 신고 기능 | P0 | 사유 선택 + 설명 |
| F5.2 | 사용자 차단 | P0 | 차단 시 채팅/게시글 숨김 |
| F5.3 | AI 사기 탐지 (자동 플래깅) | P1 | Claude API 게시글 분석 |

#### F6. 관리자 기능
| ID | 요구사항 | 우선순위 | 상세 |
|----|----------|:--------:|------|
| F6.1 | 관리자 대시보드 | P0 | 신고 관리, 유저 관리 |
| F6.2 | 게시글 승인/삭제/플래그 | P0 | 상태 변경 |
| F6.3 | 기본 통계 (가입자, 게시글, 조회수) | P1 | 차트 표시 |

### 4.2 Phase 2 — 수익화 (MVP 후 4주)

#### F7. 유료 채용공고
| ID | 요구사항 | 우선순위 | 상세 |
|----|----------|:--------:|------|
| F7.1 | 비즈니스 계정 유형 | P0 | 어학원, 기업용 |
| F7.2 | 유료 채용공고 작성 | P0 | 결제 후 게시 활성화 |
| F7.3 | 채용공고 프리미엄 템플릿 | P1 | 로고, 회사 소개, 복리후생 |
| F7.4 | 채용공고 가격 체계 | P0 | ₩30,000 (30일) / ₩50,000 (60일) / ₩100,000 (90일+상단) |

#### F8. 부스트 (상단 노출)
| ID | 요구사항 | 우선순위 | 상세 |
|----|----------|:--------:|------|
| F8.1 | 게시글 부스트 구매 | P0 | 7일 ₩5,000 / 14일 ₩8,000 / 30일 ₩15,000 |
| F8.2 | 부스트된 게시글 상단 고정 + 배지 표시 | P0 | "Boosted" 라벨 |
| F8.3 | 부스트 만료 알림 | P1 | 이메일 + 인앱 |

#### F9. 결제 시스템
| ID | 요구사항 | 우선순위 | 상세 |
|----|----------|:--------:|------|
| F9.1 | Toss Payments 연동 | P0 | 카드, 계좌이체, 간편결제 |
| F9.2 | 결제 내역 조회 | P0 | 마이페이지 |
| F9.3 | 영수증 발급 | P1 | PDF 생성 |

### 4.3 Phase 3 — 성장 (런칭 후 3~6개월)

#### F10. Pro 멤버십 (구독)
| ID | 요구사항 | 우선순위 | 상세 |
|----|----------|:--------:|------|
| F10.1 | Pro 월간 구독 (₩9,900/월) | P0 | 자동결제 |
| F10.2 | Pro 혜택: 무제한 부스트, 분석 대시보드, 우선 노출 | P0 | |
| F10.3 | 구독 관리 (변경, 취소) | P0 | |

#### F11. 안전결제 (에스크로)
| ID | 요구사항 | 우선순위 | 상세 |
|----|----------|:--------:|------|
| F11.1 | 중고거래 안전결제 | P0 | 거래액 3.3% 수수료 |
| F11.2 | 구매 확인 후 정산 | P0 | 72시간 확인 기간 |
| F11.3 | 분쟁 중재 | P1 | 관리자 개입 |

#### F12. B2B 스폰서십
| ID | 요구사항 | 우선순위 | 상세 |
|----|----------|:--------:|------|
| F12.1 | 스폰서 배너 영역 | P0 | 카테고리별 사이드바/상단 |
| F12.2 | 스폰서 관리 대시보드 | P1 | 노출수, 클릭수 통계 |

#### F13. 고급 기능
| ID | 요구사항 | 우선순위 | 상세 |
|----|----------|:--------:|------|
| F13.1 | 이메일 알림 (새 게시글, 채팅) | P0 | ActionMailer + SES |
| F13.2 | 푸시 알림 (PWA) | P1 | Service Worker + FCM |
| F13.3 | 사용자 인증 배지 (이메일, 전화, 비자) | P1 | 단계별 인증 |
| F13.4 | 리뷰 & 평점 시스템 | P1 | 거래 완료 후 상호 평가 |
| F13.5 | SEO 최적화 | P0 | 메타태그, 구조화 데이터, sitemap |

---

## 5. 비기능 요구사항

### 5.1 성능
| 항목 | 목표 |
|------|------|
| 초기 페이지 로드 (LCP) | < 2.5초 |
| 페이지 전환 (Turbo) | < 500ms |
| 검색 응답 | < 300ms |
| WebSocket 메시지 전달 | < 100ms |
| 이미지 업로드 | 장당 < 3초 (5MB 이하) |
| 동시 접속자 | 1,000명 이상 |

### 5.2 보안
| 항목 | 구현 |
|------|------|
| 인증 | Devise + bcrypt, 세션 기반 |
| CSRF 방어 | Rails 기본 토큰 |
| XSS 방어 | Rails 기본 이스케이핑, CSP 헤더 |
| SQL Injection | ActiveRecord 파라미터 바인딩 |
| 파일 업로드 | 확장자/MIME 검증, 이미지 리사이징 |
| Rate Limiting | Rack::Attack (API, 로그인, 게시글 작성) |
| 개인정보 | 이메일/전화번호 비공개, 채팅으로만 연락 |

### 5.3 접근성 & 다국어
| 항목 | 구현 |
|------|------|
| 지원 언어 | 영어 (기본), 한국어, 일본어, 중국어 (간체) |
| i18n | Rails I18n (YAML locale 파일) |
| 자동 번역 | DeepL API (채팅, 게시글 본문) |
| 반응형 | 모바일 퍼스트, Tailwind 브레이크포인트 |
| 접근성 | WCAG 2.1 AA 준수 (시맨틱 HTML, ARIA) |

### 5.4 확장성
| 단계 | 인프라 |
|------|--------|
| MVP (0~1,000 DAU) | EC2 t3.medium 단일 서버 |
| 성장기 (1,000~10,000 DAU) | EC2 + RDS + ElastiCache 분리 |
| 확장기 (10,000+ DAU) | ECS/EKS 컨테이너, 오토스케일링 |

---

## 6. 디자인 레퍼런스 분석

> Firecrawl MCP를 활용하여 3개 레퍼런스 사이트의 브랜딩, 레이아웃, UI 패턴, 신뢰 시스템을 심층 분석한 결과이다.
> 이 분석은 SeoulHub의 UI/UX 설계 기준점으로 사용한다.

### 6.1 종합 점수표

| 평가 항목 | Airbnb | Karrot (당근) | NomadList |
|-----------|:------:|:------------:|:---------:|
| 시각적 완성도 | **9.5** | 8.5 | 7.5 |
| SeoulHub 적합도 | **8.5** | 7.5 | 7.0 |
| 모바일 UX | **9.0** | 8.0 | 8.0 |
| 신뢰감 전달 | **9.0** | 8.5 | 8.5 |
| **종합** | **9.0** | **8.0** | **7.8** |

### 6.2 1위: Airbnb (종합 9.0/10) — 시각적 완성도 + 신뢰 시스템의 정석

#### 브랜딩
| 역할 | 메인 | 검색 결과 |
|------|------|----------|
| Primary | `#FF5A5F` (Rausch Pink) | `#FF385C` (진화된 Rausch) |
| Accent | `#224CA4` (딥 블루) | `#FF385C` |
| Background | `#FFFFFF` | `#FFFFFF` |
| Text | `#222222` | `#6A6A6A` |

- **폰트**: Airbnb Cereal VF (자체 Variable Font) + Circular (헤딩)
- **톤앤매너**: Warm & Human — 핑크 브랜드 컬러, 둥근 모서리(8~17px), 사진 중심
- 배경을 철저히 화이트로 유지하여 사진 콘텐츠가 시각적 주인공이 되도록 설계

#### 레이아웃 & UI 패턴
- **네비게이션**: `Homes | Experiences | Services` 3탭 + 중앙 검색바 + 우측 프로필
- **검색바**: `Where | When | Who` 3-필드 pill 형태, 그림자 부유감
- **카드 구조**: `[이미지 캐러셀] → [배지 오버레이] → [타입 in 지역] → [가격] → [별점(리뷰수)]`
- **그리드**: 홈은 수평 캐러셀, 검색은 반응형 1~4열 그리드
- **border-radius**: 메인 17px, 검색 8px
- **spacing base unit**: 4px 배수 시스템
- **필터 칩**: `Kitchen | Wifi | Pool | Free parking` 아이콘+텍스트 수평 스크롤

#### 신뢰 구축 요소
- **3단계 배지**: 일반 < Guest Favorite < Top Guest Favorite + Superhost
- **평점**: 5점 만점 소수점 2자리 (4.96, 4.98)
- **AirCover**: 게스트용 + 호스트용 보호 프로그램
- **가격 투명성**: "총 비용 일괄 표시" 정책
- **서울 현지 인증**: "Seoul City Hanok Experience Project", "Seoul Excellent Stay" 등 공식 배지

#### 다국어 UX
- **자동번역 + 원문 토글**: "Some info has been automatically translated" + "Show original language"
- 한국어/영어 혼용 텍스트 자동 처리

#### SeoulHub에 가져갈 핵심 요소
1. **카드 캐러셀 + 카테고리 분리 홈 레이아웃** — "Hot Jobs in Gangnam", "Featured Housing in Itaewon" 등 섹션별 캐러셀
2. **검색바 `What | Where | Budget`** 패턴 — pill 형태, 그림자 부유감
3. **3단계 신뢰 배지** — 일반 → Verified Member → Trusted Member + "Seoul Expert" 배지
4. **자동번역 + 원문 토글** — 한↔영 게시글 본문 + 채팅
5. **가격 투명성 원칙** — 숨겨진 비용 없이 총 비용 1차 표시

### 6.3 2위: Karrot/당근마켓 글로벌 (종합 8.0/10) — 로컬 마켓플레이스의 정석

#### 브랜딩
| 역할 | 컬러 | 설명 |
|------|------|------|
| Primary/Accent | `#FF6600` (오렌지) | CTA, 로고, 핵심 인터랙션 |
| 로고 잎사귀 | `#00A05B` (그린) | 당근 아이콘 포인트 |
| Background | `#FFFFFF` | 클린한 화이트 |
| Text | `#1A1C20` ~ `#2A3038` | 소프트 블랙 |
| Muted | `#555D6D` ~ `#9CA3AF` | 미디엄~라이트 그레이 |

- **폰트**: Pretendard Variable (한국 고품질 산세리프) — heading/body 통일
- **톤앤매너**: Playful, Warm, Community-driven
- 오렌지 단일 액센트로 브랜드 아이덴티티를 강하게 전달하면서 나머지는 흑백 그레이스케일로 콘텐츠(상품 사진)를 돋보이게 함

#### 레이아웃 & UI 패턴
- **네비게이션**: 로고(좌) + Sign In/Sell(우) 미니멀 구조
- **"Sell" 버튼**: `#FF6600` 배경 + pill 형태(border-radius: 9999px) — 가장 눈에 띄는 CTA
- **카드 구조**: `[정사각 썸네일 300x300 WebP] → [가격 Bold] → [상품명]` — 보더/그림자 없는 플랫 디자인
- **필터 사이드바**: Location(지도) / Status / Category(17개) / Price(프리셋+커스텀)
- **spacing base unit**: 4px 배수
- **border-radius**: 카드 0px(직각) vs 버튼 9999px(pill) 극단적 대비
- **이미지 최적화**: WebP + CDN + crop 모드

#### 상세 페이지 구조
1. 이미지 갤러리 (1440x1440 + 썸네일 인디케이터)
2. 브레드크럼: Buy & Sell > 상품명
3. 상품 정보: 제목 > 가격 > 등록 시간 > 설명
4. 속성 태그: Condition(New/Used), Brand
5. WHERE TO MEET: 지도 기반 만남 장소
6. 판매자 정보: 프로필 + verified 배지 + 매너 점수 + 리뷰 수
7. CTA: "SEND CHAT TO SELLER"
8. 관련: "Other listings by [판매자]" + "Popular on Karrot" 캐러셀

#### 신뢰 구축 요소
- **ID Verified**: 판매자 프로필 옆 verified 배지
- **매너 점수**: 하트 아이콘 + 숫자(예: 65), 한국 "매너온도"의 글로벌 버전
- **활동 지표 공개**: "1 chats, 0 favorites, 2 views" 상품별 투명 공개
- **VoIP 통화**: 개인번호 노출 없이 안전 통화
- **사회적 증거**: "Trusted by 32 million neighbours"
- **기관 신뢰**: DST, SoftBank, Altos 투자자 로고 + Bloomberg, TechCrunch 미디어

#### SeoulHub에 가져갈 핵심 요소
1. **매너온도 → "Seoul Trust Score"** — ID 인증(여권/ARC) + 거래 완료 수 + 리뷰 + 커뮤니티 활동 종합 점수. 3단계(Basic / ID Verified / Premium Trusted)
2. **정사각 썸네일 + 가격 + 제목 카드** — 카테고리별 차별화: Market(사진+가격+제목+지역), Housing(사진+월세+방유형+지역), Jobs(로고+직무+급여+비자배지), Services(사진+서비스명+평점+리뷰)
3. **사이드바 필터 (위치/카테고리/가격)** — 서울 25개 구 1차 필터 + 외국인 밀집 핫스팟(이태원, 한남, 연남, 성수) 강조
4. **"SEND CHAT TO SELLER" CTA** — 게시글 상세에서 채팅 유도 고정 버튼
5. **판매자 프로필 섹션** — 프로필 사진 + 인증 배지 + 점수 + 리뷰 수 + 언어 배지(EN/KR/JP) + 응답 시간

### 6.4 3위: NomadList (종합 7.8/10) — 외국인/다국적 유저 UX의 교과서

#### 브랜딩
| 역할 | 컬러 | 설명 |
|------|------|------|
| Primary | `#2BDE73` (밝은 초록) | 로고 간접 활용 |
| Accent/CTA | `#FF4742` (레드-오렌지) | CTA, 로고 아이콘, 링크 |
| Background | `#FBFAF8` (웜 오프화이트) | 눈 피로 감소, 순백 회피 |
| Text | `#1C1C1C` (소프트 블랙) | #000 회피 |
| Border | `#DDDDDD` (연회색) | 카드 경계 |

- **폰트**: Nunito (Google Fonts, 라운드형 산세리프) — 둥근 글자형이 친근한 인상
- **톤앤매너**: 캐주얼-프로페셔널 — 이모지를 카테고리 아이콘으로 적극 활용하여 국제적/캐주얼 느낌
- **border-radius**: 모든 컴포넌트 12px 통일 적용
- **그림자**: 미세한 `rgba(0,0,0,0.1) 1px 2px 4px`

#### 레이아웃 & UI 패턴
- **네비게이션**: Cities | Trips | Chat 3탭 + 숫자 뱃지(예: Chat 42)
- **사이드바**: 이모지 접두사 카테고리별 정리 (General, Community, Tools, Help)
- **도시 카드**: 수평 레이아웃 — 좌측 사진 + 우측 데이터(스코어 탭, 날씨, 비용, 인터넷 속도)
- **뷰 전환**: Grid / Map / Chart 3가지 레이아웃 옵션
- **필터**: 200개+ 정렬 기준 (Nomad Score, Cost, Internet, Fun, Safety, Temperature, AQI 등)

#### 서울 상세 페이지 (nomadlist.com/seoul)
- **히어로**: 풀폭 배경 사진 + 도시명 + 별점 3.91/5 + 1,338 리뷰
- **17개 탭**: Scores / Guide / Pros&Cons / Reviews / Cost of Living / People / Chat / Photos / Weather / Trends / Demographics / Neighborhoods / Coworking / Video / Remote jobs / Near / Next / Similar
- **데이터 테이블**: 50개+ 메트릭을 이모지+key-value로 표시
- **실용 정보**: 택시앱(Kakao T), 탭워터 안전성, 팁 문화, ATM 인출, 카드 결제 가능 여부
- **AI 요약 리뷰**: 다수 리뷰를 AI로 요약 + 시간순 개별 리뷰
- **사진 투표**: 커뮤니티가 도시 대표 사진에 투표

#### 커뮤니티 & 외국인 UX
- **실시간 체크인**: "8,400 remote workers in Seoul now"
- **멤버 아바타 스트립**: 프로필 사진 가로 스크롤
- **밋업 시스템**: 도시별 월 14회 정기 밋업, RSVP + 참가자 미리보기
- **언어**: 전체 영어 단일 언어 (다국적 공용어)
- **통화**: USD 기준 + 현지 환율 정보 별도 제공 (10,000 KRW = USD 6.67)
- **이모지 국기**: 국가 표시에 이모지 플래그 (언어 장벽 최소화)
- **가격대별 이모지 라벨**: Affordable → Pricey → Very expensive → Extremely expensive

#### 신뢰 구축 요소
- **별점 + 리뷰 수** (3.91/5, 1,338 reviews)
- **미디어 배지**: NYT, BBC, CNN, Financial Times
- **"#1 Nomad Community Since 2014"** + 히스토리 신뢰
- **실시간 데이터**: last updated 타임스탬프, 실시간 날씨/AQI
- **커뮤니티 규모**: "754 new members/month"

#### SeoulHub에 가져갈 핵심 요소
1. **이모지 기반 카테고리 아이콘** — 다국적 사용자가 언어 없이도 카테고리 인식 가능. 네비게이션, 필터, 카드 내 속성에 이모지 활용
2. **실시간 커뮤니티 인디케이터** — "현재 강남에 활동 중인 멤버 247명", 프로필 아바타 행, 최근 활동 피드
3. **외국인 실용정보 Key-Value 테이블** — 비자 정보, 외국인 등록 절차, 긴급 연락처, 병원/약국, 택시앱, 팁 문화 등 구/동별 가이드
4. **데이터 기반 리스팅 카드** — 스코어+이모지+숫자 조합. 주거 카드에 월세+보증금+지하철역 거리+외국인 친화도. 가격대별 이모지 라벨
5. **AI 요약 리뷰** — 다수 리뷰를 빠르게 파악. 지역별/서비스별 리뷰 AI 요약 + 원본 토글

---

## 7. UI/UX 디자인 시스템

> 섹션 6의 레퍼런스 분석을 기반으로 SeoulHub 고유의 디자인 시스템을 정의한다.

### 7.1 디자인 원칙

| 순서 | 원칙 | 근거 (레퍼런스) |
|:----:|------|----------------|
| 1 | **모바일 퍼스트** — 전체 트래픽 70%+ 모바일 예상 | Airbnb PWA, Karrot 앱 유도, NomadList 단일 컬럼 |
| 2 | **사진이 주인공** — UI 색상을 절제하고 콘텐츠 사진이 돋보이도록 | Airbnb 화이트 배경, Karrot 그레이스케일 절제 |
| 3 | **카드 기반 레이아웃** — 캐러셀 + 그리드 하이브리드 | Airbnb 도시별 캐러셀, Karrot 카드 그리드 |
| 4 | **신뢰 시그널 상시 노출** — 배지, 점수, 리뷰가 항상 보이도록 | Airbnb 3단계 배지, Karrot 매너온도, NomadList 별점 |
| 5 | **직관적 다국어** — 이모지 아이콘 + 자동번역 + 원문 토글 | NomadList 이모지, Airbnb 자동번역 |
| 6 | **가격 투명성** — 총 비용 1차 표시, 숨겨진 비용 없음 | Airbnb "all fees included" 정책 |

### 7.2 컬러 시스템

> Airbnb의 화이트 베이스 + Karrot의 단일 액센트 절제 + NomadList의 웜 오프화이트를 결합

```
── Brand ──
Primary:      #2563EB (Blue-600)     — 신뢰, 전문성 (CTA, 링크, 핵심 인터랙션)
Primary Hover: #1D4ED8 (Blue-700)    — 호버/액티브 상태

── Status ──
Success:      #059669 (Emerald-600)  — 거래 완료, 인증 완료, 활성 상태
Warning:      #F59E0B (Amber-500)    — 부스트, 프리미엄, 만료 임박
Danger:       #DC2626 (Red-600)      — 경고, 삭제, 신고

── Surface ──
Background:   #FAFAF9 (Warm Gray-50) — 라이트 모드 (NomadList 참고, 순백 회피)
Surface:      #FFFFFF (White)        — 카드 배경, 인풋 배경
Dark BG:      #111827 (Gray-900)     — 다크 모드 배경
Dark Surface: #1F2937 (Gray-800)     — 다크 모드 카드

── Text ──
Text Primary:  #1C1C1C (Soft Black)  — 기본 텍스트 (NomadList 참고, #000 회피)
Text Secondary:#6B7280 (Gray-500)    — 보조 텍스트, 타임스탬프
Text Muted:    #9CA3AF (Gray-400)    — 플레이스홀더, 비활성

── Border ──
Border:       #E5E7EB (Gray-200)     — 카드 경계, 구분선
Border Focus: #2563EB (Blue-600)     — 포커스 링

── Badge ──
Verified:     #059669 (Emerald-600)  — 인증 완료 배지
Trusted:      #7C3AED (Violet-600)   — 프리미엄 신뢰 배지
Boosted:      #F59E0B (Amber-500)    — 부스트 배지
```

### 7.3 타이포그래피

> Karrot의 Pretendard + NomadList의 라운드형 조합을 참고

```
── 폰트 스택 ──
Primary (한/영 공용): "Pretendard Variable", -apple-system, BlinkMacSystemFont,
                      "Segoe UI", Roboto, "Helvetica Neue", sans-serif

── 사이즈 스케일 (모바일 / 데스크톱) ──
H1:     24px / 32px   — 페이지 제목
H2:     20px / 26px   — 섹션 제목
H3:     18px / 22px   — 카드 제목
Body:   14px / 16px   — 본문
Caption: 12px / 14px  — 보조 정보, 타임스탬프
Badge:  11px / 12px   — 배지 텍스트

── Weight ──
Bold:     700  — 가격, 제목, CTA
Semibold: 600  — 섹션 헤더, 사용자 이름
Regular:  400  — 본문, 설명
```

### 7.4 컴포넌트 시스템

> Airbnb의 둥근 모서리 + Karrot의 pill 버튼 + NomadList의 12px 통일을 결합

```
── Border Radius ──
Card:       12px    (NomadList 통일 참고)
Button:     9999px  (Karrot pill 형태)
Input:      8px     (Airbnb 검색 참고)
Badge:      6px     (컴팩트 라벨)
Avatar:     9999px  (원형)
Image:      12px    (카드 이미지)

── Shadow ──
Card:       0 1px 3px rgba(0,0,0,0.08)   (미세한 깊이감)
Card Hover: 0 4px 12px rgba(0,0,0,0.12)  (호버 시 부상)
Dropdown:   0 4px 16px rgba(0,0,0,0.16)  (드롭다운/모달)
Search Bar: 0 2px 8px rgba(0,0,0,0.10)   (Airbnb 검색바 부유감)

── Spacing Base Unit ──
4px 배수: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64
```

### 7.5 신뢰 시스템 디자인 (Seoul Trust System)

> Airbnb 3단계 배지 + Karrot 매너온도 + NomadList 커뮤니티 인디케이터를 통합

#### 사용자 인증 배지 (3단계)
```
┌─────────────────────────────────────────────────────────────┐
│ Level 1: Basic           이메일 인증만 완료                   │
│ ○ 회색 체크               신뢰 점수 0~30                     │
├─────────────────────────────────────────────────────────────┤
│ Level 2: Verified        이메일 + 전화번호 + 신분증(ARC/여권)  │
│ ✅ 초록 체크 + "Verified"  신뢰 점수 31~70                   │
├─────────────────────────────────────────────────────────────┤
│ Level 3: Trusted         거래 10회+ 완료, 평점 4.5+          │
│ 🛡️ 보라 실드 + "Trusted"  신뢰 점수 71~100                  │
└─────────────────────────────────────────────────────────────┘
```

#### Seoul Trust Score (신뢰 점수)
```
점수 구성:
├── 인증 완료      +20점  (이메일 +5, 전화 +5, 신분증 +10)
├── 거래 완료 수    +30점  (건당 +3, 최대 30)
├── 평균 리뷰 평점  +30점  (4.5+ = 30, 4.0+ = 20, 3.5+ = 10)
├── 커뮤니티 활동   +10점  (게시글, 댓글, 이벤트 참여)
└── 가입 기간      +10점  (6개월+ = 10, 3개월+ = 5)
    ────────────
    합계: 0~100점

표시 방식: 하트 아이콘 + 숫자 + 컬러 (Karrot 매너온도 참고)
  0~30:  💙 Blue (신규)
  31~70: 💚 Green (활동 중)
  71~100: 💜 Purple (신뢰)
```

#### 특수 배지
| 배지 | 대상 | 조건 |
|------|------|------|
| Seoul Expert | 서비스 제공자 | 거래 50회+, 평점 4.8+ |
| Biz Verified | 기업/어학원 | 사업자등록증 인증 |
| Visa: E-2 / F-4 등 | 사용자 (선택) | 비자 타입 자발적 공개 |
| Language: EN/KR/JP/CN | 사용자 | 구사 언어 표시 |

### 7.6 주요 화면 와이어프레임

#### 홈 화면 (/) — Airbnb 캐러셀 + Karrot 카드 혼합

```
┌──────────────────────────────────────────┐
│  Logo        [ What | Where | Budget 🔍] │  ← Airbnb식 pill 검색바
│                                    🔔 👤 │
├──────────────────────────────────────────┤
│  🏠 All  💼 Jobs  🏠 Housing  🛒 Market │  ← 이모지 카테고리 탭
│  🔧 Services  👥 Community               │    (NomadList 참고)
├──────────────────────────────────────────┤
│                                          │
│  🔥 Hot Jobs in Gangnam        See all → │  ← Airbnb식 캐러셀 섹션
│  ┌────────┐ ┌────────┐ ┌────────┐       │
│  │ 🏢 img │ │ 🏢 img │ │ 🏢 img │  ···  │
│  │ Title  │ │ Title  │ │ Title  │       │
│  │ ₩2.5M  │ │ ₩3.0M  │ │ ₩2.8M  │       │
│  │ 📍 E-2 │ │ 📍 F-4 │ │ 📍 Any │       │
│  └────────┘ └────────┘ └────────┘       │
│                                          │
│  🏠 Featured Housing in Itaewon See all →│
│  ┌────────┐ ┌────────┐ ┌────────┐       │
│  │ 📷 img │ │ 📷 img │ │ 📷 img │  ···  │
│  │ Studio │ │ 1BR    │ │ Share  │       │
│  │ ₩800K  │ │ ₩1.2M  │ │ ₩500K  │       │
│  │ 📍 Mapo│ │📍Yongsan│ │📍Jongno│       │
│  └────────┘ └────────┘ └────────┘       │
│                                          │
│  🛒 Trending in Market          See all →│
│  ┌────────┐ ┌────────┐ ┌────────┐       │
│  │ 📷 img │ │ 📷 img │ │ 📷 img │  ···  │
│  │ MacBook│ │ Sofa   │ │ Bike   │       │
│  │ ₩800K  │ │ ₩150K  │ │ FREE   │       │
│  │ ⭐ 4.8 │ │ ⭐ 4.5 │ │ ⭐ 5.0 │       │
│  └────────┘ └────────┘ └────────┘       │
│                                          │
│  👥 Community                    See all →│
│  "247 members active in Gangnam now" 👤👤 │  ← NomadList식 실시간 인디케이터
│                                          │
├──────────────────────────────────────────┤
│  🏠      💼      🛒      💬      👤     │  ← 하단 탭바 (모바일)
│ Home    Jobs   Market   Chat   Profile   │
└──────────────────────────────────────────┘
```

#### 게시글 상세 (/listings/:id) — Karrot 상세 + Airbnb 배지

```
┌──────────────────────────────────────────┐
│  ← Back                        ♡   ⚑    │
├──────────────────────────────────────────┤
│ ┌──────────────────────────────────────┐ │
│ │                                      │ │
│ │      이미지 캐러셀 (swipe)            │ │  ← Airbnb식 이미지 슬라이더
│ │         ● ○ ○ ○ ○                   │ │
│ └──────────────────────────────────────┘ │
│                                          │
│  [BOOSTED]  [Verified Seller]            │  ← 배지 오버레이
│                                          │
│  ₩250,000               (총 비용 포함)   │  ← 가격 투명성
│  Studio Apartment in Hongdae             │
│  📍 Mapo-gu · 2시간 전                   │
│                                          │
│  ──────────────────────────────────────  │
│  👤 John D.  💚 72  ✅ Verified          │  ← Karrot식 판매자 프로필
│  🇺🇸 EN KR  ⏱ "Usually responds < 1hr"  │  ← 언어+응답시간 (NomadList)
│  ⭐ 4.8 (23 reviews)                    │
│  ──────────────────────────────────────  │
│                                          │
│  설명 본문 (한국어 원문)                   │
│  [🌐 Show translation]                   │  ← Airbnb 자동번역 토글
│  ──────────────────────────────────────  │
│  번역된 본문 (영어)                       │
│                                          │
│  ──────────────────────────────────────  │
│  📍 WHERE TO MEET                       │  ← Karrot 만남 장소
│  ┌──────────────────────────────────┐   │
│  │       Kakao Map 미니맵             │   │
│  │       📍 Hongdae Station Exit 9   │   │
│  └──────────────────────────────────┘   │
│                                          │
│  ──────────────────────────────────────  │
│  Other listings by John D.       See all │  ← Karrot 패턴
│  ┌─────┐ ┌─────┐ ┌─────┐               │
│  │ img │ │ img │ │ img │               │
│  └─────┘ └─────┘ └─────┘               │
│                                          │
├──────────────────────────────────────────┤
│  [ 💬 Send Message to Seller          ]  │  ← 고정 하단 CTA (Karrot)
└──────────────────────────────────────────┘
```

#### 카테고리별 카드 변형

```
── Market (중고거래) ── Karrot 기본형
┌────────────┐
│   📷 img    │  300x300 정사각 WebP
│  ──────────│
│  MacBook   │  상품명
│  ₩800,000  │  가격 (Bold)
│  📍 Gangnam│  지역
│  ⭐ 4.8    │  판매자 평점
│  💚 72 ✅  │  Trust Score + Verified
└────────────┘

── Jobs (채용) ── 로고 + 비자 배지 추가
┌────────────┐
│  🏢 logo   │  회사 로고
│  ──────────│
│  English   │  직무명
│  Teacher   │
│  ₩2.5M/mo  │  급여
│  📍 Gangnam│  지역
│  [E-2] ✅  │  비자 요건 + Biz Verified
└────────────┘

── Housing (주거) ── 면적/방 정보 추가
┌────────────┐
│   📷 img    │  방 사진
│  ──────────│
│  Studio    │  방 유형
│  ₩800K/mo  │  월세 (총 비용)
│  🏦 ₩5M dep│  보증금
│  📍 Mapo   │  지역
│  🚇 3min   │  지하철 도보 거리
└────────────┘

── Services (서비스) ── 평점/리뷰 강조
┌────────────┐
│   📷 img    │  서비스 사진
│  ──────────│
│  Korean    │  서비스명
│  Tutor     │
│  ₩40K/hr   │  시간당 가격
│  ⭐ 4.9(47)│  평점 + 리뷰 수
│  🛡️ Expert │  Seoul Expert 배지
└────────────┘
```

### 7.7 디자인 DNA 통합 요약

```
┌───────────────────────────────────────────────────────────┐
│                    SeoulHub 디자인 DNA                     │
├───────────────────────────────────────────────────────────┤
│                                                           │
│  FROM Airbnb (시각적 완성도 9.5):                          │
│  ├── 카드 캐러셀 + 카테고리 분리 홈 레이아웃               │
│  ├── pill 형태 검색바 (What | Where | Budget)              │
│  ├── 3단계 신뢰 배지 시스템                               │
│  ├── 자동번역 + 원문 토글                                 │
│  └── 가격 투명성 원칙 (총 비용 1차 표시)                   │
│                                                           │
│  FROM Karrot (로컬 마켓 정석 8.0):                         │
│  ├── 매너온도 → Seoul Trust Score                         │
│  ├── 정사각 썸네일 카드 (카테고리별 변형)                   │
│  ├── 사이드바 필터 (위치/카테고리/가격)                    │
│  ├── "SEND CHAT" 고정 하단 CTA                           │
│  └── 판매자 프로필 섹션 + WHERE TO MEET                   │
│                                                           │
│  FROM NomadList (외국인 UX 교과서 7.8):                    │
│  ├── 이모지 기반 카테고리 아이콘                           │
│  ├── 실시간 커뮤니티 인디케이터 ("247명 활동 중")           │
│  ├── 외국인 실용정보 Key-Value 가이드                     │
│  ├── 데이터 기반 리스팅 (스코어+이모지+숫자)               │
│  └── AI 요약 리뷰                                        │
│                                                           │
│  SeoulHub ONLY (고유 차별화):                              │
│  ├── 비자 타입 매칭 (채용 ↔ 비자 요건 자동 필터)          │
│  ├── 서울 25개 구 딥 로컬 가이드                          │
│  ├── 한↔영↔일↔중 실시간 채팅 번역                        │
│  ├── 에스크로 안전결제 (외국인 특화)                       │
│  └── 외국인 정착 온보딩 (ARC 등록, 은행, 폰 가이드)       │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

---

## 8. 수익 모델 상세

### 8.1 수익 구조

```
Phase 1 (MVP):        무료 — 유저 확보 집중
Phase 2 (수익화):      채용공고 유료 + 부스트
Phase 3 (성장):        Pro 구독 + 안전결제 + B2B 스폰서
```

### 8.2 가격표

| 상품 | 가격 | 기간 | 대상 |
|------|------|------|------|
| 일반 게시글 | 무료 | 30일 | 모든 사용자 |
| 채용공고 Basic | ₩30,000 | 30일 | 기업/어학원 |
| 채용공고 Standard | ₩50,000 | 60일 | 기업/어학원 |
| 채용공고 Premium | ₩100,000 | 90일 + 상단 노출 | 기업/어학원 |
| 부스트 7일 | ₩5,000 | 7일 | 모든 사용자 |
| 부스트 14일 | ₩8,000 | 14일 | 모든 사용자 |
| 부스트 30일 | ₩15,000 | 30일 | 모든 사용자 |
| Pro 멤버십 | ₩9,900/월 | 월간 구독 | 개인 |
| 안전결제 수수료 | 거래액 3.3% | 건당 | 중고거래 |
| B2B 스폰서 Bronze | ₩500,000/월 | 월간 | 기업 |
| B2B 스폰서 Silver | ₩1,000,000/월 | 월간 | 기업 |
| B2B 스폰서 Gold | ₩2,000,000/월 | 월간 | 기업 |

### 8.3 12개월 수익 예측

| 월 | MAU | 채용공고 | 부스트 | Pro 구독 | 안전결제 | B2B | 월 매출 |
|----|-----|---------|--------|---------|---------|-----|---------|
| 1-2 | 500 | ₩0 | ₩0 | ₩0 | ₩0 | ₩0 | ₩0 |
| 3 | 1,500 | ₩300K | ₩100K | ₩0 | ₩0 | ₩0 | ₩400K |
| 4 | 3,000 | ₩600K | ₩300K | ₩0 | ₩0 | ₩0 | ₩900K |
| 5 | 5,000 | ₩1M | ₩500K | ₩200K | ₩0 | ₩0 | ₩1.7M |
| 6 | 8,000 | ₩1.5M | ₩800K | ₩500K | ₩300K | ₩500K | ₩3.6M |
| 7 | 12,000 | ₩2M | ₩1M | ₩700K | ₩500K | ₩1M | ₩5.2M |
| 8 | 15,000 | ₩2.5M | ₩1.2M | ₩900K | ₩700K | ₩1.5M | ₩6.8M |
| 9 | 18,000 | ₩2.8M | ₩1.5M | ₩1M | ₩800K | ₩2M | ₩8.1M |
| 10 | 22,000 | ₩3M | ₩1.8M | ₩1.2M | ₩900K | ₩2.5M | ₩9.4M |
| 11 | 25,000 | ₩3M | ₩2M | ₩1.3M | ₩1M | ₩2.5M | ₩9.8M |
| 12 | 30,000 | ₩3M | ₩2M | ₩1.5M | ₩1M | ₩3M | ₩10.5M |
| **연간** | | | | | | | **₩56.4M** |

---

## 9. 서울 구(District) 데이터

게시글 위치 필터에 사용할 서울 25개 구 목록:

```ruby
SEOUL_DISTRICTS = {
  "gangnam" => { ko: "강남구", en: "Gangnam-gu" },
  "gangdong" => { ko: "강동구", en: "Gangdong-gu" },
  "gangbuk" => { ko: "강북구", en: "Gangbuk-gu" },
  "gangseo" => { ko: "강서구", en: "Gangseo-gu" },
  "gwanak" => { ko: "관악구", en: "Gwanak-gu" },
  "gwangjin" => { ko: "광진구", en: "Gwangjin-gu" },
  "guro" => { ko: "구로구", en: "Guro-gu" },
  "geumcheon" => { ko: "금천구", en: "Geumcheon-gu" },
  "nowon" => { ko: "노원구", en: "Nowon-gu" },
  "dobong" => { ko: "도봉구", en: "Dobong-gu" },
  "dongdaemun" => { ko: "동대문구", en: "Dongdaemun-gu" },
  "dongjak" => { ko: "동작구", en: "Dongjak-gu" },
  "mapo" => { ko: "마포구", en: "Mapo-gu" },
  "seodaemun" => { ko: "서대문구", en: "Seodaemun-gu" },
  "seocho" => { ko: "서초구", en: "Seocho-gu" },
  "seongdong" => { ko: "성동구", en: "Seongdong-gu" },
  "seongbuk" => { ko: "성북구", en: "Seongbuk-gu" },
  "songpa" => { ko: "송파구", en: "Songpa-gu" },
  "yangcheon" => { ko: "양천구", en: "Yangcheon-gu" },
  "yeongdeungpo" => { ko: "영등포구", en: "Yeongdeungpo-gu" },
  "yongsan" => { ko: "용산구", en: "Yongsan-gu" },
  "eunpyeong" => { ko: "은평구", en: "Eunpyeong-gu" },
  "jongno" => { ko: "종로구", en: "Jongno-gu" },
  "jung" => { ko: "중구", en: "Jung-gu" },
  "jungnang" => { ko: "중랑구", en: "Jungnang-gu" }
}.freeze
```

---

## 10. API 엔드포인트 설계

### 10.1 RESTful 라우팅 (Rails routes)

```ruby
# config/routes.rb
Rails.application.routes.draw do
  # 인증
  devise_for :users, controllers: {
    omniauth_callbacks: "users/omniauth_callbacks",
    registrations: "users/registrations"
  }

  # 메인
  root "home#index"

  # 게시글 (섹션별)
  resources :listings, only: [:show, :new, :create, :edit, :update, :destroy] do
    resources :messages, only: [:create], module: :listings
    resource :favorite, only: [:create, :destroy], module: :listings
    resource :report, only: [:new, :create], module: :listings
    resource :boost, only: [:new, :create], module: :listings
  end

  # 섹션별 목록
  get "jobs",      to: "listings#index", defaults: { section: "jobs" }
  get "housing",   to: "listings#index", defaults: { section: "housing" }
  get "market",    to: "listings#index", defaults: { section: "market" }
  get "services",  to: "listings#index", defaults: { section: "services" }
  get "community", to: "listings#index", defaults: { section: "community" }

  # 채팅
  resources :conversations, only: [:index, :show] do
    resources :messages, only: [:create]
  end

  # 프로필
  resource :profile, only: [:show, :edit, :update]
  get "profile/listings", to: "profiles#listings"
  get "profile/favorites", to: "profiles#favorites"

  # 결제
  resources :payments, only: [:create, :show]
  post "payments/webhook", to: "payments#webhook"

  # Pro 구독
  resource :subscription, only: [:new, :create, :destroy]

  # 관리자
  namespace :admin do
    root to: "dashboard#index"
    resources :users, only: [:index, :show, :update]
    resources :listings, only: [:index, :show, :update, :destroy]
    resources :reports, only: [:index, :show, :update]
  end
end
```

---

## 11. 개발 일정

### Phase 1 — MVP (8주)

| 주차 | 작업 | 산출물 |
|:----:|------|--------|
| 1 | 프로젝트 초기화, DB 스키마, 인증 | Rails 앱 + Devise + DB 마이그레이션 |
| 2 | 사용자 프로필, 소셜 로그인 | OmniAuth, 프로필 페이지 |
| 3 | Listings CRUD, 카테고리 | 게시글 작성/수정/삭제, 카테고리 시드 |
| 4 | 이미지 업로드, 검색, 필터 | Active Storage, pg_search, 필터 UI |
| 5 | 게시글 목록/상세 UI (카드 그리드) | Tailwind 컴포넌트, 무한스크롤 |
| 6 | 채팅 (ActionCable) | 실시간 1:1 메시지 |
| 7 | 지도 연동, 즐겨찾기, 신고 | Kakao Map, 즐겨찾기, 신고 기능 |
| 8 | 관리자 대시보드, QA, 배포 | Kamal 배포, 도메인 연결 |

### Phase 2 — 수익화 (4주)

| 주차 | 작업 | 산출물 |
|:----:|------|--------|
| 9 | Toss Payments 연동 | 결제 모듈 |
| 10 | 유료 채용공고 + 부스트 | 결제 → 게시 플로우 |
| 11 | 비즈니스 계정, 채용 템플릿 | 비즈니스 전용 기능 |
| 12 | 결제 내역, 영수증, QA | 마이페이지 결제 관리 |

### Phase 3 — 성장 (4주+)

| 주차 | 작업 | 산출물 |
|:----:|------|--------|
| 13 | Pro 멤버십 구독 | 정기결제, Pro 혜택 |
| 14 | 안전결제 에스크로 | 에스크로 플로우 |
| 15 | 자동번역, 알림 | DeepL 연동, 이메일/푸시 |
| 16 | B2B 스폰서, SEO, 최적화 | 광고 영역, 메타태그 |

---

## 12. 성공 지표 (KPI)

### 12.1 핵심 지표

| 지표 | 3개월 목표 | 6개월 목표 | 12개월 목표 |
|------|-----------|-----------|------------|
| MAU (월간 활성 사용자) | 3,000 | 10,000 | 30,000 |
| DAU/MAU (리텐션) | 15% | 20% | 25% |
| 월간 신규 게시글 | 500 | 2,000 | 5,000 |
| 월 매출 | ₩400K | ₩3.6M | ₩10.5M |
| 채팅 전환율 | 10% | 15% | 20% |

### 12.2 추적 이벤트
- 회원가입 완료
- 게시글 작성 완료
- 게시글 조회
- 즐겨찾기 추가
- 채팅 시작
- 결제 완료 (채용공고, 부스트, 구독)
- 검색 실행
- 지도 뷰 사용

---

## 13. 리스크 & 대응

| 리스크 | 영향 | 대응 |
|--------|------|------|
| 초기 콘텐츠 부족 (빈 플랫폼) | 높음 | 수동 시딩: Craigslist/Facebook 게시글 직접 등록, 어학원 파트너십 |
| 사기/스팸 게시글 | 높음 | AI 자동 탐지 + 신고 시스템 + 수동 모더레이션 |
| 경쟁사 진입 | 중간 | 외국인 특화 + 커뮤니티 락인 효과 선점 |
| 결제 사업자 등록 | 중간 | 통신판매업 신고, PG사 심사 사전 준비 |
| 개인정보 규제 | 중간 | PIPA(개인정보보호법) 준수, 약관/개인정보처리방침 법률 검토 |

---

## 부록 A: Gem 의존성

```ruby
# Gemfile 핵심 목록
gem "rails", "~> 8.0"
gem "pg", "~> 1.5"
gem "redis", "~> 5.0"
gem "solid_queue"
gem "kamal"
gem "propshaft"
gem "turbo-rails"
gem "stimulus-rails"
gem "tailwindcss-rails"
gem "devise"
gem "omniauth-google-oauth2"
gem "omniauth-kakao"
gem "view_component"
gem "pg_search"
gem "image_processing"
gem "aws-sdk-s3"
gem "rack-attack"
gem "pagy"
gem "friendly_id"
gem "geocoder"
gem "money-rails"
gem "inline_svg"
gem "meta-tags"
gem "sitemap_generator"
gem "sentry-ruby"
gem "sentry-rails"
```

---

*이 PRD는 SeoulHub 프로젝트의 기준 문서이며, 모든 개발은 이 문서에 정의된 요구사항을 따른다.*
