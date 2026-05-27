# 고양이 미로 게임 구현 계획

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 만 3세 아이가 방향키만으로 즐기는 단일 파일 HTML 미로 게임 만들기. 고양이가 미로를 돌아다니며 생선/우유에 도달하면 레벨 클리어, 총 6 레벨.

**Architecture:** 단일 `index.html` 파일에 HTML + CSS + JavaScript를 모두 포함. JS는 LEVELS / GameState / Input / Renderer / Audio / Game 6개 논리 모듈로 분리하되 모두 한 `<script>` 안에 IIFE/객체로 캡슐화. Canvas 2D API + 이모지 그래픽 + Web Audio API. 외부 의존성 0개.

**Tech Stack:** HTML5, CSS3, Vanilla JavaScript (ES2015+), Canvas 2D API, Web Audio API

**참고 문서:**
- 스펙: `docs/superpowers/specs/2026-05-27-cat-maze-game-design.md`

**테스트 전략:**
스펙 8장에 따라 자동화 테스트 프레임워크는 사용하지 않는다. 대신:
- 순수 로직 함수(레벨 파싱, 이동 가능 판정, 승리 판정 등)는 `<script>` 끝에 `console.assert()`로 인라인 검증
- 시각/오디오/상호작용은 브라우저에서 수동 검증 (각 태스크의 "수동 검증" 단계 참조)

---

## File Structure

각 파일의 책임:

| 경로 | 책임 |
|------|------|
| `index.html` | 전체 게임 (HTML 구조 + CSS 스타일 + 모든 JS 모듈) |
| `docs/superpowers/specs/2026-05-27-cat-maze-game-design.md` | 설계 스펙 (이미 작성됨) |
| `docs/superpowers/plans/2026-05-27-cat-maze-game.md` | 이 계획 문서 |

`index.html` 내부의 JS 모듈 영역 (작성된 후 최종 순서):

```
<script>
  // ── 1. CONFIG: 상수 (타일 크기, 색상, 타이밍)
  // ── 2. Audio: Web Audio API 래퍼
  // ── 3. LEVELS: 6개 레벨 데이터 + 헬퍼 함수 (findChar, validateLevel, isSolvable, goalKindFor)
  // ── 4. GameState: 상태 객체와 loadLevel
  // ── 5. canMoveTo: 이동 가능 판정
  // ── 6. Renderer: Canvas 그리기
  // ── 7. Input: 키보드 입력 처리
  // ── 8. Game: 메인 루프와 게임 진행 로직
  // ── 9. 부팅: DOMContentLoaded에서 Game.start()
  // ── 10. 인라인 자체 검증: console.assert()
</script>
```

> 각 모듈의 코멘트 헤더 번호는 위 순서를 따른다. 모듈을 추가하는 태스크가 헤더 번호를 명시할 때 위 표를 기준으로 사용할 것.

---

## Task 0: 프로젝트 초기 설정

**Files:**
- Create: `/Users/joel.b/work/cynthia/index.html`
- Create: `/Users/joel.b/work/cynthia/.gitignore`

- [ ] **Step 1: Git 저장소 초기화**

```bash
cd /Users/joel.b/work/cynthia
git init
git branch -m main
```

- [ ] **Step 2: `.gitignore` 생성**

`/Users/joel.b/work/cynthia/.gitignore`:
```
.DS_Store
*.swp
*.log
node_modules/
```

- [ ] **Step 3: `index.html` 빈 골격 생성**

`/Users/joel.b/work/cynthia/index.html`:
```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>고양이의 모험</title>
  <style>
    body {
      margin: 0;
      font-family: -apple-system, "Apple SD Gothic Neo", sans-serif;
      background: #FFF8E1;
      display: flex;
      flex-direction: column;
      align-items: center;
      min-height: 100vh;
      user-select: none;
    }
    header {
      padding: 16px;
      font-size: 20px;
      color: #5D4037;
    }
    #game {
      background: #FFFDE7;
      border-radius: 12px;
      box-shadow: 0 4px 16px rgba(0,0,0,0.08);
    }
    footer {
      padding: 12px;
      font-size: 14px;
      color: #8D6E63;
    }
  </style>
</head>
<body>
  <header>🐱 고양이의 모험 — 레벨 <span id="level-label">1</span></header>
  <canvas id="game" width="500" height="500"></canvas>
  <footer>방향키를 눌러보세요</footer>
  <script>
    // 이후 단계에서 채워짐
    console.log("게임 부팅");
  </script>
</body>
</html>
```

- [ ] **Step 4: 수동 검증**

`open /Users/joel.b/work/cynthia/index.html` 으로 브라우저 실행.
확인: 헤더에 "🐱 고양이의 모험 — 레벨 1", 가운데 빈 캔버스, 아래 "방향키를 눌러보세요"가 보임. 콘솔에 "게임 부팅" 출력.

- [ ] **Step 5: 커밋**

```bash
cd /Users/joel.b/work/cynthia
git add .gitignore index.html docs/
git commit -m "chore: 프로젝트 초기 설정 및 빈 HTML 골격"
```

---

## Task 1: 상수 정의 (CONFIG)

