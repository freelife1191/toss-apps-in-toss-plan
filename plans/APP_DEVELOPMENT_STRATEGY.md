# 토스 앱인토스 일반 앱 개발 전략

> **작성일**: 2025-10-27
> **목표**: React Native, Next.js, React 기반 일반 앱(AI 앱)의 최적화된 개발 방법, 아키텍처, 최적화 기법 종합 가이드
> **적용 대상**: 토스 앱인토스 플랫폼의 AI 앱 및 유틸리티 앱

---

## 🎯 문서 개요

이 문서는 토스 앱인토스 플랫폼에서 **일반 앱(AI 앱, 유틸리티 앱)**을 개발할 때 적용해야 할 **기술적 베스트 프랙티스**를 정리합니다.

### 포함 범위
- ✅ React Native 네이티브 앱
- ✅ Next.js 웹 앱 (SSR/SSG/ISR)
- ✅ React SPA 웹 앱
- ✅ PWA (Progressive Web App)
- ✅ Nest.js / Fastify 백엔드

### 제외 범위
- ❌ 게임 앱 (별도 문서: gameplans/GAME_DEVELOPMENT_STRATEGY.md)

### 관련 문서
- **비즈니스 전략 및 포트폴리오**: [`plans/APP_PORTFOLIO_STRATEGY.md`](./APP_PORTFOLIO_STRATEGY.md)
- **100개 앱 상세 명세**: [`plans/details/README.md`](./details/README.md)
- **토스 플랫폼 레퍼런스**: [`memories/TOSS_APPS_IN_TOSS_REFERENCE.md`](../memories/TOSS_APPS_IN_TOSS_REFERENCE.md)

---

## 📚 목차

