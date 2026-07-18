# GACHA 게임 전략 및 분석 문서

> **작성일**: 2025-10-27
> **목적**: 토스 앱인토스 플랫폼에서 성공적인 GACHA 게임 개발을 위한 전략 수립

---

## 📊 Executive Summary (핵심 요약)

### GACHA 게임 시장 현황
- **글로벌 시장 규모**: 2025년 약 $200억 (₩23조) 예상
- **수익화 트렌드**: 2020년 51% → 2023년 42%로 감소세
- **대체 모델**: 시즌 패스 54%, 구독 모델 47% (한국 시장)
- **성공 사례**: 원신, 붕괴: 스타레일, Fate/Grand Order

### 핵심 발견사항
1. **단순 가챠만으로는 부족**: 시즌 패스, 배틀 패스, 구독 모델 병행 필수
2. **Pity 시스템 필수**: Soft Pity + Hard Pity로 공정성 확보
3. **투명성 강화**: 확률 공개, 천장 시스템으로 신뢰 구축
4. **저렴한 과금 유도**: 대형 과금보다 소액 다회 과금으로 "가랑비에 옷 젖기" 전략
5. **커뮤니티 시스템**: 자랑하기, 랭킹, 전투 테스트로 사회적 가치 제공

---

## 📚 개발 리소스 참조

> **⭐ 게임 개발 필수 리소스**: [development/APP_DEVELOPMENT_TIPS.md](../development/APP_DEVELOPMENT_TIPS.md)
>
> 게임 개발에 필요한 디자인 리소스, UI 컴포넌트, 게임 엔진, 에셋 출처를 확인하세요:
> - **섹션 1**: 디자인 리소스 출처 (아이콘, 이미지)
> - **섹션 2**: React Native UI 라이브러리
> - **섹션 4**: 게임 개발 리소스 (그래픽, 사운드 에셋)
> - **섹션 5**: 2025년 UI/UX 트렌드
> - **섹션 6**: 성능 최적화 기법

---

## 🎮 국내외 유명 GACHA 게임 분석

### 📌 가챠 시스템 유형 분류

#### 글로벌형 가챠 (원신, FGO, 붕괴 스타레일)
- Pity 시스템 중심 (Soft + Hard)
- 투명한 확률 공개
- 천장 시스템 필수
- 캐릭터/무기 중심 수집

#### 한국형 가챠 (리니지2M, 검은사막 모바일)
- 컴플리트 가챠 (Complete Gacha) 구조
- 합성/제련/진화 루프
- 6단계 등급 체계
- BF Skinner Box 심리 자극

---

### 1. 원신 (Genshin Impact)

#### 수익 모델
- **2024년 9월 매출**: $45.3M (월간 약 ₩590억)
- **가챠 구조**: 한정 기원, 상시 기원, 무기 기원
- **Pity 시스템**:
  - Soft Pity: 74번째부터 확률 6%씩 증가
  - Hard Pity: 90번째 무조건 5성 확정
  - **천장 이월**: 픽업 실패 시 다음 픽업에서 확정

#### 핵심 전략
```
1. 변동 확률 시스템 (74번부터 급증)
2. 천장 스택 이월로 장기 투자 유도
3. 한정 캐릭터 + 정기 업데이트 (6주 주기)
4. 크로스 플랫폼 (PC, 모바일, 콘솔)
5. 과금은 캐릭터 풀 확장에 집중, Pay-to-Win 아님
```

#### 수익화 포인트
- **평균 픽업 확률**: 캐릭터 1.0666%, 무기 0.9323%
- **원석 가격**: 최소 ₩1,100 (60개) ~ 최대 ₩110,000 (6,480개)
- **평균 5성 획득 비용**: 약 ₩150,000~200,000 (천장 도달 시)

---

### 2. 붕괴: 스타레일 (Honkai: Star Rail)

#### 수익 모델
- **2024년 9월 매출**: $67M (₩870억, 1위)
- **특징**: 원신 개선 버전, 턴제 RPG로 접근성 향상

#### 핵심 전략
```
1. 원신보다 낮은 Pity (80~90연)
2. 빠른 캐릭터 출시 주기
3. 스토리 중심 + 한정 캐릭터 마케팅
4. 유저 친화적 천장 시스템
```

---

### 3. Fate/Grand Order (FGO)

#### 수익 모델
- **특징**: IP 기반 캐릭터 수집형
- **가챠 확률**: 5성 1% (천장 없음, 초기)
- **현재 개선**: 천장 시스템 도입 (330연)

#### 핵심 전략
```
1. 강력한 IP (Fate 시리즈)
2. 스토리 중심 콘텐츠
3. 한정 캐릭터 재등장 시스템
4. 저확률이지만 충성도 높은 팬층
```

---

### 4. Love and Deepspace

#### 수익 모델
- **2024년 9월 매출**: $62.5M (₩810억, 2위)
- **타겟**: 여성 유저 중심 로맨스 + 가챠

#### 핵심 전략
```
1. 로맨스 스토리 + 캐릭터 수집
2. 여성 유저 타겟팅 성공 사례
3. 감정적 몰입 → 과금 유도
```

---

### 5. 승리의 여신: NIKKE

#### 수익 모델
- **특징**: 섹시 콘셉트 + 슈팅 게임
- **가챠 구조**: 캐릭터 중심, 스킨 판매

#### 핵심 전략
```
1. 섹시 콘셉트로 특정 타겟 공략
2. 스킨 판매 (추가 수익원)
3. 이벤트 중심 운영
```

---

### 6. 한국형 가챠 MMORPG (리니지2M, 검은사막 모바일)

#### 수익 모델
- **특징**: 리니지 라이크 BM (Business Model)
- **시장 지배**: 한국 모바일 게임 매출 상위권 독식

#### 등급 체계 (6단계)
| 등급 | 색상/효과 | 설명 | 확률 |
|------|-----------|------|------|
| **일반 (Common)** | 회색/흰색 | 기초 장비·캐릭터·펫 | 50-60% |
| **고급 (Rare)** | 초록색 | 일반 사냥터용 | 20-30% |
| **희귀 (Epic)** | 파란색 | 주요 가챠 보상 | 10-15% |
| **영웅 (Hero)** | 보라색 | PvP·보스 콘텐츠 | 3-5% |
| **전설 (Legendary)** | 붉은색/황금 | 매우 낮은 확률 | 0.5-2% |
| **신화 (Mythic)** | 금색·이펙트 | 합성/고위 재료 필요 | 0.1-0.5% |

#### 컴플리트 가챠 (Complete Gacha) 구조
```
1. 뽑은 결과물을 조합하거나 컬렉션으로 완성시켜야 진정한 보상
2. 변신/인형 시스템: 카드를 모아 스탯 상승, 특정 조합 달성 시 추가 옵션
3. 컬렉션 시스템: 여러 가챠 결과를 모아 세트 효과
4. 패키지 가챠: 특정 확률로 상위 등급 확정, 중복 재화 소비 유도
```

