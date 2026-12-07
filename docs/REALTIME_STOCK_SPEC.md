# 모비스 파츠카트 — 유저 ↔ 사업장 양방향 실시간 재고문의 시스템 설계서 (v1.0)

> **문서 목적**: `모비스 파츠카트` 유저가 품번·차대번호(VIN)로 인근 모비스 부품 대리점에 실시간 재고를 문의하고, 입점 사업장이 점주용 웹/앱에서 **재고 보유 여부 · 소비자가 · 픽업 가능 시간**을 즉시 회신하는 양방향 시스템의 아키텍처, 데이터베이스 스키마, 보안 규칙, 화면 흐름을 정의합니다.
> **UI 기준**: 모든 화면은 본 앱의 **Light Precision Cockpit** 디자인 시스템(`DESIGN_SYSTEM.md`)을 따릅니다.

---

## 1. 전체 시스템 아키텍처 (End-to-End)

```text
┌──────────────────────────────┐          ┌──────────────────────────────────────────┐          ┌──────────────────────────────┐
│   유저 앱 (모비스 파츠카트)    │          │        실시간 백엔드 (Firebase / Supabase)    │          │   사업장 점주용 웹/앱 (Partner) │
│   Android WebView + Native   │          │                                          │          │    PWA / 모바일·PC 웹 대시보드   │
├──────────────────────────────┤          ├──────────────────────────────────────────┤          ├──────────────────────────────┤
│ 1. [대리점 제시] 품번·VIN 연동 │──문의생성─▶│ • Auth (유저 익명/구글 · 점주 사업자 인증)   │──실시간──▶│ 1. 신규 문의 실시간 대기열      │
│ 2. 위치/반경 선택 후 문의 발송 │          │ • DB (partner_shops / stock_inquiries    │  알림/구독 │ 2. 품번 원클릭 복사 → 전산 확인 │
│ 3. 사업장별 회신 실시간 수신   │◀──실시간──│       inquiry_replies / reservations)    │◀──회신등록─│ 3. 재고상태·소비자가·픽업시간   │
│ 4. 가격·픽업시간 비교 및 방문  │  푸시/구독 │ • Push Engine (FCM / Web Push)           │          │    원터치 회신 및 픽업 완료 처리│
└──────────────────────────────┘          └──────────────────────────────────────────┘          └──────────────────────────────┘
```

### 핵심 동작 흐름 (6-Step Lifecycle)
1. **문의 발송 (유저)**: 유저가 `[대리점 제시]` 탭에 담긴 품번 리스트와 현재 차량의 VIN(또는 차종·연식)을 선택하고, 현재 위치 기준 반경(5km / 10km / 20km) 내 입점 사업장에 재고문의를 요청합니다.
2. **인근 사업장 매칭 (백엔드)**: 백엔드 함수(Cloud Function / Edge Function)가 요청 좌표 기준 반경 내 영업 중인 입점 사업장(`partner_shops`)을 조회하고 `inquiry_targets`를 생성합니다.
3. **점주 실시간 알림 (푸시 + 웹소켓)**: 매칭된 사업장의 점주용 PC 웹/모바일 앱에 즉시 알림음·푸시 알림이 도착합니다.
4. **전산 확인 및 원터치 회신 (점주)**: 점주는 문의 카드에서 품번을 원클릭 복사해 모비스 부품 전산에서 재고를 확인한 뒤, **재고 보유 여부 · 품번별 소비자가 · 픽업 가능 시간**을 입력해 회신합니다.
5. **실시간 회신 수신 (유저)**: 회신이 등록되는 즉시 유저 휴대폰에 FCM 푸시 알림이 도착하며, 유저 앱의 회신함에 사업장별 비교 카드가 실시간으로 표시됩니다.
6. **방문·픽업 확정 및 자동 만료**: 유저가 원하는 사업장을 선택해 전화 연결 또는 픽업 예약을 완료하며, 24시간이 지난 미완료 문의는 자동 만료(`EXPIRED`) 처리되어 VIN 등 민감 정보를 정리합니다.

