# 토스 앱인토스 수익화 전략 상세 가이드

> **작성일**: 2025-10-26
> **목적**: AdMob, GA4, 인앱결제 통합 수익화 전략

---

## 🛠️ 제로 비용 기술 스택

> **목표**: 서버 비용 ₩0으로 MAU 10,000까지 운영

### 프론트엔드 (₩0)
- **네이티브 앱**: React Native (Expo)
- **웹 앱**: Next.js 16+ (Node.js 20.9+, TypeScript 5+, React 19.2)
- **배포**: EAS Build (무료) → 토스 CDN

### 백엔드 서버리스 (₩0)
- **우선**: Vercel Edge Functions (100만 실행/월 무료)
- **확장**: Cloudflare Workers (1,000만 요청/월 무료)
- **대안**: Firebase Cloud Functions (200만 호출/월 무료)
- **핵심**: 전용 서버 없음, FaaS(Function as a Service)만 사용

### 데이터베이스 (₩0)
- **초기**: Firebase Firestore (1GB + 150만 읽기/월 무료)
- **확장**: Cloudflare D1 (5GB + 1.5억 읽기/월 무료)
- **주의**: Supabase는 7일 비활성 시 일시 정지

### 파일 저장 (₩0)
- **이미지**: Cloudflare R2 (10GB 무료, 대역폭 무제한)
- **대안**: Firebase Storage (5GB + 1GB/일 다운로드 무료)

### 수익화 통합 (₩0)
- **광고**: Google AdMob (react-native-google-mobile-ads)
- **분석**: Google Analytics 4 (Firebase Analytics - 완전 무료)
- **결제**: 토스페이먼츠 API, react-native-iap (Google/Apple)

### 모니터링 (₩0)
- **에러 추적**: Sentry (5,000 이벤트/월 무료)
- **로그**: Cloudflare Workers 내장 로그
- **성능**: Vercel Analytics (무료)

### 비용 발생 시점
- **MAU < 10,000**: 완전 무료 (₩0/월)
- **MAU 10,000~50,000**: Firestore 초과 시 Cloudflare D1 마이그레이션 (₩0 유지)
- **MAU > 50,000**: Cloudflare Workers Pro 전환 (₩6,500/월)

---

## 📊 수익화 구조 Overview

```
┌─────────────────────────────────────────┐
│        토스 앱인토스 AI 앱 생태계           │
├─────────────────────────────────────────┤
│                                         │
│  [무료 사용자 70%]                        │
│    ├─ AdMob 배너 광고                    │
│    ├─ AdMob 전면 광고                    │
│    └─ 보상형 광고 (옵션)                  │
│         → 월 평균 광고 수익: 사용자당 800원│
│                                         │
│  [프리미엄 사용자 3%]                     │
│    ├─ 토스페이 정기결제 (4,900원/월)      │
│    ├─ Google Play 결제                  │
│    └─ Apple IAP                         │
│         → 월 평균 구독 수익: 4,900원      │
│                                         │
│  [크레딧 구매 사용자 5%]                  │
│    └─ 소액 단건 결제 (2,900~9,900원)     │
│         → 평균 객단가: 4,500원           │
│                                         │
│  [제휴 수익 2%]                          │
│    └─ 미용실, 병원, 쇼핑몰 연결 수수료    │
│                                         │
└─────────────────────────────────────────┘
          ↓
    GA4로 전체 추적 및 최적화
```

---

## 🎯 Part 1: Google AdMob 통합 전략

### 1.1 AdMob 계정 설정

#### STEP 1: AdMob 계정 생성
```
1. https://admob.google.com 접속
2. Google 계정으로 로그인
3. AdMob 계정 생성
   - 국가: 대한민국
   - 통화: KRW (원)
   - 시간대: (GMT+09:00) 서울
4. 결제 정보 입력 (수익 지급용)
   - 은행 계좌 정보
   - 사업자 정보 (개인사업자 또는 법인)
```

#### STEP 2: 앱 등록
```
1. AdMob 콘솔 → "앱" → "앱 추가"
2. 플랫폼 선택
   - Android: com.yourcompany.appname
   - iOS: iOS 번들 ID
   - Web/WebView: 웹 앱으로 등록
3. 앱 이름 입력
4. 앱 스토어 URL (출시 후) 또는 "앱이 출시되지 않음" 선택
```

#### STEP 3: 광고 단위 생성
각 앱당 광고 단위 ID 발급:

