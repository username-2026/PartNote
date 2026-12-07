# 모비스 파츠카트 (Mobis PartsCart) v2.2.19 프로젝트 코드 인덱스

> **15개 경량 모듈 통합 및 레거시 정리 완료 (`v2.2.19`, Build 2219)**:
> `assets/index.html`이 아래 15개 JS 모듈을 직접 로드하도록 연결하고, 구형 중복 파일·미사용 스텁 함수를 모두 제거했습니다.

## 1. Android 네이티브 계층
| 파일 경로 | 역할 |
|---|---|
| `app/src/main/java/com/cosmo/mobispartscart/MainActivity.kt` | `WebViewAssetLoader` HTTPS 가상 호스트, `SplashScreen`, `WindowInsetsCompat` 상태바 여백, 120Hz 하드웨어 가속, 2회 뒤로가기 종료, JSON 내보내기/가져오기 및 알림 Bridge |
| `app/src/main/java/com/cosmo/mobispartscart/NotificationWorkers.kt` | `WorkManager` 기반 주간 주행거리 알림(매주 1회 고정), 소모품 임박 일일 점검 알림, 10초 테스트 알림 워커 |
| `app/src/main/AndroidManifest.xml` | `CAMERA`, `VIBRATE`, `POST_NOTIFICATIONS` 권한, `allowBackup=false`, `usesCleartextTraffic=false` |
| `app/build.gradle.kts` | `compileSdk=35`, `minSdk=26`, `versionCode=2219`, `versionName="2.2.19"`, R8 난독화 및 WorkManager 의존성 |
| `app/proguard-rules.pro` | `@JavascriptInterface` 및 WorkManager Worker 클래스 보존 규칙 |

## 2. 웹 앱 프론트엔드 계층 (15개 경량 JS 모듈)
| 파일 경로 | 라인 수 | 담당 기능 |
|---|---|---|
| `app/src/main/assets/index.html` | - | 5개 탭 ViewPager 쉘, 풀스크린 오버레이 창, 모달 마크업 (15개 모듈 로드) |
| `app/src/main/assets/css/styles.css` | - | Light Precision Cockpit 디자인 토큰(`--mpc-*`) 및 120Hz 레이아웃 스타일 |
| `app/src/main/assets/js/core_store.js` | 390줄 | [1/15] 공통 SVG · 전 차종 카탈로그 · 전역 상태 |
| `app/src/main/assets/js/vin_and_vehicles.js` | 745줄 | [2/15] VIN 실시간 해독기 · 세대별 차량 이미지 · 4단계 차량 등록 |
| `app/src/main/assets/js/catalog_and_clipboard.js` | 336줄 | [3/15] 상단 차량 배너 · 부품 상세 · 클립보드 품번 추출 |
| `app/src/main/assets/js/oss_licenses_and_storage.js` | 310줄 | [4/15] 오픈소스 라이선스 · 로컬 스토리지 영속성 계층 |
| `app/src/main/assets/js/nav_pager_and_back.js` | 314줄 | [5/15] 120Hz ViewPager 스와이프 · 전체화면 라우터 · 2회 뒤로가기 종료 |
| `app/src/main/assets/js/maint_icons_and_catalog.js` | 658줄 | [6/15] 커스텀 듀오톤 자동차 SVG 아이콘 · 25종/6종 정비 카탈로그 |
| `app/src/main/assets/js/maint_engine_and_expense.js` | 147줄 | [7/15] 정비 주기 계산 엔진 · 유지비 자동 합산 · 안드로이드 알림 연동 |
| `app/src/main/assets/js/maint_tab_accordion.js` | 461줄 | [8/15] 홈 알림 카드 · 정비 탭 연료 필터 · 그룹 아코디언 렌더링 |
| `app/src/main/assets/js/maint_detail_cockpit.js` | 419줄 | [9/15] Light Precision Cockpit 상세 화면 · 타임라인 · 기록 추가 모달 |
| `app/src/main/assets/js/tab_sets.js` | 744줄 | [10/15] 내 정비 세트 탭 (세트 목록 · 리스트 보기 · 삭제 경고 · 클립보드 연동) |
| `app/src/main/assets/js/tab_counter.js` | 592줄 | [11/15] 대리점 제시·장바구니 통합 탭 (수량 · 단가 · 공유 · 브리핑) |
| `app/src/main/assets/js/offline_barcode_engine.js` | 116줄 | [12/15] 100% 오프라인 Pure-JS 1D 바코드 엔진 (Code 128/39) |
| `app/src/main/assets/js/scanner.js` | 103줄 | [13/15] 부품 포장지 바코드 스캔 검수 UI |
| `app/src/main/assets/js/tab_wpc_and_drawer.js` | 750줄 | [14/15] WPC 허브 · 구매기록 달력 · 백업 · 설정 · 약관 · 문의 |
| `app/src/main/assets/js/app_init.js` | 67줄 | [15/15] 앱 부트스트랩 및 전체 화면 동기화 |

## 3. 문서 및 개발 전용 도구 (APK 미포함)
| 파일 경로 | 설명 |
|---|---|
| `DESIGN_SYSTEM.md` | 모비스 파츠카트 Light Precision Cockpit 디자인 시스템 정의서 |
| `REALTIME_STOCK_SPEC.md` | 유저 ↔ 사업장 양방향 실시간 재고문의 시스템 설계서 |
| `dev_tools/demo_seed.js` | 개발/테스트 전용 분리 데모 데이터 (정식 APK 미포함) |
