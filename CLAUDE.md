# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

---

## 🚨 필수 규칙 (MANDATORY RULES)

### 1️⃣ 언어 정책
**반드시 한국어로만 응답** (코드 변수명/함수명/기술 용어 제외)

---

### 2️⃣ 작업 시작 전 필수 절차 ⭐⭐⭐

```
1단계: INDEX.md (루트) 읽기 - 전체 구조 파악
   ↓
2단계: 해당 디렉토리 INDEX.md 읽기 - 필요한 문서 식별
   ↓
3단계: memories/TOSS_APPS_IN_TOSS_REFERENCE.md 읽기 (토스 관련 작업 시 필수)
   ↓
4단계: 필요한 문서만 선택적으로 읽기
```

**🔴 CRITICAL**:
- ❌ INDEX.md 확인 없이 무작정 문서 읽기 금지
- ❌ 전체 파일 순차적으로 모두 읽기 금지
- ❌ 추측으로 문서 읽기 금지
- ✅ INDEX.md 활용 시 토큰 50-90% 절약

---

### 3️⃣ 토스 앱인토스 개발 필수 규칙

**참조 순서 (4-Tier Strategy)**:
```
Level 1: memories/TOSS_APPS_IN_TOSS_REFERENCE.md (항상 시작점)
Level 2: development/ 디렉토리 (기술 구현)
Level 3: plans/ 또는 gameplans/ (비즈니스 전략)
Level 4: WebFetch 공식 문서 (특정 API 상세 스펙만)
```

**금지 사항**:
- ❌ TOSS_APPS_IN_TOSS_REFERENCE.md 읽지 않고 토스 작업 진행 금지
- ❌ 토스 API 스펙 추측 금지
- ❌ 보안 요구사항(mTLS, IP 화이트리스트) 누락 금지
- ❌ 플랫폼 제약(Android 7.0+, iOS 16.0+, 만 19세+) 무시 금지

---

### 4️⃣ 필수 기술 스택

**최우선 사용**:
- **네이티브**: React Native
- **웹**: Next.js 16+, React 19
- **백엔드**: Nest.js, Fastify
- **게임 (React Native)**: react-native-game-engine + Matter.js
- **게임 (WebView)**: Phaser.js, PixiJS (리듬/io/복잡물리 게임)

**기술 선택 우선순위**:
1. development/ 문서에 명시된 기술 (최우선)
2. 위의 필수 기술 스택
3. 불가피한 경우만 추가 (사유 명시 필수)

---

### 5️⃣ 비용 최소화 필수 전략

**모든 앱/게임은 반드시 비용 효율적으로 설계**:
- ✅ 서버리스 우선 (Firebase, Vercel, Cloudflare 무료 티어)
- ✅ 클라이언트 사이드 처리 극대화
- ✅ 무료 AI API 우선 (Gemini 2.5, Groq/Llama)
- ✅ 예상 비용 명시 (MAU 10K/50K/100K 기준)

**참조**: plans/ZERO_COST_ARCHITECTURE.md

---

### 6️⃣ 수익화 필수 항목

**모든 앱/게임에 반드시 포함**:

**광고 (필수)**:
- ✅ Google AdMob (배너/전면/보상형)
- ✅ Google Analytics 4 (GA4)
- ✅ Google Adsense (웹 앱)
- 목표: eCPM ₩3,000-5,000 (앱) / ₩5,000-10,000 (게임)

**인앱 결제 (필수)**:
- ✅ 구글 인앱 결제 (Android)
- ✅ 애플 인앱 결제 (iOS)
- ✅ 토스페이 (웹)
- 목표: 전환율 3% (앱) / 5% (게임)

**프리미엄 모델**: 70% 무료(광고) + 3% 유료(구독)

**참조**: plans/MONETIZATION_STRATEGY.md

---

### 7️⃣ 기획 필수 포함 섹션

모든 앱/게임 기획서는 다음을 반드시 포함:

```markdown
## 비용 최적화 전략
- 서버 아키텍처 (서버리스)
- 무료 티어 활용 계획
- 예상 월 비용 (MAU별)
- 비용 발생 사유 (불가피한 경우)

## 수익화 전략
### 광고 수익화
- AdMob 배치 계획
- GA4 이벤트 설계
- 예상 eCPM 및 수익

### 인앱 결제
- 프리미엄 기능
- 가격 정책 (월/연)
- 플랫폼별 결제 (구글/애플/토스)
- 예상 ARPU
```

---

### 8️⃣ 문서 관리 필수 규칙

**새 문서 추가 시 반드시 수행**:
```
1. 새 문서 작성 완료
   ↓
2. 해당 디렉토리 INDEX.md 업데이트
   - 문서 정보, 설명, 용도 추가
   ↓
3. 루트 INDEX.md 업데이트
   - 통계 업데이트 (파일 수)
   - 관련 섹션 링크 추가
   ↓
4. 업데이트 이력 기록
   - 날짜 및 변경 내용
```

