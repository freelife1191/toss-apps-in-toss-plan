# 토스 앱인토스 제로 비용 아키텍처 전략

> **작성일**: 2025-10-26
> **목표**: 서버 비용 0원으로 AI 앱 운영하기

---

## 🎯 핵심 원칙

### 서버 비용 제로화 전략
1. **서버리스 우선**: 전용 서버 없이 FaaS(Function as a Service) 활용
2. **무료 티어 극대화**: Firebase, Vercel, Cloudflare 무료 한도 활용
3. **클라이언트 사이드 처리**: 가능한 모든 로직을 앱에서 처리
4. **Edge Computing**: CDN 엣지에서 실행되는 경량 함수 사용

### 월 예상 비용 (MAU 10,000 기준)
```
Firebase 무료 플랜:              ₩0
Vercel 무료 플랜:                ₩0
Cloudflare Workers 무료:         ₩0
Supabase 무료 플랜:              ₩0
AI API (무료 티어):              ₩0
────────────────────────────────
총 서버 비용:                    ₩0/월
```

**단, MAU 50,000 초과 시**:
```
Firebase Spark → Blaze:          ~₩5,000/월
Vercel Pro:                      $20 (~₩26,000/월)
Supabase Pro:                    $25 (~₩32,500/월)
────────────────────────────────
예상 비용:                       ~₩63,500/월
```

---

## 🏗️ 제로 비용 기술 스택

### 프론트엔드 (100% 무료)

#### React Native (네이티브 앱)
```json
{
  "framework": "Expo",
  "hosting": "EAS Build (무료 플랜)",
  "배포": "토스 앱인토스 CDN (무료)",
  "비용": "₩0"
}
```

#### Next.js (웹 앱)
```json
{
  "framework": "Next.js 16+",
  "hosting": "Vercel (무료 플랜)",
  "배포": "자동 CI/CD",
  "요구사항": "Node.js 20.9+, TypeScript 5+, React 19.2",
  "번들러": "Turbopack (Stable)",
  "한도": "100GB 대역폭/월, 함수 100만 실행/월",
  "비용": "₩0"
}
```

---

### 백엔드 (서버리스 100%)

#### 옵션 1: Firebase (권장)
**무료 Spark 플랜 한도**:
```
Cloud Functions:     200만 호출/월 (GCF 2백만 무료)
Firestore:           1GB 저장 + 5만 읽기/일 + 2만 쓰기/일
Authentication:      무제한
Hosting:             10GB 저장 + 360MB/일 전송
Storage:             5GB 저장 + 1GB/일 다운로드
```

**사용 방법**:
```typescript
// Firebase Cloud Functions (백엔드 API)
// functions/src/index.ts

import * as functions from 'firebase-functions';
import { GoogleGenerativeAI } from '@google/generative-ai';

// AI 이력서 생성 API
export const generateResume = functions.https.onCall(async (data, context) => {
  // 인증 확인 (Firebase Auth 무료)
  if (!context.auth) {
    throw new functions.https.HttpsError('unauthenticated', '로그인 필요');
  }

  const { jobTitle, experience } = data;

  // Gemini API 호출 (무료)
  const genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY!);
  const model = genAI.getGenerativeModel({ model: 'gemini-2.0-flash-exp' });

  const result = await model.generateContent(
    `직무: ${jobTitle}, 경력: ${experience}년의 이력서 작성`
  );

  // Firestore에 저장 (무료 한도 내)
  await admin.firestore().collection('resumes').add({
    userId: context.auth.uid,
    content: result.response.text(),
    createdAt: admin.firestore.FieldValue.serverTimestamp()
  });

  return { resume: result.response.text() };
});

// 비용: ₩0
```

**MAU 10,000 예상 사용량**:
```
Cloud Functions 호출: 10,000명 × 4회/월 = 40,000회 (< 200만 한도)
Firestore 쓰기: 40,000건 (< 60만/월 한도)
Firestore 읽기: 80,000건 (< 150만/월 한도)
→ 무료 범위 내
```

---

#### 옵션 2: Vercel Edge Functions
**무료 플랜 한도**:
```
Edge Functions:      100만 실행/월
서버리스 함수:       100GB-시간/월
대역폭:              100GB/월
```

