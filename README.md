# 📱 토스 앱인토스 (Toss Apps in Toss) 프로젝트

> **프로젝트**: 토스 앱인토스 플랫폼 기반 AI 앱 & 미니 게임 개발  
> **비전**: AI 앱 100개 + 캐주얼 게임 120개 포트폴리오 구축 및 단계별 수익화  
> **핵심 전략**: 제로(Zero) 비용 아키텍처, 효율적 MVP 개발, 다층 수익화 모델 (AdMob + GA4 + IAP)

---

## 📖 소개

이 저장소는 **토스 앱인토스(Apps in Toss) 플랫폼** 환경에 최적화된 AI 기반 애플리케이션 및 캐주얼 게임의 **기획, 아키텍처 설계, 시장 분석 및 개발 전략**을 통합 관리하는 문서 허브입니다.

총 **280개 이상의 정교한 마크다운 문서**로 구성되어 있으며, 각 카테고리별 전략과 구체적인 10개 섹션 분량의 상세 기획서들을 포함하고 있습니다.

---

## 📂 디렉토리 구조 및 핵심 문서 인덱스

저장소는 효율적인 탐색을 위해 모듈화되어 있으며, 각 디렉토리의 루트에는 세부 네비게이션을 돕는 `INDEX.md`가 포함되어 있습니다.

```
toss-apps-in-toss/
├── memories/          📌 토스 플랫폼 핵심 지식 및 마스터 플랜
├── development/       🛠️ 플랫폼 공통 기술 스택 및 개발 가이드
├── plans/             📱 AI 앱 100개 기획 및 비즈니스 전략
├── gameplans/         🎮 미니 게임 100개 기획 및 장르별 전략
├── maingameplans/     🏆 메인 게임 10개 기획 (방치형 시뮬레이션)
├── gachagames/        🎰 GACHA 수집형 RPG 게임 10개 기획 및 천장 전략
├── simplegachagames/  🎲 Simple GACHA 초간소화 수집 게임 10개 기획
├── reports/           📊 기술 분석, 시장 조사, 벤치마크 보고서
└── docs/              📋 전체 요구사항 진행 상황 및 작업 이력
```

---

### 1️⃣ [memories/](memories/INDEX.md) - 핵심 메모리
토스 플랫폼의 특수성과 물리적/정책적 제한 사항을 이해하기 위한 **최우선 참조 디렉토리**입니다.
* **[TOSS_APPS_IN_TOSS_REFERENCE.md](memories/TOSS_APPS_IN_TOSS_REFERENCE.md) (⭐⭐⭐ 필수)**: 토스 플랫폼 개발 제약(Android 7.0+, iOS 16.0+), API Tier(Tier 1/Tier 2), mTLS 인증서 요구사항 및 4단계 검수 프로세스 가이드.
* **[PROJECT_MASTER_PLAN.md](memories/PROJECT_MASTER_PLAN.md)**: 24개월 전체 로드맵 및 통합 비즈니스 목표.

### 2️⃣ [development/](development/INDEX.md) - 기술 가이드
플랫폼 내 앱 및 게임 구현을 위한 아키텍처 설계와 최적화 규칙입니다.
* **[TECH_STACK.md](development/TECH_STACK.md)**: React Native(네이티브) 및 Next.js PWA(웹) 등 기술 스택 선택 표준 가이드.
* **[REACT_NATIVE_STACK.md](development/REACT_NATIVE_STACK.md)**: React Native 최적화 및 크로스 플랫폼 개발 핵심 팁.
* **[PWA_GUIDE.md](development/PWA_GUIDE.md)**: Next.js 기반 모바일 웹 PWA 구축 가이드.
* **[AI_REFERENCE.md](development/AI_REFERENCE.md)**: Google Gemini API 및 기타 무료 LLM API 통합 레퍼런스.
* **[CACHEING-STRATEGY.md](development/CACHEING-STRATEGY.md)**: 모바일 환경 성능 극대화를 위한 캐싱 아키텍처.
* **[APP_DEVELOPMENT_TIPS.md](development/APP_DEVELOPMENT_TIPS.md)**: 2025/2026 모바일 최신 개발 동향 및 리소스 활용 가이드.

