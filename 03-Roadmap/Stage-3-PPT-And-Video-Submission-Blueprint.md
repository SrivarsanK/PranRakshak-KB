---
type: roadmap
project: "PranRakshak"
section: "03-Roadmap"
sectionId: "SEC-04"
status: active
date: "2026-12-08"
deadline: "2026-12-20"
updatedAt: "2026-12-08T22:10:00+05:30"
tags:
  - roadmap
  - stage-3
  - submission
  - ppt
  - video
  - hackathon
  - project/pranrakshak
  - sec-04
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[03-Roadmap/_MOC|← Back to 03 Roadmap]] · [[03-Roadmap/Stage-3-Fabrication-And-Validation-Plan|Stage 3 Plan →]]

# Stage 3 PPT & Hardware Demo Video Submission Blueprint

Complete slide-by-slide analysis of the **12-page Vishwakarma Awards 2026–27 Stage 3 Submission Template** (`Functional Prototype & Test Results` — Team `VK26-IITH-SM-0275`, Track: *Sustainable Mining: Worker Health, Safety & Environmental Hazard Tracking*, Project: `PRANRAKSHAK`) plus mandatory video, photo-authenticity, and empirical test requirements before the **Dec 20, 2026** deadline.

---

## 🚨 5 Critical Jury Rules & Template Traps Caught Immediately

1. **Slide 3 Explicitly Forbids Simulation-Only Evidence (`"(no simulations!)"`):**
   - Stage 3 judges require **real physical lab/bench hardware testing** with real photos and measured empirical data.
   - **How to Position Our Mine Digital Clone:** Present the Raspberry Pi **Mine Digital Clone** (`2D ↔ 2.5D Isometric` console) strictly as the **Live Specialist Monitoring UI driven by real physical ESP32 BLE nodes inside our physical test duct** — never as a "simulation-only" substitute!
2. **Two Distinct Video Deliverables Required:**
   - **Video 1 (Slide 5):** **3-minute working prototype demonstration** (with explicit timestamps: power-up/calibration, live core gas-pinpointing demo, fail-safe recovery).
   - **Video 2 (Slide 8 — Mandatory Maker Journey):** **30–60 second unedited raw test-bench video proof** (no jump cuts) verifying real bench assembly and live operation.
3. **Mandatory Authenticity Sign-Off Photo (Slide 8 — Do NOT Forget!):**
   - Must photograph **registered team members inside the university workshop/lab holding a physical ID / Date Card next to the working prototype** (post-Stage 2 fabrication proof), alongside raw fabrication and circuit-wiring photos.
