# AI 앱 단계별 고도화 아키텍처 전략 (2025)

> **작성일**: 2025-10-27
> **목표**: 무료로 시작하여 단계별로 고도화하는 AI 앱 개발 전략

---

## 📋 Executive Summary

본 문서는 AI 앱을 **최소 비용으로 시작**하여 **사용자 피드백을 받으며 단계별로 고도화**하는 전략을 제시합니다.

### 핵심 원칙

1. **Phase 1 (MVP)**: 100% 무료로 빠르게 검증
2. **Phase 2 (Growth)**: 무료 + 프리미엄 하이브리드
3. **Phase 3 (Scale)**: 크레딧/구독/고급 AI 모델

### 주요 발견사항 (2025년 트렌드)

- **LiteLLM 서버 불필요**: 공개 서비스 환경에서는 OpenRouter 직접 연동이 더 효율적
- **클라이언트 사이드 AI**: WebAssembly + ONNX로 서버 비용 0
- **하이브리드 수익화**: 광고 75% + 인앱 구매 25%
- **AI 기반 개인화**: 사용자별 가격/기능 동적 조정

---

## 🚫 LiteLLM 서버가 불필요한 이유

### 기존 리서치 결론 재검토

`plans/free/FREE_ANALYSIS_1.md`에서 OpenRouter vs LiteLLM을 분석했으나, **토스 앱인토스 AI 앱 개발**에서는 **LiteLLM 자체 호스팅이 불필요**합니다.

### 불필요한 이유

| 조건 | LiteLLM 필요 여부 | 토스 앱인토스 환경 |
|------|------------------|-------------------|
| **격리된 내부망** | ✅ 필요 (데이터 프라이버시) | ❌ 공개 서비스 |
| **월 1,000만 토큰 이상** | ✅ 필요 (비용 절감) | ❌ 초기 MAU < 10K |
| **규제 산업 (의료/금융)** | ✅ 필요 (컴플라이언스) | ❌ 일반 앱 |
| **자체 인프라 관리 역량** | ✅ 필요 | ❌ 서버리스 우선 |
| **완전한 제어 및 커스텀** | ✅ 필요 | ❌ 빠른 출시 우선 |

### 권장 아키텍처

```
초기 (MAU < 10K):
  무료 LLM API 직접 연동 (Gemini, DeepSeek, Groq)
  → 비용: ₩0

성장 (MAU 10K-50K):
  OpenRouter (5% 수수료만 지불)
  → 비용: ₩5,000-50,000/월

대규모 (MAU 100K+):
  이때 LiteLLM 검토 가능 (하지만 여전히 OpenRouter가 간편)
  → 비용: ₩50,000-500,000/월
```

**결론**: 토스 앱인토스 AI 앱은 OpenRouter 또는 무료 LLM API 직접 연동으로 충분합니다.

---

## 🌐 2025년 최신 무료/저비용 AI 아키텍처 트렌드

### 1. 서버리스 AI 인프라

#### Vercel Fluid Compute (2025 신기술)

- **특징**: 유휴 컴퓨팅 시간 재사용으로 LLM 요청 중 함수를 활성 상태로 유지
- **장점**: Cold Start 제거, 동적 리소스 확장
- **무료 플랜**: Edge Functions 100만 실행/월
- **적합**: Next.js 기반 AI 웹앱

#### Cloudflare Workers AI (2025 최강)

- **특징**: 50개 이상 오픈소스 모델, 서버리스 GPU
- **무료 플랜**:
  - Workers: 10만 요청/일 (300만/월)
  - D1 Database: 500만 행 읽기/일
  - R2 Storage: 10GB + 무제한 다운로드 대역폭
- **적합**: 글로벌 엣지 AI 추론

#### Modal (새로운 선택지)

- **특징**: Python SDK로 서버리스 GPU 배포
- **무료 플랜**: $30/월 무료 크레딧
- **적합**: 복잡한 AI 모델 (이미지 생성, 음성 인식)

---

### 2. 클라이언트 사이드 AI 처리 (2025년 성숙)

#### WebAssembly + ONNX Runtime Web

