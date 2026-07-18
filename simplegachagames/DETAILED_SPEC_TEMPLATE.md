# [게임명] 상세 기획서

> **작성일**: YYYY-MM-DD
> **게임 타입**: Simple GACHA 게임
> **개발 플랫폼**: React Native (토스 앱인토스)

---

## 1. 개요

### 게임 컨셉
[1-2문장으로 게임 핵심 컨셉 설명]

### 핵심 특징
- **테마**: [게임 테마]
- **타겟 유저**: [연령대, 성별, 성향]
- **장르**: Simple GACHA + [추가 요소]
- **개발 기간**: [X주]
- **예상 MAU**: [X,XXX]
- **예상 ARPU**: ₩[X,XXX]
- **예상 월 매출**: ₩[XX,XXX,XXX]

### USP (Unique Selling Point)
1. [차별화 요소 1]
2. [차별화 요소 2]
3. [차별화 요소 3]

---

## 2. 시장 분석

### 타겟 시장
- **규모**: [시장 규모]
- **성장률**: [연간 성장률]
- **경쟁 상황**: [경쟁 게임 분석]

### 경쟁 게임 분석

| 게임명 | 장점 | 단점 | 차별화 전략 |
|--------|------|------|------------|
| [게임1] | [장점] | [단점] | [우리 게임의 차별점] |
| [게임2] | [장점] | [단점] | [우리 게임의 차별점] |

### 시장 기회
- [기회 요소 1]
- [기회 요소 2]
- [기회 요소 3]

---

## 3. 핵심 메커니즘

### 코어 루프 (Core Loop)

```
[단계 1] → [단계 2] → [단계 3] → [단계 4] → [반복]

예시:
가챠 뽑기 → 캐릭터 획득 → 강화/진화 → 전투/도전 → 보상 획득 → 반복
```

### 핵심 게임플레이

#### [기능 1 이름]
```
설명:
[기능 설명]

플레이 방식:
1. [단계 1]
2. [단계 2]
3. [단계 3]
```

#### [기능 2 이름]
```
설명:
[기능 설명]

플레이 방식:
1. [단계 1]
2. [단계 2]
3. [단계 3]
```

### 상세 사용자 플로우 다이어그램

#### 1. 전체 Simple GACHA 게임 플로우

```mermaid
graph TD
    A[앱 시작] --> B{로그인 상태?}
    B -->|아니오| C[토스 로그인]
    B -->|예| D[메인 화면]
    C --> D
    D --> E{일일 보상}
    E --> F[출석 체크]
    F --> G[무료 가챠권 지급]
    G --> H[메인 화면 표시]
    H --> I{사용자 액션}
    I --> J[가챠 뽑기]
    I --> K[인벤토리]
    I --> L[강화/진화]
    I --> M[미니 게임]
    I --> N[랭킹]
    I --> O[상점]
    J --> P[아이템 획득]
    P --> K
    K --> Q[아이템 확인]
    Q --> L
    L --> R[능력치 증가]
    R --> M
    M --> S[보상 획득]
    S --> T{재화 획득}
    T --> J
    N --> U[랭킹 확인]
    U --> V[보상 수령]
    V --> H
    O --> W{결제 or 광고}
    W --> X[재화 획득]
    X --> J
```

#### 2. 가챠 실행 플로우 (Simple)

```mermaid
graph TD
    A[가챠 화면] --> B{가챠권 or 보석}
    B -->|가챠권| C[무료 가챠권 사용]
    B -->|보석| D{보석 확인}
    D -->|부족| E[보석 획득 방법]
    E -->|광고| F[광고 시청]
    E -->|결제| G[보석 구매]
    E -->|퀘스트| H[일일 미션]
    F --> I[보석 획득]
    G --> I
    H --> I
    D -->|충분| J[가챠 실행]
    C --> J
    I --> J
    J --> K{Pity 확인}
    K -->|70-89회| L[Soft Pity]
    K -->|90회| M[Hard Pity 확정]
    K -->|0-69회| N[기본 확률]
    L --> O[확률 증가 추첨]
    M --> P[6★ 확정]
    N --> O
    O --> Q{결과}
    Q -->|6★| R[Pity 리셋]
    Q -->|5★ 이하| S[Pity +1]
    R --> T[가챠 애니메이션]
    P --> T
    S --> T
    T --> U[결과 표시]
    U --> V{NEW?}
    V -->|Yes| W[도감 등록]
    V -->|No| X[중복 처리]
    W --> Y[인벤토리 추가]
    X --> Z{자동 변환}
    Z --> AA[강화 재료로 변환]
    AA --> Y
    Y --> AB{계속?}
    AB -->|Yes| A
    AB -->|No| AC[메인 화면]
```

#### 3. 강화/진화 플로우

```mermaid
graph TD
    A[아이템 선택] --> B[강화/진화 옵션]
    B --> C[레벨업]
    B --> D[진화]
    B --> E[초월]
    C --> F{재료 확인}
    F -->|부족| G[재료 부족]
    G --> H{재료 획득}
    H -->|가챠| I[중복 뽑기]
    H -->|던전| J[재료 던전]
    H -->|광고| K[광고 시청]
    I --> L[재료 획득]
    J --> L
    K --> L
    F -->|충분| M[레벨업 실행]
    L --> M
    M --> N[스탯 증가]
    N --> O[강화 완료]
    D --> P{진화 조건}
    P -->|최대 레벨| Q[레벨 MAX 확인]
    P -->|중복 아이템| R[중복 보유 확인]
    Q --> S{조건 충족?}
    R --> S
    S -->|Yes| T[진화 실행]
    S -->|No| U[조건 미달]
    T --> V[등급 상승]
    V --> W[외형 변화]
    W --> O
    E --> X{초월 재료}
    X --> Y[동일 아이템 5개]
    Y --> Z{보유?}
    Z -->|Yes| AA[초월 실행]
    Z -->|No| AB[가챠 필요]
    AA --> AC[별 추가]
    AC --> AD[능력치 +10%]
    AD --> O
```

#### 4. 미니 게임 플로우 (Simple)

```mermaid
graph TD
    A[미니 게임 선택] --> B{게임 타입}
    B --> C[매칭 퍼즐]
    B --> D[타이밍 게임]
    B --> E[간단 RPG 전투]
    C --> F[퍼즐 스테이지]
    D --> G[타이밍 스테이지]
    E --> H[전투 스테이지]
    F --> I{클리어?}
    G --> I
    H --> I
    I -->|성공| J[별 개수 판정]
    I -->|실패| K[재도전 or 나가기]
    J --> L{3성?}
    L -->|Yes| M[최고 보상]
    L -->|No| N[일반 보상]
    M --> O[보상 지급]
    N --> O
    O --> P{광고 2배?}
    P -->|Yes| Q[보상형 광고]
    P -->|No| R[보상 수령]
    Q --> S[2배 보상]
    S --> T[결과 화면]
    R --> T
    T --> U{다음 스테이지?}
    U -->|Yes| A
    U -->|No| V[메인 화면]
    K --> V
```