#### BF Skinner Box 메커니즘
- **도박형 강화 심리**: 불확실한 보상으로 반복 행동 유도
- **변동 비율 강화**: 성공 확률이 고정되지 않아 중독성 증가
- **거의 성공 효과**: 합성 실패 시 "다음엔 성공할 것 같은" 심리 자극
- **재도전 유도**: 전설급 합성 실패 → 재료 재수집 → 재도전

#### 합성 시스템 (한국형 특화)
```typescript
interface SynthesisSystem {
  // 동일 등급 여러 개 조합하여 상위 등급 시도
  materials: {
    sameGradeItems: number; // 예: 영웅 4개
    synthesisStone: number;
    gold: number;
  };

  successRate: number; // 5-20% (매우 낮음)

  onSuccess: {
    result: 'higher_grade_item',
    gradeIncrease: 1
  };

  onFailure: {
    result: 'materials_lost', // 재료 소실!
    compensationRate: 0.3 // 30% 보상
  };
}

// 예시: 영웅 → 전설 합성
const heroToLegendary = {
  materials: {
    heroItems: 4,
    synthesisStone: 10,
    gold: 500000
  },
  successRate: 0.10, // 10%
  onFailure: {
    lost: '영웅 아이템 4개',
    compensation: '합성석 3개' // 재료의 30%
  }
};
```

#### 제련 시스템 (Refinement)
```typescript
interface RefinementSystem {
  // 무기나 방어구의 부옵션 재설정 (리롤)
  targetItem: Equipment;

  materials: {
    refinementStone: number;
    gold: number;
  };

  randomOptions: [
    { stat: 'attack', range: [10, 50] },
    { stat: 'criticalRate', range: [5, 20] },
    { stat: 'pvpDamage', range: [3, 15] }
  ];

  // 옵션 랜덤 부여 → 원하는 옵션 나올 때까지 반복 → 과금 유도
}
```

#### 진화/각성 시스템
```typescript
interface EvolutionSystem {
  // 캐릭터나 펫의 최대 레벨 달성 후 진화석으로 상위 단계 상승
  requirements: {
    maxLevel: boolean; // 최대 레벨 달성 필수
    evolutionStone: number;
    duplicateItem?: number; // 동일 아이템 (가챠 유도!)
  };

  stages: [
    { stage: 0, name: '기본' },
    { stage: 1, name: '진화 1단계', statBonus: 20 },
    { stage: 2, name: '진화 2단계', statBonus: 40 },
    { stage: 3, name: '전설 진화', statBonus: 60, newSkill: true }
  ];

  // 신화 등급 이상에서 각성: 추가 패시브 스킬 또는 외형 효과
  awakening: {
    minGrade: 'legendary',
    bonus: 'passive_skill + visual_effect'
  };
}
```

---

## 💡 GACHA 게임 수익화 핵심 전략

### 1. Pity 시스템 설계

#### 구간 확률 (Weighted Random) 구현
```typescript
// 등급별 구간 확률 테이블
interface RarityRange {
  rarity: number;
  probability: number;
  rangeStart: number;
  rangeEnd: number;
}

// 확률을 누적 구간으로 변환
function buildRarityRanges(probabilities: Record<number, number>): RarityRange[] {
  const ranges: RarityRange[] = [];
  let cumulativeStart = 0;

  for (const [rarity, prob] of Object.entries(probabilities)) {
    ranges.push({
      rarity: Number(rarity),
      probability: prob,
      rangeStart: cumulativeStart,
      rangeEnd: cumulativeStart + prob
    });
    cumulativeStart += prob;
  }

  return ranges;
}

// 예시: 5성 0.5%, 4성 5%, 3성 94.5%
const rarityProbabilities = {
  5: 0.005,  // 0.5%
  4: 0.05,   // 5%
  3: 0.945   // 94.5%
};

const ranges = buildRarityRanges(rarityProbabilities);
// [
//   { rarity: 5, probability: 0.005, rangeStart: 0, rangeEnd: 0.005 },
//   { rarity: 4, probability: 0.05, rangeStart: 0.005, rangeEnd: 0.055 },
//   { rarity: 3, probability: 0.945, rangeStart: 0.055, rangeEnd: 1.0 }
// ]

function weightedRandomGacha(ranges: RarityRange[]): number {
  const random = Math.random(); // 0.0 ~ 1.0

  for (const range of ranges) {
    if (random >= range.rangeStart && random < range.rangeEnd) {
      return range.rarity;
    }
  }

  return 3; // 기본값
}
```

#### Soft Pity (부드러운 천장) - 확률 점진 상승
```typescript
// 예시: 70번부터 확률 증가
function calculateGachaRate(pullCount: number): number {
  const baseRate = 0.05; // 5% 기본 확률

  if (pullCount < 70) {
    return baseRate;
  } else {
    // 70번부터 매 회 6%씩 증가
    const increase = (pullCount - 70) * 0.06;
    return Math.min(baseRate + increase, 1.0); // 최대 100%
  }
}

// 구체적인 확률 상승 예시 (원신 기준)
const softPityRates = {
  70: 0.015,  // 1.5%
  71: 0.021,  // 2.1% (+0.6%)
  72: 0.027,  // 2.7% (+0.6%)
  73: 0.033,  // 3.3% (+0.6%)
  74: 0.06,   // 6.0% (급증 시작)
  75: 0.12,   // 12% (+6%)
  76: 0.18,   // 18% (+6%)
  77: 0.24,   // 24% (+6%)
  78: 0.30,   // 30% (+6%)
  79: 0.36,   // 36% (+6%)
  80: 1.0     // 100% (Hard Pity)
};
```

#### Hard Pity (강제 천장)
```typescript
function performGacha(pullCount: number): GachaResult {
  if (pullCount >= 90) {
    // 90번째 무조건 최고 등급
    return { rarity: 5, guaranteed: true };
  }

  const rate = calculateGachaRate(pullCount);
  const random = Math.random();

  if (random < rate) {
    return { rarity: 5, guaranteed: false };
  }

  // 하위 등급 처리
  return lowerRarityGacha();
}
```

#### 천장 이월 시스템
```typescript
interface UserGachaState {
  userId: string;
  pullCount: number; // 현재 뽑기 횟수
  guaranteedNext: boolean; // 다음 픽업 확정 여부
  lastBannerPulled: string; // 마지막 뽑은 배너
}

// 배너 변경 시 카운트 이월
function switchBanner(user: UserGachaState, newBanner: string): void {
  // pullCount 유지!
  user.lastBannerPulled = newBanner;
  // guaranteedNext도 유지!
}
```