**핵심 변화**:
- 2025년 = **첫 해 모든 주요 브라우저에서 GPU 연산 가능** (WebGPU)
- Firefox Windows WebGPU 출시, Safari 준비 중
- **성능**: JS 대비 2x-30x 빠름 (SIMD + 멀티스레딩)

**기술 스택**:
```typescript
// 브라우저에서 AI 추론 (서버 비용 0)

import * as ort from 'onnxruntime-web';

// ONNX 모델 로드 (클라이언트)
const session = await ort.InferenceSession.create('model.onnx', {
  executionProviders: ['webgpu', 'wasm'] // GPU 우선, CPU 폴백
});

// 추론 실행 (사용자 디바이스에서)
const results = await session.run(feeds);

// 비용: ₩0 (서버 호출 없음)
```

#### TensorFlow.js + WebGPU

**장점**:
- 사전 학습된 모델 풍부 (MobileNet, PoseNet 등)
- 2025년 WebGPU 가속으로 실시간 비전 AI 가능
- 오프라인 동작

**적용 사례**:
```typescript
// React Native에서 클라이언트 AI
import * as tf from '@tensorflow/tfjs';
import '@tensorflow/tfjs-react-native';

// 이미지 분류 (로컬)
const model = await tf.loadLayersModel('model.json');
const prediction = model.predict(imageTensor);

// 비용: ₩0
```

#### 주요 프레임워크 비교 (2025)

| 프레임워크 | GPU 가속 | 모델 지원 | 성능 | 난이도 | 추천 사용 사례 |
|-----------|---------|----------|------|--------|---------------|
| **ONNX Runtime Web** | WebGPU | 범용 (PyTorch/TF 변환) | 최고 | 중간 | 복잡한 모델, 커스텀 AI |
| **TensorFlow.js** | WebGPU | TF 생태계 | 높음 | 낮음 | 비전, 포즈 인식 |
| **Transformers.js** | WebGPU | Hugging Face 모델 | 중간 | 낮음 | NLP, 챗봇 |
| **WebLLM** | WebGPU | LLM (Llama, Mistral) | 매우 높음 | 높음 | 브라우저 LLM 챗봇 |

---

### 3. 무료 LLM API 생태계 (2025 업데이트)

#### 완전 무료 옵션

| 제공자 | 모델 | 무료 한도 | 속도 | 제한 사항 |
|--------|------|----------|------|----------|
| **Google AI Studio** | Gemini 2.5 Flash | 무제한 (60 RPM) | 빠름 | 비상업용 |
| **Cerebras** | Qwen3 Coder 480B | 일 100만 토큰 | 2,000 tok/s | 비상업용 |
| **Groq** | Llama 3.3 70B | 일 100만 토큰 | 초고속 | API 키 필요 |
| **DeepSeek** | DeepSeek V3 | 무료 데모 | 빠름 | 제한적 |
| **Hugging Face** | 300개 모델 | 무제한 (로컬) | 중간 | GPU 권장 |

#### 초저가 옵션 (유료 전환 시)

| 제공자 | 모델 | 가격 (1M 토큰) | GPT-4o 대비 |
|--------|------|----------------|------------|
| **DeepSeek API** | DeepSeek V3 | $0.27 (입력) / $1.1 (출력) | 27배 저렴 |
| **OpenRouter** | DeepSeek V3 | $0.30 + 5% 수수료 | 25배 저렴 |
| **Together AI** | Llama 3.3 70B | $0.60 | 12배 저렴 |
| **OpenAI** | GPT-4o Mini | $0.15 / $0.60 | 기준 |
| **OpenAI** | GPT-4o | $5.00 / $15.00 | 1배 (가장 비쌈) |

---

## 🎨 무료/프리미엄 하이브리드 아키텍처

### 2025년 하이브리드 수익화 모델

**핵심 통계**:
- 하이브리드 모델 = 앱 수익의 **75% 광고 + 25% 인앱 구매**
- AI 기반 개인화로 전환율 **3-5배 향상**
- 프리미엄 기능 30%, 무료 기능 70%이 최적 비율

