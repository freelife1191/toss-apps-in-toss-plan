# 05. 물리 퍼즐 게임 (Physics Puzzle Games)

> **카테고리**: 물리 퍼즐
> **게임 수**: 10개 (076-085)
> **평균 개발 기간**: 2주
> **평균 ARPU**: ₩533/월
> **수익 잠재력**: 💰💰💰

---

## 📋 카테고리 특징

### 핵심 강점
- ✅ **직관적 물리**: 현실과 유사한 중력/탄성으로 학습 곡선 낮음
- ✅ **창의적 해결**: 하나의 정답이 아닌 다양한 방법 제공
- ✅ **짧은 세션**: 1스테이지 30초~1분으로 틈새 시간 활용
- ✅ **무한 확장**: 절차적 생성으로 무제한 스테이지

### 기술 스택
- **프론트엔드**: React Native + Expo
- **물리 엔진**: Matter.js (필수)
- **게임 엔진**: react-native-game-engine
- **캔버스**: react-native-canvas
- **애니메이션**: React Native Reanimated

### 물리 파라미터 (공통)
```typescript
// Matter.js 설정
const world = {
  gravity: { x: 0, y: 1 }, // 지구 중력
  timing: { timeScale: 1 }  // 실시간
};

// 공통 물리 속성
const physics = {
  restitution: 0.8,  // 탄성 (80% 반발)
  friction: 0.05,     // 마찰
  density: 0.001      // 밀도
};
```

### 수익화 전략
- **광고**: 보상형 중심 (힌트, 슬로우 모션, 자석)
- **IAP**: 힌트 팩, 광고 제거, 프리미엄 스킨
- **평균 광고 시청률**: 50%

---

## 🎮 게임 목록 (10개)

### ⭐ TOP 우선순위

| 번호 | 게임명 | 참고 게임 | ARPU | MAU 10K 월 매출 |
|------|--------|----------|------|---------------|
| **076** | 공 떨어뜨리기: 볼 드롭 | Brain Dots (1억+) | ₩533 | ₩5,330,000 |
| **077** | 다리 건설: 브릿지 빌더 | Bridge Constructor | ~₩550 | ~₩5,500,000 |
| **081** | 그림 그려 구하기 | Draw to Save | ~₩600 | ~₩6,000,000 |

---

### 전체 게임 리스트

| 번호 | 게임명 | 주요 물리 요소 | 개발 기간 |
|------|--------|--------------|-----------|
| 076 | 공 떨어뜨리기: 볼 드롭 | 중력 + 바운스 | 2주 |
| 077 | 다리 건설: 브릿지 빌더 | 구조 역학 | 2주 |
| 078 | 캐논 슈팅: 대포 퍼즐 | 포물선 운동 | 2주 |
| 079 | 줄 묶기: 로프 퍼즐 | 줄 물리 | 2주 |
| 080 | 균형 잡기: 밸런스 게임 | 균형 + 중력 | 2주 |
| 081 | 그림 그려 구하기: 드로우 투 세이브 | 그리기 + 물리 | 2주 |
| 082 | 체인 리액션: 도미노 효과 | 연쇄 반응 | 2주 |
| 083 | 중력 전환: 그래비티 퍼즐 | 중력 조작 | 2주 |
| 084 | 액체 흐름: 플루이드 퍼즐 | 유체 역학 | 3주 |
| 085 | 스프링 점프: 바운싱 볼 | 스프링 + 바운스 | 2주 |

---

## 🚀 개발 우선순위 추천

### Phase 1: Matter.js 기초 (Week 1-4)
1. **076. 공 떨어뜨리기** - 가장 기본적인 물리
2. **080. 균형 잡기** - 회전 + 균형 학습

### Phase 2: 고급 물리 (Week 5-8)
3. **077. 다리 건설** - 구조 역학 (복잡)
4. **081. 그림 그려 구하기** - 사용자 입력 + 물리

### Phase 3: 특수 물리 (Week 9-12)
5. **084. 액체 흐름** - 파티클 시스템 (고급)

---

## 💰 예상 수익 (TOP 3 게임 기준)

### MAU 10,000 기준
```
TOP 3 월 매출: ₩16,830,000
평균 월 매출/게임: ₩5,610,000
서버 비용: ₩0 (로컬 처리)
순이익률: 100%
```

### MAU 50,000 기준
```
TOP 3 월 매출: ₩84,150,000
평균 월 매출/게임: ₩28,050,000
서버 비용: ₩5,000
순이익률: 99.99%
```

---

## 🎯 개발 시 주의사항

### Matter.js 최적화
```typescript
// 1. 물리 업데이트 빈도 조절
Matter.Engine.update(engine, 16.67); // 60fps

// 2. Sleep 모드 활용 (정지된 오브젝트 비활성화)
Matter.Sleeping.set(body, true);

// 3. 바운딩 박스 충돌 감지 (AABB)
const collisions = Matter.Query.collides(bodyA, [bodyB]);
```

### 게임 밸런스
```
권장 클리어율:
- 레벨 1-10: 90% 이상 (쉽게)
- 레벨 11-30: 70-80%
- 레벨 31-60: 50-60%
- 레벨 61-100: 30-40%

평균 도전 횟수: 2-3회
```

### 물리 밸런싱 팁
```typescript
// 너무 쉬움 → 중력/마찰 증가
world.gravity.y = 1.2;
body.friction = 0.1;

// 너무 어려움 → 중력/마찰 감소
world.gravity.y = 0.8;
body.friction = 0.03;

// 슬로우 모션 (보상형 광고 아이템)
world.timing.timeScale = 0.5; // 50% 속도
```

---

## 🔧 공통 컴포넌트 재사용

### Matter.js 공통 설정
```typescript
// PhysicsWorld.ts (공통 사용)
export class PhysicsWorld {
  engine: Matter.Engine;
  world: Matter.World;

  constructor() {
    this.engine = Matter.Engine.create();
    this.world = this.engine.world;
    this.world.gravity.y = 1;
  }

  addBody(body: Matter.Body) {
    Matter.World.add(this.world, body);
  }

  update(deltaTime: number) {
    Matter.Engine.update(this.engine, deltaTime);
  }
}
```

### 076 개발 후 재사용
- **076** 개발 시 PhysicsWorld 구축
- **077-085**는 동일한 Physics 시스템 활용
- 개발 시간 40% 단축

---

## 📊 KPI 목표

### 리텐션
- **D1**: 45%
- **D7**: 25%
- **D30**: 12%

### 수익화
- **광고 시청률**: 50%
- **전환율**: 3%
- **ARPU**: ₩533/월

### 참여도
- **평균 세션 시간**: 8분
- **일일 세션 수**: 4회
- **평균 스테이지 클리어**: 10개/세션

---

## 🎓 Matter.js 학습 자료

- **공식 문서**: https://brm.io/matter-js/
- **예제**: https://brm.io/matter-js/demo/
- **React Native 통합**: react-native-game-engine + Matter.js
- **물리 튜토리얼**: YouTube "Matter.js Tutorial"

---

## 📚 참고 자료

- **TEMPLATE.md**: 기획 문서 템플릿
- **🎯_FINAL_REPORT_100_GAMES.md**: 전체 게임 리포트
- **개발 가이드**: `/development/GAME_DEVELOPMENT_STRATEGY.md`
