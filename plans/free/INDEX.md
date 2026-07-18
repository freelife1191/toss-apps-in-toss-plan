# 무료/비용 최소화 AI 아키텍처 INDEX

> **카테고리**: 무료/저비용 AI 앱 개발 전략
> **최종 업데이트**: 2025-10-27

---

## 📁 디렉토리 구조

```
plans/free/
├── INDEX.md (이 파일)
├── FREE_ANALYSIS_1.md (OpenRouter vs LiteLLM 분석)
├── QWEN_RESEARCH.md (Qwen/DeepSeek/Groq 저가 LLM 분석)
└── FREE_ANALYSIS_2.md (작업 예정)
```

---

## 📚 문서 목록

| 문서 | 설명 | 주요 내용 | 추가일 |
|------|------|----------|--------|
| **FREE_ANALYSIS_1.md** | OpenRouter vs LiteLLM 비교 분석 | 무료/비용 최소화 AI 아키텍처, OpenRouter vs LiteLLM 장단점, 공통/개별 서버 전략, 최적 사용 사례 | 2025-10-27 |
| **QWEN_RESEARCH.md** | Qwen/DeepSeek/Groq 저가 LLM 분석 | 무료 LLM API 비교, Cerebras 무료 100만 토큰, 오픈소스 로컬 배포, 비용 효율성 분석 | 2025-10-27 |
| **FREE_ANALYSIS_2.md** | (작업 예정) | - | - |

---

## 🎯 핵심 문서 가이드

### FREE_ANALYSIS_1.md (OpenRouter vs LiteLLM 분석)

**언제 읽어야 하나?**
- AI 앱 백엔드 아키텍처 설계 시 (필수)
- LLM 게이트웨이 선택 고민 시
- 서버 비용 최소화 전략 수립 시
- 멀티 모델 라우팅이 필요한 경우

**핵심 내용**:

#### OpenRouter (관리형 서비스)
- **특징**: 50개 제공업체, 300개 모델 즉시 접근
- **비용**: 기본 API 요금 + 5~5.5% 플랫폼 수수료
- **장점**: 인프라 관리 불필요, 즉시 사용, 변동 트래픽 대응
- **추천**: MVP, 스타트업, 월 1,000만 토큰 미만

#### LiteLLM (자체 호스팅)
- **특징**: 오픈소스 LLM 게이트웨이, 100개 모델 지원
- **비용**: 플랫폼 수수료 없음 (인프라 비용 월 $100-400)
- **장점**: 완전한 제어, 데이터 프라이버시, 커스텀 라우팅
- **추천**: 엔터프라이즈, 월 1,000만 토큰 이상, 규제 산업

#### 서버 구성 전략
- **공통 LiteLLM 서버**: Redis 기반 RPM/TPM 공유, 중앙 모니터링, 비용 추적
- **개별 서버**: 완전 격리, 독립 장애, 보안 컴플라이언스 필요 시

**참조 시점**:
- AI 앱 아키텍처 설계 전 필수
- 서버 비용 최소화 전략 수립 시
- LLM API 통합 방법 결정 시

---

### QWEN_RESEARCH.md (Qwen/DeepSeek/Groq 분석)

**언제 읽어야 하나?**
- 무료 LLM API 찾을 때
- GPT-4 대비 저비용 대안 필요 시
- 로컬 LLM 배포 고려 시
- 오픈소스 모델 활용 검토 시

**핵심 내용**:

#### Qwen (치웬) 모델
- **Cerebras Inference**: 일 100만 토큰 무료, 이후 GPT-5 대비 27배 저렴
- **DeepSeek API**: 입력 $0.27/1M 토큰, 출력 $1.1/1M 토큰
- **로컬 배포**: Ollama, LM Studio, Hugging Face (완전 무료)
- **성능**: GPT-4 수준, 코딩/챗/에이전트에 최적

#### 무료/저가 LLM 비교표

| 모델 | 무료 제공처 | 무료 한도 | 오픈소스 | 속도 | 추천 사용 사례 |
|------|------------|----------|---------|------|---------------|
| **Qwen** | Cerebras, Hugging Face, DeepSeek | 일 100만 토큰 | ✅ | 매우 빠름 | 코딩, 챗, 추천 |
| **DeepSeek** | DeepSeek, Hugging Face | 무료 데모 | ✅ | 매우 빠름 | 다목적, GPT 대체 |
| **Groq** | Groq API | 일 100만 토큰 | ❌ | 초고속 | 실시간 챗 |
| **GPT-4** | OpenAI | 없음 (유료) | ❌ | 빠름 | 프리미엄 |

