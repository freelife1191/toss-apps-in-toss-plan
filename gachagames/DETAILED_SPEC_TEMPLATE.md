# [게임명] 상세 기획서 템플릿

> **작성일**: YYYY-MM-DD
> **게임 ID**: game_xxx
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

**기본 정보**
- **name**: 게임명
- **nameEn**: Game Name
- **genre**: 장르
- **subGenre**: 서브 장르
- **concept**: 핵심 콘셉트 한 줄 설명

**타겟**
- **gender**: male | female | all
- **ageRange**: 00~00세
- **persona**: 타겟 페르소나 설명

**플랫폼**
- **primary**: Toss Apps-in-Toss
- **type**: React Native (WebView)
- **os**: Android 7.0+, iOS 16.0+

**기타**
- **sessionDuration**: 세션당 예상 플레이 타임
- **complexity**: low | medium | high

### 1.2 핵심 가치 제안 (Value Proposition)
- **플레이어에게 제공하는 가치**:
  1.
  2.
  3.

- **경쟁 게임과의 차별점**:
  1.
  2.
  3.

### 1.3 게임 플로우 (High-Level)
```
[앱 진입]
  ↓
[토스 로그인]
  ↓
[튜토리얼] (최초 1회)
  ↓
[메인 화면]
  ├─ [가챠] → [아이템 획득] → [인벤토리]
  ├─ [컬렉션] → [캐릭터/아이템 확인]
  ├─ [전투/게임플레이]
  ├─ [상점] → [결제]
  └─ [커뮤니티] (랭킹, 친구, 길드)
```

---

## 2. 시장 분석

### 2.1 경쟁 게임 분석

#### 경쟁작 1: [게임명]
- **name**: 경쟁 게임명
- **strengths**: 강점 1, 강점 2
- **weaknesses**: 약점 1, 약점 2
- **monetization**: 수익 모델
- **mau**: 예상 MAU
- **revenue**: 예상 월 수익

#### 경쟁작 2: [게임명]
- (동일 구조)

### 2.2 시장 기회
- **미충족 니즈**:
  1.
  2.

- **타겟 시장 규모**:
  - 국내:
  - 글로벌:

### 2.3 차별화 전략
| 요소 | 경쟁작 평균 | 우리 게임 | 차별점 |
|------|-----------|---------|-------|
| Pity 천장 | 90연 | 80연 | 더 낮은 천장 |
| 과금 최대액 | ₩50,000 | ₩11,900 | 저렴한 과금 |
| ... | ... | ... | ... |

---

## 3. 핵심 메커니즘

### 3.1 코어 루프 (Core Loop)
```
[가챠로 아이템 획득]
  ↓
[캐릭터/아이템 성장]
  ↓
[전투/게임플레이]
  ↓
[보상 획득] (재화, 경험치)
  ↓
[다시 가챠로 돌아감]
```

### 3.2 메타 루프 (Meta Loop)
```
[일일 퀘스트]
  ↓
[주간 이벤트]
  ↓
[시즌 랭킹]
  ↓
[장기 컬렉션 목표]
```

### 3.3 상세 사용자 플로우 다이어그램

#### 3.3.1 전체 가챠 게임 플로우

```mermaid
graph TD
    A[앱 시작] --> B{로그인 상태?}
    B -->|아니오| C[토스 로그인]
    B -->|예| D[메인 화면]
    C --> D
    D --> E{신규 유저?}
    E -->|Yes| F[튜토리얼]
    E -->|No| G{일일 보상}
    F --> H[튜토리얼 가챠 10연차]
    H --> I[첫 5성 획득]
    I --> G
    G --> J[보상 수령]
    J --> K[메인 화면 표시]
    K --> L{사용자 액션}
    L --> M[가챠]
    L --> N[인벤토리]
    L --> O[전투/게임플레이]
    L --> P[육성]
    L --> Q[상점]
    L --> R[커뮤니티]
    M --> S[가챠 실행]
    S --> T[아이템 획득]
    T --> N
    N --> U[아이템 관리]
    U --> P
    P --> V[캐릭터 강화]
    V --> O
    O --> W[보상 획득]
    W --> X{재화 획득}
    X --> M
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
    N -->|70-79회| O[Soft Pity 확률 증가]
    N -->|80회| P[Hard Pity 확정]
    N -->|0-69회| Q[기본 확률]
    O --> R[랜덤 추첨]
    P --> S[5성 확정 지급]
    Q --> R
    R --> T{결과}
    T -->|5성| U[Pity 리셋]
    T -->|4성 이하| V[Pity +1]
    U --> W[가챠 애니메이션]
    V --> W
    S --> W
    W --> X[결과 표시]
    X --> Y{픽업 캐릭터?}
    Y -->|Yes| Z[픽업 성공]
    Y -->|No| AA[픽업 실패 카운트]
    AA --> AB{2회 실패?}
    AB -->|Yes| AC[다음 5성 픽업 확정]
    AB -->|No| AD[가챠 히스토리 저장]
    Z --> AD
    AC --> AD
    AD --> AE[인벤토리 추가]
    AE --> AF{계속 뽑기?}
    AF -->|Yes| J
    AF -->|No| AG[메인 화면]
```

#### 3.3.3 캐릭터 육성 플로우

```mermaid
graph TD
    A[캐릭터 선택] --> B[육성 옵션]
    B --> C[레벨업]
    B --> D[돌파/각성]
    B --> E[스킬 강화]
    B --> F[장비 장착]
    C --> G{경험치 아이템}
    G -->|있음| H[레벨업 실행]
    G -->|없음| I[경험치 던전]
    H --> J[스탯 증가]
    I --> J
    D --> K{돌파 재료 확인}
    K -->|부족| L[재료 던전]
    K -->|충분| M[돌파 실행]
    L --> N[재료 획득]
    N --> M
    M --> O[레벨 캡 증가]
    O --> P{각성 가능?}
    P -->|Yes| Q[중복 캐릭터 필요]
    P -->|No| R[육성 완료]
    Q --> S{중복 보유?}
    S -->|Yes| T[각성 실행]
    S -->|No| U[가챠 필요]
    T --> V[특수 능력 해금]
    V --> R
    E --> W{스킬 재료}
    W --> X[스킬 레벨업]
    X --> R
    F --> Y[장비 선택]
    Y --> Z[장비 장착]
    Z --> R
```

#### 3.3.4 전투 실행 플로우

```mermaid
graph TD
    A[스테이지 선택] --> B{스테이지 해금?}
    B -->|잠금| C[이전 스테이지 완료 필요]
    B -->|해금| D{에너지 확인}
    D -->|부족| E{에너지 충전}
    E -->|대기| F[시간 경과 충전]
    E -->|광고| G[보상형 광고]
    E -->|결제| H[에너지 구매]
    F --> I[에너지 충족]
    G --> I
    H --> I
    D -->|충분| I
    I --> J[팀 편성]
    J --> K{편성 완료?}
    K -->|No| L[캐릭터 선택]
    L --> J
    K -->|Yes| M[전투 시작]
    M --> N[전투 진행]
    N --> O{전투 결과}
    O -->|승리| P[별 개수 판정]
    O -->|패배| Q[재도전 or 나가기]
    P --> R{3성 클리어?}
    R -->|Yes| S[최고 보상]
    R -->|No| T[일반 보상]
    S --> U[보상 지급]
    T --> U
    U --> V{광고 2배 제안}
    V -->|수락| W[보상형 광고]
    V -->|거절| X[보상 수령]
    W --> Y[2배 보상 지급]
    Y --> Z[결과 화면]
    X --> Z
    Q --> AA[메인 화면]
    Z --> AA
```