| 광고 타입 | 단위 이름 | 권장 배치 위치 |
|---------|---------|--------------|
| 배너 (320x50) | `banner_home` | 메인 화면 하단 |
| 전면 | `interstitial_complete` | AI 생성 완료 후 |
| 보상형 | `rewarded_extra_credits` | 추가 크레딧 획득 |
| 네이티브 | `native_feed` | 콘텐츠 리스트 사이 |

---

### 1.2 토스 앱인토스 환경별 SDK 연동

#### Case A: WebView 기반 앱 (추정)

**방법 1: Google Publisher Tag (GPT)**
```html
<!-- index.html -->
<!DOCTYPE html>
<html>
<head>
  <script async src="https://securepubads.g.doubleclick.net/tag/js/gpt.js"></script>
  <script>
    window.googletag = window.googletag || {cmd: []};
    googletag.cmd.push(function() {
      // 배너 광고 슬롯 정의
      googletag.defineSlot('/12345678/banner_home', [320, 50], 'banner-ad')
        .addService(googletag.pubads());
      googletag.pubads().enableSingleRequest();
      googletag.enableServices();
    });
  </script>
</head>
<body>
  <!-- 앱 콘텐츠 -->
  <div id="app-content">
    <!-- AI 기능 UI -->
  </div>

  <!-- 배너 광고 -->
  <div id="banner-ad" style="position: fixed; bottom: 0; width: 100%;">
    <script>
      googletag.cmd.push(function() { googletag.display('banner-ad'); });
    </script>
  </div>
</body>
</html>
```

**방법 2: AdSense Auto Ads (더 간단)**
```html
<head>
  <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX"
     crossorigin="anonymous"></script>
</head>
<body>
  <!-- 자동으로 최적 위치에 광고 삽입 -->
</body>
```

**전면 광고 구현**:
```javascript
// AI 생성 완료 후 전면 광고 표시
function showInterstitialAd() {
  if (window.adsbygoogle && !isPremiumUser()) {
    // 전면 광고 로직
    const interstitialSlot = googletag.defineOutOfPageSlot(
      '/12345678/interstitial_complete',
      googletag.enums.OutOfPageFormat.INTERSTITIAL
    );

    if (interstitialSlot) {
      interstitialSlot.addService(googletag.pubads());
      googletag.display(interstitialSlot);
    }
  }
}

// AI 생성 완료 시
async function generateResume() {
  const result = await callGeminiAPI();
  showInterstitialAd(); // 광고 표시
  displayResult(result);
}
```

---

#### Case B: React Native 기반 앱

**설치**:
```bash
npm install react-native-google-mobile-ads
```

**초기화** (App.js):
```javascript
import mobileAds from 'react-native-google-mobile-ads';

mobileAds()
  .initialize()
  .then(adapterStatuses => {
    console.log('AdMob initialized');
  });
```

**배너 광고**:
```javascript
import { BannerAd, BannerAdSize, TestIds } from 'react-native-google-mobile-ads';

const adUnitId = __DEV__
  ? TestIds.BANNER
  : 'ca-app-pub-XXXXXXXXXXXXXXXX/YYYYYYYYYY';

function HomeScreen() {
  return (
    <View style={{ flex: 1 }}>
      {/* 앱 콘텐츠 */}
      <View style={{ flex: 1 }}>
        <AIFeature />
      </View>

      {/* 하단 배너 */}
      <BannerAd
        unitId={adUnitId}
        size={BannerAdSize.ANCHORED_ADAPTIVE_BANNER}
        requestOptions={{
          requestNonPersonalizedAdsOnly: true, // GDPR 대응
        }}
      />
    </View>
  );
}
```

**전면 광고**:
```javascript
import { InterstitialAd, AdEventType } from 'react-native-google-mobile-ads';

const interstitial = InterstitialAd.createForAdRequest(
  'ca-app-pub-XXXXXXXXXXXXXXXX/ZZZZZZZZZZ'
);

// 광고 미리 로드
useEffect(() => {
  const unsubscribe = interstitial.addAdEventListener(AdEventType.LOADED, () => {
    console.log('Interstitial loaded');
  });

  interstitial.load();
  return unsubscribe;
}, []);

// AI 생성 완료 후 표시
function handleGenerationComplete() {
  if (interstitial.loaded && !isPremiumUser) {
    interstitial.show();
  }
}
```

