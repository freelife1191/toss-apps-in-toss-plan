# 토스 앱인토스 프로젝트 전체 문서 인덱스

> **프로젝트**: 토스 앱인토스 플랫폼 AI 앱 & 게임 개발
> **목표**: AI 앱 100개 + 게임 100개 개발 및 수익화
> **최종 업데이트**: 2025-10-28 (TOP 3 AI 앱 추천 카테고리 추가 ⭐)

---

## 💡 이 INDEX.md 활용 방법

**⭐ 중요: 이 문서를 먼저 읽으면 토큰을 50-90% 절약할 수 있습니다!**

### 왜 INDEX.md를 먼저 읽어야 하나요?

이 프로젝트에는 **241개 이상의 마크다운 문서**가 있습니다. 모든 문서를 읽으면 수만 토큰이 소모됩니다.

**INDEX.md를 활용하면**:
- ✅ 전체 프로젝트 구조를 빠르게 파악 (2-3천 토큰)
- ✅ 필요한 문서만 선택적으로 읽기 가능
- ✅ 중복 읽기 방지
- ✅ 작업 시간 단축

### 사용 방법

```
1. 이 INDEX.md를 먼저 읽으세요 (지금 읽고 있는 문서)
   ↓
2. 작업에 필요한 디렉토리 섹션을 확인하세요
   ↓
3. 해당 디렉토리의 INDEX.md를 읽으세요
   ↓
4. 필요한 문서만 선택적으로 읽으세요
```

### 예시: "게임 수익화 전략이 궁금해요"

**❌ 비효율적** (15,000+ 토큰):
```
모든 게임 기획 문서 읽기...
```

**✅ 효율적** (3,000 토큰):
```
1. INDEX.md → gameplans/ 섹션 확인
2. gameplans/INDEX.md → 수익화 문서 식별
3. GAME_MONETIZATION_STRATEGY_ADVANCED.md 읽기
```

---

## 🎯 프로젝트 개요

이 저장소는 **토스 앱인토스 플랫폼**에서 AI 기반 앱과 캐주얼 게임을 개발하기 위한 **전략 기획 및 문서화 허브**입니다.

### 핵심 전략
- ✅ **AI 앱 100개** + **게임 100개** 포트폴리오 접근
- ✅ **제로 비용 또는 최소 비용** 아키텍처 우선
- ✅ **단계별 MVP → 수익화 → 확장** 전략
- ✅ **프리미엄 모델**: 70% 무료(광고) + 3% 유료(구독)
- ✅ **24개월 목표**: 월 ₩44,793만 매출

### 기술 스택
- **네이티브 앱**: React Native
- **웹 앱**: Next.js, React
- **PWA**: Next.js + PWA 플러그인
- **백엔드**: Nest.js, Fastify
- **AI**: Google Gemini 2.5, Groq/Llama (무료 API 우선)
- **배포**: Vercel, Railway, Fly.io, EAS

---

## 📂 디렉토리 구조

```
toss-apps-in-toss/
├── memories/              ⭐ 핵심 메모리 (AI 개발 시 최우선 참조)
├── development/           🛠️ 기술 가이드 (11개 문서)
├── plans/                 📱 AI 앱 기획 (100개 + 전략)
├── gameplans/             🎮 미니 게임 기획 (100개 + 전략)
├── maingameplans/         🏆 메인 게임 기획 (10개 방치형 시뮬레이션)
├── gachagames/            🎰 GACHA 게임 기획 (10개 + 전략)
├── simplegachagames/      🎲 Simple GACHA 게임 기획 (10개 + 전략) ⭐ NEW
├── reports/               📊 분석 보고서 (기술/시장/벤치마크)
├── docs/                  📋 프로젝트 요구사항
├── CLAUDE.md              🤖 AI 개발 규칙
├── INDEX.md               📖 이 문서 (전체 네비게이션)
└── README.md              📄 프로젝트 설명
```

---

## 🗂️ 디렉토리별 상세 안내

### 1️⃣ memories/ ⭐ 최우선 참조

**목적**: 토스 앱인토스 개발을 위한 핵심 메모리 문서

| 문서 | 설명 | 용도 |
|------|------|------|
| **TOSS_APPS_IN_TOSS_REFERENCE.md** | 토스 플랫폼 핵심 지식 (토큰 최적화) | **모든 개발의 시작점** |
| **PROJECT_MASTER_PLAN.md** | 프로젝트 마스터 플랜 | 전체 비전 및 로드맵 |

**상세 인덱스**: [memories/INDEX.md](memories/INDEX.md)

**필수 체크리스트** (개발 시작 전):
```
[ ] TOSS_APPS_IN_TOSS_REFERENCE.md 전체 읽기
[ ] 필요한 API Tier 확인 (Tier 1 / Tier 2)
[ ] mTLS 인증서 요구사항 확인
[ ] 플랫폼 제약사항 확인 (Android 7.0+, iOS 16.0+, 만 19세 이상)
[ ] 4단계 검수 프로세스 이해
```

---

### 2️⃣ development/ 🛠️ 기술 가이드

**목적**: 기술 스택, 아키텍처, 최적화 기법

| 카테고리 | 문서 | 설명 |
|----------|------|------|
| **기술 스택** | TECH_STACK.md | 전체 기술 스택 선택 가이드 |
| | REACT_NATIVE_STACK.md | React Native 개발 가이드 |
| | PWA_GUIDE.md | Next.js PWA 구축 (2025 최신) |
| **UI/UX** | UIUX_PLAN.md | 디자인 시스템 전략 |
| | UIUX_LAYOUT_GUIDE.md | 레이아웃 패턴 |
| **최적화** | CACHEING-STRATEGY.md | 캐싱 전략 및 성능 |
| | APP_DEVELOPMENT_TIPS.md | 리소스 출처 및 2025 트렌드 |
| **AI** | AI_REFERENCE.md | AI API 통합 레퍼런스 |
| **배포** | DEPLOY_STACK.md | CI/CD 및 인프라 |
| **도구** | MCP_SETUP_GUIDE.md | MCP 서버 설정 |
| **버전** | VERSION_UPDATE_REPORT.md | 기술 스택 업데이트 이력 |

