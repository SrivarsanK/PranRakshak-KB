---
type: architecture
project: "PranRakshak"
section: "01-Architecture"
sectionId: "SEC-01"
status: approved-draft
date: "2026-12-08"
updatedAt: "2026-12-08T21:42:00+05:30"
tags:
  - architecture
  - spec
  - ble-mesh
  - source-localization
  - math-model
  - esp32-c3
  - raspberry-pi
  - project/pranrakshak
  - sec-01
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[01-Architecture/_MOC|← Back to 01 Architecture]] · [[01-Architecture/Mine-Digital-Clone-And-Simulator-Spec|Mine Digital Clone Spec →]]

# BLE + Active-Airflow Gas-Leak Pinpointing Specification

> [!abstract] Specification Scope & Design Goals
> Complete system architecture, hardware node definition, `11-byte` unsegmented BLE Mesh wire protocol, on-node `10 Hz` edge signal-processing math, Raspberry Pi inverse-variance localization solver, fault-handling matrix, and physical validation protocol for pinpointing underground/corridor gas leaks between adjacent **ESP32-C3 Nodes** and a **Raspberry Pi 4 Node** — engineered for **low cost, sustainability, real-mine feasibility, and scalability**.

---

## 1. System Overview & Two-Stage Operational Flow

PRAN RAKSHAK deploys sequential **Fixed ESP32-C3 Sensing Nodes** (`N1, N2, ..., Nk`) spaced every $L \in [15, 50]\text{ m}$ (or $L \in [1.5, 4.0]\text{ m}$ in a scaled benchtop test tunnel) along ventilated underground roadways, civil tunnel ducts, or industrial pipe corridors, communicating over multi-hop **ESP-BLE-MESH** to an offline **Raspberry Pi 4 Node** at the section portal.

```mermaid
sequenceDiagram
    participant Env as Tunnel Airflow & Gas Plume
    participant NA as ESP Node A (Upwind, x=0)
    participant NB as ESP Node B (Downwind, x=L)
    participant Fan as Aux VoD Fan / Damper
    participant Pi as Raspberry Pi 4 + Digital Clone

    Note over NA,NB: Idle Patrol: 11-Byte HEARTBEAT every 20 s
    Env->>NB: Leak starts at x_s in (0, L) → C_B rises
    NB->>NB: Detect C_B > Θ_abs OR dC_B/dt > Θ_slope (2 s persist)
    NB->>NB: Trigger local Piezo Buzzer + Strobe immediately
    NB->>Pi: 11-Byte BLE ALERT (3x jittered burst)
    Pi->>Pi: Stage A (<5 s): Check Node A baseline → Bracket [Node A, Node B]
    Pi->>Fan: Command safe unidirectional boost u1 → u2 > u1
    Fan->>Env: Acoustic velocity wave (~343 m/s) accelerates drift air
    Env->>NB: Local airflow sensor detects Δu at local crystal time t_flow
    NB->>NB: Sample u_B(t) and C_B(t) @ 10 Hz in 4 KB RAM, deconvolve τ_s, integrate ∫u dt to t_50
    NB->>Pi: Single 11-Byte BLE PINPOINT PDU (zero BLE timing corruption)
    Pi->>Pi: Stage B (25-60 s): Fuse Flush Integral + Taylor Slope (+ Node C auto-cal)
    Pi->>Pi: Alert Specialists: x_s ± σ_x meters from Node A + Estimated Leak Rate Q
```