**보상형 광고**:
```javascript
import { RewardedAd, RewardedAdEventType } from 'react-native-google-mobile-ads';

const rewarded = RewardedAd.createForAdRequest(
  'ca-app-pub-XXXXXXXXXXXXXXXX/WWWWWWWWWW'
);

rewarded.addAdEventListener(RewardedAdEventType.EARNED_REWARD, reward => {
  console.log('User earned reward', reward);
  // 크레딧 5회 지급
  grantExtraCredits(5);
});

// "광고 보고 +5회 받기" 버튼
function WatchAdButton() {
  return (
    <Button
      title="광고 보고 +5회 사용권 받기"
      onPress={() => rewarded.show()}
    />
  );
}
```

---

### 1.3 광고 최적화 전략

#### A. 광고 배치 Best Practices

**원칙**:
1. **사용자 경험 우선**: 과도한 광고는 이탈률 증가
2. **자연스러운 타이밍**: 작업 완료 후, 화면 전환 시
3. **가치 교환**: 보상형 광고로 긍정적 경험 제공

**앱별 권장 배치**:

| 앱 | 배너 | 전면 | 보상형 | 예상 세션당 광고 수 |
|-----|------|------|--------|------------------|
| 이력서 작성기 | 하단 고정 | 생성 완료 후 | X | 2개 |
| 프로필 생성기 | 하단 고정 | 이미지 생성 완료 | 고해상도 다운로드 시 | 3개 |
| 영어 튜터 | 하단 고정 | 대화 5회마다 | 추가 대화권 | 4개 |
| 감정 일기 | X (콘텐츠 집중) | 일기 저장 후 | X | 1개 |

#### B. 광고 빈도 제한 (Frequency Capping)

```javascript
// 전면 광고 빈도 제한 (세션당 1회)
let interstitialShownThisSession = false;

function showInterstitialIfNeeded() {
  if (!interstitialShownThisSession && !isPremiumUser) {
    interstitial.show();
    interstitialShownThisSession = true;
  }
}

// 세션 초기화 (앱 재시작 시)
app.on('foreground', () => {
  interstitialShownThisSession = false;
});
```

#### C. A/B 테스트 계획

**테스트 항목**:
1. 광고 위치 (상단 vs 하단)
2. 광고 타이밍 (즉시 vs 3초 후)
3. 보상형 광고 보상량 (5회 vs 10회)

**Firebase Remote Config 활용**:
```javascript
import remoteConfig from '@react-native-firebase/remote-config';

// 원격으로 광고 빈도 조절
const adFrequency = remoteConfig().getValue('ad_frequency').asNumber();
```

---

### 1.4 AdMob 수익 예측

#### 한국 시장 벤치마크 (2025년 기준)

| 광고 타입 | eCPM (KRW) | eCPM (USD) | Fill Rate |
|---------|-----------|-----------|----------|
| 배너 | ₩500-2,000 | $0.5-2 | 95% |
| 전면 | ₩3,000-10,000 | $3-8 | 85% |
| 보상형 | ₩10,000-25,000 | $10-20 | 90% |
| 네이티브 | ₩1,000-5,000 | $1-4 | 80% |

#### 수익 시뮬레이션: AI 이력서 작성기

**가정**:
- MAU: 5,000명
- 월 평균 세션: 4회/사용자
- 세션당 광고: 2개 (배너 1 + 전면 1)

**계산**:
```
총 광고 노출 = 5,000명 × 4세션 × 2광고 = 40,000 노출

배너 수익:
- 20,000 노출 × ₩1,000 eCPM = ₩20,000

전면 수익:
- 20,000 노출 × ₩6,000 eCPM = ₩120,000

월 총 광고 수익: ₩140,000 (약 140만원)
```

**낙관적 시나리오 (MAU 20,000)**:
```
140만원 × 4 = 월 560만원
```

---

## 📈 Part 2: Google Analytics 4 (GA4) 통합

### 2.1 Firebase + GA4 설정

#### STEP 1: Firebase 프로젝트 생성
```
1. https://console.firebase.google.com 접속
2. "프로젝트 추가"
3. 프로젝트 이름: "toss-apps-ai-resume" (앱별로 생성)
4. Google 애널리틱스 사용 설정: ON
5. GA4 계정 선택 또는 생성
```

#### STEP 2: 앱 등록
```
Android:
- Android 패키지 이름: com.yourcompany.appname
- google-services.json 다운로드

iOS:
- iOS 번들 ID: com.yourcompany.appname
- GoogleService-Info.plist 다운로드

Web:
- 측정 ID: G-XXXXXXXXXX
```