**Files:**
- Modify: `/Users/joel.b/work/cynthia/index.html` (script 영역)

- [ ] **Step 1: CONFIG 객체 추가**

`<script>` 안의 `console.log("게임 부팅");` 줄을 다음으로 교체:

```js
// ── 1. CONFIG ────────────────────────────────────────────
const CONFIG = {
  // 셀 픽셀 크기 (Renderer가 캔버스 크기에 맞춰 동적 재계산 가능)
  cellSize: 64,
  // 이동 보간 시간 (ms)
  moveAnimMs: 120,
  // 키 자동반복 간격 (ms) — 꾹 누르고 있을 때
  repeatMs: 180,
  // 자동반복 시작 전 첫 입력 후 대기 (ms)
  repeatDelayMs: 220,
  // 승리 후 다음 레벨까지 대기 (ms)
  winHoldMs: 1500,
  // 마지막 레벨 클리어 후 안내 (ms)
  finaleHoldMs: 2000,
  // 색상
  color: {
    floor: "#FFFDE7",
    wall: "#A1887F",
    wallShadow: "#8D6E63",
    text: "#5D4037",
  },
};
console.log("CONFIG loaded", CONFIG);
```

- [ ] **Step 2: 수동 검증**

브라우저 새로고침. 콘솔에 `CONFIG loaded` 와 함께 객체 출력 확인.

- [ ] **Step 3: 커밋**

```bash
cd /Users/joel.b/work/cynthia
git add index.html
git commit -m "feat: CONFIG 상수 정의"
```

---

## Task 2: 레벨 데이터 정의

**Files:**
- Modify: `/Users/joel.b/work/cynthia/index.html` (script 영역)

- [ ] **Step 1: LEVELS 배열과 헬퍼 함수 추가**

CONFIG 정의 바로 아래에 다음을 추가:

```js
// ── 3. LEVELS ────────────────────────────────────────────
// 문자 의미:
//   '#' 벽, '.' 빈칸, 'S' 시작(고양이), 'G' 목표(생선/우유)
// 목표 종류: 짝수 인덱스(0,2,4)=fish, 홀수 인덱스(1,3,5)=milk
const LEVELS = [
  // Level 1: 5x5, 직선에 가까움
  [
    "#####",
    "#S..#",
    "#.#.#",
    "#..G#",
    "#####",
  ],
  // Level 2: 6x6
  [
    "######",
    "#S...#",
    "#.##.#",
    "#.#..#",
    "#...G#",
    "######",
  ],
  // Level 3: 7x7
  [
    "#######",
    "#S....#",
    "#.###.#",
    "#.#...#",
    "#.#.#.#",
    "#...#G#",
    "#######",
  ],
  // Level 4: 7x7, 분기 많음
  [
    "#######",
    "#S.#..#",
    "#.#.#.#",
    "#...#.#",
    "#.###.#",
    "#....G#",
    "#######",
  ],
  // Level 5: 8x8
  [
    "########",
    "#S.....#",
    "#.####.#",
    "#.#....#",
    "#.#.##.#",
    "#.#....#",
    "#.####G#",
    "########",
  ],
  // Level 6: 9x9
  [
    "#########",
    "#S......#",
    "#.#####.#",
    "#.#...#.#",
    "#.#.#.#.#",
    "#.#.#...#",
    "#.#.###.#",
    "#......G#",
    "#########",
  ],
];

function goalKindFor(levelIndex) {
  return levelIndex % 2 === 0 ? "fish" : "milk";
}
```

- [ ] **Step 2: 레벨 데이터 검증 함수 추가**

LEVELS 블록 바로 아래에 추가:

```js
function validateLevel(grid, levelIndex) {
  // 모든 행이 같은 너비?
  const w = grid[0].length;
  for (const row of grid) {
    if (row.length !== w) {
      throw new Error(`레벨 ${levelIndex+1} 행 너비 불일치`);
    }
  }
  // 외곽이 전부 벽?
  for (let c = 0; c < w; c++) {
    if (grid[0][c] !== "#" || grid[grid.length-1][c] !== "#") {
      throw new Error(`레벨 ${levelIndex+1} 상/하단 외곽이 벽 아님`);
    }
  }
  for (let r = 0; r < grid.length; r++) {
    if (grid[r][0] !== "#" || grid[r][w-1] !== "#") {
      throw new Error(`레벨 ${levelIndex+1} 좌/우 외곽이 벽 아님`);
    }
  }
  // S와 G가 정확히 1개씩?
  const flat = grid.join("");
  const sCount = (flat.match(/S/g) || []).length;
  const gCount = (flat.match(/G/g) || []).length;
  if (sCount !== 1) throw new Error(`레벨 ${levelIndex+1} S가 ${sCount}개`);
  if (gCount !== 1) throw new Error(`레벨 ${levelIndex+1} G가 ${gCount}개`);
}

function findChar(grid, ch) {
  for (let r = 0; r < grid.length; r++) {
    for (let c = 0; c < grid[r].length; c++) {
      if (grid[r][c] === ch) return { col: c, row: r };
    }
  }
  return null;
}
```