**상세 인덱스**: [development/INDEX.md](development/INDEX.md)

**추천 읽기 순서**:
1. TECH_STACK.md (기술 선택)
2. REACT_NATIVE_STACK.md 또는 PWA_GUIDE.md (플랫폼별)
3. APP_DEVELOPMENT_TIPS.md (최신 트렌드, 리소스)
4. 기능별 가이드 (AI, UI/UX, 성능)

---

### 3️⃣ plans/ 📱 AI 앱 기획

**목적**: AI 앱 100개 기획 및 비즈니스 전략

#### 핵심 문서

| 문서 | 설명 | 참조 시점 |
|------|------|-----------|
| **AI_APP_100_IDEAS.md** | 100개 AI 앱 아이디어 (8개 카테고리) | 아이디어 검토 시 |
| **APP_PORTFOLIO_STRATEGY.md** | 24개월 로드맵, 수익 예측 | 우선순위 결정 시 |
| **APP_DEVELOPMENT_STRATEGY.md** | Clean Architecture, MVVM | 아키텍처 설계 시 |
| **MONETIZATION_STRATEGY.md** | AdMob, GA4, 인앱 결제 | 수익화 구현 시 |
| **ZERO_COST_ARCHITECTURE.md** | 비용 최소화 아키텍처 | 비용 최적화 시 |

#### 카테고리별 아이디어 (100개)

| 카테고리 | 개수 | 예시 |
|----------|------|------|
| 생산성 | 20개 | 이력서, 이메일, 회의록, 계약서 |
| 창작 | 14개 | 소셜 캡션, 썸네일, 로고, 영상 스크립트 |
| 교육 | 15개 | 영어 회화, 문법, 코딩, 수학 |
| 건강 | 10개 | 감정 일기, 운동 계획, 식단 |
| 금융 | 10개 | 가계부, 주식 분석, 세금 |
| 소셜 | 10개 | 연애 코칭, 프로필 작성 |
| 라이프스타일 | 11개 | 요리, 패션, 인테리어 |
| 엔터테인먼트 | 10개 | 소설, 시나리오, 게임 스토리 |

#### top3-recommended/ 서브디렉토리 ⭐ 최우선 추천

**2025 웹 검색 + 트렌드 기반 TOP 3 AI 앱**:

| 순위 | 앱 이름 | 예상 월 수익 | 개발 기간 | 종합 점수 |
|------|---------|-------------|----------|----------|
| 🥇 1위 | **AI 이력서 작성기** | ₩7,740,000 | 2주 | 88/100 |
| 🥈 2위 | **AI 영어 회화 튜터** | ₩8,850,000 | 3주 | 86/100 |
| 🥉 3위 | **AI 회의록 정리기** | ₩6,420,000 | 3주 | 82/100 |

**선정 기준**:
- 시장 규모 (2025년 예상), 수요 트렌드, 수익 잠재력, 토스 적합성, 개발 난이도

**문서**:
- **README.md** - 종합 분석 리포트 (시장 데이터, 수익 모델, 출시 전략)
- **01_RANK1_AI_이력서_작성기.md** - 1위 상세 기획서
- **02_RANK2_AI_영어회화_튜터.md** - 2위 상세 기획서
- **03_RANK3_AI_회의록_정리기.md** - 3위 상세 기획서

**💡 추천 개발 순서**:
1. 2025년 12월: AI 이력서 작성기 (2주 MVP) → 2026년 1-3월 이직 시즌 공략
2. 2026년 1월: AI 영어 회화 튜터 (3주 MVP) → 신년 학습 목표 시즌
3. 2026년 3월: AI 회의록 정리기 (3주 MVP) → B2B 확장 가능

**참조**: [plans/top3-recommended/README.md](plans/top3-recommended/README.md)

---

#### details/ 서브디렉토리

**100개 상세 기획서** (각 10개 섹션):
- 개요, 시장분석, 기능명세, 기술아키텍처
- 비용최적화, 수익화, 개발로드맵, KPI, 리스크

**탐색 방법**:
```bash
ls plans/details/productivity/    # 생산성 앱
ls plans/details/education/        # 교육 앱
cat plans/details/productivity/01_AI_이력서_작성기.md
```

#### free/ 서브디렉토리 (무료/저비용 AI 아키텍처)

**무료 LLM API 및 비용 최소화 전략** (3개 문서):

| 문서 | 설명 | 참조 시점 |
|------|------|-----------|
| **FREE_ANALYSIS_1.md** | OpenRouter vs LiteLLM 비교 | AI 백엔드 아키텍처 설계 시 |
| **QWEN_RESEARCH.md** | Qwen/DeepSeek/Groq 무료 LLM | AI 모델 선택, 비용 최소화 시 |

**핵심 내용**:
- **OpenRouter**: 300개 모델, 5% 수수료, MVP/스타트업 추천
- **LiteLLM**: 자체 호스팅, 플랫폼 수수료 없음, 엔터프라이즈 추천
- **Qwen (치웬)**: Cerebras 일 100만 토큰 무료, GPT-5 대비 27배 저렴
- **비용 비교**: 월 1,000만 토큰 기준 아키텍처별 비용 분석

**상세 인덱스**: [plans/INDEX.md](plans/INDEX.md), [plans/free/INDEX.md](plans/free/INDEX.md)

---

### 4️⃣ gameplans/ 🎮 게임 기획

**목적**: 캐주얼 게임 100개 기획 및 수익화 전략

#### 핵심 문서

| 문서 | 설명 | 참조 시점 |
|------|------|-----------|
| **MINI_GAMES_100_IDEAS.md** | 100개 게임 아이디어 (7개 장르) | 게임 아이디어 검토 시 |
| **TOP_10_DETAILED_PLANS.md** | 우선순위 TOP 10 게임 상세 | 우선순위 게임 개발 시 |
| **GAME_DEVELOPMENT_STRATEGY.md** | 게임 엔진, 아키텍처, 성능 | 게임 아키텍처 설계 시 |
| **GAME_MONETIZATION_STRATEGY_ADVANCED.md** | 게임 전용 수익화 (광고, IAP) | 게임 수익화 설계 시 |