### 3단계 사용자 티어 전략

#### Tier 1: 무료 사용자 (70%)

**제공 기능**:
- ✅ 기본 AI 기능 (Gemini 2.5 Flash 무료 API)
- ✅ 월 30회 생성 제한
- ✅ 배너 광고 (AdMob)
- ✅ 전면 광고 (액션 후)
- ✅ 로컬 저장 (Firebase Firestore 무료 티어)

**수익화**:
- 광고 수익: ₩300-500/MAU
- 비용: ₩0 (무료 API + 서버리스 무료 티어)

#### Tier 2: 프리미엄 사용자 (27%)

**제공 기능**:
- ✅ 고급 AI 기능 (DeepSeek API 또는 OpenRouter)
- ✅ 월 300회 생성 (10배)
- ✅ 광고 제거
- ✅ 우선 지원
- ✅ 클라우드 동기화

**가격**: ₩4,900/월 또는 ₩49,000/년 (17% 할인)

**수익화**:
- 구독 수익: ₩4,900/MAU
- AI API 비용: ₩50-200/MAU (DeepSeek)
- 순수익: ₩4,700/MAU

#### Tier 3: 프로 사용자 (3%)

**제공 기능**:
- ✅ 최고급 AI 모델 (GPT-4o, Claude 3.7 Sonnet via OpenRouter)
- ✅ 무제한 생성
- ✅ API 액세스
- ✅ 우선 처리 (속도 2배)
- ✅ 전용 지원

**가격**: ₩19,900/월 또는 ₩199,000/년 (17% 할인)

**수익화**:
- 구독 수익: ₩19,900/MAU
- AI API 비용: ₩1,000-3,000/MAU (GPT-4o)
- 순수익: ₩17,000/MAU

---

### 수익 시뮬레이션 (MAU 10,000)

| 티어 | 비율 | 사용자 수 | 월 수익 | 월 비용 | 순수익 |
|------|------|----------|---------|---------|--------|
| **무료** | 70% | 7,000 | ₩3,150,000 (광고) | ₩0 | ₩3,150,000 |
| **프리미엄** | 27% | 2,700 | ₩13,230,000 | ₩540,000 | ₩12,690,000 |
| **프로** | 3% | 300 | ₩5,970,000 | ₩900,000 | ₩5,070,000 |
| **합계** | 100% | 10,000 | **₩22,350,000** | **₩1,440,000** | **₩20,910,000** |

**전환율**: 무료 → 프리미엄 3%, 프리미엄 → 프로 10%

---

## 🚀 단계별 고도화 전략

### Phase 1: MVP (빠른 검증) - 4주

**목표**: ₩0 비용으로 아이디어 검증

#### 아키텍처

```
[React Native 앱]
  ↓
[Firebase Auth] (무료 - 로그인)
  ↓
[Vercel Edge Function] (무료 - 100만 실행/월)
  ↓
[Google Gemini 2.5 Flash] (무료 - 60 RPM)
  ↓
[Firebase Firestore] (무료 - 150만 읽기/월)
  ↓
[AdMob 배너 광고] (수익)
```

#### 기능

- ✅ 소셜 로그인 (구글, 애플)
- ✅ 기본 AI 생성 (무료 모델만)
- ✅ 로컬 저장 (Firestore)
- ✅ 배너 광고
- ❌ 프리미엄 기능 없음
- ❌ 크레딧 시스템 없음

#### 화면 구성

```
1. 온보딩 (1-2 화면)
2. 로그인/회원가입
3. 메인 (AI 입력)
4. 결과 화면
5. 히스토리 (로컬)
```

#### 개발 기간: 4주

- 주 1: 프로젝트 설정, Firebase 연동
- 주 2: AI API 통합, 기본 UI
- 주 3: AdMob 연동, 테스트
- 주 4: 토스 앱인토스 배포

#### 예상 비용

```
개발: ₩0 (무료 도구만)
운영: ₩0/월 (무료 티어)
배포: ₩0 (EAS Build 무료 + 토스 CDN)
```

---

### Phase 2: Growth (수익화) - 8주

