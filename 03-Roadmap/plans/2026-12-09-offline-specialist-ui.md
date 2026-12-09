# Offline Specialist Console UI (`web/`) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the `<150 KB`, zero-build, zero-cloud HTML5 Canvas + JS offline Specialist Monitoring Console served directly by `gateway/server.py`, featuring smooth `2D Statutory Schematic ↔ 2.5D Axonometric Isometric` morphing, live airflow velocity particles, pulsing Stage A `[N1↔N2]` hazard bracket, Stage B `x_s ± 2σ_x` confidence capsule, Explainable Physics Strip-Chart (`u_B(t)` shaded integral vs deconvolved $\hat{C}_B(t)$), 5-Gate status LEDs, strict `LIVE HARDWARE LOCK` mode, and a 1-click Slide 4 Trial CSV Logger.

**Architecture:** Vanilla ES6 modules (`web/index.html`, `web/styles.css`, `web/map_canvas.js`, `web/strip_chart.js`, `web/app.js`) consuming `/api/state`, `/ws`, `/api/sim/*`, and `/api/trials/*` over local loopback or RPi hotspot. Zero CDN fonts, zero npm build step, zero WebGL overhead — guarantees `60 FPS` on Raspberry Pi 4 and offline demo laptops.

**Tech Stack:** Vanilla HTML5 `<canvas>`, CSS Grid, ES6 JavaScript, Playwright / `pytest` static & UI verification.

**Spec:**
- `Obsidian Vault/Projects/PranRakshak/01-Architecture/Mine-Digital-Clone-And-Simulator-Spec.md`
- `Obsidian Vault/Projects/PranRakshak/03-Roadmap/Stage-3-PPT-And-Video-Submission-Blueprint.md`

## Global Constraints

- Total static bundle (`web/*`) MUST stay strictly `<150 KB` with **zero external CDN links** (works 100% offline with Wi-Fi disabled).
- Projection math MUST implement exact smooth blend $\lambda \in [0, 1]$:
  $X_{\text{screen}} = (1 - \lambda)x + \lambda(x - y)\cos 30^\circ$, $Y_{\text{screen}} = (1 - \lambda)y + \lambda((x + y)\sin 30^\circ - \kappa_z z)$.
- When `state.mode === "live"`, the Sandbox/Fault-Injection Drawer MUST stay completely hidden and top bar MUST show a green **`LIVE BLE HARDWARE LOCK`** badge + live received `11B` PDU counter (satisfies Stage 3 Slide 3 `(no simulations!)` clarity).
- Sensor fault (`sensor_fault === true`) or lost node (`lost === true`) MUST render explicit Amber/Red **`SENSOR FAULT`** / **`NODE LOST`** pills — NEVER show green `"Safe"`.

---

### Task 1: Offline Control-Room Shell, Emergency Banner, 5-Gate LEDs & Trial Logger

**Files:**
- Create: `web/index.html`
- Create: `web/styles.css`
- Test: `tests/test_web_assets.py`

**Interfaces:**
- Consumes: `/api/state`, `/api/trials/record`, `/api/trials/export.csv` from `gateway/server.py`.
- Produces: DOM element IDs required by `map_canvas.js`, `strip_chart.js`, and `app.js`: `#modeBadge`, `#pduCounter`, `#dispatchBanner`, `#btnToggleView`, `#mineCanvas`, `#stripCanvas`, `#gateLeds`, `#sandboxDrawer`, `#trialForm`.

- [ ] **Step 1: Write failing asset & offline-hygiene test (`tests/test_web_assets.py`)**

```python
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
WEB = ROOT / "web"


def test_web_bundle_under_150kb_and_zero_external_cdns():
    files = ["index.html", "styles.css", "map_canvas.js", "strip_chart.js", "app.js"]
    total_bytes = 0
    for name in files:
        p = WEB / name
        assert p.exists(), f"Missing {p}"
        text = p.read_text(encoding="utf-8")
        total_bytes += len(text.encode("utf-8"))
        assert "http://" not in text and "https://" not in text, f"External URL found in {name}"
    assert total_bytes < 150_000, f"Web bundle exceeded 150 KB ({total_bytes} B)"
```

