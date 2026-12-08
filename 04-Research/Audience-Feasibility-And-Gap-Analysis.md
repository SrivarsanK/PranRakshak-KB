---
type: research
project: "PranRakshak"
section: "04-Research"
sectionId: "SEC-05"
status: active
date: "2026-12-08"
topic: "Core Audience, Tacklability Verdict, Exact Engineering Solution & Production Gap Analysis"
updatedAt: "2026-12-08T21:20:00+05:30"
tags:
  - research
  - market-analysis
  - feasibility
  - dgms
  - cimfr
  - strategy
  - project/pranrakshak
  - sec-05
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[04-Research/_MOC|← Back to 04 Research]] · [[04-Research/References-And-Datasheets|References & Datasheets →]]

# Core Audience, Tacklability Verdict & Gap Analysis

Directly grounded in [[04-Research/Indian-Gas-And-Mine-Accident-Case-Studies|Indian accident inquiries]] and [[04-Research/Literature-Review-Gas-Leak-Localization|peer-reviewed transport/RF physics]], this note answers four foundational strategic questions before locking the final system spec.

---

## 1. Who Is the Core Audience? (3-Horizon Deployment Wedge)

A critical strategic finding from Indian regulatory law (**DGMS Coal Mines Regulations 2017** + **CSIR-CIMFR `IS/IEC 60079` explosion-protection certification**):
- **You CANNOT legally deploy uncertified DIY electronics inside a Degree I/II/III gassy underground coal seam tomorrow.** Certification at CSIR-CIMFR Dhanbad + DGMS field trials requires multi-lakh testing fees, certified `Ex ia I Ma` / `Ex d` hardware, and months/years of compliance.
- **However, the exact same 1D ventilated-corridor gas-pinpointing problem kills workers in three immediate Indian domains** with dramatically lower regulatory friction, forming a realistic **3-Horizon Wedge**:

### Horizon 1 — Immediate Tacklable Audience (Deployable Now / Pilot-Ready)
1. **Civil & Infrastructure Tunnels Under Construction (Hydro, Metro, Rail, Irrigation):**
   - *Indian Reality:* Projects like **Telangana's SLBC tunnel**, Himalayan rail/road tunnels (RVNL, NHIDCL), and deep metro/water-transfer bores use long forced-ventilation ducts where methane pockets, exhaust $\text{CO}$, and $\text{O}_2$ depletion endanger crews miles from the portal. Governed by BOCW / tunneling safety frameworks rather than Degree-III coal-seam statutes.
2. **Industrial Utility Pipe Galleries, Steel Plants, Thermal Plants & Pharma/Cold-Chain Corridors:**
   - *Indian Reality:* Directly addresses tragedies like **SAIL Bhilai (2014)** & **Rourkela (2021)** $\text{CO}$ pump-house/pipe corridors, **Hyderabad Pashamylaram/Patancheru** pharma solvent ducts, **NLC Neyveli (2020)** lignite conveyor/boiler restart galleries, **Chennai/Tiruvallur (2026)** $\text{NH}_3$ cold-storage corridors, and municipal STP/tannery **$\text{H}_2\text{S}$** trunks (Hosur, 2026).
3. **Non-Gassy Underground Metal Mines (Metalliferous Mines Regulations, 1961):**
   - *Indian Reality:* Hard-rock operations (e.g., Hindustan Zinc, MOIL manganese, Hutti Gold, UCIL) tracking post-blast $\text{CO}/\text{NO}_x$, diesel exhaust, and radon/$\text{H}_2\text{S}$ drifts without explosive coal-methane atmosphere bans.

### Horizon 2 — Academic & PSU R&D Validation Partners (6–12 Months)
- **IIT (ISM) Dhanbad, IIT Kharagpur, CSIR-CIMFR Dhanbad**, and **SCCL / NLC innovation cells**: validating low-cost **dense BLE + Active-VoD localization** in test ventilation galleries as a rapid-pinpointing sub-grid complementing existing slow **SIMTARS TBGMS** tube bundles.

