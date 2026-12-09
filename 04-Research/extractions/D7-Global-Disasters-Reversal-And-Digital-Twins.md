---
type: research
project: "PranRakshak"
section: "04-Research"
sectionId: "SEC-05"
status: active
date: "2026-12-09"
topic: "Ventilation reversal washback proofs, Pike River/UBB/Turkey/Tabas/Grosvenor/Kostenko/Listvyazhnaya forensics, and offline edge Digital Twin vs IoT/LoRa benchmarks."
papers_read: 19
articles_read: 27
updatedAt: "2026-12-09T16:10:00+05:30"
tags:
  - research
  - deep-extraction
  - d7
  - project/pranrakshak
  - sec-05
---

> [!info] Navigation · **PranRakshak Deep Research Extractions**
> [[INDEX|🏠 Home]] · [[04-Research/_MOC|← 04 Research Hub]] · [[04-Research/Deep-Research-Empirical-Synthesis-And-Audit|Synthesis & Audit →]] · [[04-Research/papers/CATALOG|📄 PDF Catalog]] · [[04-Research/web-corpus/CATALOG|🌐 Web Catalog]]

# Deep Extraction D7 — Global Mine Disasters, Ventilation Reversal & Digital Twins

> **Coverage:** `19` Full-Text PDFs · `27` Web Articles (`D7_Global_Disasters_Reversal_And_DigitalTwins`)

---

## Empirical Constants & Quantitative Findings