#### 3.3.5 PvP 플로우 (비동기)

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
    M --> N[AI 상대와 전투]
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

#### 3.3.6 이벤트 참여 플로우

```mermaid
graph TD
    A[이벤트 배너] --> B[이벤트 종류]
    B --> C[한정 배너 가챠]
    B --> D[이벤트 던전]
    B --> E[로그인 보상]
    B --> F[미션 이벤트]
    C --> G[한정 캐릭터 픽업]
    G --> H{천장 카운트}
    H --> I[가챠 실행]
    I --> J[한정 아이템 획득]
    D --> K[이벤트 스테이지 입장]
    K --> L[특별 재료 획득]
    L --> M[이벤트 상점 교환]
    E --> N[7일 연속 출석]
    N --> O[누적 보상]
    O --> P[최종일 5성 선택권]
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

#### 3.3.7 배틀 패스 플로우

```mermaid
graph TD
    A[배틀 패스 화면] --> B{구매 여부}
    B -->|무료| C[무료 트랙]
    B -->|유료| D[프리미엄 구매]
    D --> E[₩4,900 결제]
    E --> F[프리미엄 트랙 해금]
    F --> G[경험치 획득]
    C --> G
    G --> H{경험치 획득 방법}
    H --> I[일일 미션]
    H --> J[주간 미션]
    H --> K[게임 플레이]
    I --> L[경험치 적립]
    J --> L
    K --> L
    L --> M{레벨업?}
    M -->|Yes| N[보상 수령]
    M -->|No| O[경험치 누적]
    N --> P{무료 or 프리미엄?}
    P -->|무료| Q[무료 보상]
    P -->|프리미엄| R[무료 + 프리미엄 보상]
    Q --> S[보상 지급]
    R --> S
    S --> T{최대 레벨?}
    T -->|No| O
    T -->|Yes| U[시즌 종료 대기]
    O --> V{계속 플레이}
    V --> G
```

#### 3.3.8 컬렉션 달성 플로우

```mermaid
graph TD
    A[컬렉션 화면] --> B[도감 확인]
    B --> C{수집률}
    C --> D[캐릭터 도감]
    C --> E[장비 도감]
    C --> F[스킨 도감]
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

### 3.3 세컨더리 루프 설계

#### 일일 루프 (Daily Loop)
```
로그인 보상
  ↓
일일 퀘스트 수행 (3-5개)
  ↓
보상 획득 (보석, 가챠권)
  ↓
출석 체크
  ↓
일일 던전 도전 (3회)
  ↓
상점 일일 특가 확인
```

**목표**: 매일 30분~1시간 플레이 유도, 습관 형성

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
신규 콘텐츠 업데이트
  ↓