#### 장르별 아이디어 (100개)

| 장르 | 개수 | 예시 |
|------|------|------|
| 퍼즐 | 25개 | 핀 뽑기, 물 정렬, 주차 탈출, 숫자 던전 |
| 액션 | 20개 | 화살 슈팅, 점프 마스터, 회피 게임 |
| io 멀티플레이어 | 10개 | 지렁이 성장, 세포 키우기 |
| 캐주얼 클리커 | 20개 | 케이크 키우기, 농장 경영, 광산 채굴 |
| 물리 게임 | 15개 | 공 떨어뜨리기, 다리 건설 |
| 리듬 게임 | 5개 | 리듬 탭, 타일 탭 |
| 전략 게임 | 5개 | 타워 디펜스, 유닛 배치 |

#### details/ 서브디렉토리

**100개 상세 기획서** (각 10개 섹션):
- 게임 개요, 메커니즘, 스테이지, 아이템
- 게임 이코노미, 수익화, 기술 스택, KPI

**탐색 방법**:
```bash
ls gameplans/details/01_puzzle/         # 퍼즐 게임
ls gameplans/details/04_casual_clicker/ # 클리커 게임
cat gameplans/details/01_puzzle/001_핀뽑기_히어로구출.md
```

**상세 인덱스**: [gameplans/INDEX.md](gameplans/INDEX.md)

---

### 5️⃣ maingameplans/ 🏆 메인 게임 기획

**목적**: 메인 게임 10개 기획 (갓물주 키우기 류 방치형 시뮬레이션)

#### 핵심 문서

| 문서 | 설명 | 참조 시점 |
|------|------|-----------|
| **README.md** | 10개 게임 포트폴리오 전체 요약 및 24개월 로드맵 | 포트폴리오 전체 파악 시 |
| **MAIN_GAME_IDEAS.md** | 10개 메인 게임 아이디어 개요 및 비교 | 게임 빠른 비교 시 |

#### TOP 3 우선 개발 게임

| 순위 | 게임명 | MAU | 월 매출 | 특징 |
|------|--------|-----|---------|------|
| 🥇 | **유튜버 키우기** | 50K | ₩31M | MZ세대 드림, 바이럴 가능성 |
| 🥈 | **피시방 사장님** | 40K | ₩32M | e스포츠 열풍, 게이머 타겟 |
| 🥉 | **펫카페 타이쿤** | 30K | ₩16M | 힐링 콘셉트, 가장 빠른 개발 |

#### 포트폴리오 성과

- **총 10개 게임**: 갓사장님, 농장왕, 펫카페, 우주 정거장, 던전 마스터, 레스토랑, 피시방, 유튜버, 병원, 호텔왕
- **총 MAU**: 324,000
- **월 매출**: ₩208M
- **연 매출**: ₩2.5B (약 25억)
- **개발 기간**: 24개월 (순차 개발)
- **ROI**: 1,150%

#### details/ 서브디렉토리

**10개 상세 기획서** (각 10-12개 섹션):
- 게임 개요, 핵심 게임플레이, 진행 시스템, 수집 요소
- 게임 이코노미, 수익화, 기술 스택, 개발 로드맵

**탐색 방법**:
```bash
ls maingameplans/details/
cat maingameplans/details/08_YOUTUBER_LIFE.md      # TOP 1
cat maingameplans/details/07_PC_BANG_BOSS.md       # TOP 2
cat maingameplans/details/03_PET_CAFE.md           # TOP 3
```

**상세 인덱스**: [maingameplans/INDEX.md](maingameplans/INDEX.md)

---

### 6️⃣ gachagames/ 🎰 GACHA 게임 기획

**목적**: GACHA(가챠) 게임 10개 기획 및 수익화 전략

#### 핵심 문서

| 문서 | 설명 | 참조 시점 |
|------|------|-----------|
| **GACHA_GAME_STRATEGY.md** | GACHA 게임 전략 및 분석 | GACHA 게임 개발 전 필수 |
| **GACHA_GAMES_10_IDEAS.md** | 10개 GACHA 게임 아이디어 | 게임 선택 시 |
| **DETAILED_SPEC_TEMPLATE.md** | 상세 기획서 템플릿 | 상세 기획 작성 시 |
| **GACHA_PERPLXITY_ANALYSIS_1.md** | 리니지 라이크 가챠 MMORPG 분석 | 한국형 가챠 시스템 참고 시 |
| **GACHA_PERPLXITY_ANALYSIS_2.md** | 글로벌 가챠 게임 시스템 분석 | Pity 시스템 구현 시 |

#### 핵심 전략

**Pity 시스템**:
- Soft Pity: 70번부터 확률 증가
- Hard Pity: 80연 천장 (원신보다 낮음)
- 천장 이월: 배너 변경 시에도 카운트 유지

**저렴한 과금 구조**:
- 최소 ₩1,200, 최대 ₩11,900
- "가랑비에 옷 젖기" 전략
- 월 평균 ₩5,000 목표

**다층 수익화**:
- 가챠 (70%) + 배틀패스 (20%) + 광고 (10%)

#### TOP 3 추천 게임

| 순위 | 게임명 | 개발 기간 | 월 예상 수익 | 특징 |
|------|--------|----------|-------------|------|
| 🥇 | **펫 마스터즈** | 7주 | ₩23M | 쉬운 개발, 전 연령 타겟, 바이럴 |
| 🥈 | **무한의 방치 RPG** | 6주 | ₩26M | 가장 빠른 개발, 구독 모델 |
| 🥉 | **로맨틱 컬렉션** | 8주 | ₩38M | 여성 타겟, 높은 ARPU |

#### 10개 게임 라인업