### Design Invariants
1. **Fail-Safe Progressive Alerting:** Stage A (`< 5 s`) warns local workers via on-node buzzer/strobe and gives specialists the guaranteed `[Node A, Node B]` zone immediately; Stage B (`25–60 s`) refines to exact meters $\hat{x}_s \pm \sigma_x$. If turbulence degrades Stage B confidence below threshold, UI retains Stage A bracket without silent failure.
2. **Unidirectional Dilution Probe Only:** Airflow is **never** reversed into explosive $\text{CH}_4$ zones. The mandatory emergency **Ventilation-on-Demand (VoD) dilution boost** ($u_1 \to u_2 > u_1$) serves simultaneously as hazard mitigation and localization probe.
3. **Zero BLE Clock Synchronization:** Because pressure/velocity changes propagate at acoustic speed ($c \approx 343\text{ m/s}$) while gas concentration fronts advect at wind speed ($u \approx 0.4\text{–}3.0\text{ m/s}$), each ESP32-C3 measures $\int_{t_{\text{flow}}}^{t_{50}} u_B(\tau)\,\mathrm{d}\tau$ locally on its own crystal timer. Multi-hop BLE packet delay (`0.5–10 s`) introduces **zero distance error**.
4. **Waveguide-Aware Node Placement:** Per `Emslie, Lagace & Strong (1975)`, straight drifts support `25–45 m` `2.4 GHz` BLE hops, while **every `90°` crosscut bend or T-junction must host a node** to bridge `25–40 dB` corner diffraction loss and observe branch airflow splits.

---

## 2. Sustainable Low-Cost Node Hardware Architecture

### 2.1 Fixed ESP Sensing Node (~₹850–1,250 Prototype BOM)

| Subsystem | Selected Component / Interface | Engineering Rationale |
|---|---|---|
| **MCU + BLE 5.0 Radio** | `ESP32-C3-WROOM-02-N4` (`160 MHz` RISC-V, `400 KB` SRAM) | Built-in BLE 5.0 / ESP-BLE-MESH (`₹0` external radio cost); plenty of RAM for `4 KB` `10 Hz` ring buffer. |
| **Toxic Gas Sensing ($\text{CO} / \text{H}_2\text{S}$)** | Continuous 3-electrode electrochemical modules (e.g., Winsen `ZE07-CO` / `ME2-CO` + conditioned `H2S` AFE `0–3.3 V`, $\tau_s \le 8\text{ s}$) | `< 5 mW` continuous draw, linear output, zero arcing relay, fast transient tracking (replaces incompatible `150 s` relay-cycled `MQ-7B`). |
| **Flammable Gas Sensing ($\text{CH}_4$)** | Low-power MEMS MOS (`Figaro TGS2611-E00`, `~280 mW` with flame-arrestor cap) or NDIR module (`SGX INIR2-ME5`); `MQ-4` allowed only on mains-powered bench duct | Mounted near **tunnel roof/crown** to intercept buoyant $\text{CH}_4$ roof layers (`Bakke & Leach` $L_N < 5$). |
| **Solid-State Airflow Speed & Direction** | Bidirectional 3D-printed Pitot/Venturi ports behind sintered dust filter + I2C MEMS differential pressure sensor (`XGZP6897D` or `Sensirion SDP810-125Pa`, `±125 Pa`) *(Bench `<0.4 m/s` option: shrouded dual-NTC thermal bridge)* | **Zero moving parts** (immune to wet coal-dust bearing seizure), **zero exposed hot filament**, `< 6 mW` active (`< 10 µW` sleep), signed $\Delta P$ gives both flow direction and speed. |
| **Environmental Compensation** | `Sensirion SHT40` or `Bosch BME280` (I2C) | Corrects electrochemical/MOS temperature-humidity drift and computes true air density $\rho_{\text{air}}(T, P)$ for Pitot speed. |
| **Autonomous Local Warning** | `85+ dB` Piezo Buzzer + High-Intensity Red/Amber LED Strobe (`AO3400A` low-side MOSFET) | Protects contract/nearby workers immediately even if BLE gateway is unreachable. |
| **Sustainable Power** | Single-cell **`3.2 V LiFePO4`** (`26650 / 18650`, `3000 mAh`) trickle-charged from `12/24 V` tunnel DC feeder (or standalone solar/bench charger) | **Direct `3.2–3.3 V` ESP32-C3 supply** (eliminates lossy `5V→3.3V` LDO heat), thermally non-explosive chemistry, `2,000–4,000` charge cycles (`8–10 yr` lifespan). |