시즌 종료 보상
```

**목표**: 장기 리텐션, 과금 유도

### 3.3 진행 (Progression) 시스템
1. **단기 목표** (1~3일):
   -

2. **중기 목표** (1주~1개월):
   -

3. **장기 목표** (1개월 이상):
   -

---

## 4. 가챠 시스템 상세 설계

### 4.1 가챠 타입

#### Type A: 캐릭터 가챠

**기본 확률**
- **rarity5**: 5% (5성)
- **rarity4**: 10% (4성)
- **rarity3**: 85% (3성)

**Pity 시스템**
- **softPityStart**: 70연차 (Soft Pity 시작)
- **softPityIncrease**: 매회 6% 증가
- **hardPity**: 80연차 (Hard Pity)
- **carryOver**: 배너 간 이월 가능

**픽업 시스템**
- **featuredRate**: 50% (픽업 확률)
- **guaranteed**: 2회 실패 시 확정

**비용**
- **gems**: 160개
- **ticket**: 뽑기권 1장

#### Type B: 무기/장비 가챠

**기본 확률**
- **rarity5**: 7% (캐릭터보다 높음)
- **rarity4**: 15%
- **rarity3**: 78%

**Pity 시스템**
- **softPityStart**: 60연차
- **hardPity**: 70연차 (캐릭터보다 낮은 천장)

**비용**
- **gems**: 130개 (캐릭터보다 저렴)
- **ticket**: 뽑기권 1장

#### Type C: 기타 가챠 (스킨, 펫 등)
- 게임 특성에 맞게 추가

### 4.2 Pity 시스템 구현

#### 데이터 구조

**UserGachaState 필드:**
- **기본**: userId, gachaType (character/equipment/misc)
- **Pity 카운터**: pullCount, pity5StarCount
- **픽업 보장**: lastFeaturedFail, guaranteedNext
- **배너 정보**: currentBanner, lastPullTimestamp
- **히스토리**: pullHistory (최근 100회 기록)

**GachaPull 기록:**
- **필드**: pullId, timestamp, bannerId, itemId, rarity, isFeatured, isPity

#### 가챠 실행 로직 플로우

1. **사용자 Pity 상태 로드**: DB에서 현재 상태 조회
2. **재화 차감**: gems 또는 ticket 차감
3. **가챠 실행 루프** (count 횟수만큼 반복):
   - pullCount, pity5StarCount 증가
   - 확률 계산 (Soft Pity 적용)
   - 랜덤 추첨 및 등급 결정:
     - Hard Pity(80연): 5성 확정
     - 5성 당첨: pity5StarCount 리셋
     - 4성/3성: 해당 등급 추첨
4. **상태 저장**: 업데이트된 Pity 상태 DB 저장
5. **아이템 지급**: 인벤토리에 아이템 추가
6. **GA4 이벤트 트래킹**: 가챠 결과 분석 이벤트 발송
**가챠 실행 로직:**
- 사용자 가챠 상태 조회
- 확률 계산 (Pity 적용)
- 랜덤 아이템 결정
- Pity 카운터 업데이트
- 결과 반환

**확률 계산 함수:**
- 기본 확률: 5성(5%), 4성(10%), 3성(85%)
- Soft Pity 적용: 70회 이상부터 매 회 6%씩 5성 확률 증가
- 최대 확률: 100% (Hard Pity)

### 4.3 아이템 풀 설계

#### 캐릭터 풀

**5성 캐릭터 (픽업):**
- ID: char_001, 이름: 캐릭터1
- 픽업 여부: true
- 확률: 2.5% (픽업 50%)

**5성 캐릭터 (상시):**
- ID: char_002, char_003, ...
- 픽업 여부: false
- 개별 확률: 0.5%씩
- 총 확률: 2.5% (나머지 50%)

**4성 캐릭터:**
- ID: char_101, char_102, ...
- 개별 확률: 2%씩
- 총 확률: 10%

**3성 캐릭터:**
- ID: char_201, char_202, ...
- 개별 확률: 5%씩
- 총 확률: 85%

### 4.4 천장 이월 시스템

**배너 변경 시 처리:**
- 사용자 가챠 상태 조회
- 배너 ID만 변경 (newBannerId로 업데이트)
- **카운트 유지 (중요):**
  - pullCount (총 뽑기 횟수) 유지
  - pity5StarCount (5성 Pity 카운터) 유지
  - guaranteedNext (다음 픽업 확정 여부) 유지
- 업데이트된 상태 저장

### 4.5 한국형 시스템 (선택 사항)

> ⚠️ **중요**: 일본은 컴플리트 가챠 금지 (景品表示法). 글로벌 진출 시 주의 필요.

#### 4.5.1 합성 시스템 (Synthesis)

**시스템 설명:**
- 동일 등급 여러 개를 조합하여 상위 등급으로 승격 시도

**필요 재료:**
- 동일 등급 아이템 (예: 영웅 4개)
- 합성석 (synthesisStone)
- 골드

**성공 확률:**
- 5~20% (낮게 설정하여 도박성 유지)

**성공 시:**
- 상위 등급 아이템 1개 지급
- 등급 +1 증가

**실패 시:**
- 재료 전체 소실
- 보상: 합성석 30% 반환

**예시: 영웅 → 전설 합성**
- 재료: 영웅 아이템 4개 + 합성석 10개 + 골드 500,000
- 성공 확률: 10%
- 실패 시: 영웅 아이템 4개 소실, 합성석 3개 반환

**구현 흐름:**
1. 재료 검증 (사용자가 재료 보유 여부 확인)
2. 재료 차감
3. 랜덤 추첨 (성공 확률 적용)
4. 성공: 상위 등급 아이템 지급
5. 실패: 보상 지급 (합성석 30% 반환)
6. 이벤트 트래킹

#### 4.5.2 제련 시스템 (Refinement)

**시스템 설명:**
- 무기나 방어구의 부옵션을 재설정 (리롤)

**대상 아이템:**
- 장비 아이템 (Equipment)

**필요 재료:**
- 제련석 (refinementStone)
- 골드

**랜덤 옵션 풀:**
- 공격력 (attack): 10~50, 가중치 30%
- 치명타율 (criticalRate): 5~20%, 가중치 20%
- PvP 데미지 (pvpDamage): 3~15%, 가중치 15%
- 방어력 (defense): 10~40, 가중치 25%
- 체력 (hp): 100~500, 가중치 10%

**작동 원리:**
- 옵션이 랜덤으로 부여됨
- 원하는 옵션이 나올 때까지 반복 제련
- 과금 유도 메커니즘

**구현 흐름:**
1. 재료 차감 (제련석, 골드)
2. 가중치 기반 랜덤 옵션 3개 선택
3. 아이템 옵션 업데이트
4. 결과 반환 (새 옵션)

#### 4.5.3 진화/각성 시스템 (Evolution/Awakening)

**시스템 설명:**
- 캐릭터나 펫이 최대 레벨 달성 후 진화석으로 상위 단계로 승격

**진화 요구사항:**
- 최대 레벨 달성 (필수)
- 진화석
- 동일 아이템 중복 (선택) - **가챠 유도!**

**진화 단계:**
- **0단계 (기본)**: 최대 레벨 30
- **1단계 (진화 1)**: 최대 레벨 40, 스탯 +20%
- **2단계 (진화 2)**: 최대 레벨 50, 스탯 +40%
- **3단계 (전설 진화)**: 최대 레벨 60, 스탯 +60%, 새 스킬 해금

**각성 시스템 (전설 등급 이상):**
- 최소 등급: legendary (전설)
- 요구사항:
  - 각성석 50개
  - 동일 캐릭터 3개 - **가챠 유도!**
- 보너스: 패시브 스킬 + 비주얼 이펙트

**구현 흐름:**
1. 캐릭터 조회
2. 요구사항 검증 (최대 레벨 달성 여부)
3. 재료 차감 (진화석, 중복 아이템)
4. 진화 적용:
   - 진화 단계 +1
   - 스탯 20% 증가
   - 최대 레벨 +10
5. 특정 단계(3단계)에서 새 스킬 해금
6. 캐릭터 저장
7. 결과 반환

### 4.6 F2P 밸런스 전략 (필수)

#### 4.6.1 사용자 등급 분류
| 등급 | 비율 | 월 평균 과금 | 특징 | 수익 기여도 | 설계 목표 |
|------|------|--------------|------|-------------|-----------|
| **F2P** | 70-80% | ₩0 | 광고 시청, 무료 재화만 사용 | 10-15% | 게임 즐길 수 있어야 리텐션 유지 |
| **Minnow** | 15-20% | ₩5,000-₩10,000 | 월간 패스, 소액 팩 구매 | 20-25% | 첫 구매 장벽 낮추기 (₩990) |
| **Dolphin** | 3-7% | ₩50,000-₩100,000 | 정기 과금, 이벤트 참여 | 30-35% | VIP 시스템으로 이탈 방지 |
| **Whale** | 1-3% | ₩300,000+ | 무제한 과금, VIP 유저 | 40-50% | 특별 대우 (확률은 동일) |

#### 4.6.2 F2P 유저 경험 설계

**일일 무료 재화:**
- 일일 출석 보석: 100개
- 광고 시청 보석: 150개 (50개 × 3회)
- 일일 미션 보석: 100개
- **합계: 350개/일**

**월간 무료 뽑기 횟수:**
- 일일 무료: 30회
- 이벤트: 10회
- 광고 보상: 추가
- **합계: 약 40회/월**

**천장 도달 가능성:**
- F2P 유저: 3개월 플레이 시 천장 1회 도달

**핵심 설계 원칙:**
- F2P도 "운 좋으면" 최고 등급 획득 가능
- 공정한 Pity 시스템 (확률 투명 공개)
- 과금 유저와 동일한 천장 시스템
- 이벤트 보상 후하게 지급

#### 4.6.3 Minnow 전환 전략

**스타터 팩 (첫 구매 장벽 낮추기):**
- 가격: ₩990 (최저가)
- 내용: 보석 600개 + 5성 캐릭터 선택권
- 제한: 첫 구매 한정 (1회만)

**일일 딜:**
- 가격: ₩1,200
- 내용: 보석 100개씩 30일간 (매일 지급)
- 총 가치: 3,000개 (2.5배 가치)
- 리셋: 매일 00:00 KST

**월간 패스:**
- 가격: ₩4,900
- 혜택:
  - 매일 보석 100개 (월 3,000개)
  - 가챠 10% 할인
  - 일일 미션 보상 2배
- 목표: minnow → dolphin 전환 핵심 상품

#### 4.6.4 Dolphin/Whale 유지 전략

**VIP 시스템 (누적 과금액 기준):**

**VIP Level 1:**
- 누적 과금: ₩50,000
- 혜택: 일일 가챠 1회 무료, 전용 아바타 프레임

**VIP Level 2:**
- 누적 과금: ₩100,000
- 혜택: 일일 가챠 2회 무료, 거래소 수수료 면제

**VIP Level 3:**
- 누적 과금: ₩300,000
- 혜택: 주간 5성 확정 1회, VIP 전용 이벤트, 1:1 전담 CS

**구독 모델 (Dolphin 타겟):**
- 가격: ₩9,900/월
- 혜택:
  - 매일 보석 200개 (월 6,000개)
  - 가챠 20% 할인
  - 배틀패스 프리미엄 포함
  - 스태미나 회복 무제한
- 목표 ARPU: ₩50,000

**Whale 전용 서비스:**

**독점 콘텐츠:**
- 한정 캐릭터 선행 뽑기
- VIP 전용 스킨
- 1:1 전담 CS

**커뮤니티 지위:**
- VIP 뱃지
- 특별 칭호
- 랭킹 1위 보상 (월 ₩100,000 상당)

**⚠️ 중요: Pay-to-Win 균형**
- Whale도 확률은 동일
- 차이는 시도 횟수만 많을 뿐

---

## 5. 게임 시스템 아키텍처

### 5.1 전체 아키텍처 다이어그램

```
┌─────────────────────────────────────────────┐
│          React Native 앱 (Expo)             │
│  - UI/UX (Tamagui / NativeWind)             │
│  - 상태 관리 (Zustand)                        │
│  - 캐싱 (React Query)                        │
│  - 가챠 애니메이션 (Lottie)                  │
└─────────────────┬───────────────────────────┘
                  │
        ┌─────────▼─────────┐
        │   Firebase Auth   │ (무료)
        │   토스 로그인 API  │
        └─────────┬─────────┘
                  │
        ┌─────────▼─────────────────────────────┐
        │  Cloudflare Workers (API)             │
        │  - 가챠 실행 로직                      │
        │  - Pity 시스템                        │
        │  - 사용량 제한 (Rate Limiting)         │
        └─────────┬─────────────────────────────┘
                  │
        ┌─────────▼─────────────────┐
        │   Cloudflare D1 (DB)      │ (무료)
        │   - 사용자 데이터          │
        │   - 가챠 카운터 (Pity)     │
        │   - 인벤토리              │
        │   - 결제 이력             │
        └───────────────────────────┘