#### 5. 일일 미션 플로우

```mermaid
graph TD
    A[앱 오픈] --> B{첫 방문?}
    B -->|Yes| C[출석 체크 팝업]
    B -->|No| D[메인 화면]
    C --> E[연속 출석일 확인]
    E --> F{Day 7?}
    F -->|Yes| G[특별 보상]
    F -->|No| H[일반 보상]
    G --> I[보상 수령]
    H --> I
    I --> J[일일 미션 표시]
    J --> K[미션 목록]
    K --> L[미션 1: 가챠 3회]
    K --> M[미션 2: 강화 5회]
    K --> N[미션 3: 미니게임 3회]
    L --> O{완료?}
    M --> O
    N --> O
    O -->|Yes| P[보상 수령 가능]
    O -->|No| Q[진행도 표시]
    P --> R[보상 지급]
    R --> S{전체 완료?}
    S -->|Yes| T[일일 완료 보너스]
    S -->|No| U[메인 화면]
    T --> U
    Q --> U
    D --> U
```

#### 6. 랭킹 시스템 플로우

```mermaid
graph TD
    A[랭킹 화면] --> B{랭킹 타입}
    B --> C[파워 랭킹]
    B --> D[컬렉션 랭킹]
    B --> E[시즌 랭킹]
    C --> F[전체 파워 계산]
    F --> G[랭킹 표시]
    D --> H[도감 완성도]
    H --> G
    E --> I[시즌 포인트]
    I --> G
    G --> J[나의 랭킹]
    J --> K{보상 가능?}
    K -->|Yes| L[주간/시즌 보상]
    K -->|No| M[순위 확인만]
    L --> N[보상 수령]
    N --> O{공유?}
    M --> O
    O -->|Yes| P[SNS 공유]
    O -->|No| Q[랭킹 화면]
    P --> R[공유 보상]
    R --> Q
```

#### 7. 상점 구매 플로우

```mermaid
graph TD
    A[상점 진입] --> B[상품 카테고리]
    B --> C[보석 팩]
    B --> D[가챠권 팩]
    B --> E[재료 팩]
    B --> F[월정액 패스]
    C --> G[패키지 선택]
    D --> G
    E --> G
    F --> G
    G --> H{첫 구매?}
    H -->|Yes| I[2배 보너스 표시]
    H -->|No| J[일반 가격]
    I --> K[구매 확인]
    J --> K
    K --> L{플랫폼}
    L -->|Android| M[Google Play]
    L -->|iOS| N[Apple StoreKit]
    L -->|Web| O[토스페이]
    M --> P[결제 진행]
    N --> P
    O --> P
    P --> Q{결제 성공?}
    Q -->|실패| R[실패 메시지]
    Q -->|성공| S[영수증 검증]
    S --> T{검증 성공?}
    T -->|실패| U[고객센터]
    T -->|성공| V[아이템 지급]
    V --> W[GA4 이벤트]
    W --> X[구매 감사]
    X --> Y[상점 복귀]
    R --> Y
    U --> Y
```

#### 8. 광고 시청 플로우

```mermaid
graph TD
    A[광고 버튼] --> B{광고 종류}
    B --> C[무료 가챠권]
    B --> D[보석 획득]
    B --> E[재화 2배]
    C --> F{일일 제한 확인}
    D --> F
    E --> F
    F -->|제한 초과| G[내일 다시]
    F -->|가능| H[광고 로드]
    H --> I{광고 준비?}
    I -->|실패| J[광고 없음]
    I -->|성공| K[광고 시청]
    K --> L{완료 시청?}
    L -->|중간 닫기| M[보상 없음]
    L -->|완료| N[보상 지급]
    N --> O[남은 횟수 -1]
    O --> P[보상 획득 팝업]
    P --> Q[메인 화면]
    M --> Q
    J --> Q
    G --> Q
```

### 세컨더리 루프 설계

#### 일일 루프 (Daily Loop)
```
로그인 보상
  ↓
무료 가챠 1회
  ↓
일일 퀘스트 (간단한 3개)
  ↓
광고 시청 보너스 (3-5회)
  ↓
일일 전투 도전 (5회)
  ↓
출석 체크 보상
```

**목표**: 매일 15-30분 플레이, 가챠 욕구 유지

#### 주간 루프 (Weekly Loop)
```
주간 미션 (누적 보상)
  ↓
주간 랭킹 경쟁
  ↓
특별 배너 픽업 (주 1회 교체)
  ↓
친구 대결 (주간 보상)
  ↓
주간 보상 수령
```

**목표**: 컬렉션 목표 제공, 경쟁 심리 자극

#### 월간 루프 (Monthly Loop)
```
월간 패스 진행
  ↓
시즌 한정 캐릭터/아이템
  ↓
월간 랭킹 최종 정산
  ↓
신규 콘텐츠 추가 (캐릭터/스킨)
  ↓
시즌 종료 보상
```

**목표**: 장기 과금 유도, 신규 콘텐츠 기대감

---

## 4. 가챠 시스템 상세 설계

### 4.1. 확률 체계

```
등급 구조:
- 1★ (일반): [확률]%
- 2★ (고급): [확률]%
- 3★ (희귀): [확률]%
- 4★ (영웅): [확률]%
- 5★ (전설): [확률]%
- 6★ (신화): [확률]%
```

### 4.2. Pity 시스템

**Pity 시스템 로직:**
- **Soft Pity (70-79회)**:
  - pullCount가 70 이상 80 미만일 때
  - mythicRate = 0.5% + (pullCount - 70) × 0.5%
  - 예: 70회(0.5%), 75회(3%), 79회(5%)
- **Hard Pity (80회)**:
  - pullCount가 80일 때
  - guaranteedMythic = true (6★ 확정)
- **천장 이월**:
  - bannerChange 시 keepPityCounter = true
  - 배너 변경해도 카운트 유지

### 4.3. 가챠 재화

**무료 재화 (Free Gems)**:
- 일일 로그인: [X]개/일
- 일일 퀘스트: [X-X]개/일
- 이벤트: [X-X]개
- 광고 시청: [X]개/회
- 1회 가챠 비용: [X]개

**유료 재화 (Premium Gems)**:
- 실제 돈으로 구매
- 1:1 비율 또는 보너스 제공
- 가챠 전용

### 4.4. 가챠 배너

**배너 종류**:
1. **일반 배너**: 상시 운영, 모든 캐릭터
2. **픽업 배너**: 특정 캐릭터 확률 UP (기간 한정)
3. **신규 배너**: 신규 캐릭터 출시 시

---

## 5. 수집 요소 설계

### 5.1. [수집 아이템] 종류

**카테고리별 분류**:
```
[카테고리 1]:
- [아이템명]: [설명]
- [아이템명]: [설명]

[카테고리 2]:
- [아이템명]: [설명]
- [아이템명]: [설명]

총 [X]종 (초기 버전)
```

