# GACHA 게임 시장 분석 디렉토리

> **카테고리**: GACHA 게임 시장 조사 및 분석
> **목적**: 국내외 성공 사례 분석을 통한 실전 검증된 가챠 시스템 이해
> **최종 업데이트**: 2025-10-27

---

## 📋 디렉토리 구조

```
analysis/
├── INDEX.md (이 파일)
├── GACHA_PERPLXITY_ANALYSIS_1.md
└── GACHA_PERPLXITY_ANALYSIS_2.md
```

---

## 📚 문서 목록

### 시장 분석 문서 (Perplexity 리서치)

| 문서 | 설명 | 주요 내용 | 추가일 |
|------|------|----------|--------|
| **GACHA_PERPLXITY_ANALYSIS_1.md** | 리니지 라이크 가챠 MMORPG 분석 | 리니지2M 등 한국형 가챠 게임 시스템 분석, 6단계 등급 체계, 합성/강화/진화 시스템, 컴플리트 가챠 구조 | 2025-10-27 |
| **GACHA_PERPLXITY_ANALYSIS_2.md** | 글로벌 가챠 게임 시스템 완전 분석 | 원신/FGO 등 글로벌 가챠 게임 확률 체계, Pity 시스템 구현 방법, 서버 구조, 코드 예제 포함 | 2025-10-27 |

---

## 🎯 문서별 상세 가이드

### GACHA_PERPLXITY_ANALYSIS_1.md (리니지 라이크)

**언제 읽어야 하나?**
- 한국형 가챠 MMORPG 시스템을 이해하고 싶을 때
- 리니지2M, 검은사막 모바일 등의 시스템 분석 시
- 등급 체계 및 강화/합성 시스템 설계 참고 시

**핵심 내용**:
- **6단계 등급 체계**: 일반(회색) → 고급(초록) → 희귀(파랑) → 영웅(보라) → 전설(빨강) → 신화(금색)
- **컴플리트 가챠**: 뽑은 결과물을 조합/컬렉션으로 완성시켜야 진정한 보상
- **합성 시스템**: 동일 등급 여러 개 조합하여 상위 등급 시도 (낮은 성공률)
- **제련 시스템**: 부옵션 재설정(리롤), 특정 재료 소모
- **진화/각성 시스템**: 최대 레벨 달성 후 진화석으로 상위 단계 상승
- **BF Skinner Box 메커니즘**: 도박형 강화 심리 자극

**활용 시점**:
- 리니지 라이크 게임 개발 시
- 한국 시장 특화 시스템 도입 시
- 합성/제련/진화 시스템 설계 시

**주의 사항**:
- ⚠️ 일본 진출 시: 컴플리트 가챠 금지 (景品表示法)
- ⚠️ 과도한 BF Skinner Box는 유저 이탈 유발 가능
- ⚠️ 합성 실패 시 재료 소실은 신중하게 설계

---

### GACHA_PERPLXITY_ANALYSIS_2.md (글로벌 가챠)

**언제 읽어야 하나?**
- 원신, FGO 등 글로벌 가챠 게임의 시스템을 이해하고 싶을 때
- Pity 시스템을 기술적으로 구현해야 할 때
- 서버-클라이언트 가챠 구조 설계 시
- 가챠 확률 체계 및 코드 구현 참고 시

**핵심 내용**:
- **확률 체계**: 일반(50-70%) → 고급(20-30%) → 영웅(10-15%) → 전설(3-5%) → 신화(0.5-2%)
- **구간 확률(Weighted Random)** 구현 방법 (코드 예제 포함)
- **Soft Pity**: 70회 이후 확률 점진 상승 (70회 1.5% → 75회 3% → 80회 6%)
- **Hard Pity**: 80-90회 천장에서 최고 등급 확정 지급
- **서버-클라이언트 구조**: 서버에서 먼저 결정 → 클라이언트 연출
- **F2P 밸런스**: F2P(70-80%), Minnow(15-20%), Dolphin(3-7%), Whale(1-3%)
- **법적 규제**: 한국(확률 공개 필수), 중국(천장 필수), 일본(1% 규칙)
- **Live Ops 전략**: PLC 설계, 이벤트 캘린더
- **Python 코드 예제**: Pity 확률 보정 구현

**활용 시점**:
- 가챠 시스템 기술 구현 시
- Pity 알고리즘 설계 시
- 글로벌 시장 타겟 시
- F2P 밸런스 최적화 시
- 법적 컴플라이언스 준수 시

**주요 코드 예제**:
```python
# Soft Pity 확률 보정
def calculate_pity_rate(pull_count, base_rate=0.006):
    if pull_count >= 70:
        bonus = (pull_count - 70) * 0.06
        return min(base_rate + bonus, 1.0)
    return base_rate
```

**법적 규제 요약**:
- **한국**: 확률 공개 의무 (게임산업진흥법 제32조의3)
- **중국**: 천장 300회 이내 필수 (网络游戏管理办法)
- **일본**: 컴플리트 가챠 금지, 1% 규칙 (업계 자율)
- **EU**: GDPR 준수, Loot Box 규제 검토 중

---

## 🔄 두 문서의 관계

```
GACHA_PERPLXITY_ANALYSIS_1.md (한국형)
  ↓
[등급 체계, 합성/제련/진화 시스템 이해]
  ↓
GACHA_PERPLXITY_ANALYSIS_2.md (글로벌)
  ↓
[Pity 시스템, 확률 구현, 법적 규제 이해]
  ↓
gachagames/GACHA_GAME_STRATEGY.md
  ↓
[두 시스템을 통합한 종합 전략]
```