#### 서버-클라이언트 가챠 아키텍처
```typescript
// ===== 서버 사이드 (Cloudflare Workers) =====
// 보안: 서버에서 먼저 결과 결정 (클라이언트 조작 방지)

export async function handleGacha(request: Request, env: Env): Promise<Response> {
  const { userId, gachaType } = await request.json();

  // 1. 사용자 Pity 상태 조회
  const userGachaState = await env.DB.prepare(
    'SELECT * FROM user_gacha_state WHERE user_id = ? AND gacha_type = ?'
  ).bind(userId, gachaType).first();

  const pullCount = userGachaState.pull_count;

  // 2. 서버에서 가챠 결과 결정
  const result = performServerGacha(pullCount, gachaType);

  // 3. Pity 상태 업데이트
  await updatePityState(env.DB, userId, gachaType, result);

  // 4. 아이템 지급
  await grantItem(env.DB, userId, result.itemId);

  // 5. 클라이언트에 결과 전송
  return new Response(JSON.stringify({
    result: result,
    pullCount: pullCount + 1,
    nextPityAt: calculateNextPity(pullCount + 1)
  }));
}

// ===== 클라이언트 사이드 (React Native) =====
// 연출: 서버 결과를 받아 애니메이션 재생

async function performGachaPull() {
  // 1. 로딩 애니메이션 시작
  setLoading(true);

  // 2. 서버에 가챠 요청
  const response = await fetch('/api/gacha', {
    method: 'POST',
    body: JSON.stringify({ userId, gachaType: 'character' })
  });

  const data = await response.json();

  // 3. 결과 받은 후 연출 시작
  setLoading(false);
  await playGachaAnimation(data.result.rarity);

  // 4. 결과 표시
  showResult(data.result);
}
```

---

### 2. F2P 사용자 세분화 및 밸런스 전략

#### 사용자 등급 분류 (글로벌 표준)
| 등급 | 비율 | 월 평균 과금 | 특징 | 수익 기여도 |
|------|------|--------------|------|-------------|
| **F2P (Free-to-Play)** | 70-80% | ₩0 | 광고 시청, 무료 재화만 사용 | 광고 수익 (10-15%) |
| **Minnow (새우)** | 15-20% | ₩5,000-₩10,000 | 월간 패스, 소액 팩 구매 | 20-25% |
| **Dolphin (돌고래)** | 3-7% | ₩50,000-₩100,000 | 정기 과금, 이벤트 참여 | 30-35% |
| **Whale (고래)** | 1-3% | ₩300,000+ | 무제한 과금, VIP 유저 | 40-50% |

#### F2P 사용자 경험 설계 (중요!)
```typescript
// F2P 유저도 게임을 즐길 수 있어야 장기 리텐션 유지
const f2pExperience = {
  dailyGems: 100, // 일일 무료 보석 (광고 포함 150)
  weeklyGachaTickets: 3, // 주간 무료 뽑기권
  eventRewards: 'high', // 이벤트 보상 후하게

  // 월간 무료 뽑기 가능 횟수
  monthlyFreePulls: 30, // 일일 1회 + 이벤트 10회 + 광고 20회 (추가)

  // 천장 도달 가능성
  monthsToHardPity: 3, // 3개월 플레이 시 천장 1회 도달

  // 핵심: F2P도 "운 좋으면" 최고 등급 획득 가능
  fairPitySystem: true,
  transparentRates: true
};
```

#### Minnow 전환 전략 (핵심 타겟)
```typescript
// 소액 과금 유도: ₩1,000~₩5,000 상품 다양화
const minnowProducts = [
  {
    id: 'daily_gem',
    price: 1200,
    gems: 100,
    desc: '매일 100개씩 30일간',
    totalValue: 3000, // 3000개
    valuePerWon: 2.5 // 1원당 2.5개
  },
  {
    id: 'monthly_pass',
    price: 4900,
    benefits: [
      '매일 보석 100개 (월 3,000개)',
      '가챠 10% 할인',
      '일일 미션 보상 2배'
    ],
    targetSegment: 'minnow → dolphin 전환 핵심 상품'
  },
  {
    id: 'starter_pack',
    price: 2900,
    firstTimeOnly: true,
    bonus: '5배 보너스',
    gems: 1450,
    valuePerWon: 0.5 // 파격적 (첫 구매 유도)
  }
];
```

#### Dolphin 유지 전략
```typescript
// 정기 과금 유저 → VIP 혜택으로 이탈 방지
const dolphinRetention = {
  vipSystem: {
    level1: { spent: 50000, benefits: ['일일 가챠 1회 무료', '전용 아바타'] },
    level2: { spent: 100000, benefits: ['일일 가챠 2회 무료', '거래소 수수료 면제'] },
    level3: { spent: 300000, benefits: ['주간 5성 확정 1회', 'VIP 전용 이벤트'] }
  },

  subscriptionModel: {
    price: 9900, // 월 ₩9,900
    benefits: [
      '매일 보석 200개 (월 6,000개)',
      '가챠 20% 할인',
      '배틀패스 프리미엄 포함',
      '스태미나 회복 무제한'
    ],
    targetARPU: 50000 // Dolphin 유저 목표 ARPU
  }
};
```

#### Whale 서비스
```typescript
// 고액 과금 유저 → 특별 대우 (수익의 50% 기여)
const whaleService = {
  exclusiveContent: {
    limitedBanners: '한정 캐릭터 선행 뽑기',
    exclusiveSkins: 'VIP 전용 스킨',
    prioritySupport: '1:1 전담 CS'
  },

  whaleIncentives: {
    guildLeader: '길드 리더 전용 혜택',
    rankingRewards: '랭킹 1위 보상 (월 ₩100,000 상당)',
    communityStatus: '커뮤니티 내 위상 (뱃지, 칭호)'
  },

  // 주의: Pay-to-Win 과도하면 F2P 이탈 → 균형 필수
  balanceRule: 'Whale도 확률은 동일, 단지 시도 횟수가 많을 뿐'
};
```

---

### 3. 저렴한 과금 전략 ("가랑비에 옷 젖기")

#### 가격 구조 설계
```typescript
const gachaProducts = [
  { id: 'single_pull', price: 1200, gems: 160, pulls: 1 },
  { id: 'small_pack', price: 2900, gems: 400, pulls: 2.5, bonus: '10%' },
  { id: 'medium_pack', price: 5900, gems: 850, pulls: 5.3, bonus: '20%' },
  { id: 'large_pack', price: 11900, gems: 1800, pulls: 11.25, bonus: '30%' },
  // 최대 가격도 저렴하게 (₩11,900)
];

// 평균 거래액 목표: ₩5,000 이하
// 목표: 월 3~5회 소액 결제 유도
```

#### 일일 특가 및 이벤트
```typescript
const dailyDeals = {
  firstPurchaseBonus: {
    price: 990,
    gems: 300,
    bonus: '3배 보너스 (최초 1회)'
  },
  dailyDeal: {
    price: 2900,
    gems: 500,
    resetTime: '매일 00시',
    limit: 1
  },
  weeklyPass: {
    price: 4900,
    dailyGems: 100, // 7일간 700개
    duration: '7일'
  }
};
```