### 5.2. 등급별 분포

| 등급 | 개수 | 비율 | 용도 |
|------|------|------|------|
| 1★ | [X]종 | [X]% | 초반 진행 |
| 2★ | [X]종 | [X]% | 초반~중반 |
| 3★ | [X]종 | [X]% | 중반 핵심 |
| 4★ | [X]종 | [X]% | 후반 핵심 |
| 5★ | [X]종 | [X]% | 엔드게임 |
| 6★ | [X]종 | [X]% | 컬렉션/자랑 |

### 5.3. 도감 시스템

**도감 완성 보상**:
```
- [X]개 수집: [보상]
- [X]개 수집: [보상]
- [X]개 수집: [보상]
- 전체 수집: [레전더리 보상]
```

---

## 6. 성장 시스템

### 6.1. 레벨업 시스템

```
경험치 획득:
- 경험치 아이템 사용
- 중복 저등급 아이템 합성
- 전투 승리 (소량)

레벨 캡:
- 초기: Lv. [X]
- 진화 1단계: Lv. [X]
- 진화 2단계: Lv. [X]
- 진화 3단계: Lv. [X]
- 최종: Lv. [X]
```

### 6.2. 진화 시스템

```
재료 요구사항:
- 동일 아이템 중복 x [X]개
- 진화석 (등급별 다름)
- 골드 (게임 내 재화)

효과:
- 레벨 캡 증가
- 스탯 상승: +[X]%
- 외형 변화
- [추가 효과]
```

### 6.3. 강화 시스템

```
재료:
- 강화석 (일반/고급/희귀)
- 골드

효과:
- 공격력: +[X]%
- 방어력: +[X]%
- HP: +[X]%
- 최대 강화: +[X] (누적 [X]% 증가)
```

### 6.4. [추가 성장 시스템]

[게임 특유의 성장 시스템이 있다면 추가]

```
예시: 합성 시스템
- 동일 등급 [X]개 → 상위 등급 1개 (확률 [X]%)
- 성공 시: [효과]
- 실패 시: [결과]
```

---

## 7. 전투/도전 시스템

### 7.1. 전투 메커니즘

**타입**: [자동 전투 / 스탯 비교 / 기타]

```
전투 흐름:
1. [단계 1]
2. [단계 2]
3. [단계 3]
4. 결과 산출

전투 로직:
- [로직 설명]
- 속성 상성: [상성 구조]
- 승패 조건: [조건]
```

### 7.2. 스테이지 구성

**스테이지 종류**:
1. **일반 스테이지**: [설명]
2. **챌린지 스테이지**: [설명]
3. **보스 스테이지**: [설명]

**보상 체계**:
```
- 일반 스테이지: [보상]
- 챌린지: [보상]
- 보스: [보상]
```

---

## 8. 랭킹 & 소셜 시스템

### 8.1. 랭킹 시스템

**계산 방식**:
```
랭킹 점수 = [계산 공식]

예시:
전투력 = SUM(아이템별 스탯) x 보유 개수 보너스
```

**랭킹 보상**:
| 순위 | 보상 |
|------|------|
| Top 1-10 | [보상] |
| Top 11-100 | [보상] |
| Top 101-1000 | [보상] |
| 전체 | [참여 보상] |

### 8.2. PvP 시스템 (비동기)

```
방식:
1. 방어 팀 설정
2. 다른 유저가 AI로 도전
3. 승리 시 랭킹 상승
4. 패배 시 랭킹 하락 (소폭)

보상:
- 승리: [보상]
- 패배: [참여 보상]
```

### 8.3. 소셜 기능

**자랑하기**:
```
기능:
- 희귀 아이템 획득 공유
- 팀 구성 공유
- 토스 피드 / SNS 공유

보상:
- 공유 1회당 [X] Free Gems
- 일일 [X]회 제한
```

**친구 시스템** (선택):
```
- 친구 추가
- 친구 방문
- 선물 교환 (일일 1회)
```

---

## 5. 기술 아키텍처

### 5.1 전체 아키텍처 다이어그램

```
┌─────────────────────────────────────────────┐
│          React Native 앱 (Expo)             │
│  - UI/UX (Tamagui / NativeWind)             │
│  - 상태 관리 (Zustand)                        │
│  - 캐싱 (React Query)                        │
│  - 게임 엔진 (React Native Reanimated + Skia)│
└─────────────────┬───────────────────────────┘
                  │ HTTPS
                  ↓
┌─────────────────────────────────────────────┐
│      Cloudflare Workers (서버리스)           │
│  - 비즈니스 로직 (가챠, 강화, PvP)             │
│  - Rate Limiting                             │
│  - 캐싱 (KV Store)                           │
└──────┬──────────────────┬───────────────────┘
       │                  │
       ↓                  ↓
┌──────────────┐   ┌─────────────────┐
│ Cloudflare D1│   │ Cloudflare R2   │
│ (게임 데이터) │   │ (에셋 저장소)     │
└──────────────┘   └─────────────────┘

통합 서비스:
- Firebase Auth (인증)
- 토스 로그인 API (토스 유저 연동)
- AdMob (광고)
- Google Analytics 4 (분석)
- 토스페이 (결제)
- Google Play Billing (안드로이드 IAP)
- Apple StoreKit (iOS IAP)
```

### 5.2 기술 스택 상세

#### 5.2.1 프론트엔드 (클라이언트)
**기술 스택:**
- **프레임워크**: React Native 0.76+ (Expo SDK 51+)
- **언어**: TypeScript 5.0+
- **UI 라이브러리**: Tamagui (컴포넌트) / NativeWind (Tailwind)
- **상태 관리**: Zustand (전역) + React Query (서버 상태)
- **애니메이션**: React Native Reanimated 3.0 (고성능)
- **그래픽**: React Native Skia (2D 렌더링)
- **네비게이션**: @react-navigation/native 6.0
- **로컬 DB**: AsyncStorage (키-밸류) + WatermelonDB (복잡한 데이터)
- **HTTP 클라이언트**: tRPC + React Query

#### 5.2.2 백엔드 (서버리스)
**기술 스택:**
- **컴퓨팅**: Cloudflare Workers (엣지 컴퓨팅)
- **프레임워크**: Hono.js (경량 라우팅, Workers 최적화)
- **API 스타일**: tRPC (타입 안전)
- **인증**: Firebase Admin SDK + 토스 OAuth
- **보안**: mTLS (토스페이), Rate Limiting (CF Workers)

#### 5.2.3 데이터베이스
**Cloudflare D1 (SQLite):**
- **주 데이터베이스**: Cloudflare D1 (SQLite)
- **사용 사례**:
  - 유저 정보 (재화, 레벨, 통계)
  - 가챠 카운터 (Pity 시스템)
  - 인벤토리 (캐릭터/아이템)
  - 랭킹 데이터
  - 결제 내역
- **무료 한도**: 150,000,000 읽기/월, 5,000,000 쓰기/월
- **비용**: ₩0 (MAU 100K까지)