### 2.2 Raspberry Pi 4 Portal / Control Node
- **Hardware:** `Raspberry Pi 4 Model B (4 GB)` + `64 GB` Industrial microSD + built-in `BCM43455` BLE 5.0 (or USB BLE 5.0 long-range dongle at tunnel portal) + `1.3" SH1106` local status OLED + `85 dB` portal siren + Relay / RS-485 Modbus / PWM output to auxiliary fan VFD (or passive VoD observer mode).
- **Power Footprint:** `< 4.5 W` total offline operation (`₹0` cloud dependency).

---

## 3. Exact 11-Byte Unsegmented BLE Mesh Wire Protocol

In **Bluetooth Mesh (`Mesh Profile v1.0.1`)**, a Lower Transport Unsegmented Access PDU (`SEG = 0`) carries **11 bytes of Upper Transport Access Payload** (`3-byte` Vendor Opcode + **`8-byte` Application Parameters**). The BLE Mesh Network Layer header already supplies `16-bit SRC` (`node_id`), `16-bit DST`, `7-bit TTL`, `24-bit SEQ` (anti-replay), and `32-bit TransMIC` (AES-CCM integrity), so all **8 parameter bytes** carry pure telemetry without multi-packet SAR fragmentation.

- **Company ID:** `0xFFFF` (test/prototype vendor ID)
- **Little-Endian** integer encoding across all multi-byte fields.

### 3.1 Opcode `0xC1` — `OP_HEARTBEAT` (`20 s` nominal interval + `±2 s` random jitter)
| Byte Offset | Field | Type | Scale / Encoding | Range |
|---|---|---|---|---|
| `0..1` | `c_ppm` | `uint16` | `1 ppm` per LSB (or `0.01 %LEL` for $\text{CH}_4$ channel flag) | `0 .. 65,535 ppm` |
| `2..3` | `dc_dt_dps` | `int16` | `0.1 ppm/s` signed concentration slope | `-3,276.8 .. +3,276.7 ppm/s` |
| `4..5` | `u_cms` | `int16` | `0.01 m/s` signed airspeed (`+` = canonical $A \to B$, `-` = reverse) | `-327.68 .. +327.67 m/s` |
| `6` | `batt_mv20` | `uint8` | `20 mV` per LSB (`160 = 3.20 V`) | `0.00 .. 5.10 V` |
| `7` | `status_flags` | `uint8` | `b0`: gas fault (`>60 s` flatline/out-of-range)<br/>`b1`: airflow sensor fault<br/>`b2`: low battery (`<3.00 V`)<br/>`b3`: local alarm active<br/>`b4..b5`: primary gas ID (`0=CH4, 1=CO, 2=H2S`)<br/>`b6..b7`: ambient temp bin | Bitmask |

### 3.2 Opcode `0xC2` — `OP_ALERT` (Immediate on Stage A trigger; transmitted `3×` at `0, 350, 900 ms`)
| Byte Offset | Field | Type | Scale / Encoding |
|---|---|---|---|
| `0..1` | `c_peak_ppm` | `uint16` | Deconvolved excess + baseline peak (`1 ppm` LSB) |
| `2..3` | `dc_dt_peak` | `int16` | Peak rate-of-rise (`0.1 ppm/s` LSB) |
| `4..5` | `u_pre_cms` | `int16` | Pre-step signed airspeed $u_1$ (`0.01 m/s` LSB) |
| `6` | `alert_code` | `uint8` | `0x01=ABS_THRESH`, `0x02=SLOPE_SURGE`, `0x03=BOTH`, `0x04=SENSOR_FAULT` |
| `7` | `local_snr` | `uint8` | $\min(255, \lfloor 10 \cdot (C_{\text{peak}} - C_{\text{bg}}) / \sigma_{\text{noise}} \rfloor)$ |