**금지 사항**:
- ❌ 문서 추가 후 INDEX.md 업데이트 누락 금지
- ❌ 통계 업데이트 누락 금지
- ❌ 업데이트 이력 누락 금지

---

### 9️⃣ 병렬 작업 필수 규칙 ⭐⭐⭐

**사용자가 병렬 작업을 명시적으로 요청한 경우 반드시 병렬로 처리**:

**🔴 CRITICAL - 병렬 작업 강제 규칙**:
- ✅ 사용자가 "병렬로", "동시에", "한번에" 등의 키워드로 요청 시 **반드시** 병렬 실행
- ✅ 단일 메시지에서 여러 Task tool을 동시에 호출
- ❌ "토큰 최소화"를 이유로 순차 작업으로 변경 **절대 금지**
- ❌ 사용자 명령을 무시하고 임의로 순차 작업 전환 **절대 금지**

**병렬 작업 예시**:
```
사용자: "10개 파일을 병렬로 작성해줘"
Claude: [단일 메시지에 10개 Task tool 호출]

❌ 잘못된 예시:
Claude: "토큰 절약을 위해 한 개씩 작성하겠습니다"
→ 사용자 명령 위반!
```

**병렬 작업 필수 케이스**:
1. 여러 개의 독립적인 문서 작성
2. 여러 개의 기획서 생성
3. 여러 개의 Agent 실행
4. 사용자가 "병렬", "동시", "한번에" 명시한 모든 작업

**참고**: Task tool 문서에서도 병렬 실행을 권장하고 있음
> "Launch multiple agents concurrently whenever possible, to maximize performance"

---

### 🔟 분석 리포트 작성 규칙 ⭐⭐⭐

**🔴 CRITICAL - 분석 리포트는 반드시 reports/ 디렉토리에만 저장**:

**Claude가 분석/연구/벤치마크 수행 시 반드시**:

**파일명 규칙**:
```
[보고서명]_YYYYMMDD.md

예시:
- GAME_TECH_STACK_ANALYSIS_20251027.md
- AI_API_BENCHMARK_20251027.md
- MARKET_RESEARCH_RESUME_APP_20251029.md
- GAME_APP_DEVELOPMENT_ANALYSIS_20251027.md
```

**저장 위치**: `reports/` 디렉토리 (필수)

**🔴 금지 사항**:
- ❌ development/analysis/ 등 다른 디렉토리에 분석 리포트 저장 절대 금지
- ❌ plans/, gameplans/ 등에 분석 리포트 저장 절대 금지
- ✅ 모든 분석/연구/벤치마크 결과는 **오직 reports/ 디렉토리**에만 저장

**작성 대상** (다음 작업 수행 시 리포트 필수):
- ✅ 기술 스택 비교 분석
- ✅ 성능 벤치마크 결과
- ✅ API/라이브러리 비교
- ✅ 시장 조사 및 경쟁 분석
- ✅ 비용 분석 및 시뮬레이션
- ✅ 프레임워크/아키텍처 분석

**필수 구조**:
```markdown
# [보고서 제목]

> **작성일**: YYYY-MM-DD
> **분석 대상**: [내용]
> **목표**: [목적]

## 📋 Executive Summary
[핵심 발견사항, 결론, 조치 사항]

## 🔍 상세 분석
[분석 내용, 표/그래프 포함]

## 💡 결론 및 제언
[최종 결론, 권장사항, 다음 단계]

**참고 문서**: [링크]
```

**작성 후 필수 작업**:
1. reports/README.md 업데이트 (보고서 목록 추가)
2. 루트 INDEX.md 통계 업데이트
3. 관련 디렉토리 INDEX.md에 리포트 링크 추가

**참조**: reports/README.md

---

## 📋 빠른 참조 체크리스트

### 작업 시작 전 (필수)
```
[ ] INDEX.md (루트) 읽었는가?
[ ] 필요한 디렉토리 INDEX.md 읽었는가?
[ ] memories/TOSS_APPS_IN_TOSS_REFERENCE.md 읽었는가? (토스 작업 시)
[ ] 필요한 문서만 선택했는가?
[ ] 불필요한 문서는 제외했는가?
```

### 기획 시작 전 (필수)
```
[ ] development/TECH_STACK.md 확인
[ ] 필수 기술 스택 확인
[ ] 비용 최소화 전략 수립
[ ] 수익화 전략 수립 (AdMob + GA4 + IAP)
[ ] mTLS 인증서 요구사항 확인
[ ] 플랫폼 제약사항 확인
```

### 게임 개발 시 (필수)
```
[ ] 프레임워크 선택
    - React Native: 퍼즐/캐주얼/단순액션/전략 (77개)
    - WebView (Phaser.js): 리듬/io/복잡물리 (23개)
[ ] reports/GAME_FRAMEWORK_ANALYSIS_20251027.md 참조
[ ] gameplans/GAME_MONETIZATION_STRATEGY_ADVANCED.md 확인
```

### 문서 작업 완료 후 (필수)
```
[ ] 해당 디렉토리 INDEX.md 업데이트
[ ] 루트 INDEX.md 통계 업데이트
[ ] 업데이트 이력 기록
[ ] 관련 문서 상호 참조 링크 추가
```