#### 5.2.4 파일 저장소
**Cloudflare R2 (S3 호환):**
- **저장소**: Cloudflare R2 (S3 호환)
- **저장 대상**:
  - 캐릭터 이미지 (WebP 포맷)
  - 가챠 애니메이션 (Lottie JSON)
  - 배경 음악 (MP3)
  - 효과음 (WebM)
- **무료 한도**: 10GB 저장 + 1,000만 Class A 작업/월
- **비용**: ₩0 (일반 게임)

#### 5.2.5 인증
**인증 방식:**
- **방법 1**: Firebase Auth (이메일/소셜 로그인)
- **방법 2**: 토스 로그인 API (토스 앱 전용)
- **무료 한도**: Firebase Auth - 무제한
- **mTLS**: 토스페이 결제 시 필수 (클라이언트 인증서)

#### 5.2.6 모니터링 & 분석
**모니터링 도구:**
- **분석**: Google Analytics 4 (무료)
- **오류 추적**: Sentry (월 5,000 에러 무료)
- **성능 모니터링**: Firebase Performance Monitoring (무료)
- **로그**: Cloudflare Workers Logs (무료)

#### 5.2.7 개발 도구
**개발 도구:**
- **버전 관리**: Git + GitHub
- **CI/CD**: EAS Build (Expo) + Cloudflare Pages (Workers)
- **테스트**: Jest + React Native Testing Library
- **린팅**: ESLint + Prettier
- **타입 체크**: TypeScript 5.0+

### 5.3 API 엔드포인트 설계

**API 엔드포인트 목록:**

**인증:**
- **POST /api/auth/login**
  - Request: tossUserKey (string)
  - Response: userId (string), token (string)

**가챠:**
- **POST /api/gacha/pull**
  - Request: userId (string), pullType ('single' | 'multi')
  - Response: results (GachaResult[]), newPityCount (number)

- **GET /api/gacha/state**
  - Request: userId (string)
  - Response: pityCount (number), freeGems (number), premiumGems (number)

**인벤토리:**
- **GET /api/inventory/:userId**
  - Response: items (InventoryItem[])

**강화/진화:**
- **POST /api/character/enhance**
  - Request: userId (string), itemId (string)
  - Response: success (boolean), newLevel (number), newStats (Stats)

- **POST /api/character/evolve**
  - Request: userId (string), itemId (string)
  - Response: success (boolean), newStage (number), newStats (Stats)

**랭킹:**
- **GET /api/ranking**
  - Request: type ('power' | 'collection')
  - Response: rankings (RankingEntry[])

**PvP:**
- **POST /api/pvp/battle**
  - Request: userId (string), opponentId (string)
  - Response: result ('win' | 'lose'), rewards (Reward[])

**퀘스트:**
- **POST /api/quest/complete**
  - Request: userId (string), questId (string)
  - Response: rewards (Reward[])

**결제:**
- **POST /api/payment/purchase**
  - Request: userId (string), packageId (string)
  - Response: orderId (string), paymentUrl (string)

- **POST /api/payment/confirm**
  - Request: orderId (string), paymentKey (string)
  - Response: success (boolean), items (GrantedItem[])

### 5.4 데이터 모델

#### 5.4.1 Firestore 컬렉션 구조 (메타데이터)

**users 컬렉션:**
- **userId**: string (Firebase UID)
- **tossUserId**: string (선택, 토스 연동 시)
- **email**: string
- **displayName**: string
- **tier**: "free" | "premium"
- **가챠 통계**:
  - totalPulls: number
  - totalMythicItems: number
- **subscription** (선택):
  - plan: "monthly" | "yearly"
  - startedAt: Timestamp
  - expiresAt: Timestamp
  - provider: "toss" | "google" | "apple"
- **createdAt**: Timestamp
- **lastActiveAt**: Timestamp

**game_config 컬렉션:**
- **configId**: string
- **gachaRates**:
  - mythic: number (6★)
  - legendary: number (5★)
  - epic: number (4★)
  - rare: number (3★)
- **pityThreshold**: number (90 pulls)
- **isMaintenanceMode**: boolean

**analytics 컬렉션 (일일 집계):**
- **date**: string (예: "2025-10-27")
- **totalPulls**: number
- **uniquePlayers**: number
- **premiumConversions**: number
- **adRevenue**: number
- **paymentRevenue**: number

#### 5.4.2 Cloudflare D1 스키마 (트랜잭션 데이터)

**users 테이블:**
- **user_id**: TEXT PRIMARY KEY
- **username**: TEXT
- **free_gems**: INTEGER DEFAULT 0
- **premium_gems**: INTEGER DEFAULT 0
- **gold**: INTEGER DEFAULT 0
- **total_power**: INTEGER DEFAULT 0
- **vip_level**: INTEGER DEFAULT 0
- **created_at**: INTEGER NOT NULL
- **updated_at**: INTEGER NOT NULL

**gacha_counters 테이블 (Pity 시스템):**
- **user_id**: TEXT PRIMARY KEY
- **pull_count**: INTEGER DEFAULT 0
- **last_mythic_pull**: INTEGER DEFAULT 0
- **FOREIGN KEY**: user_id → users(user_id)

**inventory 테이블:**
- **id**: INTEGER PRIMARY KEY AUTOINCREMENT
- **user_id**: TEXT NOT NULL
- **item_id**: TEXT NOT NULL
- **item_type**: TEXT NOT NULL ('character', 'pet', 'weapon')
- **rarity**: INTEGER NOT NULL (1-6)
- **level**: INTEGER DEFAULT 1
- **evolution_stage**: INTEGER DEFAULT 0
- **enhance_level**: INTEGER DEFAULT 0
- **is_locked**: BOOLEAN DEFAULT FALSE
- **acquired_at**: INTEGER NOT NULL
- **FOREIGN KEY**: user_id → users(user_id)

**gacha_history 테이블:**
- **id**: INTEGER PRIMARY KEY AUTOINCREMENT
- **user_id**: TEXT NOT NULL
- **item_id**: TEXT NOT NULL
- **rarity**: INTEGER NOT NULL
- **is_pity**: BOOLEAN DEFAULT FALSE
- **pulled_at**: INTEGER NOT NULL
- **FOREIGN KEY**: user_id → users(user_id)
- **INDEX**: idx_gacha_history ON (user_id, pulled_at DESC)

**rankings 테이블:**
- **user_id**: TEXT PRIMARY KEY
- **total_power**: INTEGER
- **rank**: INTEGER
- **updated_at**: INTEGER NOT NULL
- **FOREIGN KEY**: user_id → users(user_id)
- **INDEX**: idx_rankings ON (total_power DESC)