---

## 🚀 GACHA 게임 개발 워크플로우

### Step 1: 시장 분석 및 전략 이해
```
analysis/GACHA_PERPLXITY_ANALYSIS_2.md 읽기 (글로벌 표준)
  ↓
analysis/GACHA_PERPLXITY_ANALYSIS_1.md 읽기 (한국형)
  ↓
gachagames/GACHA_GAME_STRATEGY.md 읽기 (통합 전략)
  ↓
Pity 시스템 이해 (Soft + Hard + 천장 이월)
  ↓
수익화 모델 파악 (가챠 + 배틀패스 + 광고)
  ↓
토스 플랫폼 제약사항 확인
```

### Step 2: 시스템 선택
```
게임 타겟 시장 결정
  ↓
한국 중심 → ANALYSIS_1 한국형 시스템 도입
글로벌 중심 → ANALYSIS_2 글로벌 표준 도입
혼합형 → 두 시스템 조합 (GACHA_GAME_STRATEGY.md 참고)
```

### Step 3: 법적 검토
```
진출 예정 국가 확인
  ↓
ANALYSIS_2의 법적 규제 섹션 참고
  ↓
컴플라이언스 체크리스트 작성
  ↓
필요 시 법무팀 검토 의뢰
```

---

## 📊 시장 분석 핵심 통계

### 글로벌 시장 (ANALYSIS_2 출처)
- **시장 규모**: $200억 (₩23조, 2025년 예상)
- **성장률**: 연평균 7.5%
- **트렌드**: 가챠 비중 감소 (51% → 42%), 시즌패스 증가 (54%)

### 성공 사례 매출 (ANALYSIS_2 출처)
- **붕괴: 스타레일**: $67M/월 (₩870억)
- **Love and Deepspace**: $62.5M/월 (₩810억)
- **원신**: $45.3M/월 (₩590억)

### 한국 시장 특징 (ANALYSIS_1 출처)
- **대표 게임**: 리니지2M, 검은사막 모바일
- **비즈니스 모델**: 리니지 라이크 BM (모든 시스템을 확률 자산화)
- **시장 지배**: 한국 모바일 게임 매출 상위권 독식

---

## 🎯 필수 체크리스트

### GACHA 게임 기획 전 필수 확인 사항
- [ ] GACHA_PERPLXITY_ANALYSIS_2.md 읽기 (글로벌 표준 이해)
- [ ] GACHA_PERPLXITY_ANALYSIS_1.md 읽기 (한국형 시스템 이해)
- [ ] 타겟 시장 결정 (한국/글로벌/혼합)
- [ ] 법적 규제 확인 (진출 예정 국가)
- [ ] Pity 시스템 설계 (Soft + Hard + 천장 이월)
- [ ] F2P 밸런스 전략 수립 (F2P/Minnow/Dolphin/Whale)
- [ ] 컴플라이언스 체크리스트 작성

### 기술 구현 전 필수 확인 사항
- [ ] 구간 확률(Weighted Random) 구현 방법 이해
- [ ] 서버-클라이언트 아키텍처 이해
- [ ] Pity 카운터 이월 로직 이해
- [ ] 확률 공개 UI 설계 (한국 법규 준수)

---

## 🔗 관련 문서

### 상위 문서
- `gachagames/INDEX.md` - GACHA 게임 기획 전체 인덱스
- `gachagames/GACHA_GAME_STRATEGY.md` - 통합 전략 문서

### 연계 문서
- `gachagames/GACHA_GAMES_10_IDEAS.md` - 10개 게임 아이디어
- `gachagames/DETAILED_SPEC_TEMPLATE.md` - 상세 기획서 템플릿

### 참조 문서
- `memories/TOSS_APPS_IN_TOSS_REFERENCE.md` - 토스 플랫폼 핵심 지식
- `plans/MONETIZATION_STRATEGY.md` - 수익화 전략
- `plans/ZERO_COST_ARCHITECTURE.md` - 비용 최소화 아키텍처

---

## 💡 활용 팁

### 1. 순차적 읽기 권장
```
1단계: ANALYSIS_2 (글로벌 표준) → 기본 이해
2단계: ANALYSIS_1 (한국형) → 심화 이해
3단계: GACHA_GAME_STRATEGY.md → 통합 전략
```

### 2. 선택적 읽기
**글로벌 시장만 타겟**:
- ANALYSIS_2만 집중 읽기
- 법적 규제 섹션 필독

**한국 시장만 타겟**:
- ANALYSIS_1 집중 읽기
- 한국 법규 (확률 공개) 필독

### 3. 코드 구현 시
**ANALYSIS_2의 코드 예제 활용**:
- Weighted Random 구현
- Pity 확률 보정 로직
- 서버-클라이언트 구조

**ANALYSIS_1의 시스템 참고**:
- 합성/제련/진화 로직 설계
- 등급 체계 데이터 모델

---

## 📅 업데이트 이력

| 날짜 | 내용 |
|------|------|
| 2025-10-27 | analysis/ 디렉토리 생성 |
| 2025-10-27 | GACHA_PERPLXITY_ANALYSIS_1.md, GACHA_PERPLXITY_ANALYSIS_2.md gachagames/에서 이동 |
| 2025-10-27 | analysis/INDEX.md 생성 (이 문서) |

---

**END OF INDEX**