### 3.3 Opcode `0xC3` — `OP_PINPOINT` (Transmitted after local $\Delta u$ transient settles; `3×` burst)
| Byte Offset | Field | Type | Scale / Encoding | Range & Precision |
|---|---|---|---|---|
| `0..1` | `disp_cm` | `uint16` | Locally integrated air displacement $I_{50} = \int_{t_{\text{flow}}}^{t_{50}} |u(\tau)|\,\mathrm{d}\tau$ in **`1 cm` units** | **`0.00 .. 655.35 m` (`1 cm` resolution)** |
| `2..3` | `c1_excess` | `uint16` | Pre-step excess plateau $C_1 - C_{\text{bg}}$ (`1 ppm` LSB) | `0 .. 65,535 ppm` |
| `4..5` | `c2_excess` | `uint16` | Post-step excess plateau $C_2 - C_{\text{bg}}$ (`1 ppm` LSB) | `0 .. 65,535 ppm` |
| `6` | `u2_step5` | `int8` | Post-step signed steady airspeed $u_2$ in `0.05 m/s` steps | `-6.40 .. +6.35 m/s` |
| `7` | `slope50_q` | `uint8` | Normalized midpoint slope $S_{50} = |\mathrm{d}\tilde{C}/\mathrm{d}t|_{t_{50}}$ in `0.002 s⁻¹` steps (`0` if timeout/invalid) | `0.000 .. 0.510 s⁻¹` |

### 3.4 Opcode `0xC4` — `OP_VOD_NOTIFY` (Optional Pi → Mesh broadcast, `8 B`)
Notifies nodes that an active VoD boost was commanded (`target_segment_id`, `u_target_cms`, `window_timeout_s`) to arm high-sensitivity $\Delta u$ capture even on gentle fan steps; nodes **also self-trigger autonomously** whenever $|\Delta u| \ge \Delta u_{\text{trig}}$ so lost downlink packets never block capture.

---

## 4. Mathematical Formulation & Signal-Processing Pipeline

### 4.1 On-Node `10 Hz` Edge Processing (`ESP32-C3`, `4 KB` Static Ring Buffer)
Every $\Delta t_s = 0.10\text{ s}$ (`10 Hz`):

1. **Airspeed & Direction Conversion (MEMS $\Delta P$):**
   With zero-offset-calibrated differential pressure $\Delta P[k]$ ($\text{Pa}$) and ambient density $\rho_{\text{air}} = \frac{P_{\text{abs}}}{R_{\text{specific}} T_K}$:
   $$u_{\text{raw}}[k] = \begin{cases} 0, & |\Delta P[k]| < \Delta P_{\text{deadband}} \text{ (typ. } 0.15\text{ Pa)} \\ \operatorname{sgn}(\Delta P[k]) \, C_d \sqrt{\dfrac{2\,|\Delta P[k]|}{\rho_{\text{air}}}}, & \text{otherwise} \end{cases}$$

2. **Causal Smoothing & Derivative Filter (`9-point`, `0.9 s` Causal Quadratic Savitzky–Golay):**
   Produces filtered concentration $\bar{C}[k]$, first derivative $\dot{\bar{C}}[k]$, and filtered airspeed $u[k]$ without future-sample lookahead during real-time detection.

3. **First-Order Chemical Sensor Lag Deconvolution:**
   Compensates porous cap / electrolyte diffusion time constant $\tau_s$ (measured once on bench step-gas exposure):
   $$\hat{C}[k] = \max\!\left(0,\; \bar{C}[k] + \tau_s \, \dot{\bar{C}}[k]\right)$$

4. **Asymmetric Quiet-Air Baseline Tracker ($C_{\text{bg}}$):**
   Updated only when $|\dot{\bar{C}}[k]| < \epsilon_{\text{quiet}}$ and node is not in alert state ($\beta_{\text{down}} = 0.01$, $\beta_{\text{up}} = 0.0005$ per sample) so slow ambient drift tracks cleanly without swallowing genuine slow leaks.

