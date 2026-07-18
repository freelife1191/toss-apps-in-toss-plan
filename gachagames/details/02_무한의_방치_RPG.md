# 무한의 방치 RPG 상세 기획서

> **작성일**: 2025-10-27
> **게임 ID**: game_002
> **버전**: 1.0
> **참조**: gachagames/GACHA_GAME_STRATEGY.md, gachagames/GACHA_GAMES_10_IDEAS.md

---

## 📋 목차
1. [개요](#1-개요)
2. [시장 분석](#2-시장-분석)
3. [핵심 메커니즘](#3-핵심-메커니즘)
4. [가챠 시스템 상세 설계](#4-가챠-시스템-상세-설계)
5. [게임 시스템 아키텍처](#5-게임-시스템-아키텍처)
6. [데이터 모델](#6-데이터-모델)
7. [UI/UX 설계](#7-uiux-설계)
8. [비용 최적화 전략](#8-비용-최적화-전략)
9. [수익화 전략](#9-수익화-전략)
10. [개발 로드맵](#10-개발-로드맵)
11. [KPI 및 성공 지표](#11-kpi-및-성공-지표)
12. [리스크 및 대응 방안](#12-리스크-및-대응-방안)

---

## 1. 개요

### 1.1 게임 정보

**기본 정보:**
- **name**: 무한의 방치 RPG
- **nameEn**: Idle Gacha RPG
- **genre**: 방치형 수집 RPG
- **subGenre**: 가챠 + 자동 사냥
- **concept**: 오프라인 중에도 자동으로 성장하는 영웅 수집 RPG

**타겟:**
- **gender**: all
- **ageRange**: 25~40세
- **persona**: 바쁜 직장인, 시간 투자 부담 없는 게임 선호

**플랫폼:**
- **primary**: Toss Apps-in-Toss
- **type**: React Native (WebView)
- **os**: Android 7.0+, iOS 16.0+

**기타:**
- **sessionDuration**: 5분 (자동 진행 확인만)
- **complexity**: low

### 1.2 핵심 가치 제안 (Value Proposition)
- **플레이어에게 제공하는 가치**:
  1. **시간 부담 없음**: 오프라인 8시간 자동 사냥, 바쁜 직장인 최적화
  2. **빠른 성장**: 방치 보상으로 빠르게 캐릭터 육성 가능
  3. **수집의 재미**: 100+ 영웅 수집 + 직업별 특화 시스템

- **경쟁 게임과의 차별점**:
  1. **낮은 천장**: 100연 천장 (원신보다 높지만 방치형 중 낮음)
  2. **구독 모델 강화**: 월 ₩5,900 구독으로 오프라인 시간 24시간
  3. **F2P 친화적**: 무료 유저도 3개월이면 천장 1회 도달 가능

### 1.3 게임 플로우 (High-Level)
```
[앱 진입]
  ↓
[토스 로그인]
  ↓
[튜토리얼] (최초 1회) - 자동 사냥 시스템 설명
  ↓
[메인 화면]
  ├─ [자동 사냥] → [오프라인 보상 수령] → [캐릭터 성장]
  ├─ [가챠] → [영웅/펫 획득] → [인벤토리]
  ├─ [컬렉션] → [영웅 도감 확인]
  ├─ [상점] → [결제] (구독 모델 강조)
  └─ [커뮤니티] (랭킹, 친구, 보스 레이드)
```

---

## 2. 시장 분석

### 2.1 경쟁 게임 분석

#### 경쟁작 1: 방치형 히어로즈

**name**: 방치형 히어로즈

**strengths (강점):**
- 단순한 조작으로 진입 장벽 낮음
- 오프라인 보상 시스템 우수
- 무료 유저도 즐길 수 있는 밸런스

**weaknesses (약점):**
- 가챠 확률이 너무 낮음 (5성 1%)
- 천장 시스템 없음 (운에 의존)
- 컨텐츠 업데이트 느림

**monetization**: 가챠 + VIP 시스템
**mau**: 약 50,000명 (추정)
**revenue**: 월 ₩5,000만 (추정)

#### 경쟁작 2: AFK 아레나

**name**: AFK Arena

**strengths (강점):**
- 글로벌 성공 사례 (월 $10M+)
- 우수한 그래픽 및 UI/UX
- 다양한 컨텐츠 (PvP, 길드 전쟁 등)

**weaknesses (약점):**
- 초반 성장 후 정체 (Pay-to-Win 압박)
- 과금 압박이 강함 (무료 유저 어려움)
- 복잡한 시스템 (진입 장벽)

**monetization**: 가챠 + 배틀패스 + VIP
**mau**: 500만+ (글로벌)
**revenue**: 월 $10M~$15M

### 2.2 시장 기회
- **미충족 니즈**:
  1. **한국 직장인 타겟**: 국내 방치형 게임 중 토스 플랫폼 통합은 전무
  2. **공정한 천장 시스템**: 경쟁작 대부분 천장 없음, 우리는 100연 천장 제공
  3. **구독 모델**: 월간 패스보다 구독 모델이 안정적 수익 창출

- **타겟 시장 규모**:
  - 국내: 방치형 RPG 시장 약 ₩1,000억 (연간)
  - 글로벌: 방치형 게임 시장 $3B (2024년)

### 2.3 차별화 전략
| 요소 | 경쟁작 평균 | 우리 게임 | 차별점 |
|------|-----------|---------|-------|
| Pity 천장 | 없음 또는 150연 | 100연 | 낮은 천장 |
| 오프라인 시간 | 12시간 | 8시간 (무료) / 24시간 (구독) | 구독 모델 강화 |
| 5성 기본 확률 | 1% | 2% | 2배 높은 확률 |
| 구독 가격 | ₩9,900 | ₩5,900 | 저렴한 구독 |
| F2P 천장 도달 | 불가능 | 3개월 | F2P 친화적 |

---

## 3. 핵심 메커니즘

### 3.1 코어 루프 (Core Loop)
```
[자동 사냥 시작]
  ↓
[오프라인 8시간 진행]
  ↓
[보상 수령] (골드, 경험치, 장비)
  ↓
[캐릭터 레벨업]
  ↓
[더 높은 스테이지 도전]
  ↓
[가챠로 새 영웅 획득]
  ↓
[다시 자동 사냥]
```

### 3.2 메타 루프 (Meta Loop)
```
[일일 퀘스트] (보석 100개)
  ↓
[주간 보스 레이드] (진화석 획득)
  ↓
[월간 랭킹] (최고 스테이지 경쟁)
  ↓
[시즌 리바스] (환생 후 영구 스탯 증가)
```

### 3.3 상세 사용자 플로우 다이어그램

#### 3.3.1 전체 방치형 게임 플로우

```mermaid
graph TD
    A[앱 시작] --> B{로그인 상태?}
    B -->|아니오| C[토스 로그인]
    B -->|예| D[메인 화면]
    C --> D
    D --> E{신규 유저?}
    E -->|Yes| F[튜토리얼]
    E -->|No| G{오프라인 보상}
    F --> H[튜토리얼 10연차]
    H --> I[첫 6성 획득]
    I --> G
    G --> J[오프라인 보상 수령]
    J --> K[메인 화면 표시]
    K --> L{사용자 액션}
    L --> M[가챠]
    L --> N[인벤토리]
    L --> O[자동 사냥 확인]
    L --> P[육성]
    L --> Q[상점]
    L --> R[커뮤니티]
    M --> S[가챠 실행]
    S --> T[영웅/펫 획득]
    T --> N
    N --> U[아이템 관리]
    U --> P
    P --> V[영웅 강화]
    V --> O
    O --> W{오프라인 시간}
    W -->|충분| J
    W -->|부족| X[계속 대기]
    Q --> Y{결제 or 광고}
    Y --> Z[재화 획득]
    Z --> M
```

#### 3.3.2 가챠 실행 플로우 (Pity 시스템 포함)

```mermaid
graph TD
    A[가챠 화면] --> B[배너 선택]
    B --> C{재화 확인}
    C -->|부족| D[재화 부족 안내]
    D --> E{충전 방법}
    E -->|광고| F[보상형 광고 3회]
    E -->|결제| G[보석 구매]
    E -->|퀘스트| H[일일/주간 퀘스트]
    F --> I[보석 획득]
    G --> I
    H --> I
    C -->|충분| J{뽑기 횟수 선택}
    I --> J
    J -->|1회| K[단일 뽑기]
    J -->|10회| L[10연차]
    K --> M[Pity 카운터 조회]
    L --> M
    M --> N{Pity 상태}
    N -->|80-99회| O[Soft Pity 확률 증가]
    N -->|100회| P[Hard Pity 확정]
    N -->|0-79회| Q[기본 확률]
    O --> R[랜덤 추첨]
    P --> S[6성 확정 지급]
    Q --> R
    R --> T{결과}
    T -->|6성| U[Pity 리셋]
    T -->|5성 이하| V[Pity +1]
    U --> W[가챠 애니메이션]
    V --> W
    S --> W
    W --> X[결과 표시]
    X --> Y{픽업 캐릭터?}
    Y -->|Yes| Z[픽업 성공]
    Y -->|No| AA[픽업 실패 카운트]
    AA --> AB{2회 실패?}
    AB -->|Yes| AC[다음 6성 픽업 확정]
    AB -->|No| AD[가챠 히스토리 저장]
    Z --> AD
    AC --> AD
    AD --> AE[인벤토리 추가]
    AE --> AF{계속 뽑기?}
    AF -->|Yes| J
    AF -->|No| AG[메인 화면]
```

#### 3.3.3 영웅 육성 플로우

```mermaid
graph TD
    A[영웅 선택] --> B[육성 옵션]
    B --> C[레벨업]
    B --> D[진화/각성]
    B --> E[장비 장착]
    B --> F[팀 편성]
    C --> G{경험치 아이템}
    G -->|있음| H[레벨업 실행]
    G -->|없음| I[자동 사냥으로 경험치 획득]
    H --> J[스탯 증가]
    I --> J
    D --> K{진화 재료 확인}
    K -->|부족| L[주간 던전]
    K -->|충분| M[진화 실행]
    L --> N[진화석 획득]
    N --> M
    M --> O[레벨 캡 증가]
    O --> P{각성 가능?}
    P -->|Yes| Q[중복 영웅 필요]
    P -->|No| R[육성 완료]
    Q --> S{중복 보유?}
    S -->|Yes| T[각성 실행]
    S -->|No| U[가챠 필요]
    T --> V[특수 스킬 해금]
    V --> R
    E --> W[장비 선택]
    W --> X[장비 장착]
    X --> R
    F --> Y[5명 팀 구성]
    Y --> Z[전투력 확인]
    Z --> R
```

#### 3.3.4 자동 사냥 실행 플로우

```mermaid
graph TD
    A[메인 화면] --> B[자동 사냥 시작]
    B --> C[스테이지 선택]
    C --> D{스테이지 해금?}
    D -->|잠금| E[이전 스테이지 완료 필요]
    D -->|해금| F[팀 자동 배치]
    F --> G[자동 사냥 시작]
    G --> H{앱 상태}
    H -->|포그라운드| I[실시간 진행 표시]
    H -->|백그라운드| J[오프라인 진행]
    I --> K{시간 경과}
    J --> K
    K --> L{최대 오프라인 시간?}
    L -->|무료 8시간| M[8시간 후 정지]
    L -->|구독 24시간| N[24시간 후 정지]
    M --> O[앱 재진입]
    N --> O
    O --> P[오프라인 보상 팝업]
    P --> Q{광고 2배 제안}
    Q -->|수락| R[보상형 광고]
    Q -->|거절| S[보상 수령]
    R --> T[2배 보상 지급]
    T --> U[골드/경험치/장비 획득]
    S --> U
    U --> V{구독 유도 팝업}
    V -->|관심| W[구독 화면]
    V -->|닫기| X[메인 화면]
    W --> Y{구독 결제}
    Y -->|완료| Z[오프라인 24시간 해금]
    Y -->|취소| X
    Z --> X
```

#### 3.3.5 리바스 (환생) 플로우

```mermaid
graph TD
    A[메인 화면] --> B[리바스 버튼]
    B --> C{리바스 조건}
    C -->|미달성| D[스테이지 200 필요]
    C -->|달성| E[리바스 안내]
    E --> F[리바스 보상 확인]
    F --> G[영구 스탯 보너스]
    G --> H[리바스 포인트 획득]
    H --> I{리바스 실행?}
    I -->|취소| J[메인 화면]
    I -->|확인| K[모든 진행 리셋]
    K --> L[영웅/장비 유지]
    L --> M[스테이지 1부터 재시작]
    M --> N[영구 스탯 적용]
    N --> O[빠른 성장]
    O --> P[더 높은 스테이지 도달]
    P --> Q{다음 리바스 목표}
    Q --> R[스테이지 400]
```

#### 3.3.6 PvP 플로우 (비동기)

```mermaid
graph TD
    A[PvP 화면] --> B[방어 팀 설정]
    B --> C[공격 대상 선택]
    C --> D[랭킹 리스트 표시]
    D --> E[상대 선택]
    E --> F{티켓 확인}
    F -->|부족| G{티켓 획득}
    G -->|대기| H[시간 충전]
    G -->|광고| I[보상형 광고]
    G -->|결제| J[티켓 구매]
    H --> K[티켓 충족]
    I --> K
    J --> K
    F -->|충분| L[상대 정보 확인]
    K --> L
    L --> M[전투 시작]
    M --> N[AI 상대와 자동 전투]
    N --> O{전투 결과}
    O -->|승리| P[랭킹 포인트 상승]
    O -->|패배| Q[랭킹 포인트 소폭 하락]
    P --> R[보상 지급]
    Q --> S[참여 보상]
    R --> T[랭킹 업데이트]
    S --> T
    T --> U{계속 도전?}
    U -->|Yes| C
    U -->|No| V[메인 화면]
```

#### 3.3.7 이벤트 참여 플로우

```mermaid
graph TD
    A[이벤트 배너] --> B[이벤트 종류]
    B --> C[한정 배너 가챠]
    B --> D[이벤트 던전]
    B --> E[로그인 보상]
    B --> F[미션 이벤트]
    C --> G[한정 영웅 픽업]
    G --> H{천장 카운트}
    H --> I[가챠 실행]
    I --> J[한정 영웅 획득]
    D --> K[이벤트 스테이지 입장]
    K --> L[특별 재료 획득]
    L --> M[이벤트 상점 교환]
    E --> N[7일 연속 출석]
    N --> O[누적 보상]
    O --> P[최종일 6성 선택권]
    F --> Q[미션 목록]
    Q --> R[미션 수행]
    R --> S[미션 보상]
    S --> T[이벤트 포인트 누적]
    T --> U{마일스톤 보상}
    U --> V[단계별 보상 수령]
    V --> W[이벤트 종료 대기]
    J --> W
    M --> W
    P --> W
```

#### 3.3.8 컬렉션 달성 플로우

```mermaid
graph TD
    A[컬렉션 화면] --> B[도감 확인]
    B --> C{수집률}
    C --> D[영웅 도감]
    C --> E[펫 도감]
    C --> F[장비 도감]
    D --> G{완성도}
    E --> G
    F --> G
    G --> H[단계별 보상]
    H --> I[10% 달성]
    H --> J[25% 달성]
    H --> K[50% 달성]
    H --> L[75% 달성]
    H --> M[100% 완성]
    I --> N[보상 수령]
    J --> N
    K --> N
    L --> N
    M --> O[특별 칭호 + 보석]
    O --> P[공유 기능]
    P --> Q{SNS 공유}
    Q -->|Yes| R[토스 피드 공유]
    Q -->|No| S[도감 화면]
    R --> T[공유 보상]
    T --> S
    N --> S
```

### 3.4 세컨더리 루프 설계

#### 일일 루프 (Daily Loop)
```
로그인 보상
  ↓
오프라인 보상 수령
  ↓
일일 퀘스트 수행 (3-5개)
  ↓
보상 획득 (보석, 가챠권)
  ↓
출석 체크
  ↓
상점 일일 특가 확인
```

**목표**: 매일 5-10분 플레이 유도, 습관 형성

#### 주간 루프 (Weekly Loop)
```
주간 미션 (7일 진행)
  ↓
주간 보스 도전 (주 3회)
  ↓
PvP 시즌 랭킹 참여
  ↓
길드 활동 (협력 레이드)
  ↓
주간 보상 수령
```

**목표**: 중장기 목표 제공, 커뮤니티 참여

#### 월간 루프 (Monthly Loop)
```
배틀 패스 진행
  ↓
시즌 랭킹 경쟁
  ↓
월간 이벤트 참여
  ↓
신규 영웅 업데이트
  ↓
시즌 종료 보상
```

**목표**: 장기 리텐션, 과금 유도

### 3.5 진행 (Progression) 시스템
1. **단기 목표** (1~3일):
   - 튜토리얼 완료 후 첫 10연차
   - 스테이지 50 돌파 (첫 보스 클리어)
   - 첫 6성 영웅 획득

2. **중기 목표** (1주~1개월):
   - 스테이지 200 돌파 (중급 던전 해금)
   - 팀 5명 6성 영웅 구성
   - 첫 리바스 (환생) 달성

3. **장기 목표** (1개월 이상):
   - 스테이지 500+ (엔드 컨텐츠)
   - 전 영웅 수집 (100+ 영웅)
   - 랭킹 TOP 100 진입

---

## 4. 가챠 시스템 상세 설계

### 4.1 가챠 타입

#### Type A: 영웅 가챠

**이름**: 영웅 픽업 가챠

**기본 확률:**
- **rarity6**: 2% (6성) - 경쟁작보다 2배 높음
- **rarity5**: 8% (5성)
- **rarity4**: 20% (4성)
- **rarity3**: 70% (3성)

**Pity 시스템:**
- **softPityStart**: 80 (Soft Pity 시작)
- **softPityIncrease**: 5% (매회 5% 증가)
- **hardPity**: 100 (Hard Pity, 100연)
- **carryOver**: true (배너 간 이월)

**픽업 시스템:**
- **featuredRate**: 50% (픽업 확률)
- **guaranteed**:
  - enabled: true
  - afterFails: 2 (2회 실패 시 확정)

**비용:**
- **gems**: 200개
- **ticket**: 1장

#### Type B: 펫 가챠
- **name**: 펫 가챠
**rates**:
- **rarity6**: 0.03,  // 3% (영웅보다 높음)
- **rarity5**: 0.12,  // 12%
- **rarity4**: 0.25,  // 25%
- **rarity3**: 0.60   // 60%
**pity**:
- **softPityStart**: 60
- **hardPity**: 80   // 영웅보다 낮은 천장
**cost**:
- **gems**: 150,     // 영웅보다 저렴
- **ticket**: 1
**petBonuses**:
- **goldBonus**: 10~50%
- **expBonus**: 10~30%
- **autoSkill**: passive

#### Type C: 장비 가챠
- **name**: 장비 가챠
**rates**:
- **legendary**: 0.05,  // 5%
- **epic**: 0.15,       // 15%
- **rare**: 0.30,       // 30%
- **common**: 0.50      // 50%
**pity**:
- **hardPity**: 50   // 매우 낮은 천장
**cost**:
- **gems**: 100
**enhancement**:
- **maxLevel**: 10
- **materials**: duplicates + gold

### 4.2 Pity 시스템 구현

#### 데이터 구조
- **userId**: string
- **gachaType**: hero | pet | equipment
- **pullCount**: number;          // 현재 뽑기 횟수
- **pity6StarCount**: number;     // 6성 뽑은 후 카운트
- **lastFeaturedFail**: number;   // 픽업 실패 카운트
- **guaranteedNext**: boolean;    // 다음 픽업 확정 여부
- **currentBanner**: string;      // 현재 배너 ID
- **lastPullTimestamp**: number;  // 마지막 뽑기 시간
- **pullHistory**: GachaPull[];   // 최근 100회 기록
- **pullId**: string
- **timestamp**: number
- **bannerId**: string
- **itemId**: string
- **rarity**: number
- **isFeatured**: boolean
- **isPity**: boolean

#### 가챠 실행 로직

**함수 이름**: calculateGachaRate
**파라미터**: state: UserGachaState

**흐름**:
1. 사용자 Pity 상태 로드
2. 재화 차감
3. 가챠 실행
4. 확률 계산
5. 랜덤 추첨
6. 상태 저장
7. 아이템 지급
8. GA4 이벤트 트래킹

### 4.3 아이템 풀 설계

#### 영웅 풀
- **warrior**: { count: 25, description: 높은 방어력과 HP }
- **mage**: { count: 25, description: 강력한 마법 공격 }
- **archer**: { count: 25, description: 원거리 공격과 회피 }
- **healer**: { count: 25, description: 팀 회복 및 버프 }

#### 펫 풀

**펫 풀 구성**:

**6성 펫**:
- pet_001: 골든 드래곤 (골드 +50%, 경험치 +30%)
- pet_002: 크리스탈 유니콘 (공격 +20%, 치명타율 +15%)

**5성 펫**: 20종
- pet_101: 불사조 (골드 +30%, 경험치 +20%)

**4성 펫**: 30종
- pet_201: 늑대 (골드 +15%, 경험치 +10%)

**3성 펫**: 50종
- pet_301: 토끼 (골드 +5%, 경험치 +5%)



### 4.4 천장 이월 시스템

**함수 이름**: switchBanner
**파라미터**: userId: string, newBannerId: string
**타입**: 비동기 함수

### 4.5 한국형 시스템 (선택 사항)

> ⚠️ **중요**: 일본은 컴플리트 가챠 금지 (景品表示法). 글로벌 진출 시 주의 필요.

#### 4.5.1 합성 시스템 (Synthesis)

**합성 시스템 (Synthesis)**:

**설명**: 동일 등급 여러 개 조합하여 상위 등급 시도

**재료**:
- 같은 등급 영웅 3명
- 합성석 10개
- 골드 500,000

**성공 확률**: 15%

**결과**:
- **성공 시**: 상위 등급 영웅 획득
- **실패 시**: 재료 소실, 합성석 30% 반환

**예시 (5성 → 6성 합성)**:
- 재료: 5성 영웅 3명 + 합성석 10개 + 골드 500,000
- 성공률: 15%
- 실패 시: 5성 영웅 3명 소실, 합성석 3개 반환



**함수 이름**: synthesizeHeroes (영웅 합성)

**파라미터**:
- userId: 사용자 ID
- materials: 합성 재료 배열

**흐름**:
1. 재료 검증 (validateMaterials)
2. 재료 차감 (deductMaterials)
3. 합성 시도 (랜덤 확률 체크)
4. 성공 시:
   - 상위 등급 영웅 지급
   - 성공 이벤트 트래킹
5. 실패 시:
   - 합성석 30% 반환 (보상)
   - 실패 이벤트 트래킹

**결과**: SynthesisResult (성공/실패 + 보상)

```

#### 4.5.2 진화/각성 시스템 (Evolution/Awakening)

**진화/각성 시스템 (Evolution/Awakening)**:

**설명**: 영웅의 최대 레벨 달성 후 진화석으로 상위 단계 상승

**요구사항**:
- 최대 레벨 달성 필수
- 진화석
- 동일 영웅 (각성 시 필요)

**진화 단계**:
- **0단계 (기본)**: 최대 레벨 50
- **1단계 (진화 1)**: 최대 레벨 60, 스탯 +20%
- **2단계 (진화 2)**: 최대 레벨 70, 스탯 +40%
- **3단계 (각성)**: 최대 레벨 80, 스탯 +60%, 새 스킬 해금

**각성 (6성 이상)**:
- 최소 등급: 6성
- 요구사항: 각성석 50개 + 동일 영웅 2명
- 보너스: 패시브 스킬 + 시각 효과


  // 진화 단계
  stages: [
    { stage: 0, name: '기본', maxLevel: 50 },
    { stage: 1, name: '진화 1단계', maxLevel: 60, statBonus: 20 },
    { stage: 2, name: '진화 2단계', maxLevel: 70, statBonus: 40 },
    { stage: 3, name: '각성', maxLevel: 80, statBonus: 60, newSkill: true }
  ];

  // 각성 (6성 이상)
  awakening: {
    minGrade: 6,
    requirements: {
      awakeningStone: 50,
      duplicateHero: 2    // 동일 영웅 2명 (가챠 유도!)
    },
    bonus: 'passive_skill + visual_glow_effect'
  };
}


**함수 이름**: evolveHero (영웅 진화)

**파라미터**:
- userId: 사용자 ID
- heroId: 영웅 ID

**흐름**:
1. 영웅 정보 로드
2. 최대 레벨 달성 여부 검증
3. 진화 재료 차감
4. 진화 적용:
   - 진화 단계 +1
   - 스탯 20% 증가
   - 최대 레벨 +10
5. 각성 단계(3단계)인 경우:
   - 새로운 스킬 해금
6. 영웅 정보 저장

**결과**: EvolutionResult (진화된 영웅 정보)

```

### 4.6 F2P 밸런스 전략 (필수)

#### 4.6.1 사용자 등급 분류
| 등급 | 비율 | 월 평균 과금 | 특징 | 수익 기여도 | 설계 목표 |
|------|------|--------------|------|-------------|-----------|
| **F2P** | 70% | ₩0 | 광고 시청, 무료 재화만 사용 | 15% (광고) | 3개월이면 천장 도달 가능 |
| **Minnow** | 20% | ₩5,000-₩10,000 | 월간 패스, 소액 팩 구매 | 25% | 구독 모델 전환 (₩5,900) |
| **Dolphin** | 7% | ₩50,000-₩100,000 | 구독 + 정기 과금 | 35% | VIP 시스템으로 이탈 방지 |
| **Whale** | 3% | ₩300,000+ | 무제한 과금, VIP 유저 | 25% | 특별 대우 (확률은 동일) |

#### 4.6.2 F2P 유저 경험 설계
- **dailyGems**: 150,               // 일일 출석 50 + 미션 100
- **dailyAdGems**: 50 * 3,          // 광고 시청 (3회)
- **dailyMissionGems**: 100,        // 일일 미션
- **monthlyFreeGems**: 150 * 30 + 150 * 3, // 약 4950 보석
- **monthlyFreePulls**: 25,         // 월 25회
- **monthsToHardPity**: 3,          // 3개월 플레이 시 천장 1회 도달 (F2P)
- **principles**: [

#### 4.6.3 Minnow 전환 전략
**starterPack**:
- **price**: 990,                 // 최저가
- **gems**: 1000
- **bonus**: 6성 영웅 선택권 (3종 중 1)
- **firstTimeOnly**: true
**dailyDeal**:
- **price**: 1200
- **gems**: 150
- **duration**: 매일 150개씩 30일
- **totalValue**: 4500,           // 4500개 (3.75배 가치)
- **resetTime**: 00:00 KST
**monthlySubscription**:
- **price**: 5900
- **benefits**: [
- **targetSegment**: minnow → dolphin 전환 핵심 상품

#### 4.6.4 Dolphin/Whale 유지 전략
**vipSystem**:
**level1**:
- **spent**: 50000
- **benefits**: [일일 가챠 1회 무료, 전용 아바타 프레임]
**level2**:
- **spent**: 100000
- **benefits**: [일일 가챠 2회 무료, 거래소 수수료 면제]
**level3**:
- **spent**: 300000
- **benefits**: [주간 6성 확정 1회, VIP 전용 이벤트, 1:1 CS]
**subscriptionModel**:
- **price**: 5900,                // 월 ₩5,900
- **benefits**: [
- **targetARPU**: 50000           // Dolphin 유저 목표 ARPU
**whaleService**:
**exclusiveContent**:
- **limitedBanners**: 한정 영웅 선행 뽑기
- **exclusiveSkins**: VIP 전용 스킨
- **prioritySupport**: 1:1 전담 CS
**communityStatus**:
- **badge**: VIP 뱃지
- **title**: 특별 칭호 (전설의 소환사)
- **rankingRewards**: 랭킹 1위 보상 (월 ₩100,000 상당)
- **balanceRule**: Whale도 확률은 동일, 단지 시도 횟수가 많을 뿐

---

## 5. 게임 시스템 아키텍처

### 5.1 기술 스택

**frontend**:
- **framework**: React Native (Expo)
- **language**: TypeScript
- **stateManagement**: Zustand
- **navigation**: React Navigation
- **animation**: Lottie + react-native-reanimated
- **ui**: React Native Paper
**backend**:
- **serverless**: Cloudflare Workers
- **database**: Cloudflare D1 (SQLite)
- **storage**: Cloudflare R2
- **auth**: Firebase Auth + 토스 로그인
- **cache**: Cloudflare KV
**monetization**:
- **ads**: Google AdMob
- **analytics**: GA4 + Firebase Analytics
**payment**:
- **web**: 토스페이
- **android**: Google Play Billing
- **ios**: Apple IAP
**devTools**:
- **versionControl**: Git + GitHub
- **ci_cd**: EAS Build + Cloudflare Pages
- **monitoring**: Sentry
- **testing**: Jest + React Native Testing Library

### 5.2 시스템 아키텍처 다이어그램

```
┌─────────────────────────────────────────────────────────┐
│                   Toss Apps-in-Toss                     │
│                  (React Native WebView)                 │
└─────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────┐
│                    React Native App                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  UI Layer    │  │ State (Zustand)│ │ Navigation   │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│  ┌──────────────────────────────────────────────────┐  │
│  │  Business Logic (자동 사냥, 가챠, 리바스 등)       │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────┐
│              Cloudflare Workers (API)                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ Gacha API    │  │ Idle API     │  │ Payment API  │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────┐
│                   Cloudflare D1 (DB)                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  users       │  │ idle_progress│  │ user_heroes  │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘

External Services:
├─ Firebase Auth (로그인)
├─ 토스 API (결제, 메시지)
├─ AdMob (광고)
└─ GA4 (분석)
```

### 5.3 API 엔드포인트 설계


**API 엔드포인트**:

**인증**:
- `POST /api/auth/login`
  - Request: { tossUserKey: string }
  - Response: { userId: string, token: string }

**자동 사냥**:
- `GET /api/idle/claim`
  - Request: { userId: string }
  - Response: { offlineTime: number, rewards: { gold, exp, items } }

- `POST /api/idle/start`
  - Request: { userId: string, stage: number }
  - Response: { success: boolean, startTime: number }

**가챠**:
- `POST /api/gacha/pull`
  - Request: { userId, gachaType, count }
  - Response: { results: GachaResult[], newState: UserGachaState }

- `GET /api/gacha/state`
  - Request: { userId, gachaType }
  - Response: UserGachaState

**인벤토리**:
- `GET /api/inventory/:userId`
  - Response: { heroes: Hero[], pets: Pet[], items: Item[] }

**결제**:
- `POST /api/payment/purchase`
  - Request: { userId, packageId }
  - Response: { orderId, paymentUrl }

- `POST /api/payment/confirm`
  - Request: { orderId, paymentKey }
  - Response: { success, items: GrantedItem[] }

**구독**:
- `POST /api/subscription/subscribe`
  - Request: { userId, planId }
  - Response: { success, expireAt }

- `GET /api/subscription/status`
  - Request: { userId }
  - Response: { isActive, expireAt }


---

## 6. 데이터 모델

### 6.1 데이터베이스 스키마 (Cloudflare D1)

#### users 테이블

**테이블**: users

**필드**:
- user_id TEXT PRIMARY KEY
- toss_user_key TEXT UNIQUE
- username TEXT
- email TEXT

_재화_
- gems INTEGER DEFAULT 0
- gold INTEGER DEFAULT 0
- gacha_tickets INTEGER DEFAULT 0

_구독_
- is_subscribed BOOLEAN DEFAULT FALSE
- subscription_expire_at INTEGER
- subscription_plan TEXT

_메타_
- vip_level INTEGER DEFAULT 0
- total_spent INTEGER DEFAULT 0

_통계_
- total_login_days INTEGER DEFAULT 0
- last_login_at INTEGER
- created_at INTEGER NOT NULL
- updated_at INTEGER NOT NULL

#### idle_progress 테이블

**테이블**: idle_progress

**필드**:
- id INTEGER PRIMARY KEY AUTOINCREMENT
- user_id TEXT NOT NULL UNIQUE

_자동 사냥 상태_
- current_stage INTEGER DEFAULT 1
- idle_start_time INTEGER
- last_claim_time INTEGER

_오프라인 시간 제한_
- max_offline_hours INTEGER DEFAULT 8, -- 무료: 8시간, 구독: 24시간

_리바스 (환생)_
- rebirth_count INTEGER DEFAULT 0
- rebirth_stat_bonus INTEGER DEFAULT 0
- updated_at INTEGER NOT NULL

#### user_heroes 테이블

**테이블**: user_heroes

**필드**:
- id INTEGER PRIMARY KEY AUTOINCREMENT
- user_id TEXT NOT NULL
- hero_id TEXT NOT NULL
- rarity INTEGER NOT NULL

_영웅 상태_
- level INTEGER DEFAULT 1
- max_level INTEGER DEFAULT 50
- evolution_stage INTEGER DEFAULT 0
- awakening BOOLEAN DEFAULT FALSE

_장착 상태_
- is_in_team BOOLEAN DEFAULT FALSE
- team_slot INTEGER

_메타_
- acquired_at INTEGER NOT NULL
- is_locked BOOLEAN DEFAULT FALSE

#### user_pets 테이블

**테이블**: user_pets

**필드**:
- id INTEGER PRIMARY KEY AUTOINCREMENT
- user_id TEXT NOT NULL
- pet_id TEXT NOT NULL
- rarity INTEGER NOT NULL

_펫 상태_
- level INTEGER DEFAULT 1
- evolution_stage INTEGER DEFAULT 0

_보너스_
- gold_bonus REAL DEFAULT 0
- exp_bonus REAL DEFAULT 0

_장착_
- is_equipped BOOLEAN DEFAULT FALSE
- acquired_at INTEGER NOT NULL

#### gacha_state 테이블

**테이블**: gacha_state

**필드**:
- id INTEGER PRIMARY KEY AUTOINCREMENT
- user_id TEXT NOT NULL
- gacha_type TEXT NOT NULL, -- 'hero', 'pet', 'equipment'

_Pity 카운터_
- pull_count INTEGER DEFAULT 0
- pity_6star_count INTEGER DEFAULT 0

_픽업 보장_
- last_featured_fail INTEGER DEFAULT 0
- guaranteed_next BOOLEAN DEFAULT FALSE

_배너 정보_
- current_banner TEXT
- last_pull_at INTEGER
- updated_at INTEGER NOT NULL

#### payment_transactions 테이블

**테이블**: payment_transactions

**필드**:
- id INTEGER PRIMARY KEY AUTOINCREMENT
- user_id TEXT NOT NULL
- order_id TEXT UNIQUE NOT NULL
- product_id TEXT NOT NULL
- amount INTEGER NOT NULL
- currency TEXT DEFAULT 'KRW'
- platform TEXT NOT NULL, -- 'toss', 'google', 'apple'
- status TEXT NOT NULL, -- 'pending', 'completed', 'failed', 'refunded'
- payment_key TEXT
- receipt TEXT, -- Google/Apple 영수증
- created_at INTEGER NOT NULL
- completed_at INTEGER

#### subscription_history 테이블

**테이블**: subscription_history

**필드**:
- id INTEGER PRIMARY KEY AUTOINCREMENT
- user_id TEXT NOT NULL
- plan_id TEXT NOT NULL
- start_at INTEGER NOT NULL
- expire_at INTEGER NOT NULL
- status TEXT NOT NULL, -- 'active', 'expired', 'canceled'
- created_at INTEGER NOT NULL

### 6.2 클라이언트 상태 관리 (Zustand)


**게임 상태 관리 (Zustand)**:

**상태 필드**:
- **user**: 유저 정보 (User | null)
- **idleProgress**: 자동 사냥 진행 상태
- **heroes**: 영웅 배열
- **pets**: 펫 배열
- **gachaState**: 가챠 상태 맵 (type별)
- **subscription**: 구독 정보
- **isLoading**: 로딩 상태

**액션**:
- **setUser**: 유저 정보 설정
- **updateIdleProgress**: 자동 사냥 진행 상태 업데이트
- **addHeroes**: 영웅 추가 (배열 병합)
- **addPets**: 펫 추가 (배열 병합)
- **updateGachaState**: 가챠 상태 업데이트 (type별)
- **setSubscription**: 구독 정보 설정
- **setLoading**: 로딩 상태 설정

**구현**: Zustand create 함수 사용


---

## 7. UI/UX 설계

### 7.1 화면 구조

```
[메인 화면]
├─ [자동 사냥] (핵심)
│   ├─ 현재 스테이지 표시
│   ├─ 오프라인 보상 수령 버튼
│   ├─ 진행 상태 (시간, 골드, 경험치)
│   └─ 스테이지 선택
│
├─ [가챠]
│   ├─ 영웅 가챠
│   ├─ 펫 가챠
│   ├─ 장비 가챠
│   └─ Pity 카운터 표시
│
├─ [인벤토리/컬렉션]
│   ├─ 영웅 목록 (필터: 등급, 직업)
│   ├─ 펫 목록
│   ├─ 장비 목록
│   └─ 도감 (수집률)
│
├─ [육성]
│   ├─ 레벨업
│   ├─ 진화
│   ├─ 각성
│   └─ 팀 편성
│
├─ [상점]
│   ├─ 보석 구매
│   ├─ 패키지
│   ├─ 구독 모델 (강조!)
│   └─ 배틀 패스
│
└─ [커뮤니티]
    ├─ 랭킹 (최고 스테이지)
    ├─ 친구
    ├─ 보스 레이드
    └─ 프로필 공유
```

### 7.2 핵심 화면 와이어프레임

#### 메인 화면 (자동 사냥)
```
┌─────────────────────────────────────┐
│  [프로필]        무한의 방치 RPG  [설정] │
├─────────────────────────────────────┤
│                                     │
│     [자동 사냥 진행 중]               │
│                                     │
│     스테이지 125                      │
│     ━━━━━━━━━━━━━━━━━━━ 80%        │
│                                     │
│     오프라인 보상 대기 중             │
│     [ 보상 수령 ] (5시간 30분)        │
│                                     │
├─────────────────────────────────────┤
│  획득 재화 (초당)                     │
│  💰 골드: +1,250                     │
│  ⭐ 경험치: +850                     │
│  🎁 장비: 매 10분                    │
├─────────────────────────────────────┤
│  현재 팀 (5명)                       │
│  [영웅1] [영웅2] [영웅3] [영웅4] [영웅5] │
│  전투력: 125,000                     │
├─────────────────────────────────────┤
│  [ 가챠 ]  [ 육성 ]  [ 상점 ]  [ 랭킹 ] │
└─────────────────────────────────────┘
```

#### 오프라인 보상 수령 화면
```
┌─────────────────────────────────────┐
│                                     │
│      오프라인 보상 수령!              │
│                                     │
│      오프라인 시간: 5시간 30분         │
│      (최대 8시간 / 구독 시 24시간)     │
│                                     │
│      획득 보상:                      │
│      💰 골드: 2,475,000             │
│      ⭐ 경험치: 1,683,000           │
│      🎁 장비: 33개                  │
│                                     │
│      [ 2배로 받기 ] (광고 시청)       │
│      [ 보상 수령 ]                   │
│                                     │
│   💡 구독 시 24시간까지 가능!         │
│   [ 구독하고 3배 더 받기 ]            │
└─────────────────────────────────────┘
```

#### 가챠 화면
```
┌─────────────────────────────────────┐
│  [< 뒤로]     영웅 가챠     [히스토리] │
├─────────────────────────────────────┤
│                                     │
│     [배너 이미지 - 픽업 영웅]         │
│                                     │
│     "전설의 검사 픽업!"               │
│     "남은 시간: 5일 12시간"           │
│                                     │
├─────────────────────────────────────┤
│  Pity 카운터                         │
│  ━━━━━━━━━━━━━━━━━━━ 85/100       │
│  "다음 6성까지 15회 남음"             │
│  "다음 픽업 확정: YES"                │
├─────────────────────────────────────┤
│  보유 재화                           │
│  💎 보석: 4,200개                    │
│  🎫 뽑기권: 3장                      │
├─────────────────────────────────────┤
│  [ 1회 뽑기 ]      [ 10회 뽑기 ]      │
│   200 💎            2,000 💎         │
│                                     │
│  [ 광고 보고 무료 뽑기 ] (2/3 남음)   │
└─────────────────────────────────────┘
```

#### 구독 모델 화면 (중요!)
```
┌─────────────────────────────────────┐
│  구독하고 3배 더 빠르게 성장하세요!    │
├─────────────────────────────────────┤
│                                     │
│     월간 구독 ₩5,900                 │
│                                     │
│     혜택:                            │
│     ✅ 매일 보석 200개 (월 6,000개)   │
│     ✅ 오프라인 24시간 (무료 8시간의 3배)│
│     ✅ 자동 사냥 속도 2배             │
│     ✅ 일일 미션 보상 2배             │
│     ✅ 전용 칭호 및 뱃지              │
│                                     │
│     [ 첫 달 ₩2,950 ] (50% 할인!)    │
│     [ 구독하기 ]                     │
│                                     │
│     언제든지 해지 가능                │
└─────────────────────────────────────┘
```

### 7.3 애니메이션 및 피드백

#### 오프라인 보상 연출
**onAppForeground**:
- **checkOfflineTime**: true
- **showPopup**: immediate
- **animation**: slide-up
**rewardCounting**:
- **duration**: 2000
- **effect**: count-up
- **particles**: gold_coins.json // Lottie
**adPrompt**:
- **delay**: 1000
- **message**: 광고 보고 2배로 받기
- **cta**: shine-effect

#### 가챠 연출
**tap**:
- **duration**: 300
- **effect**: scale + glow
**pullStart**:
- **lottie**: gacha_pull_start.json
- **duration**: 2000
**rarityReveal**:
**rarity6**:
- **lottie**: reveal_6star.json
- **duration**: 3000
- **haptic**: heavy
- **sound**: legendary.mp3
**rarity5**:
- **lottie**: reveal_5star.json
- **duration**: 2500
- **haptic**: medium
**rarity4**:
- **lottie**: reveal_4star.json
- **duration**: 2000
- **haptic**: light
**rarity3**:
- **lottie**: reveal_3star.json
- **duration**: 1000
**heroReveal**:
- **duration**: 1500
- **effect**: fade-in + scale

---

## 8. 비용 최적화 전략

### 8.1 서버리스 아키텍처

#### Cloudflare Workers 최적화
- **headers**: { Content-Type: application/json }
- **expirationTtl**: 300 // 5분

### 8.2 클라이언트 사이드 처리

#### 오프라인 보상 계산 (클라이언트)
// ❌ 서버에서 매초 계산 (비용 발생)
// ✅ 클라이언트에서 시간 기반 계산 (비용 0)

function calculateOfflineRewards(
  lastClaimTime: number,
  currentTime: number,
  maxOfflineHours: number
): OfflineRewards {
  const offlineSeconds = Math.min(
    currentTime - lastClaimTime,
    maxOfflineHours * 3600
  );

  const goldPerSecond = 250;
  const expPerSecond = 170;

  return {
    gold: offlineSeconds * goldPerSecond,
    exp: offlineSeconds * expPerSecond,
    offlineTime: offlineSeconds
  };
}


#### 이미지 최적화
- **format**: WebP, // PNG 대비 30% 크기 감소
**maxSize**:
- **heroIllust**: 500, // 500KB 이하
- **icon**: 50,        // 50KB 이하
- **background**: 200  // 200KB 이하
- **loading**: lazy
**strategy**:
- **initial**: 필수 이미지만 (10MB)
- **onDemand**: 나머지는 사용 시 다운로드

### 8.3 비용 시뮬레이션

#### MAU 10,000 시나리오
```
Cloudflare Workers:
- 요청: 10,000 유저 × 30 요청/일 × 30일 = 9,000,000 요청/월
- 무료 한도: 10,000,000 요청/월 ✅ 무료

Cloudflare D1:
- 읽기: 10,000 유저 × 50 읽기/일 × 30일 = 15,000,000 읽기/월
- 무료 한도: 150,000,000 읽기/월 ✅ 무료

Cloudflare R2:
- 저장: 3GB (영웅 일러스트 등)
- 무료 한도: 10GB ✅ 무료

───────────────────────────────────
총 서버 비용: ₩0/월
```

#### MAU 50,000 시나리오
```
Cloudflare Workers:
- 요청: 50,000 × 30 × 30 = 45,000,000 요청/월
- 무료 한도 초과: 35,000,000 요청
- 비용: 35,000,000 ÷ 1,000,000 × $0.50 = $17.50 (₩22,750)

Cloudflare D1:
- 읽기: 75,000,000 읽기/월
- 무료 한도 내 ✅ 무료

Cloudflare R2:
- 저장: 8GB
- 무료 한도 내 ✅ 무료

───────────────────────────────────
총 서버 비용: ₩22,750/월
```

---

## 9. 수익화 전략

### 9.1 수익 모델 구조

**subscription**:
**monthlyPlan**:
- **price**: 5900
- **benefits**: [
- **targetConversion**: 0.05, // 5% 유저 구독
- **targetARPU**: 295 // 10,000 × 5% × ₩5,900 ÷ 10,000
**gacha**:
- **packages**: [
- **targetARPU**: 3000, // 월 평균 ₩3,000
- **targetConversion**: 0.25 // 25% 유저가 1회 이상 결제
**ads**:
- **dailyLimit**: 3
- **rewardPerAd**: 100, // 보석 100개
- **eCPM**: 25, // ₩25 (보상형)
- **monthlyRevenue**: (10000 * 0.70 * 3 * 30 * 25) / 1000 // ₩1,575,000
**battlePass**:
- **price**: 4900
- **duration**: 30, // 30일
- **rewards**: 6성 영웅 선택권 + 보석 3000개
- **targetConversion**: 0.03 // 3% 구매

### 9.2 AdMob 통합


**함수 이름**: WatchAdFor2xReward

### 9.3 결제 통합

#### 토스페이 (웹) - 구독 모델

**함수 이름**: subscribeMonthly
**타입**: 비동기 함수

#### Google/Apple IAP (네이티브)

**함수 이름**: purchaseSubscription
**타입**: 비동기 함수

### 9.4 GA4 이벤트 트래킹

**GA4 이벤트 예시**:

**오프라인 보상 수령**:
- 이벤트: `idle_claim`
- 파라미터: offline_time, gold_earned, exp_earned, ad_2x

**구독 시작**:
- 이벤트: `subscription_start`
- 파라미터: plan_id (monthly), price (5900), currency (KRW)

**가챠 실행**:
- 이벤트: `gacha_pull`
- 파라미터: gacha_type (hero), pull_count (10), gems_spent (2000)

**결제 완료**:
- 이벤트: `purchase`
- 파라미터: transaction_id, value, currency (KRW), items[]

### 9.5 수익 예측 (MAU 10,000)

```
무료 유저 (70%): 7,000명
  - 광고 수익: 7,000 × 3회/일 × 30일 × ₩25 / 1000 = ₩1,575,000

소액 과금 유저 (20%): 2,000명
  - 월 평균 ₩8,000 (구독 + 가챠)
  - 수익: 2,000명 × ₩8,000 = ₩16,000,000

구독 유저 (5%): 500명
  - 월 ₩5,900
  - 수익: 500명 × ₩5,900 = ₩2,950,000

고액 과금 유저 (5%): 500명
  - 월 평균 ₩50,000
  - 수익: 500명 × ₩50,000 = ₩25,000,000

───────────────────────────────────
총 월 수익: ₩45,525,000

비용:
  - 서버: ₩0
  - 광고 비용: ₩0
  - 결제 수수료:
    - 토스페이 (3%): ₩2,950,000 × 3% = ₩88,500
    - Google/Apple (15%): ₩41,000,000 × 15% = ₩6,150,000
  - 총 수수료: ₩6,238,500

───────────────────────────────────
순이익: ₩39,286,500 (약 ₩3,900만)

**구독 모델 기여도**: ₩2,950,000 (7.5%)
**예상 총 수익**: ₩25,950,000 (보수적 추정)
```

### 9.6 구독 모델 상세 전략


**구독 전략**:

**첫 달 할인**:
- 정상가: ₩5,900
- 할인가: ₩2,950 (50% 할인)
- 메시지: "첫 달 ₩2,950! (정상가 ₩5,900)"
- 목표: 첫 구매 장벽 낮추기

**혜택**:
- **보석**:
  - 매일 200개 (월 6,000개)
  - 가치: ₩12,000 상당 (2배 ROI)
- **오프라인 시간**:
  - 무료: 8시간
  - 구독: 24시간 (3배)
  - 메시지: "바쁜 직장인을 위한 필수 옵션"
- **속도 부스트**:
  - 자동 사냥 속도 2배
  - 미션 보상 2배
  - 메시지: "2배 빠른 성장"

**이탈 방지**:
- **해지 시 프롬프트**:
  - 메시지: "구독 해지 시 모든 혜택이 사라집니다"
  - 제안: 1주일 무료 연장 (1회 한정)
- **재구독**:
  - 메시지: "그리웠어요! 복귀 보너스 제공"
  - 보너스: 보석 1000개 즉시 지급

**업셀링 (연간 구독)**:
- 가격: ₩59,000 (월 ₩4,917, 17% 할인)
- 절약: 연간 ₩11,880
- 보너스: 즉시 보석 5000개 추가
- 메시지: "연간 구독으로 더 저렴하게!"


---

## 10. 개발 로드맵

### 10.1 Phase 1: MVP 개발 (3주)

#### Week 1: 기초 설정 및 자동 사냥
- [ ] 프로젝트 생성 (Expo + TypeScript)
- [ ] Cloudflare Workers 설정
- [ ] D1 Database 스키마 생성
- [ ] 토스 로그인 연동
- [ ] 자동 사냥 시스템 구현
- [ ] 오프라인 보상 계산 로직

#### Week 2: 가챠 시스템
- [ ] 가챠 로직 구현 (Pity 포함)
- [ ] 가챠 UI 및 애니메이션
- [ ] 영웅 데이터베이스 구조 설계
- [ ] 펫 시스템
- [ ] 인벤토리 시스템

#### Week 3: 육성 및 통합
- [ ] 레벨업/진화 시스템
- [ ] 팀 편성 시스템
- [ ] 스테이지 시스템
- [ ] 리바스 (환생) 시스템
- [ ] 시스템 통합 및 버그 수정

### 10.2 Phase 2: 수익화 통합 (2주)

#### Week 4: 광고 및 분석
- [ ] AdMob 통합 (보상형 광고)
- [ ] GA4 이벤트 설정
- [ ] 광고 배치 테스트
- [ ] 분석 대시보드 설정

#### Week 5: 결제 및 구독
- [ ] 토스페이 통합
- [ ] Google/Apple IAP 통합 (구독 포함)
- [ ] 영수증 검증 구현
- [ ] 구독 모델 UI/UX
- [ ] 결제 플로우 테스트

### 10.3 Phase 3: 커뮤니티 기능 (1주)

#### Week 6: 소셜 기능
- [ ] 랭킹 시스템 (최고 스테이지)
- [ ] 친구 시스템
- [ ] 컬렉션 공유 기능
- [ ] 프로필 화면
- [ ] 보스 레이드 (협력 콘텐츠)

### 10.4 Phase 4: 런칭 준비 (1주)

#### Week 7
- [ ] 토스 앱인토스 검수 준비
- [ ] 최종 버그 수정
- [ ] 성능 최적화
- [ ] 검수 제출

**총 개발 기간**: 7주

---

## 11. KPI 및 성공 지표

### 11.1 핵심 지표

#### 사용자 지표
**mau**:
- **target**: 10000
- **conservative**: 5000
- **optimistic**: 20000
**dau_mau_ratio**:
- **target**: 0.35, // 35% (방치형 특성상 높음)
- **benchmark**: 방치형 게임: 30~40%
**retention**:
- **d1**: { target: 0.70, benchmark: 70% }, // 방치형 높음
- **d7**: { target: 0.55, benchmark: 55% }
- **d30**: { target: 0.35, benchmark: 35% }
**sessionDuration**:
- **target**: 5, // 5분 (짧음)
- **sessionsPerDay**: 4 // 하루 4회 접속

#### 수익 지표
**arpu**:
- **target**: 2595, // ₩2,595
- **conservative**: 1500
- **optimistic**: 4000
**arppu**:
- **target**: 10000, // ₩10,000 (유료 유저 기준)
**subscriptionRate**:
- **target**: 0.05, // 5% 구독
- **conservative**: 0.03
- **optimistic**: 0.08
**conversionRate**:
- **anyPurchase**: 0.25, // 25% (1회 이상 결제)
- **subscription**: 0.05, // 5% (구독)
- **recurring**: 0.03 // 3% (정기 구매)
**ltv**:
- **target**: 30000, // ₩30,000 (6개월)

#### 참여 지표
**dailyLogins**:
- **target**: 3.5, // 일일 3.5회 로그인
**offlineClaimRate**:
- **target**: 0.90, // 90% 유저가 오프라인 보상 수령
**gachaPullsPerWeek**:
- **target**: 15
- **freeUsers**: 10
- **paidUsers**: 30
**rebirthRate**:
- **target**: 0.20, // 20% 유저가 리바스 달성

### 11.2 GA4 대시보드 설정

#### 필수 추적 이벤트

**GA4 이벤트 목록**:

**핵심 이벤트**:
- first_open (첫 앱 실행)
- session_start (세션 시작)
- idle_claim (오프라인 보상 수령)
- gacha_pull_start (가챠 시작)
- gacha_pull_complete (가챠 완료)
- purchase (결제 완료)
- subscription_start (구독 시작)

**참여 이벤트**:
- hero_level_up (영웅 레벨업)
- hero_evolution (영웅 진화)
- hero_awakening (영웅 각성)
- rebirth (리바스/환생)

**수익화 이벤트**:
- ad_impression (광고 노출)
- ad_reward (광고 보상)
- subscription_viewed (구독 화면 조회)
- subscription_canceled (구독 해지)

**소셜 이벤트**:
- friend_added (친구 추가)
- ranking_viewed (랭킹 조회)
- boss_raid_start (보스 레이드 시작)


---

## 12. 리스크 및 대응 방안

### 12.1 기술 리스크

#### Risk 1: 오프라인 보상 악용
**리스크**: 시간 조작으로 무한 보상 획득
**대응**:
- 서버 시간 기준으로 검증
- 최대 오프라인 시간 제한 (8시간/24시간)
- 비정상 패턴 감지 시 계정 정지

#### Risk 2: React Native 성능 문제
**리스크**: 복잡한 애니메이션 시 프레임 드롭
**대응**:
- Lottie 애니메이션 최적화 (30fps)
- react-native-reanimated 사용
- 필요 시 네이티브 모듈 개발

### 12.2 비즈니스 리스크

#### Risk 1: 낮은 구독 전환율
**리스크**: 목표 5% 구독률 미달 (실제 2~3%)
**대응**:
- 첫 달 50% 할인 강화
- 무료 유저에게 오프라인 8시간 제한 강조
- 구독 혜택 추가 (VIP 전용 이벤트 등)

#### Risk 2: 높은 이탈률
**리스크**: D7 리텐션 < 40%
**대응**:
- 일일 로그인 보상 강화
- 7일 연속 로그인 시 6성 영웅 확정권
- 푸시 알림 (토스 메시지) - 오프라인 보상 알림

### 12.3 법적/규제 리스크

#### Risk 1: 가챠 규제
**리스크**: 한국 게임물관리위원회 심의
**대응**:
- 확률 완전 공개 (게임산업진흥에 관한 법률 제32조의3)
- Pity 시스템 명시
- 미성년자 제한 (토스 플랫폼 만 19세 이상)

#### Risk 2: 구독 모델 환불 요청
**리스크**: 구독 후 즉시 환불 요청
**대응**:
- 첫 7일 무료 체험 제공 (환불 요청 감소)
- 환불 정책 명시 (7일 이내 전액 환불)
- Apple/Google 구독 정책 준수

### 12.4 시장 리스크

#### Risk 1: 경쟁 심화
**리스크**: 유사 방치형 게임 출시
**대응**:
- 차별화 포인트 강화 (구독 모델, 낮은 천장)
- 정기 컨텐츠 업데이트 (월 2회 신규 영웅)
- 커뮤니티 활성화 (랭킹, 보스 레이드)

#### Risk 2: 시장 포화
**리스크**: 방치형 게임 시장 포화
**대응**:
- 토스 플랫폼 독점 진출 (경쟁 없음)
- 국내 직장인 타겟팅 (틈새 시장)
- 빠른 MVP 출시 (First Mover Advantage)

---

## 📋 체크리스트

### 기획 완료
- [x] 게임 콘셉트 확정 (방치형 + 가챠 + 구독)
- [x] 가챠 시스템 설계 완료 (100연 천장)
- [x] 구독 모델 설계 완료 (₩5,900)
- [x] 수익 모델 검증 (월 ₩25,950,000)
- [x] 기술 스택 확정 (React Native + Cloudflare)
- [x] Mermaid 다이어그램 추가 (8개 플로우)
- [x] 한국형 시스템 설계 (합성/진화/각성)
- [x] F2P 밸런스 전략 수립

### 개발 준비
- [ ] Expo 프로젝트 생성
- [ ] Cloudflare Workers 설정
- [ ] D1 Database 스키마 작성
- [ ] 토스 API 키 발급
- [ ] 자동 사냥 로직 설계

### 수익화 준비
- [ ] AdMob 계정 생성
- [ ] GA4 프로젝트 생성
- [ ] 토스페이 계정
- [ ] Google/Apple 개발자 계정
- [ ] 구독 상품 등록 (Google/Apple)

### 런칭 준비
- [ ] 토스 앱인토스 콘솔 등록
- [ ] mTLS 인증서 등록
- [ ] IP 화이트리스트 등록
- [ ] 검수 체크리스트 확인
- [ ] 확률 공개 페이지 작성

---

**END OF DETAILED SPECIFICATION**

**핵심 요약**:
- **게임**: 무한의 방치 RPG (Idle Gacha RPG)
- **타겟**: 바쁜 직장인 (25~40세)
- **핵심 차별점**: 구독 모델 (₩5,900) + 낮은 천장 (100연) + 오프라인 24시간
- **예상 수익**: MAU 10,000 기준 월 ₩25,950,000
- **개발 기간**: 7주
- **서버 비용**: ₩0 (MAU 10,000까지)
- **새로 추가됨**: Mermaid 다이어그램 8개, 한국형 시스템 (합성/진화/각성), F2P 밸런스 전략