**payment_transactions 테이블:**
- **id**: INTEGER PRIMARY KEY AUTOINCREMENT
- **user_id**: TEXT NOT NULL
- **order_id**: TEXT UNIQUE NOT NULL
- **product_id**: TEXT NOT NULL
- **amount**: INTEGER NOT NULL
- **currency**: TEXT DEFAULT 'KRW'
- **platform**: TEXT NOT NULL ('toss', 'google', 'apple')
- **status**: TEXT NOT NULL ('pending', 'completed', 'failed')
- **payment_key**: TEXT
- **receipt**: TEXT
- **created_at**: INTEGER NOT NULL
- **completed_at**: INTEGER
- **FOREIGN KEY**: user_id → users(user_id)
- **INDEX**: idx_transactions ON (user_id, created_at DESC)

#### 5.4.3 캐싱 전략

**React Query 캐싱 설정:**
- **userProfile** (사용자 데이터):
  - staleTime: 60000 (1분, 자주 변경)
- **gachaState** (가챠 상태):
  - staleTime: 0 (항상 새로고침, 트랜잭션마다 변경)
- **inventory** (인벤토리):
  - staleTime: 30000 (30초, 자주 변경)
- **rankings** (랭킹):
  - staleTime: 300000 (5분, 주기적 업데이트)
- **gameConfig** (게임 설정):
  - staleTime: 3600000 (1시간, 거의 변경 안됨)

### 5.5 보안 설계

#### 5.5.1 인증 & 권한
- **Firebase Auth**: 이메일/소셜 로그인
- **토스 mTLS**: 토스페이 결제 시 필수
- **Rate Limiting**: Cloudflare Workers로 IP별 요청 제한

**Rate Limits 설정:**
- **gacha**: 10 pulls/min (가챠 어뷰징 방지)
- **enhance**: 20 requests/min (강화 스팸 방지)
- **payment**: 5 requests/min (결제 시도 제한)
- **auth**: 20 requests/min (인증 요청 제한)

#### 5.5.2 가챠 확률 무결성

**서버 사이드 검증 로직 (validateGachaPull):**
1. **클라이언트 확률 조작 방지**:
   - serverRates = fetchGachaRates()
   - 확률은 서버에서만 조회
2. **난수 생성 (서버 전용)**:
   - randomSeed = crypto.randomBytes(32)
   - 클라이언트에서 난수 생성 불가
3. **Pull History 불변 저장 (감사 추적)**:
   - savePullHistory 호출
   - 저장 데이터: userId, result, randomSeed, timestamp (Date.now())

#### 5.5.3 데이터 보호
- **전송 암호화**: HTTPS (TLS 1.3)
- **저장 암호화**:
  - Firestore: 자동 암호화
  - D1: Cloudflare 자동 암호화
- **민감 정보**: 결제 정보는 토큰화하여 저장
- **백업**: D1 자동 백업 (Point-in-Time Recovery)

#### 5.5.4 결제 보안

**토스페이 mTLS 인증 설정:**
- **clientCert**: process.env.TOSS_CLIENT_CERT
- **clientKey**: process.env.TOSS_CLIENT_KEY
- **ca**: process.env.TOSS_CA_CERT

**영수증 검증 로직 (verifyReceipt):**
- **입력**: platform (string), receipt (string)
- **로직**:
  - platform이 "google"이면 → googlePlayVerify(receipt) 호출
  - platform이 "apple"이면 → appleStoreVerify(receipt) 호출
- **반환**: 검증 결과

---

## 9. 게임 시스템 아키텍처

### 9.1. 기술 스택

**프론트엔드 (클라이언트):**
- React Native 0.76+
- TypeScript
- React Native Reanimated (애니메이션)
- React Native Skia (2D 그래픽)
- @react-navigation/native (라우팅)
- AsyncStorage (로컬 저장)
- React Query (서버 상태 관리)

**백엔드 (서버리스):**
- Cloudflare Workers
- Cloudflare D1 (SQLite 데이터베이스)
- Cloudflare R2 (에셋 저장)
- Hono.js (라우팅 프레임워크)

### 9.2. API 엔드포인트

```
POST /api/auth/login          // 로그인
POST /api/gacha/pull          // 가챠 뽑기
GET  /api/inventory           // 인벤토리 조회
POST /api/character/enhance   // 강화
POST /api/character/evolve    // 진화
GET  /api/ranking             // 랭킹 조회
POST /api/pvp/battle          // PvP 대결
POST /api/quest/complete      // 퀘스트 완료
```

### 9.3. 데이터베이스 스키마

**users 테이블:**
- **user_id**: TEXT PRIMARY KEY
- **username**: TEXT
- **free_gems**: INTEGER DEFAULT 0
- **premium_gems**: INTEGER DEFAULT 0
- **gold**: INTEGER DEFAULT 0
- **total_power**: INTEGER DEFAULT 0
- **created_at**: DATETIME DEFAULT CURRENT_TIMESTAMP

**gacha_counters 테이블 (Pity 시스템):**
- **user_id**: TEXT PRIMARY KEY
- **pull_count**: INTEGER DEFAULT 0
- **last_mythic_pull**: INTEGER DEFAULT 0
- **FOREIGN KEY**: user_id → users(user_id)

**inventory 테이블:**
- **id**: INTEGER PRIMARY KEY AUTOINCREMENT
- **user_id**: TEXT
- **item_id**: TEXT
- **level**: INTEGER DEFAULT 1
- **evolution_stage**: INTEGER DEFAULT 0
- **enhance_level**: INTEGER DEFAULT 0
- **acquired_at**: DATETIME DEFAULT CURRENT_TIMESTAMP
- **FOREIGN KEY**: user_id → users(user_id)

**[items] 테이블 (게임 아이템 마스터 데이터):**
- **item_id**: TEXT PRIMARY KEY
- **name**: TEXT
- **rarity**: INTEGER (1-6)
- **[추가 컬럼들]**: (게임별 커스터마이징)

**rankings 테이블:**
- **user_id**: TEXT PRIMARY KEY
- **total_power**: INTEGER
- **rank**: INTEGER
- **updated_at**: DATETIME DEFAULT CURRENT_TIMESTAMP
- **FOREIGN KEY**: user_id → users(user_id)

**(게임 특화 테이블들 추가 가능)**

### 9.4. 서버 로직

**가챠 Pull 프로세스 (pullGacha 함수):**

**입력:**
- userId: string
- pullType: 'single' | 'multi'

**프로세스:**
1. **유저 재화 확인**:
   - user = await getUser(userId)
   - cost = pullType이 'single'이면 100, 'multi'면 1000
   - user.premium_gems < cost이면 에러 발생 ('Insufficient gems')

2. **Pity 카운터 조회**:
   - pityCounter = await getPityCounter(userId)
   - pityCounter.pull_count += (pullType이 'single'이면 1, 'multi'면 10)

3. **랜덤 뽑기 (Pity 적용)**:
   - results = []
   - pullType이 'single'이면 1회, 'multi'면 10회 반복:
     - item = await drawItem(pityCounter)
     - results에 item 추가
     - item.rarity가 6이면 pityCounter.pull_count = 0 (리셋)