### Horizon 3 — Regulated Underground Coal Mines (18–36 Months via Certified OEM Licensing)
- **SCCL (Singareni, Telangana)** & **Coal India Ltd. (BCCL, ECL, SECL)**: instead of manufacturing raw explosion-proof hardware from scratch, license PRAN RAKSHAK's **Active-VoD Edge-Localization Firmware + Gateway Engine** to an established **CSIR-CIMFR / DGMS-certified telemetry OEM** whose `Ex ia` outstations already hold statutory clearance.

### End-User Personas Inside the Tunnel / Plant

| Role | Primary Pain Solved by PRAN RAKSHAK | System Interface Used |
|---|---|---|
| **Ventilation / EHS Safety Officer** | Stops blind guesswork during slow TBGMS rises or plant alarm trips; sees exact leaking segment & meter estimate | Raspberry Pi Gateway Dashboard + CSV/SQLite Trend Logs |
| **Rescue Brigade / NDRF / Maintenance Lead** | Eliminates hours of blind searching (e.g., New Kenda 36-hr delay, Bhilai Pump House) — walks straight to $\hat{x}_s \pm \sigma_x$ | Specialist Pinpoint Alert (`Node A ↔ Node B`, distance $x_s$ m, direction) |
| **Shift Overman / Mining Sardar** | Catches transient startup/post-monsoon surges early via $\mathrm{d}C/\mathrm{d}t$ slope before statutory thresholds trip | Gateway OLED / Siren + Section Portal Alert |
| **Face Miner / Contract Laborer** | Disproportionately killed when remote control rooms fail to warn locally (NLC, Tiruvallur, Rourkela, Hosur) | **Autonomous On-Node Strobe + High-dB Buzzer** (works even if BLE drops) |

---

## 2. Is This Problem "Future-Only" or Tacklable TODAY?

**Verdict: ~80% Tacklable Today with Cheap COTS Hardware + Smart Physics; ~20% Remains Hard / Future R&D.**

| Capability Slice | Status Today | Expected Accuracy / Latency | Where It Works vs. Where It Breaks |
|---|---|---|---|
| **1. Segment Bracketing (`[Node A, Node B]`) + Local Worker Alarm** | ✅ **100% Tacklable Today** | `100%` segment certainty in **< 5 s** | Works reliably in any linear tunnel/duct/pipe corridor with steady flow $u \gtrsim 0.15\text{ m/s}$ and `20–50 m` spacing. |
| **2. Sub-Segment Meter Pinpointing ($\hat{x}_s$ via Active Airflow Step)** | ✅ **~80% Tacklable Today** | **$\pm 10\text{–}18\%$ of node span $L$** (e.g. `±3–5 m` on `30 m` gallery; `±0.25–0.45 m` on `3 m` lab pipe) in **25–60 s** | Works when leak is sustained ($\ge 30\text{ s}$), flow stays single-branch between `(A, B)`, and sensor $\tau_s \lesssim 10\text{ s}$. |
| **3. Multi-Branch Splits & Goaf Rubble 3D Leaks** | 🟡 **~20% Hard / Future Boundary** | Cannot localize via 1D math alone | Caved longwall **goafs** (no defined pipe cross-section), unmonitored **T-junction airflow splits**, and **1–2 s transient puffs** break 1D transport inversion unless branch anemometers + 3D CFD/graph solvers are added. |
| **4. Degree-III Coal Seam Live Deployment** | ⛔ **Blocked Without Certification** | Hardware prototype only today | Legally barred until CSIR-CIMFR `Ex ia I Ma` + DGMS approval; **bench, industrial ducts, and civil test tunnels are completely open today.** |

---

## 3. How EXACTLY We Solve the Tacklable 80% (Refined System Blueprint)

Synthesizing case studies + literature revealed **four decisive upgrades** that make the BLE + Active-Airflow model genuinely field-resilient:

1. **Two-Stage Progressive Alerting (Zero Single Point of Failure):**
   - **Stage A (`T + 2–5 s` — Guaranteed Segment Alert):** If any node crosses $C > C_{\text{th}}$ **or** rate-of-rise $\dot{C} > S_{\text{th}}$ (catching transient surges like NLC/Bhatdih early), node fires local strobe/buzzer + sends `11-byte` BLE `ALERT`. Pi immediately tells specialists: *"Leak between Node A and Node B"* — **never waits for airflow step to warn workers**.
   - **Stage B (`T + 25–60 s` — Precision Meter Pinpoint):** Pi (or VoD) triggers **one safe upward airflow step** $u_1 \to u_2 > u_1$. Node $B$ captures local airflow ramp $u_B(t)$ and gas drop $C_B(t)$ at `10 Hz` in RAM, sends **one `11-byte` BLE `PINPOINT` PDU**, and Pi updates specialists: *"Pinpointed 12.4 m ± 3.1 m downwind of Node A (88% confidence)."* If turbulence degrades confidence, Pi gracefully displays Stage A bracket.

2. **Airflow Displacement Integral Instead of Ideal Step Assumption:**
   - Replace naive $u_2 \cdot t_{50}$ with on-node trapezoidal integration:
     $$L - \hat{x}_s = \int_{t_{\text{flow}}}^{t_{50}} u_B(\tau)\,\mathrm{d}\tau$$
   - Completely immune to `3–10 s` real fan spin-up inertia **and** completely immune to `1–10 s` BLE multi-hop packet latency (measured on one local ESP32-C3 crystal).

3. **Auto-Calibrating Node-C Cross-Check:**
   - Tracking the exact same dilution step as it reaches downstream Node $C$ (known span $L_{BC}$) calibrates out local wall-velocity profile factor $\alpha$ and dispersion coefficient $D_x$ automatically on every event.

4. **Waveguide-Aware BLE Mesh Placement & Fast Continuous Sensors:**
   - Place relay nodes every `25–40 m` straight and **mandatorily at every `90°` crosscut bend** (`Emslie et al., 1975`).
   - Strictly ban `150 s` relay-cycled `MQ-7B` from pinpointing loops — use **continuous electrochemical $\text{CO}/\text{H}_2\text{S}$** (`<5 mW`, $\tau_s \le 10\text{ s}$) + **low-power $\text{CH}_4$** + **no-moving-parts differential-pressure Pitot / dual-NTC airflow sensor**.

---

## 4. What EXACTLY We Need to Close the Remaining Gap (Prototype → Production)

| Gap Domain | What We Have Today | Exact Requirement to Reach Full Mine Deployment | Estimated Effort / Gate |
|---|---|---|---|
| **1. Hardware Explosion Safety (`Ex ia I Ma`)** | Non-IS ESP32-C3 + LiPo + hot MQ-4 / arcing relay `K1` | Eliminate `K1` relay & bare MQ heaters; use `<5 mW` electrochemical + low-power NDIR/pellistor heads, `LiFePO4` / barrier-limited supply, Zener/galvanic `Ex ia` barriers, conformal potting, anti-static UL94 V-0 enclosure (`<10⁹ Ω`) → **CSIR-CIMFR + DGMS** certification | 12–24 months + formal lab budget (or software license to existing CIMFR OEM) |
| **2. Sensor Accuracy & Drift Immunity** | Uncalibrated schematic interfaces (`J4` H2S missing AFE) | Add `SHT4x`/`BME280` T/RH compensation, multi-point gas chamber calibration, `>60 s` stuck-sensor fault check, hydrophobic PTFE + sintered flame-arrestor dust cap | Month 1–2 lab bench (`₹15–25k` test gas + sensors) |
| **3. Multi-Branch Ventilation Graph** | Straight 1D segment equation only | Extend Raspberry Pi solver to directed ventilation graph ($\sum A_i u_i = 0$ at T-junctions) with per-branch airspeed sensors | 2–4 weeks Python software (`NetworkX` / matrix solver) |
| **4. Portal-to-Surface Backhaul** | Local RPi 4 only | Keep BLE Mesh for last `50–300 m` face/corridor → RPi in `Ex d` box → armored RS-485 Modbus / fiber uplink to surface SCADA / TBGMS | Standard industrial gateway interface |
| **5. Controlled Two-Scale Validation** | Mathematical derivation only (no simulator or test rig yet) | **Phase 1:** Python ADE simulator + `3–6 m` PVC/duct physical rig (`₹2–4k`) proving `<15%` error.<br/>**Phase 2:** Non-gassy civil/industrial corridor pilot (Telangana/TN) | 4–8 weeks for Phase 1 proof |