**목표**: 무료 + 프리미엄 하이브리드

#### 추가 아키텍처

```
[기존 무료 아키텍처]
  +
[OpenRouter] (프리미엄 사용자)
  ↓
[DeepSeek V3 / Llama 3.3] (저가 고성능)
  ↓
[Supabase Pro] ($25/월 - 결제/구독 관리)
  ↓
[Stripe / 토스페이] (결제)
```

#### 추가 기능

- ✅ 프리미엄 구독 (₩4,900/월)
- ✅ 고급 AI 모델 (DeepSeek)
- ✅ 광고 제거 옵션
- ✅ 클라우드 동기화
- ✅ 전면/보상형 광고
- ✅ 크레딧 시스템 (간소화)

#### 화면 추가

```
6. 구독 페이지 (프리미엄 안내)
7. 설정 (계정 관리)
8. 결제 (Stripe/토스페이)
```

#### 개발 기간: 8주

- 주 1-2: Supabase 마이그레이션, 인증 강화
- 주 3-4: 구독 시스템 (Stripe + 토스페이)
- 주 5-6: OpenRouter 통합, 티어별 AI 분기
- 주 7: 광고 최적화 (AdMob + AppLovin)
- 주 8: A/B 테스트, 분석

#### 예상 비용 (MAU 5,000)

```
Supabase Pro: $25 (₩32,500)
OpenRouter API: ₩10,000 (프리미엄 사용자)
Stripe: 3.5% (₩150,000 수익 시 ₩5,250)
────────────────────────
총 비용: ₩47,750/월
예상 수익: ₩3,500,000/월 (광고 + 구독)
순수익: ₩3,452,250/월
```

---

### Phase 3: Scale (엔터프라이즈) - 12주

**목표**: 크레딧/API/고급 기능

#### 최종 아키텍처

```
[React Native 앱]
  ↓
[Cloudflare Workers] (엣지 AI 캐싱)
  ↓
┌──────────────┬──────────────┬──────────────┐
│ 무료 사용자    │ 프리미엄      │ 프로         │
│ Gemini Free  │ DeepSeek     │ GPT-4o       │
└──────────────┴──────────────┴──────────────┘
  ↓
[OpenRouter] (멀티 모델 라우팅)
  ↓
[Supabase Enterprise] (엔터프라이즈 DB)
  ↓
[Cloudflare D1] (크레딧 로그, 사용량 추적)
  ↓
[Cloudflare R2] (파일 저장 - 무제한 대역폭)
```

#### 추가 기능

- ✅ 크레딧 시스템 (1회 = 1 크레딧)
- ✅ 프로 플랜 (₩19,900/월)
- ✅ API 액세스 (개발자용)
- ✅ 팀 플랜 (₩49,900/월)
- ✅ WebSocket 실시간 스트리밍
- ✅ 우선 처리 큐
- ✅ 고급 분석 (Mixpanel, Amplitude)

#### 화면 추가

```
9. 크레딧 관리 (구매, 사용 내역)
10. API 키 관리
11. 팀 관리 (초대, 권한)
12. 대시보드 (분석)
```

#### 개발 기간: 12주

- 주 1-3: 크레딧 시스템 구축
- 주 4-5: API 엔드포인트 개발
- 주 6-7: 팀 기능
- 주 8-9: 우선 처리 큐
- 주 10-11: 고급 분석
- 주 12: 엔터프라이즈 보안 강화

#### 예상 비용 (MAU 30,000)

```
Cloudflare Workers Pro: $5 (₩6,500)
Supabase Enterprise: $599 (₩778,700)
OpenRouter API: ₩300,000
Cloudflare R2: ₩5,000
Mixpanel: $89 (₩115,700)
────────────────────────
총 비용: ₩1,205,900/월
예상 수익: ₩45,000,000/월
순수익: ₩43,794,100/월
```

---

## 🖼️ 화면 설계 로드맵

### Phase 1: MVP 화면 (5개)