4. **재화 차감 및 인벤토리 추가**:
   - await deductGems(userId, cost)
   - await addToInventory(userId, results)

5. **Pity 카운터 업데이트**:
   - await updatePityCounter(userId, pityCounter)

**반환**: results

---

## 10. UI/UX 설계

### 10.1. 화면 구성

**메인 화면**:
```
[상단]
- 유저 프로필 (이름, 레벨)
- 무료 재화 / 유료 재화 표시

[중앙]
- [메인 비주얼 요소]

[하단 네비게이션]
- [가챠] [인벤토리] [강화] [랭킹] [상점]
```

**주요 화면 목록**:
1. 메인 화면
2. 가챠 화면
3. 인벤토리 화면
4. 아이템 상세 화면
5. 강화/진화 화면
6. 랭킹 화면
7. 상점 화면
8. 설정 화면

### 10.1.1 상세 와이어프레임

#### 메인 홈 화면
```
┌─────────────────────────────────────────┐
│  [≡]  [게임명]                  [💎250] │
├─────────────────────────────────────────┤
│                                         │
│  유저: [닉네임]  Lv. 15                  │
│  파워: 12,500                            │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │  [메인 비주얼]                     │ │
│  │  [대표 캐릭터/펫 표시]              │ │
│  │                                   │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ━━━━━━━━ 일일 미션 ━━━━━━━━━━━       │
│  ✅ 로그인 보상 수령         💎30       │
│  ⬜ [게임 요소] 5회          💎50       │
│  ⬜ 가챠 3회                 🎫1        │
│                                         │
│  ━━━━━━━━ 진행 상황 ━━━━━━━━━━━       │
│  컬렉션: 45/100 (45%)                   │
│  랭킹: 1,234위                          │
│                                         │
└─────────────────────────────────────────┘
  [🎲 가챠] [📦 인벤토리] [⚔️ 게임] [🏆 랭킹]
```

#### 가챠 화면
```
┌─────────────────────────────────────────┐
│  [←]  가챠                      [💎250] │
├─────────────────────────────────────────┤
│                                         │
│  ┌───────────────────────────────────┐ │
│  │                                   │ │
│  │    [가챠 배너 이미지]              │ │
│  │    "[테마] 가챠"                   │ │
│  │                                   │ │
│  └───────────────────────────────────┘ │
│                                         │
│  Pity 카운터                             │
│  ━━━━━━━━━━━━━━━━━━━━━ 42/90         │
│  "다음 6★까지 48회"                     │
│                                         │
│  보유 재화                               │
│  💎 보석: 250개                          │
│  🎫 무료 뽑기권: 2장                     │
│                                         │
│  확률 정보                               │
│  6★ (Mythic): 0.5%                     │
│  5★ (Legendary): 2.5%                  │
│  4★ (Epic): 12%                        │
│  3★ (Rare): 35%                        │
│  2★ (Uncommon): 50%                    │
│                                         │
│  [ 1회 뽑기 ]        [ 10회 뽑기 ]       │
│   100 💎              1,000 💎          │
│                                         │
│  [ 📺 광고 보고 무료 뽑기 ] (2/3)        │
│                                         │
└─────────────────────────────────────────┘
```

#### 가챠 결과 화면
```
┌─────────────────────────────────────────┐
│              ✨ 가챠 결과 ✨             │
├─────────────────────────────────────────┤
│                                         │
│           ⭐⭐⭐⭐⭐⭐                   │
│  ┌───────────────────────────────────┐ │
│  │                                   │ │
│  │    [아이템 이미지]                 │ │
│  │                                   │ │
│  └───────────────────────────────────┘ │
│                                         │
│  "[아이템명]" (6★ Mythic)               │
│  파워: 850                               │
│  속성: [속성]                            │
│                                         │
│  🎉 NEW! 도감에 등록되었습니다!          │
│                                         │
│  [ 확인 ]         [ 다시 뽑기 ]         │
│                                         │
└─────────────────────────────────────────┘
```

#### 10연차 결과 화면
```
┌─────────────────────────────────────────┐
│  [←]  가챠 결과                         │
├─────────────────────────────────────────┤
│                                         │
│  10연차 결과                             │
│  5★ x1  4★ x3  3★ x6                   │
│                                         │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐      │
│  │ ⭐⭐  │ │ ⭐⭐  │ │ ⭐⭐  │ │ ⭐⭐  │      │
│  │ ⭐⭐⭐│ │ ⭐⭐⭐│ │ ⭐⭐░│ │ ⭐░░│      │
│  │[이름]│ │[이름]│ │[이름]│ │[이름]│      │
│  │ NEW │ │     │ │     │ │     │      │
│  └─────┘ └─────┘ └─────┘ └─────┘      │
│                                         │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐      │
│  │ ⭐⭐  │ │ ⭐⭐  │ │ ⭐⭐  │ │ ⭐⭐  │      │
│  │ ⭐░░│ │ ⭐░░│ │ ░░░│ │ ░░░│      │
│  │[이름]│ │[이름]│ │[이름]│ │[이름]│      │
│  │     │ │     │ │     │ │     │      │
│  └─────┘ └─────┘ └─────┘ └─────┘      │
│                                         │
│  [ 확인 ]         [ 10연차 다시 ]       │
│                                         │
└─────────────────────────────────────────┘
```

#### 인벤토리 화면
```
┌─────────────────────────────────────────┐
│  [←]  인벤토리                  [💎250] │
├─────────────────────────────────────────┤
│                                         │
│  [전체] [캐릭터] [무기] [기타]           │
│  ────                                   │
│                                         │
│  정렬: [레어도 ▼] [레벨] [획득일]        │
│  필터: [6★] [5★] [4★] [중복]            │
│                                         │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐      │
│  │⭐⭐⭐│ │⭐⭐⭐│ │ ⭐⭐  │ │ ⭐⭐  │      │
│  │⭐⭐⭐│ │⭐⭐░│ │ ⭐⭐░│ │ ⭐░░│      │
│  │[이름]│ │[이름]│ │[이름]│ │[이름]│      │
│  │Lv.30│ │Lv.25│ │Lv.15│ │Lv.1 │      │
│  │ x2  │ │     │ │ x3  │ │NEW │      │
│  └─────┘ └─────┘ └─────┘ └─────┘      │
│                                         │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐      │
│  │ ⭐⭐  │ │ ⭐⭐  │ │ ⭐░░│ │ ⭐░░│      │
│  │ ⭐░░│ │ ░░░│ │ ░░░│ │ ░░░│      │
│  │[이름]│ │[이름]│ │[이름]│ │[이름]│      │
│  │Lv.10│ │MAX │ │Lv.5 │ │Lv.1 │      │
│  │ x5  │ │     │ │ x8  │ │x12 │      │
│  └─────┘ └─────┘ └─────┘ └─────┘      │
│                                         │
│  수집 진행률: 45/100 (45%)               │
│                                         │
└─────────────────────────────────────────┘
```