---

## 2. 백엔드 기술 선택 비교 (Firebase vs Supabase)

| 항목 | Firebase (Firestore + Functions + FCM) | Supabase (PostgreSQL + Realtime + Edge Functions) |
|---|---|---|
| **실시간 동기화** | Firestore `onSnapshot` 실시간 리스너 (안정적) | PostgreSQL WAL 기반 Supabase Realtime |
| **안드로이드 푸시** | **FCM 네이티브 통합** (추가 설정 최소) | 별도 FCM 연동 필요 (Edge Function → FCM API) |
| **반경 위치 검색** | GeoHash 기반 범위 쿼리 (약간의 추가 계산 필요) | **PostGIS 네이티브 지원** (`ST_DWithin`으로 정확한 km 검색) |
| **복합 통계·정산** | NoSQL 구조라 복잡한 집계 쿼리에 제약 | SQL 기반 통계·대시보드·정산 쿼리에 매우 유리 |
| **초기 무료 티어** | Spark 플랜 (단, Cloud Functions 외부 호출은 Blaze 종량제 필요) | Free 플랜 (500MB DB, 50,000 MAU, Edge Functions 포함) |
| **1인 개발 추천도** | 안드로이드 앱 중심 + 빠른 MVP 푸시 연동에 최적 | 사업장 반경 검색·관리자 통계·장기 확장성에 최적 |

> **추천 아키텍처**:
> - **빠른 MVP 출시 우선**: **Firebase (Firestore + FCM)** — 안드로이드 푸시와 실시간 채팅/회신 구현 속도가 가장 빠릅니다.
> - **정확한 반경 검색·사업장 정산 확장 우선**: **Supabase (PostgreSQL + PostGIS + Realtime) + FCM 푸시** 조합을 권장합니다.
> - 앱 클라이언트 내부에는 `StockInquiryAdapter` 인터페이스 계층을 두어, 추후 Firebase ↔ Supabase 전환 시 UI 코드를 수정하지 않도록 분리 설계합니다.

---

## 3. 데이터베이스 스키마 설계

### 3.1 `partner_shops` (입점 모비스 사업장)
| 컬럼명 | 타입 | 설명 / 제약조건 |
|---|---|---|
| `shop_id` | UUID / String (PK) | 사업장 고유 ID |
| `owner_uid` | String (FK) | 점주 인증 계정 UID |
| `shop_name` | String (NOT NULL) | 대리점명 (예: `현대모비스 대전용운대리점`) |
| `biz_reg_no` | String (UNIQUE) | 사업자등록번호 (관리자 입점 승인용) |
| `approval_status` | Enum | `PENDING` / `APPROVED` / `SUSPENDED` |
| `phone` | String | 대리점 대표 전화번호 |
| `address` | String | 도로명 주소 |
| `lat` / `lng` | Double / Geography | 사업장 위도·경도 (반경 매칭 인덱스) |
| `business_hours` | JSONB | 요일별 영업시간 (예: 평일 08:30~18:00, 토 08:30~13:00) |
| `is_accepting_inquiries` | Boolean | 현재 실시간 문의 수신 ON/OFF |
| `fcm_tokens` | String[] | 점주 PC 웹/모바일 푸시 토큰 목록 |
| `avg_reply_minutes` | Integer | 평균 응답 소요 시간(분) — 유저 카드 신뢰 지표 |