- [ ] **Step 3: 부팅시 모든 레벨 검증 호출**

`<script>` 끝부분 (모든 정의 뒤)에 추가:

```js
// 부팅 시 데이터 검증
LEVELS.forEach((g, i) => validateLevel(g, i));
console.assert(goalKindFor(0) === "fish", "L1 = fish");
console.assert(goalKindFor(1) === "milk", "L2 = milk");
console.assert(goalKindFor(5) === "milk", "L6 = milk");
console.log("레벨 검증 완료:", LEVELS.length, "개");
```

- [ ] **Step 4: 수동 검증**

브라우저 새로고침. 콘솔에:
- `레벨 검증 완료: 6 개` 출력
- assert 실패 없음
- 오류 없음

- [ ] **Step 5: 각 레벨이 풀이 가능한지 BFS로 자동 검증**

위의 부팅 검증 블록에 다음을 **추가**:

```js
function isSolvable(grid) {
  const start = findChar(grid, "S");
  const goal = findChar(grid, "G");
  if (!start || !goal) return false;
  const w = grid[0].length;
  const h = grid.length;
  const visited = Array.from({length: h}, () => Array(w).fill(false));
  const queue = [[start.col, start.row]];
  visited[start.row][start.col] = true;
  while (queue.length) {
    const [c, r] = queue.shift();
    if (c === goal.col && r === goal.row) return true;
    for (const [dc, dr] of [[1,0],[-1,0],[0,1],[0,-1]]) {
      const nc = c + dc, nr = r + dr;
      if (nc < 0 || nc >= w || nr < 0 || nr >= h) continue;
      if (visited[nr][nc]) continue;
      if (grid[nr][nc] === "#") continue;
      visited[nr][nc] = true;
      queue.push([nc, nr]);
    }
  }
  return false;
}
LEVELS.forEach((g, i) => {
  console.assert(isSolvable(g), `레벨 ${i+1}이 풀이 불가능합니다`);
});
```

브라우저 새로고침. assert 실패가 있다면 해당 레벨의 LEVELS 데이터를 수정해 시작에서 목표까지 갈 수 있게 고친 뒤 다시 검증.

- [ ] **Step 6: 커밋**

```bash
cd /Users/joel.b/work/cynthia
git add index.html
git commit -m "feat: 6개 레벨 데이터와 부팅시 검증 로직 추가"
```

---

## Task 3: GameState 초기화

**Files:**
- Modify: `/Users/joel.b/work/cynthia/index.html` (script 영역)

- [ ] **Step 1: GameState 모듈 추가**

LEVELS / findChar 정의 뒤, 부팅 검증 블록 **앞**에 추가:

```js
// ── 4. GameState ─────────────────────────────────────────
const GameState = {
  levelIndex: 0,
  grid: null,         // 현재 레벨 그리드 (배열)
  width: 0,
  height: 0,
  cat: {
    col: 0, row: 0,   // 격자 좌표
    px: 0, py: 0,     // 픽셀 좌표 (보간용)
    dir: "right",     // "left" | "right" | "up" | "down"
  },
  goal: { col: 0, row: 0, kind: "fish" },
  mode: "playing",    // "playing" | "won" | "finale"
  modeUntil: 0,       // 모드 자동전환 타임스탬프 (ms)
  anim: null,         // { fromPx, fromPy, toPx, toPy, startMs } 이동 중일 때만
};

function loadLevel(index) {
  const g = LEVELS[index];
  GameState.levelIndex = index;
  GameState.grid = g.slice();
  GameState.width = g[0].length;
  GameState.height = g.length;
  const s = findChar(g, "S");
  const e = findChar(g, "G");
  GameState.cat.col = s.col;
  GameState.cat.row = s.row;
  GameState.cat.px = s.col * CONFIG.cellSize;
  GameState.cat.py = s.row * CONFIG.cellSize;
  GameState.cat.dir = "right";
  GameState.goal.col = e.col;
  GameState.goal.row = e.row;
  GameState.goal.kind = goalKindFor(index);
  GameState.mode = "playing";
  GameState.modeUntil = 0;
  GameState.anim = null;

  const label = document.getElementById("level-label");
  if (label) label.textContent = String(index + 1);
}
```

- [ ] **Step 2: 부팅 시 레벨 1 로드**

부팅 검증 블록 **뒤**에 추가:

```js
loadLevel(0);
console.log("GameState 초기화:", GameState);
```

- [ ] **Step 3: 수동 검증**

브라우저 새로고침. 콘솔에서:
- `GameState 초기화: ...` 출력 확인
- `GameState.cat.col`, `GameState.cat.row` 가 레벨 1의 S 위치(col=1, row=1)인지 콘솔에서 직접 입력해 확인
- `GameState.goal.kind === "fish"`

- [ ] **Step 4: 커밋**

```bash
cd /Users/joel.b/work/cynthia
git add index.html
git commit -m "feat: GameState와 loadLevel 함수 추가"
```

---

## Task 4: Renderer - 미로와 캐릭터 그리기

**Files:**
- Modify: `/Users/joel.b/work/cynthia/index.html` (script + canvas)

- [ ] **Step 1: Renderer 모듈 추가**

