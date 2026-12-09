---
type: architecture
project: "PranRakshak"
section: "01-Architecture"
sectionId: "SEC-01"
status: approved-draft
date: "2026-12-08"
updatedAt: "2026-12-09T16:22:00+05:30"
tags:
  - architecture
  - spec
  - digital-twin
  - simulator
  - ui-design
  - raspberry-pi
  - project/pranrakshak
  - sec-01
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[01-Architecture/_MOC|← Back to 01 Architecture]] · [[01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec|← BLE Pinpointing Spec]]

# Mine Digital Clone & Physics Simulator Specification

> [!abstract] Purpose & Core Constraints
> Specification for PRAN RAKSHAK's **Offline Graph-Based Mine Digital Clone** running directly on the **Raspberry Pi 4 (`< 4.5 W`, ₹0 cloud/license cost)**. A single unified codebase serves both as the **Live Specialist Monitoring Console** (ingesting real ESP32-C3 BLE Mesh nodes) and an interactive **1D/Graph Physics + BLE Mesh Digital Twin Sandbox** (with **2D Statutory Schematic + 2.5D Isometric Toggle**) for training, "what-if" scenario testing, and competition/stakeholder demonstrations.

---

## 1. Architectural Principles (Low Cost · Sustainable · Feasible · Scalable)

1. **Packet-Identical Hardware/Twin Boundary:**
   The Raspberry Pi Core Engine exposes a single `ingest_ble_pdu(src_addr: int, opcode: int, payload_8b: bytes)` interface. Whether packets originate from **physical ESP32-C3 BLE Mesh nodes** (`Live Mode`), the **built-in Advection-Dispersion + BLE Jitter Simulator** (`Digital Clone Mode`), or **both simultaneously** (`Hybrid Hardware-in-the-Loop Mode`: e.g. 2 real table nodes grafted into a 15-node virtual mine), the localization solver, SQLite logger, and Specialist UI run **100% identical code**.
2. **5-Minute JSON Graph Scalability (Zero 3D CAD Remodeling):**
   Any coal drift, civil TBM tunnel (e.g., SLBC), or steel/pharma pipe corridor is defined as a lightweight JSON directed graph (`mine_topology.json`). Adding a new 20-drift mine takes minutes of coordinate entry or image-overlay tracing — zero Blender/Unity meshes.
3. **Single-Canvas 2D + 2.5D Isometric Renderer (`< 150 KB`, `60 FPS` on Pi & Phones):**
   Instead of heavy WebGL game engines that drain power and obscure emergency text, one HTML5 `<canvas>` / SVG viewport renders:
   - **2D Top-Down Statutory Ventilation View** (default emergency view, optional PNG/SVG mine-blueprint underlay).
   - **2.5D Axonometric Isometric Toggle** (projects `(x, y, z)` tunnel elevation, roof-mounted nodes, vertical buoyant $\text{CH}_4$ plume layers, and extruded drift tubes via pure deterministic 2D affine/axonometric math at `60 FPS` with zero GPU shader bloat).

---

## 2. Software Module Map (Raspberry Pi 4 Offline Stack)

```mermaid
flowchart TB
    subgraph Adapters["Packet Ingestion Adapters (8-Byte Params / 11-Byte Access PDU)"]
        BLE["ble_mesh_adapter.py<br/>BlueZ / Serial ESP-BLE-MESH Provisioner"]
        SIM["twin_physics_sim.py<br/>1D Graph Taylor-ADE + Fan Inertia<br/>+ Sensor τ_s + Virtual ESP32 Ring-Buffer<br/>+ Emslie BLE Loss/Jitter Model"]
    end

    subgraph Core["Raspberry Pi Core Engine (Python 3.12 + FastAPI)"]
        BUS["pdu_router.py<br/>Deduplication (SEQ cache) + Decoding"]
        SOLVER["pinpoint_solver.py<br/>Stage A Graph Bracket + VoD Controller<br/>+ Stage B MAP Integral/Slope Fusion"]
        DB["blackbox_store.py<br/>SQLite WAL Ring-Buffer (≥30 Days Offline)"]
        WS["ws_broadcaster.py<br/>Event-Driven JSON Diff Stream (2–10 Hz active, 0.2 Hz idle)"]
    end

    subgraph Frontend["Specialist Browser Console (Offline Local LAN / RPi Hotspot)"]
        MAP["Canvas/SVG Mine Viewport<br/>2D Schematic ↔ 2.5D Isometric Toggle"]
        STRIP["Live Physics Strip-Chart<br/>u_B(t) Airspeed vs C_B(t) Flush Wavefront"]
        ALERT["Progressive Dispatch Panel<br/>Stage A Bracket → Stage B Meter Pinpoint"]
        CTRL["Sandbox Drawer (Sim/Hybrid Mode)<br/>Click-to-Inject Leak, Fan Control, Fault Injection"]
    end

    BLE & SIM -->|"raw 11B PDU"| BUS
    BUS --> SOLVER
    BUS --> DB
    SOLVER -->|"VoD Command u1 → u2"| BLE
    SOLVER -->|"VoD Command u1 → u2"| SIM
    SOLVER --> DB
    SOLVER --> WS
    WS <-->|"Local WebSocket"| MAP & STRIP & ALERT & CTRL
```