#### 아이템 상세/강화 화면
```
┌─────────────────────────────────────────┐
│  [←]  아이템 상세               [💎250] │
├─────────────────────────────────────────┤
│                                         │
│  ┌───────────────────────────────────┐ │
│  │                                   │ │
│  │    [아이템 일러스트]               │ │
│  │                                   │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ⭐⭐⭐⭐⭐ "[아이템명]"  Lv. 25/50     │
│  속성: [속성]   타입: [타입]             │
│  소유: x2                                │
│                                         │
│  ━━━━━━━━ 능력치 ━━━━━━━━━━━━━━      │
│  파워: 650                               │
│  공격: 120  방어: 85                     │
│  속도: 95   치명: 15%                    │
│                                         │
│  ━━━━━━━━ 강화 ━━━━━━━━━━━━━━━      │
│  [ 레벨 업 ]                             │
│  비용: 🪙 5,000 Gold                    │
│  재료: [재료명] x5                       │
│                                         │
│  [ 진화 ] (Lv.25 → Lv.50)               │
│  비용: 💎 100 + 중복 x1                 │
│  효과: 파워 +200, 새 스킬 해금           │
│                                         │
│  [ 초월 ] (별 추가)                      │
│  비용: 중복 카드 x5                      │
│  효과: 최대 레벨 +10, 능력치 +10%        │
│                                         │
└─────────────────────────────────────────┘
```

#### 랭킹 화면
```
┌─────────────────────────────────────────┐
│  [←]  랭킹                              │
├─────────────────────────────────────────┤
│                                         │
│  [파워] [컬렉션] [시즌]                  │
│  ────                                   │
│                                         │
│  시즌 랭킹 (시즌 3)                      │
│  남은 시간: 7일 12시간                   │
│                                         │
│  나의 랭킹                               │
│  ┌─────────────────────────────────┐   │
│  │ 1,234위  [내 닉네임]             │   │
│  │ 파워: 12,500  컬렉션: 45/100     │   │
│  └─────────────────────────────────┘   │
│                                         │
│  TOP 100                                │
│  ┌─────────────────────────────────┐   │
│  │ 🥇 1위  [닉네임A]      파워: 89K │   │
│  │ 🥈 2위  [닉네임B]      파워: 78K │   │
│  │ 🥉 3위  [닉네임C]      파워: 75K │   │
│  │  4위   [닉네임D]       파워: 71K │   │
│  │  5위   [닉네임E]       파워: 69K │   │
│  │  ...                             │   │
│  │  98위  [닉네임X]       파워: 18K │   │
│  │  99위  [닉네임Y]       파워: 17K │   │
│  │  100위 [닉네임Z]       파워: 17K │   │
│  └─────────────────────────────────┘   │
│                                         │
│  시즌 보상 (TOP 1000)                    │
│  - 1위: 💎3,000 + 한정 칭호              │
│  - 2~10위: 💎1,500 + 레어 칭호           │
│  - 11~100위: 💎500                      │
│  - 101~1,000위: 💎100                   │
│                                         │
└─────────────────────────────────────────┘
```

#### 상점 화면
```
┌─────────────────────────────────────────┐
│  [←]  상점                      [💎250] │
├─────────────────────────────────────────┤
│                                         │
│  [패키지] [보석] [재료] [특별]           │
│  ────────                               │
│                                         │
│  🎁 신규 유저 특가                       │
│  ┌─────────────────────────────────┐   │
│  │ 스타터 팩                        │   │
│  │ 💎 500 + 5★ 선택권 + Gold 10K    │   │
│  │                                 │   │
│  │ ₩5,900    [구매 ▶]              │   │
│  └─────────────────────────────────┘   │
│                                         │
│  보석 상점                               │
│  ┌─────────────────────────────────┐   │
│  │ 💎 100개         ₩990  [구매 ▶] │   │
│  └─────────────────────────────────┘   │
│  ┌─────────────────────────────────┐   │
│  │ 💎 500개 (+100)  ₩2,900 [구매 ▶]│   │
│  └─────────────────────────────────┘   │
│  ┌─────────────────────────────────┐   │
│  │ 💎 1,200개 (+300) ₩5,900 [구매▶]│   │
│  └─────────────────────────────────┘   │
│                                         │
│  무료 획득                               │
│  ┌─────────────────────────────────┐   │
│  │ 📺 광고 보고 💎20 받기            │   │
│  │ 오늘: 1/5회                      │   │
│  │          [광고 보기 ▶]          │   │
│  └─────────────────────────────────┘   │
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
│  - 게임 ID: #456789                     │
│  - [로그아웃]                            │
│                                         │
│  게임 설정                               │
│  - 🔊 효과음: ████████░░ (80%)          │
│  - 🎵 배경음악: ██████░░░░ (60%)        │
│  - 📳 진동: [ON / OFF]                  │
│  - 🎬 가챠 연출: [전체 / Skip]           │
│                                         │
│  그래픽 설정                             │
│  - 📊 품질: [저 / 중 / 고]              │
│  - ⚡ 배터리 절약: [OFF]                 │
│                                         │
│  알림 설정                               │
│  - 🔔 푸시 알림: [ON]                   │
│  - 🎁 일일 보상: [ON]                   │
│                                         │
│  기타                                    │
│  - 📜 이용약관                           │
│  - 🔒 개인정보 처리방침                  │
│  - 📧 고객센터                           │
│  - ℹ️ 버전: 1.0.3                       │
│  - 🗑️ 캐시 삭제 (280MB)                │
│                                         │
└─────────────────────────────────────────┘
```

### 10.2. 가챠 연출

```
연출 흐름:
1. [가챠 뽑기] 버튼 클릭
2. 로딩 애니메이션 (2-3초)
3. [연출 요소]
4. 레어도 색상 표시
   - 회색(1★) / 초록(2★) / 파랑(3★)
   - 보라(4★) / 빨강(5★) / 금색(6★)
5. 아이템 등장 애니메이션
6. [Skip] 옵션 제공
```

### 10.3. UI 컴포넌트

**공통 컴포넌트:**
- **Button**: 주요/보조/텍스트 버튼
- **Card**: 아이템 카드
- **Modal**: 팝업
- **ProgressBar**: 진행률 표시
- **Badge**: 뱃지/알림
- **Tabs**: 탭 전환

---

## 11. 비용 최적화 전략

### 11.1. 서버 비용 최소화

**Cloudflare Workers 무료 티어 활용**:
```
무료 제공:
- 요청: 100,000회/일
- CPU: 10ms/요청
- D1: 5GB 저장 + 500만 행 읽기/일

예상 비용:
- MAU [X,XXX] 기준: ₩0 (무료 티어 내)
- MAU 초과 시: ₩5-10/월 (추가 요청당)
```

### 11.2. 에셋 최적화

**2D 에셋 활용**:
```
출처:
- CraftPix.net (유료/무료)
- Kenny Assets (무료)
- Itch.io (저가)

비용:
- 게임 킷: ₩50,000-200,000 (1회 구매)
- 총 에셋 비용: ₩500,000 이내
```