GameState 정의 뒤에 추가:

```js
// ── 6. Renderer ──────────────────────────────────────────
const Renderer = {
  canvas: null,
  ctx: null,

  init() {
    this.canvas = document.getElementById("game");
    this.ctx = this.canvas.getContext("2d");
    this.resize();
    window.addEventListener("resize", () => this.resize());
  },

  resize() {
    // 미로가 캔버스에 딱 맞도록 cellSize를 동적 계산
    const margin = 32;
    const maxW = Math.min(window.innerWidth - margin, 720);
    const maxH = window.innerHeight - 160;
    const side = Math.min(maxW, maxH);
    const cells = Math.max(GameState.width, GameState.height);
    CONFIG.cellSize = Math.floor(side / cells);
    this.canvas.width = CONFIG.cellSize * GameState.width;
    this.canvas.height = CONFIG.cellSize * GameState.height;
    // 캐릭터 픽셀 좌표 갱신
    GameState.cat.px = GameState.cat.col * CONFIG.cellSize;
    GameState.cat.py = GameState.cat.row * CONFIG.cellSize;
  },

  draw() {
    const ctx = this.ctx;
    const cs = CONFIG.cellSize;
    // 배경
    ctx.fillStyle = CONFIG.color.floor;
    ctx.fillRect(0, 0, this.canvas.width, this.canvas.height);
    // 벽
    for (let r = 0; r < GameState.height; r++) {
      for (let c = 0; c < GameState.width; c++) {
        if (GameState.grid[r][c] === "#") {
          ctx.fillStyle = CONFIG.color.wall;
          ctx.fillRect(c*cs, r*cs, cs, cs);
          ctx.fillStyle = CONFIG.color.wallShadow;
          ctx.fillRect(c*cs, r*cs + cs - 4, cs, 4);
        }
      }
    }
    // 목표물
    const goalEmoji = GameState.goal.kind === "fish" ? "🐟" : "🥛";
    this._drawEmoji(goalEmoji, GameState.goal.col * cs, GameState.goal.row * cs, cs);
    // 고양이
    this._drawCat();
  },

  _drawEmoji(emoji, x, y, size) {
    const ctx = this.ctx;
    ctx.font = `${Math.floor(size * 0.8)}px serif`;
    ctx.textBaseline = "middle";
    ctx.textAlign = "center";
    ctx.fillText(emoji, x + size/2, y + size/2);
  },

  _drawCat() {
    const ctx = this.ctx;
    const cs = CONFIG.cellSize;
    const cx = GameState.cat.px + cs/2;
    const cy = GameState.cat.py + cs/2;
    ctx.save();
    if (GameState.cat.dir === "left") {
      ctx.translate(cx, cy);
      ctx.scale(-1, 1);
      ctx.translate(-cx, -cy);
    }
    ctx.font = `${Math.floor(cs * 0.8)}px serif`;
    ctx.textBaseline = "middle";
    ctx.textAlign = "center";
    ctx.fillText("🐱", cx, cy);
    ctx.restore();
  },
};
```

- [ ] **Step 2: 부팅시 Renderer 초기화 및 1회 draw**

기존 `loadLevel(0); console.log(...)` 다음 줄에 추가:

```js
Renderer.init();
Renderer.draw();
```

- [ ] **Step 3: 수동 검증**

브라우저 새로고침. 다음을 화면에서 확인:
- 갈색 벽과 노란빛 바닥으로 미로가 그려짐
- 🐱 고양이가 좌상단 근처(col=1, row=1) 위치
- 🐟 생선이 우하단 근처(col=3, row=3) 위치
- 헤더에 "레벨 1"

브라우저 창 크기를 좁혔다 넓혔다 해보고, 미로가 비율 유지하며 캔버스에 잘 들어맞는지 확인.

- [ ] **Step 4: 커밋**

```bash
cd /Users/joel.b/work/cynthia
git add index.html
git commit -m "feat: Renderer 추가 - 미로/고양이/목표물 그리기"
```

---

## Task 5: Input - 기본 키 입력과 격자 이동 (보간 없음)

**Files:**
- Modify: `/Users/joel.b/work/cynthia/index.html` (script 영역)

- [ ] **Step 1: 이동 가능 판정 함수 추가**

Renderer 정의 앞에 추가:

```js
// ── 5. canMoveTo ─────────────────────────────────────────
function canMoveTo(col, row) {
  if (col < 0 || col >= GameState.width) return false;
  if (row < 0 || row >= GameState.height) return false;
  return GameState.grid[row][col] !== "#";
}
```

- [ ] **Step 2: Input 모듈 추가**

Renderer 정의 뒤에 추가:

```js
// ── 7. Input ─────────────────────────────────────────────
const Input = {
  pendingDir: null,   // 다음에 처리할 방향 (1단계 버퍼)
  heldKey: null,      // 현재 꾹 누른 키
  lastRepeatAt: 0,
  pressedAt: 0,

  init() {
    window.addEventListener("keydown", (e) => this._onKeyDown(e));
    window.addEventListener("keyup", (e) => this._onKeyUp(e));
    window.addEventListener("blur", () => this._reset());
  },

  _onKeyDown(e) {
    const dir = this._keyToDir(e.key);
    if (!dir) return;
    e.preventDefault();
    if (this.heldKey !== e.key) {
      // 새로 눌림 → 즉시 1회 이동 시도
      this.heldKey = e.key;
      this.pressedAt = performance.now();
      this.lastRepeatAt = this.pressedAt;
      this.pendingDir = dir;
    }
  },

  _onKeyUp(e) {
    if (e.key === this.heldKey) {
      this.heldKey = null;
    }
  },

  _reset() {
    this.heldKey = null;
    this.pendingDir = null;
  },

  _keyToDir(key) {
    switch (key) {
      case "ArrowLeft":  return "left";
      case "ArrowRight": return "right";
      case "ArrowUp":    return "up";
      case "ArrowDown":  return "down";
      default: return null;
    }
  },

  // 자동반복: 꾹 누른 채로 일정 시간이 지나면 pendingDir 재발행
  pump(nowMs) {
    if (!this.heldKey) return;
    if (this.pendingDir) return; // 아직 미처리 입력이 있으면 패스
    const sincePress = nowMs - this.pressedAt;
    if (sincePress < CONFIG.repeatDelayMs) return;
    if (nowMs - this.lastRepeatAt >= CONFIG.repeatMs) {
      this.lastRepeatAt = nowMs;
      this.pendingDir = this._keyToDir(this.heldKey);
    }
  },

  consume() {
    const d = this.pendingDir;
    this.pendingDir = null;
    return d;
  },
};
```

- [ ] **Step 3: Game 메인 루프 추가**

Input 정의 뒤에 추가:

```js
// ── 8. Game ──────────────────────────────────────────────
const Game = {
  start() {
    loadLevel(0);
    Renderer.init();
    Input.init();
    requestAnimationFrame((t) => this._tick(t));
  },

  _tick(nowMs) {
    Input.pump(nowMs);
    if (GameState.mode === "playing") {
      const dir = Input.consume();
      if (dir) this._tryMove(dir);
    }
    Renderer.draw();
    requestAnimationFrame((t) => this._tick(t));
  },

  _tryMove(dir) {
    let dc = 0, dr = 0;
    if (dir === "left")  dc = -1;
    if (dir === "right") dc = +1;
    if (dir === "up")    dr = -1;
    if (dir === "down")  dr = +1;
    const nc = GameState.cat.col + dc;
    const nr = GameState.cat.row + dr;
    GameState.cat.dir = dir;
    if (!canMoveTo(nc, nr)) return;
    // 일단 즉시 이동 (보간은 Task 6에서)
    GameState.cat.col = nc;
    GameState.cat.row = nr;
    GameState.cat.px = nc * CONFIG.cellSize;
    GameState.cat.py = nr * CONFIG.cellSize;
  },
};
```

- [ ] **Step 4: 부팅 코드를 Game.start() 호출로 교체**

기존의 직접 호출 부분:
```js
loadLevel(0);
console.log("GameState 초기화:", GameState);
Renderer.init();
Renderer.draw();
```
을 다음으로 교체:
```js
window.addEventListener("DOMContentLoaded", () => {
  Game.start();
  console.log("게임 시작");
});
```

- [ ] **Step 5: canMoveTo 단위 검증 추가**

부팅 검증 블록(레벨 BFS 아래)에 추가:

```js
// canMoveTo 검증 (레벨 1 기준)
loadLevel(0);
console.assert(canMoveTo(1, 1) === true, "(1,1)은 빈칸");
console.assert(canMoveTo(0, 0) === false, "(0,0)은 벽");
console.assert(canMoveTo(2, 2) === false, "(2,2)는 벽(#)");
console.assert(canMoveTo(-1, 0) === false, "음수 좌표");
console.assert(canMoveTo(99, 99) === false, "범위 밖");
console.log("canMoveTo 검증 완료");
```

- [ ] **Step 6: 수동 검증**

브라우저 새로고침. 캔버스를 클릭(포커스)하고:
- ← ↑ → ↓ 키로 고양이가 한 칸씩 즉시 점프 이동 (보간 없이)
- 벽 방향 키는 무시되지만, 다른 방향은 즉시 반응
- 왼쪽 키 누르면 🐱 좌우 반전
- 키 꾹 누르면 약 0.2초 후부터 0.18초 간격으로 자동 이동
- 콘솔에 assert 실패 없음

- [ ] **Step 7: 커밋**

```bash
cd /Users/joel.b/work/cynthia
git add index.html
git commit -m "feat: 키보드 입력과 즉시 격자 이동 + 메인 루프"
```

---

## Task 6: 부드러운 이동 보간 애니메이션

**Files:**
- Modify: `/Users/joel.b/work/cynthia/index.html` (script 영역)

- [ ] **Step 1: Game._tryMove를 보간 시작 로직으로 변경**

기존 `_tryMove`를 다음으로 교체:

```js
  _tryMove(dir) {
    if (GameState.anim) return;
    let dc = 0, dr = 0;
    if (dir === "left")  dc = -1;
    if (dir === "right") dc = +1;
    if (dir === "up")    dr = -1;
    if (dir === "down")  dr = +1;
    const nc = GameState.cat.col + dc;
    const nr = GameState.cat.row + dr;
    GameState.cat.dir = dir;
    if (!canMoveTo(nc, nr)) return;
    GameState.anim = {
      fromPx: GameState.cat.px,
      fromPy: GameState.cat.py,
      toPx: nc * CONFIG.cellSize,
      toPy: nr * CONFIG.cellSize,
      toCol: nc,
      toRow: nr,
      startMs: performance.now(),
    };
  },
```

- [ ] **Step 2: 매 틱마다 애니메이션 진행**

Game._tick의 `Renderer.draw()` **앞**에 다음을 추가:

```js
    this._stepAnim(nowMs);
```

그리고 Game 객체 안에 `_stepAnim` 메소드를 추가:

```js
  _stepAnim(nowMs) {
    const a = GameState.anim;
    if (!a) return;
    const t = Math.min(1, (nowMs - a.startMs) / CONFIG.moveAnimMs);
    // ease-in-out 보간
    const e = t < 0.5 ? 2*t*t : 1 - Math.pow(-2*t+2, 2)/2;
    GameState.cat.px = a.fromPx + (a.toPx - a.fromPx) * e;
    GameState.cat.py = a.fromPy + (a.toPy - a.fromPy) * e;
    if (t >= 1) {
      GameState.cat.col = a.toCol;
      GameState.cat.row = a.toRow;
      GameState.cat.px = a.toPx;
      GameState.cat.py = a.toPy;
      GameState.anim = null;
    }
  },
```

- [ ] **Step 3: 이동 중 입력 버퍼링**

Game._tick에서 `dir = Input.consume(); if (dir) this._tryMove(dir);`를 다음으로 교체:

```js
      if (!GameState.anim) {
        const dir = Input.consume();
        if (dir) this._tryMove(dir);
      }
```

- [ ] **Step 4: 수동 검증**

브라우저 새로고침. 다음을 확인:
- 방향키 누르면 고양이가 약 0.12초에 걸쳐 부드럽게 미끄러지듯 이동
- 이동 중 다른 방향키를 눌러도 현재 이동 완료 후에 적용 (입력 버퍼 1단계)
- 꾹 누르고 있으면 자연스럽게 연속 이동

- [ ] **Step 5: 커밋**

```bash
cd /Users/joel.b/work/cynthia
git add index.html
git commit -m "feat: 이동 보간 애니메이션 (120ms ease-in-out)"
```

---

## Task 7: 승리 판정과 레벨 전환

**Files:**
- Modify: `/Users/joel.b/work/cynthia/index.html` (script 영역)

- [ ] **Step 1: 승리 판정 추가**

`_stepAnim` 끝부분 (애니메이션이 완료되는 `if (t >= 1)` 블록)에서, `GameState.anim = null;` **다음에** 다음 코드를 추가:

```js
      // 승리 판정
      if (a.toCol === GameState.goal.col && a.toRow === GameState.goal.row) {
        Game._enterWon(nowMs);
      }
```

- [ ] **Step 2: 승리 모드 진입 함수 추가**

Game 객체에 `_enterWon` 메소드 추가:

```js
  _enterWon(nowMs) {
    const isFinale = GameState.levelIndex === LEVELS.length - 1;
    GameState.mode = isFinale ? "finale" : "won";
    GameState.modeUntil = nowMs + (isFinale ? CONFIG.finaleHoldMs : CONFIG.winHoldMs);
  },
```

- [ ] **Step 3: 모드별 자동 전환 처리**

Game._tick의 `if (GameState.mode === "playing") { ... }` 블록 **뒤**에 다음을 추가:

```js
    if (GameState.mode === "won" && nowMs >= GameState.modeUntil) {
      loadLevel(GameState.levelIndex + 1);
      Renderer.resize();
    } else if (GameState.mode === "finale" && nowMs >= GameState.modeUntil) {
      loadLevel(0);
      Renderer.resize();
    }
```

- [ ] **Step 4: Renderer.draw에 승리 메시지 오버레이 추가**

`Renderer.draw` 함수의 끝(`_drawCat()` 호출 뒤)에 다음을 추가:

```js
    if (GameState.mode === "won" || GameState.mode === "finale") {
      this._drawWinOverlay();
    }
```

그리고 Renderer 객체에 `_drawWinOverlay` 메소드 추가:

```js
  _drawWinOverlay() {
    const ctx = this.ctx;
    const w = this.canvas.width, h = this.canvas.height;
    ctx.save();
    ctx.fillStyle = "rgba(255, 255, 255, 0.6)";
    ctx.fillRect(0, 0, w, h);
    ctx.fillStyle = CONFIG.color.text;
    ctx.font = `bold ${Math.floor(w * 0.1)}px sans-serif`;
    ctx.textAlign = "center";
    ctx.textBaseline = "middle";
    const msg = GameState.mode === "finale" ? "모두 끝났어요!" : "잘했어요!";
    ctx.fillText(msg, w/2, h/2);
    ctx.restore();
  },
```

- [ ] **Step 5: 수동 검증**