### 3.2 `stock_inquiries` (유저 재고문의 요청)
| 컬럼명 | 타입 | 설명 / 제약조건 |
|---|---|---|
| `inquiry_id` | UUID / String (PK) | 문의 고유 ID |
| `user_uid` | String (INDEX) | 요청 유저 UID (익명 인증 또는 구글 로그인) |
| `car_name` | String | 차량명 (예: `현대 아반떼 HD (2008년형)`) |
| `vin` | String (17자) | 차대번호 (만료 7일 후 자동 마스킹/파기) |
| `items` | JSONB (Array) | `[{ partNo, name, qty, preferImproved }]` (최대 15개) |
| `user_lat` / `user_lng` | Double | 문의 시점 유저 기준 위치 |
| `search_radius_km` | Integer | 검색 반경 (`5` / `10` / `20`) |
| `desired_pickup` | String | 희망 픽업 시간대 (예: `오늘 오후`, `내일 오전`, `무관`) |
| `user_memo` | String (200자) | 유저 요청 메모 (예: `개선품 있으면 개선품으로 부탁드립니다`) |
| `status` | Enum | `OPEN` / `REPLIED` / `RESERVED` / `CLOSED` / `EXPIRED` |
| `reply_count` | Integer | 회신 완료한 사업장 수 |
| `created_at` | Timestamp | 생성 시각 |
| `expires_at` | Timestamp | 자동 만료 시각 (`created_at + 24h`) |

### 3.3 `inquiry_replies` (사업장 회신 내역)
| 컬럼명 | 타입 | 설명 / 제약조건 |
|---|---|---|
| `reply_id` | UUID / String (PK) | 회신 고유 ID |
| `inquiry_id` | String (FK, INDEX) | 대상 문의 ID |
| `shop_id` | String (FK, INDEX) | 회신 사업장 ID |
| `stock_status` | Enum | `IN_STOCK`(전체 보유) / `PARTIAL`(일부 보유) / `ORDER_REQUIRED`(발주 필요) / `OUT_OF_STOCK`(품절) |
| `item_quotes` | JSONB (Array) | `[{ partNo, replacedPartNo, available, unitPrice, qty, etaText }]` |
| `total_price` | Integer | 소비자가 총합 (VAT 포함, 원) |
| `pickup_available_at` | String | 픽업 가능 시간 (예: `즉시 픽업 가능`, `오늘 16:00 이후`, `내일 10:00`) |
| `shop_memo` | String (200자) | 점주 안내 메모 (예: `구형 품번 단종되어 개선품으로 안내드립니다`) |
| `replied_at` | Timestamp | 회신 시각 |

### 3.4 `pickup_reservations` (픽업 방문 확정 — 선택 단계)
| 컬럼명 | 타입 | 설명 / 제약조건 |
|---|---|---|
| `reservation_id` | UUID / String (PK) | 예약 고유 ID |
| `inquiry_id` | String (FK) | 문의 ID |
| `reply_id` | String (FK) | 선택된 회신 ID |
| `shop_id` | String (FK) | 방문할 사업장 ID |
| `user_uid` | String | 방문 유저 UID |
| `visit_eta` | String | 방문 예정 시간 |
| `status` | Enum | `CONFIRMED` / `COMPLETED` / `CANCELLED` |

---

## 4. 보안 규칙 · 개인정보 보호 · 악용 방지

1. **역할 기반 접근 제어 (RLS / Security Rules)**:
   - **유저(`user_uid`)**: 본인이 생성한 `stock_inquiries`와 해당 문의에 달린 `inquiry_replies`만 읽기 가능. 타 유저의 VIN·문의 내역 접근 전면 차단.
   - **입점 사업장(`owner_uid`)**: `approval_status == 'APPROVED'`인 사업장만 반경 내 `OPEN` 상태 문의를 조회하고 본인 `shop_id`로 회신 작성 가능. 타 사업장의 견적/회신 열람 불가(가격 담합 방지).
2. **차대번호(VIN) 최소 보관 원칙**:
   - 문의가 `CLOSED` 또는 `EXPIRED` 상태로 전환된 지 7일이 지나면 서버 스케줄러가 `vin` 앞 11자리만 남기고 뒤 6자리 일련번호를 자동 마스킹(`KMHD241CB8U******`)합니다.