**사용 방법**:
```typescript
// app/api/generate-resume/route.ts (Next.js App Router)

import { NextRequest, NextResponse } from 'next/server';
import { GoogleGenerativeAI } from '@google/generative-ai';

export const runtime = 'edge'; // Edge Function으로 실행 (초고속 + 저렴)

export async function POST(request: NextRequest) {
  const { jobTitle, experience } = await request.json();

  const genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY!);
  const model = genAI.getGenerativeModel({ model: 'gemini-2.0-flash-exp' });

  const result = await model.generateContent(
    `직무: ${jobTitle}, 경력: ${experience}년의 이력서 작성`
  );

  return NextResponse.json({
    resume: result.response.text()
  });
}

// 비용: ₩0 (Edge에서 실행되므로 서버리스 함수보다 10배 빠름)
```

**장점**:
- 전 세계 280+ 엣지 로케이션에서 실행 (한국 포함)
- Cold Start 없음 (즉시 실행)
- 자동 스케일링

---

#### 옵션 3: Cloudflare Workers (최강 무료 티어)
**무료 플랜 한도**:
```
요청:                10만 요청/일 (= 300만/월)
CPU 시간:            10ms/요청
Workers KV:          1GB 저장 + 10만 읽기/일
D1 Database:         5GB 저장 + 500만 행 읽기/일 (무료!)
```

**사용 방법**:
```typescript
// worker.ts

export default {
  async fetch(request: Request): Promise<Response> {
    if (request.method !== 'POST') {
      return new Response('Method not allowed', { status: 405 });
    }

    const { jobTitle, experience } = await request.json();

    // Gemini API 호출
    const geminiResponse = await fetch('https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash-exp:generateContent', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'x-goog-api-key': env.GEMINI_API_KEY
      },
      body: JSON.stringify({
        contents: [{
          parts: [{ text: `직무: ${jobTitle}, 경력: ${experience}년의 이력서` }]
        }]
      })
    });

    const result = await geminiResponse.json();

    // D1 Database에 저장 (무료 SQL DB!)
    await env.DB.prepare(
      'INSERT INTO resumes (user_id, content, created_at) VALUES (?, ?, ?)'
    ).bind(userId, result.text, Date.now()).run();

    return new Response(JSON.stringify({ resume: result.text }), {
      headers: { 'Content-Type': 'application/json' }
    });
  }
};

// 비용: ₩0
// 속도: 전 세계 평균 50ms 미만
```

---

### 데이터베이스 (100% 무료)

#### 옵션 1: Firebase Firestore (NoSQL)
**무료 한도**:
```
저장:                1GB
문서 읽기:           5만/일 (= 150만/월)
문서 쓰기:           2만/일 (= 60만/월)
문서 삭제:           2만/일
```

**MAU 10,000 시나리오**:
- 사용자당 월 3개 문서 생성 = 30,000 쓰기 (< 60만 한도)
- 사용자당 월 10회 읽기 = 100,000 읽기 (< 150만 한도)
- **결론: 무료 범위 내**

**코드 예시**:
```typescript
// 클라이언트 사이드에서 직접 Firestore 접근 (서버 불필요!)
import { getFirestore, collection, addDoc } from 'firebase/firestore';

const db = getFirestore();

async function saveResume(userId: string, content: string) {
  await addDoc(collection(db, 'resumes'), {
    userId,
    content,
    createdAt: new Date()
  });
}

// 비용: ₩0
```

---

#### 옵션 2: Supabase (PostgreSQL)
**무료 플랜**:
```
데이터베이스:        500MB
스토리지:            1GB
대역폭:              2GB/월 (이전 방침), 현재 5GB
동시 연결:           500개
Row Level Security:  무제한
```

**주의사항**:
- 7일간 비활성 시 일시 정지 (재활성화 가능)
- **MAU 10,000에는 충분하지만, 50,000 초과 시 유료 전환 필요**

**코드 예시**:
```typescript
import { createClient } from '@supabase/supabase-js';

const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
);

// 클라이언트에서 직접 접근 (서버 불필요!)
async function saveResume(userId: string, content: string) {
  const { data, error } = await supabase
    .from('resumes')
    .insert({ user_id: userId, content });

  return data;
}

// 비용: ₩0
```

---