브라우저 새로고침. 레벨 1에서 생선까지 이동.
확인:
- 생선에 도달하면 화면이 살짝 밝아지고 "잘했어요!" 큰 글자 표시
- 약 1.5초 후 레벨 2로 자동 전환 (헤더 "레벨 2"가 되어야 함)
- 레벨 2는 우유 🥛, 더 큰 미로

레벨 6까지 빠르게 클리어해서 (벽이 풀이를 막지 않는다면) "모두 끝났어요!" 메시지 확인 후 레벨 1로 복귀 확인.

만약 진행하기 너무 귀찮으면 콘솔에서 `GameState.levelIndex = 5; loadLevel(5); Renderer.resize();` 입력하여 직접 점프해 마지막 레벨 동작 확인.

- [ ] **Step 6: 커밋**

```bash
cd /Users/joel.b/work/cynthia
git add index.html
git commit -m "feat: 승리 판정과 레벨 자동 전환 + 종료 메시지"
```

---

## Task 8: 승리 파티클 효과

**Files:**
- Modify: `/Users/joel.b/work/cynthia/index.html` (script 영역)

- [ ] **Step 1: GameState에 파티클 배열 추가**

GameState 객체에 필드 추가 (`anim: null,` 다음 줄):
```js
  particles: [],     // 승리 파티클들
```

- [ ] **Step 2: 파티클 생성 함수 추가**

Game._enterWon 함수 안에서, `GameState.mode = ...` 다음에 다음을 추가:

```js
    // 파티클 생성: 8방향 ⭐
    GameState.particles = [];
    const cx = (GameState.cat.col + 0.5) * CONFIG.cellSize;
    const cy = (GameState.cat.row + 0.5) * CONFIG.cellSize;
    for (let i = 0; i < 8; i++) {
      const angle = (i / 8) * Math.PI * 2;
      GameState.particles.push({
        x: cx, y: cy,
        vx: Math.cos(angle) * 4,
        vy: Math.sin(angle) * 4,
        emoji: "⭐",
        bornMs: nowMs,
      });
    }
```

- [ ] **Step 3: 파티클 업데이트 함수 추가**

Game 객체에 메소드 추가:

```js
  _stepParticles(nowMs) {
    if (GameState.particles.length === 0) return;
    const lifeMs = 1000;
    GameState.particles = GameState.particles.filter((p) => {
      const age = nowMs - p.bornMs;
      if (age >= lifeMs) return false;
      p.x += p.vx;
      p.y += p.vy;
      return true;
    });
  },
```

Game._tick에서 `this._stepAnim(nowMs);` 뒤에 호출 추가:
```js
    this._stepParticles(nowMs);
```

- [ ] **Step 4: 파티클 렌더링**

Renderer 객체의 `draw` 함수 안, `_drawWinOverlay()` 호출 **앞**에 다음 추가:

```js
    this._drawParticles();
```

그리고 `_drawParticles` 메소드 추가:

```js
  _drawParticles() {
    const ctx = this.ctx;
    const size = Math.floor(CONFIG.cellSize * 0.5);
    ctx.font = `${size}px serif`;
    ctx.textBaseline = "middle";
    ctx.textAlign = "center";
    for (const p of GameState.particles) {
      ctx.fillText(p.emoji, p.x, p.y);
    }
  },
```

- [ ] **Step 5: 레벨 전환 시 파티클 초기화**

`loadLevel` 함수 끝에 `GameState.particles = [];` 추가.

- [ ] **Step 6: 수동 검증**

브라우저 새로고침. 레벨 1 클리어.
확인: 생선 도달 직후 ⭐ 8개가 고양이 위치에서 방사형으로 퍼지며 약 1초간 표시. 다음 레벨로 넘어가면 파티클이 정리됨.

- [ ] **Step 7: 커밋**

```bash
cd /Users/joel.b/work/cynthia
git add index.html
git commit -m "feat: 승리시 8방향 별 파티클 효과"
```

---

## Task 9: 효과음 (Web Audio API)

**Files:**
- Modify: `/Users/joel.b/work/cynthia/index.html` (script 영역)

- [ ] **Step 1: Audio 모듈 추가**

CONFIG 정의 뒤, LEVELS 정의 앞에 추가:

```js
// ── 2. Audio ─────────────────────────────────────────────
const Audio = {
  ctx: null,

  _ensure() {
    if (this.ctx) return this.ctx;
    try {
      const AC = window.AudioContext || window.webkitAudioContext;
      if (!AC) return null;
      this.ctx = new AC();
      return this.ctx;
    } catch (_) {
      return null;
    }
  },

  // 단일 톤 재생
  tone(freq, durMs, when = 0, gain = 0.08) {
    const ctx = this._ensure();
    if (!ctx) return;
    const t0 = ctx.currentTime + when;
    const osc = ctx.createOscillator();
    const g = ctx.createGain();
    osc.type = "sine";
    osc.frequency.value = freq;
    g.gain.setValueAtTime(0, t0);
    g.gain.linearRampToValueAtTime(gain, t0 + 0.01);
    g.gain.linearRampToValueAtTime(0, t0 + durMs/1000);
    osc.connect(g).connect(ctx.destination);
    osc.start(t0);
    osc.stop(t0 + durMs/1000 + 0.02);
  },

  move() {
    this.tone(660, 80);
  },

  win() {
    // 도(C5)-미(E5)-솔(G5)-도(C6) 아르페지오
    const notes = [523.25, 659.25, 783.99, 1046.50];
    notes.forEach((f, i) => this.tone(f, 150, i * 0.13, 0.10));
  },
};
```