5. **On-Node Transient Capture State Machine (`IDLE → ARMED_PRE → FLUSHING → SETTLED`):**
   - Ring buffer retains last `600` samples (`60 s` × `{C_hat, u}` = `600 × 8 B = 4,800 B`).
   - **Flow-Step Trigger Index $k_0$:** Detected when post-trigger airspeed exceeds pre-window baseline $u_1 = \operatorname{mean}_{[k-40, k-10]} u$:
     $$|u[k]| - |u_1| \ge \max(0.18\text{ m/s},\; 0.22\,|u_1|)$$
     Back-tracks to exact ramp onset $k_{\text{flow}}$ where $|u[j]| - |u_1|$ first exceeded $0.15\,(|u_2| - |u_1|)$.
   - **Plateaus $C_1, C_2$:**
     $$C_1 = \operatorname{mean}_{j \in [k_{\text{flow}}-30,\; k_{\text{flow}}-5]} \hat{C}[j], \qquad C_2 = \operatorname{mean}_{j \in [k_{\text{end}}-25,\; k_{\text{end}}]} \hat{C}[j]$$
     where $k_{\text{end}}$ is reached when $|\dot{\bar{C}}[j]| < \epsilon_{\text{settle}}$ for `3.0 s` continuously after $\tilde{C}$ drops below `0.20` (max capture window `60 s`).
   - **Normalized Flush Curve & Sub-Sample Midpoint $t_{50}$:**
     $$\tilde{C}[j] = \frac{\hat{C}[j] - C_2}{C_1 - C_2}$$
     Let $k_{50}$ be the crossing index where $\tilde{C}[k_{50}-1] > 0.5 \ge \tilde{C}[k_{50}]$, with linear fractional offset $\gamma = \frac{\tilde{C}[k_{50}-1] - 0.5}{\tilde{C}[k_{50}-1] - \tilde{C}[k_{50}]} \in [0, 1]$.
   - **Trapezoidal Air-Column Displacement Integral ($I_{50}$):**
     $$I_{50} = \left(\sum_{j = k_{\text{flow}}}^{k_{50}-2} \frac{|u[j]| + |u[j+1]|}{2} + \gamma \frac{|u[k_{50}-1]| + |u[k_{50}]|}{2}\right) \Delta t_s \quad [\text{meters}]$$
   - **Normalized Midpoint Dispersion Slope ($S_{50}$):**
     Linear least-squares slope of $\tilde{C}[j]$ across $\tilde{C} \in [0.30, 0.70]$ around $k_{50}$: $S_{50} = \left|\frac{\mathrm{d}\tilde{C}}{\mathrm{d}t}\right|_{t_{50}}$.

---

### 4.2 Raspberry Pi Gateway Localization & Fusion Solver

#### Step 1 — Stage A Directed Segment Bracketing (`< 5 s`)
Given directed active airflow graph $G = (V, E_{\text{flow}})$ where edge orientation follows live airspeed sign:
- Collect all alerting nodes $V_{\text{alert}} = \{i \in V : C_i - C_{\text{bg},i} > \Theta_{\text{abs}} \lor \dot{C}_i > \Theta_{\text{slope}}\}$.
- Select topological **source-most alerting node** $B \in V_{\text{alert}}$ such that its immediate upwind neighbor $A$ along incoming edge $e = (A \to B)$ satisfies $A \notin V_{\text{alert}}$.
- **Output Stage A immediately:** Leak bracketed to segment $e = (A \to B)$ of length $L_{AB}$.

#### Step 2 — Velocity Profile Factor $\alpha_v$ & Optional Node-C Auto-Calibration
Point sensors mounted near the tunnel crown/rib measure local velocity $u_{\text{local}}$, related to cross-sectional bulk mean velocity $u_{\text{bulk}}$ by $\alpha_v = u_{\text{bulk}} / u_{\text{local}} \in [0.80, 0.98]$ (default `0.88` for turbulent rough gallery; `0.85` for smooth round PVC duct).
- **Live Self-Calibration (whenever next downwind Node $C$ on edge $(B \to C)$ of length $L_{BC}$ also reports `OP_PINPOINT` with SNR $\ge 15$):**
  $$\hat{\alpha}_v = \operatorname{clip}_{[0.70,\, 1.15]}\!\left(\frac{L_{BC}}{I_{50,C} - I_{50,B}}\right)$$