- [ ] **Step 2: Run pytest to verify failure**

Run: `pytest tests/test_web_assets.py -v`
Expected: FAIL (`AssertionError: Missing web/index.html`).

- [ ] **Step 3: Create `web/index.html` and `web/styles.css`**

```html
<!-- web/index.html -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PRAN RAKSHAK — Offline Mine Digital Clone</title>
  <link rel="stylesheet" href="/styles.css">
</head>
<body>
  <header class="topbar">
    <div class="brand">
      <span class="dot"></span>
      <strong>PRAN RAKSHAK</strong>
      <span class="sub" id="mineTitle">Loading topology…</span>
    </div>
    <div class="controls">
      <span class="badge" id="modeBadge">OFFLINE</span>
      <span class="pill" id="pduCounter">PDUs: 0</span>
      <button id="btnToggleView" class="btn">Switch to 2.5D Isometric</button>
      <a href="/api/trials/export.csv" class="btn btn-outline" download="trials_slide4.csv">Export Slide 4 CSV</a>
    </div>
  </header>

  <section id="dispatchBanner" class="banner nominal">
    ALL ZONES NOMINAL · Waiting for BLE Mesh telemetry…
  </section>

  <main class="workspace">
    <aside id="sandboxDrawer" class="panel drawer hidden">
      <h3>Digital Twin Sandbox</h3>
      <label>Segment
        <select id="simSeg"><option value="S1">S1 (N1 → N2)</option></select>
      </label>
      <label>Leak Position x (m): <span id="simXVal">0.90</span>
        <input id="simX" type="range" min="0.15" max="1.65" step="0.05" value="0.90">
      </label>
      <label>Leak Strength (ppm @ u1): <span id="simQVal">500</span>
        <input id="simQ" type="range" min="200" max="1200" step="50" value="500">
      </label>
      <div class="btn-row">
        <button id="btnInjectSteady" class="btn btn-danger">Inject Steady Leak</button>
        <button id="btnInjectPuff" class="btn btn-amber">Inject 3s Puff</button>
      </div>
      <div class="btn-row">
        <button id="btnFaultN2" class="btn btn-outline">Toggle N2 Fault</button>
        <button id="btnClearSim" class="btn">Reset All</button>
      </div>
    </aside>

    <section class="panel map-panel">
      <div class="panel-hdr">
        <span>Tunnel Ventilation &amp; Pinpoint Viewport</span>
        <span id="viewHint">2D Statutory Schematic</span>
      </div>
      <canvas id="mineCanvas"></canvas>
    </section>

    <section class="right-col">
      <div class="panel">
        <div class="panel-hdr">
          <span>Explainable Physics Strip-Chart (Node B)</span>
          <span class="legend"><i class="sw cyan"></i> u(t) m/s &nbsp; <i class="sw red"></i> Ĉ(t) ppm</span>
        </div>
        <canvas id="stripCanvas"></canvas>
        <div id="gateLeds" class="gates"></div>
      </div>

      <div class="panel">
        <div class="panel-hdr"><span>Stage 3 Empirical Trial Logger (Slide 4)</span></div>
        <form id="trialForm" class="trial-form">
          <input id="trialLabel" placeholder="T01" value="T01" required>
          <select id="trialPort">
            <option value="P1">P1 (0.35 m)</option>
            <option value="P2" selected>P2 (0.90 m)</option>
            <option value="P3">P3 (1.45 m)</option>
          </select>
          <input id="trialLatA" type="number" step="0.1" value="2.5" title="Stage A Latency (s)">
          <button type="submit" class="btn">Log Trial</button>
        </form>
        <div id="trialStatus" class="muted"></div>
      </div>
    </section>
  </main>

  <script type="module" src="/app.js"></script>
</body>
</html>
```

