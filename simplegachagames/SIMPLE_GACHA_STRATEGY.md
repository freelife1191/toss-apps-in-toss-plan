# Simple GACHA 게임 전략 및 분석 문서

> **작성일**: 2025-10-27
> **목적**: 토스 앱인토스 플랫폼에서 Simple GACHA 게임 개발을 위한 전략 수립
> **게임 컨셉**: 오로지 GACHA와 컬렉션이 메인인 초간소화 게임

---

## 📊 Executive Summary (핵심 요약)

### Simple GACHA 게임이란?

**핵심 특징**:
- 본격적인 게임플레이 거의 없음 (또는 매우 간소화)
- **가챠 뽑기 + 수집 + 강화/합성/진화만** 핵심 메커니즘
- 전투 시스템은 자동 또는 단순 스탯 비교
- 관상용 소유 + 자기 만족 + 랭킹 자랑이 목표

**개발 전략**:
- ✅ 개발 난이도 최소화 (리소스, 개발 기간)
- ✅ 수익성 극대화 (저렴한 과금 유도)
- ✅ 심플한 메커니즘으로 중독성 극대화
- ✅ 컬렉션 욕구 + 경쟁 심리 자극

### 시장 분석

**유사 게임 사례**:
1. **AFK Arena / AFK Journey** - 자동 전투 중심, 수집 게임
2. **Azur Lane** - 컬렉션 + 간단 슈팅
3. **Merge Dragons** - 합성 중심 게임
4. **Cookie Run Kingdom** - 간단한 게임플레이 + 캐릭터 수집

**핵심 발견사항**:
- 게임플레이가 단순해도 **컬렉션 + 소셜 시스템**으로 장기 생존 가능
- **저렴한 과금 (₩1,000-10,000) 반복 결제** 전략이 효과적
- **일일 로그인 보상 + 무료 재화 제공**으로 F2P 유저 유지 필수

---

## 📚 개발 리소스 참조

> **⭐ 게임 개발 필수 리소스**: [development/APP_DEVELOPMENT_TIPS.md](../development/APP_DEVELOPMENT_TIPS.md)
>
> Simple GACHA 게임 개발에 필요한 디자인 리소스, UI 컴포넌트, 에셋 출처를 확인하세요:
> - **섹션 1**: 디자인 리소스 출처 (아이콘, 이미지, 무료 사이트)
> - **섹션 2**: React Native UI 라이브러리 (Paper, Gluestack, Tamagui)
> - **섹션 4**: 게임 개발 리소스 (Unity Asset Store, ACON, Kenney.nl)
>   - 그래픽 에셋: 캐릭터, 배경, 이펙트
>   - 사운드 에셋: Pixabay, Freesound, GameSounds
> - **섹션 5**: 2025년 UI/UX 트렌드 (AI 디자인, 맥시멀리즘, 다크모드)
> - **섹션 6**: 성능 최적화 기법 (렌더링, 이미지, 리스트)

---

## 🎯 Simple GACHA 게임 핵심 설계 원칙

### 1. **게임플레이 최소화 전략**

#### 전투 시스템 (자동/간소화)

**옵션 A: 완전 자동 전투**
```
유저 행동:
1. 팀 편성 (3-5명)
2. [자동 전투] 버튼 클릭
3. 결과 수령 (승리/패배)
4. 보상 획득

전투 로직:
- 서버 또는 클라이언트에서 스탯 계산
- 속성 상성 (불 > 풀 > 물 > 불)
- 단순 공격력 vs 방어력 시뮬레이션
- 애니메이션 불필요 (또는 간단한 이펙트만)
```

**옵션 B: 스탯 비교만**
```
유저 행동:
1. 상대 선택 (비슷한 전투력 유저)
2. [대결하기] 버튼 클릭
3. 즉시 승/패 결과 표시

전투 로직:
- 전투력 수치 비교
- 확률 요소 약간 추가 (±10%)
- 결과만 표시 (전투 연출 없음)
```

**권장**: 옵션 B (개발 난이도 최소, React Native로 쉬운 구현)