#### Step 3 — Primary Estimator (Advective Flush Integral)
$$\hat{d}_{\text{adv}} = \hat{\alpha}_v \, I_{50,B}, \qquad \sigma_{\text{adv}} = \sqrt{(\hat{\alpha}_v |u_2| \sigma_{t_{50}})^2 + (I_{50,B} \sigma_{\alpha})^2}$$
with timing uncertainty $\sigma_{t_{50}} \approx \frac{\sigma_{C,\text{noise}}}{|C_1 - C_2| \cdot \max(S_{50},\, 0.01)} + 0.15\,\tau_s$ and $\sigma_{\alpha} = 0.04$ (with Node-C auto-cal) or `0.08` (default prior).

#### Step 4 — Secondary Estimator (Taylor Turbulent Dispersion Slope)
With hydraulic radius $a = D_h / 2$, friction factor $f$ (default `0.045` rock drift, `0.020` smooth duct), and Taylor dispersion $D_x(u_2) = 10.1 \, a \, (\hat{\alpha}_v |u_2|) \sqrt{f/8}$:
$$\hat{d}_{\text{disp}} = \frac{(\hat{\alpha}_v |u_2|)^3}{4\pi \, D_x(u_2) \, S_{50}^2}, \qquad \sigma_{\text{disp}} = \max\!\left(0.25\,L_{AB},\; 2\,\hat{d}_{\text{disp}}\sqrt{\left(\frac{\sigma_{S_{50}}}{S_{50}}\right)^2 + (0.25)^2}\right)$$

#### Step 5 — Quality Gate & Inverse-Variance MAP Fusion
1. **Mass-Balance Plausibility Gate:** Define dilution ratio $\rho_C = \frac{C_2 - C_{\text{bg}}}{C_1 - C_{\text{bg}}}$ and speed ratio $\rho_u = \frac{|u_1|}{|u_2|}$.
   - Require $C_1 - C_2 \ge 3\,\sigma_{C,\text{noise}}$ and $0.25\,\rho_u \le \rho_C \le 1.45\,\rho_u$.
   - *Near-Node $B$ Extreme Check:* If $I_{50,B} < 0.08\,L_{AB}$ and $\rho_C < 0.45\,\rho_u$ (3D unmixed plume blown past sensor), clamp near Node $B$ ($\hat{d}_B \approx \hat{d}_{\text{adv}}$).
   - If gate **fails** (e.g., transient puff vanished before fan step, or leak rate $Q(t)$ doubled mid-step): mark Stage B `LOW_CONFIDENCE`, retain Stage A `[Node A, Node B]` bracket, and optionally schedule one confirmation step $u_2 \to u_1$ after dilution safety allows.
2. **MAP Fusion (Distance $\hat{x}_s$ Downwind from Upwind Node $A$):**
   $$w_{\text{adv}} = \frac{1}{\sigma_{\text{adv}}^2}, \quad w_{\text{disp}} = \frac{1}{\sigma_{\text{disp}}^2}, \qquad \hat{d}_B = \operatorname{clip}_{[0,\, L_{AB}]}\!\left(\frac{w_{\text{adv}}\hat{d}_{\text{adv}} + w_{\text{disp}}\hat{d}_{\text{disp}}}{w_{\text{adv}} + w_{\text{disp}}}\right)$$
   $$\boxed{\hat{x}_s = L_{AB} - \hat{d}_B} \qquad \text{with } 1\sigma \text{ uncertainty } \sigma_x = \frac{1}{\sqrt{w_{\text{adv}} + w_{\text{disp}}}} + \frac{|\hat{d}_{\text{adv}} - \hat{d}_{\text{disp}}|}{4}$$