### 11.3. 개발 비용 최소화

**1-2명 개발 가능**:
```
팀 구성:
- 개발자 1명 (풀스택)
- 디자이너 1명 (선택, 에셋 활용 시 불필요)

개발 기간: [X]주
인건비: ₩2,000,000-4,000,000 (프리랜서 기준)
```

---

## 12. 수익화 전략

### 12.1. 인앱 결제 (IAP)

**재화 패키지**:
```
가격 정책:
- ₩1,200: 120 Premium Gems (10+2회 가챠)
- ₩3,000: 330 Premium Gems (30+3회 가챠)
- ₩5,900: 690 Premium Gems (60+9회 가챠)
- ₩11,900: 1,500 Premium Gems (100+50회 가챠)
```

**월정액 패스**:
```
₩4,900/월:
- 즉시 500 Premium Gems
- 일일 100 Premium Gems (30일)
- 총 3,500 Premium Gems
- 경험치 물약 x30
- 강화석 x30
```

**성장 패키지**:
```
초보자 (₩900, 1회):
- Premium Gems x200
- 3★ 확정 가챠권 x1
- 강화석 x10

일일 특가 (₩2,400, 1일 1회):
- Premium Gems x300
- [추가 아이템]
```

### 12.2. 광고 수익 (AdMob)

**보상형 광고**:
```
보상:
- 광고 시청 → 무료 가챠 1회
- 광고 시청 → 강화석 x5
- 광고 시청 → 골드 x[X]

제한:
- 일일 5-10회
```

**전면 광고**:
```
배치:
- 스테이지 클리어 후
- 가챠 결과 후
- 랭킹 확인 후

빈도: 3-5분에 1회
```

**배너 광고**:
```
배치: 메인 화면 하단, 인벤토리 하단
크기: 320x50
```

### 12.3. 수익 시뮬레이션

**MAU [X,XXX] 기준**:
```
F2P (70%): [X,XXX]명
- 광고 수익: ₩0.5-1/DAU
- 월 광고 수익: ₩[X,XXX,XXX]

Dolphin (25%): [X,XXX]명
- 월정액 ₩4,900 + 일일 특가 ₩2,400 x 10회
- ARPU: ₩[X,XXX]
- 월 수익: ₩[XX,XXX,XXX]

Whale (5%): [X,XXX]명
- ARPU: ₩[XX,XXX]
- 월 수익: ₩[XX,XXX,XXX]

총 월 매출: ₩[XX,XXX,XXX]
```

### 12.4. Google Analytics 4 (GA4) 이벤트

**핵심 이벤트:**

**가챠 Pull:**
- **이벤트명**: 'gacha_pull'
- **파라미터**:
  - pull_type: 'single' | 'multi'
  - result_rarity: 1-6
  - pity_count: number

**인앱 결제:**
- **이벤트명**: 'purchase'
- **파라미터**:
  - item_id: 'gems_1200' (예시)
  - value: 1200
  - currency: 'KRW'

**광고 시청:**
- **이벤트명**: 'ad_impression'
- **파라미터**:
  - ad_type: 'rewarded' | 'interstitial'
  - placement: 'gacha_result'

**유저 진행도:**
- **이벤트명**: 'level_up'
- **파라미터**:
  - character_level: number
  - total_power: number

---

## 13. 개발 로드맵

### Phase 1: 핵심 시스템 (Week 1-[X])

**Week 1-2**:
- [ ] 가챠 시스템 구현 (Pity 포함)
- [ ] [아이템] 데이터 구조
- [ ] 인벤토리 시스템
- [ ] 기본 UI/UX

**Week [X]-[X]**:
- [ ] 강화/진화 시스템
- [ ] [전투/도전 시스템]
- [ ] 랭킹 시스템
- [ ] 기본 에셋 통합

---

### Phase 2: 수익화 통합 (Week [X]-[X])

**Week [X]-[X]**:
- [ ] AdMob 통합 (보상형/전면/배너)
- [ ] 토스페이 IAP 연동
- [ ] 월정액 패스 구현
- [ ] GA4 이벤트 설정

---

### Phase 3: 소셜 & 추가 기능 (Week [X]-[X])

**Week [X]-[X]**:
- [ ] PvP 시스템
- [ ] 공유 기능
- [ ] 일일 퀘스트
- [ ] 이벤트 시스템

---

### Phase 4: 출시 준비 (Week [X])

**Week [X]**:
- [ ] 최종 QA
- [ ] 버그 수정
- [ ] 토스 앱인토스 검수
- [ ] 런칭 마케팅 준비

---

## 14. KPI 및 성공 지표

### 핵심 지표

**유저 지표**:
- DAU: [X,XXX-X,XXX]
- MAU: [X,XXX-XX,XXX]
- D1 리텐션: [X]% 이상
- D7 리텐션: [X]% 이상
- D30 리텐션: [X]% 이상

**수익 지표**:
- ARPU: ₩[X,XXX-X,XXX]
- 전환율: [X-X]%
- LTV (120일): ₩[XX,XXX-XX,XXX]
- 광고 eCPM: ₩[X,XXX-X,XXX]

**게임 지표**:
- 평균 플레이 시간: [X-X]분/일
- 평균 가챠 횟수: [X-X]회/일
- 광고 시청률: [X-X]%
- 도감 완성률: [X]%

---

## 15. 리스크 및 대응 방안

### 주요 리스크

**리스크 1: [리스크 설명]**
```
발생 가능성: [높음/중간/낮음]
영향도: [높음/중간/낮음]

대응 방안:
- [대응 1]
- [대응 2]
```

**리스크 2: [리스크 설명]**
```
발생 가능성: [높음/중간/낮음]
영향도: [높음/중간/낮음]

대응 방안:
- [대응 1]
- [대응 2]
```

**리스크 3: [리스크 설명]**
```
발생 가능성: [높음/중간/낮음]
영향도: [높음/중간/낮음]

대응 방안:
- [대응 1]
- [대응 2]
```

---

## 16. 참고 문서

### 필수 참조
- `simplegachagames/SIMPLE_GACHA_STRATEGY.md` - Simple GACHA 전략
- `gachagames/GACHA_GAME_STRATEGY.md` - GACHA 시스템 참조
- `memories/TOSS_APPS_IN_TOSS_REFERENCE.md` - 토스 플랫폼 지식
- `development/REACT_NATIVE_STACK.md` - React Native 가이드
- `plans/MONETIZATION_STRATEGY.md` - 수익화 전략
- `plans/ZERO_COST_ARCHITECTURE.md` - 비용 최소화

---

## 17. 승인 및 이력

| 날짜 | 버전 | 변경 내용 | 작성자 |
|------|------|----------|--------|
| YYYY-MM-DD | 1.0 | 초안 작성 | [이름] |
| YYYY-MM-DD | 1.1 | [변경 내용] | [이름] |

---

**END OF DOCUMENT**