---

### 2. **GACHA 시스템 설계**

#### 기본 확률 체계

```
등급 구조 (6단계):
- 1★ (일반): 50%
- 2★ (고급): 30%
- 3★ (희귀): 12%
- 4★ (영웅): 5%
- 5★ (전설): 2.5%
- 6★ (신화): 0.5%
```

#### Pity 시스템 (천장)

```javascript
// Soft Pity: 70회부터 확률 증가
if (pullCount >= 70 && pullCount < 80) {
  mythicRate = 0.5% + (pullCount - 70) * 0.5%
  // 70회: 0.5% → 75회: 3% → 79회: 5%
}

// Hard Pity: 80회에 무조건 신화(6★) 확정
if (pullCount === 80) {
  guaranteedMythic = true
}

// 천장 이월: 배너 변경 시에도 카운트 유지
bannerChange() {
  keepPityCounter = true
}
```

#### 가챠 재화 구조

**무료 재화 (Free Gems)**:
- 일일 로그인: 100개/일
- 일일 퀘스트: 50-200개/일
- 이벤트: 500-1,000개
- 1회 가챠 비용: 100개

**유료 재화 (Premium Gems)**:
- 실제 돈으로 구매
- 1:1 비율 또는 보너스 제공
- 가챠 전용 (강화 재료 구매 불가)

---

### 3. **캐릭터/아이템 성장 시스템**

#### 레벨업 시스템

```
경험치 아이템 소모:
- 경험치 물약 (소/중/대)
- 중복 1-2★ 캐릭터 합성

레벨 캡:
- 초기: Lv. 20
- 진화 1단계 후: Lv. 40
- 진화 2단계 후: Lv. 60
- 진화 3단계 후: Lv. 80
- 진화 4단계 후: Lv. 100
```

#### 진화/합성 시스템

**진화 (Ascension)**:
```
재료 요구사항:
- 동일 캐릭터 중복 x N개
- 진화석 (등급별 다름)
- 골드 (게임 내 재화)

효과:
- 레벨 캡 증가
- 스탯 대폭 상승 (+20-30%)
- 외형 변화 (색상/이펙트)
```

**합성 (Fusion)**:
```
조합 방식:
- 동일 등급 캐릭터 5개 → 상위 등급 1개 (확률 20%)
- 실패 시: 재료 손실 (중독성 유발)
- 성공 시: 랜덤 상위 등급

예시:
- 3★ 캐릭터 5개 → 4★ 캐릭터 (20% 성공)
- 4★ 캐릭터 5개 → 5★ 캐릭터 (15% 성공)
```

#### 강화 시스템

**스탯 강화**:
```
재료:
- 강화석 (일반/고급/희귀)
- 골드

효과:
- 공격력 +1-5%
- 방어력 +1-5%
- HP +1-5%
- 최대 강화: +20 (누적 100% 스탯 증가)
```

---

### 4. **컬렉션 시스템 (핵심)**

#### 도감 완성 보상

```
보상 체계:
- 10개 수집: 무료 가챠 1회
- 50개 수집: 프리미엄 가챠 1회
- 100개 수집: 한정 칭호/프레임
- 전체 수집: 레전더리 칭호/스킨

효과:
- 수집 욕구 극대화
- 장기 플레이 유도
```

#### 레어도별 컬렉션

```
목표:
- 1★: 50종
- 2★: 40종
- 3★: 30종
- 4★: 20종
- 5★: 10종
- 6★: 5종

총 155종 (초기 버전)
→ 월 5-10종 추가로 장기 운영
```

---

### 5. **랭킹 & 소셜 시스템**

#### 전투력 랭킹

```
계산 방식:
전투력 = SUM(캐릭터별 스탯) x 보유 개수 보너스

랭킹 보상:
- Top 1-10: 프리미엄 재화 대량
- Top 11-100: 프리미엄 재화 중간
- Top 101-1000: 무료 재화
- 전체: 참여 보상 (소소한 재화)
```

#### 전투 테스트 (PvP)

