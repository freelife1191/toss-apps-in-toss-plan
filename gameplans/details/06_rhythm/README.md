# 06. 타이밍/리듬 게임 (Timing/Rhythm Games)

> **카테고리**: 타이밍/리듬
> **게임 수**: 10개 (086-095)
> **평균 개발 기간**: 2-3주
> **평균 ARPU**: ₩570/월
> **수익 잠재력**: 💰💰💰

---

## 📋 카테고리 특징

### 핵심 강점
- ✅ **높은 중독성**: 리듬에 맞춰 플레이하는 쾌감
- ✅ **반복 플레이**: 완벽한 클리어를 위한 도전
- ✅ **다양한 난이도**: 쉬움~마스터 (폭넓은 타겟)
- ✅ **음악 콘텐츠 확장**: 곡 추가로 무한 확장 가능

### 기술 스택
- **프론트엔드**: React Native + Expo
- **오디오**: expo-av (오디오 재생)
- **타이밍 판정**: 고정밀 타이머 (60fps 필수)
- **애니메이션**: React Native Reanimated
- **음악**: 무료 음원 (저작권 주의)

### 타이밍 판정 시스템
```typescript
// 판정 범위 (ms)
const TIMING = {
  PERFECT: 30,   // ±30ms
  GREAT: 60,     // ±60ms
  GOOD: 100,     // ±100ms
  MISS: Infinity
};

// 점수 배율
const SCORE_MULTIPLIER = {
  PERFECT: 1.0,
  GREAT: 0.8,
  GOOD: 0.5,
  MISS: 0.0
};
```

### 수익화 전략
- **광고**: 보상형 (무료 곡 해금, 재도전)
- **IAP**: 곡 팩, 광고 제거, 스킨
- **평균 광고 시청률**: 50-60%

---

## 🎮 게임 목록 (10개)

### ⭐ TOP 우선순위

| 번호 | 게임명 | 참고 게임 | ARPU | MAU 10K 월 매출 |
|------|--------|----------|------|---------------|
| **086** | 리듬 탭: 비트 마스터 | OSU! | ~₩570 | ~₩5,700,000 |
| **087** | 타일 탭: 피아노 타일 | Piano Tiles (1억+) | ~₩600 | ~₩6,000,000 |
| **089** | 댄스 배틀: 댄스 마스터 | Dancing Line | ~₩650 | ~₩6,500,000 |

---

### 전체 게임 리스트

| 번호 | 게임명 | 조작 방식 | 개발 기간 |
|------|--------|----------|-----------|
| 086 | 리듬 탭: 비트 마스터 | 4방향 탭 | 3주 |
| 087 | 타일 탭: 피아노 타일 | 세로 스크롤 탭 | 2주 |
| 088 | 점프 타이밍: 리듬 점퍼 | 점프 타이밍 | 2주 |
| 089 | 댄스 배틀: 댄스 마스터 | 화살표 방향 | 3주 |
| 090 | 드럼 게임: 드럼 히어로 | 드럼 패드 탭 | 3주 |
| 091 | 슬라이딩 리듬: 스와이프 비트 | 스와이프 | 2주 |
| 092 | 원형 탭: 서큘러 리듬 | 원형 탭 | 2주 |
| 093 | 컬러 비트: 색상 리듬 | 색상 매칭 | 2주 |
| 094 | 공중 곡예: 에어 서커스 | 타이밍 점프 | 2주 |
| 095 | 타이밍 레이싱: 레이스 비트 | 레이싱 + 리듬 | 3주 |

---

## 🚀 개발 우선순위 추천

### Phase 1: 검증된 장르 (Week 1-4)
1. **087. 타일 탭** - Piano Tiles (1억+ 검증)
2. **086. 리듬 탭** - 가장 기본적인 리듬 게임

### Phase 2: 차별화 (Week 5-8)
3. **089. 댄스 배틀** - 소셜 요소 추가
4. **095. 타이밍 레이싱** - 리듬 + 레이싱 융합

---

## 💰 예상 수익 (TOP 3 게임 기준)

### MAU 10,000 기준
```
TOP 3 월 매출: ₩18,200,000
평균 월 매출/게임: ₩6,066,667
서버 비용: ₩0 (로컬 처리)
순이익률: 100%
```