---

### 3. 다층 수익화 모델

#### Primary: GACHA (핵심)
- 캐릭터 뽑기: 70%
- 무기/장비 뽑기: 20%
- 스킨/외형: 10%

#### Secondary: 배틀 패스
```typescript
const battlePass = {
  free: {
    price: 0,
    rewards: '기본 보상 (30%)'
  },
  premium: {
    price: 4900, // 월간
    rewards: '프리미엄 보상 100%',
    bonus: '즉시 보상 + 경험치 부스트'
  }
};
```

#### Tertiary: 구독 모델
```typescript
const subscriptions = {
  monthly: {
    price: 5900,
    benefits: [
      '매일 보석 100개 (월 3,000개)',
      '가챠 10% 할인',
      '스태미나 회복 2배',
      'VIP 전용 아이템'
    ]
  }
};
```

#### Quaternary: 광고 (무료 유저)
- AdMob 보상형 광고: 보석 50개 제공
- 일일 3회 제한
- 전환 유도: "광고 보고 1회 무료 뽑기"

---

### 4. 사회적 기능 (자랑하기 시스템)

#### 컬렉션 공유
```typescript
interface CollectionShowcase {
  userId: string;
  showcaseCharacters: Character[]; // 최대 6명 전시
  totalCollection: number;
  rarity5Count: number;
  uniqueCount: number;
  publicProfile: boolean;
}

// 프로필 방문 시 표시
function displayShowcase(showcase: CollectionShowcase): void {
  // "이 유저는 5성 캐릭터를 15개 보유하고 있습니다"
  // "희귀도 달성률: 85%"
  // → 다른 유저의 과금 욕구 자극
}
```

#### 랭킹 시스템
```typescript
const rankingTypes = [
  'collectionRarity', // 희귀 컬렉션 순위
  'battlePower', // 전투력 순위
  'gachaLuck', // 가챠 운 순위 (최소 뽑기로 5성 획득)
  'fashionContest', // 스킨 패션 콘테스트
];

// 주간 보상 제공
const weeklyRewards = {
  top10: '프리미엄 보석 1000개',
  top100: '보석 500개',
  top1000: '보석 200개'
};
```

#### 전투 테스트 (PvP/PvE)
```typescript
interface BattleTest {
  type: 'pvp' | 'pve' | 'coop';
  rewardType: 'ranking' | 'participation';

  // 성장한 캐릭터로 경쟁
  // → 더 강한 캐릭터 필요 → 가챠 유도
}
```

#### 커뮤니티 시스템
```typescript
const communityFeatures = {
  guildSystem: {
    guildGacha: '길드원과 공동 뽑기 (확률 보너스)',
    guildShop: '길드 포인트로 아이템 구매',
    guildRaid: '협력 콘텐츠'
  },
  friendSystem: {
    friendGacha: '친구 추천으로 무료 뽑기권',
    giftSystem: '친구에게 보석 선물 (유료)'
  }
};
```

---

## 🎨 GACHA 게임 핵심 구성 요소

### 1. 뽑기 아이템 카테고리

#### 캐릭터
```typescript
interface Character {
  id: string;
  name: string;
  rarity: 1 | 2 | 3 | 4 | 5;
  element: 'fire' | 'water' | 'earth' | 'wind' | 'light' | 'dark';
  class: 'warrior' | 'mage' | 'archer' | 'healer' | 'tank';

  // 성장 시스템
  level: number;
  maxLevel: number;
  stars: number; // 돌파 단계

  // 가챠 메타데이터
  isLimited: boolean; // 한정 캐릭터
  bannerAppearance: Date[]; // 등장 배너 이력
}
```

#### 무기
```typescript
interface Weapon {
  id: string;
  name: string;
  rarity: 1 | 2 | 3 | 4 | 5;
  type: 'sword' | 'bow' | 'staff' | 'spear';

  // 강화 시스템
  level: number;
  enhancement: number; // 재련 단계 (0~5)

  stats: {
    attack: number;
    subStat: { type: string; value: number };
  };
}
```

#### 악세사리/장비
```typescript
interface Equipment {
  id: string;
  slot: 'helmet' | 'armor' | 'gloves' | 'boots' | 'accessory';
  rarity: 1 | 2 | 3 | 4 | 5;

  mainStat: Stat;
  subStats: Stat[];

  // 세트 효과
  setName?: string;
  setBonus?: SetBonus;
}
```

#### 펫/파트너
```typescript
interface Pet {
  id: string;
  name: string;
  rarity: 1 | 2 | 3 | 4 | 5;

  // 성장
  level: number;
  evolution: number; // 진화 단계

  // 스킬
  skills: PetSkill[];

  // 합성 시스템
  canMerge: boolean;
  mergeResult?: string; // 합성 시 결과물
}
```

#### 패션/스킨
```typescript
interface Skin {
  id: string;
  characterId: string;
  name: string;
  rarity: 'normal' | 'rare' | 'epic' | 'legendary';

  price?: number; // 직접 구매 가능
  gachaOnly: boolean; // 가챠 전용

  // 추가 효과
  statBonus?: { type: string; value: number };
}
```

---

### 2. 합성/진화/성장 시스템

#### 캐릭터 돌파 (Ascension)
```typescript
interface AscensionSystem {
  currentStars: number; // 0~6성

  // 돌파 재료
  ascensionMaterials: {
    duplicateCharacter?: number; // 동일 캐릭터 필요 (가챠 유도!)
    elementalStone: number;
    gold: number;
  };

  // 돌파 보너스
  statIncrease: {
    hpPercent: number;
    attackPercent: number;
  };

  newSkillUnlock?: Skill;
}

// 예시: 5성 → 6성 돌파
const ascend5to6 = {
  duplicateCharacter: 1, // 동일 캐릭터 1명 더 뽑아야 함!
  elementalStone: 50,
  gold: 100000,
  statBonus: { hp: 20, attack: 20 } // 20% 증가
};
```

#### 무기 재련 (Enhancement)
```typescript
interface WeaponEnhancement {
  currentLevel: number; // 0~5

  // 재련 재료
  materials: {
    duplicateWeapon?: number; // 동일 무기 (가챠 유도!)
    enhancementStone: number;
  };

  // 재련 효과
  bonusPerLevel: {
    mainStat: number; // 10% 증가
    subStat: number; // 15% 증가
  };
}
```

#### 펫 합성 시스템
```typescript
function mergePets(pet1: Pet, pet2: Pet): Pet | null {
  if (pet1.id !== pet2.id) {
    return null; // 동일 펫만 합성 가능
  }

  return {
    ...pet1,
    level: Math.max(pet1.level, pet2.level),
    evolution: pet1.evolution + 1, // 진화 단계 상승
    stats: increaseStats(pet1.stats, 1.5) // 50% 증가
  };
}

// 최고 등급 펫 합성 유도
// 예: 5성 펫 2마리 → 5.5성 펫 1마리
```