```
1. 온보딩
   - AI 기능 소개 (3 슬라이드)
   - 시작하기 버튼

2. 로그인/회원가입
   - 구글 로그인
   - 애플 로그인
   - 이메일 로그인 (선택)

3. 메인 화면
   - AI 입력 필드
   - 생성 버튼
   - 하단 배너 광고 (AdMob)

4. 결과 화면
   - AI 생성 결과
   - 복사 버튼
   - 공유 버튼
   - 다시 생성 버튼
   - 전면 광고 (3회당 1회)

5. 히스토리
   - 최근 10개 항목
   - 삭제 버튼
```

---

### Phase 2: Growth 화면 추가 (+3개)

```
6. 구독 페이지
   - 무료 vs 프리미엄 비교표
   - 프리미엄 혜택 (광고 제거, 10배 생성)
   - 가격 (₩4,900/월 또는 ₩49,000/년)
   - 구매 버튼 (Stripe / 토스페이)

7. 설정
   - 계정 정보
   - 구독 상태
   - 테마 (다크 모드)
   - 알림 설정
   - 로그아웃

8. 결제
   - 카드 입력 (Stripe)
   - 토스페이 (토스 앱인토스)
   - 결제 완료 화면
```

---

### Phase 3: Scale 화면 추가 (+4개)

```
9. 크레딧 관리
   - 보유 크레딧 표시
   - 사용 내역 (일별)
   - 크레딧 구매 (₩10,000 = 100 크레딧)
   - 자동 충전 설정

10. API 키 관리
    - API 키 생성
    - 사용량 모니터링
    - 요청 로그
    - 문서 링크

11. 팀 관리
    - 팀원 초대
    - 권한 설정 (관리자/멤버)
    - 팀 사용량

12. 대시보드
    - 총 생성 횟수
    - 비용 분석
    - 모델별 사용 통계
    - 성능 그래프
```

---

## 💻 아키텍처별 구현 가이드

### 1. MVP 아키텍처 코드 예시

#### Vercel Edge Function (AI 호출)

```typescript
// app/api/generate/route.ts

export const runtime = 'edge';

import { GoogleGenerativeAI } from '@google/generative-ai';

export async function POST(req: Request) {
  const { prompt, userId } = await req.json();

  // 무료 사용자: Gemini 2.5 Flash
  const genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY!);
  const model = genAI.getGenerativeModel({ model: 'gemini-2.5-flash' });

  const result = await model.generateContent(prompt);
  const response = result.response.text();

  // Firestore에 저장 (클라이언트에서 직접)
  return new Response(JSON.stringify({ response }), {
    headers: { 'Content-Type': 'application/json' }
  });
}

// 비용: ₩0
```

#### React Native 앱

```typescript
// App.tsx

import { GoogleSignin } from '@react-native-google-signin/google-signin';
import admob, { BannerAd, BannerAdSize } from '@react-native-firebase/admob';

export default function App() {
  const [result, setResult] = useState('');

  const handleGenerate = async (prompt: string) => {
    const response = await fetch('https://your-app.vercel.app/api/generate', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ prompt, userId })
    });
    const data = await response.json();
    setResult(data.response);
  };

  return (
    <View>
      <TextInput onChangeText={setPrompt} placeholder="프롬프트 입력" />
      <Button onPress={() => handleGenerate(prompt)} title="생성" />
      <Text>{result}</Text>

      {/* 배너 광고 */}
      <BannerAd
        unitId="ca-app-pub-xxxxx/xxxxx"
        size={BannerAdSize.SMART_BANNER}
      />
    </View>
  );
}
```

---

### 2. Growth 아키텍처 코드 예시

#### OpenRouter 통합 (프리미엄)