#### 옵션 3: Cloudflare D1 (SQL)
**무료 플랜**:
```
저장:                5GB
행 읽기:             500만/일 (= 1.5억/월!)
행 쓰기:             10만/일 (= 300만/월)
```

**장점**:
- 완전 무료 SQL 데이터베이스
- Cloudflare Workers와 완벽 통합
- 글로벌 복제 (자동 백업)

**사용 예시**:
```sql
-- D1 스키마
CREATE TABLE resumes (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id TEXT NOT NULL,
  content TEXT NOT NULL,
  created_at INTEGER NOT NULL
);

CREATE INDEX idx_user_id ON resumes(user_id);
```

```typescript
// Cloudflare Worker에서 사용
const result = await env.DB.prepare(
  'SELECT * FROM resumes WHERE user_id = ?'
).bind(userId).all();

// 비용: ₩0
```

---

### 파일 저장소 (무료)

#### 옵션 1: Cloudflare R2 (S3 호환)
**무료 플랜**:
```
저장:                10GB
Class A 작업:        100만/월 (업로드)
Class B 작업:        1000만/월 (다운로드)
이그레스:            무제한 (대역폭 무료!)
```

**AWS S3 대비 장점**:
- 이그레스(다운로드) 비용 **완전 무료**
- S3는 GB당 $0.09 청구 → R2는 ₩0

**사용 예시**:
```typescript
// 이미지 업로드 (프로필 생성기 앱)
import { S3Client, PutObjectCommand } from '@aws-sdk/client-s3';

const r2 = new S3Client({
  region: 'auto',
  endpoint: `https://${accountId}.r2.cloudflarestorage.com`,
  credentials: {
    accessKeyId: env.R2_ACCESS_KEY_ID,
    secretAccessKey: env.R2_SECRET_ACCESS_KEY
  }
});

await r2.send(new PutObjectCommand({
  Bucket: 'profile-images',
  Key: `${userId}/${imageId}.jpg`,
  Body: imageBuffer,
  ContentType: 'image/jpeg'
}));

// 비용: ₩0 (10GB 이하)
```

---

#### 옵션 2: Firebase Storage
**무료 플랜**:
```
저장:                5GB
다운로드:            1GB/일 (= 30GB/월)
업로드:              무제한
```

**사용 예시**:
```typescript
import { getStorage, ref, uploadBytes } from 'firebase/storage';

const storage = getStorage();
const imageRef = ref(storage, `profiles/${userId}.jpg`);

await uploadBytes(imageRef, file);
const downloadURL = await getDownloadURL(imageRef);

// 비용: ₩0
```

---

## 🎨 앱별 제로 비용 아키텍처

### 1. AI 이력서 작성기

**아키텍처**:
```
[React Native 앱]
    ↓
[Firebase Auth] (로그인 - 무료)
    ↓
[Vercel Edge Function] (AI 호출 - 무료)
    ↓
[Google Gemini API] (이력서 생성 - 무료)
    ↓
[Firestore] (저장 - 무료)
    ↓
[react-pdf] (클라이언트에서 PDF 생성 - 무료)
```

**월 비용**: ₩0

**기술 스택**:
```typescript
{
  "프론트엔드": "React Native (Expo)",
  "백엔드": "Vercel Edge Functions",
  "DB": "Firebase Firestore",
  "인증": "Firebase Auth",
  "AI": "Google Gemini 2.5 (무료)",
  "PDF 생성": "react-pdf (클라이언트 사이드)",
  "배포": "EAS Build (무료) → 토스 CDN"
}
```

**코드 구조**:
```typescript
// app/api/generate/route.ts (Vercel Edge)
export const runtime = 'edge';

export async function POST(req: NextRequest) {
  const { userId, jobTitle, experience } = await req.json();

  // 1. Gemini API 호출 (무료)
  const resume = await callGeminiAPI(jobTitle, experience);

  // 2. Firestore 저장 (무료)
  // 클라이언트에서 직접 저장하므로 서버 코드 불필요

  return NextResponse.json({ resume });
}
```

```typescript
// App.tsx (React Native)
import { PDFDocument } from 'react-native-pdf-lib';