### MAU 50,000 기준
```
TOP 3 월 매출: ₩91,000,000
평균 월 매출/게임: ₩30,333,333
서버 비용: ₩0
순이익률: 100%
```

---

## 🎯 개발 시 주의사항

### 1. 60fps 필수
```typescript
// React Native Reanimated 사용 (네이티브 스레드)
const animatedY = useSharedValue(0);

animatedY.value = withTiming(targetY, {
  duration: 500,
  easing: Easing.linear
});
```

### 2. 음악 저작권
```
⚠️ 주의: 상업적 사용 가능한 음원만 사용

권장 음원:
✅ YouTube Audio Library (무료)
✅ Incompetech (CC BY)
✅ Bensound (무료 라이센스)
✅ 자체 제작 음원

❌ 금지:
- 기존 유명 곡 무단 사용
- 저작권 있는 음원
```

### 3. 타이밍 판정 정확도
```typescript
// 오디오 딜레이 보정
const AUDIO_OFFSET = 50; // ms (기기별 조정 가능)

// 판정 계산
function judgeHit(tapTime: number, noteTime: number): Judgment {
  const diff = Math.abs(tapTime - noteTime + AUDIO_OFFSET);

  if (diff <= TIMING.PERFECT) return 'PERFECT';
  if (diff <= TIMING.GREAT) return 'GREAT';
  if (diff <= TIMING.GOOD) return 'GOOD';
  return 'MISS';
}
```

### 4. 난이도 설계
```
Easy (초보):
- 노트 속도: 느림
- 노트 간격: 넓음
- 판정 범위: 넓음 (±100ms)

Normal (중급):
- 노트 속도: 보통
- 노트 간격: 보통
- 판정 범위: 보통 (±60ms)

Hard (고급):
- 노트 속도: 빠름
- 노트 간격: 좁음
- 판정 범위: 좁음 (±30ms)

Master (마스터):
- 노트 속도: 매우 빠름
- 복잡한 패턴
- 판정 범위: 매우 좁음 (±20ms)
```

---

## 🎵 곡 구성 전략

### 기본 제공 곡 (무료)
- **튜토리얼 곡**: 1곡 (매우 쉬움)
- **무료 곡**: 5곡 (쉬움~보통)
- **광고 시청 곡**: 10곡 (보통~어려움)

### IAP 곡 팩
- **인기 곡 팩**: ₩2,900 (10곡)
- **클래식 팩**: ₩2,900 (10곡)
- **전체 해금**: ₩9,900 (50곡)

### 무료 곡 확장
- **주간 무료 곡**: 매주 1곡 추가
- **이벤트 곡**: 시즌 이벤트 (크리스마스 등)

---

## 📊 KPI 목표

### 리텐션
- **D1**: 40%
- **D7**: 22%
- **D30**: 10%

### 수익화
- **광고 시청률**: 50-60%
- **전환율**: 4%
- **ARPU**: ₩570/월

### 참여도
- **평균 세션 시간**: 10분
- **일일 세션 수**: 3회
- **평균 곡 플레이**: 8곡/세션

---

## 🎓 리듬 게임 설계 가이드

### 노트 배치 알고리즘
```typescript
// BPM 기반 노트 생성
function generateNotes(bpm: number, difficulty: 'easy' | 'normal' | 'hard') {
  const beatInterval = 60000 / bpm; // ms per beat

  const noteInterval = {
    easy: beatInterval,       // 1 beat
    normal: beatInterval / 2, // 1/2 beat
    hard: beatInterval / 4    // 1/4 beat
  }[difficulty];

  const notes = [];
  for (let time = 0; time < songDuration; time += noteInterval) {
    notes.push({
      time,
      lane: randomLane(),
      type: 'tap'
    });
  }

  return notes;
}
```

### 비트맵 에디터 (추후)
- **레벨 에디터**: 곡별 노트 배치
- **자동 생성**: AI 기반 비트맵 생성
- **커뮤니티**: 유저 제작 곡 공유

---

## 📚 참고 자료

- **TEMPLATE.md**: 기획 문서 템플릿
- **🎯_FINAL_REPORT_100_GAMES.md**: 전체 게임 리포트
- **무료 음원**:
  - YouTube Audio Library
  - Incompetech (incompetech.com)
  - Bensound (bensound.com)
- **리듬 게임 참고**:
  - OSU! (PC)
  - Piano Tiles (모바일)
  - Beat Saber (VR)
