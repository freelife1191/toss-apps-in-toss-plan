# gameplans/ 디렉토리 인덱스

> **목적**: 토스 앱인토스 게임 기획 및 수익화 전략 문서
> **사용 방법**: 캐주얼 게임 아이디어, 수익화 전략, 개발 가이드 참조

---

## 📋 문서 목록 (총 5개 + details/)

### 1️⃣ 게임 아이디어 & 포트폴리오

#### MINI_GAMES_100_IDEAS.md ⭐ 100개 게임 아이디어
**파일 경로**: `gameplans/MINI_GAMES_100_IDEAS.md`

**설명**: 100개 미니게임 아이디어 (7개 장르) + 프레임워크 분석

**주요 내용**:
- **퍼즐 게임 (25개)**: 핀 뽑기, 물 정렬, 주차 탈출, 숫자 던전 등
- **액션 게임 (20개)**: 화살 슈팅, 점프 마스터, 회피 게임 등
- **io 멀티플레이어 (10개)**: 지렁이 성장, 세포 키우기, 영역 차지 등
- **캐주얼 클리커 (20개)**: 케이크 키우기, 농장 경영, 광산 채굴 등
- **물리 게임 (15개)**: 공 떨어뜨리기, 다리 건설, 캐논 슈팅 등
- **리듬 게임 (5개)**: 리듬 탭, 타일 탭, 드럼 마스터 등
- **전략 게임 (5개)**: 타워 디펜스, 유닛 배치 등

**각 게임별 정보**:
- 게임 컨셉 및 핵심 메커니즘
- 개발 난이도 (쉬움/중간/어려움)
- 예상 개발 기간 (1-4주)
- 수익화 포텐셜
- 유사 참조 게임
- **⭐ 권장 프레임워크** (React Native SDK / WebView 게임 엔진) ← 2025-10-27 추가

**프레임워크 분석 요약** (2025-10-27 추가):
- **React Native SDK**: 77개 게임 (퍼즐, 캐주얼, 단순 액션, 전략)
- **WebView (Phaser.js/PixiJS)**: 23개 게임 (리듬 10개, 고속 io 6개, 복잡 물리 4개, 고성능 액션 2개)
- **토스 플랫폼 공식 지원**: WebView ✅, React Native ✅, Unity ✅, Flutter ❌
- **상세 분석**: [reports/GAME_FRAMEWORK_ANALYSIS_20251027.md](../reports/GAME_FRAMEWORK_ANALYSIS_20251027.md)

**참조 시점**:
- ✅ 게임 아이디어 검토 시
- ✅ 빠른 게임 개발 필요 시
- ✅ 장르별 게임 탐색 시
- ✅ 프레임워크 선택 시 (중요!)

---

#### GAME_PERPLEXITY_100_IDEAS.md ⭐ Perplexity 분석
**파일 경로**: `gameplans/GAME_PERPLEXITY_100_IDEAS.md`

**설명**: Perplexity AI로 생성한 하이퍼캐주얼 게임 100선 요약 및 시장 분석

**주요 내용**:
- **10개 카테고리**: 핀뽑기 퍼즐(15개), 정렬 퍼즐(10개), 주차 퍼즐(10개), 매치3 퍼즐(10개), 방치형 RPG(10개), 슈팅 액션(10개), 러너 게임(10개), 아케이드(10개), 시뮬레이션(5개), 기타(10개)
- **버섯커/라스트워 성공 요인**: 방치형 + 간편 조작, 보상형 광고 중심, 단순한 그래픽
- **하이퍼캐주얼 수익화 전략**: 보상형 광고 70-80%, 전면 광고 15-20%, 배너 광고 5%
- **광고 게임 레퍼런스**: 핀 마스터, 워터 소트, 파킹 잼, 로얄 매치, 버섯커, 라스트워
- **수익 시뮬레이션**: DAU 10,000명 기준 월 ₩510만원 (광고) + ₩500만원 (IAP) = ₩1,010만원
- **개발 우선순위 TOP 5**: 핀 마스터, 워터 소트 마스터, 크라우드 러너, 플래피 버드 클론, 2048

**참조 시점**:
- ✅ 광고 게임 트렌드 분석 시
- ✅ 하이퍼캐주얼 게임 수익화 전략 수립 시
- ✅ 경쟁 게임 레퍼런스 확인 시
- ✅ Perplexity 리서치 결과 참조 시

---

#### TOP_10_DETAILED_PLANS.md
**파일 경로**: `gameplans/TOP_10_DETAILED_PLANS.md`

**설명**: 우선순위 TOP 10 게임 상세 기획