async function downloadResume(content: string) {
  // 클라이언트에서 PDF 생성 (서버 비용 0)
  const pdf = await PDFDocument.create();
  // ... PDF 생성 로직
  await pdf.write();
}
```

---

### 2. AI 영어 회화 튜터

**아키텍처**:
```
[React Native 앱]
    ↓
[expo-av] (로컬 녹음 - 무료)
    ↓
[Cloudflare Worker] (STT + AI - 무료)
    ↓
[Google Speech-to-Text] (음성 인식 - 60분/월 무료)
    ↓
[Groq API] (대화 생성 - 무료)
    ↓
[Cloudflare D1] (대화 기록 저장 - 무료)
```

**월 비용**: ₩0 (무료 한도 내)

**기술 스택**:
```typescript
{
  "프론트엔드": "React Native (Expo)",
  "음성 녹음": "expo-av (로컬)",
  "백엔드": "Cloudflare Workers",
  "STT": "Google Speech-to-Text (60분/월 무료)",
  "AI": "Groq Llama 3.1 (무료)",
  "TTS": "Web Speech API (브라우저 내장, 무료)",
  "DB": "Cloudflare D1 (무료)"
}
```

**비용 절감 포인트**:
- 음성 녹음은 앱에서 로컬 처리
- STT API 무료 한도: 60분/월 → 사용자당 월 1분 = 60명 처리 가능
- **해결책**: 사용자당 월 3회 제한 (각 1분) → 20명 처리 가능
- **확장**: 프리미엄 사용자만 STT 제공, 무료는 텍스트 입력

---

### 3. AI 사진 프로필 생성기

**아키텍처**:
```
[React Native 앱]
    ↓
[expo-image-picker] (사진 선택 - 로컬)
    ↓
[Cloudflare Worker] (이미지 처리)
    ↓
[Hugging Face Inference API] (AI 생성 - 무료)
    ↓
[Cloudflare R2] (이미지 저장 - 무료 10GB)
```

**월 비용**: ₩0

**기술 스택**:
```typescript
{
  "프론트엔드": "React Native (Expo)",
  "이미지 선택": "expo-image-picker (로컬)",
  "백엔드": "Cloudflare Workers",
  "AI 이미지": "Hugging Face Inference API (무료 - Rate Limited)",
  "배경 제거": "rembg 오픈소스 (Python) → Cloudflare에서 실행 불가",
  "대안": "@imgly/background-removal (WASM, 클라이언트 실행!)",
  "저장소": "Cloudflare R2 (10GB 무료)"
}
```

**핵심 최적화**:
```typescript
// 클라이언트에서 배경 제거 (서버 비용 0!)
import { removeBackground } from '@imgly/background-removal';

async function processImage(imageFile: File) {
  // 1. 브라우저/앱에서 배경 제거 (무료)
  const blob = await removeBackground(imageFile);

  // 2. AI 스타일 적용 (Hugging Face 무료 API)
  const styledImage = await applyAIStyle(blob);

  // 3. R2에 업로드 (무료 10GB)
  await uploadToR2(styledImage);
}

// 전체 과정 비용: ₩0
```

---

### 4. AI 감정 일기

**아키텍처**:
```
[React Native 앱]
    ↓
[Firebase Auth] (로그인)
    ↓
[Vercel Edge Function] (감정 분석)
    ↓
[Google Natural Language API] (5,000건/월 무료)
    ↓
[Firestore] (일기 저장 - 무료)
```

**월 비용**: ₩0

**기술 스택**:
```typescript
{
  "프론트엔드": "React Native",
  "백엔드": "Vercel Edge Functions",
  "감정 분석": "Google Natural Language API (5,000건/월 무료)",
  "DB": "Firestore",
  "차트": "react-native-chart-kit (로컬 렌더링)"
}
```

**무료 한도 관리**:
- MAU 10,000 × 월 3개 일기 = 30,000건 감정 분석
- 무료 한도: 5,000건/월
- **해결책**: 무료 사용자는 감정 분석 없이 일기만 작성 (무제한)
- 프리미엄 사용자만 AI 감정 분석 제공

---

### 5. AI 법률 상담

**아키텍처**:
```
[React Native 앱]
    ↓
[Cloudflare Worker] (RAG 처리)
    ↓
[Cloudflare Vectorize] (벡터 DB - 무료!)
    ↓
[OpenRouter API] (무료 모델)
    ↓