**비동기 PvP (권장)**:
```
방식:
1. 유저는 방어 팀 설정
2. 다른 유저가 AI로 도전
3. 승리 시 랭킹 상승
4. 패배 시 랭킹 하락

장점:
- 실시간 매칭 불필요
- 서버 부하 최소
- 개발 난이도 낮음
```

**간단한 대결 시스템**:
```
UI:
1. [도전 가능한 유저 목록] (±10% 전투력)
2. 유저 선택
3. [대결하기] 버튼
4. 승/패 결과 즉시 표시
5. 보상 수령
```

#### 자랑하기 / 공유

```
기능:
- 내 최강 팀 스크린샷
- 희귀 캐릭터 획득 공유
- 토스 피드에 공유
- SNS 공유 (보상 제공)

보상:
- 공유 1회당 무료 재화 50개
- 일일 3회 제한
```

---

## 💰 수익화 전략

### 1. 인앱 결제 (IAP) - 저렴한 과금 유도

#### 재화 패키지 (가챠용)

```
가격 정책 ("가랑비에 옷 젖기"):
- ₩1,200: 120 Premium Gems (10+2회 가챠)
- ₩3,000: 330 Premium Gems (30+3회 가챠)
- ₩5,900: 690 Premium Gems (60+9회 가챠)
- ₩11,900: 1,500 Premium Gems (100+50회 가챠)

전략:
- 최소 단위 저렴하게 (₩1,200)
- 자주 결제 유도
- 일일 한정 특가 제공
```

#### 월정액 패스 (구독 모델)

```
월정액 (₩4,900):
- 즉시 500 Premium Gems
- 일일 100 Premium Gems (30일간)
- 총 3,500 Premium Gems (가성비 최고)
- 경험치 물약 x30
- 강화석 x30

전략:
- 안정적 수익 확보
- 충성 유저 확보
```

#### 성장 패키지

```
초보자 패키지 (₩900, 1회 한정):
- Premium Gems x200
- 3★ 확정 가챠권 x1
- 강화석 x10
- 골드 x100,000

일일 특가 (₩2,400, 1일 1회):
- Premium Gems x300
- 경험치 물약 x10
```

---

### 2. 광고 수익 (AdMob)

#### 보상형 광고 (권장)

```
보상:
- 광고 시청 → 무료 가챠 1회
- 광고 시청 → 강화석 x5
- 광고 시청 → 골드 x50,000

제한:
- 일일 5-10회
- 유저 선택 (강제 아님)

전략:
- F2P 유저 유지
- 광고 수익 확보
- 게임 진행 가능하게 지원
```

#### 전면 광고 (Interstitial)

```
배치:
- 스테이지 클리어 후
- 가챠 결과 후
- 랭킹 확인 후

빈도:
- 3-5분에 1회
- 유료 결제 유저는 제거 가능
```

#### 배너 광고

```
배치:
- 메인 화면 하단
- 인벤토리 화면 하단

크기:
- 320x50 (표준 배너)
```

---

### 3. 하이브리드 수익 모델

**F2P (무료 유저) - 70%**:
- 광고 시청으로 가챠 진행
- 느린 진행 속도
- 일일 로그인 보상으로 유지

**Dolphin (소액 결제) - 25%**:
- 월정액 패스 구매 (₩4,900)
- 일일 특가 이용 (₩2,400)
- 합리적 진행 속도

**Whale (고액 결제) - 5%**:
- 대량 재화 구매 (₩11,900 이상)
- 빠른 컬렉션 완성
- 랭킹 1위 경쟁

**예상 ARPU**:
```
F2P: ₩0 (광고 수익만)
Dolphin: ₩5,000-10,000/월
Whale: ₩50,000-300,000/월

가중 평균 ARPU: ₩3,500/월
전환율: 30% (1회 이상 결제)
```

---

## 🎨 UI/UX 설계 원칙

### 1. 간결함 (Minimalism)

**메인 화면 구성**:
```
[상단]
- 유저 프로필
- 무료 재화 / 유료 재화 표시

[중앙]
- 대표 캐릭터 슬롯 (3-5개)
- 전투력 표시

[하단 네비게이션]
- [가챠] [인벤토리] [강화] [랭킹] [상점]
```