### Resource & Sustainability Budget on Raspberry Pi 4 (4 GB)
- **Idle CPU / RAM:** `< 3%` CPU, `< 90 MB` RAM (WebSocket pushes throttled to `0.2 Hz` on idle heartbeats).
- **Active Simulation + Leak Solve (`20` drifts, `2,000` finite-volume cells @ `20 Hz` physics):** `< 8%` single-core CPU in vectorized `NumPy` (`< 0.4 ms` per physics step).
- **microSD Endurance:** SQLite in `WAL` mode with batched `5 s` commits and automatic 30-day rolling prune (`< 15 MB/day`), preventing flash wearout over multi-year deployments.

---

## 3. Canonical Mine Topology Schema (`mine_topology.json`)

```json
{
  "mine_id": "sccl-adriyala-gate-demo-01",
  "name": "SCCL Adriyala-Scaled Drift & Crosscut Split Demo",
  "ambient": { "temp_c": 32.0, "pressure_pa": 100500, "rh_pct": 92.0, "gas": "CH4", "c_bg_ppm": 20.0 },
  "thresholds": { "abs_ppm": 250.0, "slope_ppm_s": 15.0, "vod_inhibit_ch4_pct": 4.0 },
  "nodes": [
    { "id": 1, "label": "N1 (Intake Portal)", "x": 0.0,  "y": 0.0,  "z": 0.0, "tau_s": 4.5, "antenna_pol": "VVV" },
    { "id": 2, "label": "N2 (Drift Mid)",     "x": 25.0, "y": 0.0,  "z": 0.0, "tau_s": 4.5, "antenna_pol": "VVV" },
    { "id": 3, "label": "N3 (90° Corner)",    "x": 50.0, "y": 0.0,  "z": 0.0, "tau_s": 4.5, "is_corner_relay": true, "antenna_pol": "VVV" },
    { "id": 4, "label": "N4 (Return Exit)",   "x": 50.0, "y": 25.0, "z": 1.5, "tau_s": 4.5, "antenna_pol": "VVV" }
  ],
  "segments": [
    { "id": "S1", "from": 1, "to": 2, "length_m": 25.0, "area_m2": 17.16, "dh_m": 4.04, "friction_f": 0.065, "kappa_d": 2.4 },
    { "id": "S2", "from": 2, "to": 3, "length_m": 25.0, "area_m2": 17.16, "dh_m": 4.04, "friction_f": 0.065, "kappa_d": 2.4 },
    { "id": "S3", "from": 3, "to": 4, "length_m": 25.0, "area_m2": 17.16, "dh_m": 4.04, "friction_f": 0.065, "kappa_d": 3.0, "bend_deg_at_entry": 90 }
  ],
  "fans": [
    { "id": "F1", "at_node": 1, "u_base_ms": 1.00, "u_boost_ms": 2.20, "spinup_tau_s": 5.0 }
  ]
}
```
*Note: Switching `"length_m": 1.8, "area_m2": 0.0177, "dh_m": 0.15, "friction_f": 0.028, "kappa_d": 1.0, "u_base_ms": 0.55, "u_boost_ms": 2.10` maps the exact same Digital Clone onto the `3.6 m` × `Ø150 mm` physical PVC Stage 3 demo tunnel (`Re > 4,500`), whereas SCCL Adriyala full gate uses `5.2×3.3 m = 17.16 m²` and CMR minimum `1.0 m/s`.*

---

## 4. Digital Twin Physics & Virtual BLE Mesh Simulator (`twin_physics_sim.py`)

To prove localization accuracy truthfully (without "cheating" by passing ground-truth $x_s$ to the solver!), the simulator models four real physical imperfections:

1. **Fan Inertia, Psychrometric Density & Branched Airflow Network Solver (`Novella-Rodríguez 2022`, `Vent Model Cal 2018`, `Casota 2026`):**
   - Fan velocity follows first-order rotor/air-column inertia (`L_f dQ/dt = H(t) - R Q|Q|`, settling `~1–3 s` on lab PWM ducts, `3–10 s` on industrial drives):
     $$\frac{\mathrm{d}u_{\text{fan}}}{\mathrm{d}t} = \frac{u_{\text{cmd}}(t) - u_{\text{fan}}(t)}{\tau_{\text{fan}}}$$
   - Air density $\rho(T, P, \text{RH})$ is updated dynamically via psychrometric state (deep-mine `46–90% RH` / `400 K` zones shift $\rho$ by up to `28%`), and at every junction $v$, branch velocities $u_e(t)$ satisfy incompressible continuity $\sum_{e \in \text{in}(v)} A_e u_e = \sum_{e \in \text{out}(v)} A_e u_e$ weighted by Atkinson resistance $R_e = \frac{\rho f_{D,e} \Pi_e L_e}{8 A_e^3}$ with **`±15%`** field calibration uncertainty tolerance (`Vent_Model_Cal_2018`) and mandatory cotree-branch coverage (`n - m + k - 1` sensors per `Liu 2022`).
2. **1D Finite-Volume Advection–Calibrated-Dispersion Solver (`Δx = 0.25 m`, `Δt = 0.05 s`) + Tamper-Evident Ledger:**
   - Updates cell concentrations $C_i^n$ along each segment with upwind advection + central-difference calibrated Taylor dispersion $D_x(u) = \kappa_D \cdot 10.1\,(D_h/2)\,|u|\sqrt{f_D/8}$ (`κ_D = 1.0` smooth PVC vs `2.0–3.5` rough rock drifts `[Pastore 2024]`, `12–33×` in cavity workings) + point leak source $\frac{Q_{\text{true}}(t)}{A \, \Delta x}$ at cell containing $x_{s,\text{true}}$. Also acts as the forward model in `pinpoint_solver.py` to correct moderate-Péclet skewness (`D2`).
   - Junction mixing boundary condition: concentration entering all outgoing branches of junction $v$ equals the flow-weighted mean of incoming branches:
     $$C_{\text{junction}}(v) = \frac{\sum_{e \in \text{in}(v)} A_e u_e C_e(L_e)}{\sum_{e \in \text{in}(v)} A_e u_e}$$
   - `blackbox_store.py` appends hash-chained tamper-evident SQLite records for every alert, threshold trigger, sensor freeze/tamper event, and VoD action (`Pike River` / `UBB` audit lesson).