[Cloudflare D1] (대화 기록)
```

**월 비용**: ₩0

**기술 스택**:
```typescript
{
  "프론트엔드": "React Native",
  "백엔드": "Cloudflare Workers",
  "벡터 DB": "Cloudflare Vectorize (무료 - 베타)",
  "AI": "OpenRouter (DeepSeek 무료)",
  "법률 DB": "공공데이터포털 API (무료)",
  "DB": "Cloudflare D1"
}
```

**Cloudflare Vectorize 활용**:
```typescript
// 한국 법률 문서 임베딩 저장 (무료!)
const vectors = await env.VECTORIZE.insert([
  {
    id: 'law-1',
    values: embedding, // OpenAI text-embedding-3-small (무료 티어)
    metadata: { title: '민법 제1조', content: '...' }
  }
]);

// 유사 법률 검색
const results = await env.VECTORIZE.query(questionEmbedding, { topK: 3 });

// 비용: ₩0
```

---

## 📊 비용 시뮬레이션

### 시나리오 1: MAU 5,000 (초기)

| 서비스 | 사용량 | 무료 한도 | 초과 여부 | 비용 |
|--------|--------|----------|----------|------|
| Firebase Firestore | 읽기: 50만 | 150만/월 | ✅ | ₩0 |
| Firestore | 쓰기: 15만 | 60만/월 | ✅ | ₩0 |
| Vercel Functions | 20만 실행 | 100만/월 | ✅ | ₩0 |
| Cloudflare R2 | 2GB | 10GB | ✅ | ₩0 |
| Gemini API | 무제한 | 무제한 | ✅ | ₩0 |
| **총 비용** | - | - | - | **₩0** |

---

### 시나리오 2: MAU 30,000 (성장기)

| 서비스 | 사용량 | 무료 한도 | 초과 여부 | 비용 |
|--------|--------|----------|----------|------|
| Firestore 읽기 | 300만 | 150만/월 | ❌ 초과 | ₩3,000 |
| Firestore 쓰기 | 90만 | 60만/월 | ❌ 초과 | ₩2,000 |
| Vercel Functions | 120만 | 100만 | ❌ 초과 | ₩5,000 |
| Cloudflare R2 | 8GB | 10GB | ✅ | ₩0 |
| **총 비용** | - | - | - | **₩10,000** |

**대응 방안**:
- Firestore → Cloudflare D1 마이그레이션 (무료 1.5억 읽기/월)
- 비용 절감: ₩10,000 → ₩0

---

### 시나리오 3: MAU 100,000 (스케일)

**Cloudflare 올인 전략**:

| 서비스 | 사용량 | 무료 한도 | 초과 여부 | 비용 |
|--------|--------|----------|----------|------|
| Cloudflare Workers | 1,000만 요청 | 1,000만/월 | ⚠️ 근접 | ₩0 |
| Cloudflare D1 읽기 | 5,000만 | 1.5억/월 | ✅ | ₩0 |
| Cloudflare D1 쓰기 | 300만 | 300만/월 | ⚠️ 근접 | ₩0 |
| Cloudflare R2 | 15GB | 10GB | ❌ 초과 | ₩500 |
| **총 비용** | - | - | - | **₩500** |

**Cloudflare Workers 유료 전환 시**:
- $5/월 = 1,000만 요청 포함 + 추가 요청당 $0.50/백만
- MAU 100,000 = 월 400만 요청 → $5 = **₩6,500/월**

---

## 🚀 권장 아키텍처 (최종)

### 초기 단계 (MAU < 10,000)
```
프론트엔드:   React Native (Expo) - ₩0
백엔드:       Vercel Edge Functions - ₩0
DB:           Firebase Firestore - ₩0
파일 저장:    Firebase Storage - ₩0
AI:           Google Gemini 2.5 - ₩0
인증:         Firebase Auth - ₩0
───────────────────────────────────
총 비용:      ₩0/월
```

### 성장 단계 (MAU 10,000~50,000)
```
프론트엔드:   React Native (Expo) - ₩0
백엔드:       Cloudflare Workers - ₩0
DB:           Cloudflare D1 - ₩0
파일 저장:    Cloudflare R2 - ₩0
벡터 DB:      Cloudflare Vectorize - ₩0
AI:           Google Gemini 2.5 - ₩0
인증:         Cloudflare Access - ₩0
───────────────────────────────────
총 비용:      ₩0/월
```

### 스케일 단계 (MAU 50,000+)
```
프론트엔드:   React Native (Expo) - ₩0
백엔드:       Cloudflare Workers Pro - ₩6,500
DB:           Cloudflare D1 - ₩0
파일 저장:    Cloudflare R2 - ₩1,000 (20GB)
AI:           Google Gemini 2.5 - ₩0
CDN:          Cloudflare CDN - ₩0
───────────────────────────────────
총 비용:      ₩7,500/월
```

---

## 💡 비용 절감 핵심 전략

### 1. 클라이언트 사이드 처리 극대화
```typescript
// ❌ 서버에서 PDF 생성 (비용 발생)
// API: /api/generate-pdf → Puppeteer (메모리 많이 사용)