```typescript
// app/api/generate-premium/route.ts

export const runtime = 'edge';

export async function POST(req: Request) {
  const { prompt, userId } = await req.json();

  // Supabase에서 사용자 티어 확인
  const { data: user } = await supabase
    .from('users')
    .select('tier')
    .eq('id', userId)
    .single();

  let response;

  if (user.tier === 'free') {
    // 무료: Gemini
    response = await callGemini(prompt);
  } else if (user.tier === 'premium') {
    // 프리미엄: DeepSeek via OpenRouter
    response = await fetch('https://openrouter.ai/api/v1/chat/completions', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${process.env.OPENROUTER_API_KEY}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        model: 'deepseek/deepseek-chat',
        messages: [{ role: 'user', content: prompt }]
      })
    });
  } else if (user.tier === 'pro') {
    // 프로: GPT-4o via OpenRouter
    response = await fetch('https://openrouter.ai/api/v1/chat/completions', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${process.env.OPENROUTER_API_KEY}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        model: 'openai/gpt-4o',
        messages: [{ role: 'user', content: prompt }]
      })
    });
  }

  return new Response(JSON.stringify(response), {
    headers: { 'Content-Type': 'application/json' }
  });
}
```

#### Stripe 구독

```typescript
// app/api/subscribe/route.ts

import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function POST(req: Request) {
  const { userId, plan } = await req.json();

  // 구독 생성
  const session = await stripe.checkout.sessions.create({
    mode: 'subscription',
    line_items: [
      {
        price: plan === 'premium' ? 'price_premium' : 'price_pro',
        quantity: 1
      }
    ],
    success_url: 'myapp://subscribe/success',
    cancel_url: 'myapp://subscribe/cancel'
  });

  return new Response(JSON.stringify({ url: session.url }), {
    headers: { 'Content-Type': 'application/json' }
  });
}
```

---

### 3. Scale 아키텍처 코드 예시

#### Cloudflare Workers (엣지 캐싱 + 라우팅)

```typescript
// worker.ts

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const { prompt, userId, tier } = await request.json();

    // 크레딧 확인 (Cloudflare D1)
    const credits = await env.DB.prepare(
      'SELECT credits FROM users WHERE id = ?'
    ).bind(userId).first();

    if (credits.credits < 1) {
      return new Response('크레딧 부족', { status: 402 });
    }

    // 캐시 확인 (Cloudflare KV)
    const cacheKey = `${prompt}:${tier}`;
    const cached = await env.KV.get(cacheKey);
    if (cached) return new Response(cached);

    // AI 호출 (티어별 라우팅)
    let response;
    if (tier === 'free') {
      response = await callGemini(prompt);
    } else if (tier === 'premium') {
      response = await callOpenRouter(prompt, 'deepseek/deepseek-chat');
    } else {
      response = await callOpenRouter(prompt, 'openai/gpt-4o');
    }

    // 캐시 저장 (24시간)
    await env.KV.put(cacheKey, response, { expirationTtl: 86400 });

    // 크레딧 차감
    await env.DB.prepare(
      'UPDATE users SET credits = credits - 1 WHERE id = ?'
    ).bind(userId).run();

    return new Response(response);
  }
};
```

---

## 📊 기존 문서 참조 체계

### 이 문서가 보완하는 기존 문서

| 기존 문서 | 보완 내용 |
|----------|----------|
| `plans/ZERO_COST_ARCHITECTURE.md` | **단계별 고도화** 전략 추가 (MVP → Growth → Scale) |
| `plans/free/FREE_ANALYSIS_1.md` | **LiteLLM 불필요** 근거 및 OpenRouter 직접 연동 권장 |
| `plans/free/QWEN_RESEARCH.md` | 2025년 **클라이언트 사이드 AI** 트렌드 (WebAssembly + ONNX) |
| `plans/MONETIZATION_STRATEGY.md` | **하이브리드 수익화** (광고 75% + 구독 25%) 및 **3단계 티어** |
| `plans/APP_DEVELOPMENT_STRATEGY.md` | **화면 설계 로드맵** 및 **단계별 개발 기간** |

### 참조 순서

```
1. memories/TOSS_APPS_IN_TOSS_REFERENCE.md (토스 플랫폼 이해)
   ↓
2. plans/AI_APP_PROGRESSIVE_ARCHITECTURE_STRATEGY.md (이 문서 - 전략)
   ↓
3. plans/ZERO_COST_ARCHITECTURE.md (비용 최소화 기술 상세)
   ↓
4. plans/free/FREE_ANALYSIS_1.md (OpenRouter vs LiteLLM)
   ↓
5. plans/free/QWEN_RESEARCH.md (무료 LLM)
   ↓
6. development/TECH_STACK.md (기술 스택 선택)
   ↓
7. development/AI_REFERENCE.md (AI API 통합)
   ↓
8. plans/MONETIZATION_STRATEGY.md (수익화 상세)
```