---

### 3. 뽑기 확률 설계

#### 기본 확률표
```typescript
const gachaRates = {
  rarity5: {
    base: 0.05, // 5% (원신보다 높음)
    pityStart: 70, // Soft Pity 시작
    pityIncrease: 0.06, // 매회 6% 증가
    hardPity: 80 // Hard Pity (원신보다 낮음)
  },
  rarity4: {
    base: 0.10, // 10%
    guaranteed: 10 // 10회마다 4성 확정
  },
  rarity3: {
    base: 0.85 // 나머지
  }
};
```

#### 픽업 시스템
```typescript
interface BannerSystem {
  bannerType: 'character' | 'weapon' | 'mixed';
  featuredItems: string[]; // 픽업 아이템 ID

  // 픽업 확률
  featuredRate: number; // 0.5 (50% 확률로 픽업)

  // 픽업 보장
  guaranteedFeatured: {
    enabled: boolean;
    afterFails: number; // 2회 실패 시 3번째 확정
  };
}

// 예시: 50% 픽업 + 2회 실패 시 확정
const characterBanner: BannerSystem = {
  bannerType: 'character',
  featuredItems: ['char_001'],
  featuredRate: 0.5,
  guaranteedFeatured: {
    enabled: true,
    afterFails: 2
  }
};
```

---

### 4. 재화 시스템

#### Primary 재화: 보석 (유료)
```typescript
interface PremiumCurrency {
  name: '다이아몬드' | '크리스탈' | '보석';

  // 획득 방법
  sources: [
    { method: 'purchase', amount: 'variable' },
    { method: 'dailyLogin', amount: 50 },
    { method: 'achievements', amount: 100 },
    { method: 'events', amount: 300 }
  ];

  // 사용처
  uses: [
    { item: 'gacha', cost: 160 }, // 1회 뽑기
    { item: 'staminaRefill', cost: 50 },
    { item: 'skinPurchase', cost: 1280 }
  ];
}
```

#### Secondary 재화: 골드 (무료)
```typescript
interface FreeCurrency {
  name: '골드' | '코인';

  // 획득: 게임 플레이로 무제한
  sources: ['battles', 'quests', 'dungeons'];

  // 사용: 캐릭터 육성
  uses: ['levelUp', 'skillUpgrade', 'ascension'];
}
```

#### Gacha Ticket (뽑기권)
```typescript
interface GachaTicket {
  type: 'single' | 'multi';

  // 획득 방법
  sources: [
    { method: 'dailyLogin', amount: 1 },
    { method: 'weeklyMission', amount: 3 },
    { method: 'event', amount: 10 },
    { method: 'purchase', price: 1200 }
  ];

  // 교환 비율
  gemConversion: 160; // 보석 160개 = 뽑기권 1장
}
```

---

## 🎯 토스 앱인토스 GACHA 게임 특화 전략

### 1. 플랫폼 제약 대응

#### 기술 스택 선택
```typescript
// ❌ 고사양 3D 그래픽 (React Native 부적합)
// ✅ 2D 일러스트 기반 수집형 (React Native 최적)

const recommendedStack = {
  graphics: '2D 일러스트 + 간단한 애니메이션',
  framework: 'React Native (Expo)',
  animation: 'Lottie (JSON 기반 애니메이션)',
  uiLibrary: 'React Native Paper / NativeBase',

  // 가챠 애니메이션
  gachaAnimation: 'Lottie + react-native-reanimated'
};
```

#### 용량 최적화
```typescript
// 이미지 최적화
const assetOptimization = {
  characterIllust: 'WebP 포맷, 최대 500KB',
  iconAssets: 'SVG 또는 Lottie',
  backgroundMusic: 'MP3 128kbps',

  // 다운로드 전략
  initialDownload: '50MB 이하',
  additionalAssets: 'On-demand download'
};
```

---

### 2. 토스 플랫폼 API 활용

#### 토스 로그인 연동
```typescript
// 토스 로그인으로 간편 가입
import { TossLogin } from '@toss/toss-apps-sdk';

async function handleLogin() {
  const user = await TossLogin.getUserInfo();

  // 신규 가입 보너스
  if (user.isNewUser) {
    await grantWelcomeBonus({
      gems: 1600, // 10회 뽑기
      gachaTickets: 5,
      starterCharacter: 'char_starter_001'
    });
  }
}
```

#### 토스페이 결제 통합
```typescript
import { TossPay } from '@toss/toss-apps-sdk';

async function purchaseGems(packageId: string) {
  const package = gemPackages.find(p => p.id === packageId);

  const payment = await TossPay.requestPayment({
    amount: package.price,
    orderName: `${package.gems}개 보석 팩`,
    orderId: `GEM_${Date.now()}`,
    successUrl: '/payment/success',
    failUrl: '/payment/fail'
  });

  if (payment.success) {
    await grantGems(userId, package.gems + package.bonus);
  }
}
```

#### 토스 메시지 발송 (리텐션)
```typescript
import { TossMessage } from '@toss/toss-apps-sdk';

// 한정 배너 알림
async function notifyLimitedBanner(userId: string) {
  await TossMessage.send({
    userId,
    title: '🎉 신규 한정 캐릭터 등장!',
    body: '전설의 검사 "아리아" 픽업 중! (72시간 한정)',
    imageUrl: 'https://cdn.example.com/banner/aria.jpg',
    deepLink: 'intoss://mygame/gacha/limited'
  });
}

// 무료 뽑기 알림
async function notifyFreeGacha(userId: string) {
  await TossMessage.send({
    userId,
    title: '💎 무료 10연차 사용 가능!',
    body: '오늘의 무료 뽑기를 받아가세요',
    deepLink: 'intoss://mygame/gacha/free'
  });
}
```

---

### 3. 비용 최소화 아키텍처

#### 서버리스 백엔드
```typescript
// Cloudflare Workers + D1 Database (무료)
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const { userId, gachaType } = await request.json();

    // 1. 사용자 뽑기 카운트 조회
    const userGacha = await env.DB.prepare(
      'SELECT * FROM user_gacha WHERE user_id = ?'
    ).bind(userId).first();

    // 2. 가챠 실행
    const result = performGacha(userGacha.pullCount, gachaType);

    // 3. 결과 저장
    await env.DB.prepare(
      'UPDATE user_gacha SET pull_count = ?, last_pull = ? WHERE user_id = ?'
    ).bind(userGacha.pullCount + 1, Date.now(), userId).run();

    // 4. 아이템 지급
    await env.DB.prepare(
      'INSERT INTO user_items (user_id, item_id, acquired_at) VALUES (?, ?, ?)'
    ).bind(userId, result.itemId, Date.now()).run();

    return new Response(JSON.stringify(result));
  }
};

// 비용: ₩0 (MAU 10,000까지)
```