External Services:
├─ AdMob (광고)
├─ 토스페이 / Google / Apple (결제)
└─ GA4 (분석)
```

### 5.2 기술 스택 상세

#### 5.2.1 프론트엔드

**플랫폼:**
- React Native (Expo SDK 51+)

**UI 라이브러리:**
- Tamagui / React Native Paper

**스타일링:**
- NativeWind (Tailwind for RN)

**상태 관리:**
- Zustand + React Query

**라우팅:**
- Expo Router (File-based)

**폼 처리:**
- React Hook Form + Zod

**애니메이션:**
- 가챠 연출: Lottie
- UI 애니메이션: React Native Reanimated
- 햅틱: expo-haptics

#### 5.2.2 백엔드 (서버리스)

**함수:**
- Cloudflare Workers

**데이터베이스:**
- Cloudflare D1 (SQLite)

**저장소:**
- Cloudflare R2

**인증:**
- Firebase Auth + 토스 로그인

**캐시:**
- Cloudflare KV

**API 프레임워크:**
- Hono.js (경량 고성능)

**검증:**
- Zod (스키마 검증)

#### 5.2.3 데이터베이스

**우선순위:**
- Cloudflare D1 (5GB + 1.5억 읽기/월 무료)

**대안:**
- Firebase Firestore (1GB + 150만 읽기/월 무료)

**캐싱:**
- Cloudflare KV (1,000만 읽기/일 무료)
- React Query (클라이언트 캐싱)

#### 5.2.4 파일 저장소

**우선순위:**
- Cloudflare R2 (10GB 무료, 대역폭 무제한)

**대안:**
- Firebase Storage (5GB 무료)

**최적화 전략:**
- 이미지: WebP 포맷 (PNG 대비 30% 감소)
- 애니메이션: Lottie JSON (크기 최소화)
- 다운로드: Lazy Loading

#### 5.2.5 인증

**기본 인증:**
- Firebase Auth (무료 무제한)

**토스 연동:**
- 토스 앱인토스 로그인 API

**세션 관리:**
- Firebase Session (자동 갱신)

**익명 로그인:**
- 게스트 플레이 지원

#### 5.2.6 모니터링

**에러 추적:**
- Sentry (5,000 이벤트/월 무료)

**분석:**
- Google Analytics 4 (완전 무료)

**성능:**
- Firebase Performance Monitoring (무료)

**로그:**
- Cloudflare Logs (무료)

**알림:**
- Discord Webhook (에러 실시간 알림)

#### 5.2.7 개발 도구

**버전 관리:**
- Git + GitHub

**CI/CD:**
- EAS Build + Cloudflare Pages

**테스트:**
- Jest + React Native Testing Library

**린팅:**
- ESLint + Prettier

**타입 체크:**
- TypeScript 5.0+

### 5.4 데이터 모델

#### 5.4.1 Firestore 컬렉션 구조 (메타데이터)

**users 컬렉션 필드:**
- userId: string (Firebase UID)
- tossUserId: string (토스 연동 시, 선택)
- email: string
- displayName: string
- tier: "free" | "premium"
- totalPulls: number (가챠 총 횟수)
- total5Stars: number (5성 획득 수)
- subscription: 구독 정보 (선택)
  - plan: "monthly" | "yearly"
  - startedAt: Timestamp
  - expiresAt: Timestamp
  - provider: "toss" | "google" | "apple"
- createdAt: Timestamp
- lastActiveAt: Timestamp

**gacha_banners 컬렉션 필드:**
- bannerId: string
- name: string
- bannerType: "character" | "equipment" | "event"
- featuredItems: string[] (픽업 아이템 ID 배열)
- startDate: Timestamp
- endDate: Timestamp
- rates: 확률 정보
  - rarity5: number
  - rarity4: number
  - rarity3: number
- isActive: boolean

**analytics 컬렉션 필드 (일일 집계):**
- date: string (형식: "2025-10-27")
- totalPulls: number
- uniquePlayers: number
- premiumConversions: number
- adRevenue: number
- paymentRevenue: number

#### 5.4.2 Cloudflare D1 스키마 (트랜잭션 데이터)

**참조:**
- 섹션 6 "데이터 모델" 참조
- 테이블: users, gacha_state, user_items, gacha_pull_history, payment_transactions

#### 5.4.3 캐싱 전략

**React Query 캐시 설정:**

**사용자 프로필 (자주 변경):**
- staleTime: 60000ms (1분)

**가챠 상태 (트랜잭션마다 변경):**
- staleTime: 0ms (항상 새로고침)

**배너 정보 (거의 변경 안됨):**
- staleTime: 3600000ms (1시간)

**인벤토리 (자주 변경):**
- staleTime: 30000ms (30초)

### 5.5 보안 설계

#### 5.5.1 인증 & 권한

**Firebase Auth:**
- 이메일/소셜 로그인

**토스 mTLS:**
- 토스페이 결제 시 필수

**Rate Limiting (Cloudflare Workers):**
- IP별 요청 제한 적용
- 가챠: 10 pulls/분 (어뷰징 방지)
- 결제: 5 requests/분 (결제 시도 제한)
- 인증: 20 requests/분 (인증 요청 제한)

#### 5.5.2 가챠 확률 무결성

**서버 사이드 검증:**

**1. 확률 조작 방지:**
- 클라이언트가 확률 조작 불가능
- 서버에서 배너 확률 조회 (fetchBannerRates)

**2. 난수 생성:**
- 서버에서만 난수 생성
- crypto.randomBytes(32) 사용

**3. Pull History 불변 저장:**
- 감사 추적을 위한 이력 저장
- 저장 내용:
  - userId
  - result (결과)
  - randomSeed (난수 시드)
  - timestamp (시간)

#### 5.5.3 데이터 보호
- **전송 암호화**: HTTPS (TLS 1.3)
- **저장 암호화**:
  - Firestore: 자동 암호화
  - D1: Cloudflare 자동 암호화
- **민감 정보**: 결제 정보는 토큰화하여 저장
- **백업**: D1 자동 백업 (Point-in-Time Recovery)

#### 5.5.4 결제 보안

**토스페이 mTLS 인증:**
- clientCert: 환경변수 TOSS_CLIENT_CERT
- clientKey: 환경변수 TOSS_CLIENT_KEY
- ca: 환경변수 TOSS_CA_CERT

**영수증 검증:**
- 구글 플레이: googlePlayVerify() 호출
- 애플 스토어: appleStoreVerify() 호출
- 플랫폼별 영수증 검증 필수


### 5.3 API 엔드포인트 설계

**인증:**

**POST /api/auth/login**
- 요청: tossUserKey (string)
- 응답: userId (string), token (string)

**가챠:**

**POST /api/gacha/pull**
- 요청:
  - userId: string
  - gachaType: string
  - count: number
- 응답:
  - results: GachaResult[]
  - newState: UserGachaState

**GET /api/gacha/state**
- 요청: userId (string), gachaType (string)
- 응답: UserGachaState

**인벤토리:**

**GET /api/inventory/:userId**
- 응답: items (UserItem[])

**결제:**

**POST /api/payment/purchase**
- 요청:
  - userId: string
  - packageId: string
- 응답:
  - orderId: string
  - paymentUrl: string

**POST /api/payment/confirm**
- 요청:
  - orderId: string
  - paymentKey: string
- 응답:
  - success: boolean
  - items: GrantedItem[]

---

## 6. 데이터 모델

### 6.1 데이터베이스 스키마 (Cloudflare D1)

#### users 테이블

**테이블 필드:**
- user_id: TEXT PRIMARY KEY
- toss_user_key: TEXT UNIQUE
- username: TEXT
- email: TEXT

**재화:**
- gems: INTEGER DEFAULT 0
- gold: INTEGER DEFAULT 0
- gacha_tickets: INTEGER DEFAULT 0

**메타 정보:**
- is_premium: BOOLEAN DEFAULT FALSE
- premium_expire_at: INTEGER
- vip_level: INTEGER DEFAULT 0

**통계:**
- total_login_days: INTEGER DEFAULT 0
- last_login_at: INTEGER
- created_at: INTEGER NOT NULL
- updated_at: INTEGER NOT NULL

**인덱스:**
- idx_toss_user_key ON users(toss_user_key)

#### gacha_state 테이블

**테이블 필드:**
- id: INTEGER PRIMARY KEY AUTOINCREMENT
- user_id: TEXT NOT NULL
- gacha_type: TEXT NOT NULL (예: 'character', 'equipment')

**Pity 카운터:**
- pull_count: INTEGER DEFAULT 0
- pity_5star_count: INTEGER DEFAULT 0

**픽업 보장:**
- last_featured_fail: INTEGER DEFAULT 0
- guaranteed_next: BOOLEAN DEFAULT FALSE

**배너 정보:**
- current_banner: TEXT
- last_pull_at: INTEGER

**메타:**
- updated_at: INTEGER NOT NULL

**제약조건:**
- UNIQUE(user_id, gacha_type)

**인덱스:**
- idx_user_gacha ON gacha_state(user_id, gacha_type)

#### user_items 테이블

**테이블 필드:**
- id: INTEGER PRIMARY KEY AUTOINCREMENT
- user_id: TEXT NOT NULL
- item_id: TEXT NOT NULL
- item_type: TEXT NOT NULL (예: 'character', 'weapon', 'accessory')
- rarity: INTEGER NOT NULL

**아이템 상태:**
- level: INTEGER DEFAULT 1
- enhancement: INTEGER DEFAULT 0
- ascension: INTEGER DEFAULT 0

**장착 상태:**
- is_equipped: BOOLEAN DEFAULT FALSE
- equipped_slot: INTEGER

**메타:**
- acquired_at: INTEGER NOT NULL
- is_locked: BOOLEAN DEFAULT FALSE

**외래 키:**
- FOREIGN KEY (user_id) REFERENCES users(user_id)

**인덱스:**
- idx_user_items ON user_items(user_id, item_type)
- idx_item_rarity ON user_items(user_id, rarity)

#### gacha_pull_history 테이블

**테이블 필드:**
- id: INTEGER PRIMARY KEY AUTOINCREMENT
- user_id: TEXT NOT NULL
- gacha_type: TEXT NOT NULL
- banner_id: TEXT NOT NULL

**결과 정보:**
- item_id: TEXT NOT NULL
- rarity: INTEGER NOT NULL
- is_featured: BOOLEAN DEFAULT FALSE
- is_pity: BOOLEAN DEFAULT FALSE

**메타:**
- pull_count: INTEGER (몇 번째 뽑기였는지)
- pulled_at: INTEGER NOT NULL

**외래 키:**
- FOREIGN KEY (user_id) REFERENCES users(user_id)

**인덱스:**
- idx_pull_history ON gacha_pull_history(user_id, pulled_at DESC)

#### payment_transactions 테이블

**테이블 필드:**
- id: INTEGER PRIMARY KEY AUTOINCREMENT
- user_id: TEXT NOT NULL
- order_id: TEXT UNIQUE NOT NULL

**결제 정보:**
- product_id: TEXT NOT NULL
- amount: INTEGER NOT NULL
- currency: TEXT DEFAULT 'KRW'

**플랫폼:**
- platform: TEXT NOT NULL (값: 'toss', 'google', 'apple')
- status: TEXT NOT NULL (값: 'pending', 'completed', 'failed', 'refunded')

**검증:**
- payment_key: TEXT
- receipt: TEXT (Google/Apple 영수증)

**메타:**
- created_at: INTEGER NOT NULL
- completed_at: INTEGER

**외래 키:**
- FOREIGN KEY (user_id) REFERENCES users(user_id)

**인덱스:**
- idx_transactions ON payment_transactions(user_id, created_at DESC)

### 6.2 클라이언트 상태 관리 (Zustand)

**파일:** stores/gameStore.ts

**GameState 인터페이스:**

**유저 정보:**
- user: User | null
- setUser: (user: User) => void

**인벤토리:**
- inventory: UserItem[]
- addItems: (items: UserItem[]) => void

**가챠 상태:**
- gachaState: Record<string, UserGachaState>
- updateGachaState: (type: string, state: UserGachaState) => void

**UI 상태:**
- isLoading: boolean
- setLoading: (loading: boolean) => void

**useGameStore 스토어 구현:**
- create<GameState> 사용
- 초기 상태:
  - user: null
  - inventory: []
  - gachaState: {}
  - isLoading: false
- 상태 업데이트 함수 구현

---

## 7. UI/UX 설계

### 7.1 화면 구조

```
[메인 화면]
├─ [가챠] (핵심)
│   ├─ 배너 선택
│   ├─ 뽑기 (1회/10회)
│   ├─ Pity 카운터 표시
│   └─ 히스토리
│
├─ [인벤토리/컬렉션]
│   ├─ 캐릭터 목록
│   ├─ 장비 목록
│   └─ 도감 (수집률)
│
├─ [게임플레이] (전투/육성 등)
│   ├─ 스테이지 선택
│   └─ 전투 실행
│
├─ [상점]
│   ├─ 보석 구매
│   ├─ 패키지
│   └─ 배틀 패스
│
└─ [커뮤니티]
    ├─ 랭킹
    ├─ 친구
    └─ 프로필 공유