---

## ✅ 실행 체크리스트

### Phase 1 (MVP) 시작 전

- [ ] 토스 앱인토스 개발자 등록
- [ ] Firebase 프로젝트 생성 (Spark 플랜)
- [ ] Vercel 계정 생성 (Hobby 플랜)
- [ ] Google AI Studio API 키 발급 (Gemini)
- [ ] AdMob 계정 생성 및 광고 단위 ID 발급
- [ ] Expo 계정 생성 (EAS Build)
- [ ] 기본 UI/UX 디자인 (Figma)

### Phase 2 (Growth) 시작 전

- [ ] Supabase 프로젝트 생성 (Pro 플랜)
- [ ] OpenRouter API 키 발급
- [ ] Stripe 계정 생성 및 제품 등록
- [ ] 토스페이 연동 (토스 앱인토스)
- [ ] AppLovin 계정 생성 (광고 중재)
- [ ] GA4 설정
- [ ] A/B 테스트 도구 (Firebase Remote Config)

### Phase 3 (Scale) 시작 전

- [ ] Cloudflare 계정 업그레이드 (Workers Pro)
- [ ] Supabase Enterprise 전환
- [ ] Mixpanel 또는 Amplitude 설정
- [ ] API 문서 작성 (Swagger/OpenAPI)
- [ ] 보안 감사 (OWASP)
- [ ] 법률 검토 (이용약관, 개인정보처리방침)
- [ ] 고객 지원 시스템 (Zendesk, Intercom)

---

## 🎯 핵심 원칙 요약

### 1. 간단하게 시작, 점진적 고도화

- **MVP**: 4주, 5개 화면, ₩0 비용
- **Growth**: 8주, 구독 추가, ₩50,000/월 비용
- **Scale**: 12주, 크레딧/API, ₩1,200,000/월 비용

### 2. LiteLLM 불필요, OpenRouter 직접 연동

- 공개 서비스 환경에서는 OpenRouter가 더 효율적
- 초기 비용 절감 및 빠른 출시

### 3. 클라이언트 사이드 AI 적극 활용

- WebAssembly + ONNX로 서버 비용 0
- 2025년 WebGPU 성숙으로 실시간 AI 가능

### 4. 하이브리드 수익화

- 무료 사용자: 광고 (₩300-500/MAU)
- 프리미엄: 구독 (₩4,900/월)
- 프로: 고급 구독 (₩19,900/월)

### 5. 단계별 화면 설계

- Phase 1: 5개 화면 (핵심만)
- Phase 2: +3개 (구독/결제)
- Phase 3: +4개 (크레딧/API/팀)

---

## 📚 다음 단계

### 즉시 작업

1. **MVP 프로토타입 선택**: `plans/AI_APP_100_IDEAS.md`에서 1개 선택
2. **기술 스택 확정**: React Native + Firebase + Vercel + Gemini
3. **4주 개발 계획**: 주차별 작업 분배
4. **디자인 시스템**: Figma로 5개 화면 디자인

### 중기 작업 (Phase 2)

1. **구독 모델 검증**: A/B 테스트로 최적 가격 찾기
2. **OpenRouter 통합**: DeepSeek V3로 품질 테스트
3. **광고 최적화**: AdMob + AppLovin 중재

### 장기 작업 (Phase 3)

1. **크레딧 시스템 설계**: 사용량 예측 모델
2. **API 문서화**: 개발자 포털 구축
3. **엔터프라이즈 영업**: 대기업 타겟

---

**작성일**: 2025-10-27
**최종 업데이트**: 2025-10-27
**버전**: 1.0
**참조**: `plans/ZERO_COST_ARCHITECTURE.md`, `plans/free/FREE_ANALYSIS_1.md`, `plans/MONETIZATION_STRATEGY.md`
