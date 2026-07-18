# 토스 앱인토스 게임 앱 개발 전략

> **작성일**: 2025-10-27
> **목표**: React Native 기반 미니게임의 최적화된 개발 방법, 아키텍처, 60fps 성능 유지 기법
> **적용 대상**: 토스 앱인토스 플랫폼의 미니게임 (퍼즐, 액션, 캐주얼, io 게임 등)

---

## 🎯 문서 개요

이 문서는 토스 앱인토스 플랫폼에서 **게임 앱(미니게임)**을 개발할 때 적용해야 할 베스트 프랙티스를 정리합니다.

### 게임 앱 특징
- ✅ **60fps 유지 필수**: 부드러운 게임플레이
- ✅ **실시간 상호작용**: 터치, 드래그, 물리 시뮬레이션
- ✅ **메모리 최적화**: 게임 오브젝트 관리
- ✅ **배터리 효율**: 모바일 환경 고려

### 목표 KPI
- 60fps 유지율: 95% 이상
- 프레임 드롭: 16ms 이하 (각 프레임)
- 메모리 사용량: 150MB 이하 (Android), 200MB 이하 (iOS)
- 배터리 소모: 1시간 플레이 시 10% 이하

---

## 📚 개발 리소스 참조

> **⭐ 게임 개발 필수 리소스**: [development/APP_DEVELOPMENT_TIPS.md](../development/APP_DEVELOPMENT_TIPS.md)
>
> 미니게임 개발에 필요한 전체 리소스를 확인하세요:
> - **섹션 1**: 디자인 리소스 출처 (Flaticon, Icons8, Freepik 등)
> - **섹션 2**: React Native UI 라이브러리
> - **섹션 4**: 게임 개발 리소스 ⭐⭐⭐
>   - 2D 게임 엔진 (react-native-game-engine, Phaser.js)
>   - 그래픽 에셋 (Unity Asset Store, Kenney.nl, OpenGameArt)
>   - 사운드 에셋 (Pixabay, Adobe Audition, Freesound)
>   - 리소스 최적화 전략
> - **섹션 5**: 2025년 UI/UX 트렌드
> - **섹션 6**: 성능 최적화 기법 (React 렌더링, 이미지, 리스트)
> - **섹션 7**: CI/CD 자동화

---

## 📚 목차