---

### 2.2 SDK 연동

#### WebView 앱 (gtag.js)

```html
<!-- index.html -->
<head>
  <!-- Google tag (gtag.js) -->
  <script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
  <script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', 'G-XXXXXXXXXX', {
      'user_id': 'USER_ID_HERE', // 토스 userKey 사용
      'send_page_view': false // 수동 페이지뷰 추적
    });
  </script>
</head>
```

**이벤트 추적**:
```javascript
// 페이지뷰
function trackPageView(pageName) {
  gtag('event', 'page_view', {
    page_title: pageName,
    page_location: window.location.href
  });
}

// AI 생성 시작
function trackAIGenerationStart(type) {
  gtag('event', 'ai_generation_start', {
    content_type: type, // 'resume', 'profile', 'diary'
    timestamp: Date.now()
  });
}

// AI 생성 완료
function trackAIGenerationComplete(type, duration) {
  gtag('event', 'ai_generation_complete', {
    content_type: type,
    duration_ms: duration,
    success: true
  });
}

// 프리미엄 전환
function trackPremiumPurchase(amount) {
  gtag('event', 'purchase', {
    transaction_id: 'TXN_12345',
    value: amount,
    currency: 'KRW',
    items: [{
      item_id: 'premium_monthly',
      item_name: '프리미엄 월간 구독',
      price: amount
    }]
  });
}

// 광고 노출
function trackAdImpression(adType) {
  gtag('event', 'ad_impression', {
    ad_unit: adType, // 'banner', 'interstitial', 'rewarded'
    ad_platform: 'admob'
  });
}
```

---

#### React Native 앱 (Firebase SDK)

**설치**:
```bash
npm install @react-native-firebase/app @react-native-firebase/analytics
```

**초기화** (App.js):
```javascript
import analytics from '@react-native-firebase/analytics';

// 사용자 ID 설정
async function setUserId(tossUserKey) {
  await analytics().setUserId(tossUserKey);
}

// 사용자 속성 설정
async function setUserProperties(user) {
  await analytics().setUserProperties({
    account_age_days: user.accountAgeDays,
    premium_status: user.isPremium ? 'premium' : 'free',
    last_active: new Date().toISOString()
  });
}
```

**화면 추적**:
```javascript
import { useEffect } from 'react';
import analytics from '@react-native-firebase/analytics';

function ResumeScreen({ navigation }) {
  useEffect(() => {
    // 화면 진입 시
    analytics().logScreenView({
      screen_name: 'ResumeCreation',
      screen_class: 'ResumeScreen'
    });
  }, []);

  return <View>...</View>;
}
```

**이벤트 로깅**:
```javascript
// AI 생성
async function handleGenerate() {
  await analytics().logEvent('ai_generation_start', {
    content_type: 'resume',
    template: 'corporate'
  });

  const startTime = Date.now();
  const result = await generateResume();

  await analytics().logEvent('ai_generation_complete', {
    content_type: 'resume',
    duration_ms: Date.now() - startTime,
    success: true
  });
}

// 구매 이벤트
async function trackPurchase(purchaseData) {
  await analytics().logEvent('purchase', {
    transaction_id: purchaseData.orderId,
    value: purchaseData.amount,
    currency: 'KRW',
    items: [{
      item_id: purchaseData.productId,
      item_name: purchaseData.productName,
      price: purchaseData.amount
    }]
  });
}
```

---

### 2.3 핵심 이벤트 정의

#### 필수 추적 이벤트 (10개)

| 이벤트명 | 트리거 시점 | 파라미터 | 목적 |
|---------|-----------|---------|------|
| `first_open` | 앱 최초 실행 | - | 신규 유입 측정 |
| `session_start` | 세션 시작 | - | 활성 사용자 |
| `screen_view` | 화면 전환 | `screen_name` | 사용자 흐름 |
| `ai_generation_start` | AI 생성 시작 | `content_type` | 기능 사용률 |
| `ai_generation_complete` | AI 생성 완료 | `content_type`, `duration_ms` | 성공률, 성능 |
| `ad_impression` | 광고 노출 | `ad_unit`, `ad_platform` | 광고 수익 분석 |
| `premium_viewed` | 프리미엄 페이지 조회 | - | 전환 퍼널 |
| `purchase` | 결제 완료 | `value`, `currency` | 수익 추적 |
| `error_occurred` | 오류 발생 | `error_message`, `error_code` | 품질 모니터링 |
| `share` | 콘텐츠 공유 | `content_type`, `method` | 바이럴 측정 |