```css
/* web/styles.css */
:root {
  --bg: #0b1120;
  --panel: #111827;
  --border: #1e293b;
  --text: #e2e8f0;
  --muted: #94a3b8;
  --cyan: #38bdf8;
  --amber: #f59e0b;
  --red: #ef4444;
  --green: #10b981;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
body {
  font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
  background: var(--bg);
  color: var(--text);
  height: 100vh;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}
.topbar {
  display: flex; justify-content: space-between; align-items: center;
  padding: 10px 16px; background: #0f172a; border-bottom: 1px solid var(--border);
}
.brand { display: flex; align-items: center; gap: 10px; }
.brand .dot { width: 10px; height: 10px; border-radius: 50%; background: var(--green); }
.brand .sub { color: var(--muted); font-size: 0.85rem; }
.controls { display: flex; align-items: center; gap: 8px; }
.badge { padding: 4px 10px; border-radius: 999px; font-size: 0.75rem; font-weight: 700; background: #064e3b; color: #6ee7b7; }
.badge.sandbox { background: #451a03; color: #fcd34d; }
.pill { font-family: monospace; font-size: 0.8rem; color: var(--cyan); background: #0c4a6e; padding: 4px 8px; border-radius: 6px; }
.btn { background: #0284c7; color: #fff; border: none; padding: 6px 11px; border-radius: 6px; cursor: pointer; font-weight: 600; font-size: 0.8rem; text-decoration: none; }
.btn-outline { background: transparent; border: 1px solid #334155; color: var(--text); }
.btn-danger { background: #dc2626; }
.btn-amber { background: #d97706; }

.banner { padding: 10px 16px; font-weight: 700; font-size: 0.92rem; letter-spacing: 0.01em; }
.banner.nominal { background: #064e3b; color: #d1fae5; }
.banner.stage-a { background: #7c2d12; color: #ffedd5; }
.banner.stage-b { background: #7f1d1d; color: #fee2e2; }
.banner.fault { background: #78350f; color: #fef3c7; }

.workspace { flex: 1; display: flex; gap: 10px; padding: 10px; min-height: 0; }
.panel { background: var(--panel); border: 1px solid var(--border); border-radius: 8px; display: flex; flex-direction: column; padding: 10px; }
.panel-hdr { display: flex; justify-content: space-between; font-size: 0.8rem; font-weight: 700; color: var(--muted); margin-bottom: 8px; text-transform: uppercase; }
.drawer { width: 240px; gap: 10px; }
.drawer.hidden { display: none; }
.drawer label { display: flex; flex-direction: column; gap: 4px; font-size: 0.82rem; color: var(--muted); }
.btn-row { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; }
.map-panel { flex: 1.5; min-width: 0; }
.right-col { flex: 1; display: flex; flex-direction: column; gap: 10px; min-width: 320px; }
#mineCanvas { flex: 1; width: 100%; height: 100%; display: block; }
#stripCanvas { width: 100%; height: 220px; display: block; }
.gates { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 8px; }
.gate-chip { font-size: 0.72rem; font-weight: 700; padding: 3px 7px; border-radius: 4px; background: #1e293b; color: var(--muted); }
.gate-chip.pass { background: #064e3b; color: #6ee7b7; }
.gate-chip.fail { background: #7f1d1d; color: #fca5a5; }
.sw { display: inline-block; width: 9px; height: 9px; border-radius: 2px; }
.sw.cyan { background: var(--cyan); }
.sw.red { background: var(--red); }
.trial-form { display: grid; grid-template-columns: 64px 1fr 68px auto; gap: 6px; }
.trial-form input, .trial-form select, .drawer select { background: #0f172a; border: 1px solid #334155; color: var(--text); padding: 5px 7px; border-radius: 5px; }
.muted { font-size: 0.78rem; color: var(--muted); margin-top: 6px; }
```

---

### Task 2: Unified `2D Schematic ↔ 2.5D Axonometric` Canvas Renderer (`web/map_canvas.js`)

**Files:**
- Create: `web/map_canvas.js`

**Interfaces:**
- Consumes: `topology` dict + `solver` state dict + `sim` snapshot (optional).
- Produces: `export class MineMapCanvas { constructor(canvas); setTopology(topo); toggleIsometric(); updateState(solver, sim); }`

- [ ] **Step 1: Implement `web/map_canvas.js` with smooth $\lambda \in [0, 1]$ projection, airflow particles, Stage A bracket, Stage B `±2σ_x` capsule, and fault pills**