#### 클라이언트 사이드 가챠 애니메이션
```typescript
// 서버 부담 0, 클라이언트에서 애니메이션 처리
import LottieView from 'lottie-react-native';

function GachaAnimation({ result }: { result: GachaResult }) {
  return (
    <LottieView
      source={require('./animations/gacha_reveal.json')}
      autoPlay
      loop={false}
      onAnimationFinish={() => {
        // 애니메이션 종료 후 결과 표시
        showResult(result);
      }}
    />
  );
}
```

---

### 4. 수익화 통합 (AdMob + IAP + 토스페이)

#### 무료 유저 (70%)
```typescript
// AdMob 보상형 광고
import { RewardedAd } from 'react-native-google-mobile-ads';

const rewarded = RewardedAd.createForAdRequest(adUnitId);

function WatchAdForGems() {
  rewarded.addAdEventListener(AdEventType.EARNED_REWARD, reward => {
    // 광고 시청 완료 시 보석 지급
    grantGems(userId, 50);
  });

  return (
    <Button title="광고 보고 보석 50개 받기" onPress={() => rewarded.show()} />
  );
}

// 일일 3회 제한
const dailyAdLimit = 3;
```

#### 유료 유저 (3%~5%)
```typescript
// 토스페이 + Google/Apple IAP
const paymentMethods = {
  toss: {
    platform: 'web',
    handler: TossPay.requestPayment
  },
  google: {
    platform: 'android',
    handler: RNIap.requestPurchase
  },
  apple: {
    platform: 'ios',
    handler: RNIap.requestPurchase
  }
};

async function purchasePackage(packageId: string) {
  const platform = detectPlatform();
  const handler = paymentMethods[platform].handler;

  await handler({
    productId: packageId,
    // ...
  });
}
```

---

## 📊 수익 시뮬레이션

### 시나리오: MAU 10,000 GACHA 게임

#### 사용자 분포
```
무료 유저 (70%): 7,000명
  - 광고 시청: 월 3회 × 7,000명 = 21,000회
  - 광고 수익: 21,000회 × ₩25 (보상형 eCPM) = ₩525,000

소액 과금 유저 (25%): 2,500명
  - 월 평균 ₩5,000 과금
  - 수익: 2,500명 × ₩5,000 = ₩12,500,000

고액 과금 유저 (5%): 500명
  - 월 평균 ₩50,000 과금
  - 수익: 500명 × ₩50,000 = ₩25,000,000

───────────────────────────────────
총 월 수익: ₩38,025,000 (약 3,800만원)
```

#### 비용 구조
```
서버 비용: ₩0 (Cloudflare 무료 플랜)
광고 비용: ₩0 (AdMob)
결제 수수료:
  - 토스페이: 3% × ₩12,500,000 = ₩375,000
  - Google/Apple: 15% × ₩25,000,000 = ₩3,750,000

───────────────────────────────────
총 비용: ₩4,125,000
순이익: ₩33,900,000 (약 3,400만원)
```

#### ARPU 계산
```
총 수익: ₩38,025,000
총 유저: 10,000명
ARPU: ₩3,803

무료 유저 ARPU: ₩75
유료 유저 ARPU: ₩12,500
```

---

## 🚀 개발 로드맵

### Phase 1: MVP 개발 (4주)

#### Week 1-2: 핵심 시스템
- [ ] 가챠 시스템 구현 (Pity 포함)
- [ ] 캐릭터 데이터베이스 구조 설계
- [ ] 기본 UI/UX (메인, 가챠, 인벤토리)

#### Week 3-4: 수집 및 성장
- [ ] 캐릭터 컬렉션 시스템
- [ ] 레벨업/돌파 시스템
- [ ] 간단한 전투 시스템 (PvE)

### Phase 2: 수익화 통합 (2주)

#### Week 5-6
- [ ] 토스페이 결제 연동
- [ ] Google/Apple IAP 연동
- [ ] AdMob 보상형 광고
- [ ] GA4 이벤트 트래킹

### Phase 3: 커뮤니티 기능 (2주)

#### Week 7-8
- [ ] 랭킹 시스템
- [ ] 컬렉션 공유 (프로필)
- [ ] 친구 시스템
- [ ] 전투 테스트 (PvP 기초)

### Phase 4: 라이브 운영 준비 (1주)

#### Week 9
- [ ] 배너 스케줄링 시스템
- [ ] 푸시 알림 (토스 메시지)
- [ ] 이벤트 시스템
- [ ] 검수 제출

---

## 📋 핵심 체크리스트

### 기획 단계
- [ ] Pity 시스템 설계 완료 (Soft + Hard)
- [ ] 캐릭터 라인업 30개 이상 확보
- [ ] 희귀도별 확률 테이블 작성
- [ ] 재화 경제 시뮬레이션 완료
- [ ] 가격 정책 수립 (₩1,200~₩11,900)

### 개발 단계
- [ ] React Native 가챠 시스템 구현
- [ ] Cloudflare Workers 백엔드 구축
- [ ] D1 Database 스키마 설계
- [ ] Lottie 애니메이션 통합
- [ ] 토스 API 연동 (로그인, 결제, 메시지)

### 수익화 단계
- [ ] AdMob 계정 생성 및 광고 단위 설정
- [ ] GA4 이벤트 설계 및 구현
- [ ] 토스페이 + IAP 결제 테스트
- [ ] 가격 A/B 테스트 계획

### 운영 단계
- [ ] 배너 스케줄 (월 2회 신규 캐릭터)
- [ ] 이벤트 캘린더 작성
- [ ] 푸시 알림 시나리오
- [ ] 커뮤니티 관리 계획

---

## 🎯 성공 지표 (KPI)

### 사용자 지표
- **MAU**: 10,000 (6개월 목표)
- **DAU/MAU**: 30% 이상
- **D7 리텐션**: 50% 이상 (가챠 게임 특성)
- **D30 리텐션**: 30% 이상

### 수익 지표
- **ARPU**: ₩3,000 이상
- **ARPPU**: ₩10,000 이상
- **전환율**: 30% (무료 → 유료 최소 1회)
- **월 수익**: ₩30,000,000 이상

### 참여 지표
- **평균 일일 가챠 횟수**: 5회 이상
- **월 평균 결제 횟수**: 3회 (유료 유저 기준)
- **배너당 평균 뽑기**: 50회 이상

---

## 💡 차별화 포인트

### 1. 토스 생태계 통합
- 토스페이 간편 결제 (마찰 최소화)
- 토스 포인트 적립/사용
- 토스 앱 내 바이럴 (공유 시 보너스)

### 2. 공정한 Pity 시스템
- 경쟁작보다 낮은 천장 (80연 vs 90연)
- 완전한 확률 공개
- 천장 이월 시스템