**주요 내용**:
- 핀 뽑기 히어로 구출
- 물 정렬 컬러워터
- 주차 탈출 파킹마스터
- 숫자 던전 넘버타워
- 블록 탈출 슬라이드 퍼즐
- 화살 슈팅 애로우 러너
- 지렁이 성장 스네이크 배틀
- 케이크 키우기
- 공 떨어뜨리기
- 리듬 탭 비트마스터

**각 게임별 상세 섹션**:
- 게임 개요 및 스토리
- 핵심 게임플레이
- 스테이지 구성 (30-100 스테이지)
- 아이템 시스템
- 수익화 전략 (광고 + IAP)
- 기술 스택
- 개발 로드맵 (4-6주)

**참조 시점**:
- ✅ TOP 10 게임 개발 시
- ✅ 게임 메커니즘 참조 시
- ✅ 스테이지 설계 시

---

### 2️⃣ 게임 개발 전략

#### GAME_DEVELOPMENT_STRATEGY.md
**파일 경로**: `gameplans/GAME_DEVELOPMENT_STRATEGY.md`

**설명**: 게임 개발 베스트 프랙티스 및 아키텍처

**주요 내용**:
- **React Native 게임 개발**:
  - react-native-game-engine (게임 루프)
  - Matter.js (2D 물리 엔진)
  - react-native-reanimated (60fps 애니메이션)
- **웹 게임 개발**:
  - Phaser.js + React 통합
  - Canvas API 최적화
- **게임 아키텍처**:
  - Entity-Component-System (ECS)
  - 상태 관리 (Zustand)
  - 데이터 영속화 (AsyncStorage)
- **성능 최적화**:
  - 오브젝트 풀링
  - 스프라이트 시트
  - 메모리 관리
- **레벨 디자인**:
  - 난이도 곡선
  - 스테이지 생성 알고리즘

**참조 시점**:
- ✅ 게임 아키텍처 설계 시
- ✅ 성능 최적화 필요 시
- ✅ 레벨 디자인 시

---

### 3️⃣ 게임 수익화 전략

#### GAME_MONETIZATION_STRATEGY_ADVANCED.md ⭐ 필수
**파일 경로**: `gameplans/GAME_MONETIZATION_STRATEGY_ADVANCED.md`

**설명**: 게임 전용 고급 수익화 전략

**주요 내용**:
- **광고 수익화**:
  - 배너 광고 (게임 UI에 자연스럽게)
  - 전면 광고 (게임 오버, 레벨 클리어 후)
  - 보상형 광고 (힌트, 추가 목숨, 코인)
  - 목표 eCPM: ₩5,000-10,000 (게임이 일반 앱보다 높음)
- **인앱 결제**:
  - 코인 패키지 (₩1,100 / ₩5,500 / ₩11,000)
  - 프리미엄 기능 (광고 제거: ₩5,500)
  - 스테이지 잠금 해제
  - 스킨/캐릭터 판매
- **프리미엄 모델**:
  - 80% 무료 사용자 (광고 기반)
  - 5% 유료 전환 (게임이 일반 앱보다 높음)
- **게임 이코노미**:
  - 가상 화폐 설계
  - 밸런싱 전략
  - 리텐션 향상 (일일 보상, 미션)

**참조 시점**:
- ✅ 게임 수익화 설계 시 (필수)
- ✅ 광고 배치 전략 수립 시
- ✅ IAP 상품 설계 시
- ✅ 게임 이코노미 밸런싱 시

---

## 📂 details/ 서브디렉토리 (100/100 상세 기획 완료 ✅)

**경로**: `gameplans/details/`
**상태**: 100개 게임 기획서 작성 완료 (2025-10-27)

### 장르별 구조 및 완료 현황

```
details/
├── 01_puzzle/             (퍼즐 게임 25/25 ✅)
├── 02_action/             (액션 게임 20/20 ✅)
├── 03_io_multiplayer/     (io 멀티플레이어 10/10 ✅)
├── 04_casual_clicker/     (캐주얼 클리커 20/20 ✅)
├── 05_physics/            (물리 게임 15/15 ✅)
├── 06_rhythm/             (리듬 게임 5/5 ✅)
└── 07_strategy/           (전략 게임 5/5 ✅)
```

### 각 기획서 포함 항목 (10개 섹션)

1. **게임 개요**: 컨셉, 장르, 타겟
2. **핵심 메커니즘**: 게임플레이 루프
3. **스테이지 구성**: 30-100 레벨 설계
4. **아이템 시스템**: 코인, 파워업, 스킨
5. **게임 이코노미**: 가상 화폐, 밸런싱
6. **수익화 전략**: 광고 배치 + IAP
7. **기술 아키텍처**: 게임 엔진, 물리 엔진
8. **개발 로드맵**: 4-6주 MVP
9. **KPI**: DAU, 리텐션, ARPU
10. **리스크 관리**: 밸런싱, 성능