```javascript
// web/map_canvas.js
const COS30 = Math.cos(Math.PI / 6);
const SIN30 = Math.sin(Math.PI / 6);

export class MineMapCanvas {
  constructor(canvas) {
    this.canvas = canvas;
    this.ctx = canvas.getContext("2d");
    this.topo = null;
    this.solver = null;
    this.sim = null;
    this.lambda = 0.0;
    this.targetLambda = 0.0;
    this.particles = Array.from({ length: 28 }, (_, i) => ({ t: i / 28 }));
    this._loop = this._loop.bind(this);
    requestAnimationFrame(this._loop);
  }

  setTopology(topo) {
    this.topo = topo;
  }

  toggleIsometric() {
    this.targetLambda = this.targetLambda > 0.5 ? 0.0 : 1.0;
    return this.targetLambda > 0.5;
  }

  updateState(solver, sim) {
    this.solver = solver;
    this.sim = sim;
  }

  _project(x, y, z) {
    const l = this.lambda;
    const px = (1 - l) * x + l * (x - y) * COS30;
    const py = (1 - l) * y + l * ((x + y) * SIN30 - 1.4 * z);
    return [px, py];
  }

  _fitTransform() {
    const nodes = this.topo.nodes;
    const pts = nodes.map((n) => this._project(n.x, n.y, n.z));
    const xs = pts.map((p) => p[0]);
    const ys = pts.map((p) => p[1]);
    const minX = Math.min(...xs), maxX = Math.max(...xs);
    const minY = Math.min(...ys), maxY = Math.max(...ys);
    const spanX = Math.max(maxX - minX, 1.0);
    const spanY = Math.max(maxY - minY, 0.6);
    const pad = 75;
    const scale = Math.min(
      (this.canvas.width - 2 * pad) / spanX,
      (this.canvas.height - 2 * pad) / spanY
    );
    const cx = (minX + maxX) / 2;
    const cy = (minY + maxY) / 2;
    return (x, y, z) => {
      const [px, py] = this._project(x, y, z);
      return [
        this.canvas.width / 2 + (px - cx) * scale,
        this.canvas.height / 2 + (py - cy) * scale,
      ];
    };
  }

  _loop() {
    this.lambda += (this.targetLambda - this.lambda) * 0.12;
    this._draw();
    requestAnimationFrame(this._loop);
  }

  _draw() {
    const c = this.canvas;
    if (c.width !== c.clientWidth || c.height !== c.clientHeight) {
      c.width = c.clientWidth;
      c.height = c.clientHeight;
    }
    const ctx = this.ctx;
    ctx.clearRect(0, 0, c.width, c.height);
    if (!this.topo) return;

    const toScreen = this._fitTransform();
    const nodeById = Object.fromEntries(this.topo.nodes.map((n) => [n.id, n]));
    const uSpeed = this.sim ? this.sim.u_fan_ms : (this.topo.fans[0]?.u_base_ms || 0.72);
    const stageA = this.solver?.stage_a;
    const stageB = this.solver?.stage_b;

    // Draw tunnel segments + 2.5D roof ribbon
    for (const seg of this.topo.segments) {
      const a = nodeById[seg.from];
      const b = nodeById[seg.to];
      const [ax, ay] = toScreen(a.x, a.y, a.z);
      const [bx, by] = toScreen(b.x, b.y, b.z);
      const isAlertSeg = stageA && stageA.segment_id === seg.id;

      if (this.lambda > 0.05) {
        const lift = 18 * this.lambda;
        ctx.fillStyle = isAlertSeg ? "rgba(239,68,68,0.16)" : "rgba(56,189,248,0.12)";
        ctx.beginPath();
        ctx.moveTo(ax, ay); ctx.lineTo(bx, by);
        ctx.lineTo(bx, by - lift); ctx.lineTo(ax, ay - lift);
        ctx.closePath();
        ctx.fill();
      }

      ctx.strokeStyle = isAlertSeg ? "#ef4444" : "#334155";
      ctx.lineWidth = isAlertSeg ? 18 : 14;
      ctx.lineCap = "round";
      ctx.beginPath();
      ctx.moveTo(ax, ay); ctx.lineTo(bx, by);
      ctx.stroke();

      // Animated airflow particles
      ctx.fillStyle = "#38bdf8";
      for (const p of this.particles) {
        p.t = (p.t + 0.0025 * Math.max(0.3, uSpeed)) % 1.0;
        const px = ax + (bx - ax) * p.t;
        const py = ay + (by - ay) * p.t;
        ctx.beginPath();
        ctx.arc(px, py, 2.6, 0, Math.PI * 2);
        ctx.fill();
      }

      // Stage B Pinpoint Capsule (x_hat ± 2*sigma_x)
      if (stageB && stageB.segment_id === seg.id && stageB.x_hat_m !== null) {
        const frac = stageB.x_hat_m / seg.length_m;
        const rx = ax + (bx - ax) * frac;
        const ry = ay + (by - ay) * frac;
        const capHalfPx = Math.max(12, ((2 * (stageB.sigma_x_m || 0.15)) / seg.length_m) * Math.hypot(bx - ax, by - ay));
        ctx.fillStyle = "rgba(239, 68, 68, 0.28)";
        ctx.beginPath();
        ctx.arc(rx, ry, Math.min(48, capHalfPx), 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = "#f87171";
        ctx.beginPath();
        ctx.arc(rx, ry, 7, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = "#ffffff";
        ctx.font = "bold 11px system-ui";
        ctx.fillText(`🎯 ${stageB.x_hat_m.toFixed(2)} m ± ${(stageB.sigma_x_m || 0).toFixed(2)} m`, rx - 45, ry - 18);
      }

      // Ground-truth ring (ONLY present in Sandbox mode)
      if (this.sim?.leaks) {
        for (const lk of this.sim.leaks) {
          if (lk.segment_id !== seg.id) continue;
          const frac = lk.x_m / seg.length_m;
          const gx = ax + (bx - ax) * frac;
          const gy = ay + (by - ay) * frac;
          ctx.strokeStyle = "#fde047";
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.arc(gx, gy, 10, 0, Math.PI * 2);
          ctx.stroke();
        }
      }
    }

    // Draw fixed wall nodes + live status pills
    for (const n of this.topo.nodes) {
      const [nx, ny] = toScreen(n.x, n.y, n.z);
      const st = this.solver?.nodes?.[String(n.id)] || {};
      const color = st.sensor_fault || st.lost ? "#f59e0b" : st.alert_active ? "#ef4444" : "#10b981";
      ctx.fillStyle = color;
      ctx.beginPath();
      ctx.arc(nx, ny, 9, 0, Math.PI * 2);
      ctx.fill();
      ctx.strokeStyle = "#0f172a";
      ctx.lineWidth = 2;
      ctx.stroke();

      const tag = st.sensor_fault
        ? `N${n.id} · SENSOR FAULT`
        : st.lost
        ? `N${n.id} · NODE LOST`
        : `N${n.id} · ${Math.round(st.c_ppm || 0)} ppm · ${(st.u_ms || 0).toFixed(2)} m/s`;
      ctx.fillStyle = "#0f172a";
      ctx.fillRect(nx - 62, ny + 14, 134, 22);
      ctx.strokeStyle = color;
      ctx.lineWidth = 1.2;
      ctx.strokeRect(nx - 62, ny + 14, 134, 22);
      ctx.fillStyle = "#f8fafc";
      ctx.font = "600 10.5px monospace";
      ctx.fillText(tag, nx - 56, ny + 29);
    }
  }
}
```