### 3️⃣ [plans/](plans/INDEX.md) - AI 앱 기획 (100선)
수익성 중심의 AI 기반 유틸리티 및 엔터테인먼트 앱 100개 기획서 및 비용 절감 아키텍처 전략입니다.
* **[AI_APP_100_IDEAS.md](plans/AI_APP_100_IDEAS.md)**: 8개 카테고리(생산성, 교육, 건강 등)에 걸친 100가지 혁신 앱 아이디어 리스트.
* **[AI_APP_PROGRESSIVE_ARCHITECTURE_STRATEGY.md](plans/AI_APP_PROGRESSIVE_ARCHITECTURE_STRATEGY.md)**: 점진적인 AI 기능 고도화 로드맵.
* **[ZERO_COST_ARCHITECTURE.md](plans/ZERO_COST_ARCHITECTURE.md)**: 트래픽 급증 시에도 API 비용 부담을 제로로 유지하는 설계 패턴.
* **[plans/free/](plans/free/INDEX.md) (무료 AI 아키텍처)**: OpenRouter, LiteLLM 비교 및 Qwen/DeepSeek/Groq 등 무료 추론 API 활용 연구 ([QWEN_RESEARCH.md](plans/free/QWEN_RESEARCH.md)).
* **[plans/top3-recommended/](plans/top3-recommended/README.md) (최우선 추천 앱)**:
  1. 🥇 **AI 이력서 작성기** ([01_RANK1_AI_이력서_작성기.md](plans/top3-recommended/01_RANK1_AI_이력서_작성기.md))
  2. 🥈 **AI 영어 회화 튜터** ([02_RANK2_AI_영어회화_튜터.md](plans/top3-recommended/02_RANK2_AI_영어회화_튜터.md))
  3. 🥉 **AI 회의록 정리기** ([03_RANK3_AI_회의록_정리기.md](plans/top3-recommended/03_RANK3_AI_회의록_정리기.md))

### 4️⃣ [gameplans/](gameplans/INDEX.md) - 미니 게임 기획 (100선)
토스 사용자의 체류 시간 및 리텐션을 극대화할 수 있는 하이퍼 캐주얼 미니 게임 100종의 메커니즘과 수익화 기획입니다.
* **[MINI_GAMES_100_IDEAS.md](gameplans/MINI_GAMES_100_IDEAS.md)**: 퍼즐, 액션, io, 클리커, 물리, 리듬, 전략 등 7대 장르별 게임 아이디어.
* **[GAME_DEVELOPMENT_STRATEGY.md](gameplans/GAME_DEVELOPMENT_STRATEGY.md)**: React Native 및 WebView(Phaser.js, PixiJS) 기반 최적의 엔진 선택 표준.
* **[GAME_MONETIZATION_STRATEGY_ADVANCED.md](gameplans/GAME_MONETIZATION_STRATEGY_ADVANCED.md)**: 게임 전용 광고(전면, 보상형) 및 미세 결제(IAP) 최적 비율 설계.