| Domain / Parameter | Verified Value / Equation / Finding | Context / Failure Mode | Citation |
|---|---|---|---|
| **China Vent Reversal Law** | Drill `>=2 h`; switch `<=10 min`; `Q_rev >= 40%` normal `Q` | JIU LI `2K60-4No.24` (`5391 m^3/min`, `1888.4 Pa`, `740->340 r/min`) | `[CS_Reversal_Vent_Gas_2025.txt, p. 2-3, 7]` |
| **1D Network Reversal ADE** | $\frac{\partial C}{\partial t} + v\frac{\partial C}{\partial x} = E_x\frac{\partial^2 C}{\partial x^2} + W_s$; `<3%` field error (`1.23%` peak, `2.13%` steady) | `TF1M3D` `193` nodes / `242` branches / `21` doors; `JCB4` CH4 @ `60 s` | `[CS_Reversal_Vent_Gas_2025.txt, p. 5-9]` |
| **Stoppage + Reversal Washback** | `1101#`: `0.73%` -> `1.62%` meas (`1.64%` sim @ `948 s`); `15011#`: `0.69%` -> `1.60%` @ `852 s`; **2 CH4 peaks** | Return air washes back across working faces during reversal | `[CS_Reversal_Vent_Gas_2025.txt, p. 7-9]` |
| **Stoppage Duration Multiplier** | `10 min` vs `6 min` vs `0 min`: `1.93% (1.30x)` / `1.64% (1.11x)` / `1.48%` (`1101#`); `1.89% (1.35x)` / `1.60% (1.14x)` / `1.40%` (`15011#`) | Peak integral area rises `1.22x–1.51x` with fan stoppage lag | `[CS_Reversal_Vent_Gas_2025.txt, p. 9-10]` |
| **Critical Downward Velocity (Smoke)** | **`1.8 m/s`** critical main velocity (`1.69 m/s @ 4.5 V` reversed; `1.79–2.62 m/s @ 5–9 V` forward) | Inclined quartz/metal loop; <`540 r/min` Dayan Mine contaminates `13,006` face in `900 s`, clears `5160 s` | `[CS_Mine_Roadway_Smoke_Test_2023.txt, p. 1, 6-10]` |
| **Ascensional Fire Reversal vs Boost** | `540 r/min` -> `-3.95 m^3/s` peak reverse (`825 s`), invades `402` face `2055–2910 s`; **`740 r/min` stops reversal completely** | Loop `4.5 V` `-0.32 m/s` (`101.35 C`, `5.51 Pa`) vs `9 V` `+0.2 m/s` (`77.95 C`, `5.26 Pa`, zero smoke) | `[CS_Mine_Ascensional_Fire_Exp_2024.txt, p. 5-13]` |
| **Aux-Duct Heading Critical Vel** | **`~3.0 m/s`** main airway velocity clears junction; `2 m/s` causes `~15 m` upstream backflow; visibility `30 m -> ~5 m` | `29.4 MW` jumbo in `50 m` heading (`4x5 m`), `Phi 0.6 m` duct `Df = 10/15/20 m` -> `14/19/24 m` turbulent mix | `[CS_Heading_Fire_Aux_Vent_2025.txt, p. 3, 5, 9-12]` |
| **3D FDS CFD Runtime (Baseline)** | `0.2 m` (`1.323M` cells) = **`32.84 h`**; `0.4 m` (`170.1k` cells) = **`7.39 h`**; `0.5 m` = `3.71 h` | `420 s` scaled from `4200 s` real fire (`FDS 6.7.7`, $D^*/\Delta x \approx 10$) | `[CS_Heading_Fire_Aux_Vent_2025.txt, p. 8]` |
| **Boosted Goaf Flow CO Trade-Off** | U -> Y vent (`+12.5%/+11.1%`) cut `>=2%` CH4 events `1,295 -> 47` (`25,900 -> 940 min`), **BUT tripled goaf CO (`19.18 -> 59.65 ppm`, max `235 ppm`)** | Rybnik Cat III high-CSC seam (`47 d` incubation); ethylene & propylene `2x` (`0.04->0.08`, `0.03->0.06 ppm`) | `[CS_Vent_Methane_Spont_Comb_2020.txt, p. 10-26]` |
| **Spont. Comb. Gas Markers** | `CO` inflection: `T1 = 80 C`, `T2 = 100–110 C`, `T3 = 140–150 C`; `C2H4` `80–110 C`; `C2H2 > 0` at `>170 C` | `CO2` unreliable alone; Graham `GR <= 0.4` normal, `>3` active, `>=7` fire | `[CS_Deep_Mine_Spont_Comb_2023.txt, p. 1-16]`; `[CS_Mine_Fire_Fuzzy_SHAW_2020.txt, p. 1-12]` |
| **CH4 Min Ignition Energy** | **`0.29 mJ`** at `9.8%` CH4 | Contraband wristwatch battery sufficient; diesel flameproof `23%` annual failure | `[CS_Pike_River_Royal_Commission_Vol2_2012.txt, p. 185-193]` |
| **Polish Ignition & Statutory Limits** | **`64%`** shearer/roadheader sparks on sandstone; `0.3–5 m/s` face (`8 m/s` max); cut power @ **`2% CH4`**, withdraw @ **`3% CH4`** | `24` ignitions + `1` blast (2013–18); roof CH4 sensors `2–10 m` at tailgate/face | `[CS_Polish_High_Methane_Mines_2020.txt, p. 2, 4, 6-11]` |
| **Pike River Telemetry & Sensor Faults** | SCADA lag **`29 s` / `44 s` + `8–13 s` trip**; tube bundle **`>=20 min`**; `±0.25%` error on `0.25%` sensor; **clipping `2.96%` & latched `~2.5%/2.8%`** | Face `3.5–5%+` vs `<1.25%` at `CH610` (`App 8`); `0` sensors inbye main fan; `11 wks` broken bottom shaft | `[CS_Pike_River_Royal_Commission_Vol2_2012.txt, p. 22, 113, 133-142, 220, 396-400]` |
| **Turkey Vent Fatalities & Sensor Faults** | **`2.48` vent deaths/Mt** (vs China `0.0077`); Karadon `20–25 m` @ `1–1.5 m`, `CO<=100`, `CH4<=4%`; Soma `CO<=500 ppm`, `0` at U3; Amasra `60–70 m` @ `1.5–2 m` | Karadon `~6 min` CH4 migration (`185–240 m^3/min`, `0.17–0.22 m/s`, zero face alarm); Soma `44.3–99.6%` COHb | `[CS_Turkish_Mine_Vent_Failures_2026.txt, p. 2-24]` |
| **China Gas Monitoring Faults** | `57` blasts (`365` dead, 2015–19; `55%` low-gas mines); `128` severe (`>=30` dead): **`14` monitoring/control faults**, `18` fan stall, `13` cable breaks | Falling rock cutting cables, humidity false alarms, signal interrupts | `[CS_China_Coal_Explosion_Factors_2022.txt, p. 1-2, 5-6]` |
| **Lethality Rank (Roof vs Gas)** | China 2013–20: Roof `910` acc / `1,222` dead (`1.34/acc`); Gas `262` acc / **`1,310` dead (`5.00/acc`, #1 lethality)** | HOQ/Kano #1 user weight: **Rapid Response `B4 = 0.3438` (`0.2262` overall)** | `[CS_Coal_Mine_Digital_Twin_2023.txt, p. 4, 7-11]` |
| **Industrial NH3 & Confined Space** | `82` ArRAs -> `189` dead, `1,081` inj (`69.51%` Q2–Q3); confined space `92%` toxic (`Alphasense + LMP91000` **`<0.5 W`, `±0.6 ppm` CO**, `10 uA` AFE) | Critique: `MQ`-series poor selectivity / narrow T&RH; `ESP8266` Wi-Fi high battery drain | `[CS_Ammonia_Refrig_Accidents_2022.txt, p. 1-5]`; `[CS_Confined_Space_Toxic_Gas_2023.txt, p. 1-8]` |
| **UBB Forensic Compliance & Dust** | **`29` dead**; **`90.5%` (`1,225/1,353`) rock-dust non-compliant (`§ 75.403`)**; `$10,825,368` MSHA + `$209M` DOJ; **`>=1 h`** advance inspection warnings | Two sets of exam books; unenergized detectors; worn bits + zero spray water pressure | `[CS_MSHA_Upper_Big_Branch_2010.txt, p. 2, 6-13, 36-38]`; `[W7_bundle.md / W7_Upper_Big_Branch]` |
| **Sago Spark / Seal / CO Failure** | **`35 kA`** lightning (`6:26:36` -> blast `6:26:38`); **`5 psi`** Omega vs `20 psi` seal; **`1,300 ppm` CO** (`300–400` barricade); rescue halted **`3:40 AM` Jan 3** | Energized AMS cables forced rescue withdrawal due to spark hazard | `[W7_bundle.md / W7_Sago_Mine_disaster.md]` |
| **Grosvenor, Kostenko, Listvyazhnaya, Tabas** | Grosvenor `150` evacuated in blackout; NSW audit **`464` findings**; Kostenko `46` dead (`2,630 kg/hr` CH4 plume); Listvyazhnaya `51` dead (`5` rescuers); Tabas `51–52` dead (`3%` CH4, no central alarm) | Real-time evacuation + tube bundles saved `150` at Grosvenor; second blast killed `5` rescuers at Listvyazhnaya | `[W4_bundle.md / W4_001-019]`; `[W7_bundle.md / W7_Tabas, W7_Kostenko, W7_Listvyazhnaya]` |
| **Underground WSN & RF Benchmarks** | Conduit wiring **`USD $15–$30/m`** (wireless cuts labor **`60%–80%`**); BLE `0.01–0.5 W` (`CC2650` **`255.3 uW`** @ `2.5 s`); LoRaWAN **`9.6 uW`** (`15 min`), **`"may take a few minutes"`** (ALOHA); Wi-Fi `9–12 W`; leaky feeder every **`350–500 m`** | Spec **`IP67`**, **`-40 to +80 C`** (field `-40` Mongolia to `+50 C` WA); `+6 dB` per distance doubling; power loss blinds DT in seconds | `[CS_Underground_Mine_IoT_WSN_2024.txt, p. 4-5, 14-26]`; `[CS_IEEE_IoTJ_Mine_Monitoring_2023.txt, p. 5-14]`; `[CS_Mine_MultiLayer_Digital_Twin_2025.txt, p. 35]` |
| **Laminar Taylor Dispersion (W7 Check)** | $D_{\text{eff}} = D(1 + Pe^2/48)$, $Pe = a \bar{w}/D$, requires $L \gg a Pe$; shape factor `8.75x` | Laminar equation verified; turbulent `10.1*a*u_star` & Emslie `0.35 dB/m / 30 dB` lie outside D7 papers | `[W7_bundle.md / W7_Taylor_dispersion.md]` |

---

## Specification Audit Against PRAN RAKSHAK Baseline

# PranRakshak Baseline Spec Audit (`D7_Global_Disasters_Reversal_And_DigitalTwins`)

---

## (a) Priors CONFIRMED by Evidence

1. **Unidirectional VoD Invariant 2 (`u1 -> u2 > u1`, NEVER Reverse Flow):**
   - **Confirmed overwhelmingly across 4 simulation/experimental papers + 2 major disasters:**
     - `CS_Reversal_Vent_Gas_2025.txt [p. 7-10]` proves that reversing the main fan (`740 -> 340 r/min`) washes CH4-laden return air backward across active faces (`1101#` & `15011#`), generating **two hazardous concentration peaks** (`0.73% -> 1.62%` at `948 s`; `0.69% -> 1.60%` at `852 s`) — `1.11x–1.35x` higher peak magnitude and `1.22x–1.51x` larger integrated gas exposure than non-stop operation.
     - `CS_Mine_Ascensional_Fire_Exp_2024.txt [p. 5-13]` demonstrates that fire buoyancy/throttling reverses an ascending belt roadway at `-3.95 m^3/s` (`825 s`), contaminating working faces (`2055–2910 s`), whereas **unidirectional fan speed boost (`540 -> 740 r/min`, or `4.5 -> 9 V` in lab loop)** eliminates reversal completely and keeps peak temperature/pressure suppressed (`77.95 C` vs `101.35 C`).
     - `CS_Mine_Roadway_Smoke_Test_2023.txt [p. 1, 6-10]` establishes a critical unidirectional velocity of `>1.8 m/s` to prevent smoke retrogression and explicitly warns against whole-mine reversal unless fire originates in a main intake.
     - `CS_Heading_Fire_Aux_Vent_2025.txt [p. 9-12]` proves unidirectional main-airway velocity `~3.0 m/s` stops `~15 m` smoke back-layering past blind-heading junctions.
     - Forensically, `W7_Soma [W7_bundle.md]` confirmed unplanned `~17:00` airflow reversal turned fire smoke into mass casualties (`301` dead), whereas emergency reversal at `17:30–17:40` saved `120` only after power loss had already doomed South panels `[CS_Turkish_Mine_Vent_Failures_2026.txt, p. 9-13]`.

2. **Stage A `<5 s` Rapid Local Detection (`Θ_abs` / `Θ_slope`) + Local `85 dB` Buzzer/Strobe:**
   - `CS_Coal_Mine_Digital_Twin_2023.txt [Table 2, p. 7]` ranks **Rapid Response (`B4 = 0.3438`, `0.2262` combined weight)** as the #1 user requirement across all Digital Twin attributes.
   - Real disasters failed precisely when detection relied on distant control rooms or silent polling: Karadon had deactivated control-room alarms and **zero audio/visual face alarms** (`~6 min` CH4 migration missed -> `30` dead) `[CS_Turkish_Mine_Vent_Failures_2026.txt, p. 4-8]`; Pike River telemetry lagged **`29 s` / `44 s` + `8–13 s` trip delay** (`>=20 min` tube bundle) `[CS_Pike_River_Royal_Commission_Vol2_2012.txt, p. 22, 133, 220]`; Tabas central alarm was non-existent/offline (`51–52` dead) `[W7_2024_Tabas; W4_004]`. In contrast, **real-time TARP alerts enabled `150` Grosvenor workers to evacuate safely despite total underground blackout** `[W4_007–009]`.

3. **Dense Roof-Mounted Node Pairs (`L = 15..50 m`) vs Legacy Sparse Wall Placement:**
   - **Pike River (`App 8, Vol2 p. 113, 134-142, 396-400`):** Sparse downstream `CH610` read `<1.25%` while unmonitored CH4 roof layering ("fuse") reached `3.5–5%+` at working faces (`0` fixed sensors inbye of fan; bottom vent-shaft broken `11 weeks`).
   - **Karadon (`20–25 m` from face @ `1–1.5 m` height) & Amasra (`60–70 m` on rib @ `1.5–2 m` height):** Both missed explosive roof CH4 layers (`CH27` showed `1.69%` while foreman's handheld read `>5%`) `[CS_Turkish_Mine_Vent_Failures_2026.txt, p. 6-8, 17-19]`. Soma had **`0` sensors at the U3 origin** `[p. 11-13]`.
   - Polish statutory best practice places roof CH4 sensors `2–10 m` from longwall/tailgate zones `[CS_Polish_High_Methane_Mines_2020.txt, p. 6-11]`, directly validating PranRakshak's `15–50 m` roof-mounted `[Node A, Node B]` bracketing geometry.

4. **Low-Power Electrochemical Architecture over `MQ`-Series & `Wi-Fi`:**
   - `CS_Confined_Space_Toxic_Gas_2023.txt [p. 2, 5-8]` directly confirms that `MQ`-series metal-oxide sensors suffer poor selectivity and narrow T/RH compensation (validating restricting `MQ-4` strictly to benchtop mains demo only and requiring electrochemical + IR `INIR2-ME5` for real deployment), while confirming `ESP8266` Wi-Fi drains batteries compared to sub-`0.5 W` electrochemical/AFE + 2.4 GHz BLE (`Alphasense + 10 uA LMP91000` achieved `<0.5 W`, `±0.6 ppm` CO accuracy).

5. **Offline Edge `<4.5 W` 1D FV ADE RPi 4 Clone + Battery Backhaul + BLE Latency Advantage:**
   - **Compute & Speed:** 3D FDS LES takes `7.39–32.84 h` for one `420 s` event `[CS_Heading_Fire_Aux_Vent_2025.txt, p. 8]`, and commercial cloud DTs are static unidirectional "Visual Twins" blind upon surface link/power loss (`"power outages can blind the twin in a matter of seconds"`) `[CS_Mine_MultiLayer_Digital_Twin_2025.txt, p. 32-36]`. By contrast, 1D ADE network models match field transient CH4 reversals within `<3%` error `[CS_Reversal_Vent_Gas_2025.txt, p. 8-9]`.
   - **Wireless Cost & Protocol Fit:** Hardwired mine conduits cost `USD $15–$30/m` while wireless cuts on-site labor `60%–80%` `[CS_Underground_Mine_IoT_WSN_2024.txt, p. 4-5]`. LoRaWAN (`9.6 uW`, `15 min` sleep `[IEEE_IoTJ_2023, p. 14]`) uses pure ALOHA MAC with packet collisions and `"may take a few minutes"` to propagate alarms `[IoT_WSN_2024, p. 15, 25]`, failing Stage A (`<5 s`) and Stage B (`10 Hz` / `25–60 s`) determinism — validating BLE Mesh (`0.01–0.5 W`; TI `CC2650` `255.3 uW` @ `2.5 s` `[IEEE_IoTJ_2023, p. 14]`) over LoRaWAN and `9–12 W` Wi-Fi, provided battery backup keeps nodes alive when portal/mine breakers trip (Pike Vol 2 `[p. 22, 220]`, Soma `CH405` `[Baris, p. 10]`, Grosvenor 2024 blackout `[W4_007]`).

---

## (b) Parameters Needing REFINEMENT or CORRECTION

1. **Sensor Measuring Ceilings, Low-Range Precision & Mandatory `status_flags`:**
   - **Clipped Upper Ranges:** Legacy mine incidents failed when sensors saturated below true event levels: Pike River clipped at `2.96%` (fixed) & `5%` (handheld) while CO exceeded `>3,000 ppm` `[Vol2, p. 101, 106, 136-138, 228]`; Karadon capped `CO = 100 ppm`, `CH4 = 4%` `[Baris, p. 6]`; Soma capped `CO = 500 ppm` `[Baris, p. 10]` while Sago boreholing hit `1,300 ppm` `[W7_Sago]`.
   - **Required Calibration Guard:** Ensure `INIR2-ME5` (or full-scale `0–100%` vol CH4) is paired rather than catalytic pellistors/low-ceiling sensors alone, because **pellistors poisoned/latched at ~`2.5%–2.8%` after `>5%` exposure without alarming (`Monitor stuck`)** `[Pike Vol2, p. 136-138]`. Simultaneously tighten low-range precision far better than the `±0.25%` error rejected as `"not fit for purpose"` at `0.25%` CH4 zones `[Pike Vol2, p. 140]`. Expand CO measurement range `>= 2,000–5,000 ppm`.
   - **Mandatory `status_flags` Diagnostics:** Add explicit firmware flags for: (i) **overrange-latch / flatline freeze** (`dC/dt == 0` after spike), (ii) **tampering / bag / compressed-air blow-down** (rapid non-physical `dC/dt` + discordant local `u_B`, seen in `14` ignored bypass events at Pike `[Vol2, p. 141-142]` & `[W7_Pike_River]`), and (iii) **unenergized/disconnected/dead-node heartbeat**, explicitly catching UBB-style turned-off detectors and Soma/Karadon power-drop blackouts `[UBB p. 10; Baris p. 10]`.
   - **Bench-Only Note:** `MQ-4` + unshielded electronics are strictly limited to the Dec 20 PVC mains rig; `[CS_Confined_Space_Toxic_Gas_2023.txt, p. 2]` invalidates `MQ`-series stability/selectivity under variable mine T/RH.

2. **Brief VoD Pulse Discipline & Goaf/Blind-Heading Physics Bounds:**
   - **Goaf Self-Heating Hazard:** `CS_Vent_Methane_Spont_Comb_2020.txt [p. 10-26]` proves a sustained `+11% to +12.5%` airflow step (`U -> Y`) tripled mean goaf CO (`19.18 -> 59.65 ppm`, max `235 ppm`) and doubled ethylene/propylene by driving O2 into porous goafs. **Refinement:** PranRakshak's Stage B `u1 -> u2` step **MUST remain strictly transient (`25–60 s` pulse, never sustained ventilation boost)** in CSC-prone seams, and RPi 4 Stage B algorithms should compute Graham's Ratio / `dCO` vs `dO2` (`GR > 0.4 / > 3.0`, `[SHAW 2020; Deep Mine CSC 2023]`) to inhibit repeated pulsing over active goaf leaks.
   - **Blind-Heading Auxiliary Jet Turbulence:** `CS_Heading_Fire_Aux_Vent_2025.txt [p. 9-12]` shows an auxiliary duct creates a `14–24 m` well-mixed recirculation zone (depending on `Df = 10–20 m`) that destroys 1D roof-layer plug advection. **Refinement:** RPi 4 JSON-graph topology must mark aux-ducted headings separately so Stage B dispersion localization widens error bars or flags plug-flow breakdown there.
   - **Minimum Dilution Target Velocities:** Rather than an arbitrary `u2`, target calibrated thresholds against statutory/experimental benchmarks: `>= 1.0–3.0 m/s` working face (`Baris 2026`), `> 1.8 m/s` critical downward smoke-prevention velocity (`Hu 2023`), and `~3.0 m/s` main velocity past blind-heading junctions (`Salami 2025`).

3. **Environmental Ruggedization (`IP67`, `-40..+80 C`) & Tamper-Evident Audit Ledger:**
   - Underground mine extremes reach **`-40 C` to `+50 C` field** (`IEEE_IoTJ_2023, p. 9`) and WSN guidelines specify **`IP67`** and **`-40 to +80 C`** (`IoT_WSN_2024, p. 21`) plus humidity false-alarm protection (`China_2022, p. 6`) — requiring heated/protected Pitot condensate traps and cold-derating guards on `3.2V LiFePO4` cells and electrochemical electrolyte kinetics.
   - **Anti-Fraud Telemetry Ledger:** `CS_MSHA_Upper_Big_Branch_2010.txt [p. 7, 10]`, `Amasra [Baris, p. 17-19]` (`6 h` at `>1.5%`, `>5%` twice ignored), and `Listvyazhnaya [W7_Listvyazhnaya]` prove operators falsify books and silence alarms. RPi 4 TSDB (`I17/I15` top HOQ priorities in `Heliyon 2023, p. 9-10`, `IEEE 1588 PTP` timestamping in `MultiLayer_DT_2025, p. 20`) should append cryptographic hash-chained tamper-evident logs of every `Θ_abs`/`Θ_slope`/status event.

4. **Corpus Verification Gaps (Explicitly Unverified by D7 Literature — Do Not Assume):**
   - None of D7's `19` PDFs or `27` articles empirically measure **Emslie 2.4 GHz constants (`0.35 dB/m` straight, `30 dB` `90°` corner)**, **turbulent Taylor dispersion `D_x = 10.1*a*u_star` (`f = 0.045 / 0.020`)**, **`SDP810-125Pa` / `XGZP6897D` Pitot specs**, or **BLE Mesh `11-byte` unsegmented PDU framing**. (`W7_Taylor_dispersion.md` covers laminar `D_eff = D(1 + Pe^2/48)` only; `IoT_WSN_2024` confirms `+6 dB`/doubling free-space loss and mandatory corner repeaters/Fresnel clearance only.) These parameters must be validated by the RF/Fluid-Mechanics sub-tracks rather than treated as proven by D7.

---

## (c) Hard PHYSICAL / REGULATORY Boundaries (~20% Un-Tacklable Limit)

1. **Intrinsic Safety (`Ex ia`) vs Live Underground Hardware & Post-Blast Spark Ban:**
   - Minimum CH4 ignition energy is **`0.29 mJ` (`9.8%` CH4)** — even a contraband wristwatch battery can trigger an explosion `[CS_Pike_River_Royal_Commission_Vol2_2012.txt, p. 185, 188]`.
   - Statutory cut-offs (`2% CH4` in Poland `[Polish_2020, p. 6-11]`, US/NZ rules) force non-IS circuits off; crucially, during **Sago 2006**, mine rescue teams were **evacuated at `3:40 AM` Jan 3 solely because the energized AMS stayed powered and posed a methane spark hazard** `[W7_Sago]`. Unless PranRakshak nodes (`3.2V LiFePO4`, ESP32-C3, `85 dB` buzzer/strobe, INIR2-ME5) undergo full `Ex ia` (`IECEx / ATEX / MSHA`) encapsulation and energy-limiting certification, they cannot legally remain energized in explosive zones.

2. **Blast Destruction & Mandatory Surface-Drawn Tube Bundles:**
   - No local electronic node (`L = 15–50 m`, plastic/IP67 enclosure) survives windblasts `>20 m/s` `[Pike Vol2, p. 163]` or propagating methane/coal-dust explosions: Karadon/Amasra/Pike fixed sensors and cables died immediately `[Baris, p. 6-19; Pike Vol2, p. 220]`, and **secondary explosions killed `5` rescuers at Listvyazhnaya** `[W7_Listvyazhnaya]` and struck Nov 24–28 at Pike River. Steel-armored / sheltered surface-drawn **tube bundles** (`>=20 min` lag) remain irreplaceable for post-blast remote gas analysis `[Pike Vol2, p. 133, 363-364; NSW Audit W4_011]`.

3. **Non-Gas / Instantaneous Kinetic & Systemic Root Causes Beyond Sensing/Ventilation:**
   - **Geotechnical / Roof Falls (38% of accidents in China):** `910` roof accidents (`1,222` deaths) in 2013–2020 `[Heliyon 2023, p. 4, 11]` — falling rock both kills directly and severs monitoring cables `[China_2022, p. 6]`, which a 1D FV ADE gas/airflow clone does not predict `[MultiLayer_DT_2025, p. 22, 32]`.
   - **Instantaneous Ignition Triggers & Propagating Fuels:** **`35 kA` lightning** penetrating weak `5 psi` foam seals (`W7_Sago`), **`64%` shearer/roadheader sandstone pick sparks** (`Polish_2020, p. 2, 4`; `UBB p. 12`), **`90.5%` failed rock-dust inerting (`UBB p. 16`)**, **`23%` annual diesel flameproof failure** (`Pike Vol2, p. 186-193`), and missing refuge bays / self-rescuers (*"no rooms to survive in"*, Amasra `W4_017`; failed O2 packs at Sago `W7_Sago`; `30-min` SCSRs in a `2.3 km` drift at Pike `Vol1 p. 25`).
   - **Human / Regulatory Sabotage:** Bypassed machine interlocks, plastic-bagged/compressed-air-blown CH4 sensors (`Pike Vol2, p. 141-142`), disabled alarms (`Karadon`), and `>=1 h` inspection tip-offs / two sets of books (`UBB p. 7, 10`) defeat software-only analytics unless tamper-evident physical/organizational enforcement exists.

---

## Full Page-Cited Evidence Extraction

# Full Extraction Across 19 PDFs & 27 Web Articles (`D7_Global_Disasters_Reversal_And_DigitalTwins`)

---

## Group A — Ventilation Reversal, Fire, Explosions & Industrial Leaks (12 PDFs)

### 1. `CS_Reversal_Vent_Gas_2025.txt` (Zhang & Li, *Fire* 2025, 8, 158; 12 pp.)
- **Mine & Network Model:** JIU LI Coal Mine (Jiaozuo, 0.9 Mt/a); main fan `2K60-4No.24` (`740` r/min forward -> `340` r/min reverse; normal airflow `Q = 5391 m^3/min`, resistance `R = 1888.4 Pa`). TF1M3D network model with `193` nodes, `242` branches, `21` air doors `[CS_Reversal_Vent_Gas_2025.txt, p. 2-3, 7]`.
- **Regulatory Reversal Requirements (China):** Reversal drill `>=2 h`, direction-switch time `<=10 min`, reversed airflow `Q_rev >= 40%` of normal airflow `[CS_Reversal_Vent_Gas_2025.txt, p. 2-3]`.
- **Governing Equations `[p. 5-6]`:**
  - Unsteady airflow momentum Eq(1): $P - \rho g S \sin\theta - \frac{\lambda U}{2 S^2}\rho Q|Q| - \zeta_t \frac{\rho Q^2}{2S} = \rho S \frac{dQ}{dt}$ (with fan/reversal shock loss factor $\zeta_t = 1.05\text{–}1.15$).
  - Transient branch resistance Eq(2): $r_t = \xi_t (\lambda/8)(U/S^3)$.
  - 1D Advection-Dispersion Gas Transport Eq(3): $\frac{\partial C}{\partial t} + v \frac{\partial C}{\partial x} = E_x \frac{\partial^2 C}{\partial x^2} + W_s$.
  - Node-branch network matrix equations Eq(4)–(8): $A M = A^{**} W_s + D$, $B H = B H_f + B P_e + B \delta$, with inertia term $\delta_j = \rho_j \frac{L_i}{S_i \Delta t}(Q_j^{(0)} - Q_j)$.
- **Field 6-min Fan-Stoppage Reversal Validation (`JCB4` CH4 @ 60 s):**
  - Return air washes back over working faces, creating **two CH4 concentration peaks** during reversal `[p. 7-9]`:
    - `1101#` face: normal `12.41 m^3/s`, `5.51 m^3/min`, `0.73%` CH4 -> reversed `3.486 m^3/s`, `2.76 m^3/min`; measured peak `1.62%`, simulated peak `1.64%` at `948 s` (`1.23%` error); new steady state measured `0.94%` vs simulated `0.90%` (`2.13%` error).
    - `15011#` face: normal `12.86 m^3/s`, `5.32 m^3/min`, `0.69%` CH4 -> reversed `3.402 m^3/s`, `2.66 m^3/min`; measured peak `1.60%` vs simulated `1.60%` at `852 s`; new steady state `0.85%` measured vs `0.95%` simulated.
    - Overall model error `<3%` `[p. 8-9]`.
- **Stoppage Duration Sensitivity (`10 min` vs `6 min` vs `0 min` non-stop) `[p. 9-10]`:**
  - `1101#` CH4 peak: `1.93%` (`1.30x` non-stop) at `10 min` vs `1.64%` (`1.11x`) at `6 min` vs `1.48%` (`0 min`), with excess-peak integral area `1.22x` (`10 min`) and `1.26x` (`6 min`) relative to baseline.
  - `15011#` CH4 peak: `1.89%` (`1.35x`) at `10 min` vs `1.60%` (`1.14x`) at `6 min` vs `1.40%` (`0 min`), peak area `1.35x` / `1.51x`.
- **Historical Reversal/Fire Benchmarks Cited `[p. 1-2]`:** Songzao Mine (Sep 27, 2020): `16` dead (`15` CO poisoning), `42` injured; Babao Mine (Mar 29, 2013): `36` dead, `12` injured.

### 2. `CS_Heading_Fire_Aux_Vent_2025.txt` (Salami, Brune, Xu, *Safety in Extreme Environments* 2025, 7:6; 21 pp.)
- **Context:** Smoke causes `>85%` of confined-space fire deaths; `>150` US mine fires recorded since 2000 `[p. 2]`.
- **FDS 6.7.7 LES Configuration `[p. 5-6]`:** $Pr_t = 0.5$, $Sc_t = 0.5$, $C_s = 0.17$; concrete walls `0.2 m` thick ($\rho = 2100\text{ kg/m}^3$, $c = 879\text{ J/(kg}\cdot\text{K)}$, $k = 1.10\text{ W/(m}\cdot\text{K)}$); ambient `20 C`, `101,325 Pa`; Heptane pool fire with `SOOT_YIELD = 0.1`; CFL `0.8–1.0`; `420 s` run time scaled 10x from `4200 s` real fire.
- **Scenario & Instrumentation:** `29.4 MW` Atlas Copco Boomer WE3 C jumbo (`237 kW` engine requiring `14.2 m^3/s` air at `0.06 m^3/s/kW`) inside a `50 m` blind heading (`4 m x 5 m`) branching off a `200 m` main airway; auxiliary fan `5 m` upstream of junction feeding a `Phi 0.6 m` duct ending at `Df = 10, 15, 20 m` from face; main airway velocities tested at `2, 3, 4 m/s`; thermocouples `0.5 m` below roof at `2 m` spacing `[p. 3, 5]`.
- **Grid Independence & Compute Time `[Table 3, p. 8]`:** `0.2 m` mesh (`1,323,000` cells) required `32.84 h`; `0.4 m` mesh (`170,100` cells, chosen with $D^* = 3.67$, $D^*/\Delta x \approx 10$) required `7.39 h`; `0.5 m` mesh (`84,672` cells) required `3.71 h`.
- **Physics Findings `[p. 9-12]`:**
  - Auxiliary discharge jet destroys roof smoke stratification, forming a well-mixed turbulent recirculation zone `~14 m` (`Df = 10 m`), `~19 m` (`Df = 15 m`), and `~24 m` (`Df = 20 m`) from the face.
  - At `2 m/s` main velocity, smoke backflows `~15 m` upstream past the heading junction into the main airway.
  - **Critical main-airway velocity `~3.0 m/s`** clears all smoke forward without junction back-layering; smoke cuts visibility from `30 m` down to `~5 m`. Straight-tunnel 1D approximations underpredict bifurcation backflow.

### 3. `CS_Turkish_Mine_Vent_Failures_2026.txt` (Baris, *IJCS&T* 2026, 13:50; 26 pp.)
- **Global Fatality Rate Benchmark `[Table 1, p. 2-3, 20]`:** 2010–2022 global sample: `32` ventilation accidents killed `642` miners (`China: 15/330 = 51.4%`, `0.0077` vent deaths/Mt vs **Turkey: `16/422`**, **`2.48` vent deaths/Mt** overall [`2.17` lignite, `4.7` hardcoal]; historic Turkey blasts: Armutcuk 1983 `103/183`, Kozlu 1992 `263/283`). Turkey suffered `57` ventilation deaths during 2014–2022 alone `[p. 20-24]`.
- **Karadon Disaster (17 May 2010, `-540 m` level, `30` dead) `[p. 4-8]`:**
  - Auxiliary fans grossly undersized: `7.5 kW` (`185 m^3/min` -> `0.17 m/s`) and `30 kW` (`240 m^3/min` -> `0.22 m/s`) via `Phi 600 mm` ducts in `18 m^2` headings (vs `1–3 m/s` required).
  - Following `12:59` EKB1 blast outburst, `CH32` exceeded `4%`, CH4 slug migrated `~6 min` to EKB2 (`>4%` at `13:16`), detonating at `13:27`.
  - Control-room alarms were deactivated; **zero audio or visual face alarms** existed; sensors `CO37 (0–100 ppm)` and `CH55 (0–4% CH4)` were improperly placed **`20–25 m` back from face at `1–1.5 m` height** instead of in the upper-third roof layer.
- **Soma Disaster (13 May 2014, `301` dead) `[p. 9-13]`:**
  - Single `110 kW` main fan (`2000 m^3/min`); South panels lacked an independent return airway, causing `209` deaths from recirculated contaminated air; U3 winze restricted airflow to `30–40 m^3/min` (`0.042 m/s` opposite intended direction).
  - **No sensor at U3 origin**; `CH405` read `0.201%` when power tripped at `14:50`, spiked to `3.904%` at `15:15`, then died completely; `CO545/501/431` (`725/900/1120 m`) **saturated at `500 ppm` sensor cap** by `15:02–15:08`.
  - Reversal executed `17:30–17:40` (`5 min` to stabilize) saved `120` miners in unaffected intakes; victims showed `44.3–99.6%` COHb with missing/insufficient SCSRs.
- **Amasra Disaster (14 Oct 2022, `42`–`43` dead) `[p. 13-19]`:**
  - `300 kW` main fan delivered `3750 m^3/min` shared across 7 auxiliary fans demanding `3640 m^3/min`, leaving `0.2–0.33 m/s` at `-320 m` face (vs `1–1.5 m/s` needed).
  - `CH27` was mounted **`60–70 m` from the face on the rib at `1.5–2 m` height** (`0.7% -> 1.69%` at `18:09` shotfiring; `CH37` `0.4% -> 0.57%`) while a foreman handheld detector hit `>5%` at the face.
  - Audit of `CH27` Jan 2021–Oct 2022 history revealed `>1.5%` exceedances lasting up to `6 h` and `>5%` twice prior.
- **Regulatory & Tampering Gaps `[p. 20-24]`:** Turkish operators overloaded monitoring with `36 to >100` sensors per station, exploited ambiguous cross-section placement laws (contrasted with US `30 CFR § 75.351`), and received advance inspection notice allowing AMS tampering.

### 4. `CS_Mine_Ascensional_Fire_Exp_2024.txt` (Zhang & Li, *Fire* 2024, 7, 223; 14 pp.)
- **Governing Network Equations Eq(1)–(9) `[p. 2-4]`:** $A M = D$, $B H = B H_f + B P_e + B \delta$, thermal resistance term $h_{r,j} = (T_{j,F}/T_{j,0}) R_{t,j} \rho_0 Q_0^2$, local smoke throttling $h'_{e,r} = \frac{1}{2}\zeta \rho v^2$ with $\zeta = (1.7 k_s / (1 - k_s))^2$ ($k_s = 0.285\text{–}0.41$, modeled as `0.4`), and 1D ADE $\frac{\partial c_j}{\partial \tau} + v_j \frac{\partial c_j}{\partial x} = E_x \frac{\partial^2 c_j}{\partial x^2}$.
- **Experimental Loop (`3800 x 1000 mm`, `Phi 50 mm`, `1 kW` heater, `4.5 / 6 / 7.5 / 9 V` fan voltages) `[p. 5-8]`:**
  - At `4.5 V` and `6 V`, the ascending side branch stagnates and reverses (`vl-min = -0.32 m/s` and `-0.14 m/s`), driving side peak temperature `T1-2` to `101.35 C` and `98.00 C`.
  - At `7.5 V` and `9 V`, forward flow holds (`vl-min = +0.02 m/s` and `+0.2 m/s`), dropping `T1-2` to `79.90 C` and `77.95 C`; peak fire throttling pressure is `5.51 Pa` at `4.5 V` vs `5.26 Pa` at `9 V`, with zero hot smoke entering the side branch at `9 V`.
- **Full-Mine TF1M3D Simulation (`Q = 58.66 m^3/s`, `R = 1192.6 Pa`, `P_nat = 441.79 Pa`, `0.35 N*s^2/m^8`, `60 m` elevation diff, `540 r/min`, `1058 C` fire for `5946 s`) `[p. 8-13]`:**
  - Belt uphill airway stagnated at `430 s`, peaked in reverse at `-3.95 m^3/s` at `825 s`, invaded `401` intake at `2070 s` and `402` working face during `2055–2910 s` (and a second wave `4575–5115 s`); direction recovered only at `4950 s` and full Q at `6915 s`.
  - **Countermeasure Verified:** Increasing fan speed from `540 -> 740 r/min` **completely eliminates airflow reversal** and clears the belt roadway by `5520 s`.

### 5. `CS_Mine_Roadway_Smoke_Test_2023.txt` (Hu et al., *Sci. Rep.* 2023, 13:3683; 11 pp.)
- **Experimental Setup `[p. 2]`:** Inclined quartz pipe `Phi 80 mm x 3 m` ($c_p = 0.94\text{ kJ/(kg}\cdot\text{C)}$ vs sand/gravel `0.92`, steel `0.46`) and parallel loop `3.8 m` (`2.2–4.8 m`, `Phi 44 mm` quartz main / `Phi 45 mm` metal side); `WRNK-191` thermocouples (`0–800 C`, `±0.75% t`); `W410C2` anemometers (`0–5 m/s`, `±0.2 m/s + 3% MV`).
- **Equations Eq(1)–(6) `[p. 4-5]`:** $h_t = 0.5 c_t \rho_2 u_2^2$, $c_t = 2 He/(1 + He)$, $He = s/(c_p T_0)$, ADE $\frac{\partial c}{\partial \tau} + v \frac{\partial c}{\partial x} = E_x \frac{\partial^2 c}{\partial x^2}$, thermal head $H_F = \int_{z_1}^{z_2} \rho g\, dz$.
- **Critical Velocity Threshold (`Table 2`, `[p. 1, 6-7, 10]`):** Fan voltages `4.5 / 5 / 6 / 7.5 / 9 V` yielded main velocities `1.69 / 1.79 / 1.91 / 2.2 / 2.62 m/s` (side `0.26 / 0.34 / 0.45 / 0.65 / 0.78 m/s`). Only `4.5 V` exhibited smoke reversal; **critical downward airflow velocity = `1.8 m/s`** (`>1.8 m/s` prevents smoke retrogression).
- **Dayan Mine TF1M3D `[p. 4, 9-10]`:** `3` inlets / `1` return (`Q = 93.32 m^3/s`, `P = 2233.02 Pa`, `P_nat = 166.153 Pa`). Below `540 r/min`, weak-flow area reverses CO into `13,006` face at `900 s`, reaches intake at `1575 s`, fills at `1800 s`, and takes until `5160 s` to clear. Authors recommend **fan RPM boost / double fan** and warn whole-mine reversal contaminates wide mine areas unless the fire sits directly in the main intake `[p. 9]`.

### 6. `CS_Deep_Mine_Spont_Comb_2023.txt` (Wang et al., *Fire* 2023, 6, 396; 18 pp.)
- Spontaneous combustion (CSC) causes `>85%` of Chinese coal mine fires; deep mining spans `1000–1500 m`. Programmed temperature tests (`0.3 C/min`, `120 mL/min` air, GC `±1 ppm`) on Juye No.3 coal (`1# TC, 2# XC, 3# ZC`) `[p. 1-16]`:
  - `CO2` is unsuitable as a standalone indicator (confounded by native desorption and acidic water/carbonate reactions).
  - `CO` inflection temperatures sit at **`T1 = 80 C`**, **`T2 = 100–110 C`**, **`T3 = 140–150 C`**; `C2H4` appears at `80–110 C`; `C2H6` at `110–130 C`.
  - Composite indices $R_2 = +d\text{CO}/(-d\text{O}_2)$, $G_1 = \phi(\text{CO}) + d\text{CO}_2$, $G_3 = G_1/\phi(\text{O}_2)$, and $\phi(\text{CO})/\phi(\text{CO}_2)$ establish 4–6 graded CSC alert levels (blue `<=0.044..0.066` up to red `>0.221..0.329`, black `C2H2 > 0` at `>170 C`).

### 7. `CS_China_Coal_Explosion_Factors_2022.txt` (Zhang et al., *IJERPH* 2022, 19, 1002; 18 pp.)
- **2015–2019 Stats:** `57` gas explosions in China killed `365` miners; `~55%` occurred in classified "low-gas" mines and `44%` in central ventilation systems `[p. 1-2]`.
- **128 Extraordinary/Severe Gas Explosions (`>=30` deaths, 1950–2019; `56` risk factors) `[Table 2, p. 5-6]`:** Top triggers include `41` unaddressed safety hazards, `32` poorly trained workers, `26` gas-inspection violations, `18` local fan stalls/power failures, **`14` gas monitoring & control system faults** (falling rock severing signal/power cables, humidity-induced false alarms, telemetry interrupts `[p. 6]`), `13` improper local fan / recirculation setups, `13` cable breakage/bare joints, `11` series ventilation, and `9` metal friction sparks.
- DEMATEL-ISM-MICMAC causality model (`lambda = 0.0095`, `21` core factors) `[p. 11-14]`.

### 8. `CS_Mine_Fire_Fuzzy_SHAW_2020.txt` (Danish & Onder, *Safety and Health at Work* 2020, 11, 322–334; 13 pp.)
- CSC causes `75–90%` of global underground coal fires (`90%` China, `75%` India, `17%` US). Field case at AUCM (Turkey, `3.91 Mt/yr`, U-type ventilation `45.15 m^3/s`, `2.11 m/s`, `10` wall-monitoring stations) `[p. 1-12]`.
- 81-rule Mamdani Fuzzy system (`N2, O2, T, CO`) compared against Graham's Ratio $GR = 100 \cdot \text{CO}/(0.265\text{N}_2 - \text{O}_2)$ (`<=0.4` normal, `>3` active fire, `>=7` blazing) isolates true goaf leakage (`1409`, `610/2B`) while suppressing false alarms from seasonal intake air temperature drift and shotfiring CO spikes `[p. 1-12]`.

### 9. `CS_Polish_High_Methane_Mines_2020.txt` (Szlazak et al., *Min. Metall. Explor.* 2020, 37:567–579; 13 pp.)
- Upper Silesian Coal Basin (`~7400 km^2`, avg `10`, max `20 m^3/t` CH4 down to `1200 m`); 2018 output `63.4 Mt` emitted `916.1 M m^3/yr` (`1743 m^3 CH4/min`, `34.6%` captured by drainage) `[p. 2, 4]`.
- **2013–2018 Ignition Breakdown (`24` ignitions + `1` explosion):** **`64%` shearer/roadheader cutter picks striking sandstone roof**, `9%` goaf self-ignition, `9%` electrical spark `[p. 2, 4]`.
- **Polish Statutory Controls `[p. 6-11]`:** Face air velocity `0.3–5 m/s` (`2.5–3.5 m/s` typical), max roadway `8 m/s`; automatic power cut-off at `2% CH4`, worker withdrawal at `3% CH4`; main fans `2000–3500 Pa` (`>=785 Pa` minimum on upcast shaft); drainage efficiency `U`-system `41%` (capped `<=20 m^3/min` CH4 limit), `Y`-system `49%`, `U+parallel` `63%`; automatic CH4 sensors placed `2–10 m` from longwall/tailgate corners near roof.

### 10. `CS_Vent_Methane_Spont_Comb_2020.txt` (Tutak, Brodny et al., *Energies* 2020, 13, 4891; 31 pp.)
- Rybnik District Cat III gassy seam (`5.3 m^3/Mg`, Group IV high spontaneous-combustion risk, `47`-day incubation) monitored with 5 roof-mounted `MM4 SEVITEL` methanometers (`0–100%`, `0.1%` res) `[p. 10-26]`.
- **Critical Ventilation Trade-Off Observed in Live Switch `U -> Y` (`1050+400 -> 1200+450 m^3/min`, `+12.5%/+11.1%` airflow boost):**
  - `>=2% CH4` alarm exceedances plummeted **`1,295 -> 47`** (`25,900 -> 940 min`, `7.15 -> 0.19/day`, work stoppages `~2.5 h -> ~5 min/day`, `-13.72%` VAM, `+14%` drained CH4).
  - **HOWEVER**, sustained higher ventilating pressure drove O2 through the leaky goaf, **tripling mean CO (`19.18 -> 59.65 ppm`, max `57 -> 235 ppm`)** and **doubling ethylene (`0.04 -> 0.08 ppm`) and propylene (`0.03 -> 0.06 ppm`)** `[p. 10-26]`.

### 11. `CS_Ammonia_Refrig_Accidents_2022.txt` (Luo et al., *IJERPH* 2022, 19, 8230; 17 pp.)
- `69.4%` of Chinese cold storage relies on NH3 (`-33.34 C` boiling point). Between 2010–2020, **`82` Ammonia Refrigeration Accidents (ArRAs) killed `189` and injured `1,081`** (including Baoyuanfeng 2013: `121` dead / `76` inj; Shanghai Weng 2013: `15` dead / `25` inj; Hubei 2012: `0` dead / `479` inj). Warm months Q2–Q3 drove `57/82 = 69.51%` (July peak `12 = 14.63%`); causes were Equipment failure `55` (`67.07%`), Human `17` (`20.73%`), Material `6` (`7.32%`), External `4` (`4.88%`) `[p. 1, 3-5, 10, 14]`.

### 12. `CS_Confined_Space_Toxic_Gas_2023.txt` (Rajakumar & Choi, *Sensors* 2023, 23, 1590; 16 pp.)
- **Fatality Statistics `[p. 1-2]`:** Toxic/oxygen-deficient atmospheres account for `92%` of confined-space deaths (Selman), `82.4%` (KOSHA), `70.91%` (Iran), at `1.5x` general workplace fatality rate (OSHA/MSHA).
- **Hardware Critique Directly Relevant to Baseline Spec `[p. 2]`:** `MQ`-series metal-oxide sensors have limited selectivity and narrow T/RH compensation windows -> inaccurate readings; `ESP8266` Wi-Fi draws excessive power causing poor battery endurance.
- **Low-Power Electrochemical Architecture `[p. 5-8, 11-12]`:** Alphasense `NH3-B1`, `CH-D3`, `CO/H2S-D2`, `O2-A3` paired with TI **`LMP91000` AFE** (`10 uA`, programmable `0.5–9500 nA/ppm`, `-40 to +85 C`, `2.7–5.25 V`) achieves total sensor-module draw **`<0.5 W`**, **`±0.6 ppm` CO accuracy**, $R^2 > 0.98$, `1 Hz` Bluetooth `HC-05` (`2.4 GHz`, `+4 dBm`, `3 Mbps`, `-25..75 C`) with DHT11 (`±2 C, ±5% RH`) and `~10 h` runtime on `9 V` cell. Table 1 thresholds `[p. 8]`: H2S `10/15/100 ppm` (TWA/STEL/IDLH), CO `30/200/1200 ppm`, NH3 `25/35/300 ppm`, O2 `>=19.5%`, CH4 `<=1000 ppm` (NIOSH 8 h). Field wastewater pit logged `13 ppm` H2S/CH4, `18.2%` O2, `33%` RH.

---

## Group B — Official Forensic Inquiries (3 PDFs + Vol 2 Index)

### 13. `CS_MSHA_Upper_Big_Branch_2010.txt` (MSHA Final Report `46-08436`, Apr 5, 2010 ~3:02 PM; 40 pp.)
- **`29` miners killed, `2` injured** `[p. 2]`.
- **Root Ignition & Propagation `[p. 2, 6, 12-13]`:** Longwall tail-drum shearer struck sandstone roof causing CH4 ignition; shearer had `2` worn bits, `2` missing carbide tips, and removed/clogged water sprays with zero water pressure — allowing CH4 ignition to transition into a catastrophic coal-dust explosion across poorly inerted entries.
- **Monitoring, Compliance & Fraud Failures `[p. 7, 10, 16, 21, 36-38]`:** Unenergized gas detectors and falsified pre-shift/on-shift logs (`30 CFR § 75.360/362/364`); illegal `>=1 h` advance notice of MSHA inspections (`§ 103(a)`); **two parallel sets of examination books**; **`90.5%` (`1,225 / 1,353`) rock-dust samples non-compliant (`§ 75.403`)**; **`$10,825,368` total penalties** (`12` contributory / `9` flagrant + `360` non-contributory + `$142,684` contractor).

### 14. `CS_Pike_River_Royal_Commission_Vol1_2012.txt` (Royal Commission Vol 1, Nov 19, 2010 `3:45 PM`; 44 pp.)
- **`29` men killed, `2` survivors (`Daniel Rockhouse`, `Russell Smith`)** inside a single-entry `2.3 km` stone drift; `4` blasts total (Nov 19, Nov 24 `2:37 PM`, Nov 26, Nov 28) `[p. 12-28]`.
- **Operational & Management Collapse:** Only `42,000 t` coal shipped despite `36` consultants and `6` mine managers in `26` months; backlog maintenance written off Oct 2010; hydro-monitor panels widened `30 -> 45 m` leaving an estimated `~5,000 m^3` goaf holding `1,000–2,000 m^3` CH4 after an Oct 30 roof fall blew out a stopping.
- **Sensor, Fan & Regulatory Breakdown:** Only `4` fixed return sensors existed — **bottom of ventilation shaft broken for 11 weeks**, top shaft sensor unreliable & clipped, **`0` fixed sensors inbye of the main fan**; workers bypassed machine-mounted CH4 sensors; world-first underground main fan (non-flameproof) paired with blast-damaged backup surface fan; single second egress required climbing a `110 m` vertical ladder; DOL had only `2` inspectors and MED halted electrical inspections Jan 1, 2009; miners carried `30-min` self-rescuers.

### 15. `CS_Pike_River_Royal_Commission_Vol2_2012.txt` & `INDEX` (Technical/Forensic Chapters read across 404 pp.)
- **Telemetry & Tube-Bundle Latency `[Vol2, p. 22, 133, 220]`:** Real-time SCADA CH4 telemetry suffered **`29 s` and `44 s` reporting lags** plus **`8–13 s` trip relay delays** (tube-bundle surface draw lagged `>=20 min`), and fixed telemetry blinded instantaneously when the portal circuit breaker tripped on blast.
- **Sensor Saturation, Poisoning, Drift & Placement Failures:**
  - Restricted-zone `0.25%` CH4 sensors exhibited **`±0.25%` measurement error** ("not fit for purpose") `[p. 140]`.
  - Top ventilation-shaft CH4 sensor **clipped at `2.96%`** and pellistor/sensor behavior after `>5%` CH4 overrange caused **latched/flatlined ~`2.5%` / `2.8%` readings without triggering alarms** (`Monitor stuck`) `[p. 136-138]`.
  - Handheld detectors capped at `5%` CH4 `[p. 101, 106]`; CO reached `>3,000 ppm` `[p. 228]`.
  - Unmonitored buoyant **CH4 roof layering ("fuse")** along drift/workings without extension probes `[p. 113, 142]`; **Appendix 8 `[p. 396-400]`** shows `3.5–5%+` face CH4 concentrations diluting to `<1.25%` by central sensor `CH610`.
- **Intentional Sensor Tampering & Tracking Failures `[p. 141-142, 219]`:** Workers covered sensors with plastic bags, wedged metal clips, or blew compressed air on CH4 heads (`14` bypass reports ignored); `Northern Lights` RFID miner tracking failed inside steel vehicles/cages and broke down; surface tag board wrongly listed `34` vs actual `31` underground.
- **Ignition Physics, Flameproofing & Post-Blast Survival:** Minimum ignition energy of CH4 = **`0.29 mJ` at `9.8%` CH4** (`wristwatch battery` contraband enough to ignite `[p. 185, 188]`); diesel flameproof equipment failed `23%` of annual tests `[p. 186-193]`; explosion windblast exceeded `20 m/s` `[p. 163]`; NZDF bomb-disposal robot shorted in `550 m` water Nov 24 `[p. 220-221]`; tube bundles survived/provided surface gas trends post-blast `[p. 133, 220, 363-364]`.

---

## Group C — Digital Twins & IoT/WSN Benchmarks (4 PDFs)

### 16. `CS_IEEE_IoTJ_Mine_Monitoring_2023.txt` (Zhang et al., *IEEE IoTJ* 2023, 10(16):14507; 20 pp.)
- **Architecture & AI Accuracy:** 3-layer MIoT + Edge/Fog/Cloud stack `[p. 3-4]`; `DeepMines` Fog-LSTM CH4 forecaster reached `94.23%` accuracy on `Kozielski` (`28` sensors @ `1 Hz`, `9,199,930` samples), Edge Swin-YOLOv5 gained `+25%` `[p. 4-5, 13-14]`.
- **Underground Backhaul & Environment `[p. 5-9]`:** Optical fiber acts as intrinsically safe (IS) backbone (ring-cut vulnerability); leaky feeder requires repeaters every **`350–500 m`**; active RFID covers `<=100 m` vs passive `5–10 m`; environmental extremes span **`-40 C` (Mongolia) to `+50 C` (Western Australia)**.
- **Measured Ultra-Low-Power Node Benchmarks `[p. 14]`:**
  - TI **`CC2650` BLE** + 3 sensors (`2.5 s` sleep duty cycle): **`255.3 uW`** average power.
  - **`LoRaWAN`** (`Pervasive Nation` + 4 sensors, `15 min` sleep): **`9.6 uW`** average power.
  - Piezoelectric harvesting: locomotive (`0.72 g` @ `21.88 Hz`) -> **`240.3 uW`** (ZigBee `CC2520`, `1 km` per `7 min`); water pump -> **`710.45 uW`**; airflow harvester (`6.3 m/s`) -> **`60 uW`** (4 units in parallel charge `1.2 mF` capacitor in `1 h` for `7` TX bursts over `4 min`).

### 17. `CS_Mine_MultiLayer_Digital_Twin_2025.txt` (Cacciuttolo et al., *Sensors* 2025, 25, 6650; 41 pp.)
- **Systematic Review & 8-Layer Architecture `[p. 6-7, 18-26]`:** Screened `50 -> 30 -> 15` DT studies (2020–2025) into an **8-layer Digital Twin**: (1) Physical, (2) Data Collection (RGB, LiDAR, IoT, `IEEE 1588 PTP` clock sync, Kalman/wavelet filtering), (3) Transfer (`3G/4G/5G/LoRaWAN/wired`), (4) Preprocessing/TSDB, (5) Model Fusion (3D CAD/Geo/FEM ANSYS/FLAC3D/COMSOL/ML), (6) Intelligent DSS, (7) Visualization/Control (GIS/AR/VR), (8) Closed-Loop Feedback.
- **Delphi Validation (`N=10`, Peru/Chile, `8–25 yrs` experience, `66.7%` response) `[p. 28-32]`:** `>60%` consensus on `8/15` statements; Wilcoxon `p = 0.001` (`0.002` on Q8 predictive simulation), Fleiss Kappa `0.056`, Cronbach alpha **`0.781`**.
- **Critical Gap Identified `[p. 32-36]`:** Today's commercial mine DTs are static unidirectional **"Visual Twins"** ("pretty dashboard" syndrome / cultural distrust), NOT closed-loop real-time bidirectional prescriptive twins; rock heavily blocks Wi-Fi/BLE forcing costly cables/repeaters + UPS (**"power outages can blind the twin in a matter of seconds"**).

### 18. `CS_Underground_Mine_IoT_WSN_2024.txt` (Cacciuttolo et al., *Sensors* 2024, 24, 6971; 31 pp.)
- **Systematic Review (`40 -> 32 -> 22` studies) & Cost Benchmark `[p. 4-8]`:** Armored/hardwired underground sensor conduits cost **`USD $15–$30/m`** (`100 m` run up to `$2,000` vs a few hundred dollars for WSN) while wireless cuts installation/maintenance labor **`60%–80%`**.
- **Table 4 Protocol Comparison `[p. 14-15, 24-26]`:**
  - **BT/BLE (`2.4–2.485 GHz`):** `>250 KB`, `1–100 m` range, `1000 Kbps`, `-20 to +20 dBm`, BLE power **`0.01–0.5 W`**, classic BT `1–7 d` battery (`7` nodes).
  - **ZigBee:** `4–32 KB`, `10–100 m`, `20–250 Kbps`, `10–100 mW`, `6500` nodes, `100–1000 d` battery.
  - **Wi-Fi (`2.4 GHz` AP):** `>1 MB`, practically `200–300 m` underground line-of-sight AP, `11 Mbps`, `9–12 W`, `1–5 d` battery (`30` nodes).
  - **LoRaWAN:** `>16 MB`, `10–20 km` surface / **`10 km` underground via Tree repeaters**, `0.3–50 Kbps`, `-137 to -150 dBm` sensitivity, `5–10 yr` battery, `1000` nodes/GW, **pure ALOHA MAC causes collisions and `"may take a few minutes"` alert latency**.
- **Deployment Spec `[p. 18-21, 25-26]`:** Requires **`IP67` enclosures**, **`-40 to +80 C`** operating rating, Fresnel-zone clearance, **`+6 dB` path-loss per distance doubling**, and Mesh/Tree repeaters for corners/obstacles.

### 19. `CS_Coal_Mine_Digital_Twin_2023.txt` (Wang et al., *Heliyon* 2023, 9, e13608; 12 pp.)
- **Accident Hazard Hierarchy (China 2012–2021: `3,342` accidents / `5,978` deaths; 2013–2020 Appendix `[p. 4, 11]`):**
  - Roof collapses: `910` accidents (`38%`), `1,222` deaths (`1.34/acc`).
  - Gas accidents: `262` accidents, **`1,310` deaths (`28.5%` of total deaths — `5.00 deaths/acc`, #1 lethality!)**.
- **5D DT Pre-Warning & User Requirement Weights `[p. 3, 6-10]`:** Model triggers pre-warning at `4% CH4, 8% O2` (`<5–16%` explosive bounds). Kano + Entropy Weight Method (`Table 2`) ranks `Basic BR (0.6580)` led by **Rapid Response `B4 = 0.3438` (`0.2262` combined weight — #1 overall)**, Ease of use `B1 = 0.2694` (`0.1773`), Positioning `B2 = 0.2168` (`0.1427`); `Expected ER (0.1926)` led by Data Security `E3 = 0.4234` (`0.0815`); `Attractive AR (0.1494)` led by Reliability `A3 = 0.3426` (`0.0512`). QFD/HOQ top technical priorities: Database (`I17`), System Backup (`I15`), Fast Information Processing (`I8`), Modularity (`I21`), Automation (`I13`), Algorithms (`I24`).

---

## Web Bundles (`27` Articles: `19` in `W4_bundle.md` + `8` Dossiers in `W7_bundle.md`)

### `W4_bundle.md` (`19` Articles)
- **Kostenko (Oct 28, 2023, Kazakhstan — `W4_001, W4_012, W4_013, W4_014`):** `~500 m` working depth (`252` underground, `206` evacuated, **`46` killed, `28` seriously injured incl. `15` CO**). CH4 blast & fire propagated `>4 km`; 100% employer fault, `10` convicted (director `8 yrs`); `>100` ArcelorMittal Temirtau deaths since 2006. CarbonMapper measured **`2,630.356 kg/hr`** (Apr 2023) and **`1,729.342 kg/hr`** (Aug 2023) CH4 super-emitter plumes prior to blast. Successor Qarmet pledged `$300M` 5-yr safety overhaul (positioning, early degassing, ventilation, gas analysis).
- **Tarlaagzi HEMA (Dec 2026, Turkey — `W4_002`):** CH4 ignition during underground dismantling injured `>=14` miners.
- **Tabas Parvadeh 5 (Sep 21, 2024, Iran — `W4_003, W4_004, W4_005, W4_006`):** `65–70` miners in Blocks B & C (`200 m` deep down `700 m` tunnel; `47` in Block B: `30` dead + `17` inj), final toll **`52` dead** (initial `34/50/51/52`), `>20` injured. Expert Samadi: `3%` CH4 pocket ignited releasing odorless CO/CO2 asphyxiants; mine **lacked jet fans and adequate CH4 sensors**; `>76%` of Iranian mines lack HSE units; `~105` coal deaths/yr since 1994 (incl. `42–43` dead in 2017 Zemestan-Yurt).
- **Grosvenor QLD (Jun 29, 2024, Australia — `W4_007, W4_008, W4_009, W4_010, W4_011`):** Tailgate CH4 ignition (`~500 m` deep); **`150` miners self-evacuated safely in near-complete darkness after power cut**, guided by real-time TARP telemetry; mine sealed + inertized with N2 and QMRS GAG jet engine (~1 mo to Jul 25/Aug 1). Follows May 2020 Grosvenor blast burning `5` workers (bypassed CH4 safeguards, omitted spont-comb monitoring) and Jan 2024 CH4 exceedance. NSW Resources Regulator post-Grosvenor audit of 8 gassy longwalls (`W4_011`) logged **`464` findings** (`43` enforcement actions, `18` notices across 7 mines), mandating polymeric-injection thermal monitoring, seal-sequence/overpressure hardening, and strategic **tube bundle** systems.
- **Amasra TTK (Oct 14, 2022, Turkey — `W4_015, W4_016, W4_017`):** `110` underground (`~250 m` depth), **`43` dead** (`40–41` initial), `11–28` injured, `58` escaped; witness: *"No rooms to survive in, no pockets for shelter"*. Inquiry ruled TTK 100% at fault across 9 negligence counts (ventilation, CH4 buildup, coal dust, ignored warnings; `23` defendants, `4` facing up to `1,080` years).
- **MSHA UBB Appendices Index (`W4_018 / msha.gov`):** Inventories forensic evidence sets `U-5` (portable detectors), `U-6` (Pyott-Boone tracking / Minecom UHF leaky feeder), `U-10` (machine-mounted CH4), `U-14` (Pyott-Boone CO), `V` (Vaisala lightning), and `AJ`.
- **Pniowek (Dec 23, 2025, Poland — `W4_019`):** CH4 outflow at **`830 m`** killed `2` miners, `8` rescued (after Apr 2022 blasts killed `14`; `15` Polish mining deaths in 2025).

### `W7_bundle.md` (`8` Assigned Disaster Dossiers)
- **`W7_2024_Tabas_coal_mine_explosion.md`:** `69` miners inside (`47` Block B, `22` Block C), `51` dead, `20` injured (`250 m` deep); MP Saeedi testified safety system was offline and central alarm was broken/non-existent.
- **`W7_Amasra_mine_explosion.md`:** `18:30` blast at `300 m` depth (`110` inside -> `42–43` dead, `27` injured, `58` saved).
- **`W7_Kostenko_mine_disaster.md`:** `02:33 ALMT` fire/blast at `700 m` level (`252` inside, `205` out, `46` dead, `15` CO injuries, flooded roadways slowed search).
- **`W7_Listvyazhnaya_mine_disaster.md` (Nov 25, 2021, Kemerovo):** `285` underground; ventilation-shaft coal-dust fire + blast killed **`51` people (`46` miners + `5` rescuers killed by a second blast)**, `53` rescuers injured, `49` hospitalized. Passed state inspection Nov 19 just 6 days earlier despite high-CH4 complaints and a prior fire 10 days earlier; managers and 2 state inspectors arrested.
- **`W7_Pike_River_Mine_disaster.md`:** `NZ$50M` drift re-entry reached `2.26 km`; borehole cameras located `12/29` victims; confirms workers blew compressed air directly onto CH4 sensors to defeat alarms.
- **`W7_Sago_Mine_disaster.md` (Jan 2, 2006):** After clean `5:50 AM` preshift exam, a **`35 kA` positive lightning strike at `6:26:36 AM`** triggered an explosion `2 s` later (`6:26:38 AM`) behind **`5 psi` Omega foam-block seals** (vs `20 psi` concrete standard); `208` MSHA citations in 2005 (`96` S&S); `90 min` delay calling rescue, `12 h` wait before entry; borehole hit **`1,300 ppm` CO** (`300–400 ppm` behind barricade); **rescuers evacuated at `3:40 AM` Jan 3 specifically because the energized AMS telemetry/cable system posed an ignition spark hazard**; `4` emergency O2 packs failed and miners removed SCSRs to hammer roof bolts for signals.
- **`W7_Soma_mine_disaster.md` (May 13, 2014, Eynez):** **`787` inside -> `301` dead (incl. `5` engineers), `486` rescued over `96 h`**. Fire ~`1,350 m` from portal (`14:30–15:00`) engulfed conveyor/cables -> power trip halted fans -> **airflow reversed ~`17:00`**. Contrast: Turkey `7.22` deaths/Mt (2008) vs China `1.27`; mine output ramped `0.53 -> 3.8 Mt`; cost squeezed to `$23.80/t` vs `$130–140/t` under `dayibasi` gang-boss bonuses; cites Baris 2026 on ambiguous 2015 sensor rules; CEO Can Gurkan sentenced `20 yrs`.
- **`W7_Upper_Big_Branch_Mine_disaster.md` (Apr 5, 2010 `3:27 PM`, `~300 m` deep):** `29` dead, `3` injured; Strata refuge chambers unreachable; rescuers walked past `4` bodies in zero visibility; underground entry delayed `2` months until July 2; `515` citations in 2009 (`1,342` over 5 yrs, `$382k` fines) preceded `$10.8M` MSHA civil + `$209M` DOJ settlement; superintendent Gary May pleaded guilty to advance inspection warnings and two sets of examination books.
*(Side verification note: `W7_Taylor_dispersion.md` inside the same bundle states laminar pipe effective diffusivity $D_{\text{eff}} = D(1 + Pe^2/48)$ where $Pe = a \bar{w}/D$, valid only after mixing length $L \gg a Pe$, with channel-geometry factor reaching `8.75x` between parallel plates and thin rectangles — turbulent friction-velocity forms such as `10.1*a*u_star` in the baseline spec lie outside D7's verified papers and require confirmation in fluid-mechanics/dispersion sub-tracks.)*