1. 환상의 소환사 (턴제 RPG)
2. 무한의 방치 RPG (방치형)
3. 메카닉 워즈 (로봇 커스터마이징)
4. 로맨틱 컬렉션 (여성향 로맨스)
5. 펫 마스터즈 (펫 수집/합성)
6. 카드 콜렉터즈 (카드 전략)
7. 무한의 던전 (로그라이크)
8. 캐슬 디펜스 가챠 (타워 디펜스)
9. 스타 아이돌 컬렉션 (아이돌 육성)
10. 요리왕 가챠 (레스토랑 경영)

**상세 인덱스**: [gachagames/INDEX.md](gachagames/INDEX.md)

---

### 7️⃣ simplegachagames/ 🎲 Simple GACHA 게임 기획

**목적**: Simple GACHA 게임 10개 기획 (오로지 가챠와 컬렉션이 메인)

#### 핵심 문서

| 문서 | 설명 | 참조 시점 |
|------|------|-----------|
| **SIMPLE_GACHA_STRATEGY.md** | Simple GACHA 전략 및 분석 | Simple GACHA 게임 개발 전 필수 |
| **SIMPLE_GACHA_10_IDEAS.md** | 10개 Simple GACHA 게임 아이디어 | 게임 선택 시 |
| **DETAILED_SPEC_TEMPLATE.md** | 상세 기획서 템플릿 (17섹션) | 상세 기획 작성 시 |

#### 핵심 전략

**Simple GACHA란?**:
- 본격적인 게임플레이 거의 없음 (또는 매우 간소화)
- 가챠 뽑기 + 수집 + 강화/진화만 핵심 메커니즘
- 전투 시스템: 자동 또는 단순 스탯 비교
- 관상용 소유 + 자기 만족 + 랭킹 자랑이 목표

**개발 전략**:
- 개발 난이도 최소화 (6-9주)
- 수익성 극대화 (저렴한 과금 반복)
- 1-2명 팀 개발 가능
- 초기 비용 ₩500만 이내

**저렴한 과금 구조**:
- 최소 ₩1,200, 최대 ₩11,900
- "가랑비에 옷 젖기" 전략
- 월정액 ₩4,900

#### TOP 3 추천 게임

| 순위 | 게임명 | 개발 기간 | 월 예상 수익 | 특징 |
|------|--------|----------|-------------|------|
| 🥇 | **펫 컬렉터즈** | 7주 | ₩52.5M | 가장 쉬움, 대중적, 바이럴 |
| 🥈 | **패션 스타 컬렉션** | 8주 | ₩81M | 높은 ARPU, 여성 타겟 |
| 🥉 | **쿠키 컬렉션** | 6주 | ₩33.6M | 가장 빠름, 힐링 콘셉트 |

#### 10개 게임 라인업

1. 펫 컬렉터즈 (귀여운 동물 수집)
2. 히어로 컬렉션 (판타지 영웅 수집)
3. 몬스터 마스터 (몬스터 합성)
4. 패션 스타 컬렉션 (패션 아이템 코디)
5. 카드 히어로즈 (카드 수집)
6. **드래곤 타마고치** (드래곤 육성) ⭐ **상세 기획 완료**
7. 무기 컬렉터 (전설의 무기)
8. 쿠키 컬렉션 (쿠키 조합)
9. 보석 컬렉터 (보석 합성)
10. 플라워 가든 (꽃 재배)

**상세 기획 완료**: 1/10 (드래곤 타마고치)

**총 포트폴리오 목표**:
```
10개 게임 총합:
- 총 MAU: 142,000
- 평균 ARPU: ₩3,600
- 총 월 매출: ₩511,200,000
- 연 매출: ₩6.1B (약 61억)
```

**상세 인덱스**: [simplegachagames/INDEX.md](simplegachagames/INDEX.md)

---

### 8️⃣ docs/ 📋 프로젝트 요구사항

**목적**: 프로젝트 전체 요구사항 및 작업 진행 상황

| 문서 | 설명 |
|------|------|
| **PROMPT.md** | 15개 작업 항목 (14개 완료, 1개 예정) |

**작업 진행률**: 14/15 완료 (93.3%)

**상세 인덱스**: [docs/INDEX.md](docs/INDEX.md)

---

### 9️⃣ reports/ 📊 분석 보고서

**목적**: 기술 분석, 시장 조사, 벤치마크 결과 보관

#### 현재 보고서 (3개)

| 문서 | 설명 | 작성일 |
|------|------|--------|
| **GAME_FRAMEWORK_ANALYSIS_20251027.md** | React Native vs Flutter 게임 개발 프레임워크 비교 | 2025-10-27 |
| **GAME_TECH_STACK_ANALYSIS_20251027.md** | React Native 게임 기술 스택 분석 및 최적화 | 2025-10-27 |
| **AI_API_BENCHMARK_20251027.md** | AI API 성능 및 비용 벤치마크 (Gemini, Groq, Claude) | 2025-10-27 |

**주요 발견**:
- 토스 앱인토스는 Flutter 미지원 (WebView, React Native, Unity만 지원)
- 100개 게임 중 77개는 React Native, 23개는 WebView 게임 엔진 권장
- 리듬/io/복잡 물리 게임은 Phaser.js/PixiJS 사용 필요

**상세 인덱스**: [reports/README.md](reports/README.md)

---

### 새로운 GACHA 게임 개발 시작하기

```
1단계: memories/TOSS_APPS_IN_TOSS_REFERENCE.md 읽기 (필수)
   ↓
2단계: gachagames/GACHA_GAME_STRATEGY.md로 GACHA 게임 전략 이해
   ↓
3단계: gachagames/GACHA_GAMES_10_IDEAS.md에서 게임 선택
   ↓
4단계: gachagames/DETAILED_SPEC_TEMPLATE.md로 상세 기획 시작
   ↓
5단계: plans/ZERO_COST_ARCHITECTURE.md로 비용 최소화 설계
   ↓
6단계: plans/MONETIZATION_STRATEGY.md로 수익화 전략 수립
   ↓
7단계: development/TECH_STACK.md로 기술 스택 선택
   ↓
8단계: development/ 디렉토리에서 구현 가이드 참조
```

### 새로운 Simple GACHA 게임 개발 시작하기