#### 무료/저가 활용 전략
- **프론트엔드**: React Native + 무료 클라우드 API
- **백엔드**: Cloudflare Workers AI, Vercel Edge (무료 티어)
- **로컬**: Ollama, LM Studio (CPU만으로 충분)
- **서버리스**: Cerebras, Together AI (무료/저가 플랜)

**참조 시점**:
- AI 모델 선택 시
- 서버 비용 최소화 필요 시
- 무료 API 한도 확인 시
- 로컬 LLM 배포 검토 시

---

## 🚀 무료/저비용 AI 앱 개발 워크플로우

### Step 1: 아키텍처 전략 선택
```
FREE_ANALYSIS_1.md 읽기
  ↓
OpenRouter vs LiteLLM vs 직접 연동 비교
  ↓
트래픽 규모 및 예산 확인
  ↓
아키텍처 결정 (OpenRouter / LiteLLM / 직접)
```

### Step 2: LLM 모델 선택
```
QWEN_RESEARCH.md 읽기
  ↓
무료/저가 모델 비교 (Qwen, DeepSeek, Groq)
  ↓
사용 사례에 맞는 모델 선택
  ↓
무료 API 한도 확인 및 등록
```

### Step 3: 비용 최소화 아키텍처 설계
```
plans/ZERO_COST_ARCHITECTURE.md 참조
  ↓
서버리스 우선 (Vercel, Cloudflare, Firebase)
  ↓
무료 LLM API 통합 (Cerebras, DeepSeek)
  ↓
클라이언트 사이드 처리 극대화
  ↓
예상 비용 시뮬레이션 (MAU별)
```

### Step 4: 개발 및 배포
```
development/AI_REFERENCE.md 참조
  ↓
LLM API 통합 구현
  ↓
무료 티어 한도 모니터링
  ↓
배포 및 비용 추적
```

---

## 📊 핵심 통계 및 비용 비교

### OpenRouter vs LiteLLM vs 직접 연동 비용

| 항목 | OpenRouter | LiteLLM | 직접 연동 |
|------|-----------|---------|----------|
| **초기 비용** | $0 | $0 (오픈소스) | $0 |
| **월 인프라 비용** | $0 | $100-400 | $0 |
| **플랫폼 수수료** | 5-5.5% | 없음 | 없음 |
| **월 1,000만 토큰 비용** | $1,050-1,055 | $1,100-1,400 | $1,000 |
| **설정 시간** | 몇 분 | 수 시간~일 | 중간 |
| **관리 부담** | 최소 | 높음 | 중간 |
| **추천 규모** | < 1,000만 토큰/월 | > 1,000만 토큰/월 | 모든 규모 |

### 무료 LLM API 한도 비교

| 제공자 | 모델 | 무료 한도 | 속도 | 제한 사항 |
|--------|------|-----------|------|----------|
| **Cerebras** | Qwen3 Coder 480B | 일 100만 토큰 | 2,000 토큰/초 | 비상업용 |
| **Groq** | Llama 3.3, Mixtral | 일 100만 토큰 | 초고속 | API 키 필요 |
| **DeepSeek** | DeepSeek V3 | 무료 데모 | 빠름 | 제한적 |
| **Hugging Face** | Qwen, Llama | 무제한 (로컬) | 중간 | GPU 권장 |
| **Together AI** | 다양 | 크레딧 $25 | 빠름 | 신규 가입 시 |

### 예상 비용 (MAU별)

**시나리오**: AI 챗봇 앱, 사용자당 월 1,000 토큰

| MAU | 월 토큰 | OpenRouter | LiteLLM | Qwen (무료) | DeepSeek |
|-----|---------|-----------|---------|-------------|----------|
| **1,000** | 100만 | $105 | $110 | $0 | $2.7 |
| **10,000** | 1,000만 | $1,055 | $1,100-1,400 | $0 | $27 |
| **50,000** | 5,000만 | $5,275 | $5,000-5,400 | $135 | $135 |
| **100,000** | 1억 | $10,550 | $10,000-10,400 | $270 | $270 |

**💡 최적 전략**:
- **MAU < 10,000**: Cerebras 무료 (Qwen3) + 초과분만 DeepSeek
- **MAU 10,000-50,000**: DeepSeek 저가 API + OpenRouter 백업
- **MAU > 50,000**: LiteLLM 자체 호스팅 + 멀티 모델 라우팅

---

## 🎯 필수 체크리스트