### 2. 가챠 연출

**연출 흐름**:
```
1. [가챠 뽑기] 버튼 클릭
2. 로딩 애니메이션 (2-3초)
3. 카드 뒤집기 효과
4. 레어도 색상 표시
   - 회색(1★) / 초록(2★) / 파랑(3★) / 보라(4★) / 빨강(5★) / 금색(6★)
5. 캐릭터 등장 애니메이션
6. [Skip] 옵션 제공
```

### 3. 컬렉션 도감

**도감 화면**:
```
- 그리드 레이아웃 (4x4 또는 5x5)
- 획득한 캐릭터: 컬러 아이콘
- 미획득 캐릭터: 실루엣 (흑백)
- 터치 시 상세 정보 팝업
- 진행률 표시 (예: 45/155)
```

---

## 🛠️ 기술 스택 및 아키텍처

### 프론트엔드 (React Native)

```javascript
기술 스택:
- React Native 0.76+
- TypeScript
- React Native Reanimated (애니메이션)
- React Native Skia (2D 그래픽)
- @react-navigation/native (화면 전환)
- AsyncStorage (로컬 저장)

주요 화면:
- GachaScreen.tsx (가챠 뽑기)
- InventoryScreen.tsx (인벤토리)
- CharacterDetailScreen.tsx (캐릭터 상세)
- EnhanceScreen.tsx (강화/진화)
- RankingScreen.tsx (랭킹)
- ShopScreen.tsx (상점)
```

### 백엔드 (Serverless 권장)

```javascript
아키텍처:
- Cloudflare Workers (서버리스)
- Cloudflare D1 (SQLite 데이터베이스)
- Cloudflare R2 (에셋 저장)

API 엔드포인트:
POST /api/gacha/pull      // 가챠 뽑기
GET  /api/inventory       // 인벤토리 조회
POST /api/character/enhance  // 강화
POST /api/character/evolve   // 진화
POST /api/ranking         // 랭킹 조회
POST /api/pvp/battle      // PvP 대결
```

### 데이터베이스 스키마

```sql
-- 유저 테이블
CREATE TABLE users (
  user_id TEXT PRIMARY KEY,
  username TEXT,
  free_gems INTEGER DEFAULT 0,
  premium_gems INTEGER DEFAULT 0,
  gold INTEGER DEFAULT 0,
  total_power INTEGER DEFAULT 0,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 가챠 카운터 (Pity 시스템)
CREATE TABLE gacha_counters (
  user_id TEXT PRIMARY KEY,
  pull_count INTEGER DEFAULT 0,
  last_mythic_pull INTEGER DEFAULT 0,
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);

-- 인벤토리
CREATE TABLE inventory (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id TEXT,
  character_id TEXT,
  level INTEGER DEFAULT 1,
  evolution_stage INTEGER DEFAULT 0,
  enhance_level INTEGER DEFAULT 0,
  acquired_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);

-- 캐릭터 마스터 데이터
CREATE TABLE characters (
  character_id TEXT PRIMARY KEY,
  name TEXT,
  rarity INTEGER, -- 1-6
  base_attack INTEGER,
  base_defense INTEGER,
  base_hp INTEGER,
  element TEXT -- fire, water, grass
);

-- 랭킹
CREATE TABLE rankings (
  user_id TEXT PRIMARY KEY,
  total_power INTEGER,
  rank INTEGER,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

---

## 📅 개발 로드맵

### Phase 1: MVP 개발 (4주)

**Week 1-2: 핵심 시스템**
- 가챠 시스템 구현 (Pity 포함)
- 캐릭터 데이터 구조
- 인벤토리 시스템
- 기본 UI/UX

**Week 3-4: 추가 기능**
- 강화/진화 시스템
- 간단한 전투 시스템
- 랭킹 시스템
- AdMob 통합

**Week 4: 테스트 및 출시 준비**
- 토스페이 연동
- QA 및 버그 수정
- 토스 앱인토스 업로드

---

### Phase 2: 수익화 통합 (2주)

**Week 5-6**:
- IAP 상품 추가
- 월정액 패스 구현
- GA4 이벤트 설정
- 광고 최적화

---

### Phase 3: 소셜 기능 (2주)

**Week 7-8**:
- PvP 시스템
- 공유 기능
- 커뮤니티 기능 (선택)
- 이벤트 시스템

---

### Phase 4: 출시 및 운영 (1주)

**Week 9**:
- 최종 QA
- 토스 앱인토스 검수
- 런칭 마케팅
- 모니터링

---

## 📊 KPI 및 성공 지표

### 핵심 지표

**유저 지표**:
- DAU (일간 활성 유저): 1,000-5,000
- MAU (월간 활성 유저): 10,000-30,000
- D1 리텐션: 60% 이상
- D7 리텐션: 40% 이상
- D30 리텐션: 20% 이상

**수익 지표**:
- ARPU: ₩3,000-5,000
- 전환율: 25-35%
- LTV (120일): ₩10,000-20,000

**게임 지표**:
- 평균 플레이 시간: 10-15분/일
- 평균 가챠 횟수: 5-10회/일
- 광고 시청률: 40-60%

---

## 💡 성공 전략

### 1. 저렴한 과금 구조

```
핵심 전략:
- 최소 결제 금액 ₩1,200 (부담 없음)
- 일일 특가 ₩2,400 (매일 구매 유도)
- 월정액 ₩4,900 (안정적 수익)