---

### Task 3: Explainable Physics Strip-Chart & Offline WebSocket App (`web/strip_chart.js`, `web/app.js`)

**Files:**
- Create: `web/strip_chart.js`
- Create: `web/app.js`

**Interfaces:**
- Consumes: `MineMapCanvas` from `web/map_canvas.js`, `/api/state`, `/ws`, `/api/sim/*`, `/api/trials/record`.
- Produces: Complete live offline browser console passing `tests/test_web_assets.py`.

- [ ] **Step 1: Implement `web/strip_chart.js` and `web/app.js`**

```javascript
// web/strip_chart.js
export class PhysicsStripChart {
  constructor(canvas, maxPts = 180) {
    this.canvas = canvas;
    this.ctx = canvas.getContext("2d");
    this.maxPts = maxPts;
    this.history = [];
  }

  push(cPpm, uMs, vodActive) {
    this.history.push({ c: cPpm, u: uMs, vod: vodActive });
    if (this.history.length > this.maxPts) this.history.shift();
    this.draw();
  }

  draw() {
    const c = this.canvas;
    if (c.width !== c.clientWidth || c.height !== c.clientHeight) {
      c.width = c.clientWidth;
      c.height = c.clientHeight;
    }
    const ctx = this.ctx;
    ctx.clearRect(0, 0, c.width, c.height);
    if (this.history.length < 2) return;

    const pad = 26;
    const w = c.width - 2 * pad;
    const h = c.height - 2 * pad;
    const maxC = Math.max(200, ...this.history.map((p) => p.c));
    const maxU = Math.max(3.0, ...this.history.map((p) => p.u));

    // Shaded integral area under u(t) while VoD boost is active
    ctx.fillStyle = "rgba(56, 189, 248, 0.16)";
    ctx.beginPath();
    let started = false;
    this.history.forEach((pt, i) => {
      const x = pad + (i / (this.maxPts - 1)) * w;
      const y = pad + h - (pt.u / maxU) * h;
      if (pt.vod) {
        if (!started) { ctx.moveTo(x, pad + h); started = true; }
        ctx.lineTo(x, y);
      } else if (started) {
        ctx.lineTo(x, pad + h);
        started = false;
      }
    });
    if (started) ctx.lineTo(pad + ((this.history.length - 1) / (this.maxPts - 1)) * w, pad + h);
    ctx.closePath();
    ctx.fill();

    // Cyan u(t) line
    ctx.strokeStyle = "#38bdf8";
    ctx.lineWidth = 2;
    ctx.beginPath();
    this.history.forEach((pt, i) => {
      const x = pad + (i / (this.maxPts - 1)) * w;
      const y = pad + h - (pt.u / maxU) * h;
      i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
    });
    ctx.stroke();

    // Red C_hat(t) line
    ctx.strokeStyle = "#ef4444";
    ctx.lineWidth = 2.2;
    ctx.beginPath();
    this.history.forEach((pt, i) => {
      const x = pad + (i / (this.maxPts - 1)) * w;
      const y = pad + h - (pt.c / maxC) * h;
      i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
    });
    ctx.stroke();
  }
}
```