1. [아키텍처 패턴](#1-아키텍처-패턴)
2. [기술 스택별 개발 전략](#2-기술-스택별-개발-전략)
3. [성능 최적화 기법](#3-성능-최적화-기법)
4. [개발 방법론](#4-개발-방법론)
5. [배포 및 CI/CD 전략](#5-배포-및-cicd-전략)
6. [모니터링 및 운영](#6-모니터링-및-운영)

---

# 1. 아키텍처 패턴

## 1.1 전체 시스템 아키텍처

### 토스 앱인토스 플랫폼 구조

```
┌─────────────────────────────────────────────┐
│         토스 앱인토스 플랫폼                      │
│  (3,000만 사용자 / Android 7.0+ / iOS 16.0+)  │
└─────────────────────────────────────────────┘
                    ↓
        ┌───────────┴───────────┐
        │                       │
    WebView                 React Native
    (웹 앱)                  (네이티브 앱)
        │                       │
        ↓                       ↓
┌───────────────┐       ┌──────────────┐
│  Next.js      │       │ React Native │
│  React SPA    │       │   + Expo     │
│  PWA          │       └──────────────┘
└───────────────┘
        │
        └──────────┬──────────┘
                   ↓
        ┌─────────────────────┐
        │   백엔드 서버          │
        │ (Nest.js / Fastify)  │
        └─────────────────────┘
                   ↓
        ┌─────────────────────┐
        │   데이터베이스        │
        │ (Firebase / Supabase)│
        └─────────────────────┘
```

### 권장 아키텍처: Clean Architecture + MVVM

#### 왜 Clean Architecture인가?

> "앱이 간단한 경우 클린 아키텍처의 모든 측면을 일일히 구현할 이유가 없으며, 클린 아키텍처의 설계 철학만을 잘 받아들여서 도메인과 데이터 계층을 통합해서 고수준의 리포지토리 클래스를 구현하고 프리젠테이션 계층에서의 로직 분리에 유의하면 충분히 훌륭한 구조가 나올 수 있습니다." - 웹 검색 결과

**토스 앱인토스 앱에 적합한 이유:**
- ✅ 2~4주 빠른 개발 일정에도 확장 가능한 구조
- ✅ AI 서비스 통합 시 도메인 로직 명확히 분리
- ✅ 테스트 가능한 코드 (TDD 적용 가능)
- ✅ 플랫폼 독립성 (React Native ↔ Next.js 전환 용이)

---

## 1.2 계층 구조 (Layered Architecture)

### 3-Layer Architecture (간소화된 Clean Architecture)

```
┌──────────────────────────────────────────┐
│         Presentation Layer                │
│   (UI, ViewModel, State Management)       │
│                                           │
│  React Native:                            │
│    - Screens/                             │
│    - Components/                          │
│    - Hooks/ (useViewModel)                │
│                                           │
│  Next.js/React:                           │
│    - Pages/ or App/ (Next.js 13+)        │
│    - Components/                          │
│    - Hooks/ (useViewModel)                │
└──────────────────────────────────────────┘
                   ↓
┌──────────────────────────────────────────┐
│          Domain Layer                     │
│   (Business Logic, Use Cases)             │
│                                           │
│  - usecases/                              │
│    - GenerateResumeUseCase.ts            │
│    - AnalyzeFaceUseCase.ts               │
│  - entities/                              │
│    - Resume.ts                            │
│    - User.ts                              │
└──────────────────────────────────────────┘
                   ↓
┌──────────────────────────────────────────┐
│          Data Layer                       │
│   (Repository, API, Database)             │
│                                           │
│  - repositories/                          │
│    - ResumeRepository.ts                 │
│  - api/                                   │
│    - geminiApi.ts (AI 서비스)            │
│    - tossApi.ts (토스 API)               │
│  - database/                              │
│    - firestore.ts                        │
└──────────────────────────────────────────┘
```

### 폴더 구조 예시

#### React Native 프로젝트

```
src/
├── presentation/           # Presentation Layer
│   ├── screens/           # 화면 컴포넌트
│   │   ├── HomeScreen.tsx
│   │   ├── ResumeGeneratorScreen.tsx
│   │   └── ProfileScreen.tsx
│   ├── components/        # 재사용 가능한 UI 컴포넌트
│   │   ├── Button.tsx
│   │   ├── Card.tsx
│   │   └── LoadingSpinner.tsx
│   ├── hooks/            # Custom Hooks
│   │   ├── useResumeViewModel.ts
│   │   └── useAuth.ts
│   └── navigation/       # 네비게이션
│       └── AppNavigator.tsx
│
├── domain/               # Domain Layer
│   ├── usecases/
│   │   ├── GenerateResumeUseCase.ts
│   │   └── SaveResumeUseCase.ts
│   ├── entities/
│   │   ├── Resume.ts
│   │   └── User.ts
│   └── repositories/     # Repository 인터페이스
│       └── IResumeRepository.ts
│
├── data/                 # Data Layer
│   ├── repositories/     # Repository 구현
│   │   └── ResumeRepositoryImpl.ts
│   ├── api/
│   │   ├── geminiClient.ts
│   │   └── tossClient.ts
│   ├── database/
│   │   └── firestore.ts
│   └── models/           # API 응답 모델
│       └── ResumeDto.ts
│
└── core/                 # 공통 유틸리티
    ├── constants/
    ├── utils/
    └── types/
```

#### Next.js 13+ App Router 프로젝트

```
src/
├── app/                  # Next.js 13+ App Router
│   ├── page.tsx          # 홈 페이지
│   ├── resume/
│   │   ├── page.tsx
│   │   └── layout.tsx
│   └── layout.tsx        # 루트 레이아웃
│
├── components/           # Presentation Layer
│   ├── ResumeForm.tsx
│   ├── ResultDisplay.tsx
│   └── ui/              # UI 컴포넌트 (shadcn/ui 등)
│
├── hooks/               # Custom Hooks (ViewModel)
│   └── useResumeViewModel.ts
│
├── domain/              # Domain Layer
│   ├── usecases/
│   └── entities/
│
├── data/                # Data Layer
│   ├── repositories/
│   └── api/
│
└── lib/                 # 공통 라이브러리
    ├── utils.ts
    └── firebase.ts
```

---

## 1.3 상태 관리 전략

### React Native: Zustand (권장)

**선택 이유:**
- ✅ **가벼움**: 1kb 미만 (Redux 대비 10배 가볍다)
- ✅ **간결한 API**: Boilerplate 코드 최소화
- ✅ **성능**: Redux와 유사하지만 더 빠름
- ✅ **TypeScript 친화적**: 타입 안정성 우수

**예시 코드:**

```typescript
// stores/useAuthStore.ts
import { create } from 'zustand';

interface AuthState {
  user: User | null;
  isLoading: boolean;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
}

export const useAuthStore = create<AuthState>((set) => ({
  user: null,
  isLoading: false,
  login: async (email, password) => {
    set({ isLoading: true });
    try {
      const user = await authApi.login(email, password);
      set({ user, isLoading: false });
    } catch (error) {
      set({ isLoading: false });
      throw error;
    }
  },
  logout: () => set({ user: null }),
}));
```

**사용:**

```typescript
// screens/ProfileScreen.tsx
import { useAuthStore } from '@/stores/useAuthStore';

function ProfileScreen() {
  const { user, logout } = useAuthStore();

  return (
    <View>
      <Text>{user?.name}</Text>
      <Button onPress={logout} title="로그아웃" />
    </View>
  );
}
```

### Next.js/React: Server State (React Query) + Client State (Zustand)

**하이브리드 접근:**

```typescript
// 서버 상태: React Query (TanStack Query)
import { useQuery } from '@tanstack/react-query';

function useResume(id: string) {
  return useQuery({
    queryKey: ['resume', id],
    queryFn: () => resumeApi.getById(id),
    staleTime: 5 * 60 * 1000, // 5분
  });
}

// 클라이언트 상태: Zustand
import { create } from 'zustand';

interface UIState {
  theme: 'light' | 'dark';
  sidebarOpen: boolean;
  toggleTheme: () => void;
  toggleSidebar: () => void;
}

export const useUIStore = create<UIState>((set) => ({
  theme: 'light',
  sidebarOpen: false,
  toggleTheme: () => set((state) => ({
    theme: state.theme === 'light' ? 'dark' : 'light'
  })),
  toggleSidebar: () => set((state) => ({
    sidebarOpen: !state.sidebarOpen
  })),
}));
```

### Redux vs Zustand 비교 (2024)

| 항목 | Redux Toolkit | Zustand | 권장 |
|-----|--------------|---------|-----|
| 번들 크기 | ~10kb | <1kb | Zustand ✅ |
| Boilerplate | 중간 (RTK로 개선) | 최소 | Zustand ✅ |
| 학습 곡선 | 높음 | 낮음 | Zustand ✅ |
| DevTools | ✅ 강력함 | ✅ 지원 | Redux |
| 미들웨어 | ✅ 풍부 | ✅ 충분 | Redux |
| 성능 | ✅ 우수 | ✅ 우수 | 동등 |
| **토스 앱인토스 적합성** | - | ✅ | **Zustand** |

---

# 2. 기술 스택별 개발 전략

## 2.1 React Native (네이티브 앱)

### 필수 라이브러리

```json
{
  "dependencies": {
    "react-native": "latest",
    "expo": "~50.0.0",
    "react-native-reanimated": "^3.6.0",
    "react-native-gesture-handler": "^2.14.0",
    "@react-navigation/native": "^6.1.0",
    "zustand": "^4.4.0",
    "@tanstack/react-query": "^5.17.0",
    "axios": "^1.6.0",
    "react-native-google-mobile-ads": "^13.0.0",
    "react-native-iap": "^12.10.0"
  }
}
```

### 성능 최적화 원칙

#### 1. 렌더링 최적화

**불필요한 리렌더링 방지:**

```typescript
// ❌ 나쁜 예: 인라인 함수
<FlatList
  data={items}
  renderItem={({ item }) => <Item item={item} onPress={() => handlePress(item)} />}
/>

// ✅ 좋은 예: 함수 참조
const renderItem = useCallback(({ item }) => (
  <Item item={item} onPress={handlePress} />
), []);

<FlatList
  data={items}
  renderItem={renderItem}
  keyExtractor={(item) => item.id}
/>
```

**useMemo와 useCallback 활용:**

```typescript
// 비용이 큰 계산 memoization
const sortedData = useMemo(() => {
  return data.sort((a, b) => b.score - a.score);
}, [data]);

// 함수 참조 유지
const handleSubmit = useCallback(async (formData) => {
  await submitApi(formData);
}, []);
```

#### 2. 리스트 최적화

**FlatList 최적화:**

```typescript
<FlatList
  data={items}
  renderItem={renderItem}
  keyExtractor={(item) => item.id}
  // 성능 최적화 설정
  removeClippedSubviews={true}           // 화면 밖 컴포넌트 제거
  maxToRenderPerBatch={10}               // 배치당 렌더링 개수
  updateCellsBatchingPeriod={50}         // 업데이트 배칭 주기
  initialNumToRender={10}                // 초기 렌더링 개수
  windowSize={5}                         // 뷰포트 크기 (화면의 5배)
  getItemLayout={(data, index) => ({     // 아이템 높이 미리 계산
    length: ITEM_HEIGHT,
    offset: ITEM_HEIGHT * index,
    index,
  })}
/>
```

**@shopify/flash-list 사용 (권장):**

```typescript
import { FlashList } from "@shopify/flash-list";

<FlashList
  data={items}
  renderItem={renderItem}
  estimatedItemSize={100}  // FlatList보다 훨씬 빠름
/>
```

#### 3. 이미지 최적화

**react-native-fast-image 사용:**

```typescript
import FastImage from 'react-native-fast-image';

<FastImage
  source={{
    uri: imageUrl,
    priority: FastImage.priority.normal,
    cache: FastImage.cacheControl.immutable,
  }}
  resizeMode={FastImage.resizeMode.cover}
  style={{ width: 200, height: 200 }}
/>
```

#### 4. 애니메이션 최적화

**useNativeDriver 사용 (필수):**

```typescript
// ✅ 좋은 예: 네이티브 스레드에서 실행
Animated.timing(fadeAnim, {
  toValue: 1,
  duration: 300,
  useNativeDriver: true,  // 필수!
}).start();

// React Native Reanimated 사용 (더 강력)
import Animated, { useSharedValue, useAnimatedStyle, withSpring } from 'react-native-reanimated';

function AnimatedBox() {
  const offset = useSharedValue(0);

  const animatedStyles = useAnimatedStyle(() => ({
    transform: [{ translateX: offset.value }],
  }));

  return (
    <Animated.View style={animatedStyles}>
      {/* 컨텐츠 */}
    </Animated.View>
  );
}
```

### React Native 새로운 아키텍처 (2024-2025)

**Hermes 엔진 활성화 (필수):**

```javascript
// android/app/build.gradle
project.ext.react = [
    enableHermes: true,  // Hermes 활성화
]
```

**장점:**
- ✅ 앱 초기화 속도 최대 50% 단축
- ✅ 메모리 사용량 감소
- ✅ 바이트코드 사전 컴파일로 TTI(Time To Interactive) 개선

**새로운 아키텍처 활성화 (선택):**

```javascript
// app.json (Expo)
{
  "expo": {
    "experiments": {
      "tintColorRNNewArchitecture": true
    }
  }
}
```

---

## 2.2 Next.js (웹 앱)

### 렌더링 전략 선택 가이드

| 페이지 유형 | 권장 방법 | 이유 |
|----------|---------|------|
| 홈페이지 | ISR | 자주 변경되지 않지만 최신 정보 필요 |
| 블로그/문서 | SSG | 정적 컨텐츠, 빌드 타임에 생성 |
| 대시보드/프로필 | CSR/SSR 하이브리드 | 사용자별 데이터 |
| AI 생성 결과 | SSR | SEO 필요 + 동적 데이터 |
| 실시간 채팅 | CSR | 클라이언트 사이드만으로 충분 |

### Next.js 13+ App Router 렌더링

#### SSG (Static Site Generation)

```typescript
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  const posts = await getPosts();
  return posts.map((post) => ({
    slug: post.slug,
  }));
}

export default async function Page({ params }: { params: { slug: string } }) {
  const post = await getPost(params.slug);
  return <Article post={post} />;
}
```

#### ISR (Incremental Static Regeneration)

```typescript
// app/products/page.tsx
export const revalidate = 3600; // 1시간마다 재생성

export default async function ProductsPage() {
  const products = await fetch('https://api.example.com/products', {
    next: { revalidate: 3600 } // 또는 fetch 레벨에서 설정
  }).then(res => res.json());

  return <ProductList products={products} />;
}
```

#### SSR (Server-Side Rendering)

```typescript
// app/dashboard/page.tsx
export const dynamic = 'force-dynamic'; // 항상 SSR

export default async function DashboardPage() {
  const session = await getSession();
  const userData = await getUserData(session.userId);

  return <Dashboard data={userData} />;
}
```

### Next.js 성능 최적화

#### 1. 이미지 최적화 (필수)

```typescript
import Image from 'next/image';

<Image
  src="/profile.jpg"
  alt="Profile"
  width={500}
  height={500}
  priority // LCP 이미지인 경우
  placeholder="blur" // 로딩 시 blur 효과
  blurDataURL="data:image/..." // blur 데이터
/>
```

**효과:**
- ✅ 자동 WebP 변환
- ✅ Lazy Loading
- ✅ Responsive 이미지
- ✅ 40-50% 성능 향상

#### 2. 폰트 최적화

```typescript
// app/layout.tsx
import { Inter } from 'next/font/google';

const inter = Inter({ subsets: ['latin'] });

export default function RootLayout({ children }) {
  return (
    <html lang="ko" className={inter.className}>
      <body>{children}</body>
    </html>
  );
}
```

#### 3. 번들 최적화

```typescript
// next.config.js
module.exports = {
  experimental: {
    optimizePackageImports: ['lucide-react', '@radix-ui'], // Tree-shaking
  },
  compiler: {
    removeConsole: process.env.NODE_ENV === 'production', // console.log 제거
  },
};
```

#### 4. 캐싱 전략 (Full Route Cache 활용)

```typescript
// 정적 페이지 캐싱
export const revalidate = false; // 영구 캐싱

// 동적 데이터 캐싱
const data = await fetch('https://api.example.com/data', {
  next: {
    revalidate: 60, // 60초마다 재검증
    tags: ['products'], // 태그 기반 재검증
  }
});

// 캐시 무효화
import { revalidateTag } from 'next/cache';

export async function POST(request: Request) {
  // ... 데이터 업데이트 로직
  revalidateTag('products'); // 'products' 태그 캐시 무효화
  return Response.json({ revalidated: true });
}
```

---

## 2.3 React SPA + PWA (웹 앱)

### PWA 필수 구성 요소

#### 1. Service Worker

```typescript
// src/service-worker.ts
import { precacheAndRoute } from 'workbox-precaching';
import { registerRoute } from 'workbox-routing';
import { StaleWhileRevalidate, CacheFirst } from 'workbox-strategies';

// 빌드 시 생성된 파일 캐싱
precacheAndRoute(self.__WB_MANIFEST);

// API 요청 캐싱
registerRoute(
  ({ url }) => url.pathname.startsWith('/api/'),
  new StaleWhileRevalidate({
    cacheName: 'api-cache',
    plugins: [
      {
        cacheWillUpdate: async ({ response }) => {
          if (response && response.status === 200) {
            return response;
          }
          return null;
        },
      },
    ],
  })
);

// 이미지 캐싱
registerRoute(
  ({ request }) => request.destination === 'image',
  new CacheFirst({
    cacheName: 'images',
    plugins: [
      {
        expiration: {
          maxEntries: 60,
          maxAgeSeconds: 30 * 24 * 60 * 60, // 30일
        },
      },
    ],
  })
);
```

#### 2. manifest.json

```json
{
  "name": "토스 앱인토스 - AI 이력서 작성기",
  "short_name": "이력서 AI",
  "description": "AI로 완벽한 이력서 작성",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#0064FF",
  "icons": [
    {
      "src": "/icons/icon-192x192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any maskable"
    },
    {
      "src": "/icons/icon-512x512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any maskable"
    }
  ]
}
```

#### 3. 오프라인 지원

```typescript
// App.tsx
import { useEffect, useState } from 'react';

function App() {
  const [isOnline, setIsOnline] = useState(navigator.onLine);

  useEffect(() => {
    const handleOnline = () => setIsOnline(true);
    const handleOffline = () => setIsOnline(false);

    window.addEventListener('online', handleOnline);
    window.addEventListener('offline', handleOffline);

    return () => {
      window.removeEventListener('online', handleOnline);
      window.removeEventListener('offline', handleOffline);
    };
  }, []);

  return (
    <div>
      {!isOnline && (
        <div className="offline-banner">
          오프라인 상태입니다. 일부 기능이 제한될 수 있습니다.
        </div>
      )}
      {/* 앱 컨텐츠 */}
    </div>
  );
}
```

### React 상태관리 (SPA)

```typescript
// Zustand + React Query 조합 (권장)

// stores/useUserStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface UserStore {
  user: User | null;
  setUser: (user: User) => void;
  clearUser: () => void;
}

export const useUserStore = create<UserStore>()(
  persist(
    (set) => ({
      user: null,
      setUser: (user) => set({ user }),
      clearUser: () => set({ user: null }),
    }),
    {
      name: 'user-storage', // localStorage 키
    }
  )
);

// hooks/useResumes.ts (React Query)
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

export function useResumes() {
  const queryClient = useQueryClient();

  const query = useQuery({
    queryKey: ['resumes'],
    queryFn: () => resumeApi.getAll(),
    staleTime: 5 * 60 * 1000,
  });

  const createMutation = useMutation({
    mutationFn: resumeApi.create,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['resumes'] });
    },
  });

  return {
    resumes: query.data,
    isLoading: query.isLoading,
    createResume: createMutation.mutate,
  };
}
```

---

## 2.4 백엔드 (Nest.js / Fastify)

### Nest.js vs Fastify 선택 가이드

| 프로젝트 특성 | 권장 프레임워크 | 이유 |
|------------|---------------|------|
| 복잡한 비즈니스 로직 | Nest.js | 구조화된 아키텍처 |
| 대규모 팀 프로젝트 | Nest.js | 일관된 코드 스타일 |
| 순수 성능 최우선 | Fastify | 2배 빠른 처리 속도 |
| 간단한 API 서버 | Fastify | 가벼운 설정 |
| **토스 앱인토스 (AI 앱)** | **Nest.js** | 구조화 + 확장성 |

### Nest.js 아키텍처 (권장)

```
src/
├── app.module.ts
├── main.ts
│
├── modules/
│   ├── auth/
│   │   ├── auth.module.ts
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   └── dto/
│   │       ├── login.dto.ts
│   │       └── register.dto.ts
│   │
│   ├── resume/
│   │   ├── resume.module.ts
│   │   ├── resume.controller.ts
│   │   ├── resume.service.ts
│   │   ├── entities/
│   │   │   └── resume.entity.ts
│   │   └── dto/
│   │       └── create-resume.dto.ts
│   │
│   └── ai/
│       ├── ai.module.ts
│       └── ai.service.ts (Gemini API 통합)
│
├── common/
│   ├── filters/
│   ├── guards/
│   ├── interceptors/
│   └── decorators/
│
└── config/
    └── database.config.ts
```

### Nest.js 성능 최적화

#### 1. Fastify 어댑터 사용

```typescript
// main.ts
import { NestFactory } from '@nestjs/core';
import { FastifyAdapter, NestFastifyApplication } from '@nestjs/platform-fastify';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create<NestFastifyApplication>(
    AppModule,
    new FastifyAdapter({ logger: true })
  );

  await app.listen(3000, '0.0.0.0');
}
bootstrap();
```

**효과:** Express 대비 2배 빠른 처리 속도

#### 2. 캐싱 전략

```typescript
// resume.service.ts
import { Injectable, CacheInterceptor, UseInterceptors } from '@nestjs/common';
import { CACHE_MANAGER, Cache } from '@nestjs/cache-manager';
import { Inject } from '@nestjs/common';

@Injectable()
export class ResumeService {
  constructor(
    @Inject(CACHE_MANAGER) private cacheManager: Cache,
  ) {}

  @UseInterceptors(CacheInterceptor)
  async getResume(id: string) {
    const cacheKey = `resume:${id}`;
    const cached = await this.cacheManager.get(cacheKey);

    if (cached) {
      return cached;
    }

    const resume = await this.resumeRepository.findOne({ where: { id } });
    await this.cacheManager.set(cacheKey, resume, 600); // 10분 캐싱

    return resume;
  }
}
```

#### 3. 데이터베이스 최적화

```typescript
// resume.service.ts
@Injectable()
export class ResumeService {
  // N+1 문제 해결
  async getResumesWithUser() {
    return this.resumeRepository.find({
      relations: ['user'], // Eager Loading
      select: ['id', 'title', 'createdAt'], // 필요한 필드만 선택
    });
  }

  // 페이지네이션
  async getResumes(page: number, limit: number) {
    const [resumes, total] = await this.resumeRepository.findAndCount({
      skip: (page - 1) * limit,
      take: limit,
      order: { createdAt: 'DESC' },
    });

    return {
      data: resumes,
      total,
      page,
      totalPages: Math.ceil(total / limit),
    };
  }
}
```

---

# 3. 성능 최적화 기법

## 3.1 메모리 최적화

### React Native

```typescript
// 메모리 누수 방지
useEffect(() => {
  const subscription = api.subscribe();

  return () => {
    subscription.unsubscribe(); // 클린업 필수
  };
}, []);

// 대용량 리스트 최적화
import { RecyclerListView } from 'recyclerlistview';

// 이미지 메모리 관리
<FastImage
  source={{ uri: imageUrl }}
  onError={() => {
    // 로드 실패 시 처리
  }}
/>
```

### 메모리 프로파일링

```bash
# React Native
npx react-native-performance-monitor

# Chrome DevTools를 통한 메모리 프로파일링
1. Chrome에서 개발자 도구 열기
2. Performance 탭
3. 메모리 프로파일링 시작
```

---

## 3.2 배터리 최적화

### Android 배터리 최적화

```kotlin
// android/app/src/main/AndroidManifest.xml
<application
  android:usesCleartextTraffic="false"
  android:hardwareAccelerated="true">
  <!-- 배터리 최적화 설정 -->
</application>
```

### 백그라운드 작업 최소화

```typescript
// React Native
import BackgroundTimer from 'react-native-background-timer';

// ❌ 나쁜 예: 지속적인 백그라운드 작업
setInterval(() => {
  fetchData();
}, 1000); // 배터리 소모 심함

// ✅ 좋은 예: 배치 작업
BackgroundTimer.runBackgroundTimer(() => {
  fetchDataBatch(); // 5분마다 한 번
}, 5 * 60 * 1000);
```

---

## 3.3 네트워크 최적화

### API 호출 최적화

```typescript
// 1. 요청 배칭 (Batching)
const batchedRequests = Promise.all([
  api.getUser(),
  api.getResumes(),
  api.getSettings(),
]);

// 2. 디바운싱 (Debouncing)
import { debounce } from 'lodash';

const debouncedSearch = debounce((query) => {
  api.search(query);
}, 300);

// 3. 캐싱
import { QueryClient } from '@tanstack/react-query';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000, // 5분
      cacheTime: 10 * 60 * 1000, // 10분
    },
  },
});
```

### 이미지 압축 및 최적화

```typescript
// React Native: react-native-image-resizer
import ImageResizer from 'react-native-image-resizer';

const compressImage = async (uri: string) => {
  const compressed = await ImageResizer.createResizedImage(
    uri,
    800, // 최대 너비
    800, // 최대 높이
    'JPEG',
    80, // 품질 (0-100)
    0, // 회전 각도
    undefined,
    false,
    { mode: 'contain' }
  );

  return compressed.uri;
};
```

---

# 4. 개발 방법론

## 4.1 MVP 우선 개발 (Lean Startup)

### 단계별 개발 전략

```
Phase 1: MVP (2주)
  ✅ 핵심 기능 1개만 구현
  ✅ 최소한의 UI/UX
  ✅ 토스 로그인 연동
  ✅ 기본 수익화 (AdMob)
  ✅ Firebase 배포

Phase 2: 사용자 피드백 수집 (1주)
  ✅ GA4 이벤트 분석
  ✅ 사용자 인터뷰
  ✅ 기능 개선 우선순위 정리

Phase 3: 고도화 (2주)
  ✅ 핵심 기능 개선
  ✅ 부가 기능 추가
  ✅ UI/UX 개선
  ✅ IAP 통합

Phase 4: 확장 (지속)
  ✅ A/B 테스트
  ✅ 새로운 기능 추가
  ✅ 성능 최적화
```

### MVP 체크리스트

```
[ ] 핵심 가치 제안이 명확한가?
[ ] 2주 내 개발 가능한가?
[ ] 사용자가 즉시 가치를 느낄 수 있는가?
[ ] 수익화 방법이 포함되어 있는가?
[ ] 피드백 수집 방법이 준비되었는가?
```

---

## 4.2 테스트 전략

### 테스트 피라미드

```
         ┌─────────┐
         │   E2E   │  10% (느림, 비용 높음)
         └─────────┘
       ┌─────────────┐
       │ Integration │  20% (중간 속도)
       └─────────────┘
    ┌──────────────────┐
    │   Unit Tests     │  70% (빠름, 비용 낮음)
    └──────────────────┘
```

### Unit Test (Jest)

```typescript
// __tests__/usecases/GenerateResumeUseCase.test.ts
import { GenerateResumeUseCase } from '@/domain/usecases/GenerateResumeUseCase';

describe('GenerateResumeUseCase', () => {
  let useCase: GenerateResumeUseCase;
  let mockRepository: jest.Mocked<IResumeRepository>;

  beforeEach(() => {
    mockRepository = {
      save: jest.fn(),
      findById: jest.fn(),
    };
    useCase = new GenerateResumeUseCase(mockRepository);
  });

  it('should generate resume with AI', async () => {
    const input = { name: '홍길동', experience: '5년' };
    const result = await useCase.execute(input);

    expect(result).toBeDefined();
    expect(result.name).toBe('홍길동');
    expect(mockRepository.save).toHaveBeenCalledTimes(1);
  });
});
```

### Integration Test (React Native Testing Library)

```typescript
// __tests__/screens/ResumeScreen.test.tsx
import { render, fireEvent, waitFor } from '@testing-library/react-native';
import { ResumeScreen } from '@/presentation/screens/ResumeScreen';

describe('ResumeScreen', () => {
  it('should generate resume on button press', async () => {
    const { getByText, getByTestId } = render(<ResumeScreen />);

    const generateButton = getByText('이력서 생성');
    fireEvent.press(generateButton);

    await waitFor(() => {
      expect(getByTestId('resume-result')).toBeTruthy();
    });
  });
});
```

### E2E Test (Detox for React Native / Playwright for Web)

```typescript
// e2e/resume.e2e.ts (Detox)
describe('Resume Generation Flow', () => {
  beforeAll(async () => {
    await device.launchApp();
  });

  it('should generate resume end-to-end', async () => {
    await element(by.id('name-input')).typeText('홍길동');
    await element(by.id('experience-input')).typeText('5년');
    await element(by.id('generate-button')).tap();

    await waitFor(element(by.id('resume-result')))
      .toBeVisible()
      .withTimeout(5000);

    await expect(element(by.id('resume-result'))).toBeVisible();
  });
});
```

---

# 5. 배포 및 CI/CD 전략

## 5.1 React Native CI/CD (GitHub Actions)

```yaml
# .github/workflows/react-native-ci.yml
name: React Native CI/CD

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm test
      - run: npm run lint

  build-android:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '17'
      - run: npm ci
      - run: cd android && ./gradlew assembleRelease
      - uses: actions/upload-artifact@v3
        with:
          name: app-release.apk
          path: android/app/build/outputs/apk/release/app-release.apk

  build-ios:
    needs: test
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: cd ios && pod install
      - run: xcodebuild -workspace ios/App.xcworkspace -scheme App -configuration Release

  deploy:
    needs: [build-android, build-ios]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy to Toss Apps-in-Toss
        run: |
          # 토스 앱인토스 콘솔 업로드 스크립트
          echo "Deploying to Toss Apps-in-Toss..."
```

---

## 5.2 Next.js CI/CD (Vercel)

```yaml
# vercel.json
{
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/next"
    }
  ],
  "env": {
    "NEXT_PUBLIC_API_URL": "@api-url",
    "GEMINI_API_KEY": "@gemini-key"
  },
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        }
      ]
    }
  ]
}
```

**Vercel 배포 (자동화):**
- GitHub 연동 → main 브랜치 push 시 자동 배포
- Preview 배포: PR 생성 시 자동 미리보기 URL 생성

---

# 6. 모니터링 및 운영

## 6.1 성능 모니터링

### Firebase Performance Monitoring

```typescript
// React Native
import perf from '@react-native-firebase/perf';

// 화면 로딩 시간 추적
const trace = await perf().startTrace('resume_generation');
await generateResume();
await trace.stop();

// 네트워크 요청 추적 (자동)
```

### Sentry (에러 추적)

```typescript
// React Native
import * as Sentry from "@sentry/react-native";

Sentry.init({
  dsn: "YOUR_SENTRY_DSN",
  tracesSampleRate: 1.0,
});

// 에러 캡처
try {
  await riskyOperation();
} catch (error) {
  Sentry.captureException(error);
}
```

---

## 6.2 사용자 분석

### GA4 이벤트 트래킹

```typescript
// React Native
import analytics from '@react-native-firebase/analytics';

// 이벤트 로깅
await analytics().logEvent('resume_generated', {
  user_id: userId,
  template: 'modern',
  duration: 1500, // ms
});

// 화면 조회
await analytics().logScreenView({
  screen_name: 'ResumeGenerator',
  screen_class: 'ResumeGeneratorScreen',
});
```

---

# 📋 요약 및 체크리스트

## 개발 시작 전 필수 체크리스트

```
아키텍처:
[ ] Clean Architecture 3-Layer 구조 적용
[ ] MVVM 패턴 또는 ViewModel 분리
[ ] Repository 패턴으로 데이터 계층 추상화

상태 관리:
[ ] Zustand 도입 (클라이언트 상태)
[ ] React Query 도입 (서버 상태)

성능 최적화:
[ ] useMemo/useCallback 적절히 사용
[ ] FlatList 최적화 또는 FlashList 사용
[ ] 이미지 최적화 (FastImage / Next Image)
[ ] useNativeDriver로 애니메이션 최적화

렌더링 전략 (Next.js):
[ ] SSG/ISR/SSR 적절히 선택
[ ] 이미지 최적화 (next/image)
[ ] 폰트 최적화 (next/font)

PWA (해당 시):
[ ] Service Worker 구현
[ ] manifest.json 작성
[ ] 오프라인 지원

백엔드:
[ ] Nest.js 아키텍처 (모듈, 서비스, 컨트롤러 분리)
[ ] Fastify 어댑터 사용 (성능)
[ ] 캐싱 전략 (Redis 또는 메모리)

테스트:
[ ] Unit Test (70%)
[ ] Integration Test (20%)
[ ] E2E Test (10%)

CI/CD:
[ ] GitHub Actions 또는 Vercel 자동 배포
[ ] 환경 변수 관리 (.env)
[ ] 빌드 자동화

모니터링:
[ ] Firebase Performance Monitoring
[ ] Sentry 에러 추적
[ ] GA4 이벤트 트래킹
```

---

**✅ 일반 앱 개발 전략 문서 완성!**

이 문서를 기반으로 토스 앱인토스 플랫폼의 AI 앱을 효율적으로 개발할 수 있습니다.

다음 문서: `gameplans/GAME_DEVELOPMENT_STRATEGY.md` (게임 앱 개발 전략)