#### 맞춤 사용자 속성

```javascript
// 사용자 세그먼트용
analytics().setUserProperties({
  user_tier: 'free', // 'free', 'premium', 'churned'
  signup_date: '2025-10-26',
  total_generations: 15,
  days_since_last_use: 2,
  preferred_feature: 'resume' // 가장 많이 사용한 기능
});
```

---

### 2.4 GA4 대시보드 및 분석

#### 핵심 보고서 설정

**1. 획득 보고서**
```
질문: "사용자가 어디서 오는가?"
지표:
- 신규 사용자 (first_open)
- 소스/매체 (토스 앱 내 검색, 카테고리 탭 등)
- 캠페인별 성과
```

**2. 참여도 보고서**
```
질문: "사용자가 얼마나 활발하게 사용하는가?"
지표:
- DAU/MAU (일간/월간 활성 사용자)
- 평균 세션 시간
- 세션당 화면 뷰
- 이벤트 수 (ai_generation_complete 등)
```

**3. 전환 보고서**
```
질문: "얼마나 많은 사용자가 프리미엄으로 전환하는가?"
퍼널:
1. first_open (100%)
2. ai_generation_start (60%)
3. ai_generation_complete (55%)
4. premium_viewed (10%)
5. purchase (3%)

→ 각 단계 이탈률 분석 및 개선
```

**4. 수익화 보고서**
```
지표:
- 총 수익 (purchase 이벤트 value 합계)
- ARPU (Average Revenue Per User)
- ARPPU (Average Revenue Per Paying User)
- LTV (Lifetime Value)
```

---

#### 맞춤 보고서: AI 생성 분석

**탐색 분석 > 유입경로 탐색**:
```
단계:
1. ai_generation_start [content_type = 'resume']
2. ai_generation_complete [success = true]
3. ad_impression [ad_unit = 'interstitial']
4. premium_viewed
5. purchase

→ 전환율: 1→2 (성공률), 3→4 (광고 후 프리미엄 관심도)
```

---

### 2.5 GA4 + AdMob 연동

#### BigQuery 연동 (고급)

**목적**: 광고 수익과 사용자 행동 데이터 통합 분석

**설정**:
```
1. GA4 → 관리 → BigQuery 링크
2. "매일 내보내기" 활성화
3. 데이터 스트림 선택
4. GCP 프로젝트 선택
```

**분석 쿼리 예시**:
```sql
-- 광고 수익이 높은 사용자 특성 분석
SELECT
  user_id,
  COUNT(DISTINCT event_timestamp) AS total_sessions,
  SUM(IF(event_name = 'ad_impression', 1, 0)) AS ad_impressions,
  SUM(IF(event_name = 'ai_generation_complete', 1, 0)) AS generations,
  (SELECT value.int_value FROM UNNEST(user_properties) WHERE key = 'premium_status') AS premium
FROM
  `project.analytics_XXXXXX.events_*`
WHERE
  _TABLE_SUFFIX BETWEEN '20250101' AND '20250131'
GROUP BY user_id
HAVING ad_impressions > 10
ORDER BY ad_impressions DESC
```

---

## 💳 Part 3: 인앱 결제 통합 전략

### 3.1 결제 방식별 통합 가이드

#### A. 토스페이 결제 (우선 권장)

**장점**:
- 토스 앱 네이티브 통합
- 수수료 낮음 (~3%)
- 간편한 사용자 경험

**연동 플로우**:
```
[클라이언트]                [백엔드 서버]              [토스페이먼츠 API]
     |                          |                          |
     | 1. 결제 요청              |                          |
     |------------------------->|                          |
     |                          | 2. 결제 생성 API 호출     |
     |                          |------------------------->|
     |                          |<-------------------------|
     |                          | 3. paymentKey 반환        |
     | 4. 결제창 URL 전달        |                          |
     |<-------------------------|                          |
     | 5. 사용자 결제 진행        |                          |
     |-------------------------------------------------->|
     |                          | 6. Webhook 콜백           |
     |                          |<-------------------------|
     |                          | 7. 결제 승인 API          |
     |                          |------------------------->|
     | 8. 결제 완료 응답         |                          |
     |<-------------------------|                          |
     | 9. 프리미엄 활성화         |                          |
```