3. **Estimated Source Emission Rate ($\hat{Q}$) & Confidence Score:**
   $$\hat{Q} = A_{AB} \cdot (\hat{\alpha}_v |u_2|) \cdot (C_2 - C_{\text{bg}}) \cdot 10^{-6} \quad [\text{m}^3/\text{s pure gas}], \qquad \text{Conf\%} = \operatorname{clip}_{[0, 99]}\!\left(100\left(1 - \frac{2\sigma_x}{L_{AB}}\right)\right)$$

---

## 5. Edge-Case & Failure-Handling Matrix

| Edge Case / Fault | Detection Signature | Automated System Behavior |
|---|---|---|
| **Stagnant Air at Leak Start ($|u_1| < 0.15\text{ m/s}$)** | Both `Node A` and `Node B` rise slowly by diffusion | Stage A brackets `[Node A, Node B]` immediately; VoD step $0 \to u_2$ establishes direction, flushes upwind `Node A` to baseline, and localizes via rising/flushing front. |
| **Transient Gas Puff (Stops Before Fan Boost)** | $C_B$ drops to $C_{\text{bg}}$ (`C2_excess ≈ 0`) instead of $C_1 (u_1/u_2)$ | Mass-balance gate flags `"Transient Pocket / Puff Cleared"`; logs Stage A bracket `[Node A, Node B]` without publishing false meter coordinate. |
| **Dead / Stuck Gas Sensor** | `0` variance or flatline for `> 60 s` or rail clamp | Node sets `status_flags.b0 = 1` + sends `OP_ALERT(SENSOR_FAULT)`; UI marks node **FAULT (Amber)** — **never displays "Safe"**; bracket widens to `[Node A, Node C]`. |
| **BLE Multi-Hop Packet Delay / Loss** | `OP_PINPOINT` arrives `5–15 s` late or drops 1st packet | `3×` jittered burst + BLE Mesh relay; `disp_cm` already integrated on local MCU clock, so **0 cm accuracy loss**. |
| **T-Junction Split Between Nodes** | Node placed at every junction per layout rule; $\sum A_{\text{in}} u_{\text{in}}$ checked | Directed graph brackets exact branch edge `(Junction J → Node B)` unambiguously. |
| **Gateway / Pi Power Failure** | Heartbeat timeout / no `OP_VOD_NOTIFY` | ESP nodes continue autonomous `10 Hz` threshold checks + local `85 dB` buzzer & strobe to evacuate workers locally. |

---

## 6. Two-Scale Verification & Testing Protocol

1. **Digital Clone Numerical Verification (Software Gate):**
   - Sweep 100 virtual leaks across $x_s / L \in [0.05, 0.95]$, leak rates $Q$ spanning `10×`, fan spin-up constants $\tau_{\text{fan}} \in [1, 10]\text{ s}$, sensor lags $\tau_s \in [2, 10]\text{ s}$, and `30%` BLE packet drop + `5 s` jitter.
   - **Pass Target:** `100%` Stage A segment-bracket accuracy; median Stage B absolute error $|\hat{x}_s - x_s| \le 0.12\,L$.
2. **Physical Benchtop Tunnel Rig (Stage 3 Hardware Gate, ~₹2,500–4,000):**
   - `3.0–4.0 m` × `Ø150 mm` PVC/acrylic duct, `12 V` PWM axial fan (`u1 = 0.4 m/s → u2 = 1.2 m/s`), `3` ESP32-C3 nodes (`x = 0.0, 1.8, 3.6 m`), syringe/needle-valve test gas ports every `0.30 m` (`x_s = 0.3, 0.9, 1.5 m`).
   - **Pass Target:** `< 5 s` Stage A buzzer + UI bracket; `< 45 s` Stage B pinpoint within **`±0.25 m`** (`~14%` of `1.8 m` span).

## Cross-Links
- Digital Clone UI & Physics Simulator Specification: [[01-Architecture/Mine-Digital-Clone-And-Simulator-Spec]]
- Theoretical & Case-Study Foundation: [[04-Research/First-Principles-Deep-Whys]] · [[04-Research/Literature-Review-Gas-Leak-Localization]] · [[04-Research/Indian-Gas-And-Mine-Accident-Case-Studies]]