3. **스팸 문의 방지 (Rate Limiting)**:
   - 동일 유저 기준 **1시간 최대 3건 / 1일 최대 10건**으로 제한하며, 품번이 1개 이상 담긴 경우에만 문의 발송을 허용합니다.

---

## 5. 화면 흐름 설계 (Light Precision Cockpit UI 기준)

### 5.1 유저 앱 (`모비스 파츠카트`) 화면 흐름
```text
[대리점 제시 탭]
   │  (품번 리스트 + VIN 이미 준비됨)
   ▼  [📡 인근 사업장 실시간 재고문의] 버튼 탭
[문의 발송 바텀시트]
   │  • 자동 연동: 차량명 · VIN · 품번 N개
   │  • 선택 입력: 반경(5km / 10km / 20km) · 희망 픽업 시간 · 요청 메모
   ▼  [문의 보내기]
[실시간 재고문의 현황 화면 (#fpScreenStockInquiry)]
   │  • 상단: Light Precision Cockpit 요약 카드 (요청 품목 수 · 대기/회신 상태 링)
   │  • 하단: 사업장별 회신 비교 카드 리스트 (실시간 추가)
   │    ┌─────────────────────────────────────────────────┐
   │    │ 🏢 모비스 대전용운대리점 · 2.4km    [전체 보유]   │
   │    │ 소비자가 총 28,500원 · 즉시 픽업 가능              │
   │    │ 품번별 상세: 오일필터(보유) / 에어필터(보유)       │
   │    │ [📞 전화하기]              [✓ 픽업 방문 예약]     │
   │    └─────────────────────────────────────────────────┘
   ▼  [✓ 픽업 방문 예약] 완료 시
[구매기록 & 정비 탭 연동]
      • 픽업 완료 후 버튼 한 번으로 [구매기록] 및 [정비 타임라인]에 자동 반영
```

### 5.2 사업장 점주용 웹/앱 (`Mobis Partner Portal`) 화면 흐름
```text
[점주 로그인 (사업자 승인 계정)]
   ▼
[실시간 문의 대시보드 (PC 웹 2단 레이아웃 / 모바일 카드형)]
   ├─ 상단 KPI 바: 오늘 신규 문의 N건 · 평균 응답시간 N분 · 픽업 예정 N건 · [수신 ON/OFF]
   ├─ 좌측 [신규 대기열]: 거리·차량명·품목 수·경과시간 표시 (새 문의 도착 시 알림음)
   └─ 우측 [문의 상세 & 원터치 회신 패널]:
       • 차량명 + VIN [복사] + 품번 리스트 [전체 복사] (모비스 전산 조회 편의 극대화)
       • 품번별 상태 토글: [보유] [발주필요] [품절] + 소비자가(원) 입력 + 개선품 대체 품번 입력
       • 픽업 가능 시간 퀵칩: [즉시 가능] [오늘 오후] [내일 오전] [발주 후 2~3일]
       • 점주 메모 입력 → [📤 고객에게 회신 보내기]
```

---

## 6. 단계별 구현 로드맵

| 단계 | 목표 | 주요 산출물 |
|---|---|---|
| **Phase 1 (UI·어댑터 프로토타입)** | 유저 앱 재고문의 화면 + 점주용 응답 웹 대시보드 구현 (로컬 시뮬레이터 어댑터로 양방향 송수신 즉시 체험) | 유저 앱 `v2.2.0` + 점주용 웹 `MobisPartnerPortal.html` |
| **Phase 2 (실시간 백엔드 연동)** | Firebase 또는 Supabase 프로젝트 연결, 실제 DB 스키마·보안 규칙 배포, FCM 실시간 푸시 연동 | `firestore.rules` 또는 `supabase_schema.sql` + FCM Cloud/Edge Function |
| **Phase 3 (시범 운영·입점 오픈)** | 시범 모비스 대리점 2~5곳 온보딩, 사업자 승인 관리자 화면, 문의 스팸 방지 및 VIN 자동 마스킹 적용 | 정식 입점 파트너 운영 환경 |