**백엔드 구현** (Node.js + Express):

```javascript
// server.js
const express = require('express');
const axios = require('axios');
const app = express();

const TOSS_SECRET_KEY = 'test_sk_XXXXXXXXXXXXXXXXXXXXXXXXXX';
const TOSS_API_URL = 'https://api.tosspayments.com/v1/payments';

// 1. 결제 생성
app.post('/api/payment/create', async (req, res) => {
  const { amount, orderName, userId } = req.body;

  const orderId = `ORDER_${Date.now()}_${userId}`;

  // DB에 주문 정보 저장
  await saveOrder({
    orderId,
    userId,
    amount,
    orderName,
    status: 'PENDING'
  });

  res.json({
    orderId,
    amount,
    orderName,
    successUrl: `https://yourapp.com/payment/success`,
    failUrl: `https://yourapp.com/payment/fail`
  });
});

// 2. 결제 승인
app.post('/api/payment/confirm', async (req, res) => {
  const { paymentKey, orderId, amount } = req.body;

  try {
    const response = await axios.post(
      `${TOSS_API_URL}/confirm`,
      { paymentKey, orderId, amount },
      {
        headers: {
          Authorization: `Basic ${Buffer.from(TOSS_SECRET_KEY + ':').toString('base64')}`,
          'Content-Type': 'application/json'
        }
      }
    );

    // DB 업데이트
    await updateOrder(orderId, { status: 'COMPLETED' });
    await activatePremium(userId);

    res.json({ success: true, data: response.data });
  } catch (error) {
    res.status(400).json({ success: false, error: error.message });
  }
});

// 3. Webhook 처리
app.post('/api/payment/webhook', async (req, res) => {
  const { eventType, data } = req.body;

  if (eventType === 'PAYMENT_STATUS_CHANGED') {
    if (data.status === 'DONE') {
      await activatePremium(data.orderId);
    }
  }

  res.sendStatus(200);
});
```

**클라이언트 구현** (React):

```javascript
import { loadTossPayments } from '@tosspayments/payment-sdk';

async function handlePremiumPurchase() {
  // 1. 서버에서 주문 정보 생성
  const orderResponse = await fetch('/api/payment/create', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      amount: 4900,
      orderName: '프리미엄 월간 구독',
      userId: currentUser.id
    })
  });

  const orderData = await orderResponse.json();

  // 2. 토스페이먼츠 결제창 로드
  const clientKey = 'test_ck_XXXXXXXXXXXXXXXXXXXXXXXXXXXX';
  const tossPayments = await loadTossPayments(clientKey);

  // 3. 결제 요청
  await tossPayments.requestPayment('카드', {
    amount: orderData.amount,
    orderId: orderData.orderId,
    orderName: orderData.orderName,
    successUrl: orderData.successUrl,
    failUrl: orderData.failUrl,
    customerName: currentUser.name,
    customerEmail: currentUser.email
  });
}
```

---

#### B. Google Play 결제

**적용 조건**:
- Android 네이티브 앱 배포 시
- 디지털 콘텐츠 판매

**Play Console 설정**:
```
1. Play Console → 앱 → 인앱 상품
2. 상품 생성
   - 관리형 상품 (일회성): "credit_pack_10" (10회 크레딧)
   - 구독: "premium_monthly" (월간 프리미엄)
3. 가격 설정
   - ₩4,900 (월간)
   - ₩49,000 (연간)
```

**React Native 연동**:

```bash
npm install react-native-iap
```

```javascript
import * as RNIap from 'react-native-iap';

const productIds = ['premium_monthly', 'premium_yearly'];

// 초기화
useEffect(() => {
  RNIap.initConnection();
  return () => RNIap.endConnection();
}, []);

// 상품 정보 조회
async function getProducts() {
  const products = await RNIap.getProducts({ skus: productIds });
  console.log(products);
  // [{ productId: 'premium_monthly', price: '₩4,900', ... }]
}

// 구매 요청
async function purchasePremium() {
  try {
    await RNIap.requestPurchase({ sku: 'premium_monthly' });
  } catch (error) {
    console.error('Purchase failed', error);
  }
}

// 구매 완료 리스너
useEffect(() => {
  const purchaseUpdateSubscription = RNIap.purchaseUpdatedListener((purchase) => {
    const receipt = purchase.transactionReceipt;

    // 서버에 영수증 검증 요청
    verifyPurchaseOnServer(receipt).then(() => {
      // 검증 완료 후 완료 처리
      RNIap.finishTransaction({ purchase });
      activatePremium();
    });
  });

  return () => purchaseUpdateSubscription.remove();
}, []);
```

**서버 영수증 검증** (Node.js):

```javascript
const { google } = require('googleapis');