// ✅ 클라이언트에서 PDF 생성 (비용 0)
import { jsPDF } from 'jspdf';

function generatePDF(content: string) {
  const doc = new jsPDF();
  doc.text(content, 10, 10);
  doc.save('resume.pdf');
  // 사용자 디바이스에서 처리 → 서버 비용 0
}
```

### 2. 캐싱 전략
```typescript
// React Query로 클라이언트 캐싱
import { useQuery } from '@tanstack/react-query';

const { data } = useQuery({
  queryKey: ['resume', userId],
  queryFn: fetchResume,
  staleTime: 1000 * 60 * 60, // 1시간 캐시
  // 동일 데이터 재요청 방지 → API 호출 90% 감소
});
```

### 3. 무료 AI API 혼합 사용
```typescript
// 무료 티어 분산 전략
const aiProviders = [
  { name: 'Gemini', freeLimit: '무제한', quality: 'high' },
  { name: 'Groq', freeLimit: '14,400 요청/일', quality: 'high', speed: 'ultra' },
  { name: 'OpenRouter', freeLimit: '제한적', quality: 'medium' }
];

// Round-robin 또는 사용자 티어별 분배
function getAIProvider(userTier: string) {
  if (userTier === 'free') return 'Groq'; // 빠르고 무료
  if (userTier === 'premium') return 'Gemini'; // 품질 우선
}
```

### 4. 데이터 압축
```typescript
// Firestore 비용 절감: 문서 크기 최소화
// ❌ 나쁜 예: 4KB 문서
{
  userId: 'user-12345-67890',
  resumeContent: '매우 긴 텍스트...',
  metadata: { ... }
}

// ✅ 좋은 예: 0.5KB 문서
{
  u: 'uid123', // 짧은 키
  c: compressedText, // LZ-String 압축
  m: { t: 1234567890 }
}

// 저장 공간 87% 절감 → 무료 한도 8배 연장
```

---

## 📋 체크리스트

### 초기 셋업 (무료 계정 생성)
- [ ] Firebase 프로젝트 생성 (Spark 플랜)
- [ ] Vercel 계정 생성 (Hobby 플랜)
- [ ] Cloudflare 계정 생성 (Free 플랜)
- [ ] Google AI Studio API 키 발급 (Gemini)
- [ ] Groq API 키 발급
- [ ] Expo 계정 생성 (EAS Build)

### 비용 모니터링 설정
- [ ] Firebase 사용량 알림 설정 (80% 도달 시)
- [ ] Vercel 대역폭 모니터링
- [ ] Cloudflare Analytics 활성화
- [ ] 주간 비용 리포트 자동화

### 확장 대비
- [ ] Cloudflare D1 마이그레이션 플랜 준비
- [ ] 프리미엄 티어 가격 책정
- [ ] 사용량 제한 로직 구현 (Rate Limiting)

---

## 🎯 결론

**목표 달성**:
- ✅ MAU 10,000까지 서버 비용 **₩0**
- ✅ MAU 50,000까지 서버 비용 **₩10,000 이하**
- ✅ MAU 100,000 이상에서도 **₩10,000 이하** (Cloudflare 사용 시)

**핵심 원칙**:
1. 서버리스 우선
2. 클라이언트 사이드 처리
3. 무료 티어 극대화
4. Cloudflare 생태계 활용

**다음 단계**: 각 앱의 구체적인 서버리스 코드 구현 가이드