### details/ 탐색 방법

```bash
# 장르별 게임 확인
ls gameplans/details/01_puzzle/         # 퍼즐 게임
ls gameplans/details/02_action/         # 액션 게임
ls gameplans/details/04_casual_clicker/ # 클리커 게임

# 예시
cat gameplans/details/01_puzzle/001_핀뽑기_히어로구출.md
cat gameplans/details/04_casual_clicker/056_케이크키우기.md
```

---

## 🎯 사용 가이드

### 문서 우선순위 (게임 기획)

```
1순위: MINI_GAMES_100_IDEAS.md
       ↓ (아이디어 검토)
2순위: TOP_10_DETAILED_PLANS.md
       ↓ (우선순위 게임 확인)
3순위: details/장르/게임이름.md
       ↓ (구체적인 명세)
4순위: 전략 문서
       - GAME_MONETIZATION_STRATEGY_ADVANCED.md (수익화)
       - GAME_DEVELOPMENT_STRATEGY.md (개발)
```

### 새로운 게임 기획 프로세스

```
1. MINI_GAMES_100_IDEAS.md에서 장르/아이디어 선택
   ↓
2. TOP_10_DETAILED_PLANS.md에서 유사 게임 참조
   ↓
3. details/장르/게임이름.md 상세 기획 확인
   ↓
4. GAME_DEVELOPMENT_STRATEGY.md로 기술 스택 선택
   ↓
5. GAME_MONETIZATION_STRATEGY_ADVANCED.md로 수익화 설계
   ↓
6. development/APP_DEVELOPMENT_TIPS.md에서 게임 리소스 확인
   ↓
7. development/ 디렉토리에서 기술 구현 참조
```

---

## 📊 문서 카테고리별 분류

### 아이디어 & 포트폴리오
- MINI_GAMES_100_IDEAS.md (100개)
- GAME_PERPLEXITY_100_IDEAS.md (Perplexity 분석)
- TOP_10_DETAILED_PLANS.md (우선순위)

### 개발 전략
- GAME_DEVELOPMENT_STRATEGY.md (아키텍처, 성능)

### 수익화
- GAME_MONETIZATION_STRATEGY_ADVANCED.md (광고, IAP, 이코노미)

### 상세 기획
- details/ (100개 상세 명세, 장르별 분류)

---

## 🎮 게임 개발 참고 리소스

### 게임 엔진 & 라이브러리
- **React Native**: react-native-game-engine + Matter.js
- **웹**: Phaser.js + React

### 게임 에셋 (development/APP_DEVELOPMENT_TIPS.md 참조)
- **그래픽**: Unity Asset Store, Kenney.nl, OpenGameArt
- **사운드**: Pixabay, Freesound, GameSounds
- **UI**: Flaticon, Icons8

### 참조 게임
- **광고 게임 모티브**: 핀 뽑기, 물 정렬, 주차 탈출 등
- **Steam 참조**: "Arrow a Row", "YEAH! YOU WANT THOSE GAMES"

---

## 🔗 관련 디렉토리

- **memories/**: 토스 플랫폼 핵심 지식
- **development/**: 기술 스택 및 구현 가이드
  - APP_DEVELOPMENT_TIPS.md (게임 리소스 섹션)
- **plans/**: AI 앱 기획 (게임 외 앱)
- **docs/**: 프로젝트 요구사항

---

## 🎯 게임 vs 일반 앱 차이점

| 항목 | 일반 앱 | 게임 |
|------|---------|------|
| **개발 기간** | 2-4주 | 4-6주 |
| **광고 eCPM** | ₩3,000-5,000 | ₩5,000-10,000 |
| **유료 전환율** | 3% | 5% |
| **리텐션 (D7)** | 40% | 30% (경쟁 치열) |
| **수익 모델** | 광고 + 프리미엄 구독 | 광고 + IAP (코인, 스킨) |
| **주요 기술** | React Native, Next.js | Game Engine, Physics |

---

## 📝 업데이트 이력

| 날짜 | 내용 |
|------|------|
| 2025-10-27 | INDEX.md 생성, 문서 구조 정리 |
| 2025-10-27 | MINI_GAMES_100_IDEAS.md에 프레임워크 분석 추가 (React Native 77개, WebView 23개) |
| 2025-10-27 | 프레임워크 선택 가이드 추가, reports/ 보고서 링크 추가 |
| 2025-10-27 | ✅ **100개 게임 상세 기획서 작성 완료** (details/ 디렉토리 100/100) |
| 2025-10-28 | GAME_PERPLEXITY_100_IDEAS.md 추가 (Perplexity 분석, 하이퍼캐주얼 게임 전략, 광고 게임 레퍼런스) |

---

**[← 메인 INDEX로 돌아가기](../INDEX.md)**