async function verifyGooglePurchase(packageName, productId, purchaseToken) {
  const auth = new google.auth.GoogleAuth({
    keyFile: './google-play-service-account.json',
    scopes: ['https://www.googleapis.com/auth/androidpublisher']
  });

  const androidpublisher = google.androidpublisher({ version: 'v3', auth });

  const result = await androidpublisher.purchases.products.get({
    packageName,
    productId,
    token: purchaseToken
  });

  // 결과 확인
  if (result.data.purchaseState === 0) { // 0 = 구매됨
    return { valid: true, data: result.data };
  }

  return { valid: false };
}
```

---

#### C. Apple 인앱결제 (IAP)

**App Store Connect 설정**:
```
1. App Store Connect → 앱 → 인앱 구입
2. 구독 그룹 생성: "Premium Subscription"
3. 구독 상품 생성
   - 참조 이름: "프리미엄 월간"
   - 제품 ID: "premium_monthly"
   - 가격: ₩4,900
4. 앱 심사 정보 입력
```

**React Native 연동** (동일한 react-native-iap 사용):

```javascript
const productIds = Platform.select({
  ios: ['premium_monthly', 'premium_yearly'],
  android: ['premium_monthly', 'premium_yearly']
});

// iOS 구매 요청
async function purchasePremiumIOS() {
  try {
    await RNIap.requestSubscription({ sku: 'premium_monthly' });
  } catch (error) {
    console.error(error);
  }
}

// 영수증 검증 (iOS)
async function verifyApplePurchase(receipt) {
  const response = await fetch('https://buy.itunes.apple.com/verifyReceipt', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      'receipt-data': receipt,
      'password': 'YOUR_SHARED_SECRET'
    })
  });

  const data = await response.json();
  return data.status === 0; // 0 = 유효
}
```

---

### 3.2 정기결제 (구독) 관리

#### 구독 상태 관리 DB 스키마

```sql
CREATE TABLE subscriptions (
  id SERIAL PRIMARY KEY,
  user_id VARCHAR(100) NOT NULL,
  platform VARCHAR(20) NOT NULL, -- 'toss', 'google', 'apple'
  subscription_id VARCHAR(200) UNIQUE,
  product_id VARCHAR(100),
  status VARCHAR(20), -- 'active', 'canceled', 'expired', 'paused'
  start_date TIMESTAMP,
  end_date TIMESTAMP,
  auto_renew BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW()
);
```

#### 구독 갱신 처리

**토스페이먼츠 자동결제**:
```javascript
// 정기결제용 빌링키 발급
async function issueBillingKey(customerKey) {
  const response = await axios.post(
    'https://api.tosspayments.com/v1/billing/authorizations/issue',
    {
      customerKey,
      authKey: 'AUTH_KEY_FROM_CLIENT'
    },
    {
      headers: {
        Authorization: `Basic ${Buffer.from(TOSS_SECRET_KEY + ':').toString('base64')}`
      }
    }
  );

  return response.data.billingKey;
}