```
1단계: memories/TOSS_APPS_IN_TOSS_REFERENCE.md 읽기 (필수)
   ↓
2단계: simplegachagames/SIMPLE_GACHA_STRATEGY.md로 Simple GACHA 전략 이해
   ↓
3단계: simplegachagames/SIMPLE_GACHA_10_IDEAS.md에서 게임 선택
   ↓
4단계: simplegachagames/DETAILED_SPEC_TEMPLATE.md로 상세 기획 시작
   ↓
5단계: plans/ZERO_COST_ARCHITECTURE.md로 비용 최소화 설계
   ↓
6단계: plans/MONETIZATION_STRATEGY.md로 수익화 전략 수립
   ↓
7단계: development/TECH_STACK.md로 기술 스택 선택
   ↓
8단계: development/ 디렉토리에서 구현 가이드 참조
```

---

## 🎯 시작 가이드

### 새로운 AI 앱 개발 시작하기

```
1단계: memories/TOSS_APPS_IN_TOSS_REFERENCE.md 읽기 (필수)
   ↓
2단계: plans/AI_APP_100_IDEAS.md에서 아이디어 선택
   ↓
3단계: plans/APP_PORTFOLIO_STRATEGY.md에서 우선순위 확인
   ↓
4단계: plans/details/카테고리/앱이름.md 상세 기획 확인
   ↓
5단계: plans/ZERO_COST_ARCHITECTURE.md로 비용 최소화 설계
   ↓
6단계: plans/MONETIZATION_STRATEGY.md로 수익화 전략 수립
   ↓
7단계: development/TECH_STACK.md로 기술 스택 선택
   ↓
8단계: development/ 디렉토리에서 구현 가이드 참조
```

### 새로운 게임 개발 시작하기

#### 옵션 A: 미니 게임 (캐주얼 게임)

```
1단계: memories/TOSS_APPS_IN_TOSS_REFERENCE.md 읽기 (필수)
   ↓
2단계: gameplans/MINI_GAMES_100_IDEAS.md에서 장르/아이디어 선택
   ↓
3단계: gameplans/TOP_10_DETAILED_PLANS.md에서 유사 게임 참조
   ↓
4단계: gameplans/details/장르/게임이름.md 상세 기획 확인
   ↓
5단계: gameplans/GAME_DEVELOPMENT_STRATEGY.md로 기술 스택 선택
   ↓
6단계: gameplans/GAME_MONETIZATION_STRATEGY_ADVANCED.md로 수익화 설계
   ↓
7단계: development/APP_DEVELOPMENT_TIPS.md에서 게임 리소스 확인
   ↓
8단계: development/ 디렉토리에서 구현 가이드 참조
```

#### 옵션 B: 메인 게임 (방치형 시뮬레이션)

```
1단계: memories/TOSS_APPS_IN_TOSS_REFERENCE.md 읽기 (필수)
   ↓
2단계: maingameplans/README.md로 포트폴리오 전체 파악
   ↓
3단계: maingameplans/MAIN_GAME_IDEAS.md에서 게임 선택
   ↓
4단계: maingameplans/details/게임번호_게임이름.md 상세 기획 확인
   ↓
5단계: gameplans/GAME_DEVELOPMENT_STRATEGY.md로 기술 스택 선택
   ↓
6단계: gameplans/GAME_MONETIZATION_STRATEGY_ADVANCED.md로 수익화 설계
   ↓
7단계: development/APP_DEVELOPMENT_TIPS.md에서 게임 리소스 확인
   ↓
8단계: development/ 디렉토리에서 구현 가이드 참조
```

---

## 📊 프로젝트 통계

### 문서 현황

| 디렉토리 | 파일 수 | 용도 |
|----------|---------|------|
| memories/ | 2개 | 핵심 메모리 |
| development/ | 11개 | 기술 가이드 |
| plans/ | 9개 | AI 앱 전략 |
| plans/details/ | 100개 | AI 앱 상세 기획 |
| plans/free/ | 3개 | 무료/저비용 AI 아키텍처 |
| gameplans/ | 5개 | 미니 게임 전략 |
| gameplans/details/ | 100개 | 미니 게임 상세 기획 |
| maingameplans/ | 3개 | 메인 게임 전략 |
| maingameplans/details/ | 10개 | 메인 게임 상세 기획 |
| gachagames/ | 4개 | GACHA 게임 전략 |
| gachagames/analysis/ | 3개 | 시장 분석 (Perplexity 리서치) |
| gachagames/details/ | 10개 | GACHA 게임 상세 기획 ✅ |
| simplegachagames/ | 4개 | Simple GACHA 게임 전략 ✅ |
| simplegachagames/analysis/ | 1개 | Simple GACHA 분석 (Perplexity) |
| simplegachagames/details/ | 10개 | Simple GACHA 상세 기획 ✅ 100% 완료! ⭐ |
| docs/ | 1개 | 요구사항 |
| reports/ | 6개 | 분석 보고서 |
| **총계** | **280개+** | 마크다운 문서 |

### 앱 포트폴리오

- **AI 앱**: 100개 (8개 카테고리)
- **미니 게임**: 100개 (7개 장르)
- **메인 게임**: 10개 (방치형 시뮬레이션)
- **GACHA 게임**: 10개 (수집형 RPG)
- **Simple GACHA 게임**: 10개 (초간소화 수집형) ⭐ NEW
- **총 앱**: 230개

### 예상 수익 (24개월 목표)

- **AI 앱 100개**: 월 ₩22,396만
- **미니 게임 100개**: 월 ₩22,397만
- **메인 게임 10개**: 월 ₩20,800만
- **GACHA 게임 10개**: 월 ₩27,500만 (예상)
- **Simple GACHA 게임 10개**: 월 ₩51,120만 ⭐ NEW
- **총 예상 매출**: 월 ₩144,213만 (약 144억)

---

## 🔍 빠른 검색

### 주요 토픽별 문서