- [ ] **Step 2: 이동 성공 시 효과음**

Game._tryMove 함수 안, 보간 애니메이션을 시작하는 `GameState.anim = { ... };` 객체 할당 **뒤**에 다음을 추가:

```js
    Audio.move();
```

- [ ] **Step 3: 승리 시 멜로디**

Game._enterWon 함수 안, 파티클 생성 코드 **뒤**에 다음을 추가:

```js
    Audio.win();
```

- [ ] **Step 4: 수동 검증**

브라우저 새로고침 (스피커 켜기). 캔버스 클릭 후:
- 방향키로 이동할 때마다 작은 "톡" 소리 (한 칸 이동 = 한 번)
- 벽에 막히면 소리 없음
- 목표 도달시 도-미-솔-도 짧은 멜로디
- 첫 키 입력 전에는 (브라우저 정책상) 소리 안 나도 정상

- [ ] **Step 5: 커밋**

```bash
cd /Users/joel.b/work/cynthia
git add index.html
git commit -m "feat: Web Audio API로 이동 톤과 승리 멜로디 추가"
```

---

## Task 10: 최종 통합 검증 및 마무리

**Files:**
- Modify: `/Users/joel.b/work/cynthia/index.html` (필요 시 미세 조정)

- [ ] **Step 1: 전체 플레이 시나리오 검증**

`open /Users/joel.b/work/cynthia/index.html`

시나리오대로 확인 (스펙 8장 기반):

1. 더블클릭(브라우저 열기)으로 바로 게임이 표시되는가?
2. 방향키 4개로 고양이가 한 칸씩 부드럽게 움직이는가?
3. 벽으로 향하면 움직이지 않고 다른 방향은 정상인가?
4. 키를 꾹 누르면 자동 반복으로 계속 움직이는가?
5. 목표 도달 시 메시지 + 파티클 + 멜로디가 모두 나오는가?
6. 약 1.5초 후 다음 레벨로 자동 전환되는가?
7. 레벨 6까지 진행했을 때 "모두 끝났어요!" 메시지가 약 2초 표시되고 레벨 1로 복귀하는가?
8. 다른 키(Enter, Space, 문자 등)는 무시되는가?
9. 브라우저 창 크기를 바꿔도 레이아웃이 깨지지 않는가?
10. 다른 탭으로 이동 후 돌아왔을 때, 키가 떨어진 채로 자동 반복이 멈춰 있는가?

- [ ] **Step 2: 콘솔 에러 점검**

브라우저 콘솔(F12)을 열고 한 게임 라운드(레벨 1~6)를 완주.
- 빨간 에러 메시지 없는지 확인
- assert 실패 없음 확인

- [ ] **Step 3: 발견된 문제 수정**

위 시나리오에서 실패한 항목이 있다면, 해당 동작을 담당하는 모듈을 찾아 수정. 수정 후 다시 처음부터 시나리오 재검증.

- [ ] **Step 4: 콘솔 로그 정리 (선택)**

스펙 7장 "콘솔에 에러 로그를 남기지 않는다" 원칙에 따라, 개발 중 추가한 `console.log("게임 시작")` 같은 진단용 로그를 제거하거나 주석 처리. `console.assert`는 자체 검증용이므로 유지.

- [ ] **Step 5: 최종 커밋**

```bash
cd /Users/joel.b/work/cynthia
git add index.html
git commit -m "chore: 최종 통합 검증 및 정리"
```

- [ ] **Step 6: 사용자에게 결과 전달**

다음을 사용자에게 보고:
- 게임 파일 위치: `/Users/joel.b/work/cynthia/index.html`
- 실행 방법: Finder에서 더블클릭, 또는 `open index.html`
- 직접 시연한 시나리오 결과 (실제 실행 결과를 보고하는 것이지, "should work"는 금지)
- 알려진 제약 (모바일 미지원 등)

---

## 부록: 모듈 간 의존성 다이어그램

```
   CONFIG ──────┐
                ▼
   LEVELS ──► GameState ◄── Audio
                │
                ▼
           Renderer ◄── (canvas DOM)
                ▲
                │
   Input ──► Game ──► requestAnimationFrame loop
```

- CONFIG: 모든 모듈에서 참조하지만 변경하지 않음 (cellSize는 Renderer.resize만 갱신)
- GameState: 단일 전역 상태. 다른 모듈은 모두 이를 읽고/씀
- Audio: 독립적, 다른 모듈에서 호출만
- Renderer: GameState를 읽고 그림. 쓰지 않음. canvas만 변경
- Input: 키 상태와 pendingDir 보유. Game이 consume
- Game: 모든 모듈 조정 (오케스트레이션)