### 3. 저렴한 과금 구조
- 최소 ₩1,200, 최대 ₩11,900
- "가랑비에 옷 젖기" 전략
- 월 평균 ₩5,000 목표

### 4. 커뮤니티 중심
- 컬렉션 자랑하기
- 패션 콘테스트
- 친구 협력 보너스

---

## ⚖️ 법적 규제 및 컴플라이언스

### 국가별 가챠 법규 (필수 준수)

#### 한국 (대한민국)
```typescript
const koreaComplianceRules = {
  // 확률형 아이템 규제
  probabilityDisclosure: {
    required: true,
    law: '게임산업진흥에 관한 법률 제32조의3',
    details: [
      '모든 확률형 아이템의 등급별 확률 공개 필수',
      '소수점 둘째 자리까지 표시',
      '확률 변경 시 사전 공지 (7일 전)',
      '게임 내 명시적 위치에 표기'
    ]
  },

  ceilingSystem: {
    required: false, // 법적 의무 아님
    recommended: true, // 시장 관행상 권장
    reason: '소비자 보호 및 공정성 강화'
  },

  minorProtection: {
    ageLimit: 19, // 토스 앱인토스 필수 (만 19세 이상)
    monthlyLimit: null, // 법적 상한 없음 (자율 규제)
    parentConsent: false // 성인만 사용하므로 불필요
  },

  taxation: {
    vat: 0.10, // 부가가치세 10%
    corporateTax: 0.22 // 법인세 22%
  }
};

// 확률 공개 UI 예시
function ProbabilityDisclosure() {
  return (
    <View>
      <Text>확률형 아이템 정보 (게임산업진흥에 관한 법률 제32조의3)</Text>
      <Table>
        <Row>
          <Cell>등급</Cell>
          <Cell>획득 확률</Cell>
        </Row>
        <Row>
          <Cell>5성 (신화)</Cell>
          <Cell>0.50%</Cell>
        </Row>
        <Row>
          <Cell>4성 (전설)</Cell>
          <Cell>5.00%</Cell>
        </Row>
        <Row>
          <Cell>3성 (희귀)</Cell>
          <Cell>94.50%</Cell>
        </Row>
      </Table>
      <Text>※ 천장 시스템: 80회 뽑기 시 5성 확정</Text>
    </View>
  );
}
```

#### 중국
```typescript
const chinaComplianceRules = {
  ceilingSystem: {
    required: true, // 법적 의무
    law: '网络游戏管理办法 (2024年改正)',
    maxPulls: 300, // 최대 300회 이내 천장 필수
    enforcement: 'strict' // 엄격한 집행
  },

  probabilityDisclosure: {
    required: true,
    minProbability: 0.01, // 최소 1% 이상 (최고 등급)
    updateFrequency: 'realtime' // 실시간 확률 공개
  },

  minorProtection: {
    ageLimit: 18,
    monthlyLimit: {
      under8: 0, // 8세 미만 금지
      under16: 200, // 16세 미만 월 200위안
      under18: 400  // 18세 미만 월 400위안
    },
    playTime: {
      weekday: 60, // 평일 60분
      weekend: 120 // 주말 120분
    }
  },

  // 중국 진출 시 필수 (본 프로젝트는 토스 플랫폼이므로 해당 없음)
  licenseRequired: ['ICP', '版号 (판호)', '文化部备案']
};
```

#### 일본
```typescript
const japanComplianceRules = {
  kompleteGachaProhibition: {
    prohibited: true, // 컴플리트 가챠 금지
    law: '景品表示法 (소비자청 규제)',
    definition: '여러 아이템을 조합해야 최종 보상을 받는 구조 금지',
    penalty: '최대 3억엔 벌금'
  },

  probabilityDisclosure: {
    required: false, // 법적 의무 아님
    industryStandard: true, // 업계 자율 규제
    minProbability: 0.01, // 1% 규칙 (업계 관행)
    details: 'CESA (일본 컴퓨터엔터테인먼트협회) 가이드라인'
  },

  paymentLimit: {
    ios: {
      under13: monthlyParentApproval,
      under20: recommendedLimit
    },
    android: {
      carrier: 'carrier-based limits'
    }
  }
};
```

#### 유럽연합 (EU)
```typescript
const euComplianceRules = {
  gdpr: {
    required: true,
    userConsent: 'explicit', // 명시적 동의 필수
    dataMinimization: true,
    rightToForget: true
  },

  lootBoxRegulation: {
    status: 'under review', // 2024년 현재 검토 중
    countries: {
      netherlands: 'strict', // 네덜란드: 도박으로 분류
      belgium: 'prohibited', // 벨기에: 라이센스 없이 금지
      uk: 'self-regulation' // 영국: 자율 규제
    }
  },

  ageRating: {
    pegi: 18, // 가챠 포함 시 PEGI 18 권장
    usk: 16 // 독일 USK 16+
  }
};
```

### 컴플라이언스 체크리스트
```typescript
const complianceChecklist = {
  korea: [
    '✅ 확률 공개 (소수점 둘째 자리)',
    '✅ 천장 시스템 도입 (80회)',
    '✅ 만 19세 이상 (토스 플랫폼)',
    '✅ 부가가치세 10% 신고',
    '✅ 확률 변경 시 7일 전 공지'
  ],

  global: [
    '⚠️ 중국 진출 시 판호 필수 (N/A)',
    '⚠️ 일본 컴플리트 가챠 금지 준수',
    '⚠️ EU GDPR 준수 (개인정보)',
    '✅ 각국 연령 제한 준수'
  ]
};
```

---

## 🎪 Live Ops 전략 (운영 계획)

### 1. 배너 스케줄 전략

#### 한정 배너 (Limited Banner) 사이클
```typescript
const bannerSchedule = {
  frequency: 'biweekly', // 2주마다 신규 배너
  duration: 14, // 각 배너 14일 지속

  // 월간 스케줄
  monthlySchedule: [
    {
      week: '1-2',
      banner: '신규 한정 캐릭터 A',
      type: 'character',
      featured: ['char_001'],
      pityCarryover: true
    },
    {
      week: '3-4',
      banner: '신규 한정 무기 B',
      type: 'weapon',
      featured: ['weapon_001', 'weapon_002'],
      pityCarryover: false // 무기는 별도 카운트
    }
  ],

  // 재등장 (Rerun) 전략
  rerunPolicy: {
    interval: 180, // 6개월 후 재등장
    reason: 'FOMO 완화 + 신규 유저 기회 제공',
    frequency: '월 1회 (신규와 병행)'
  }
};
```

#### 상시 배너 (Standard Banner)
```typescript
const standardBanner = {
  available: 'always', // 항상 이용 가능
  pool: 'all non-limited items', // 한정 제외 전체
  pitySystem: true, // 천장 시스템 동일
  cost: 160, // 보석 160개 (한정과 동일)

  // 신규 아이템 추가 정책
  newItemAddition: {
    limitedAfter: 90, // 한정 종료 90일 후 상시 추가
    announcement: '1주 전 공지'
  }
};
```