4. **Zero Unmeasured / Fabricated Numbers (Evidence Honesty Invariant — [[DECISIONS#ADR-002 · Strict Evidence Honesty & Template-Example Exclusion|ADR-002]]):**
   - Every number on Slide 4 (*Quantified Test Results*) must come from real multimeter, anemometer/Pitot, stopwatch/SQLite timestamp, and tape-measure bench trials recorded between Dec 9–19.
5. **Template Layout Glitches to Fix Before Exporting Final PPT:**
   - Remove white highlight box behind `VK26-IITH-SM-0275` on Cover (Page 1).
   - Fix overlapping titles colliding with yellow instruction bars on Pages 4, 6, 9, and 11 (and remove all yellow instruction banners before final export!).
   - Fix template typos (`"h"` instead of `"&"` on Slides 2 & 5) and misaligned `EXCEEDED`/`PASSED` pills on Slide 4.
   - Replace **all** template stock images (`badar.tech` bench, `COAL IRON WORKS` / `afmc.af.mil` robot arm) and update Page 12 (*Image Sources*).

---

## Slide-by-Slide Content & Evidence Mapping (All 12 Pages)

| PDF Page | Slide Title | Template Requirement | Exact PRAN RAKSHAK Content Plan | Physical Evidence Required |
|---|---|---|---|---|
| **1** | **Cover: Functional Prototype & Test Results** | Team ID, Track, Project Title | `VK26-IITH-SM-0275` · Sustainable Mining: Worker Health, Safety & Environmental Hazard Tracking · **PRANRAKSHAK** (Team Codemium) | Clean cover typography (fix white text highlight box) |
| **2** | **Slide 1: Problem & Value Proposition** | 2-min recap of core pain point + validated "After" transformation (Efficiency, Safety, Economic) | **Pain:** Underground mines & ventilated corridors suffer sparse trunk sensing (`300–1,000 m`), slow pneumatic Tube Bundle lag (`15–45 min`, e.g., SCCL Adriyala SIMTARS), blind hours locating ruptured stoppings/valves (New Kenda `>36 h`, Bhilai, Tiruvallur), and zero local warning for contract workers (NLC, Hosur).<br/>**After:** Dense ESP32 BLE nodes bracket leak between `[Node A, Node B]` + sound local buzzer in `<5 s`, then use safe unidirectional VoD fan boost ($u_1 \to u_2$) + local $\int u\,\mathrm{d}t$ flush math to pinpoint exact meters in `<60 s` at `~₹1,000–1,250/node`. | Cite empirical measured alert latency, pinpoint error, and actual prototype BOM cost |
| **3** | **Slide 2: Working Hardware Architecture** | 3 pillars: **Mechanical System**, **Electronics & Power**, **Firmware & Control Logic** | **Mechanical:** Clear `2.5–3.0 m` lab test tunnel rig with marked leak ports + flow-straightener intake + 3D-printed/housed node pods & Pitot shroud + `12 V` PWM axial VoD fan.<br/>**Electronics & Power:** `2–3× ESP32-C3` sensor nodes (`MQ-4`/`MQ-2` or electrochemical gas + airflow sensor + local piezo buzzer/strobe + `LiFePO4`/regulated supply) + `Raspberry Pi 4` offline BLE portal gateway + MOSFET fan speed controller.<br/>**Firmware & Control:** `10 Hz` local ADC/I2C ring buffer, 1st-order $\tau_s$ lag deconvolution, on-node trapezoidal $\int u\,\mathrm{d}t$ flush integral, `11-byte` unsegmented BLE packets, RPi `2D ↔ 2.5D Isometric` Digital Clone console. | Exact measured rig & node dimensions, actual weight (g), real component list used on bench |
| **4** | **Slide 3: Test Bench Setup & Methodology** | Lab/field test rig, conditions, input/output metrics, measurement tools — **`(no simulations!)`** | **Location & Conditions:** University lab test bench (`2.5–3.0 m` clear tunnel duct, ambient T/RH recorded, `N ≥ 15` physical gas-injection trials across 3 marked ports `x_s = 0.5, 1.3, 2.1 m`, baseline vs boosted wind `u1 → u2`).<br/>**Inputs:** Ground-truth port distance $x_{s,\text{true}}$, fan PWM/airspeed step, controlled vapor/gas release.<br/>**Outputs:** Stage A alert latency (`s`), Stage B pinpoint error (`cm` & `% of L`), BLE delivery rate, active/standby power (`W`).<br/>**Tools:** Measuring tape/scale, handheld anemometer / calibrated Pitot, digital multimeter / USB power meter, RPi SQLite timestamped logs. | **High-res annotated photo of actual physical tunnel rig, ESP nodes, fan, and test bench** |
| **5** | **Slide 4: Quantified Test Results** | Empirical table: Parameter · Target · Measured · Variance (%) · Status + Key Takeaway | **5 Empirical Rows (fill ONLY with measured Dec 9–19 lab data):**<br/>1. Stage A Alert & `[Node A, B]` Bracket Latency (Target `< 5.0 s`)<br/>2. Stage B Sub-Segment Pinpoint Error (Target `≤ 15% of span L`)<br/>3. BLE Multi-Hop/Delay Timing Error (Target `0.0 s` local-clock drift, `11 B` frames)<br/>4. Node Average Power Draw (Target `< 1.0 W` active / `< 0.3 W` idle)<br/>5. Autonomous Local Alarm w/ Gateway Off (Target `100%` pass) | Real logged CSV/SQLite trial numbers + variance calculations |
| **6** | **Slide 5: Working Prototype Demonstration** | Embedded link/thumbnail to **3-Minute Working Video** + Timestamps + Field Verification Proof | **3-Min Video Script:**<br/>• `0:00–0:45`: Power-up, node baseline calibration, live airflow particles on offline RPi Digital Clone.<br/>• `0:45–2:00`: Live gas release at Port 1 & Port 3 → `<5 s` local buzzer + `[N1 ↔ N2]` bracket → auto VoD fan boost $u_1 \to u_2$ → live `u(t)` vs `C(t)` flush curve → Stage B meter pinpoint matching true port.<br/>• `2:00–3:00`: Fail-safe proof: unplug sensor (`SENSOR FAULT`, never "safe") + kill RPi gateway (node buzzer still screams locally).<br/>**Verification:** Controlled university lab tunnel bench (honestly note live coal-mine testing requires CSIR-CIMFR `Ex ia` + DGMS approval). | **3-Min Polished Video** uploaded to Drive/YouTube (public/anyone-with-link) + frame thumbnail |
| **7** | **Slide 6: Integrated Safety & Fail-Safes** | 3 pillars: **Physical Guarding**, **Electrical Protection**, **Firmware Fail-Safes** | **Physical:** Enclosed finger-safe fan mesh, sintered dust/sensor shrouds, strain-relieved wiring harness, stiff enclosure lid (backed by Stage 2 Gmsh/scikit-fem FEA `0.066 mm` margin).<br/>**Electrical:** Inline fuse protection, physical hardware E-Stop / Charge-Run power cutoff, `SS14` flyback diodes on fan/buzzer MOSFETs, non-explosive `LiFePO4` / current-limited supply.<br/>**Firmware:** ESP32 hardware Watchdog Timer (TWDT), autonomous local buzzer independent of gateway, `>60 s` flatline `SENSOR_FAULT` (never displays "Safe"), `>30 s` `NODE_LOST`, mass-balance transient-puff rejection, software hard-lock banning unsafe airflow reversal. | Bench test confirmation of E-Stop, WDT reset, sensor disconnect fault, and gateway-off alarm |
| **8** | **MANDATORY: Your Maker Journey** | Raw fabrication photos + **30–60 s unedited bench video** + 3 dated milestones + fixes + **Team Lab ID/Date Card Sign-Off** | **1. Fabrication Photos:** Workshop assembly of clear tunnel rig, Pitot shroud, ESP32/sensor soldering & wiring harness.<br/>**2. Raw Video:** `30–60 s` single-take unedited phone video of live rig powering up, detecting gas, ramping fan, and logging pinpoint.<br/>**3. Build Log:** `VK26-IITH-SM-0275` · Host Institute · `M1` Rig & Housing, `M2` Electronics + BLE Firmware + Digital Clone, `M3` Empirical Calibration & Multi-Port Testing + 2 real bench engineering fixes.<br/>**4. Authenticity Sign-Off:** Team standing in institute lab holding printed **Team ID (`VK26-IITH-SM-0275`) + Date Card** next to assembled rig! | **Raw workshop photos + 30–60 s unedited video + Team Lab ID/Date Card photo** |
| **9** | **Slide 7: Technical Obstacles & Iterations** | 2 candid engineering roadblocks encountered + real solutions | **Challenge 1 — Steady-State $Q$-vs-Distance Ambiguity & Slow Sensor Lag:** Static ppm cannot locate leak ($C = Q/(Au)$ hides $x_s$) and `MQ-7B` `150 s` cycle blinds transients → **Solution:** Switched to continuous fast-response sensing + single unidirectional VoD dilution step + `10 Hz` on-node $\tau_s$ deconvolution & $\int u\,\mathrm{d}t$ integral.<br/>**Challenge 2 — BLE Jitter, Fan Ramp Inertia & Duct Turbulence:** Multi-hop BLE delay (`0.5–10 s`) & fan spin-up (`3–8 s`) skew timing; raw fan vortex creates noisy readings → **Solution:** Local ESP32 displacement integration in `11-byte` unsegmented BLE packets + intake flow-straightener + Pitot calibration (update with exact measured bench delta!). | Before/after noise or error reduction measurements from bench log |
| **10** | **Slide 8: Roadmap to Grand Finale** | 3-phase post-semifinal plan (`Weeks 1–2`, `Weeks 3–4`, `Weeks 5–6`) + Finale Deliverables | **Weeks 1–2:** Reconcile Stage 2 schematic/PCB into unified **Rev B 2-layer SMD PCB** (`0`-error KiCad DRC, `LiFePO4`, MEMS $\Delta P$ Pitot, continuous electrochemical CO/H2S).<br/>**Weeks 3–4:** Compact UL94 V-0 PC-ABS node housing + sintered flame-arrestor cap + full assembly FEA.<br/>**Weeks 5–6:** `8+ hr` endurance soak test, 50-trial blind multi-branch corridor benchmark, and Grand Finale live stage rehearsal.<br/>**Finale Deliverables:** Fabricated Rev B SMD nodes, multi-branch junction tunnel demo, full empirical calibration dossier. | Ties directly into [[03-Roadmap/Open-Engineering-Blockers]] (`BLK-01`–`BLK-11`) |
| **11** | **Slide 9: Scalability & Post-Competition** | **Sustainability & Eco-design** + **Post-Competition Commercialization** | **Sustainability:** Zero-moving-parts solid-state Pitot (resists coal-dust wear), single mandatory VoD boost avoids $P \propto u^3$ cyclic fan energy waste, `3.2 V LiFePO4` (`8–10 yr` life), `< 4.5 W` offline RPi 4, modular plug-swap sensor cartridges.<br/>**Commercialization:** Target unit cost at `100`-unit scale (`~₹1,200–1,800`/node + `~₹6,500` RPi portal); **3-Horizon Wedge** from [[04-Research/Audience-Feasibility-And-Gap-Analysis]]: **Horizon 1** immediate civil tunnels (SLBC/metro/hydro) & industrial corridors (steel/pharma/$\text{NH}_3$/ETP) → **Horizon 2** university/PSU ventilation pilots → **Horizon 3** software/firmware licensing onto **CSIR-CIMFR `Ex ia` + DGMS-certified** OEM hardware for SCCL/Coal India. | Transparent 100-unit BOM cost table + team incubation intent |
| **12** | **Image Sources** | Attribution for every visual | List all original Team Codemium workshop/rig photos + any diagram/reference attributions (delete template `badar.tech` & `afmc.af.mil` entries). | Clean attribution table |

---

## Pre-Dec 20 Evidence Capture Checklist (So Nothing Is Missed!)

- [ ] **Workshop Fabrication Photos (Slide 8):** Take high-res photos *while* cutting/assembling the clear duct, soldering perfboards/wiring, and mounting sensors inside the university lab.
- [ ] **Team Lab ID / Date Card Photo (Slide 8 Mandatory):** Print a legible card showing `VK26-IITH-SM-0275` + date (e.g., `16 Dec 2026`), gather registered team members in the institute lab next to the running rig, and take a sharp well-lit photo.
- [ ] **Physical Rig Overview Photo (Slide 3):** Labelled photo showing Fan (`F1`), Flow Straightener, `Node A`, Injection Ports (`P1, P2, P3`), `Node B`, `Raspberry Pi 4`, and measurement tools (anemometer/multimeter).
- [ ] **Empirical Test CSV Log (Slide 4):** Run `≥ 15` physical gas-injection trials across 3 port distances; log true distance, predicted distance, alert latency, power draw (`V × I`), and gateway-off fail-safe checks.
- [ ] **Raw 30–60 s Unedited Video (Slide 8):** Single continuous take on bench showing power-up, gas injection, local buzzer, fan ramp, and screen pinpoint.
- [ ] **Polished 3-Min Demo Video (Slide 5):** Clear narration following `0:00–0:45` / `0:45–2:00` / `2:00–3:00` chapters with close-up of physical rig + live Digital Clone screen side-by-side.
- [ ] **Clean Final PPT Export:** Remove all yellow instruction banners, fix overlapping titles/badges, verify all Google Drive / YouTube video links work in an incognito browser!