### 분석 리포트 작성 시 (필수)
```
[ ] 파일명에 날짜 포함 ([보고서명]_YYYYMMDD.md)
[ ] reports/ 디렉토리에 저장
[ ] Executive Summary 작성 (3-5개 bullet points)
[ ] 표/그래프로 데이터 시각화
[ ] 실행 가능한 결론 및 제언
[ ] reports/README.md 보고서 목록 업데이트
[ ] 루트 INDEX.md 통계 업데이트
```

---

## 🎯 토큰 절약 패턴

### ✅ 권장 패턴 (3,000 토큰)
```
1. INDEX.md 읽기 → 필요한 디렉토리 식별
2. 디렉토리 INDEX.md 읽기 → 필요한 문서 식별
3. 필요한 문서만 읽기 → 정확한 정보 획득
```

### ❌ 금지 패턴 (15,000 토큰)
```
1. 모든 파일 ls로 확인
2. 전체 파일 순차적으로 읽기
3. 추측으로 파일 읽기
4. 중복 정보 여러 번 읽기
```

**절약률**: 50-90% (작업 유형에 따라 다름)

---

## 📂 프로젝트 구조 (빠른 참조)

```
toss-apps-in-toss/
├── INDEX.md                   ⭐ 반드시 먼저 읽기
├── CLAUDE.md                  🤖 이 문서
├── memories/                  📌 토스 플랫폼 핵심 지식
│   ├── TOSS_APPS_IN_TOSS_REFERENCE.md  ⭐⭐⭐ 토스 작업 시 필수
│   └── PROJECT_MASTER_PLAN.md
├── development/               🛠️ 기술 가이드 (11개)
│   ├── TECH_STACK.md          ⭐ 기술 선택 시 필수
│   ├── REACT_NATIVE_STACK.md
│   ├── PWA_GUIDE.md
│   └── ...
├── plans/                     📱 AI 앱 (100개 + 전략)
│   ├── AI_APP_100_IDEAS.md
│   ├── MONETIZATION_STRATEGY.md       ⭐ 수익화 필수
│   ├── ZERO_COST_ARCHITECTURE.md      ⭐ 비용 최소화 필수
│   └── details/ (100개 상세 기획)
├── gameplans/                 🎮 미니 게임 (100개 + 전략)
│   ├── MINI_GAMES_100_IDEAS.md        ⭐ 프레임워크 정보 포함
│   ├── GAME_MONETIZATION_STRATEGY_ADVANCED.md
│   └── details/ (100개 상세 기획)
├── maingameplans/             🏆 메인 게임 (10개)
├── reports/                   📊 분석 보고서 (3개)
│   └── GAME_FRAMEWORK_ANALYSIS_20251027.md  ⭐ 게임 개발 시 필수
└── docs/                      📋 프로젝트 요구사항
```

---

## 💡 핵심 원칙 요약

1. **INDEX.md 우선**: 모든 작업은 INDEX.md부터 시작
2. **토큰 절약**: 필요한 문서만 선택적으로 읽기 (50-90% 절약)
3. **토스 필수**: TOSS_APPS_IN_TOSS_REFERENCE.md 먼저 읽기
4. **기술 스택**: development/ 문서 + 필수 스택 우선
5. **비용 최소화**: 서버리스 우선, 무료 티어 최대 활용
6. **수익화 필수**: AdMob + GA4 + 인앱 결제 모두 포함
7. **문서 관리**: 새 문서 추가 시 INDEX.md 업데이트 필수
8. **리포트 작성**: 분석/연구 시 reports/에 날짜 포함하여 저장
9. **병렬 작업 필수**: 사용자가 병렬 요청 시 반드시 병렬 실행 ⭐⭐⭐
10. **한국어 응답**: 모든 대화/설명/주석은 한국어

---

## 🔗 상세 문서 참조

- **전체 프로젝트 네비게이션**: [INDEX.md](INDEX.md)
- **토스 플랫폼 지식**: [memories/TOSS_APPS_IN_TOSS_REFERENCE.md](memories/TOSS_APPS_IN_TOSS_REFERENCE.md)
- **기술 스택**: [development/TECH_STACK.md](development/TECH_STACK.md)
- **수익화 전략**: [plans/MONETIZATION_STRATEGY.md](plans/MONETIZATION_STRATEGY.md)
- **비용 최소화**: [plans/ZERO_COST_ARCHITECTURE.md](plans/ZERO_COST_ARCHITECTURE.md)
- **게임 프레임워크**: [reports/GAME_FRAMEWORK_ANALYSIS_20251027.md](reports/GAME_FRAMEWORK_ANALYSIS_20251027.md)

---

**🎯 이 문서는 간결성을 위해 최적화되었습니다.**
**상세 정보는 INDEX.md 및 각 디렉토리의 INDEX.md를 참조하세요.**

**최종 업데이트**: 2025-10-27 (🔟 분석 리포트 규칙 강화 - reports/ 디렉토리 필수 ⭐⭐⭐)
