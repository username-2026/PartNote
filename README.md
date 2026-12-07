# 🚗 모비스 파츠카트 (Mobis PartsCart) — 개발 제작기 & 포트폴리오

![Platform](https://img.shields.io/badge/Platform-Android%20(Kotlin%20%2B%20WebView)-3DDC84?style=flat-square&logo=android&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Hybrid%20Modular%20Web%20%2B%20Native-2563EB?style=flat-square)
![Design](https://img.shields.io/badge/Design%20System-Light%20Precision%20Cockpit-0F172A?style=flat-square)
![Version](https://img.shields.io/badge/Release-v2.1.0%20(Production%20Clean%20Start)-0D9488?style=flat-square)

> **현대·기아·제네시스 자가정비 오너를 위한 순정 부품 품번 관리 · 대리점 제시 · 소모품 정비 주기 · 유지비 자동 합산 앱**  
> 본 저장소는 실제 앱 바이너리 배포가 아닌, **기획 → 프로토타이핑 → 보안 강화 → 성능 최적화 → 디자인 시스템 정립 → 정식 출시판 구조화 → 확장 아키텍처 설계**까지의 전체 개발 과정과 트러블슈팅을 정리한 포트폴리오입니다.

---

## 1. 프로젝트 기획 배경 (Problem & Solution)

현대·기아·제네시스 오너가 자가정비나 공임나라 정비를 위해 현대모비스 대리점을 방문할 때 겪는 불편함을 해결하고자 시작했습니다.

| 기존 불편함 (Pain Point) | 모비스 파츠카트 해결 방식 (Solution) |
|---|---|
| 차대번호(VIN)와 10자리 순정 품번을 매번 메모장·WPC에서 찾아 대리점에 구두로 전달해야 함 | **VIN 실시간 해독 + 클립보드 품번 자동 인식 + 대리점 카운터 제시용 올인원 패스** 구현 |
| 대리점에서 부품을 수령할 때 품번·수량 누락을 육안으로 일일이 대조해야 함 | 외부 SDK 없이 동작하는 **100% 오프라인 Pure-JS 1D 바코드(Code 128/39) 검수 엔진** 자체 구현 |
| 내 차량 연료 타입과 무관한 소모품까지 섞여 있고, 주행거리·기간 중 무엇이 먼저 도래하는지 알기 어려움 | **연료별(가솔린·디젤·HEV·EV) 자동 필터링 + 주행거리/기간 선도래 듀얼 계산 + WorkManager 로컬 푸시 알림** |
| 정비비·세차비·부품 구매비용이 흩어져 있어 실제 차량 유지비 파악이 어려움 | **정비·세차 타임라인 + 구매기록 연동 자동 지출 합산 대시보드** 구축 |

---

## 2. 스크린샷 미리보기

> 아래 경로(`assets/screenshots/`)에 실제 앱 캡처 이미지를 넣으면 포트폴리오 화면이 완성됩니다.

| 홈 · VIN 해독기 | 정비 탭 · 아코디언 | 정비 상세 · 텔레메트리 | 대리점 제시 · 바코드 검수 |
| :---: | :---: | :---: | :---: |
| ![홈 화면](assets/screenshots/01_home.png) | ![정비 목록](assets/screenshots/02_maint_list.png) | ![정비 상세](assets/screenshots/03_maint_detail.png) | ![대리점 제시](assets/screenshots/04_counter.png) |

---

## 3. 시스템 아키텍처 & 기술 스택

```text
┌───────────────────────────────────────────────────────────────────────┐
│                    Android Native Shell (Kotlin)                      │
│  • MainActivity: FrameLayout + WindowInsetsCompat (Edge-to-Edge 대응) │
│  • WebViewAssetLoader: 가상 HTTPS 호스트 (appassets.androidplatform.net)│
│  • AndroidBridge: 클립보드, 공유, 메일앱, 2회 뒤로가기 종료, 알림 연동   │
│  • WorkManager: 주간 주행거리 고정 알림 / 소모품 임박 점검 / 10초 테스트 │
└─────────────────────────────────┬─────────────────────────────────────┘
                                  │ JavascriptInterface Bridge
┌─────────────────────────────────▼─────────────────────────────────────┐
│               Modular Web App (Vanilla HTML5 / CSS3 / JS)             │
│  • index.html + css/styles.css (Light Precision Cockpit 디자인 토큰)   │
│  • 9개 기능별 JS 모듈 (core_store, nav_and_vin, tab_home_maint,        │
│    tab_sets, tab_counter, offline_barcode_engine, scanner,            │
│    tab_wpc_and_drawer, app_init)                                      │
│  • 120Hz GPU 가속 ViewPager 스와이프 & 24×24 커스텀 듀오톤 SVG 아이콘  │
└───────────────────────────────────────────────────────────────────────┘
```

- **Android Native**: Kotlin 1.9.24, Gradle 8.7, AGP 8.5.2, `compileSdk 35`, `minSdk 26`, `targetSdk 35`
- **AndroidX**: `webkit (WebViewAssetLoader)`, `work-runtime-ktx (WorkManager)`, `core-ktx`, `activity-ktx`
- **Web Frontend**: Vanilla JavaScript (ES6+), CSS Custom Properties, Pure-JS 1D Barcode Decoder, Inline SVG
- **Security**: R8 Obfuscation (`isMinifyEnabled = true`), `allowFileAccess = false`, `allowBackup = false`, `usesCleartextTraffic = false`, XSS Escaping & JSON Schema Validation

---

## 4. 핵심 엔지니어링 하이라이트 (트러블슈팅)

개발 과정에서 직접 부딪히고 해결한 주요 기술 과제들입니다. 자세한 분석은 [`docs/TROUBLESHOOTING.md`](./docs/TROUBLESHOOTING.md)에 정리되어 있습니다.

1. **Android 15/16 Edge-to-Edge 상단 알림바 겹침 해결**: Chromium WebView가 자체 `setPadding()`을 무시하는 특성을 파악하고, 상위 `FrameLayout` 래퍼에 `WindowInsetsCompat` 패딩을 적용해 완전 해결.
2. **120Hz 모바일 렌더링 최적화**: 프레임 드랍의 주원인이던 `backdrop-filter: blur()` 및 무한 셰이머 애니메이션을 제거하고, `LAYER_TYPE_HARDWARE` + 실시간 손가락 추적 `translate3d` ViewPager 구현.
3. **하이브리드 WebView 보안 하드닝**: `file://` 대신 `WebViewAssetLoader` 가상 HTTPS 호스트로 전환하고, R8 난독화·XSS 방어·JSON 백업 스키마 검증 적용.
4. **외부 라이브러리 없는 100% 오프라인 1D 바코드 검수 엔진**: 모비스 부품 홀로그램 라벨의 Code 128 / Code 39 바코드를 순수 JS로 디코딩해 오프라인 대리점에서도 즉시 수량 검수 가능.
5. **자체 디자인 시스템(`Light Precision Cockpit`) 정립**: 타 앱 레퍼런스 의존에서 벗어나 앱 고유의 컬러 토큰·원형 소모율 링·24×24 커스텀 자동차 부품 SVG 아이콘 체계 구축.
6. **정식 출시판(Clean Start)과 개발 데모 데이터 분리**: 릴리스 번들에서 샘플 데이터를 완전 제거하고 `dev_tools/demo_seed.js`로 격리, 차량 0대 온보딩 상태 및 전 차종·세대별 이미지 1:1 동기화 구현.

---

## 5. 상세 포트폴리오 문서 목록 (`docs/`)

| 문서 | 설명 |
|---|---|
| [`docs/DEVELOPMENT_LOG.md`](./docs/DEVELOPMENT_LOG.md) | `v1.6.5` → `v2.1.0`까지 단계별 제작 과정과 버전별 진화 타임라인 |
| [`docs/TROUBLESHOOTING.md`](./docs/TROUBLESHOOTING.md) | 개발 중 발생한 7가지 핵심 기술 문제 해결 및 의사결정(ADR) 기록 |
| [`docs/DESIGN_SYSTEM.md`](./docs/DESIGN_SYSTEM.md) | `Light Precision Cockpit v1.1` 컬러 토큰·타이포그래피·SVG 아이콘 가이드 |
| [`docs/REALTIME_STOCK_SPEC.md`](./docs/REALTIME_STOCK_SPEC.md) | 차기 확장 설계: 유저 ↔ 모비스 사업장 양방향 실시간 재고문의 아키텍처·DB·보안 설계서 |
| [`docs/PROJECT_INDEX.md`](./docs/PROJECT_INDEX.md) | 9개 모듈화 스크립트 및 Android 프로젝트 구조 인덱스 |

---

## 6. 고지 사항

본 프로젝트는 **현대자동차, 기아, 현대모비스(WPC)의 공식 앱이 아니며**, 개인 포트폴리오 및 자가정비 편의성 연구를 위해 독립적으로 기획·설계한 유틸리티 프로젝트입니다.