| 토픽 | 문서 |
|------|------|
| **토스 플랫폼 이해** | memories/TOSS_APPS_IN_TOSS_REFERENCE.md |
| **기술 스택 선택** | development/TECH_STACK.md |
| **AI 앱 단계별 전략** | plans/AI_APP_PROGRESSIVE_ARCHITECTURE_STRATEGY.md ⭐⭐⭐ |
| **AI 앱 아이디어** | plans/AI_APP_100_IDEAS.md |
| **미니 게임 아이디어** | gameplans/MINI_GAMES_100_IDEAS.md |
| **메인 게임 아이디어** | maingameplans/MAIN_GAME_IDEAS.md |
| **메인 게임 포트폴리오** | maingameplans/README.md |
| **GACHA 게임 전략** | gachagames/GACHA_GAME_STRATEGY.md |
| **GACHA 게임 아이디어** | gachagames/GACHA_GAMES_10_IDEAS.md |
| **Simple GACHA 전략** | simplegachagames/SIMPLE_GACHA_STRATEGY.md ⭐ NEW |
| **Simple GACHA 아이디어** | simplegachagames/SIMPLE_GACHA_10_IDEAS.md ⭐ NEW |
| **수익화 전략** | plans/MONETIZATION_STRATEGY.md |
| **비용 최적화** | plans/ZERO_COST_ARCHITECTURE.md |
| **무료 AI 아키텍처** | plans/free/FREE_ANALYSIS_1.md (OpenRouter vs LiteLLM) |
| **무료 LLM API** | plans/free/QWEN_RESEARCH.md (Qwen, DeepSeek, Groq) |
| **React Native** | development/REACT_NATIVE_STACK.md |
| **PWA 개발** | development/PWA_GUIDE.md |
| **AI API 통합** | development/AI_REFERENCE.md |
| **개발 팁 & 리소스** | development/APP_DEVELOPMENT_TIPS.md |
| **게임 개발** | gameplans/GAME_DEVELOPMENT_STRATEGY.md |
| **게임 개발 종합 가이드** | reports/GAME_APP_DEVELOPMENT_ANALYSIS_20251027.md ⭐ NEW |
| **게임 수익화** | gameplans/GAME_MONETIZATION_STRATEGY_ADVANCED.md |
| **게임 프레임워크 분석** | reports/GAME_FRAMEWORK_ANALYSIS_20251027.md |

---

## 🤖 AI 개발 시 규칙

**중요**: AI로 개발 시 `CLAUDE.md` 파일 참조 필수

### 핵심 규칙

1. **언어**: 반드시 한국어로 응답

2. **⭐ INDEX.md 우선 활용 (토큰 최적화)**:
   - **항상 INDEX.md부터 읽기** (루트 → 디렉토리)
   - 필요한 문서만 선택적으로 읽기
   - 토큰 50-90% 절약 가능
   - 무작정 전체 파일 읽기 금지

3. **필수 참조 순서**:
   - Level 1: memories/TOSS_APPS_IN_TOSS_REFERENCE.md (항상 시작점)
   - Level 2: development/ 디렉토리 (기술 구현)
   - Level 3: plans/ 문서들 (비즈니스 전략)
   - Level 4: 공식 문서 WebFetch (특정 API 상세만)

4. **필수 기술 스택**:
   - 네이티브: React Native
   - 웹: Next.js, React
   - 백엔드: Nest.js, Fastify
   - 불가피한 경우만 다른 기술 추가 (사유 명시)

5. **비용 최소화**: 모든 앱은 비용 효율적인 최적화된 구조로 설계

6. **필수 수익화**: 모든 앱에 AdMob + GA4 + 인앱 결제 포함

7. **문서 관리**: 새 문서 추가 시 반드시 INDEX.md 업데이트

**상세 규칙**: [CLAUDE.md](CLAUDE.md)

### 토큰 절약 예시

```
❌ 비효율적:
   Read 모든_문서.md (15,000 토큰)

✅ 효율적:
   Read INDEX.md → 필요한 문서 식별
   Read 필요한_문서.md (3,000 토큰)
   → 80% 절약!
```

---

## 📝 업데이트 이력