효과:
- "어차피 ₩1,200이면..." 심리
- 반복 결제 유도
- Whale 의존도 낮춤
```

### 2. F2P 친화적 설계

```
무료 플레이 가능:
- 일일 로그인: 100 Free Gems
- 일일 퀘스트: 50-200 Free Gems
- 광고 시청: 가챠 5-10회/일
- 이벤트: 추가 재화

효과:
- 장기 유저 확보
- 광고 수익 극대화
- 커뮤니티 활성화
```

### 3. 컬렉션 욕구 자극

```
심리적 요소:
- 도감 완성 욕구
- 희귀 캐릭터 소유 욕구
- 랭킹 경쟁 욕구
- 자랑하기 욕구

시스템:
- 신규 캐릭터 정기 추가 (월 5-10종)
- 한정 캐릭터 이벤트
- 시즌별 테마 캐릭터
```

### 4. 간단한 개발, 빠른 출시

```
개발 최소화:
- 자동 전투 (AI 간소화)
- 2D 에셋 활용 (CraftPix, Kenny 등)
- Serverless 아키텍처 (비용 최소)
- 토스 앱인토스 활용 (배포 간소화)

목표:
- 9주 이내 출시
- 1-2명 개발 가능
- 초기 비용 ₩500만 이내
```

---

## 📝 참고 문서

- **GACHA 게임 전략**: gachagames/GACHA_GAME_STRATEGY.md
- **토스 앱인토스 레퍼런스**: memories/TOSS_APPS_IN_TOSS_REFERENCE.md
- **수익화 전략**: plans/MONETIZATION_STRATEGY.md
- **비용 최소화**: plans/ZERO_COST_ARCHITECTURE.md
- **React Native 가이드**: development/REACT_NATIVE_STACK.md

---

## 🎯 결론

**Simple GACHA 게임의 핵심**:
1. **단순함**: 게임플레이 최소화, 가챠와 수집만 집중
2. **중독성**: 컬렉션 욕구 + Pity 시스템 + 랭킹
3. **저렴함**: ₩1,200-11,900 소액 반복 과금
4. **빠름**: 9주 내 출시, 1-2명 개발

**성공 가능성**:
- ✅ 낮은 개발 난이도
- ✅ 빠른 출시
- ✅ 안정적 수익 모델
- ✅ F2P 친화적 설계

**다음 단계**:
→ **10개 Simple GACHA 게임 기획**
→ **상세 기획서 작성**
→ **TOP 3 우선 개발**

---

**END OF DOCUMENT**