### 5️⃣ [maingameplans/](maingameplans/INDEX.md) - 메인 타이쿤 게임 (10선)
토스 내 대형 트래픽을 견인하기 위한 10종의 방치형 시뮬레이션/타이쿤 게임 세부 기획서입니다.
* **[README.md](maingameplans/README.md)**: 10개 메인 게임의 24개월 통합 개발 로드맵.
* **[MAIN_GAME_IDEAS.md](maingameplans/MAIN_GAME_IDEAS.md)**: 10대 타이쿤(유튜버 키우기, 피시방 사장님, 펫카페 등) 빠른 비교 분석.
* **상세 기획서**: 각 게임별로 사용자 플로우(Mermaid 다이어그램), 와이어프레임 화면 설계서, 데이터 모델 및 API 엔드포인트가 포함된 v3.0.0 프로덕션 레디 문서 제공 ([details/ 디렉토리](maingameplans/INDEX.md#details-%EC%84%9C%EB%B8%8C%EB%94%94%EB%A0%89%ED%86%A0%EB%A6%AC)).

### 6️⃣ [gachagames/](gachagames/INDEX.md) - GACHA 게임 (10선)
한국 및 글로벌 시장의 수집형 RPG 확률 시스템을 토스 플랫폼에 맞게 경량화한 가챠 포트폴리오입니다.
* **[GACHA_GAME_STRATEGY.md](gachagames/GACHA_GAME_STRATEGY.md)**: Soft/Hard Pity(천장 이월) 시스템 및 소액 반복 결제 전략.
* **[GACHA_GAMES_10_IDEAS.md](gachagames/GACHA_GAMES_10_IDEAS.md)**: 10종의 가챠 게임 라인업 비교.
* **시장 분석**: 리니지 라이크 비즈니스 모델 및 원신/스타레일식 글로벌 천장 시스템 심층 분석 ([analysis/ 디렉토리](gachagames/INDEX.md#analysis-%EC%84%9C%EB%B8%8C%EB%94%94%EB%A0%89%ED%86%A0%EB%A6%AC)).

### 7️⃣ [simplegachagames/](simplegachagames/INDEX.md) - Simple GACHA (10선) ⭐
복잡한 조작을 최소화하고 오로지 '가챠 뽑기'와 '컬렉션 소유'의 중독성을 극대화한 초간소화 수집 게임 시리즈입니다.
* **[SIMPLE_GACHA_STRATEGY.md](simplegachagames/SIMPLE_GACHA_STRATEGY.md)**: 6~9주의 짧은 개발 기간과 고효율 수익성(ARPU ₩3,600 목표)을 지향하는 전략.
* **[SIMPLE_GACHA_10_IDEAS.md](simplegachagames/SIMPLE_GACHA_10_IDEAS.md)**: 드래곤 육성, 패션 코디, 보석 합성 등 10개 라인업.
* **100% 상세 기획 완료**: `드래곤 타마고치`, `패션 스타 컬렉션` 등을 포함한 10종의 모든 상세 설계 문서 수록 ([details/ 디렉토리](simplegachagames/INDEX.md#details-%EC%84%9C%EB%B8%8C%EB%94%94%EB%A0%89%ED%86%A0%EB%A6%AC)).

### 8️⃣ [reports/](reports/README.md) - 분석 보고서
트렌드 조사, 성능 테스트, 프레임워크 벤치마크 데이터를 기록한 리포트 아카이브입니다.
* **[GAME_FRAMEWORK_ANALYSIS_20251027.md](reports/GAME_FRAMEWORK_ANALYSIS_20251027.md)**: React Native vs Flutter의 토스 플랫폼 적합성 및 성능 정밀 비교 분석.
* **[AI_API_BENCHMARK_20251027.md](reports/AI_API_BENCHMARK_20251027.md)**: Gemini 2.5, Groq, Claude API의 지연 시간(Latency) 및 토큰당 비용 실측 벤치마크.
* **[GAME_APP_DEVELOPMENT_ANALYSIS_20251027.md](reports/GAME_APP_DEVELOPMENT_ANALYSIS_20251027.md)**: 토스 플랫폼 맞춤형 캐주얼 게임 개발 최적화 가이드라인.

---

## 🎯 개발 프로세스 퀵스타트

신규 기획 검토 및 개발 착수 시 다음 파이프라인을 따릅니다.

### 📱 AI 앱 개발 흐름
```
1. memories/TOSS_APPS_IN_TOSS_REFERENCE.md로 플랫폼 규격 확인
2. plans/AI_APP_100_IDEAS.md에서 타겟 아이디어 발굴
3. plans/AI_APP_PROGRESSIVE_ARCHITECTURE_STRATEGY.md로 단계별 MVP 정의
4. plans/ZERO_COST_ARCHITECTURE.md를 참고하여 무료 API 및 서버리스 비용 구조 설계
5. development/ TECH_STACK.md 가이드에 맞추어 React Native / Next.js 환경 설정
```

### 🎮 캐주얼/가챠 게임 개발 흐름
```
1. memories/TOSS_APPS_IN_TOSS_REFERENCE.md로 WebView 및 디바이스 제약 사항 확인
2. reports/GAME_FRAMEWORK_ANALYSIS_20251027.md를 참조하여 React Native 또는 WebView(Phaser.js) 엔진 선정
3. gachagames/ 또는 simplegachagames/ 전략 문서를 바탕으로 BM 및 과금 천장 구조 세팅
4. gameplans/GAME_MONETIZATION_STRATEGY_ADVANCED.md의 가이드라인에 따라 AdMob 배너 및 보상형 비디오 동선 확정
5. development/CACHEING-STRATEGY.md를 적용하여 웹 자원 로딩 속도 최적화
```

---

## 🤖 AI 개발 규칙 요약

이 저장소 내에서 작업을 수행하는 모든 인공지능 에이전트는 [CLAUDE.md](CLAUDE.md)의 규정을 준수해야 합니다.

1. **한국어 보고**: 사용자에 대한 설명 및 모든 분석/기획 보고서 산출물은 반드시 **한국어**로 작성합니다.
2. **토큰 절약 패턴 (INDEX 우선)**: 무작정 전체 파일을 검색(`ls`, `find`)하거나 대량으로 읽기 전에, 항상 루트 `INDEX.md` 및 하위 폴더의 `INDEX.md`를 먼저 읽어 탐색 경로를 한정합니다. (토큰 사용량 최대 90% 절약 가능)
3. **기술 스택 준수**: 네이티브 모바일 애플리케이션은 **React Native**, 모바일 웹 앱은 **Next.js**, 백엔드는 **Nest.js / Fastify**를 표준으로 사용하며 예외 적용 시 명확한 사유를 기술해야 합니다.
4. **리포트 보관 경로 강제**: 모든 기술 분석, 시장 조사, 벤치마크 등의 리포트는 오직 `reports/` 디렉토리에만 생성하고 `reports/README.md`에 추가 기록해야 합니다.