### AI 앱 아키텍처 설계 시
- [ ] FREE_ANALYSIS_1.md 읽고 OpenRouter vs LiteLLM 비교 완료
- [ ] QWEN_RESEARCH.md 읽고 무료 LLM API 확인 완료
- [ ] 예상 MAU 및 월 토큰 사용량 추정
- [ ] 비용 시뮬레이션 (OpenRouter vs LiteLLM vs 무료 API)
- [ ] 무료 API 한도 내에서 운영 가능 여부 확인
- [ ] Cerebras, DeepSeek, Groq 등 무료 API 키 등록
- [ ] plans/ZERO_COST_ARCHITECTURE.md로 서버리스 구성
- [ ] 무료 티어 한도 모니터링 시스템 구축

---

## 🔗 관련 문서

### 필수 참조
- `plans/ZERO_COST_ARCHITECTURE.md` - 제로 비용 아키텍처 전략
- `development/AI_REFERENCE.md` - AI API 통합 가이드
- `development/TECH_STACK.md` - 기술 스택 선택
- `memories/TOSS_APPS_IN_TOSS_REFERENCE.md` - 토스 플랫폼 핵심 지식

### 참고
- `plans/MONETIZATION_STRATEGY.md` - 수익화 전략
- `reports/AI_API_BENCHMARK_20251027.md` - AI API 성능 벤치마크
- `development/DEPLOY_STACK.md` - 배포 전략

---

## 💡 핵심 원칙

### 1️⃣ 무료 API 우선 활용
- Cerebras (Qwen3): 일 100만 토큰 무료
- Groq: 일 100만 토큰 무료
- Hugging Face: 로컬 배포 완전 무료
- Google AI Studio (Gemini): 60 RPM 무료

### 2️⃣ 서버리스 아키텍처
- Vercel Edge Functions (무료 티어)
- Cloudflare Workers AI (무료 10만 요청/일)
- Firebase Functions (무료 200만 호출/월)

### 3️⃣ 클라이언트 사이드 처리 (2025 트렌드)
- 간단한 AI 작업은 브라우저/앱에서 직접 처리
- WebAssembly + ONNX (WebGPU 가속)
- TensorFlow.js (실시간 비전 AI)
- 서버 호출 최소화

### 4️⃣ 무료 한도 모니터링
- 일일 토큰 사용량 추적
- 무료 한도 80% 도달 시 알림
- 자동 모델 전환 (무료 → 저가)

### 5️⃣ 비용 효율적 확장
- MAU 10,000 미만: 100% 무료 API
- MAU 10,000-50,000: OpenRouter (무료 + 저가 혼합)
- MAU 50,000 이상: OpenRouter (LiteLLM은 공개 서비스 환경에서 불필요)

---

## 🚨 중요: LiteLLM 자체 호스팅 불필요

**토스 앱인토스 AI 앱 개발 환경**에서는 **LiteLLM 자체 호스팅이 불필요**합니다:

- ❌ **격리된 내부망 환경 아님**: 공개 서비스이므로 데이터 프라이버시 우려 낮음
- ❌ **초기 트래픽 낮음**: MAU < 10K에서는 무료 API로 충분
- ❌ **인프라 관리 부담**: 서버리스 우선 전략과 상충
- ✅ **OpenRouter 권장**: 5% 수수료만으로 300개 모델 즉시 사용, 인프라 관리 불필요

**참조**: `plans/AI_APP_PROGRESSIVE_ARCHITECTURE_STRATEGY.md` (단계별 고도화 전략)

---

## 📝 다음 단계

### 즉시 작업
1. **무료 API 등록**
   - Google AI Studio (Gemini 2.5 Flash)
   - Cerebras (Qwen3 Coder) 무료 계정
   - Groq (Llama 3.3) API 키
   - DeepSeek 데모 계정
   - Hugging Face 계정

2. **아키텍처 POC**
   - Vercel + Gemini API 연동 테스트
   - 클라이언트 사이드 AI (WebAssembly + ONNX) 검증
   - 일일 토큰 모니터링 시스템 구축
   - 무료 한도 초과 시 자동 전환 로직

3. **비용 최적화**
   - 클라이언트 사이드 캐싱
   - API 호출 최소화 전략
   - 무료 티어 최대 활용
   - WebGPU 기반 온디바이스 AI 검토

---

## 📚 업데이트 이력

| 날짜 | 내용 |
|------|------|
| 2025-10-27 | plans/free/ 디렉토리 생성 및 INDEX.md 작성 |
| 2025-10-27 | FREE_ANALYSIS_1.md 추가 (OpenRouter vs LiteLLM 분석) |
| 2025-10-27 | QWEN_RESEARCH.md 추가 (무료/저가 LLM 분석) |
| 2025-10-27 | LiteLLM 불필요 근거 추가, 클라이언트 사이드 AI 트렌드 반영 |

---

**END OF INDEX**