// 매월 1일 자동 결제 (Cron Job)
async function chargeMonthlySubscription(userId) {
  const subscription = await getSubscription(userId);

  if (subscription.auto_renew && subscription.end_date < new Date()) {
    const response = await axios.post(
      `https://api.tosspayments.com/v1/billing/${subscription.billing_key}`,
      {
        customerKey: userId,
        amount: 4900,
        orderId: `SUB_${Date.now()}`,
        orderName: '프리미엄 월간 구독 갱신'
      }
    );

    // 구독 기간 연장
    await extendSubscription(userId, 30);
  }
}
```

---

### 3.3 환불 처리

#### 환불 정책 예시
```
1. 7일 이내 100% 환불 (사용 여부 무관)
2. 14일 이내 50% 환불 (사용 5회 미만)
3. 14일 초과 환불 불가
```

#### 토스페이먼츠 환불 API

```javascript
async function refundPayment(paymentKey, cancelReason) {
  const response = await axios.post(
    `https://api.tosspayments.com/v1/payments/${paymentKey}/cancel`,
    {
      cancelReason
    },
    {
      headers: {
        Authorization: `Basic ${Buffer.from(TOSS_SECRET_KEY + ':').toString('base64')}`
      }
    }
  );

  // 프리미엄 상태 해제
  await deactivatePremium(userId);

  return response.data;
}
```

---

### 3.4 가격 전략 및 실험

#### A. 가격 최적화 실험

**가설**: "월 4,900원이 최적 가격인가?"

**A/B 테스트**:
| 그룹 | 가격 | 예상 전환율 | 예상 수익 (MAU 1만 기준) |
|------|------|-----------|----------------------|
| A | ₩3,900 | 5% | 195만원 |
| B | ₩4,900 | 3% | 147만원 |
| C | ₩5,900 | 2% | 118만원 |

**실행 방법** (Firebase Remote Config):
```javascript
const priceVariant = remoteConfig().getValue('premium_price').asNumber();
// A: 3900, B: 4900, C: 5900
```

---

#### B. 할인 전략

**시즌 프로모션**:
```javascript
// 신규 가입 첫 달 50% 할인
async function getFirstMonthDiscount(userId) {
  const isNewUser = await checkNewUser(userId);

  if (isNewUser) {
    return {
      originalPrice: 4900,
      discountedPrice: 2450,
      couponCode: 'WELCOME50'
    };
  }

  return null;
}
```

**연간 구독 할인**:
```
월간: ₩4,900 × 12 = ₩58,800
연간: ₩49,000 (17% 할인, 월 ₩4,083)
```

---

## 📊 Part 4: 통합 대시보드 및 성과 측정

### 4.1 핵심 지표 (KPI)

| 카테고리 | 지표 | 목표 | 측정 도구 |
|---------|------|------|----------|
| **사용자 획득** | MAU | 10,000 | GA4 |
| **참여도** | DAU/MAU 비율 | 30% | GA4 |
| **수익화** | ARPU | ₩800 | GA4 + 자체 |
| **광고** | 광고 eCPM | ₩3,000 | AdMob |
| **구독** | 프리미엄 전환율 | 3% | GA4 |
| **리텐션** | D7 재방문율 | 40% | GA4 |

---

### 4.2 주간 리포트 자동화

**Google Apps Script로 주간 이메일 리포트**:

```javascript
// 매주 월요일 오전 9시 실행
function sendWeeklyReport() {
  const ga4Data = fetchGA4Data(); // GA4 API 호출
  const admobData = fetchAdMobData(); // AdMob API 호출

  const report = `
    📊 주간 성과 리포트 (${new Date().toISOString().split('T')[0]})

    👥 사용자
    - MAU: ${ga4Data.mau.toLocaleString()}
    - 신규 사용자: ${ga4Data.newUsers.toLocaleString()}

    💰 수익
    - 광고 수익: ₩${admobData.revenue.toLocaleString()}
    - 구독 수익: ₩${ga4Data.purchaseRevenue.toLocaleString()}
    - 총 수익: ₩${(admobData.revenue + ga4Data.purchaseRevenue).toLocaleString()}

    📈 핵심 지표
    - AI 생성 완료: ${ga4Data.aiGenerations.toLocaleString()}회
    - 프리미엄 전환율: ${(ga4Data.conversionRate * 100).toFixed(2)}%
    - D7 리텐션: ${(ga4Data.d7Retention * 100).toFixed(2)}%
  `;

  MailApp.sendEmail({
    to: 'yourteam@company.com',
    subject: '[토스 AI 앱] 주간 성과 리포트',
    body: report
  });
}
```

---

## 🎯 실행 계획 요약

### Month 1: 기반 구축
- [ ] AdMob 계정 생성 및 앱 등록
- [ ] Firebase + GA4 설정
- [ ] 토스페이먼츠 계정 생성
- [ ] SDK 연동 (광고 + 분석)

### Month 2: 최적화
- [ ] 광고 배치 A/B 테스트
- [ ] GA4 맞춤 보고서 설정
- [ ] 결제 플로우 테스트

### Month 3: 확장
- [ ] Google/Apple IAP 추가
- [ ] BigQuery 연동 (고급 분석)
- [ ] 자동화 대시보드 구축

---

**수익 목표 (6개월 후)**:
- MAU 20,000명 기준
- 광고 수익: 월 600만원
- 구독 수익: 월 300만원
- **총 수익: 월 900만원**

---

**다음 단계**: 첫 번째 앱(AI 이력서 작성기)에 AdMob + GA4 연동부터 시작하세요!