```

### 7.2 핵심 화면 와이어프레임

#### 가챠 화면
```
┌─────────────────────────────────────┐
│  [< 뒤로]     픽업 배너     [히스토리] │
├─────────────────────────────────────┤
│                                     │
│     [배너 이미지 - 픽업 캐릭터]        │
│                                     │
│     "전설의 검사 아리아 픽업!"         │
│     "남은 시간: 72시간"               │
│                                     │
├─────────────────────────────────────┤
│  Pity 카운터                         │
│  ━━━━━━━━━━━━━━━━━━━ 65/80         │
│  "다음 5성까지 15회 남음"             │
│  "다음 픽업 확정: YES"                │
├─────────────────────────────────────┤
│  보유 재화                           │
│  💎 보석: 3,200개                    │
│  🎫 뽑기권: 5장                      │
├─────────────────────────────────────┤
│  [ 1회 뽑기 ]      [ 10회 뽑기 ]      │
│   160 💎            1,600 💎         │
│                                     │
│  [ 광고 보고 무료 뽑기 ] (1/3 남음)   │
└─────────────────────────────────────┘
```

#### 가챠 결과 화면
```
┌─────────────────────────────────────┐
│                                     │
│      [가챠 애니메이션 재생]           │
│      (Lottie Animation)             │
│                                     │
│         ★★★★★                      │
│      [캐릭터 일러스트]                │
│       "아리아 (5성)"                 │
│                                     │
│      [ 확인 ]                        │
│      [ 한 번 더 뽑기 ]                │
└─────────────────────────────────────┘
```

#### 메인 홈 화면
```
┌─────────────────────────────────────────┐
│  [≡]  [게임명]                  [💎320] │
├─────────────────────────────────────────┤
│                                         │
│  ━━━━━━ 픽업 배너 (스와이프) ━━━━━━━    │
│  ┌───────────────────────────────────┐ │
│  │  [배너 이미지]                     │ │
│  │  "전설의 검사 아리아 픽업!"         │ │
│  │  남은 시간: 2일 15시간              │ │
│  └───────────────────────────────────┘ │
│  ●○○○                                  │
│                                         │
│  [ 🎲 가챠 하러 가기 ]                  │
│                                         │
│  ━━━━━━━━ 일일 미션 ━━━━━━━━━━━       │
│  ✅ 로그인 (완료)              💎50    │
│  ⬜ 가챠 3회                   💎100   │
│  ⬜ 전투 5회                   🎫1     │
│                                         │
│  ━━━━━━━━ 빠른 메뉴 ━━━━━━━━━━━       │
│  [📦 인벤토리] [⚔️ 전투] [🏪 상점]     │
│                                         │
└─────────────────────────────────────────┘
  [🎮 게임] [🎲 가챠] [👤 내정보] [⚙️]