1. [게임 아키텍처 패턴](#1-게임-아키텍처-패턴)
2. [React Native 게임 개발 환경](#2-react-native-게임-개발-환경)
3. [60fps 성능 유지 기법](#3-60fps-성능-유지-기법)
4. [물리 엔진 및 애니메이션](#4-물리-엔진-및-애니메이션)
5. [게임 루프 최적화](#5-게임-루프-최적화)
6. [메모리 및 배터리 최적화](#6-메모리-및-배터리-최적화)
7. [게임 상태 관리](#7-게임-상태-관리)
8. [테스트 및 프로파일링](#8-테스트-및-프로파일링)

---

# 1. 게임 아키텍처 패턴

## 1.1 ECS (Entity Component System) vs GameObject 패턴

### GameObject 패턴 (권장 - 간단한 게임)

```
게임 오브젝트
  ├── Transform (위치, 회전, 스케일)
  ├── Renderer (렌더링)
  ├── Collider (충돌)
  └── Behavior (행동)
```

**적용 대상:**
- ✅ 핀 뽑기
- ✅ 물 정렬
- ✅ 주차 탈출
- ✅ 케이크 키우기

**예시 코드:**

```typescript
// src/game/GameObject.ts
export abstract class GameObject {
  id: string;
  position: { x: number; y: number };
  rotation: number;
  scale: { x: number; y: number };
  active: boolean;

  constructor() {
    this.id = Math.random().toString(36);
    this.position = { x: 0, y: 0 };
    this.rotation = 0;
    this.scale = { x: 1, y: 1 };
    this.active = true;
  }

  abstract update(deltaTime: number): void;
  abstract render(context: CanvasRenderingContext2D): void;

  destroy() {
    this.active = false;
  }
}

// 예시: 핀 오브젝트
export class Pin extends GameObject {
  isPulled: boolean = false;

  update(deltaTime: number) {
    if (this.isPulled) {
      // 핀이 뽑혔을 때 로직
    }
  }

  render(context: CanvasRenderingContext2D) {
    if (!this.active) return;

    // 핀 렌더링 로직
    context.fillRect(
      this.position.x,
      this.position.y,
      10,
      50
    );
  }

  pull() {
    this.isPulled = true;
    // 물리 시뮬레이션 시작
  }
}
```

### ECS 패턴 (고급 - 복잡한 게임)

```
Entity (ID만 가짐)
  ↓
Components (데이터만 가짐)
  - PositionComponent
  - VelocityComponent
  - SpriteComponent
  - ColliderComponent
  ↓
Systems (로직만 가짐)
  - MovementSystem
  - RenderSystem
  - CollisionSystem
```

**적용 대상:**
- ✅ 화살 슈팅 (애로우 러너)
- ✅ 지렁이 성장 (io 게임)
- ✅ 타워 디펜스
- ✅ 달리기 게임

**예시 코드:**

```typescript
// src/game/ecs/Entity.ts
export class Entity {
  id: string;
  components: Map<string, Component> = new Map();

  addComponent<T extends Component>(component: T): T {
    this.components.set(component.constructor.name, component);
    return component;
  }

  getComponent<T extends Component>(type: new () => T): T | undefined {
    return this.components.get(type.name) as T;
  }
}

// src/game/ecs/components/PositionComponent.ts
export class PositionComponent {
  x: number = 0;
  y: number = 0;
}

// src/game/ecs/components/VelocityComponent.ts
export class VelocityComponent {
  vx: number = 0;
  vy: number = 0;
}

// src/game/ecs/systems/MovementSystem.ts
export class MovementSystem {
  update(entities: Entity[], deltaTime: number) {
    entities.forEach(entity => {
      const position = entity.getComponent(PositionComponent);
      const velocity = entity.getComponent(VelocityComponent);

      if (position && velocity) {
        position.x += velocity.vx * deltaTime;
        position.y += velocity.vy * deltaTime;
      }
    });
  }
}
```

---

## 1.2 게임 프로젝트 구조

```
src/
├── game/                    # 게임 코어
│   ├── core/
│   │   ├── GameEngine.ts   # 게임 엔진
│   │   ├── GameLoop.ts     # 게임 루프
│   │   └── Scene.ts        # 씬 관리
│   │
│   ├── objects/            # 게임 오브젝트 (GameObject 패턴)
│   │   ├── GameObject.ts
│   │   ├── Pin.ts
│   │   ├── Hero.ts
│   │   └── Enemy.ts
│   │
│   ├── ecs/                # ECS 패턴 (선택)
│   │   ├── Entity.ts
│   │   ├── components/
│   │   │   ├── PositionComponent.ts
│   │   │   └── VelocityComponent.ts
│   │   └── systems/
│   │       ├── MovementSystem.ts
│   │       └── RenderSystem.ts
│   │
│   ├── physics/            # 물리 엔진 통합
│   │   ├── PhysicsWorld.ts
│   │   └── Collider.ts
│   │
│   ├── managers/           # 게임 매니저
│   │   ├── LevelManager.ts
│   │   ├── ScoreManager.ts
│   │   └── SoundManager.ts
│   │
│   └── utils/
│       ├── ObjectPool.ts   # 오브젝트 풀링
│       └── Math.ts
│
├── presentation/           # UI Layer
│   ├── screens/
│   │   ├── GameScreen.tsx
│   │   ├── MenuScreen.tsx
│   │   └── ResultScreen.tsx
│   │
│   ├── components/
│   │   ├── GameCanvas.tsx
│   │   └── HUD.tsx         # 점수, 시간 등
│   │
│   └── hooks/
│       └── useGameController.ts
│
├── domain/                 # 비즈니스 로직
│   ├── usecases/
│   │   ├── StartGameUseCase.ts
│   │   └── SaveScoreUseCase.ts
│   │
│   └── entities/
│       ├── Level.ts
│       └── Player.ts
│
└── data/                   # 데이터 계층
    ├── repositories/
    └── api/
```

---

# 2. React Native 게임 개발 환경

## 2.1 필수 라이브러리

```json
{
  "dependencies": {
    "react-native": "latest",
    "expo": "~50.0.0",

    // 게임 엔진
    "react-native-game-engine": "^2.1.0",
    "react-native-canvas": "^0.1.38",

    // 물리 엔진
    "matter-js": "^0.19.0",

    // 애니메이션
    "react-native-reanimated": "^3.6.0",
    "react-native-gesture-handler": "^2.14.0",

    // 사운드
    "expo-av": "~13.10.0",

    // 햅틱
    "expo-haptics": "~12.8.0",

    // 상태 관리
    "zustand": "^4.4.0"
  }
}
```

---

## 2.2 react-native-game-engine 설정

```typescript
// src/presentation/screens/GameScreen.tsx
import { GameEngine } from 'react-native-game-engine';
import { useRef } from 'react';

export function GameScreen() {
  const gameEngineRef = useRef<GameEngine>(null);

  const [entities, setEntities] = useState({
    hero: {
      position: { x: 100, y: 100 },
      renderer: HeroRenderer,
    },
    enemy: {
      position: { x: 300, y: 300 },
      renderer: EnemyRenderer,
    },
  });

  const systems = [
    PhysicsSystem,
    CollisionSystem,
    RenderSystem,
  ];

  return (
    <GameEngine
      ref={gameEngineRef}
      style={{ flex: 1 }}
      entities={entities}
      systems={systems}
      running={true}
      onEvent={(e) => {
        if (e.type === 'game-over') {
          // 게임 오버 처리
        }
      }}
    />
  );
}
```

---

# 3. 60fps 성능 유지 기법

## 3.1 프레임 드롭 이해

> "렌더링을 부드럽게 60fps로 하려면 각 프레임은 16ms 이내에서 렌더링이 완료되어야 합니다." - 웹 검색 결과

```
60fps 유지 조건:
1프레임 = 1000ms / 60 = 16.67ms

프레임 드롭 발생 조건:
- JavaScript 스레드 응답 > 16ms
- 과도한 렌더링 연산
- 메모리 부족
```

---

## 3.2 JavaScript 스레드 최적화

### 1. 불필요한 리렌더링 방지 (필수!)

```typescript
// ❌ 나쁜 예: 매 프레임마다 리렌더링
function GameCanvas({ entities }) {
  return (
    <View>
      {entities.map(entity => (
        <Entity key={entity.id} data={entity} />
      ))}
    </View>
  );
}

// ✅ 좋은 예: React.memo로 불필요한 리렌더링 차단
const Entity = React.memo(({ data }) => {
  return <View>{/* 렌더링 */}</View>;
}, (prevProps, nextProps) => {
  // 위치가 변경되지 않으면 리렌더링 안 함
  return prevProps.data.position === nextProps.data.position;
});
```

### 2. 오브젝트 풀링 (Object Pooling)

```typescript
// src/game/utils/ObjectPool.ts
export class ObjectPool<T> {
  private pool: T[] = [];
  private createFn: () => T;
  private resetFn: (obj: T) => void;

  constructor(
    createFn: () => T,
    resetFn: (obj: T) => void,
    initialSize: number = 10
  ) {
    this.createFn = createFn;
    this.resetFn = resetFn;

    // 초기 풀 생성
    for (let i = 0; i < initialSize; i++) {
      this.pool.push(createFn());
    }
  }

  get(): T {
    if (this.pool.length > 0) {
      return this.pool.pop()!;
    }
    return this.createFn(); // 풀이 비었으면 새로 생성
  }

  release(obj: T): void {
    this.resetFn(obj);
    this.pool.push(obj);
  }
}

// 사용 예시: 총알 풀링
const bulletPool = new ObjectPool(
  () => new Bullet(), // 생성 함수
  (bullet) => {        // 리셋 함수
    bullet.active = false;
    bullet.position = { x: 0, y: 0 };
  },
  50 // 초기 50개 생성
);

// 총알 발사
const bullet = bulletPool.get();
bullet.fire(playerPosition);

// 총알 제거
bulletPool.release(bullet);
```

**효과:**
- ✅ GC(Garbage Collection) 부담 감소
- ✅ 메모리 할당/해제 오버헤드 제거
- ✅ 프레임 드롭 방지

---

## 3.3 네이티브 스레드 활용

### useNativeDriver 사용 (필수!)

```typescript
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withTiming,
  withRepeat,
} from 'react-native-reanimated';

function AnimatedEnemy() {
  const translateX = useSharedValue(0);

  // 네이티브 스레드에서 실행되는 애니메이션
  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ translateX: translateX.value }],
  }));

  useEffect(() => {
    // 좌우로 반복 이동 (네이티브 스레드에서 실행)
    translateX.value = withRepeat(
      withTiming(100, { duration: 1000 }),
      -1, // 무한 반복
      true // 왕복
    );
  }, []);

  return (
    <Animated.Image
      source={enemySprite}
      style={[styles.enemy, animatedStyle]}
    />
  );
}
```

**효과:**
- ✅ JavaScript 스레드 부담 제거
- ✅ 60fps 보장
- ✅ UI 스레드에서 직접 실행

---

# 4. 물리 엔진 및 애니메이션

## 4.1 Matter.js 통합

### 물리 월드 설정

```typescript
// src/game/physics/PhysicsWorld.ts
import Matter from 'matter-js';

export class PhysicsWorld {
  engine: Matter.Engine;
  world: Matter.World;

  constructor() {
    this.engine = Matter.Engine.create();
    this.world = this.engine.world;

    // 중력 설정 (핀뽑기, 주차탈출 등)
    this.world.gravity.y = 1; // 기본 1
  }

  addBody(body: Matter.Body): void {
    Matter.World.add(this.world, body);
  }

  removeBody(body: Matter.Body): void {
    Matter.World.remove(this.world, body);
  }

  update(deltaTime: number): void {
    Matter.Engine.update(this.engine, deltaTime);
  }

  // 충돌 감지
  onCollision(callback: (pairs: Matter.IPair[]) => void): void {
    Matter.Events.on(this.engine, 'collisionStart', (event) => {
      callback(event.pairs);
    });
  }
}
```

### 게임 오브젝트에 물리 적용

```typescript
// src/game/objects/Hero.ts
import Matter from 'matter-js';

export class Hero extends GameObject {
  body: Matter.Body;

  constructor(physicsWorld: PhysicsWorld) {
    super();

    // 물리 바디 생성 (원형)
    this.body = Matter.Bodies.circle(
      this.position.x,
      this.position.y,
      20, // 반지름
      {
        restitution: 0.8, // 탄성 (0-1)
        friction: 0.1,    // 마찰
        density: 0.001,   // 밀도
      }
    );

    physicsWorld.addBody(this.body);
  }

  update(deltaTime: number) {
    // 물리 시뮬레이션 결과를 게임 오브젝트에 동기화
    this.position.x = this.body.position.x;
    this.position.y = this.body.position.y;
    this.rotation = this.body.angle;
  }

  applyForce(force: { x: number; y: number }) {
    Matter.Body.applyForce(
      this.body,
      this.body.position,
      force
    );
  }
}
```

### 핀뽑기 게임 예시

```typescript
// src/game/PinPullGame.ts
export class PinPullGame {
  physicsWorld: PhysicsWorld;
  pins: Pin[] = [];
  hero: Hero;
  enemies: Enemy[] = [];
  lava: Lava;

  constructor() {
    this.physicsWorld = new PhysicsWorld();

    // 핀 생성 (정적 오브젝트)
    this.pins = [
      new Pin(this.physicsWorld, { x: 100, y: 200 }),
      new Pin(this.physicsWorld, { x: 200, y: 300 }),
    ];

    // 히어로 생성 (동적 오브젝트)
    this.hero = new Hero(this.physicsWorld);

    // 적 생성
    this.enemies = [
      new Enemy(this.physicsWorld, { x: 300, y: 100 }),
    ];

    // 충돌 감지
    this.physicsWorld.onCollision((pairs) => {
      pairs.forEach(pair => {
        if (this.isHeroCollidingWithLava(pair)) {
          this.gameOver();
        }
      });
    });
  }

  pullPin(pin: Pin) {
    pin.remove(); // 핀 제거
    this.physicsWorld.removeBody(pin.body); // 물리 바디 제거
    // 중력에 의해 히어로와 적이 떨어짐
  }

  update(deltaTime: number) {
    this.physicsWorld.update(deltaTime);

    this.pins.forEach(pin => pin.update(deltaTime));
    this.hero.update(deltaTime);
    this.enemies.forEach(enemy => enemy.update(deltaTime));
  }
}
```

---

## 4.2 스프라이트 애니메이션

### 스프라이트 시트 사용

```typescript
// src/game/rendering/SpriteSheet.ts
export class SpriteSheet {
  image: Image;
  frameWidth: number;
  frameHeight: number;
  frames: number;
  currentFrame: number = 0;
  fps: number;
  lastFrameTime: number = 0;

  constructor(
    imagePath: string,
    frameWidth: number,
    frameHeight: number,
    frames: number,
    fps: number = 12
  ) {
    this.image = new Image();
    this.image.src = imagePath;
    this.frameWidth = frameWidth;
    this.frameHeight = frameHeight;
    this.frames = frames;
    this.fps = fps;
  }

  update(currentTime: number) {
    const frameDuration = 1000 / this.fps; // ms
    if (currentTime - this.lastFrameTime > frameDuration) {
      this.currentFrame = (this.currentFrame + 1) % this.frames;
      this.lastFrameTime = currentTime;
    }
  }

  render(context: CanvasRenderingContext2D, x: number, y: number) {
    const sx = this.currentFrame * this.frameWidth;
    const sy = 0;

    context.drawImage(
      this.image,
      sx, sy, this.frameWidth, this.frameHeight, // 소스
      x, y, this.frameWidth, this.frameHeight    // 대상
    );
  }
}
```

---

# 5. 게임 루프 최적화

## 5.1 고정 타임스텝 (Fixed Timestep)

```typescript
// src/game/core/GameLoop.ts
export class GameLoop {
  private lastTime: number = 0;
  private accumulator: number = 0;
  private fixedDeltaTime: number = 1000 / 60; // 60fps = 16.67ms
  private running: boolean = false;

  constructor(
    private updateFn: (deltaTime: number) => void,
    private renderFn: () => void
  ) {}

  start() {
    this.running = true;
    this.lastTime = performance.now();
    requestAnimationFrame(this.loop.bind(this));
  }

  stop() {
    this.running = false;
  }

  private loop(currentTime: number) {
    if (!this.running) return;

    const deltaTime = currentTime - this.lastTime;
    this.lastTime = currentTime;
    this.accumulator += deltaTime;

    // 고정 타임스텝 업데이트 (물리 시뮬레이션)
    while (this.accumulator >= this.fixedDeltaTime) {
      this.updateFn(this.fixedDeltaTime);
      this.accumulator -= this.fixedDeltaTime;
    }

    // 렌더링 (가변 타임스텝)
    this.renderFn();

    requestAnimationFrame(this.loop.bind(this));
  }
}

// 사용
const gameLoop = new GameLoop(
  (deltaTime) => {
    // 물리 업데이트, 게임 로직
    physicsWorld.update(deltaTime);
    gameObjects.forEach(obj => obj.update(deltaTime));
  },
  () => {
    // 렌더링
    canvas.clear();
    gameObjects.forEach(obj => obj.render(canvas));
  }
);

gameLoop.start();
```

**효과:**
- ✅ 물리 시뮬레이션 안정성
- ✅ 다양한 기기에서 일관된 게임플레이
- ✅ 프레임 드롭 시에도 게임 로직 정상 동작

---

## 5.2 델타 타임 보간 (Delta Time Interpolation)

```typescript
// 이동 속도를 프레임 독립적으로 만들기
class Player {
  position: { x: number; y: number };
  velocity: { x: number; y: number };
  speed: number = 200; // 픽셀/초

  update(deltaTime: number) {
    // deltaTime을 초 단위로 변환 (ms → s)
    const dt = deltaTime / 1000;

    // 프레임 독립적인 이동
    this.position.x += this.velocity.x * this.speed * dt;
    this.position.y += this.velocity.y * this.speed * dt;
  }
}
```

---

# 6. 메모리 및 배터리 최적화

## 6.1 메모리 최적화

### 1. 텍스처 아틀라스 (Texture Atlas)

```typescript
// 여러 개의 작은 이미지를 하나의 큰 이미지로 합치기
// → GPU 메모리 사용량 감소, 드로우 콜 감소

// texture-atlas.json
{
  "hero": { "x": 0, "y": 0, "width": 64, "height": 64 },
  "enemy": { "x": 64, "y": 0, "width": 64, "height": 64 },
  "coin": { "x": 128, "y": 0, "width": 32, "height": 32 }
}

// src/game/rendering/TextureAtlas.ts
export class TextureAtlas {
  image: Image;
  atlas: Record<string, { x: number; y: number; width: number; height: number }>;

  constructor(imagePath: string, atlasPath: string) {
    this.image = new Image();
    this.image.src = imagePath;

    fetch(atlasPath)
      .then(res => res.json())
      .then(data => this.atlas = data);
  }

  render(
    context: CanvasRenderingContext2D,
    spriteName: string,
    x: number,
    y: number
  ) {
    const sprite = this.atlas[spriteName];
    if (!sprite) return;

    context.drawImage(
      this.image,
      sprite.x, sprite.y, sprite.width, sprite.height,
      x, y, sprite.width, sprite.height
    );
  }
}
```

### 2. 메모리 프로파일링

```typescript
// 메모리 사용량 모니터링
class MemoryMonitor {
  private lastCheck: number = 0;
  private interval: number = 5000; // 5초마다 체크

  check(currentTime: number) {
    if (currentTime - this.lastCheck > this.interval) {
      if (performance.memory) {
        const used = performance.memory.usedJSHeapSize / 1048576; // MB
        const total = performance.memory.totalJSHeapSize / 1048576; // MB

        console.log(`Memory: ${used.toFixed(2)} MB / ${total.toFixed(2)} MB`);

        if (used > 150) {
          console.warn('High memory usage! Consider optimization.');
        }
      }
      this.lastCheck = currentTime;
    }
  }
}
```

---

## 6.2 배터리 최적화

### 1. 절전 모드 지원

```typescript
// src/game/core/GameEngine.ts
export class GameEngine {
  private powerSavingMode: boolean = false;
  private targetFPS: number = 60;

  enablePowerSavingMode() {
    this.powerSavingMode = true;
    this.targetFPS = 30; // 30fps로 낮춤
  }

  disablePowerSavingMode() {
    this.powerSavingMode = false;
    this.targetFPS = 60;
  }

  // 백그라운드 전환 시 게임 일시정지
  onAppStateChange(state: 'active' | 'background') {
    if (state === 'background') {
      this.pause();
    } else {
      this.resume();
    }
  }
}
```

### 2. 불필요한 연산 제거

```typescript
// 화면 밖 오브젝트는 업데이트하지 않음 (Culling)
class GameObject {
  isVisible(camera: Camera): boolean {
    const { x, y } = this.position;
    const { width, height } = camera.viewport;

    return (
      x > camera.x &&
      x < camera.x + width &&
      y > camera.y &&
      y < camera.y + height
    );
  }

  update(deltaTime: number, camera: Camera) {
    if (!this.isVisible(camera)) {
      return; // 화면 밖이면 업데이트 스킵
    }

    // 업데이트 로직
  }
}
```

---

# 7. 게임 상태 관리

## 7.1 Zustand로 게임 상태 관리

```typescript
// src/stores/useGameStore.ts
import { create } from 'zustand';

interface GameState {
  // 게임 상태
  isPlaying: boolean;
  isPaused: boolean;
  isGameOver: boolean;

  // 게임 데이터
  score: number;
  level: number;
  lives: number;
  coins: number;

  // 액션
  startGame: () => void;
  pauseGame: () => void;
  resumeGame: () => void;
  gameOver: () => void;
  addScore: (points: number) => void;
  nextLevel: () => void;
  loseLife: () => void;
  collectCoin: () => void;
  reset: () => void;
}

export const useGameStore = create<GameState>((set) => ({
  // 초기 상태
  isPlaying: false,
  isPaused: false,
  isGameOver: false,
  score: 0,
  level: 1,
  lives: 3,
  coins: 0,

  // 액션
  startGame: () => set({
    isPlaying: true,
    isPaused: false,
    isGameOver: false,
  }),

  pauseGame: () => set({ isPaused: true }),
  resumeGame: () => set({ isPaused: false }),

  gameOver: () => set({
    isPlaying: false,
    isGameOver: true,
  }),

  addScore: (points) => set((state) => ({
    score: state.score + points,
  })),

  nextLevel: () => set((state) => ({
    level: state.level + 1,
  })),

  loseLife: () => set((state) => {
    const newLives = state.lives - 1;
    return {
      lives: newLives,
      isGameOver: newLives <= 0,
      isPlaying: newLives > 0,
    };
  }),

  collectCoin: () => set((state) => ({
    coins: state.coins + 1,
  })),

  reset: () => set({
    isPlaying: false,
    isPaused: false,
    isGameOver: false,
    score: 0,
    level: 1,
    lives: 3,
    coins: 0,
  }),
}));
```

**사용:**

```typescript
// src/presentation/screens/GameScreen.tsx
function GameScreen() {
  const { score, lives, isGameOver, addScore } = useGameStore();

  const handleEnemyKilled = () => {
    addScore(100);
  };

  if (isGameOver) {
    return <GameOverScreen />;
  }

  return (
    <View>
      <HUD score={score} lives={lives} />
      <GameCanvas onEnemyKilled={handleEnemyKilled} />
    </View>
  );
}
```

---

# 8. 테스트 및 프로파일링

## 8.1 성능 프로파일링

### React Native Performance Monitor

```bash
# 성능 모니터 활성화 (개발 모드)
# 디바이스 흔들기 → Performance Monitor
```

**모니터링 항목:**
- JS 스레드 FPS
- UI 스레드 FPS
- 메모리 사용량

### Chrome DevTools 프로파일링

```typescript
// 성능 측정
console.time('gameUpdate');
gameObjects.forEach(obj => obj.update(deltaTime));
console.timeEnd('gameUpdate');
```

---

## 8.2 프레임 드롭 디버깅

```typescript
// src/game/utils/FPSCounter.ts
export class FPSCounter {
  private frames: number = 0;
  private lastTime: number = performance.now();
  private fps: number = 60;
  private frameDrops: number = 0;

  update(currentTime: number) {
    this.frames++;

    if (currentTime - this.lastTime >= 1000) {
      this.fps = this.frames;

      if (this.fps < 55) {
        this.frameDrops++;
        console.warn(`Frame drop detected! FPS: ${this.fps}`);
      }

      this.frames = 0;
      this.lastTime = currentTime;
    }
  }

  getFPS(): number {
    return this.fps;
  }

  getFrameDrops(): number {
    return this.frameDrops;
  }
}
```

---

# 📋 게임 개발 체크리스트

## 아키텍처

```
[ ] GameObject 패턴 또는 ECS 패턴 선택
[ ] 게임 루프 구현 (고정 타임스텝)
[ ] 씬 관리 시스템 (메뉴, 게임, 결과 화면)
[ ] 물리 엔진 통합 (Matter.js)
```

## 성능 최적화

```
[ ] 60fps 목표 (각 프레임 16ms 이하)
[ ] 오브젝트 풀링 (총알, 적, 이펙트 등)
[ ] useNativeDriver로 애니메이션 최적화
[ ] 화면 밖 오브젝트 컬링
[ ] 텍스처 아틀라스 사용
[ ] 불필요한 리렌더링 방지 (React.memo)
```

## 메모리 최적화

```
[ ] 메모리 사용량 150MB 이하 유지
[ ] 메모리 누수 방지 (클린업 함수)
[ ] 스프라이트 시트 사용
[ ] 오브젝트 풀링으로 GC 부담 감소
```

## 배터리 최적화

```
[ ] 백그라운드 전환 시 게임 일시정지
[ ] 절전 모드 지원 (30fps)
[ ] 불필요한 백그라운드 작업 제거
```

## 게임 상태 관리

```
[ ] Zustand로 게임 상태 관리
[ ] 점수, 레벨, 목숨 등 게임 데이터 관리
[ ] 게임 저장/불러오기 (AsyncStorage)
```

## 테스트

```
[ ] 성능 프로파일링 (Chrome DevTools)
[ ] FPS 측정 및 프레임 드롭 감지
[ ] 메모리 사용량 모니터링
[ ] 다양한 기기에서 테스트 (저사양 기기 포함)
```

## 수익화

```
[ ] AdMob 통합 (보상형 광고 중심)
[ ] IAP 통합 (하트, 스킨, 부스터)
[ ] GA4 이벤트 트래킹
```

---

# 9. 장르별 특화 전략

> **참고**: 각 장르별 상세 가이드는 `details/` 디렉토리의 카테고리별 README.md 참조

## 9.1 퍼즐 게임 (01_puzzle)

### 개요
- **게임 수**: 25개 (001-025)
- **평균 개발 기간**: 2주
- **평균 ARPU**: ₩496/월
- **핵심 강점**: 제로 비용, 높은 중독성, 보상형 광고 친화적

### TOP 3 게임
1. **001. 핀뽑기: 히어로 구출** (ARPU ₩509)
2. **002. 물 정렬: 컬러 워터** (ARPU ₩496, 1억+ 검증)
3. **004. 숫자 던전: 넘버 타워** (ARPU ₩500)

### 기술 최적화 포인트
```typescript
// 핀뽑기 (물리 퍼즐)
- Matter.js 최적화 (Body 개수 최소화)
- 정적 바디 활용 (핀, 벽)
- 충돌 감지 최적화 (필요한 바디만)

// 물 정렬 (로직 퍼즐)
- Canvas 렌더링 최적화
- 물 이동 애니메이션 (useNativeDriver)
- Undo 기능 (상태 스냅샷)
```

### 예상 수익 (TOP 5 게임)
- **MAU 10,000**: ₩24,810,000/월 (서버 비용 ₩0)
- **MAU 50,000**: ₩124,050,000/월 (서버 비용 ₩0-5,000)

### 개발 시 주의사항
- ✅ 힌트 시스템으로 보상형 광고 자연스럽게 통합 (60-70% 전환율)
- ✅ 난이도 곡선 설계 (초반 쉽게, 후반 어렵게)
- ✅ Undo 기능 필수 (IAP 또는 광고)

---

## 9.2 액션/아케이드 (02_action)

### 개요
- **게임 수**: 20개 (026-045)
- **평균 개발 기간**: 3주
- **평균 ARPU**: ₩900/월
- **핵심 강점**: 높은 ARPU, 반복 플레이, 스킬 기반

### TOP 3 게임
1. **026. 화살 슈팅: 애로우 러너** (ARPU ₩1,320, 최고!)
2. **030. 템플 러너: 무한 질주** (ARPU ₩850)
3. **033. 과일 베기: 프루트 닌자** (ARPU ₩750)

### 기술 최적화 포인트
```typescript
// 화살 슈팅 (Archero 스타일)
- 오브젝트 풀링 (화살, 적, 총알)
- ECS 패턴 (적 50마리 이상)
- 파티클 시스템 최적화

// 템플 러너 (무한 러너)
- 배경 스크롤 최적화 (레이어 분리)
- 장애물 절차적 생성
- 60fps 필수
```

### 예상 수익 (TOP 5 게임)
- **MAU 10,000**: ₩48,700,000/월 (서버 비용 ₩0)
- **MAU 50,000**: ₩243,500,000/월 (서버 비용 ₩5,000)

### 개발 시 주의사항
- ⚠️ **60fps 필수**: 액션 게임은 30fps 시 플레이 불가
- ⚠️ 터치 반응 속도 < 50ms
- ⚠️ 난이도 밸런싱 (초보자도 30초 이상 생존)
- ✅ 부활 광고 (보상형 전환율 80%+)

---

## 9.3 io/멀티플레이어 (03_io_multiplayer)

### 개요
- **게임 수**: 10개 (046-055)
- **평균 개발 기간**: 4주
- **평균 ARPU**: ₩582/월
- **핵심 강점**: 높은 리텐션, 바이럴 효과, 무한 리플레이

### TOP 3 게임
1. **046. 지렁이 성장: 스네이크 배틀** (ARPU ₩621, 1억+ 검증)
2. **048. 영역 차지: 페이퍼 io** (ARPU ₩600)
3. **050. 총싸움: 슈터 배틀** (ARPU ₩650)

### 기술 최적화 포인트
```typescript
// 네트워크 최적화 (필수!)
- 델타 압축 (변화만 전송, 트래픽 80% 감소)
- 업데이트 빈도 차별화:
  * 자신: 60fps
  * 다른 플레이어: 20fps (interpolation)
  * 먹이: 정적 (변경 시에만)

// 서버 비용 최적화
- 근거리 플레이어만 동기화 (화면 밖 무시)
- 방당 최대 16-30명 제한
- 비활성 방 자동 삭제 (5분 후)

// 치트 방지
- ✅ 서버에서 점수 계산 (클라이언트 전송 금지)
- ✅ 서버에서 충돌 검증
```

### 예상 수익 (TOP 4 게임)
- **MAU 10,000**: ₩25,310,000/월 (서버 비용 ₩5,000)
- **MAU 50,000**: ₩126,550,000/월 (서버 비용 ₩21,500)

### 서버 비용 주의사항
```
CCU < 200: Firebase 무료 티어 (₩0)
CCU 200-500: Firebase Blaze (₩20,000/월)
CCU 500+: Cloudflare Durable Objects (₩25,000/월)
```

### 개발 시 주의사항
- ⚠️ **RTT < 100ms** 목표 (서버 위치 중요)
- ⚠️ 클라이언트 사이드 예측 + 서버 조정 필수
- ⚠️ 치트 방지 (서버 검증)
- ✅ 스킨 판매 (IAP 주 수익원)

---

## 9.4 캐주얼/클리커 (04_casual_clicker) ⭐ 최우선

### 개요
- **게임 수**: 20개 (056-075)
- **평균 개발 기간**: 2주
- **평균 ARPU**: ₩1,249/월 (전체 카테고리 중 최고!)
- **핵심 강점**: 가장 높은 ARPU, 가장 빠른 개발, 제로 비용

### TOP 3 게임
1. **056. 케이크 키우기: 베이커리 타이쿤** (ARPU ₩1,249) 🥇
2. **061. 돈 벌기: 캐피탈리스트** (ARPU ₩1,300)
3. **057. 농장 키우기** (ARPU ₩1,200)

### 기술 최적화 포인트
```typescript
// 방치형 수익 계산 (핵심!)
class IdleRevenue {
  calculateOfflineEarnings(lastLoginTime: number) {
    const offlineTime = Date.now() - lastLoginTime;
    const maxOfflineTime = 3 * 60 * 60 * 1000; // 최대 3시간
    const actualOfflineTime = Math.min(offlineTime, maxOfflineTime);

    const revenuePerSecond = this.calculateRevenuePerSecond();
    return revenuePerSecond * (actualOfflineTime / 1000);
  }
}

// 보상형 광고 최적화 (70%+ 전환율!)
- 2배 수익 (2시간) - 70% 전환율
- 즉시 수익 (2시간치 즉시 획득) - 50% 전환율
- 다이아 5개 - 40% 전환율

// 제로 비용 아키텍처
- AsyncStorage (로컬 저장)
- Firebase Firestore (백업용, 무료 티어)
- 서버 비용 ₩0
```

### 예상 수익 (TOP 5 게임)
- **MAU 10,000**: ₩62,450,000/월 (서버 비용 ₩0)
- **MAU 50,000**: ₩312,250,000/월 (서버 비용 ₩1,500)

### 게임 밸런싱
```
초기 (레벨 1-10):
- 수익 10배 증가 (₩100 → ₩1,000)
- 레벨 업 시간: 5-10분

중기 (레벨 11-30):
- 수익 50배 증가 (₩1,000 → ₩50,000)
- 레벨 업 시간: 30분-1시간

후기 (레벨 31+):
- 수익 100배 증가 (₩50,000 → ₩5,000,000)
- 레벨 업 시간: 2-6시간
```

### 개발 시 주의사항
- ✅ **보상형 광고 최적화** (전환율 70%+ 목표)
- ✅ 오프라인 수익 최대 3시간 (복귀 유도)
- ❌ 강제 광고 최소화 (선택형 광고 극대화)
- ✅ D30 리텐션 20%+ (장기 유지)

---

## 9.5 물리 퍼즐 (05_physics)

### 개요
- **게임 수**: 10개 (076-085)
- **평균 개발 기간**: 2주
- **평균 ARPU**: ₩533/월
- **핵심 강점**: 직관적 물리, 창의적 해결, 짧은 세션

### TOP 3 게임
1. **076. 공 떨어뜨리기: 볼 드롭** (ARPU ₩533, 1억+ 검증)
2. **077. 다리 건설: 브릿지 빌더** (ARPU ₩550)
3. **081. 그림 그려 구하기: 드로우 투 세이브** (ARPU ₩600)

### 기술 최적화 포인트
```typescript
// Matter.js 공통 설정
const world = {
  gravity: { x: 0, y: 1 }, // 지구 중력
  timing: { timeScale: 1 }  // 실시간
};

const physics = {
  restitution: 0.8,  // 탄성 (80% 반발)
  friction: 0.05,     // 마찰
  density: 0.001      // 밀도
};

// Matter.js 최적화
- 물리 업데이트 60fps (16.67ms)
- Sleep 모드 활용 (정지된 오브젝트 비활성화)
- AABB 충돌 감지 (빠른 충돌 체크)
```

### 예상 수익 (TOP 3 게임)
- **MAU 10,000**: ₩16,830,000/월 (서버 비용 ₩0)
- **MAU 50,000**: ₩84,150,000/월 (서버 비용 ₩5,000)

### 물리 밸런싱
```
권장 클리어율:
- 레벨 1-10: 90% 이상 (쉽게)
- 레벨 11-30: 70-80%
- 레벨 31-60: 50-60%
- 레벨 61-100: 30-40%

평균 도전 횟수: 2-3회
```

### 개발 시 주의사항
- ✅ 076 개발 후 PhysicsWorld 재사용 (개발 시간 40% 단축)
- ✅ 슬로우 모션 아이템 (보상형 광고)
- ⚠️ 물리 파라미터 조정으로 난이도 밸런싱

---

## 9.6 타이밍/리듬 (06_rhythm)

### 개요
- **게임 수**: 10개 (086-095)
- **평균 개발 기간**: 2-3주
- **평균 ARPU**: ₩570/월
- **핵심 강점**: 높은 중독성, 반복 플레이, 음악 콘텐츠 확장

### TOP 3 게임
1. **086. 리듬 탭: 비트 마스터** (ARPU ₩570)
2. **087. 타일 탭: 피아노 타일** (ARPU ₩600, 1억+ 검증)
3. **089. 댄스 배틀: 댄스 마스터** (ARPU ₩650)

### 기술 최적화 포인트
```typescript
// 타이밍 판정 시스템 (필수!)
const TIMING = {
  PERFECT: 30,   // ±30ms
  GREAT: 60,     // ±60ms
  GOOD: 100,     // ±100ms
  MISS: Infinity
};

const SCORE_MULTIPLIER = {
  PERFECT: 1.0,
  GREAT: 0.8,
  GOOD: 0.5,
  MISS: 0.0
};

// 오디오 딜레이 보정
const AUDIO_OFFSET = 50; // ms (기기별 조정 가능)

function judgeHit(tapTime: number, noteTime: number): Judgment {
  const diff = Math.abs(tapTime - noteTime + AUDIO_OFFSET);

  if (diff <= TIMING.PERFECT) return 'PERFECT';
  if (diff <= TIMING.GREAT) return 'GREAT';
  if (diff <= TIMING.GOOD) return 'GOOD';
  return 'MISS';
}

// React Native Reanimated (60fps 필수!)
import { useSharedValue, useAnimatedStyle } from 'react-native-reanimated';
```

### 예상 수익 (TOP 3 게임)
- **MAU 10,000**: ₩18,200,000/월 (서버 비용 ₩0)
- **MAU 50,000**: ₩91,000,000/월 (서버 비용 ₩0)

### 난이도 설계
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

### 개발 시 주의사항
- ⚠️ **60fps 필수** (React Native Reanimated 사용)
- ⚠️ **음악 저작권 주의** (무료 음원만 사용)
  - ✅ YouTube Audio Library
  - ✅ Incompetech (CC BY)
  - ✅ Bensound (무료 라이센스)
  - ❌ 기존 유명 곡 무단 사용 금지
- ✅ 곡 팩 IAP (₩2,900 / 10곡)

---

## 9.7 전략/타워디펜스 (07_strategy) ⭐ 최고 수익 잠재력

### 개요
- **게임 수**: 5개 (096-100)
- **평균 개발 기간**: 4주
- **평균 ARPU**: ₩1,280/월 (2위)
- **핵심 강점**: 가장 높은 수익 잠재력, 깊이 있는 전략, 높은 리텐션

### TOP 3 게임
1. **100. 전장 지휘: 워 커맨더** (ARPU ₩1,588, 전체 100개 게임 중 최고!) 🏆
2. **096. 타워 방어: 캐슬 디펜스** (ARPU ₩973, MAU 50K시 ₩48,660,000)
3. **097. 유닛 배치: 군대 전략** (ARPU ₩1,200)

### 기술 최적화 포인트
```typescript
// ECS 패턴 (복잡도 관리 필수!)
class Tower extends Entity {
  components: {
    position: PositionComponent;
    attack: AttackComponent;
    targeting: TargetingComponent;
    upgrade: UpgradeComponent;
  }
}

class TowerSystem {
  update(towers: Tower[], enemies: Enemy[], deltaTime: number) {
    towers.forEach(tower => {
      // 타겟 찾기
      const target = tower.targeting.findTarget(enemies);

      // 공격
      if (target && tower.attack.canAttack()) {
        tower.attack.fire(target);
      }
    });
  }
}

// 경로 탐색 (A* 알고리즘)
- 경로 캐싱으로 최적화
- 적 이동 경로 미리 계산

// 성능 최적화
- 오브젝트 풀링 (적, 투사체)
- 화면 밖 오브젝트 비활성화
- 타워 업데이트 빈도 조절 (30fps로 충분)
```

### 예상 수익 (5개 게임 전체)
- **MAU 10,000**: ₩57,612,000/월 (평균 ₩11,522,400/게임)
- **MAU 50,000**: ₩288,060,000/월 (평균 ₩57,612,000/게임)

**100번 게임 단독 (MAU 50,000):**
```
100. 전장 지휘 월 매출: ₩79,400,000
ARPU: ₩1,588 (전체 100개 게임 중 최고)
```

### 게임 밸런싱 (가장 중요!)
```
⚠️ 주의: 타워디펜스는 밸런싱이 생명

권장 밸런스:
- 초기 스테이지 클리어율: 80% 이상
- 중급 스테이지 클리어율: 50-60%
- 고급 스테이지 클리어율: 20-30%

타워 간 밸런스:
- 비용 대비 효율 일정하게 유지
- 타워 간 카운터 관계 명확
- 업그레이드 경로 다양화

웨이브 설계:
const wave = {
  enemyCount: baseCount + stage * 5,
  enemyHP: baseHP * (1 + stage * 0.2),
  bossHP: 1000 * Math.pow(2, Math.floor(stage / 10))
};
```

### 타워 설계 원칙
```
1. 역할 명확화:
   - DPS (데미지): 궁수, 대포
   - CC (군중 제어): 얼음, 독
   - 지원: 버프, 힐

2. 비용 대비 효율:
   - 저렴 타워: 낮은 DPS
   - 비싼 타워: 높은 DPS
   - 균형 유지

3. 업그레이드 경로:
   - 분기점 제공 (공격 vs 속도)
   - 전략 다양화
```

### 개발 시 주의사항
- ⚠️ **밸런싱이 생명** (초기 테스트 필수)
- ⚠️ 개발 기간 4주 (타워디펜스 경험 있으면 3주)
- ✅ 하지만 **가장 높은 ROI**:
  ```
  타워디펜스 시간당 매출: ₩1,216,500
  vs 캐주얼 게임 시간당 매출: ₩624,500
  → 타워디펜스가 2배 높음
  ```
- ✅ 새로운 타워/적 지속 추가로 5년 이상 서비스 가능
- ✅ 충성도 높은 유저 (ARPPU ₩25,000)

---

# 📋 장르 선택 가이드

## 빠른 출시 + 제로 비용 (1순위)
```
✅ 04. 캐주얼/클리커 (056. 케이크 키우기)
- 개발: 2주
- ARPU: ₩1,249 (최고)
- 서버 비용: ₩0
- MAU 50K 월 매출: ₩62,450,000
```

## 높은 ARPU + 빠른 개발 (2순위)
```
✅ 02. 액션/아케이드 (026. 화살 슈팅)
- 개발: 3주
- ARPU: ₩1,320
- 서버 비용: ₩0
- MAU 50K 월 매출: ₩66,000,000
```

## 최고 수익 잠재력 (3순위)
```
✅ 07. 전략/타워디펜스 (100. 전장 지휘)
- 개발: 4주
- ARPU: ₩1,588 (전체 최고!)
- 서버 비용: ₩0-5,000
- MAU 50K 월 매출: ₩79,400,000
```

## 바이럴 + 멀티플레이어 (4순위)
```
✅ 03. io/멀티플레이어 (046. 지렁이 성장)
- 개발: 4주
- ARPU: ₩621
- 서버 비용: ₩21,500 (MAU 50K)
- MAU 50K 월 매출: ₩31,050,000
```

---

**✅ 게임 앱 개발 전략 문서 완성!**

이 문서를 기반으로 토스 앱인토스 플랫폼의 미니게임을 60fps로 최적화하여 개발할 수 있습니다.

**권장 개발 순서:**
1. **056. 케이크 키우기** (2주) - 빠른 출시 + 최고 ARPU
2. **026. 화살 슈팅** (3주) - 액션 포트폴리오 추가
3. **100. 전장 지휘** (4주) - 최고 수익 잠재력
4. **046. 지렁이 성장** (4주) - 멀티플레이어 확장

**예상 총 개발 기간**: 13주 (약 3개월)
**예상 총 월 매출 (MAU 50K)**: ₩238,850,000
**평균 월 매출/게임**: ₩59,712,500
