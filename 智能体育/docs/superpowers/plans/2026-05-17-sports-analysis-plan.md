# 智能体育训练分析系统 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 构建一个单页面的实时运动分析 demo，通过摄像头+MediaPipe Pose 实现深蹲、俯卧撑、引体向上的动作分析。

**Architecture:** 单文件 index.html，包含 HTML/CSS/JS。通过 getUserMedia 获取摄像头流，MediaPipe Pose 识别 33 个骨骼关键点，Canvas 叠加绘制骨骼，纯 JS 计算关节角度和动作分析，Chart.js 绘制角度历史曲线。

**Tech Stack:** HTML5, CSS3, Vanilla JS, MediaPipe Pose (CDN), Chart.js (CDN)

---

## 文件结构

```
智能体育/
+-- index.html    # 所有代码
```

单文件，每个任务逐步构建同一个文件。

---

### Task 1: HTML 骨架 + CSS 布局

**Files:**
- Create: `智能体育/index.html`

- [ ] **Step 1: 创建完整的 HTML 骨架和 CSS**

写入 `index.html`：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>智能体育训练分析系统</title>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.18/wasm"></script>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
<style>
  :root {
    --bg: #0f1923;
    --panel: #1a2332;
    --border: #2a3a4a;
    --accent: #00d4aa;
    --good: #00e676;
    --warn: #ffd740;
    --bad: #ff5252;
    --text: #e0e0e0;
    --text-dim: #8899aa;
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    font-family: 'Segoe UI', system-ui, sans-serif;
    background: var(--bg);
    color: var(--text);
    height: 100vh;
    overflow: hidden;
  }
  .app { display: flex; height: 100vh; gap: 12px; padding: 12px; }
  .left-panel {
    flex: 0 0 640px;
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  .camera-wrap {
    background: #000;
    border-radius: 8px;
    overflow: hidden;
    position: relative;
    width: 640px;
    height: 480px;
    border: 2px solid var(--border);
  }
  .camera-wrap video { width: 100%; height: 100%; object-fit: cover; }
  .camera-wrap canvas {
    position: absolute; top: 0; left: 0;
    width: 100%; height: 100%;
  }
  .right-panel {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 12px;
    min-width: 360px;
  }
  .exercise-selector {
    display: flex;
    gap: 8px;
  }
  .ex-btn {
    flex: 1;
    padding: 10px;
    border: 2px solid var(--border);
    border-radius: 8px;
    background: var(--panel);
    color: var(--text-dim);
    font-size: 16px;
    cursor: pointer;
    transition: all 0.2s;
  }
  .ex-btn.active {
    border-color: var(--accent);
    color: var(--accent);
    font-weight: bold;
  }
  .ex-btn:hover { border-color: var(--accent); }
  .metrics-panel {
    background: var(--panel);
    border-radius: 8px;
    padding: 16px;
    border: 1px solid var(--border);
    flex: 1;
  }
  .metrics-panel h3 { color: var(--accent); margin-bottom: 12px; font-size: 14px; text-transform: uppercase; letter-spacing: 1px; }
  .metric-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 8px 0;
    border-bottom: 1px solid var(--border);
  }
  .metric-label { color: var(--text-dim); font-size: 13px; }
  .metric-value { font-size: 18px; font-weight: bold; font-variant-numeric: tabular-nums; }
  .metric-value.good { color: var(--good); }
  .metric-value.warn { color: var(--warn); }
  .metric-value.bad { color: var(--bad); }
  .phase-badge {
    display: inline-block;
    padding: 3px 10px;
    border-radius: 12px;
    font-size: 12px;
    font-weight: bold;
  }
  .phase-badge.eccentric { background: rgba(0,212,170,0.2); color: var(--accent); }
  .phase-badge.concentric { background: rgba(0,230,118,0.2); color: var(--good); }
  .phase-badge.rest { background: rgba(136,153,170,0.2); color: var(--text-dim); }
  .count-display {
    text-align: center;
    padding: 10px;
    background: rgba(0,212,170,0.1);
    border-radius: 8px;
    margin: 8px 0;
  }
  .count-num { font-size: 48px; font-weight: bold; color: var(--accent); line-height: 1; }
  .count-label { font-size: 11px; color: var(--text-dim); }
  .score-stars { font-size: 20px; letter-spacing: 2px; }
  .chart-panel {
    background: var(--panel);
    border-radius: 8px;
    padding: 12px;
    border: 1px solid var(--border);
    height: 200px;
  }
  .chart-panel canvas { width: 100%; height: 100%; }
  .feedback-bar {
    background: var(--panel);
    border-radius: 8px;
    padding: 12px 16px;
    border: 1px solid var(--border);
    min-height: 48px;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .feedback-icon { font-size: 20px; }
  .feedback-text { font-size: 14px; }
  .feedback-text.warn { color: var(--warn); }
  .feedback-text.bad { color: var(--bad); }
  .feedback-text.good { color: var(--good); }
  .start-overlay {
    position: absolute;
    top: 0; left: 0; width: 100%; height: 100%;
    background: rgba(0,0,0,0.7);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 10;
  }
  .start-btn {
    padding: 14px 40px;
    background: var(--accent);
    color: #000;
    border: none;
    border-radius: 8px;
    font-size: 18px;
    font-weight: bold;
    cursor: pointer;
  }
  .start-btn:hover { opacity: 0.9; }
  .summary-modal {
    display: none;
    position: absolute;
    top: 0; left: 0; width: 100%; height: 100%;
    background: rgba(0,0,0,0.85);
    z-index: 20;
    align-items: center;
    justify-content: center;
  }
  .summary-modal.show { display: flex; }
  .summary-card {
    background: var(--panel);
    border-radius: 12px;
    padding: 24px;
    border: 2px solid var(--accent);
    max-width: 480px;
    width: 90%;
  }
  .summary-card h2 { color: var(--accent); margin-bottom: 16px; }
  .summary-row { display: flex; justify-content: space-between; padding: 6px 0; }
  .suggestion { background: rgba(255,215,64,0.1); border-radius: 8px; padding: 12px; margin-top: 12px; color: var(--warn); }
  .suggestion li { margin: 4px 0 4px 16px; font-size: 13px; }
  .hidden { display: none !important; }
  @keyframes blink { 50% { opacity: 0.3; } }
  .blink { animation: blink 0.6s ease-in-out infinite; }
</style>
</head>
<body>

<div class="app">
  <div class="left-panel">
    <div class="camera-wrap" id="cameraWrap">
      <video id="video" autoplay playsinline></video>
      <canvas id="canvas"></canvas>
      <div class="start-overlay" id="startOverlay">
        <button class="start-btn" id="startBtn">开始训练</button>
      </div>
      <div class="summary-modal" id="summaryModal">
        <div class="summary-card" id="summaryCard"></div>
      </div>
    </div>
    <div class="feedback-bar" id="feedbackBar">
      <span class="feedback-icon">💡</span>
      <span class="feedback-text" id="feedbackText">点击"开始训练"以启动摄像头</span>
    </div>
  </div>

  <div class="right-panel">
    <div class="exercise-selector" id="exerciseSelector">
      <button class="ex-btn active" data-ex="squat">🏋️ 深蹲</button>
      <button class="ex-btn" data-ex="pushup">💪 俯卧撑</button>
      <button class="ex-btn" data-ex="pullup">🧗 引体向上</button>
    </div>
    <div class="metrics-panel" id="metricsPanel">
      <h3>实时指标</h3>
      <div class="count-display">
        <div class="count-num" id="countNum">0</div>
        <div class="count-label">完成次数 / 目标 12 次</div>
      </div>
      <div class="metric-row">
        <span class="metric-label" id="angleLabel">膝角</span>
        <span class="metric-value" id="angleValue">--°</span>
      </div>
      <div class="metric-row">
        <span class="metric-label" id="secondaryLabel">脊柱角</span>
        <span class="metric-value" id="secondaryValue">--°</span>
      </div>
      <div class="metric-row">
        <span class="metric-label">阶段</span>
        <span class="phase-badge rest" id="phaseBadge">准备中</span>
      </div>
      <div class="metric-row">
        <span class="metric-label">评分</span>
        <span class="score-stars" id="scoreStars">☆☆☆☆☆</span>
      </div>
    </div>
    <div class="chart-panel">
      <canvas id="angleChart"></canvas>
    </div>
  </div>
</div>

<script>
// ===== 全局状态 =====
const state = {
  running: false,
  exercise: 'squat',
  count: 0,
  phase: 'rest',
  phaseFrame: 0,
  angleHistory: [],
  problemFlags: {},
  repInProgress: false,
  repMinAngle: 180,
  repMaxAngle: 0,
  setStartTime: 0,
};
</script>
</body>
</html>
```

- [ ] **Step 2: 在浏览器中打开验证布局**

```bash
start "" "C:\Users\LENOVO\Desktop\智能体育\index.html"
```

检查：三个面板布局正确、深色主题显示、按钮可切换 active 状态。

---

### Task 2: 摄像头 + MediaPipe Pose 集成

**Files:**
- Modify: `智能体育/index.html` — 替换 `<script>` 末尾，添加 camera/mediapipe 代码

- [ ] **Step 1: 在 `<script>` 末尾替换为完整脚本（含摄像头和 MediaPipe）**

先找到 `</script>` 标签前的内容，替换为：

```javascript
// ===== 全局状态 =====
const state = {
  running: false,
  exercise: 'squat',
  count: 0,
  phase: 'rest',
  phaseFrame: 0,
  angleHistory: [],
  problemFlags: {},
  repInProgress: false,
  repMinAngle: 180,
  repMaxAngle: 0,
};

// ===== DOM 引用 =====
const $ = id => document.getElementById(id);
const video = $('video');
const canvas = $('canvas');
const ctx = canvas.getContext('2d');
const startBtn = $('startBtn');
const startOverlay = $('startOverlay');
const feedbackText = $('feedbackText');
const countNum = $('countNum');
const phaseBadge = $('phaseBadge');
const angleValue = $('angleValue');
const secondaryValue = $('secondaryValue');
const scoreStars = $('scoreStars');
const angleLabel = $('angleLabel');
const secondaryLabel = $('secondaryLabel');
const summaryModal = $('summaryModal');
const summaryCard = $('summaryCard');

// ===== 摄像头 =====
async function startCamera() {
  const stream = await navigator.mediaDevices.getUserMedia({
    video: { width: 640, height: 480, facingMode: 'user' },
    audio: false
  });
  video.srcObject = stream;
  await video.play();
  // 等待视频元数据加载
  await new Promise(r => video.onloadedmetadata = r);
  canvas.width = video.videoWidth;
  canvas.height = video.videoHeight;
}

// ===== MediaPipe Pose =====
let poseDetector = null;

async function initPose() {
  const vision = await FilesetResolver.forVisionTasks(
    'https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.18/wasm'
  );
  poseDetector = await PoseLandmarker.createFromOptions(vision, {
    baseOptions: {
      modelAssetPath: 'https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_heavy/float16/1/pose_landmarker_heavy.task',
      delegate: 'GPU',
    },
    runningMode: 'VIDEO',
    numPoses: 1,
  });
}

async function loadMediaPipeModules() {
  // tasks-vision 的 FilesetResolver 和 PoseLandmarker 通过 CDN script 标签暴露在全局
  // 需要在 script 标签加载后可用
}

// ===== 主循环 =====
let lastVideoTime = -1;

async function detectLoop() {
  if (!state.running) {
    requestAnimationFrame(detectLoop);
    return;
  }

  const now = performance.now();
  if (video.currentTime !== lastVideoTime) {
    lastVideoTime = video.currentTime;
    const result = poseDetector.detectForVideo(video, now);
    if (result.landmarks && result.landmarks.length > 0) {
      const landmarks = result.landmarks[0];
      drawSkeleton(landmarks);
      const analysis = analyzePose(landmarks, state.exercise);
      updateUI(analysis);
      updateChart();
      checkFeedback(analysis);
    }
  }

  requestAnimationFrame(detectLoop);
}

// ===== 启动/停止 =====
startBtn.addEventListener('click', async () => {
  try {
    await startCamera();
    await initPose();
    state.running = true;
    startOverlay.classList.add('hidden');
    feedbackText.textContent = '准备开始训练，请进入画面';
    feedbackText.className = 'feedback-text';
    detectLoop();
  } catch (err) {
    console.error(err);
    feedbackText.textContent = '摄像头启动失败：' + err.message;
    feedbackText.className = 'feedback-text bad';
  }
});

// ===== 练习切换 =====
document.querySelectorAll('.ex-btn').forEach(btn => {
  btn.addEventListener('click', () => {
    document.querySelectorAll('.ex-btn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    state.exercise = btn.dataset.ex;
    resetSet();
  });
});

function resetSet() {
  state.count = 0;
  state.phase = 'rest';
  state.repInProgress = false;
  state.angleHistory = [];
  state.problemFlags = {};
  lastVideoTime = -1;
  updateLabels();
}

function updateLabels() {
  const labels = {
    squat: { primary: '膝角', secondary: '脊柱角' },
    pushup: { primary: '肘角', secondary: '身体直线度' },
    pullup: { primary: '肘角', secondary: '下巴位置' },
  };
  const l = labels[state.exercise];
  angleLabel.textContent = l.primary;
  secondaryLabel.textContent = l.secondary;
}

updateLabels();
```

- [ ] **Step 2: 验证摄像头和 MediaPipe 加载**

在浏览器打开 index.html，点击"开始训练"：
- 应弹出摄像头权限请求
- 允许后视频画面应显示在左侧面板
- 控制台不应有 MediaPipe 相关报错

---

### Task 3: 角度计算 + 骨骼绘制

**Files:**
- Modify: `智能体育/index.html` — 添加到 `<script>` 区域

- [ ] **Step 1: 在脚本中添加角度计算工具函数**

在 `lastVideoTime` 变量后添加：

```javascript
// ===== 数学工具 =====
function getAngle(a, b, c) {
  // 以 b 为顶点，计算 a-b-c 的夹角（度）
  const ab = { x: a.x - b.x, y: a.y - b.y };
  const cb = { x: c.x - b.x, y: c.y - b.y };
  const dot = ab.x * cb.x + ab.y * cb.y;
  const magAB = Math.sqrt(ab.x * ab.x + ab.y * ab.y);
  const magCB = Math.sqrt(cb.x * cb.x + cb.y * cb.y);
  if (magAB * magCB === 0) return 180;
  const cosAngle = Math.max(-1, Math.min(1, dot / (magAB * magCB)));
  return Math.round(Math.acos(cosAngle) * 180 / Math.PI);
}

function getMidpoint(a, b) {
  return { x: (a.x + b.x) / 2, y: (a.y + b.y) / 2 };
}

function getVerticalAngle(a, b) {
  // ab 线段与垂线（y轴）的夹角
  const dx = b.x - a.x;
  const dy = b.y - a.y;
  const mag = Math.sqrt(dx * dx + dy * dy);
  if (mag === 0) return 0;
  return Math.round(Math.acos(Math.abs(dy) / mag) * 180 / Math.PI);
}
```

- [ ] **Step 2: 在脚本中添加骨骼绘制函数**

```javascript
// ===== 骨骼绘制 =====
const SKELETON_CONNECTIONS = [
  // 躯干
  [11, 12], [11, 23], [12, 24], [23, 24],
  // 左臂
  [11, 13], [13, 15],
  // 右臂
  [12, 14], [14, 16],
  // 左腿
  [23, 25], [25, 27],
  // 右腿
  [24, 26], [26, 28],
  // 面部
  [0, 1], [0, 2], [1, 3], [2, 4],
];

const JOINT_COLORS = {
  head: '#ff6b9d',
  torso: '#4ecdc4',
  armL: '#ffe66d',
  armR: '#ff8c42',
  legL: '#6bcb77',
  legR: '#4d96ff',
};

function getJointGroup(idx) {
  if (idx <= 10) return 'head';
  if (idx >= 11 && idx <= 12) return 'torso';
  if (idx >= 13 && idx <= 14) return 'armL';
  if (idx >= 15 && idx <= 16) return 'armR';
  if (idx >= 23 && idx <= 24) return 'torso';
  if (idx >= 25 && idx <= 26) return 'legL';
  if (idx >= 27 && idx <= 28) return 'legR';
  return 'torso';
}

function drawSkeleton(landmarks) {
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  // 画连接线
  for (const [i, j] of SKELETON_CONNECTIONS) {
    const a = landmarks[i];
    const b = landmarks[j];
    if (a.visibility > 0.5 && b.visibility > 0.5) {
      ctx.beginPath();
      ctx.moveTo(a.x * canvas.width, a.y * canvas.height);
      ctx.lineTo(b.x * canvas.width, b.y * canvas.height);
      ctx.strokeStyle = 'rgba(255,255,255,0.6)';
      ctx.lineWidth = 2;
      ctx.stroke();
    }
  }

  // 画关键点
  for (let i = 0; i < landmarks.length; i++) {
    const lm = landmarks[i];
    if (lm.visibility > 0.5) {
      const x = lm.x * canvas.width;
      const y = lm.y * canvas.height;
      const color = JOINT_COLORS[getJointGroup(i)] || '#fff';
      ctx.beginPath();
      ctx.arc(x, y, 4, 0, 2 * Math.PI);
      ctx.fillStyle = color;
      ctx.fill();
      ctx.strokeStyle = 'rgba(0,0,0,0.3)';
      ctx.lineWidth = 1;
      ctx.stroke();
    }
  }
}
```

- [ ] **Step 3: 验证骨骼绘制**

在浏览器中打开页面，启动摄像头，站在画面中。确认骨骼线和关键点正常叠加显示在视频上。

---

### Task 4: 动作分析引擎（三个动作）

**Files:**
- Modify: `智能体育/index.html` — 添加到 `<script>` 区域

- [ ] **Step 1: 添加分析主函数和各动作分析逻辑**

在 `drawSkeleton` 函数之后添加：

```javascript
// ===== 动作分析 =====
function analyzePose(landmarks, exerciseType) {
  switch (exerciseType) {
    case 'squat': return analyzeSquat(landmarks);
    case 'pushup': return analyzePushup(landmarks);
    case 'pullup': return analyzePullup(landmarks);
    default: return {};
  }
}

function analyzeSquat(lm) {
  const hipL = lm[23], hipR = lm[24];
  const kneeL = lm[25], kneeR = lm[26];
  const ankleL = lm[27], ankleR = lm[28];
  const shoulderL = lm[11], shoulderR = lm[12];
  const footL = lm[31], footR = lm[32];

  const hip = getMidpoint(hipL, hipR);
  const shoulder = getMidpoint(shoulderL, shoulderR);

  const kneeAngleL = getAngle(hipL, kneeL, ankleL);
  const kneeAngleR = getAngle(hipR, kneeR, ankleR);
  const kneeAngle = Math.round((kneeAngleL + kneeAngleR) / 2);

  const spineAngle = getVerticalAngle(hip, shoulder);

  // 膝盖超前检测（膝 x 坐标 vs 脚尖 x 坐标）
  const kneeOverToeL = kneeL.x > footL.x ? 'left' : null;
  const kneeOverToeR = kneeR.x < footR.x ? 'right' : null;
  const kneeOverToe = kneeOverToeL || kneeOverToeR;

  const problems = [];
  if (kneeAngle > 90 && state.phase === 'eccentric') {
    problems.push({ type: 'depth', msg: '深度不足，再蹲低一点！', level: 'warn' });
  }
  if (spineAngle > 30) {
    problems.push({ type: 'back', msg: '背部过于前倾，挺直腰背！', level: 'bad' });
  }
  if (kneeOverToe) {
    problems.push({ type: 'knee', msg: '膝盖过度超脚尖', level: 'warn' });
  }

  return {
    primaryAngle: kneeAngle,
    secondaryAngle: spineAngle,
    primaryLabel: '膝角',
    secondaryLabel: '脊柱角',
    problems,
    phaseDetection: (angle) => {
      // 膝角 < 80° 视为下蹲到位，开始站起
      if (angle < 80 && state.phase !== 'concentric') return 'eccentric';
      if (angle > 150 && state.phase === 'concentric') return 'concentric';
      return state.phase;
    },
  };
}

function analyzePushup(lm) {
  const shoulderL = lm[11], shoulderR = lm[12];
  const elbowL = lm[13], elbowR = lm[14];
  const wristL = lm[15], wristR = lm[16];
  const hipL = lm[23], hipR = lm[24];
  const ankleL = lm[27], ankleR = lm[28];

  const shoulder = getMidpoint(shoulderL, shoulderR);
  const hip = getMidpoint(hipL, hipR);
  const ankle = getMidpoint(ankleL, ankleR);

  const elbowAngleL = getAngle(shoulderL, elbowL, wristL);
  const elbowAngleR = getAngle(shoulderR, elbowR, wristR);
  const elbowAngle = Math.round((elbowAngleL + elbowAngleR) / 2);

  // 身体直线度：肩-髋-踝夹角，180° 为完全直线
  const bodyAlignment = getAngle(shoulder, hip, ankle);

  // 塌腰检测：髋 y 偏离肩-踝连线的比例
  const expectedHipY = (shoulder.y + ankle.y) / 2;
  const hipSag = Math.abs(hip.y - expectedHipY);
  const isSagging = hipSag > 0.05;

  const problems = [];
  if (bodyAlignment < 160) {
    problems.push({ type: 'alignment', msg: '身体不直，收紧核心！', level: 'bad' });
  }
  if (isSagging) {
    problems.push({ type: 'sag', msg: '塌腰了！收紧腹部和臀部', level: 'bad' });
  }
  if (elbowAngle > 90 && state.phase === 'eccentric') {
    problems.push({ type: 'depth', msg: '下降不够深，继续往下！', level: 'warn' });
  }

  return {
    primaryAngle: elbowAngle,
    secondaryAngle: bodyAlignment,
    primaryLabel: '肘角',
    secondaryLabel: '身体直线度',
    problems,
    phaseDetection: (angle) => {
      if (angle < 80 && state.phase !== 'concentric') return 'eccentric';
      if (angle > 150 && state.phase === 'concentric') return 'concentric';
      return state.phase;
    },
  };
}

function analyzePullup(lm) {
  const shoulderL = lm[11], shoulderR = lm[12];
  const elbowL = lm[13], elbowR = lm[14];
  const wristL = lm[15], wristR = lm[16];
  const nose = lm[0];
  const hipL = lm[23], hipR = lm[24];

  const elbowAngleL = getAngle(shoulderL, elbowL, wristL);
  const elbowAngleR = getAngle(shoulderR, elbowR, wristR);
  const elbowAngle = Math.round((elbowAngleL + elbowAngleR) / 2);

  // 下巴过杆：鼻子 y 是否低于手腕 y（低于 = 下巴超过横杆）
  const wristY = (wristL.y + wristR.y) / 2;
  const chinOverBar = nose.y < wristY;

  // 身体摆动：髋部 x 坐标的变化
  const hipX = (hipL.x + hipR.x) / 2;
  if (!state._hipHistory) state._hipHistory = [];
  state._hipHistory.push(hipX);
  if (state._hipHistory.length > 30) state._hipHistory.shift();
  let swing = 0;
  if (state._hipHistory.length > 5) {
    const mean = state._hipHistory.reduce((a, b) => a + b, 0) / state._hipHistory.length;
    const variance = state._hipHistory.reduce((sum, x) => sum + (x - mean) ** 2, 0) / state._hipHistory.length;
    swing = Math.sqrt(variance);
  }

  const problems = [];
  if (!chinOverBar && state.phase === 'eccentric') {
    problems.push({ type: 'chin', msg: '下巴未过杆，再拉高一点！', level: 'warn' });
  }
  if (swing > 0.03) {
    problems.push({ type: 'swing', msg: '身体摆动过大，控制核心！', level: 'warn' });
  }
  if (elbowAngle > 100 && state.phase === 'eccentric') {
    problems.push({ type: 'elbow', msg: '手臂弯曲不足', level: 'warn' });
  }

  return {
    primaryAngle: elbowAngle,
    secondaryAngle: chinOverBar ? 1 : 0, // 1=下巴过杆, 0=未过
    primaryLabel: '肘角',
    secondaryLabel: '下巴过杆',
    problems,
    phaseDetection: (angle) => {
      if (angle < 70 && state.phase !== 'concentric') return 'eccentric';
      if (angle > 150 && state.phase === 'concentric') return 'concentric';
      return state.phase;
    },
  };
}
```

- [ ] **Step 2: 验证分析逻辑**

在浏览器中模拟三个动作，检查控制台是否有错误输出（此时 UI 尚未对接，先确认代码不报错）。

---

### Task 5: UI 更新 + Chart.js + 反馈系统

**Files:**
- Modify: `智能体育/index.html` — 添加到 `<script>` 区域

- [ ] **Step 1: 添加 UI 更新函数和图表初始化**

在分析函数之后添加：

```javascript
// ===== 图表 =====
let angleChart = null;
function initChart() {
  const chartCtx = document.getElementById('angleChart').getContext('2d');
  angleChart = new Chart(chartCtx, {
    type: 'line',
    data: {
      labels: [],
      datasets: [{
        label: '角度',
        data: [],
        borderColor: '#00d4aa',
        backgroundColor: 'rgba(0,212,170,0.1)',
        borderWidth: 2,
        fill: true,
        pointRadius: 0,
        tension: 0.2,
      }],
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      animation: false,
      scales: {
        x: { display: false },
        y: {
          min: 0,
          max: 180,
          grid: { color: 'rgba(255,255,255,0.05)' },
          ticks: { color: '#8899aa', stepSize: 45 },
        },
      },
      plugins: {
        legend: { display: false },
      },
    },
  });
}

function updateChart() {
  if (!angleChart) return;
  const maxPoints = 100;
  const labels = angleChart.data.labels;
  const data = angleChart.data.datasets[0].data;

  if (state.angleHistory.length === 0) return;
  const latest = state.angleHistory[state.angleHistory.length - 1];

  labels.push('');
  data.push(latest);
  if (labels.length > maxPoints) { labels.shift(); data.shift(); }
  angleChart.update();
}

// ===== UI 更新 =====
let lastProblems = [];

function updateUI(analysis) {
  if (!analysis || analysis.primaryAngle === undefined) return;

  const { primaryAngle, secondaryAngle, primaryLabel, secondaryLabel, problems, phaseDetection } = analysis;

  // 记录角度历史
  state.angleHistory.push(primaryAngle);
  if (state.angleHistory.length > 100) state.angleHistory.shift();

  // 阶段检测
  const newPhase = phaseDetection(primaryAngle);
  if (newPhase === 'eccentric' && state.phase !== 'eccentric') {
    state.phase = 'eccentric';
    state.phaseFrame = 0;
    state.repInProgress = true;
    state.repMinAngle = 180;
  } else if (newPhase !== state.phase && state.phase === 'eccentric') {
    // 过渡到向心
  }
  state.phaseFrame++;

  // 计数逻辑
  if (state.repInProgress && primaryAngle < state.repMinAngle) {
    state.repMinAngle = primaryAngle;
  }
  if (state.repInProgress && primaryAngle > 150 && state.repMinAngle < 180) {
    // 完成一次动作
    state.count++;
    state.repInProgress = false;
    playBeep();
  }

  // 更新 DOM
  countNum.textContent = state.count;
  const angleEl = angleValue;
  angleEl.textContent = primaryAngle + '°';
  angleEl.className = 'metric-value ' + (
    primaryAngle < 70 ? 'good' : primaryAngle < 90 ? 'warn' : ''
  );

  if (state.exercise === 'pullup') {
    secondaryValue.textContent = secondaryAngle === 1 ? '已完成 ✓' : '未过杆 ✗';
    secondaryValue.className = 'metric-value ' + (secondaryAngle === 1 ? 'good' : 'warn');
  } else {
    secondaryValue.textContent = secondaryAngle + '°';
    secondaryValue.className = 'metric-value';
  }

  // 阶段徽章
  phaseBadge.textContent = state.phase === 'eccentric'
    ? (state.exercise === 'pullup' ? '拉起' : state.exercise === 'squat' ? '离心 ▼' : '下降')
    : state.phase === 'concentric'
    ? (state.exercise === 'pullup' ? '下落' : state.exercise === 'squat' ? '向心 ▲' : '推起')
    : '准备中';
  phaseBadge.className = 'phase-badge ' + (
    state.phase === 'eccentric' ? 'eccentric' : state.phase === 'concentric' ? 'concentric' : 'rest'
  );

  // 评分
  const score = Math.min(5, Math.max(1, 5 - problems.length));
  const stars = '★'.repeat(score) + '☆'.repeat(5 - score);
  scoreStars.textContent = stars;

  lastProblems = problems;
}

function checkFeedback(analysis) {
  if (!analysis) return;
  const problems = analysis.problems || [];
  if (problems.length > 0) {
    const p = problems[0];
    feedbackText.textContent = p.msg;
    feedbackText.className = 'feedback-text ' + p.level;
  } else {
    feedbackText.textContent = state.phase === 'eccentric'
      ? '动作进行中，继续保持！'
      : '姿势良好，准备下一个动作';
    feedbackText.className = 'feedback-text good';
  }
}

// ===== 声音反馈 =====
function playBeep() {
  try {
    const actx = new (window.AudioContext || window.webkitAudioContext)();
    const osc = actx.createOscillator();
    const gain = actx.createGain();
    osc.connect(gain);
    gain.connect(actx.destination);
    osc.frequency.value = 880;
    gain.gain.value = 0.1;
    osc.start();
    osc.stop(actx.currentTime + 0.12);
  } catch(e) { /* 音频不可用时忽略 */ }
}

// ===== 组间汇总 =====
let summaryTimer = null;

function checkSetComplete() {
  if (state.count >= 12) {
    state.running = false;
    showSummary();
  }
}

function showSummary() {
  const avgAngle = state.angleHistory.length > 0
    ? Math.round(state.angleHistory.reduce((a, b) => a + b, 0) / state.angleHistory.length)
    : '--';
  const problemCount = lastProblems.length;
  const suggestions = generateSuggestions(state.exercise, lastProblems, avgAngle);

  summaryCard.innerHTML = `
    <h2>训练总结</h2>
    <div class="summary-row"><span>动作类型</span><span>${exerciseName(state.exercise)}</span></div>
    <div class="summary-row"><span>完成次数</span><span>${state.count} 次</span></div>
    <div class="summary-row"><span>平均角度</span><span>${avgAngle}°</span></div>
    <div class="summary-row"><span>问题数</span><span>${problemCount}</span></div>
    <div class="suggestion">
      <strong>改进建议：</strong>
      <ul>${suggestions.map(s => '<li>' + s + '</li>').join('')}</ul>
    </div>
    <button class="start-btn" style="margin-top:16px;width:100%" onclick="restartTraining()">重新开始</button>
  `;
  summaryModal.classList.add('show');
}

function exerciseName(ex) {
  return { squat: '深蹲', pushup: '俯卧撑', pullup: '引体向上' }[ex] || ex;
}

function generateSuggestions(exercise, problems, avgAngle) {
  const tips = [];
  const problemTypes = problems.map(p => p.type);

  if (exercise === 'squat') {
    if (problemTypes.includes('depth')) tips.push('加大下蹲幅度，目标膝角 70-80°');
    if (problemTypes.includes('back')) tips.push('收紧核心，保持背部挺直，减少身体前倾');
    if (problemTypes.includes('knee')) tips.push('注意膝盖不要超过脚尖，重心放在脚后跟');
    if (tips.length === 0) tips.push('动作完成得很好！可以尝试增加负重或加快节奏');
  } else if (exercise === 'pushup') {
    if (problemTypes.includes('depth')) tips.push('加大下降幅度，胸部接近地面，目标肘角 70-80°');
    if (problemTypes.includes('alignment')) tips.push('收紧核心和臀部，保持身体成一条直线');
    if (problemTypes.includes('sag')) tips.push('避免塌腰，想象腹部被一拳打中的感觉收紧');
    if (tips.length === 0) tips.push('俯卧撑姿态不错！可以尝试窄距或负重');
  } else if (exercise === 'pullup') {
    if (problemTypes.includes('chin')) tips.push('拉起时确保下巴超过横杆高度，爆发力向上');
    if (problemTypes.includes('swing')) tips.push('减少身体摆动，用背部肌肉发力而非借力摆动');
    if (problemTypes.includes('elbow')) tips.push('注意手臂充分弯曲，感受背阔肌收缩');
    if (tips.length === 0) tips.push('引体向上完成得很标准！可以尝试宽握或负重');
  }

  if (avgAngle !== '--' && avgAngle > 100) {
    tips.unshift('整体动作幅度偏小，建议减小目标次数，先保证每次动作质量');
  }

  return tips;
}

function restartTraining() {
  summaryModal.classList.remove('show');
  state.running = true;
  state.count = 0;
  state.phase = 'rest';
  state.repInProgress = false;
  state.angleHistory = [];
  state.problemFlags = {};
  state.repMinAngle = 180;
  lastVideoTime = -1;
  countNum.textContent = '0';
  phaseBadge.textContent = '准备中';
  phaseBadge.className = 'phase-badge rest';
  angleValue.textContent = '--°';
  angleValue.className = 'metric-value';
  secondaryValue.textContent = '--°';
  secondaryValue.className = 'metric-value';
  scoreStars.textContent = '☆☆☆☆☆';
  feedbackText.textContent = '准备开始新一轮训练';
  feedbackText.className = 'feedback-text';
  detectLoop();
}

// ===== 暴露 restartTraining 到全局作用域 =====
window.restartTraining = restartTraining;
```

- [ ] **Step 2: 初始化图表和标签**

确保 `<script>` 底部调用初始化：

```javascript
// ===== 初始化 =====
function init() {
  updateLabels();
  initChart();
}

init();
```

- [ ] **Step 3: 端到端验证**

打开页面 → 启动摄像头 → 做深蹲动作 → 验证：
- 角度数值实时更新
- 阶段正确切换（离心/向心）
- 次数正确计数
- 图表实时滚动
- 问题出现时底部显示红色/黄色提示
- 完成运动时有蜂鸣声

---

### Task 6: 最终集成与多动作切换

**Files:**
- Modify: `智能体育/index.html` — 最终调整

- [ ] **Step 1: 确保动作切换正常工作**

验证 `resetSet()` 在切换动作时正确处理所有状态的文档：

在 `resetSet` 函数中添加图表重置：

```javascript
function resetSet() {
  state.count = 0;
  state.phase = 'rest';
  state.phaseFrame = 0;
  state.repInProgress = false;
  state.angleHistory = [];
  state.problemFlags = {};
  state.repMinAngle = 180;
  state.repMaxAngle = 0;
  lastVideoTime = -1;
  if (state._hipHistory) state._hipHistory = [];
  // 重置 UI
  countNum.textContent = '0';
  phaseBadge.textContent = '准备中';
  phaseBadge.className = 'phase-badge rest';
  angleValue.textContent = '--°';
  angleValue.className = 'metric-value';
  secondaryValue.textContent = '--°';
  secondaryValue.className = 'metric-value';
  scoreStars.textContent = '☆☆☆☆☆';
  feedbackText.textContent = '已切换到' + exerciseName(state.exercise);
  feedbackText.className = 'feedback-text';
  // 重置图表
  if (angleChart) {
    angleChart.data.labels = [];
    angleChart.data.datasets[0].data = [];
    angleChart.update();
  }
  updateLabels();
}
```

- [ ] **Step 2: 处理 MediaPipe 未检测到人的情况**

在 `detectLoop` 中添加空检测处理：

```javascript
async function detectLoop() {
  if (!state.running) {
    requestAnimationFrame(detectLoop);
    return;
  }

  const now = performance.now();
  if (video.currentTime !== lastVideoTime) {
    lastVideoTime = video.currentTime;
    const result = poseDetector.detectForVideo(video, now);
    if (result.landmarks && result.landmarks.length > 0) {
      const landmarks = result.landmarks[0];
      drawSkeleton(landmarks);
      const analysis = analyzePose(landmarks, state.exercise);
      updateUI(analysis);
      updateChart();
      checkFeedback(analysis);
      checkSetComplete();
    } else {
      // 未检测到人
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      feedbackText.textContent = '未检测到人体，请站在画面中央';
      feedbackText.className = 'feedback-text warn';
    }
  }

  requestAnimationFrame(detectLoop);
}
```

- [ ] **Step 3: 处理深蹲阶段检测逻辑修正**

替换 `analyzeSquat` 中的 `phaseDetection`，使用更精确的状态机：

```javascript
// squat 的 phaseDetection 替换为：
phaseDetection: (angle) => {
  if (angle < 80 && state.phase !== 'concentric') {
    return 'eccentric'; // 下蹲中
  }
  if (angle > 150 && state.phase === 'eccentric') {
    return 'concentric'; // 站起
  }
  return state.phase;
},
```

- [ ] **Step 4: 完整端到端测试**

三组动作全部测试：
1. 深蹲 12 次 → 弹出总结报告
2. 切换到俯卧撑 → 做 12 次 → 弹出总结报告
3. 切换到引体向上 → 做 12 次 → 弹出总结报告
4. 验证动作切换时状态正确重置
5. 验证离开画面时提示 "未检测到人体"

---

## 测试清单

在完成所有任务后，逐项验证：

- [ ] 页面加载正常，三面板布局正确
- [ ] 点击"开始训练"弹出摄像头权限
- [ ] 摄像头画面显示，骨骼线叠加正常
- [ ] 深蹲：膝角实时显示，阶段切换正确，计数准确
- [ ] 俯卧撑：肘角实时显示，阶段切换正确，计数准确
- [ ] 引体向上：肘角显示，下巴过杆检测，计数准确
- [ ] 角度历史曲线实时滚动
- [ ] 问题提示（深度不足、弓背等）及时显示
- [ ] 动作完成有蜂鸣提示
- [ ] 完成 12 次后显示总结报告
- [ ] 动作切换时指标标签和状态正确重置
- [ ] 离开画面时提示 "未检测到人体"
- [ ] Chrome/Edge 浏览器兼容