```

#### 인벤토리 화면
```
┌─────────────────────────────────────────┐
│  [←]  인벤토리                  [💎320] │
├─────────────────────────────────────────┤
│                                         │
│  [전체] [캐릭터] [장비] [재료]           │
│  ────                                   │
│                                         │
│  정렬: [등급▼] [최근 획득] [레벨]       │
│  필터: [5성] [4성] [미육성]              │
│                                         │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐      │
│  │ ⭐⭐  │ │ ⭐⭐  │ │ ⭐⭐  │ │ ⭐⭐  │      │
│  │ ⭐⭐⭐│ │ ⭐⭐⭐│ │ ⭐⭐░│ │ ⭐░░│      │
│  │[캐릭]│ │[캐릭]│ │[장비]│ │[캐릭]│      │
│  │Lv.50│ │Lv.40│ │+15  │ │Lv.1 │      │
│  └─────┘ └─────┘ └─────┘ └─────┘      │
│                                         │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐      │
│  │ ⭐⭐  │ │ ⭐⭐  │ │ ⭐⭐  │ │ ⭐░░│      │
│  │ ⭐⭐░│ │ ⭐░░│ │ ░░░│ │ ░░░│      │
│  │[장비]│ │[캐릭]│ │[재료]│ │[캐릭]│      │
│  │+10  │ │Lv.30│ │x50  │ │NEW │      │
│  └─────┘ └─────┘ └─────┘ └─────┘      │
│                                         │
│  수집률: 78/150 (52%)                   │
│                                         │
└─────────────────────────────────────────┘
```

#### 캐릭터 상세 화면
```
┌─────────────────────────────────────────┐
│  [←]  캐릭터 상세                       │
├─────────────────────────────────────────┤
│                                         │
│  ┌─────────────────────────────────┐   │
│  │                                 │   │
│  │    [캐릭터 일러스트]              │   │
│  │                                 │   │
│  └─────────────────────────────────┘   │
│                                         │
│  ⭐⭐⭐⭐⭐ "아리아"  Lv. 50/50        │
│  속성: 🔥 화염   직업: 전사              │
│                                         │
│  ━━━━━━━━ 스탯 ━━━━━━━━━━━━━━        │
│  공격력:  1,250  (+350 장비)            │
│  방어력:    850  (+200 장비)            │
│  체력:    5,000                         │
│  치명타:     25%                        │
│                                         │
│  ━━━━━━━━ 스킬 ━━━━━━━━━━━━━━        │
│  🔥 화염 베기 (Lv. 5)                   │
│  ⚡ 번개 폭풍 (Lv. 3)                   │
│  🛡️ 방어 태세 (Lv. 2)                  │
│                                         │
│  ━━━━━━━━ 육성 ━━━━━━━━━━━━━━        │
│  [ 레벨 업 ]  [ 돌파 ]  [ 초월 ]        │
│                                         │
└─────────────────────────────────────────┘
```

#### 상점 화면
```
┌─────────────────────────────────────────┐
│  [←]  상점                      [💎320] │
├─────────────────────────────────────────┤
│                                         │
│  [패키지] [보석] [배틀패스] [뽑기권]     │
│  ────────                               │
│                                         │
│  🎁 한정 특가 (23:15:42 남음)           │
│  ┌─────────────────────────────────┐   │
│  │ 💎 보석 1,200개 + 5성 뽑기권 3장  │   │
│  │                                 │   │
│  │ 원가: ₩49,000 → ₩9,900 (80%↓)  │   │
│  │                                 │   │
│  │          [구매하기 ▶]           │   │
│  └─────────────────────────────────┘   │
│                                         │
│  일반 상품                               │
│  ┌─────────────────────────────────┐   │
│  │ 💎 보석 160개                    │   │
│  │ 첫 구매 2배!                     │   │
│  │                                 │   │
│  │ ₩990     [구매 ▶]               │   │
│  └─────────────────────────────────┘   │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │ 💎 보석 800개 (+160 보너스)      │   │
│  │                                 │   │
│  │ ₩2,900   [구매 ▶]               │   │
│  └─────────────────────────────────┘   │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │ 📺 광고 보고 💎30 + 🎫1 받기     │   │
│  │ 오늘 남은 횟수: 2/3              │   │
│  │          [광고 보기 ▶]          │   │
│  └─────────────────────────────────┘   │
│                                         │
└─────────────────────────────────────────┘
```

#### 배틀패스 화면
```
┌─────────────────────────────────────────┐
│  [←]  배틀패스                  [💎320] │
├─────────────────────────────────────────┤
│                                         │
│  시즌 3: "불의 여신"                     │
│  남은 기간: 25일                         │
│                                         │
│  현재 레벨: 15 / 50                      │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━ (30%)    │
│  다음 레벨까지 경험치: 450 / 1,000      │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │ 프리미엄 구매 시 2배 보상!        │   │
│  │ ₩4,900    [지금 구매 ▶]         │   │
│  └─────────────────────────────────┘   │
│                                         │
│  보상 트랙                               │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━      │
│                                         │
│  Lv.1   Lv.5   Lv.10  Lv.15  Lv.20     │
│   ✅     ✅     ✅     ✅     🔒        │
│  ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌───┐       │
│  │💎 │ │🎫 │ │⭐⭐│ │💎 │ │5성│       │
│  │100│ │x1 │ │캐릭│ │500│ │선택│       │
│  └───┘ └───┘ └───┘ └───┘ └───┘       │
│   무료   무료   무료  💰유료 💰유료      │
│                                         │
│  [ 보상 일괄 수령 ]                     │
│                                         │
└─────────────────────────────────────────┘
```

#### 설정 화면
```
┌─────────────────────────────────────────┐
│  [←]  설정                              │
├─────────────────────────────────────────┤
│                                         │
│  계정                                    │
│  - 토스 계정: user@toss.im              │
│  - 게임 ID: #987654                     │
│  - 서버: Asia-01                        │
│  - [계정 연동]  [로그아웃]               │
│                                         │
│  게임 설정                               │
│  - 🔊 효과음: ████████░░ (80%)          │
│  - 🎵 배경음악: ██████░░░░ (60%)        │
│  - 📳 진동:   [ON / OFF]                │
│  - ⚡ 배터리 절약: [OFF]                 │
│                                         │
│  그래픽 설정                             │
│  - 📊 품질: [저 / 중 / 고 / 최고]       │
│  - 🎬 가챠 연출: [전체 / 간소화 / OFF]   │
│  - 🌟 파티클 효과: [ON / OFF]           │
│  - 📱 프레임: [30fps / 60fps]           │
│                                         │
│  알림 설정                               │
│  - 🔔 푸시 알림: [ON]                   │
│  - ⏰ 에너지 회복 알림: [ON]             │
│  - 🎁 일일 보상 알림: [ON]               │
│                                         │
│  기타                                    │
│  - 📜 이용약관                           │
│  - 🔒 개인정보 처리방침                  │
│  - 📧 고객센터                           │
│  - 💬 커뮤니티 가이드라인                │
│  - ℹ️ 버전: 1.2.5                       │
│  - 🗑️ 캐시 삭제 (512MB)                │
│                                         │
└─────────────────────────────────────────┘
```

### 7.3 애니메이션 및 피드백

#### 가챠 연출

**1. 탭 → 빛 효과:**
- duration: 300ms
- effect: scale + glow

**2. 뽑기 시작:**
- lottie 파일: 'gacha_pull_start.json'
- duration: 2000ms

**3. 등급 연출:**

**5성:**
- lottie 파일: 'reveal_5star.json'
- duration: 3000ms
- haptic: 'heavy'

**4성:**
- lottie 파일: 'reveal_4star.json'
- duration: 2000ms
- haptic: 'medium'

**3성:**
- lottie 파일: 'reveal_3star.json'
- duration: 1000ms
- haptic: 'light'

**4. 아이템 표시:**
- duration: 1500ms
- effect: fade-in + scale

---

## 8. 비용 최적화 전략

### 8.1 서버리스 아키텍처

#### Cloudflare Workers 최적화

**비용:** ₩0 (MAU 10,000까지 무료)

**fetch 핸들러 흐름:**

**1. 요청 검증 (Edge에서 즉시 처리):**
- validateRequest() 호출
- 실패 시 400 응답 반환

**2. 캐시 확인 (KV - 무료):**
- getCacheKey()로 캐시 키 생성
- env.CACHE.get()으로 캐시 조회
- 캐시 히트 시 즉시 응답 반환 (JSON)

**3. 비즈니스 로직 (D1 - 무료):**
- processGacha() 호출하여 결과 생성

**4. 캐시 저장:**
- env.CACHE.put()으로 결과 저장
- expirationTtl: 300초 (5분)
- JSON 직렬화하여 저장

**5. 응답 반환:**
- JSON 형식으로 결과 반환

### 8.2 클라이언트 사이드 처리

#### 가챠 애니메이션

**전략:**
- ❌ 서버에서 애니메이션 생성 (비용 발생)
- ✅ 클라이언트에서 Lottie로 처리 (비용 0)

**GachaAnimation 컴포넌트:**
- import: lottie-react-native
- Props: result
- LottieView 사용:
  - source: `./animations/${result.rarity}star.json`
  - autoPlay: true
  - loop: false
  - onAnimationFinish: showResult() 호출

#### 이미지 최적화

**포맷:**
- WebP (PNG 대비 30% 크기 감소)

**최대 크기 제한:**
- 캐릭터: 500KB 이하
- 아이콘: 50KB 이하
- 배경: 200KB 이하

**로딩 전략:**
- loading: 'lazy' (지연 로딩)
- 초기: 필수 이미지만 (10MB)
- 추가: 나머지는 사용 시 다운로드 (온디맨드)

### 8.3 비용 시뮬레이션

#### MAU 10,000 시나리오
```
Cloudflare Workers:
- 요청: 10,000 유저 × 50 요청/일 × 30일 = 15,000,000 요청/월
- 무료 한도: 10,000,000 요청/월
- 초과분: 5,000,000 요청 × $0.50/백만 = $2.50 (₩3,250)