3. **Virtual ESP32-C3 Sensor & Firmware Twin:**
   - Applies true sensor diffusion lag ($\tau_s = T_{90}/\ln 10$) via $\tau_{s,\text{true}} \dot{C}_{\text{sens}} + C_{\text{sens}} = C(x_{\text{node}}, t) + \eta_C(t)$ (Gaussian + $1/f$ drift + ceiling saturation), Pitot noise $\eta_{\Delta P}(t)$ (modeling `SDP810` `0.1 Pa` zero uncertainty & `3:1` Venturi gain) + wall-profile bias $1/\alpha_{v,\text{true}}$.
   - Runs the **exact same `10 Hz` Savitzky–Golay smoothed deconvolution & ring-buffer edge algorithm** defined in [[01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec#4.1 On-Node `10 Hz` Edge Processing (`ESP32-C3`, `4 KB` Static Ring Buffer)|Section 4.1 of the BLE Pinpointing Spec]] to emit binary `8-byte` payloads.
4. **Virtual BLE Mesh Waveguide, Corner & Vehicle-Fade Channel (`Guan 2012`, `Jacksha & Zhou 2016`, `Ripple 2026`, `Baert 2018`):**
   - Computes two-regime `2.4 GHz` path loss: near-zone log-distance ($d_0 = 1\text{ m}, n = 2.0\text{–}2.9$) transitioning to far-zone tunnel waveguide slope **`0.0695–0.0859 dB/m`** (`Guan 2012`), plus lognormal shadowing ($\sigma = 2.75\text{–}4.17\text{ dB}$), transient passing-vehicle fades (`21.4–32.1 dB`), and `90°` corner attenuation of **`27–47 dB` (`VVV`)** or **`40–58 dB` (`HHH/HHL`)** across unbridged junctions (`Jacksha & Zhou 2016`).
   - Applies Bernoulli packet drop $p_{\text{drop}}(\text{SNR})$ and experimental multi-hop queue delay (`~23.65 ms` 1-hop RTT baseline scaling to `0.2–8.0 s` under `20 ms` backoff/retries `[Baert 2018]`) before delivering surviving unsegmented PDUs to `pdu_router.py`.

---

## 5. Specialist Console UI & 4-State Emergency UX

### 5.1 Projection Math (`2D Schematic` ↔ `2.5D Isometric Toggle`)
One unified coordinate transform blends smoothly via parameter $\lambda \in [0, 1]$ (`0` = 2D Top-Down, `1` = 2.5D Axonometric):
$$X_{\text{screen}}(x, y, z) = (1 - \lambda)\,x + \lambda\,(x - y)\cos 30^\circ$$
$$Y_{\text{screen}}(x, y, z) = (1 - \lambda)\,y + \lambda\,\big((x + y)\sin 30^\circ - \kappa_z z\big)$$
In `2.5D` mode ($\lambda = 1$), each drift renders an extruded translucent floor/roof ribbon so specialists visually perceive **roof-mounted $\text{CH}_4$ stratification** and **tunnel elevation changes** (`z`).

### 5.2 Four-Panel Operator Layout
1. **Center Canvas — Mine Digital Clone Map:**
   - **Airflow Particles:** Moving cyan chevrons/dots along each tunnel edge whose velocity scales linearly with measured $u(t)$.
   - **Node Pills:** Compact dark-slate badges (`N2 · 22 ppm · 0.61 m/s · 3.28 V`). Turn **Amber** on sensor fault (`>60 s` stuck) and **Red** on gas alarm.
   - **Stage A Bracket Overlay (`< 5 s`):** Highlights segment `[N2 ↔ N3]` with high-contrast pulsing hazard border + worker-strobe icon.
   - **Stage B Pinpoint Marker (`25–60 s`):** Renders a bright target beacon at $\hat{x}_s$ along edge `(N2 → N3)` surrounded by a translucent `±2σ_x` confidence capsule. *(In Sandbox/Demo mode, an optional toggle reveals the hollow "Ground Truth Leak" ring so judges immediately see `Error = |11.8 m - 12.0 m| = 0.2 m`!)*
2. **Top Alert & Specialist Dispatch Banner:**
   - **Idle:** `ALL ZONES NOMINAL · 4/4 BLE Nodes Online · VoD Baseline 0.60 m/s`
   - **Stage A (`T + 2.4 s`):** `⚠️ GAS LEAK DETECTED — Segment S2 (Between N2 & N3, 30.0 m span) · Slope +28.4 ppm/s · Local Buzzer ON · Boosting Fan F1 (0.6 -> 1.5 m/s)...`
   - **Stage B (`T + 34.1 s`):** `🎯 LEAK PINPOINTED — 11.8 m ± 2.3 m downwind of N2 (Confidence 89%, Est. Rate 42 cm³/s) · Dispatch team to Drift S2, Pillar 4.`
3. **Bottom-Right Panel — Live Physics Waveform ("Explainable Physics" Strip-Chart):**
   - Dual-axis real-time plot for downwind `Node B` (and `Node C`):
     - **Cyan curve:** Local airspeed $u_B(t)$ showing vertical marker at `t_flow` + shaded area $\int u_B\,\mathrm{d}t$.
     - **Amber/Red curve:** Deconvolved gas $\hat{C}_B(t)$ showing $C_1$ plateau, S-curve flush drop, vertical marker at `t_50`, and $C_2$ plateau.
   - Gives engineers and judges transparent visual proof of *how* the meter distance was computed rather than a black-box number.
4. **Collapsible Left Drawer — Sandbox & Fault-Injection Controls (Hidden in Pure Live Lock Mode):**
   - Click anywhere on any tunnel segment to place/move a virtual leak (`Q` slider, steady vs transient puff).
   - Sliders for **Fan Spin-Up Inertia** (`1–12 s`), **BLE Packet Loss** (`0–50%`), **BLE Multi-Hop Lag** (`0–10 s`), and one-click **"Simulate Stuck Sensor Fault"** / **"Cut Corner Relay N3"** to demonstrate graceful fail-safe degradation live.

---

## 6. Acceptance Criteria Before Moving to Implementation

1. **Zero Cloud / Zero Heavy Engine Dependency:** Entire backend + frontend runs offline on Raspberry Pi 4 (`Python 3.12` + `FastAPI` + `NumPy` + `SQLite` + zero-build or lightweight Vite static bundle `< 150 KB`).
2. **Strict Byte-Level Parity:** `twin_physics_sim.py` communicates with `pinpoint_solver.py` **exclusively** by encoding `8-byte` binary payloads (`struct.pack('<HHhhBB', ...)`), guaranteeing 100% compatibility when ESP32-C3 hardware connects.
3. **Graceful Degradation Verified:** Removing corner relay `N3`, injecting `40%` packet loss, or injecting a `3 s` gas puff never crashes the solver or displays a false high-confidence coordinate.