| 날짜 | 내용 |
|------|------|
| 2025-10-27 | INDEX.md 생성, 전체 디렉토리 인덱싱 완료 |
| 2025-10-27 | 14번 작업 (앱 개발 팁) 완료 |
| 2025-10-27 | simplegachagames/details/06_드래곤_타마고치.md 상세 기획서 작성 완료 (17개 섹션, 8주 로드맵) |
| 2025-10-27 | simplegachagames/details/04_패션_스타_컬렉션.md 상세 기획서 작성 완료 (7개 카테고리, AI 심사, 염색 시스템) |
| 2025-10-27 | 15번 작업 (INDEX 정리) 완료 |
| 2025-10-27 | 게임 프레임워크 분석 완료 (React Native 77개, WebView 23개) |
| 2025-10-27 | MINI_GAMES_100_IDEAS.md에 프레임워크 권장사항 추가 |
| 2025-10-27 | CLAUDE.md에 문서 관리 필수 규칙 추가 |
| 2025-10-27 | CLAUDE.md에 INDEX.md 활용 및 토큰 최적화 규칙 추가 (50-90% 절약) |
| 2025-10-27 | reports/ 디렉토리 통계 반영 (3개 보고서) |
| 2025-10-27 | gachagames/ 기획 문서 Perplexity 분석 통합 완료 (GACHA_GAMES_PERPLEXITY_INTEGRATION_20251027.md 보고서 작성) |
| 2025-10-27 | reports/ 디렉토리 통계 업데이트 (3개 → 4개) |
| 2025-10-27 | AI 개발 시 규칙에 INDEX.md 우선 활용 원칙 추가 |
| 2025-10-27 | Task #17: CLAUDE.md 최적화 완료 (1001줄→272줄, 73% 축소, 토큰 효율화) |
| 2025-10-27 | Task #16: gachagames/ 디렉토리 생성, GACHA 게임 전략 및 10개 기획 완료 |
| 2025-10-27 | gachagames/INDEX.md 업데이트: Perplexity 분석 문서 2개 추가 (총 6개 문서) |
| 2025-10-27 | plans/free/ 디렉토리 생성 (OpenRouter vs LiteLLM, Qwen/DeepSeek/Groq 분석) |
| 2025-10-27 | plans/free/INDEX.md 생성 (무료/저비용 AI 아키텍처 완전 가이드) |
| 2025-10-27 | plans/INDEX.md 업데이트: free/ 서브디렉토리 반영 (총 250개+ 문서) |
| 2025-10-27 | CLAUDE.md에 9️⃣ 분석 리포트 작성 규칙 추가 (reports/ 디렉토리, 날짜 포함) |
| 2025-10-27 | Task #18: AI 앱 단계별 고도화 전략 문서 작성 완료 (AI_APP_PROGRESSIVE_ARCHITECTURE_STRATEGY.md) |
| 2025-10-27 | plans/free/INDEX.md 업데이트: LiteLLM 불필요 근거 추가, 클라이언트 사이드 AI 트렌드 반영 |
| 2025-10-27 | plans/INDEX.md 업데이트: AI_APP_PROGRESSIVE_ARCHITECTURE_STRATEGY.md 추가 (총 8개 문서) |
| 2025-10-27 | 루트 INDEX.md 통계 업데이트 (총 252개+ 문서) |
| 2025-10-27 | Task #19 완료: gachagames/details/ 디렉토리에 10개 GACHA 게임 상세 기획서 작성 완료 (병렬 작업) |
| 2025-10-27 | 루트 INDEX.md 통계 업데이트 (총 264개+ 문서, gachagames/details/ 10개 추가) |
| 2025-10-27 | CLAUDE.md에 9️⃣ 병렬 작업 필수 규칙 추가 ⭐⭐⭐ (사용자 병렬 요청 시 반드시 병렬 실행) |
| 2025-10-27 | 디렉토리명 수정: gatchagames → gachagames (올바른 철자로 변경) |
| 2025-10-27 | Task #20 완료: simplegachagames/ 디렉토리 생성, Simple GACHA 게임 전략 및 10개 기획 완료 ⭐ NEW |
| 2025-10-27 | simplegachagames/ 핵심 문서 4개 작성 (STRATEGY, 10_IDEAS, TEMPLATE, INDEX) |
| 2025-10-27 | 루트 INDEX.md 업데이트: simplegachagames/ 섹션 추가, 통계 업데이트 (총 269개+ 문서, 앱 230개) |
| 2025-10-27 | 총 예상 매출 업데이트: 월 ₩144,213만 (Simple GACHA 10개 ₩51,120만 포함) |
| 2025-10-27 | Task #21 완료: GAME_APP_DEVELOPMENT_ANALYSIS_20251027.md 리포트 작성 (reports/ 디렉토리) |
| 2025-10-27 | CLAUDE.md 규칙 강화: 🔟 분석 리포트는 반드시 reports/ 디렉토리에만 저장 ⭐⭐⭐ |
| 2025-10-27 | ~~development/analysis/ 잘못 생성~~ → reports/로 이동 (규칙 준수) |
| 2025-10-27 | development/INDEX.md, APP_DEVELOPMENT_TIPS.md 경로 수정 (reports/ 참조) |
| 2025-10-27 | CLAUDE_MD_RULES_UPDATE_20251027.md 보고서 작성 (프로세스 개선) |
| 2025-10-27 | 루트 INDEX.md 통계 최종 업데이트 (reports/ 6개) |
| 2025-10-27 | **Task #22 완료**: simplegachagames/details/ 디렉토리에 10개 Simple GACHA 게임 상세 기획서 병렬 작성 완료 ⭐⭐⭐ |
| 2025-10-27 | 10개 상세 기획서 동시 작성: 펫 컬렉터즈, 히어로 컬렉션, 몬스터 마스터, 패션 스타 컬렉션, 카드 히어로즈, 드래곤 타마고치, 무기 컬렉터, 쿠키 컬렉션, 보석 컬렉터, 플라워 가든 |
| 2025-10-27 | 각 기획서 17개 섹션 완전 작성 (개요, 시장분석, 메커니즘, 가챠, 수집, 성장, 전투, 랭킹, 아키텍처, UI/UX, 비용최적화, 수익화, 로드맵, KPI, 리스크, 참고문서, 승인이력) |
| 2025-10-27 | simplegachagames/INDEX.md 대대적 업데이트: 10/10 완료 상태, 게임별 핵심 특징 요약 추가 |
| 2025-10-27 | 루트 INDEX.md 통계 최종 업데이트 (총 278개+ 문서, simplegachagames/details/ 10개 추가) |
| 2025-10-27 | details/03_몬스터_마스터.md 상세 기획서 작성 완료 (합성 시스템 상세, 크로스 합성 도박, 하이브리드 몬스터) ⭐ |
| 2025-10-27 | simplegachagames/INDEX.md 업데이트 (4/10 완료, 몬스터 마스터 추가 - 합성 중독성 강조) |
| 2025-10-27 | 루트 INDEX.md 통계 업데이트 (총 272개+ 문서) |
| 2025-10-27 | **Task #23 완료**: maingameplans/details/ 10개 메인 게임 상세 기획서 병렬 업데이트 완료 (업데이트된 GAME_PLANNING_TEMPLATE.md 기반) ⭐⭐⭐ |
| 2025-10-27 | 10개 게임 동시 업데이트: 갓사장님, 농장왕, 펫카페, 우주정거장, 던전마스터, 레스토랑, 피시방, 유튜버, 병원, 호텔왕 |
| 2025-10-27 | 각 게임 기획서에 8개 Mermaid 사용자 플로우 다이어그램 추가 (전체 게임 플로우, 온보딩, 업그레이드, 스테이지, 프레스티지, 오프라인 수익, 인앱 결제, 일일 루프) |
| 2025-10-27 | 각 게임 기획서에 기술 아키텍처 섹션 5.1~5.5 추가 (전체 아키텍처, 기술 스택, API 엔드포인트, 데이터 모델, 보안 설계) |
| 2025-10-27 | 모든 게임 문서 버전 2.0.0으로 업그레이드 - 프로덕션 레디 상태 달성 (즉시 개발 착수 가능) |
| 2025-10-27 | maingameplans/INDEX.md 업데이트 이력 추가 (템플릿 업데이트 완료 기록) |
| 2025-10-28 | **Task #24 완료**: plans/details/entertainment/ 디렉토리 미완성 5개 파일 템플릿 수준으로 완성 (병렬 작업) ⭐⭐⭐ |
| 2025-10-28 | 5개 상세 기획서 동시 작성 완료: 별자리 운세 (2139줄), 이름 생성기 (1916줄), 퍼즐 게임 생성기 (2121줄), 칵테일 레시피 생성기 (1923줄), 영화드라마 추천기 (2073줄) |
| 2025-10-28 | 총 770줄 → 10,172줄 (13배 증가), entertainment 디렉토리 전체 완성 (10/10 파일, 총 19,903줄) |
| 2025-10-28 | 각 기획서에 섹션 4.4-4.6 추가: 상세 플로우 다이어그램 7-8개 (Mermaid), UI/UX 와이어프레임 10개 화면, 디자인 원칙 7개 |
| 2025-10-28 | GA4 이벤트 트래킹 코드 및 플랫폼별 결제 통합 코드 (토스페이/구글/애플) 추가, creative 템플릿 수준 달성 |
| 2025-10-28 | **Task #25 완료**: plans/details/health/ 디렉토리 10개 AI 건강 앱 기획서 전면 개선 (크리티컬 이슈 + 수익화 고도화) ⭐⭐⭐ |
| 2025-10-28 | **크리티컬 이슈 5개 해결**: 4.2 TensorFlow 호스팅 (Cloudflare R2), 4.3/4.7 Vision API → Gemini 2.5 Vision, 4.5 위기 상황 처리, 4.9 의료 면책 조항 |
| 2025-10-28 | **비용 절감**: 월 ₩107,500 → ₩0 (100% 절감, MAU 10K 기준) - Vision API ₩103,500 + TensorFlow 호스팅 ₩4,000 |
| 2025-10-28 | **수익화 고도화**: 10개 기획서 전체에 GA4 이벤트 150개 + eCPM/ARPU 예측 추가, 월 수익 ₩12.35M → ₩18.21M (47% 증가) |
| 2025-10-28 | **법적 안전성 확보**: 4.5/4.9 위기 상황 처리 (1393/129/109 긴급 연락처), 의료 면책 조항, 119 즉시 전화 기능 추가 |
| 2025-10-28 | **GA4 이벤트 설계**: 공통 8개 × 10 + 앱 특화 70개 + 전환 측정 이벤트 50개 = 총 150개 이벤트 정의 완료 |
| 2025-10-28 | **분석 리포트 2개 작성**: HEALTH_APPS_ANALYSIS_20251028.md (초기 분석), HEALTH_APPS_IMPROVEMENT_20251028.md (개선 완료) |
| 2025-10-28 | reports/README.md 업데이트 (8개 → 9개 리포트), 기획 품질 감사 카테고리에 health 개선 리포트 추가 |
| 2025-10-28 | **프로덕션 레디 달성**: 10개 health 앱 모두 즉시 개발 착수 가능 상태, ARPU ₩182 (업계 평균 대비 우수) |
| 2025-10-28 | maingameplans/details/02_FARM_KING.md 버전 3.0.0으로 업데이트 (템플릿 v3.0.0 적용: 2,447줄 → 845줄, 61% 축소) ⭐ |
| 2025-10-28 | **Task #26 완료**: maingameplans/ 템플릿 v3.0.0 작성 및 10개 메인 게임 기획서 간소화 (병렬 작업) ⭐⭐⭐ |
| 2025-10-28 | GAME_PLANNING_TEMPLATE.md v3.0.0: 1,669줄 → 850줄 (50% 축소), JavaScript → 표, Mermaid 8개 → 4개 |
| 2025-10-28 | 10개 게임 v2.0.0 → v3.0.0: 평균 54% 축소 (23,579줄 → 10,163줄), 코드 중심 → 기획 중심 전환 |
| 2025-10-28 | **Perplexity 분석 문서 2개 추가**: plans/AI_APP_PERPLEXITY_IDEAS.md, gameplans/GAME_PERPLEXITY_100_IDEAS.md |
| 2025-10-28 | AI 앱 100선 Perplexity 요약 (10개 카테고리, TOP 10 추천, 비용 최소화, 토스 정책) |
| 2025-10-28 | 게임 100선 Perplexity 요약 (하이퍼캐주얼 전략, 광고 레퍼런스, 수익 시뮬레이션) |
| 2025-10-28 | plans/INDEX.md 업데이트 (8개 → 9개), gameplans/INDEX.md 업데이트 (4개 → 5개) |
| 2025-10-28 | 루트 INDEX.md 통계 업데이트 (278개+ → 280개+) |