Cloudflare D1:
- 읽기: 10,000 유저 × 100 읽기/일 × 30일 = 30,000,000 읽기/월
- 무료 한도: 150,000,000 읽기/월 ✅ 무료

Cloudflare R2:
- 저장: 5GB (캐릭터 이미지 등)
- 무료 한도: 10GB ✅ 무료

───────────────────────────────────
총 서버 비용: ₩3,250/월
```

#### MAU 50,000 시나리오
```
Cloudflare Workers Pro: $5/월 (₩6,500)
D1: ₩0 (무료 한도 내)
R2: ₩500 (15GB)
───────────────────────────────────
총 서버 비용: ₩7,000/월
```

---

## 9. 수익화 전략

### 9.1 수익 모델 구조

**Primary: 가챠 (70% 수익)**

**패키지 목록:**
- 스타터: ₩990, 보석 600개, 첫 구매 보너스 2배
- 스몰: ₩2,900, 보석 1,500개, 보너스 200개
- 미디엄: ₩5,900, 보석 3,200개, 보너스 500개
- 라지: ₩11,900, 보석 7,000개, 보너스 1,200개

**목표:**
- ARPU: 월 평균 ₩5,000
- 전환율: 30% (1회 이상 결제)

**Secondary: 배틀 패스 (20% 수익)**
- 가격: ₩4,900
- 기간: 30일
- 보상: 5성 캐릭터 선택권 + 보석 3,000개
- 목표 전환율: 5%

**Tertiary: 광고 (10% 수익, 무료 유저)**
- 일일 제한: 3회
- 광고당 보상: 보석 100개
- eCPM: ₩25 (보상형)
- 월 예상 수익: ₩525,000 (MAU 10,000 기준)

### 9.2 AdMob 통합

**라이브러리:**
- react-native-google-mobile-ads

**WatchAdForGems 컴포넌트:**

**광고 객체 생성:**
- RewardedAd.createForAdRequest('ca-app-pub-XXX/YYY')

**useEffect 훅:**
- 이벤트 리스너 등록: AdEventType.EARNED_REWARD
- 보상 콜백: grantGems(userId, 100) 호출 (보석 100개 지급)
- 광고 로드: rewarded.load()
- 정리: unsubscribe 반환

**UI:**
- 버튼 텍스트: "광고 보고 보석 100개 받기 (3/3 남음)"
- onPress: rewarded.show() 호출

### 9.3 결제 통합

#### 토스페이 (웹)

**라이브러리:**
- @toss/toss-apps-sdk

**purchasePackage 함수:**

**1. 패키지 조회:**
- packages 배열에서 packageId로 검색

**2. 결제 요청 (TossPay.requestPayment):**
- amount: pkg.price
- orderName: `${pkg.gems}개 보석 팩`
- orderId: `GEM_${Date.now()}_${userId}`
- successUrl: '/payment/success'
- failUrl: '/payment/fail'

**3. 결제 성공 시:**
- 보석 지급: grantGems(userId, pkg.gems + pkg.bonus)
- GA4 이벤트 트래킹: trackPurchase(userId, pkg)

#### Google/Apple IAP (네이티브)

**라이브러리:**
- react-native-iap

**상품 ID:**
- 'gem_pack_small'
- 'gem_pack_medium'
- 'gem_pack_large'

**purchaseGems 함수:**
- RNIap.requestPurchase({ sku: productId }) 호출
- try-catch로 에러 처리

**구매 완료 리스너 (useEffect):**

**purchaseUpdatedListener 등록:**
1. 구매 이벤트 수신
2. 영수증 검증: verifyPurchase(purchase.transactionReceipt)
3. 검증 성공 시:
   - 보석 지급
   - 트랜잭션 완료: RNIap.finishTransaction({ purchase })

**정리:**
- subscription.remove() 호출

### 9.4 GA4 이벤트 트래킹

**라이브러리:**
- @react-native-firebase/analytics

**가챠 시작 이벤트:**
- 이벤트명: 'gacha_pull_start'
- 파라미터:
  - gacha_type: 'character'
  - pull_count: 10
  - gems_spent: 1600

**가챠 완료 이벤트:**
- 이벤트명: 'gacha_pull_complete'
- 파라미터:
  - gacha_type: 'character'
  - results: JSON.stringify(results)
  - rarity_5_count: results에서 rarity === 5인 개수

**결제 완료 이벤트:**
- 이벤트명: 'purchase'
- 파라미터:
  - transaction_id: orderId
  - value: amount
  - currency: 'KRW'
  - items: 배열
    - item_id: productId
    - item_name: productName
    - price: amount

### 9.5 수익 예측 (MAU 10,000)

```
무료 유저 (70%): 7,000명
  - 광고 수익: ₩525,000