```javascript
// web/app.js
import { MineMapCanvas } from "/map_canvas.js";
import { PhysicsStripChart } from "/strip_chart.js";

const map = new MineMapCanvas(document.getElementById("mineCanvas"));
const strip = new PhysicsStripChart(document.getElementById("stripCanvas"));

const PORT_DIST = { P1: 0.35, P2: 0.90, P3: 1.45 };

function renderBannerAndGates(solver) {
  const banner = document.getElementById("dispatchBanner");
  const pduEl = document.getElementById("pduCounter");
  pduEl.textContent = `PDUs: ${solver.pdu_count || 0}`;

  const anyFault = Object.values(solver.nodes || {}).some((n) => n.sensor_fault || n.lost);
  if (solver.stage_b && solver.stage_b.status === "PINPOINTED") {
    banner.className = "banner stage-b";
    banner.textContent = `🎯 LEAK PINPOINTED — Segment ${solver.stage_b.segment_id}: ${solver.stage_b.x_hat_m} m ± ${solver.stage_b.sigma_x_m} m (Confidence ${solver.stage_b.confidence_pct}%)`;
  } else if (solver.stage_a) {
    banner.className = "banner stage-a";
    const note = solver.stage_b ? ` · Stage B: ${solver.stage_b.status}` : " · VoD Boost Active…";
    banner.textContent = `⚠️ STAGE A GAS LEAK — Bracket [N${solver.stage_a.from_node} ↔ N${solver.stage_a.to_node}] (${solver.stage_a.span_m} m)${note}`;
  } else if (anyFault) {
    banner.className = "banner fault";
    banner.textContent = "⚠️ HARDWARE FAULT DETECTED — Sensor fault or lost node (NEVER reported Safe)";
  } else {
    banner.className = "banner nominal";
    banner.textContent = "ALL ZONES NOMINAL · Offline BLE Mesh Active";
  }

  const gateDiv = document.getElementById("gateLeds");
  gateDiv.innerHTML = "";
  const gates = solver.stage_b?.gates || {};
  for (const [k, ok] of Object.entries(gates)) {
    const span = document.createElement("span");
    span.className = `gate-chip ${ok ? "pass" : "fail"}`;
    span.textContent = `${ok ? "✓" : "✗"} ${k}`;
    gateDiv.appendChild(span);
  }
}

async function init() {
  const res = await fetch("/api/state");
  const data = await res.json();
  document.getElementById("mineTitle").textContent = data.topology.name;
  const badge = document.getElementById("modeBadge");
  if (data.mode === "live") {
    badge.textContent = "LIVE BLE HARDWARE LOCK";
  } else {
    badge.textContent = `${data.mode.toUpperCase()} MODE`;
    badge.classList.add("sandbox");
    document.getElementById("sandboxDrawer").classList.remove("hidden");
  }
  map.setTopology(data.topology);
  map.updateState(data.solver, data.sim);
  renderBannerAndGates(data.solver);

  const wsProto = location.protocol === "https:" ? "wss:" : "ws:";
  const ws = new WebSocket(`${wsProto}//${location.host}/ws`);
  ws.onmessage = (ev) => {
    const msg = JSON.parse(ev.data);
    map.updateState(msg.solver, msg.sim);
    renderBannerAndGates(msg.solver);
    const n2 = msg.sim?.nodes?.["2"] || msg.solver?.nodes?.["2"];
    if (n2) strip.push(n2.c_hat_ppm ?? n2.c_ppm ?? 0, n2.u_ms ?? 0, Boolean(msg.solver.vod_boost_active));
  };
}