### 2. 이벤트 전략

#### 이벤트 캘린더 (Event Calendar)
```typescript
const eventCalendar = {
  // 일일 이벤트
  daily: {
    dailyLogin: {
      rewards: ['보석 50개', '뽑기권 1장 (7일차)'],
      resetTime: '00:00 KST'
    },
    dailyMission: {
      tasks: ['가챠 1회', '전투 3회', '로그인'],
      rewards: '보석 100개'
    }
  },

  // 주간 이벤트
  weekly: {
    weekendBonus: {
      day: ['토', '일'],
      bonus: '가챠 첫 10연 50% 할인',
      goal: '주말 접속 유도'
    },
    weeklyBoss: {
      availability: '목~일',
      rewards: '진화석, 합성석',
      difficulty: 'hard'
    }
  },

  // 월간 이벤트
  monthly: {
    monthlyPass: {
      price: 4900,
      rewards: '일일 보석 100개 × 30일',
      bonus: '즉시 보석 500개'
    },
    seasonPass: {
      free: '기본 보상',
      premium: {
        price: 9900,
        rewards: '프리미엄 보상 + 5성 캐릭터 확정권'
      }
    }
  },

  // 특별 이벤트 (Seasonal)
  seasonal: {
    newYear: {
      period: '1/1 ~ 1/15',
      event: '신년 무료 10연차 + 5성 확정권',
      goal: '복귀 유저 유도'
    },
    anniversary: {
      period: '출시일 기념 (2주)',
      event: '기념 한정 캐릭터 + 무료 100연차',
      goal: '대규모 수익 창출'
    },
    summer: {
      period: '7/1 ~ 8/31',
      event: '여름 스킨 가챠 + 이벤트 던전',
      goal: '신규 컨텐츠 제공'
    }
  }
};
```

### 3. PLC (Player Life Cycle) 설계

#### 신규 유저 (D0-D7)
```typescript
const newPlayerJourney = {
  d0: {
    welcome: '신규 가입 보너스: 보석 1600개 (10연차)',
    tutorial: '가챠 시스템 튜토리얼 + 무료 10연차',
    starterGift: '4성 캐릭터 선택권 (3종 중 1)'
  },

  d1: {
    dailyLogin: '보석 100개',
    mission: '첫 일일 미션 완료 시 보석 200개'
  },

  d3: {
    event: '3일 로그인 보상: 뽑기권 5장',
    push: '토스 메시지: "3일 보상 받아가세요!"'
  },

  d7: {
    milestone: '7일 연속 로그인: 5성 캐릭터 확정권',
    conversion: '첫 구매 유도 (스타터 팩 ₩2,900)'
  }
};
```

#### 활성 유저 (D8-D30)
```typescript
const activePlayerRetention = {
  weeklyGoals: {
    mission: '주간 미션 완료 시 뽑기권 3장',
    ranking: '주간 랭킹 보상',
    guild: '길드 활동 보상'
  },

  engagementEvents: {
    limitedBanner: '2주마다 신규 한정 캐릭터',
    pvpSeason: '월간 PvP 시즌 랭킹',
    guildRaid: '주간 길드 레이드'
  },

  conversionTriggers: {
    monthlyPass: 'D14에 월간 패스 프로모션',
    battlePass: 'D21에 시즌 패스 구매 유도'
  }
};
```

#### 휴면 유저 (D30+)
```typescript
const dormantPlayerReactivation = {
  detection: {
    threshold: 7, // 7일 미접속 시 휴면
    notification: '토스 메시지 발송'
  },

  reactivationCampaign: {
    d7: {
      message: '그리운 친구여! 복귀 보너스 대기 중!',
      reward: '보석 500개'
    },
    d14: {
      message: '신규 한정 캐릭터 등장! 무료 10연차 제공',
      reward: '무료 10연차 + 보석 1000개'
    },
    d30: {
      message: '마지막 기회! 5성 확정권 제공',
      reward: '5성 캐릭터 확정권'
    }
  },

  winbackStrategy: {
    newContent: '신규 스토리 챕터 공개',
    powerCreep: '신규 메타 캐릭터 (기존보다 강력)',
    event: '복귀 유저 전용 이벤트 던전'
  }
};
```

#### 이탈 유저 (D60+)
```typescript
const churnedPlayerStrategy = {
  analysis: {
    reason: ['컨텐츠 부족', '과금 압박', '메타 변화'],
    action: 'F2P 경험 개선 + 신규 컨텐츠 추가'
  },

  lastResort: {
    d90: {
      message: '당신만을 위한 특별 복귀 이벤트!',
      reward: '5성 캐릭터 2개 확정권 + 보석 3000개'
    }
  },

  acceptLoss: {
    threshold: 180, // 6개월 미접속
    action: '더 이상 푸시 발송 안 함 (법적 이슈 방지)'
  }
};
```

### 4. 커뮤니티 관리 전략

#### 공식 채널 운영
```typescript
const communityChannels = {
  officialCafe: {
    platform: '네이버 카페',
    content: ['공지사항', '이벤트', '팬아트', '가챠 인증'],
    moderation: '주 3회 이상 관리'
  },

  discord: {
    channels: ['공지', '가챠-자랑', '팁-공략', '버그-신고'],
    events: '주간 가챠 이벤트 (최고 등급 인증 시 보상)'
  },

  socialMedia: {
    twitter: '신규 캐릭터 티저 + 이벤트 공지',
    instagram: '일러스트 + 스크린샷 공유',
    youtube: 'PV, 공략, 가챠 확률 검증 영상'
  }
};
```

#### 인플루언서 협업
```typescript
const influencerMarketing = {
  targetCreators: {
    tier1: {
      subscribers: '100만+',
      cost: '₩500만~₩1000만',
      content: '신규 캐릭터 홍보 영상'
    },
    tier2: {
      subscribers: '10만~50만',
      cost: '₩100만~₩300만',
      content: '가챠 확률 검증, 공략'
    },
    tier3: {
      subscribers: '1만~10만',
      cost: '무료 (보석 지급)',
      content: '리뷰, 플레이 영상'
    }
  },

  campaignGoals: {
    awareness: '신규 유저 유입 (D0)',
    engagement: '가챠 이벤트 참여 유도',
    conversion: '첫 구매 전환'
  }
};
```

---

## 🔗 다음 단계

1. **10개 GACHA 게임 간단 기획**: 구체적인 게임 콘셉트 10개 도출
2. **상세 기획서 템플릿 생성**: 통일된 형식으로 기획 진행
3. **병렬 상세 기획**: 10개 게임 각각 상세 아키텍처 및 기획서 작성

---

**END OF STRATEGY DOCUMENT**