소액 과금 유저 (25%): 2,500명
  - 월 평균 ₩5,000
  - 수익: ₩12,500,000

고액 과금 유저 (5%): 500명
  - 월 평균 ₩50,000
  - 수익: ₩25,000,000

───────────────────────────────────
총 월 수익: ₩38,025,000

비용:
  - 서버: ₩3,250
  - 결제 수수료 (3%~15%): ₩4,125,000
───────────────────────────────────
순이익: ₩33,897,750 (약 ₩3,400만)
```

---

## 10. 개발 로드맵

### 10.1 Phase 1: MVP 개발 (4주)

#### Week 1: 기초 설정
- [ ] 프로젝트 생성 (Expo + TypeScript)
- [ ] Cloudflare Workers 설정
- [ ] D1 Database 스키마 생성
- [ ] 토스 로그인 연동
- [ ] 기본 UI 프레임워크 설정

#### Week 2: 가챠 시스템
- [ ] 가챠 로직 구현 (Pity 포함)
- [ ] 가챠 UI 및 애니메이션
- [ ] 아이템 풀 데이터 작성
- [ ] 인벤토리 시스템

#### Week 3: 게임플레이 (전투/육성)
- [ ] 캐릭터 성장 시스템
- [ ] 전투 시스템 (또는 게임 메커니즘)
- [ ] 스테이지/레벨 설계
- [ ] 보상 시스템

#### Week 4: 통합 및 테스트
- [ ] 시스템 통합
- [ ] 데이터 밸런싱
- [ ] 버그 수정
- [ ] 내부 테스트

### 10.2 Phase 2: 수익화 통합 (2주)

#### Week 5: 광고 및 분석
- [ ] AdMob 통합
- [ ] GA4 이벤트 설정
- [ ] 광고 배치 테스트
- [ ] 분석 대시보드 설정

#### Week 6: 결제
- [ ] 토스페이 통합
- [ ] Google/Apple IAP 통합
- [ ] 영수증 검증 구현
- [ ] 결제 플로우 테스트

### 10.3 Phase 3: 커뮤니티 기능 (2주)

#### Week 7: 소셜 기능
- [ ] 랭킹 시스템
- [ ] 친구 시스템
- [ ] 컬렉션 공유 기능
- [ ] 프로필 화면

#### Week 8: PvP/협력
- [ ] PvP 시스템 (또는 길드)
- [ ] 실시간 매칭 (간단한 버전)
- [ ] 리더보드
- [ ] 주간 보상

### 10.4 Phase 4: 런칭 준비 (1주)

#### Week 9
- [ ] 토스 앱인토스 검수 준비
- [ ] 최종 버그 수정
- [ ] 성능 최적화
- [ ] 검수 제출

**총 개발 기간**: 9주

---

## 11. KPI 및 성공 지표

### 11.1 핵심 지표

#### 사용자 지표

**MAU (월간 활성 사용자):**
- 목표: 10,000
- 보수적: 5,000
- 낙관적: 20,000

**DAU/MAU 비율:**
- 목표: 30%
- 벤치마크: 일반 가챠 게임 25~35%

**리텐션:**
- D1 (1일): 목표 60%, 벤치마크 60%
- D7 (7일): 목표 50%, 벤치마크 50%
- D30 (30일): 목표 30%, 벤치마크 30%

**세션:**
- 평균 세션 시간: 15분
- 일일 세션 수: 3회

#### 수익 지표

**ARPU (평균 사용자당 수익):**
- 목표: ₩3,800
- 보수적: ₩2,000
- 낙관적: ₩5,000

**ARPPU (평균 유료 사용자당 수익):**
- 목표: ₩12,000

**전환율:**
- 1회 이상 결제: 30%
- 정기 구매: 5%

**LTV (생애 가치):**
- 목표: ₩50,000 (6개월)

#### 참여 지표

**일일 가챠 횟수:**
- 목표: 5회
- 무료 유저: 3회
- 유료 유저: 10회

**컬렉션 달성률:**
- 목표: 40%

**일일 전투 횟수:**
- 목표: 10회

### 11.2 GA4 대시보드 설정

#### 필수 추적 이벤트

**핵심 이벤트:**
- first_open
- session_start
- gacha_pull_start
- gacha_pull_complete
- purchase

**참여 이벤트:**
- level_up
- character_ascension
- battle_start
- battle_complete

**수익화 이벤트:**
- ad_impression
- ad_reward
- premium_viewed

**소셜 이벤트:**
- collection_shared
- friend_added
- ranking_viewed

---

## 12. 리스크 및 대응 방안

### 12.1 기술 리스크

#### Risk 1: React Native 성능 문제
**리스크**: 복잡한 애니메이션 시 프레임 드롭
**대응**:
- Lottie 애니메이션 최적화 (30fps)
- react-native-reanimated 사용
- 필요 시 네이티브 모듈 개발

#### Risk 2: 서버리스 Cold Start
**리스크**: Cloudflare Workers 초기 실행 지연
**대응**:
- Edge Runtime 사용 (Cold Start 없음)
- 캐싱 적극 활용 (KV)
- 중요 API만 Workers 사용

### 12.2 비즈니스 리스크

#### Risk 1: 낮은 전환율
**리스크**: 무료 → 유료 전환율 < 10%
**대응**:
- 스타터 팩 할인 (₩990, 2배 보너스)
- 광고 보상 축소 (무료 유저 압박)
- 배틀 패스로 장기 가치 제공

#### Risk 2: 높은 이탈률
**리스크**: D7 리텐션 < 30%
**대응**:
- 일일 로그인 보상 강화
- 신규 콘텐츠 주간 업데이트
- 푸시 알림 (토스 메시지)

### 12.3 법적/규제 리스크

#### Risk 1: 가챠 규제
**리스크**: 한국 게임물관리위원회 심의
**대응**:
- 확률 완전 공개
- Pity 시스템 명시
- 미성년자 결제 제한

#### Risk 2: 개인정보 보호
**리스크**: GDPR, 개인정보보호법
**대응**:
- 최소 정보 수집
- 토스 로그인 활용 (인증 위임)
- 개인정보 처리방침 명시

---

## 📋 체크리스트

### 기획 완료
- [ ] 게임 콘셉트 확정
- [ ] 가챠 시스템 설계 완료
- [ ] 수익 모델 검증
- [ ] 기술 스택 확정

### 개발 준비
- [ ] Expo 프로젝트 생성
- [ ] Cloudflare Workers 설정
- [ ] D1 Database 스키마 작성
- [ ] 토스 API 키 발급

### 수익화 준비
- [ ] AdMob 계정 생성
- [ ] GA4 프로젝트 생성
- [ ] 토스페이 계정
- [ ] Google/Apple 개발자 계정

### 런칭 준비
- [ ] 토스 앱인토스 콘솔 등록
- [ ] mTLS 인증서 등록
- [ ] IP 화이트리스트 등록
- [ ] 검수 체크리스트 확인

---

**END OF TEMPLATE**

이 템플릿을 사용하여 10개 GACHA 게임의 상세 기획서를 작성하세요.