document.getElementById("btnToggleView").onclick = (e) => {
  const iso = map.toggleIsometric();
  e.target.textContent = iso ? "Switch to 2D Schematic" : "Switch to 2.5D Isometric";
  document.getElementById("viewHint").textContent = iso ? "2.5D Axonometric Isometric" : "2D Statutory Schematic";
};

document.getElementById("simX").oninput = (e) => { document.getElementById("simXVal").textContent = Number(e.target.value).toFixed(2); };
document.getElementById("simQ").oninput = (e) => { document.getElementById("simQVal").textContent = e.target.value; };
document.getElementById("btnInjectSteady").onclick = () => fetch("/api/sim/leak", {
  method: "POST", headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ segment_id: "S1", x_m: Number(document.getElementById("simX").value), q_ppm_base: Number(document.getElementById("simQ").value) }),
});
document.getElementById("btnInjectPuff").onclick = () => fetch("/api/sim/leak", {
  method: "POST", headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ segment_id: "S1", x_m: Number(document.getElementById("simX").value), q_ppm_base: 700, duration_s: 3.0 }),
});
let n2Fault = false;
document.getElementById("btnFaultN2").onclick = () => {
  n2Fault = !n2Fault;
  fetch("/api/sim/fault", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ node_id: 2, faulted: n2Fault }) });
};
document.getElementById("btnClearSim").onclick = () => fetch("/api/sim/clear", { method: "POST" });

document.getElementById("trialForm").onsubmit = async (e) => {
  e.preventDefault();
  const port = document.getElementById("trialPort").value;
  const resp = await fetch("/api/trials/record", {
    method: "POST", headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      trial_label: document.getElementById("trialLabel").value,
      port_id: port,
      x_true_m: PORT_DIST[port],
      stage_a_latency_s: Number(document.getElementById("trialLatA").value),
    }),
  });
  const out = await resp.json();
  document.getElementById("trialStatus").textContent = `Saved trial #${out.trial_id} (${port})`;
};

init();
```

- [ ] **Step 2: Run web asset verification test and commit**

Run: `pytest tests/test_web_assets.py -v`
Expected: `1 passed` (bundle `< 150 KB`, zero external URLs).

```bash
git add web/ tests/test_web_assets.py
git commit -m "feat(web): add <150KB offline 2D/2.5D mine digital clone console and physics strip-chart"
```