---

## 🔗 관련 링크

### 공식 문서
- [토스 앱인토스](https://toss.im/apps-in-toss)
- [토스 앱인토스 가이드](https://developers-apps-in-toss.toss.im/intro/overview.html)
- [토스 앱인토스 API Reference](https://developers-apps-in-toss.toss.im/api/overview.html)

### 디렉토리별 INDEX
- [memories/INDEX.md](memories/INDEX.md) - 핵심 메모리
- [development/INDEX.md](development/INDEX.md) - 기술 가이드
- [plans/INDEX.md](plans/INDEX.md) - AI 앱 기획
  - [plans/free/INDEX.md](plans/free/INDEX.md) - 무료/저비용 AI 아키텍처
- [gameplans/INDEX.md](gameplans/INDEX.md) - 미니 게임 기획
- [maingameplans/INDEX.md](maingameplans/INDEX.md) - 메인 게임 기획
- [gachagames/INDEX.md](gachagames/INDEX.md) - GACHA 게임 기획
- [simplegachagames/INDEX.md](simplegachagames/INDEX.md) - Simple GACHA 게임 기획 ⭐ NEW
- [docs/INDEX.md](docs/INDEX.md) - 프로젝트 요구사항
- [reports/README.md](reports/README.md) - 분석 보고서

---

**이 문서를 시작점으로 모든 프로젝트 문서에 접근할 수 있습니다!**
