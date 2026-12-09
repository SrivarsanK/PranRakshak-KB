---
type: research
project: "PranRakshak"
section: "04-Research"
sectionId: "SEC-05"
status: active
date: "2026-12-09"
topic: "Indian coal mine VoD (Tandsi), fan inertia ODEs, methane roof layering, Bowling/Novella lab duct rigs, and commercial VoD benchmarks from B3 + B5 + W5 + W7."
papers_read: 9
articles_read: 24
updatedAt: "2026-12-09T16:10:00+05:30"
tags:
  - research
  - deep-extraction
  - d3
  - project/pranrakshak
  - sec-05
---

> [!info] Navigation · **PranRakshak Deep Research Extractions**
> [[INDEX|🏠 Home]] · [[04-Research/_MOC|← 04 Research Hub]] · [[04-Research/Deep-Research-Empirical-Synthesis-And-Audit|Synthesis & Audit →]] · [[04-Research/papers/CATALOG|📄 PDF Catalog]] · [[04-Research/web-corpus/CATALOG|🌐 Web Catalog]]

# Deep Extraction D3 — Mine VoD, Methane Layering & Physical Lab Duct Rigs

> **Coverage:** `9` Full-Text PDFs · `24` Web Articles (`D3_VoD_Methane_And_Lab_Rigs`)

---

## Empirical Constants & Quantitative Findings

| Parameter / Finding | Value / Equation / Range | Context / Scope | Exact Source Citation |
| :--- | :--- | :--- | :--- |
| **DGMS India VoD Ban** | Demand ventilation **prohibited** in UG coal; main fans `24/7` constant full capacity | Indian coal mine statutory boundary | `[B3_Kumar_Maity_2022_India_VOD_Tandsi.pdf, p. 2, 4]` |
| **Tandsi UG Fan (`APG-2500`)** | `3.3 kV`, `250 kW` rated (`2` installed, `1` active = `500 kW`); `195 kW` avg (`78%` LF); `85%` static eff; curve `0–180 m³/s`, `0–7000 Pa` | Indian UG coal main centrifugal fan baseline | `[B3_Kumar_Maity_2022_India_VOD_Tandsi.pdf, p. 2–4, Fig. 1]` |
| **Tandsi Ventilation Energy Share** | Table 1: `13,26,513 / 76,54,432 kWh/yr` (`17.33%`; text `22%`); Table 2 baseline `17,08,200 kWh/yr`; `2 h` shift blast clearance | 3-shift UG coal mine baseline | `[B3_Kumar_Maity_2022_India_VOD_Tandsi.pdf, p. 4, Tables 1–2]` |
| **VSD Physics & Grid Emissions** | VSD eff `97–98%`; $P\propto N^3, H\propto N^2, Q\propto N$; `0.990` ($CO_2$), `0.00825` ($SO_2$), `0.00411` ($NO_x$) `kg/kWh`; life `25 yr` | Eqs. (1)–(8); `>65%` India coal power | `[B3_Kumar_Maity_2022_India_VOD_Tandsi.pdf, p. 3–5]` |
| **250 kW 3.3 kV VSD CAPEX (India)** | HW `USD 36,882` (`$148/kW`), inst `15%` + comm `5%` -> `$177/kW`; 5-yr TCO `C_TE = USD 71,920` (`$288/kW`) | Table 3 MV VSD cost breakdown | `[B3_Kumar_Maity_2022_India_VOD_Tandsi.pdf, p. 5, Table 3]` |
| **Tandsi VoD Scenarios & Leaks** | Static `10–28%` cut -> `27.10%–62.68%` ES (`17–7 mo` PBP); Dynamic `3–12%` cut -> `8.73%–31.85%` ES (`52–14 mo` PBP); `22%` mix = `~37%` GHG cut; Leaks `28%` SA ret / `74%` gold / `20%` CA | Tables 4–6; **no VFD Hz or `m/s` reported** | `[B3_Kumar_Maity_2022_India_VOD_Tandsi.pdf, p. 1, 6–8]` |
| **Thermal-Energetic Sensitivity (`90` runs)** | $Q$ `8.13–25.56 m³/s`, RH `45.97–89.66%` (`67.13%` mean), $T_{in}$ `24.14–33.72 °C`, $\Delta P$ `689–1532 Pa`, $P_{fan}$ `6.08–52.23 kW`, `SVE` `0.71–2.15 kW/(m³/s)` | `101.325 kPa`, $\eta\in[62,80]\%$; `r(Q,P_fan)=0.742`, `r(RH,ThEff)=-0.794` | `[B3_Casota_2026.txt, pp. 1, 6–9, Tables 1–3]` |
| **Psychrometrics & Latent Heat** | $w=0.62198 p_v/(P-p_v)$ (`0.0091–0.0293 kg/kg`), $h=1.006T+w(2501+1.86T)$ (`48.5–108.9 kJ/kg`); `79–89% RH` @ `~1015 m` | OLS `P_fan` $R^2=0.936$, `ThEff` $R^2=0.887$, `HeatProxy` $R^2=0.950$ | `[B3_Casota_2026.txt, pp. 6–9]` |
| **Anti-Layering Min Velocity & Fatal Blast** | Colombian statutory min **`0.5 m/s`** (`45%` mine / `85%` faces `<0.5 m/s`, `<0.3 m/s` post-blast); La Carbonera 2 (`12` dead): `4.5%` CH4 @ `08:33`, blast `7 min` later (`08:40`, `>1000 °C` hammer) | Gallery `2.2–4.4 m²`, $k=0.012\text{ kg/m}^3$, CH4 `5%–15%` explosive | `[B3_Vallejo_Molina_2024.txt, pp. 1–6, 10]` |
| **ANN Explosion Classifier Audit** | `2:8:8:1` MLP (`ReLU`/`Sigmoid`, `1,077,396` samples, `7-pt` MA): Accuracy `97.19%`, neg-prec `0.97`, **pos-prec `0.63`, pos-recall `14.0%`** (`25.4‰` FN rate) | `199` trajectories (`1.25 ± 0.30 m/s`, `1 m` waist height) | `[B3_Vallejo_Molina_2024.txt, pp. 7–12, Tables 4–5]` |
| **Goaf Airflow Step (`0.2 -> 1.2 m/s`)** | Rig `2×1.2×0.8 m` (`404 K`, `150 mL/min` He); `400 K` $\rho_{air}$ `-28%`; Inlet CH4 `-49%` (`7.5%->3.8%`); **Return CH4 `-57%` INTO explosive `5–15%` (`15.5->8.8%` @ `400 K`, `23->9.8%` @ `700 K`)** | 3D COMSOL `40%` CH4 source, `t=120->160 min` | `[B3_Li_2023_Different_Prevention_Effects_o.pdf, pp. 3–16]` |
| **Firedamp Roof Layering & Polish AVE** | $\rho_{CH4}=0.656\text{ kg/m}^3$; $L=v/[g(\Delta\rho/\rho)(Q/W)]^{1/3}$; unliquidated tailgate `≤ 6.0 m`; CH4 sensor `≤ 10.0 m` from face (`h=2.7 m`); `Ø1.0 m` aux duct (`141–212 m³/min`) cuts peak `3.05%->0.97%` | GZW W-1 longwall (`12.36 m³/min` CH4); CFD err `<12.2%` | `[B3_Tutak_Brodny_2018.txt, pp. 2–3, 7, 12, 19–22]` |
| **MVN Bond-Graph Transient ODEs & Scale Bench** | $L_f dQ/dt = H(t) - R Q|Q|$, $L_f=\rho l/S$, $R=\rho f\Pi l/(8S^3)$, $C dP/dt = \sum Q_{in}-\sum Q_{out}-\sqrt{P/R_{shock}}$; **`80 mm` ID PVC (`1:500`), `12 VDC` `35 m³/h` PWM fan `{75,85,95}%` @ `10 s`**, settles `~1–3 s` | GIPSA-Lab Arduino Mega 2560 + EKF; symmetry `B4==B5` unobservable | `[B5_Novella_Rodriguez_2022.pdf, pp. 4–15, Table 3, Figs. 6–7]` |
| **Ventsim Non-Linear Calibration** | Survey `>60 s` traverses (`3` within `5%`); `±10%` `R` infeasible -> **`85%–115%` (`±15%`)** converged `498` iters, error **`17.26% -> 1.42%`**; `<4 m³/s` error `-92.06% to +196.00%` | Shanxi `10 Mt/yr` (`154` nodes, `185` branches, `32` circuits) | `[B5_Vent_Model_Cal_2018.pdf, pp. 3–7, Table 1]` |
| **Long-Horizon Network Drift** | `343/449 -> 408/408` (`-47/+8` nodes, `-54/+11` br over 5 yr); `2× VOKD 1.8` (`44.2 m³/s`); `4.1 m³/s` surface short-circuits | Lupeni Mine (`5` horizons `300–650`) | `[B5_Radoi_2025_Lupeni_Vent_Network.txt, pp. 2–7]` |
| **Tracer Pulse Integral & Turbulent Re** | $Q = M/(\rho_g \int C\,dt)$; lab rig `Ø14.60×30.27 cm` chamber + `1.58 cm ID` outlet (`30–70 LPM`); **`Re > 4,500` needed** (`Re=3,678` -> `24.35% RSD` & `16.8–34.9%` err vs `Re=6,437` -> `2.04% RSD`); field mixing `~30 min` open vs `4–7+ h` bleeder; open door `16–33%` loss | **Jong (Dec 2013) PhD** inside `B5_Bowling_2011.txt` | `[B5_Bowling_2011.txt, pp. 12–13, 44–45, 87–108, 134–178]` |
| **Commercial VoD & Hardware Benchmarks** | Ventsim CONTROL `10–70%` (`6 mo+` PBP, `-3 h/blast`); ABB MPC Sweden `54%` vent / `21%` heat; Fosterville **2-speed `1500/1000 rpm`** motors + `6` Vigilante (`full-speed` PLC failsafe); Zephyr `10 W` `NEMA 4X` `$1,575` used; BLE RTLS `~50 m`; KICT CFD cap `-50%` size & lag | Industry commercial VoD & AQS specs | `[W5_bundle.md: W5_001–022]` |
| **Firedamp & Coalbed Methane Physics** | Firedamp **`4%–16%`** (`~10%` peak explosion); coal porosity `10–20%` (`0.1–1%` cleat), `0.1–50 mD`, India GEECL (`₹30/kg` CNG) / Essar (`10 TCF`) | Mine gas mixtures & CBM reservoirs | `[W7_bundle.md: W7_Coalbed_methane.md, W7_Firedamp.md]` |

---

## Specification Audit Against PRAN RAKSHAK Baseline

# PranRakshak Baseline Spec Audit (`D3_VoD_Methane_And_Lab_Rigs`)

## (a) Priors CONFIRMED by Evidence
1. **Unidirectional Step VoD (`u1 -> u2 > u1`, `25–60 s`) & Fan-Inertia Digital Clone (`tau_fan`):**
   - `B5_Novella_Rodriguez_2022.pdf [pp. 4–7, 13–15, Table 3, Figs. 6–7]` confirms the exact 1D momentum transient ODE $L_f \frac{dQ}{dt} = H(t) - R Q|Q|$ (`L_f = rho*l/S`, Atkinson `R = rho*f*Pi*l/(8*S^3)`), and demonstrates on a `1:500` cross-section **`80 mm` ID PVC rig** driven by a **`12 VDC` `35 m³/h` PWM centrifugal fan** switching `{75%, 85%, 95%}` every `10 s` that flow transients settle within `~1–3 s` (`< 10 s`). This confirms both our `12 V` PWM PVC benchtop rig topology and `tau_fan in [1, 10] s` fitting comfortably inside a `25–60 s` Stage B pulse window.
   - `W5_bundle.md [W5_001–002, W5_006–009, W5_014]` proves commercial VoD uses MPC empirical step-response models (ABB `54%` Sweden energy cut) and Ventsim CONTROL (`10–70%` energy cut, payback from `6 months`).
2. **Integral Mass-Balance Flush (`I_50`) & Intake-Lag Deconvolution Motivation (`tau_s`):**
   - `B5_Bowling_2011.txt (Jong 2013 PhD) [pp. 12–13, Eq. 2.11]` directly anchors tracer pulse-integral mass conservation $Q = M / (\rho_g \int C\,dt)$, validating the physical principle of time-integrating downwind velocity/concentration profiles rather than relying on single-instant peak amplitude.
   - `W5_bundle.md [W5_005 / newswise.com]` independently identifies intake housing lag $\tau_s$ as a key performance bottleneck (CFD cover optimization cutting enclosure volume `>50%` and intake lag).
3. **Deterministic Stage A Threshold/Slope (`C > Θ_abs OR dC/dt > Θ_slope`) Over Black-Box ML Alerts:**
   - `B3_Vallejo_Molina_2024.txt [pp. 11–12, Tables 4–5]` proves a `2:8:8:1` ANN achieved misleading `97.19%` accuracy yet delivered only **`14.0%` positive recall (`0.63` positive precision, `25.4 ‰` FN rate)** on `1.077M` trajectories — confirming PranRakshak's deterministic physics-first Stage A + Stage B architecture.
4. **Roof CH4 Sensor Placement & Low-Velocity Thermal Bridge (`< 0.4 m/s`) Necessity:**
   - `B3_Tutak_Brodny_2018.txt [pp. 2–3, 19–22]` ($\rho_{CH4} = 0.656\text{ kg/m}^3$, roof/dead-corner `3.05%` vs `0.97%` post-AVE, sensors `≤ 10.0 m` from face) confirms ceiling-mounted CH4 (`TGS2611-E00` / `INIR2-ME5`) and tight node placement near working outlets.
   - `B3_Vallejo_Molina_2024.txt [pp. 2, 10]` confirms `0.5 m/s` is the anti-layering minimum velocity (`< 0.3 m/s` dead zones caused catastrophic layering), validating our inclusion of a `< 0.4 m/s` thermal-bridge option where quadratic Pitot $\Delta P \propto u^2$ signal degrades.
5. **BLE Beacon Underground Spacing Baseline (`15..50 m`) & Digital Twin Architecture:**
   - `W5_bundle.md [W5_016–017 / epiroc.com, miningmagazine.com]` cites underground BLE beacon range at **`~50 m`** (matching our `L = 15..50 m` nominal spacing), while `W5_003` and `B5_Radoi_2025_Lupeni_Vent_Network.txt [pp. 2–7]` validate syncing Digital Clone resistance/topology maps against periodic short-circuits (`4.1 m³/s` leaks) and airway additions (`343/449 -> 408/408`).

---

## (b) Parameters Needing REFINEMENT or CORRECTION
1. **CRITICAL DEMO FIX — Benchtop Rig `u1 = 0.4 m/s` in `Ø 150 mm` PVC Sits in Transitional Poor-Mixing Regime:**
   - At `D = 0.15 m`, `u1 = 0.4 m/s`, and ambient air kinematic viscosity $\nu \approx 1.5\times 10^{-5}\text{ m}^2/\text{s}$, $Re = u_1 D / \nu = 4,000$.
   - `B5_Bowling_2011.txt (Jong 2013 PhD) [pp. 87–108, 177–178, Table 5.1]` proves empirically that gas tracers only achieve homogeneous radial mixing in **fully turbulent flow (`Re > 4,500`)**: transitional flow (`Re = 3,678`) yielded **`%RSD = 24.35%`** and **`16.8%–34.9%` concentration error**, vs **`2.04% RSD` at `Re = 6,437`**. Meanwhile `B3_Vallejo_Molina_2024.txt [pp. 2, 10]` flags `< 0.5 m/s` as buoyancy-layering risk.
   - **Action:** Increase Stage 3 benchtop baseline velocity `u1` from `0.4 m/s` to **`≥ 0.50–0.55 m/s` (`Re ≈ 5,000–5,500 > 4,500`)** and add a short turbulence/mixing baffle immediately downstream of the injection valve (since `L = 1.8 m` gives `L/D = 12`).
2. **CRITICAL SAFETY FIX — Upward VoD Interlock Near Over-Rich / Heated Zones (`B3_Li_2023`):**
   - `B3_Li_2023_Different_Prevention_Effects_o.pdf [pp. 7–16, Tables 5–6]` proves a velocity step `0.2 -> 1.2 m/s` halves inlet CH4 (`7.5% -> 3.8%` at `400 K`), **but pushes over-rich return-side pockets (`15.5%–23%`) DOWN INTO the `5%–15%` explosive band (`8.8%–9.8%`)!**
   - **Action:** Add a **pre-step safety interlock** to Stage B: abort or block automatic `u1 -> u2` airflow boosts if upwind/adjacent sensors register saturated/above-UEL CH4 (`≥ 4–5%`) or spontaneous-heating CO/thermal rise.
3. **Resistance Uncertainty, Low-Flow Error & Parallel-Branch Observability (`B5_Vent_Model_Cal_2018`, `B5_Novella_Rodriguez_2022`, `B5_Bowling_2011`):**
   - `B5_Vent_Model_Cal_2018.pdf [pp. 4–7]` proves `±10%` resistance bounds failed calibration convergence (`±15%` / `85%–115%` converged to `1.42%` overall error), yet branches **`< 4 m³/s`** still suffered **`-92.06%` to `+196.00%`** error.
   - `B5_Novella_Rodriguez_2022.pdf [pp. 11–13, Ex. 2]` proves symmetric parallel branches (`B4 == B5`) break global structural observability unless instrumented on *both* legs.
   - `B5_Bowling_2011.txt [pp. 166–170]` shows an intermediate open stopping door creates **`16%–33%`** tracer mass-balance discrepancy (which will bias uncalibrated `alpha_v * I_50` unless door state / Node-C ratio checks flag intermediate leakage).
   - **Action:** Use `≥ ±15%` branch resistance bounds in RPi 4 clone, widen error covariance for `< 4 m³/s` airways, instrument each symmetric parallel leg, and check intermediate leakage via downwind Node C.
4. **Psychrometric & Thermal Air-Density Drift (`B3_Casota_2026`, `B3_Li_2023`):**
   - Deep workings span `45.97–89.66% RH` and `24.14–33.72 °C` (`w = 0.0091–0.0293 kg/kg`, `h = 48.5–108.9 kJ/kg` `[B3_Casota_2026.txt, pp. 6–9]`) and `400 K` heating cuts $\rho_{air}$ by `28%` `[B3_Li_2023, p. 11]`. Fixed standard $\rho$ biases Pitot `u` and inertance `L_f = rho*l/S` — compute dynamic `ρ(T, P, RH)` inside Digital Clone.
5. **Dual-Speed Actuation Option Alongside VFD (`W5_014`, `B3_Kumar_Maity_2022`):**
   - `B3_Kumar_Maity_2022 [Table 3, p. 5]` puts a single `250 kW` `3.3 kV` MV VSD 5-yr TCO at **`USD 71,920`** (`USD 288/kW`), while Fosterville (`W5_bundle.md [W5_014 / ausimm.com]`) chose **dual-wound 2-speed motors (`1500 / 1000 rpm`)** over VSDs for CAPEX/reliability — an ideal match for PranRakshak's discrete two-state `u1 -> u2` VoD architecture without requiring VSDs everywhere.
6. **Baseline Parameters Outside D3 Corpus Scope (Flagged, Not Guessed):**
   - Taylor dispersion formula `D_x = 10.1 * a * u_star` (`rock f = 0.045`, `duct f = 0.020`), Emslie 2.4 GHz attenuation (`0.35 dB/m`, `30 dB` corner loss), `11-byte` unsegmented BLE Mesh PDU latency, `SDP810-125Pa` / `XGZP6897D` / `TGS2611-E00` / `INIR2-ME5` / `LiFePO4` electrical specs, and RPi 4 `<4.5 W` power budget are not evaluated in the `D3` papers/articles and must come from `D1`/`D2`/`D4` domain extractions.

---

## (c) Hard PHYSICAL / REGULATORY Boundaries (~20% Un-Tacklable Limit)
1. **DGMS India Legal Ban on Main-Fan VoD Throttling (`B3_Kumar_Maity_2022_India_VOD_Tandsi.pdf [pp. 2, 4]`):**
   - Indian UG coal mines are legally prohibited from using demand ventilation to throttle main fans below `24/7` full capacity. PranRakshak **must** operate Stage B as a **constant-statutory-baseline -> upward-boost (`u1 >= statutory_min`, `u2 > u1`)** or target **auxiliary/regulator circuits, hardrock mines, or civil tunnels** rather than pitching main-fan energy throttling in Indian coal mines.
2. **Statutory Anti-Layering Velocities & Node-Spacing Limits (`B3_Vallejo_Molina_2024 [p. 2]`, `B3_Tutak_Brodny_2018 [pp. 2–3, 7]`):**
   - Statutory minimums (`0.5 m/s` Colombia anti-layering; Polish `≤ 6.0 m` unliquidated tailgate & `≤ 10.0 m` sensor proximity from longwall outlet) place a hard physical/legal ceiling on spacing `L` in active gassy faces (`L = 15..50 m` can miss roof/dead-corner pockets inside `6–10 m` blind zones).
3. **Sub-Minute Ignition Kinetics vs. Intrinsic Safety (`B3_Vallejo_Molina_2024 [p. 4–5]`, `W7_Firedamp.md`):**
   - Once firedamp (`4%–16%`, peak `~10%`; `4.5% -> >5%` killed `12` miners within `7 minutes` of shift entry) contacts an uncertified ignition source (`> 1000 °C` spark), **no Stage B `25–60 s` airflow pulse or software alert can stop an explosion** — physical Ex/flameproof/intrinsically-safe hardware certification is mandatory (`W5_004`).
4. **Slow Bleeder & Goaf Fracture Timescales (`2–7+ hours`) vs. `25–60 s` Flush (`B5_Bowling_2011.txt [pp. 166–170]`, `W7_Coalbed_methane.md`):**
   - While open turbulent entries mixed tracer in `~30 min`, high-resistance bleeder fringes needed `4–7+ hours` and `61 m` gob penetration took `2–3 hours` (coal cleats have `0.1–1%` cleat porosity, `0.1–50 mD` permeability). Deep goaf/gob leaks are physically un-pinpointable by a `25–60 s` main-airway velocity step.
5. **Thermal Chimney & Over-Rich Dilution Explosion Floor (`B3_Li_2023 [pp. 11–16]`):**
   - Hot fuel-rich zones (`15.5–23%` CH4 at `400–900 K`) physically pass through the `5%–15%` explosive window (`8.8–9.8%`) whenever diluted with fresh air — irreducible combustion chemistry/buoyancy boundary requiring containment/inertization rather than blind flushing.
6. **Mandatory Industrial Fail-Safe Hardware Overrides (`W5_014`, `W5_018`):**
   - Mines enforce local lockout buttons, statutory minimum floor limits, and `bumpless` / `full-speed` PLC reversion whenever sensor links or servers fault (`W5_014`: Fosterville; `W5_018`: IDENTEC).

---

## Full Page-Cited Evidence Extraction

# Full Literature & Web Extraction (`D3_VoD_Methane_And_Lab_Rigs`)
**Corpus Verified:** `9 / 9` PDFs (`B3` + `B5`) + `24 / 24` Web Articles (`W5_001`–`W5_022` in `W5_bundle.md` + `W7_Coalbed_methane.md`, `W7_Firedamp.md` in `W7_bundle.md`).
> **Catalog Correction Note:** The workspace file named `B5_Bowling_2011.txt` (indexed as `Bowling 2011`) is actually **Edmund Chime Jong (Dec 2013), Virginia Tech PhD Dissertation** (*"Tracer Gas Methodology for Mine Ventilation"*, `192 pp.`, NIOSH Contract `200-2009-31933`). Page citations below follow the exact `=== [PAGE X/N] ===` markers observed inside each file.

---

## Part I: Peer-Reviewed & Thesis Papers (`9 / 9`)

### 1. `B3_Kumar_Maity_2022_India_VOD_Tandsi.pdf`
*(Kumar, Maity & Kirar, IEEE Access 2022, 10:93525–93533, DOI `10.1109/ACCESS.2022.3203710`)*
- **Regulatory Prohibition (India UG Coal):** `"Directorate General of Mines Safety, Govt. of India prohibits demand ventilation in Indian underground coal mines."` `[B3_Kumar_Maity_2022_India_VOD_Tandsi.pdf, p. 2]`. Main ventilation fans run `24/7` at constant full capacity `[p. 2, 4]`.
- **Tandsi UG Coal Mine Fan & Electrical Baseline:** Primary fan `APG-2500` (M/s Suburban Industrial Works, Kolkata), centrifugal backward-inclined, `3.3 kV`, `250 kW` rated motor (`02` installed, `01` operating -> `500 kW` total installed), `195 kW` avg power demand, `78%` load factor (`< 80%`), static efficiency `85% at 250 kW`, IGVs stuck/damaged by vibration `[pp. 2–4]`. Characteristic curve (`Fig. 1, p. 3`) spans `0–180 m³/s` flow vs `0–7000 Pa` static pressure.
- **Annual Mine Energy:** Table 1: Total mine `76,54,432 kWh/yr` (`7,654,432 kWh/yr`), Mine Ventilation Fan `13,26,513 kWh/yr` (`17.33%` share); text `[p. 4]` also cites `22%` of mine annual energy; Table 2 baseline annual energy `E_Fan = 17,08,200 kWh/yr`. Shift blast-clearance downtime = `2 hours` between each of 3 shifts `[p. 4]`.
- **No VFD Frequency / Linear Velocity Reported:** Authors model VoD strictly via `%` volumetric airflow cuts (`10–28%`, `3–12%`) and fan affinity laws using South African volumetric guideline `3–6 m³/s per kt/month` (`0.12 m³/s per t/day`; `5.25 m³/s per kt/month` for `200 kt/mo`, `[p. 6]`), **not** VFD Hz or gallery `m/s` speeds.
- **Governing Equations (`Eqs. 1–8, pp. 3–5`):**
  - Static efficiency: $\eta_s = P_a / P_{sh} = Q(H_1 - H_2)/P_{sh}$
  - Affinity laws: $P_1/P_2 = (N_1/N_2)^3$, $H_1/H_2 = (N_1/N_2)^2$, $Q_1/Q_2 = N_1/N_2$
  - VSD efficiency `97%–98%` (`2%–3%` motor current load losses); motor lifespan `25 yr`; PBP feasibility `< 8 yr` (`< 1/3` life) or `< 24 months` international standard
  - Energy savings Eq. 7: $ES_{Fan} = T_o \cdot SP_F \cdot W_F$
  - Coal-fired grid emission factors Eq. 8 (`> 65%` India electricity from coal): `0.990 kg/kWh` ($CO_2$), `0.00825 kg/kWh` ($SO_2$), `0.00411 kg/kWh` ($NO_x$).
- **MV VSD Economics (`Table 3, p. 5`, `250 kW`, `3.3 kV`, USD):** Avg VSD hardware `USD 36,882` (`USD 148/kW`, range `USD 32,930–39,516`), installation `15%` (`USD 5,532`), commissioning `5%` (`USD 1,844`) -> `USD 177/kW`; + 5-yr warranty `USD 7,376`, 5-yr maintenance `USD 11,065`, spares `USD 9,221` -> total 5-yr TCO `C_TE = USD 71,920` (`USD 288/kW`).
- **Leakage & Scenario Tables (`Tables 4–6, pp. 6–7`):**
  - Leakage rates cited: South African return airways `28%`, deep gold duct + doors `74%`, Canada best practice `20%` `[p. 6]`.
  - **Static VoD / Leak Repair (`Table 5`, `10% / 15% / 20% / 28%` airflow cut):** $E_{VSD} = 1,245,278 / 1,049,048 / 874,598 / 637,582\text{ kWh/yr}$; $ES_{Fan} = 462,922\,(27.10\%) / 659,152\,(38.59\%) / 833,602\,(48.80\%) / 1,070,618\,(62.68\%)\text{ kWh/yr}$; $C_{TS} = \text{USD } 51,709 / 73,627 / 93,114 / 119,588$; PBP = `17 / 12 / 9 / 7 months`; at `28%` cut avoids `1,059,991 kg/yr` (~`1,060 tonnes/yr`) $CO_2$, `8,833 kg/yr` $SO_2$, `4,400 kg/yr` $NO_x$.
  - **Dynamic VoD (`Table 6`, `3% / 6% / 9% / 12%` airflow cut):** $ES_{Fan} = 149,172\,(8.73\%) / 289,396\,(16.94\%) / 420,950\,(24.64\%) / 544,110\,(31.85\%)\text{ kWh/yr}$; $C_{TS} = \text{USD } 16,663 / 32,326 / 47,020 / 60,777$; PBP = `52 / 27 / 18 / 14 months` (`< 12%` exceeds `24-mo` feasibility); `12%` avoids `538,668 kg/yr` (`539 t`) $CO_2$, `4,489 kg/yr` $SO_2$, `2,214 kg/yr` $NO_x$.
  - **Combined Conservative Deployment (`pp. 1, 7–8`):** `10%` static + `12%` dynamic = `22%` airflow cut, `~37%` avg annual GHG reduction.

---

### 2. `B3_Casota_2026.txt`
*(Cașotă & Petrilean, Revista Minelor – Mining Revue 2026, 32(3):57–70, DOI `10.2478/minrv-2026-0056`)*
- **Simulation Design (`pp. 1, 6–9, Tables 1–3`):** `90` simulated steady-state UG ventilation scenarios (`101.325 kPa`, fan efficiency $\eta \in [62, 80]\%$ centered at `72%`):
  - Airflow $Q$: `8.13–25.56 m³/s` (mean `16.91 m³/s`)
  - Relative Humidity $RH$: `45.97–89.66%` (mean `67.13%`)
  - Intake Temp $T_{in}$: `24.14–33.72 °C` (mean `28.79 °C`)
  - Fan Pressure Drop $\Delta P$: `689.13–1531.61 Pa` (mean `1109.41 Pa`)
  - Fan Shaft Power $P_{fan} = Q\Delta p/\eta$: `6.08–52.23 kW` (mean `25.91 kW`)
  - Specific Ventilation Energy $SVE = P_{fan}/Q$: `0.71–2.15 kW/(m³/s)` (mean `1.54 kW/(m³/s)`)
- **Psychrometric Formulations & Latent Dominance (`pp. 6–8`):**
  - Humidity ratio $w = 0.62198\,p_v/(P - p_v)$ spanning `0.0091–0.0293 kg/kg`.
  - Moist air enthalpy $h = 1.006T + w(2501 + 1.86T)$ spanning `48.5–108.9 kJ/kg` (mean `72.4 kJ/kg`) — moisture latent heat load dominates over the `10 °C` sensible span.
  - Deep hot-humid benchmark `[ref 15]` (`~1,015 m` depth) measured `79–89% RH`.
- **Statistical Correlations & OLS Models (`Table 3, pp. 8–9`):**
  - Pearson correlations: `r(Q, P_fan) = 0.742`, `r(Q, ThEff) = 0.386`, `r(Q, HeatProxy) = -0.235`, `r(RH, ThEff) = -0.794`, `r(RH, HeatProxy) = 0.441`.
  - OLS `P_fan` (`R² = 0.936`): $B_Q = 1.605$, $B_{\Delta P} = 0.02302$.
  - OLS `ThEff` (`R² = 0.887`): $B_Q = +0.584\%/(\text{m}^3/\text{s})$, $B_{RH} = -0.392\%/\%\text{RH}$, $B_{Tin} = -0.446$.
  - OLS `HeatProxy` (`R² = 0.950`): $B_Q = -0.178$, $B_{RH} = +0.094$, $B_{Tin} = +0.754$.
- **Operational VoD Limits:** Explicitly warns VoD cannot cut airflow below statutory velocity/contaminant ceilings (`[ref 18]`) and real networks respond dynamically with thermal & flow inertia (`[ref 21]`).

---

### 3. `B3_Vallejo_Molina_2024.txt`
*(Vallejo-Molina et al., Mining, Metallurgy & Exploration 2024, 41:2129–2142, DOI `10.1007/s42461-024-01008-z`)*
- **Incident Forensics & Regional Epidemiology (`pp. 1–6`):** Aug 24, 2021 Tópaga, Boyacá (La Carbonera 2) CH4 + coal-dust explosion: **`12` fatalities**, `2` survivors (prior mine blasts Feb 2010, Jul 2020; Colombia 2005–2018 stats: `1,235` mining emergencies, `956` in coal, `93%` UG incidents, `87%` UG fatalities).
- **Mine Geometry & CFD/Ventsim Setup (`pp. 3–6`):** `3` portals (`BM1`, `BM4A`, `BM4B`), auxiliary fans `4.8 kW` & `2.2 kW`, gallery cross-section `A = 2.2–4.4 m²` (`3.5 ± 0.8 m²` CFD, `3.60–4.4 m²` Ventsim), friction factor `0.012 kg/m³`, BM1 measured `0.72 m/s` (`17 °C`, `71.9 kPa`), CFD inlet `0.78 m/s` (`15 °C`, `78 kPa`, `9.8×10^5` mesh elements, k-ε + multispecies + gravity), fault CH4 emission `0.31 m³/min` (WF 1) & `0.08 m³/min` (WF 4).
- **Gas Logs & Ignition (`pp. 2–6`):** Personal detector logged `4.5%` CH4 at `08:33` (`7 min` before shift entered at `08:40`), then saturated `> 5%` CH4 & `> 2000 ppm` CO, `5%` O2, `~150 ppm` H2S; 2nd unit logged `> 1%` CH4 across `28` prior events (max `5%` in Mar 2021). Ignited by unprotected electric hammer in WF 4 (`> 1000 °C` pyrolyzed chars; coal dust volatile matter dropped from `39.8%` fresh to `14.7–22.8%` post-blast).
- **Statutory Velocity & Explosive Band (`pp. 2, 3, 10`):** Explosive CH4 = `5%–15% v/v`; Colombian statutory minimum velocity against methane roof layering = **`0.5 m/s`** (`45%` of mine & `85%` of WFs fell below `0.5 m/s`; post-incident `< 0.3 m/s`).
- **ANN Alert Model Audit (`pp. 7–12, Tables 4–5`):** `199` simulated miner trajectories (`1 m` waist height, walking speed `1.25 ± 0.30 m/s`), `1,077,396` samples smoothed by `7-point` moving average, `75%/25%` train/test split. Table 4 `P(gas)`: `0` (`< 0.1%` or `> 30%`), `0.2` (`0.1–1.5%` or `20–30%`), `0.5` (`1.5–5%` or `15–20%`), `1.0` (`5–15%`); `P(ignition) ~ U[0.25, 0.50]`. Architecture: `2:8:8:1` MLP (`ReLU` hidden, `Sigmoid` output, Adam `lr = 0.001`). Test Table 5: `TP = 1,117`, `FN = 6,859`, `FP = 697`, `TN = 260,676`; overall accuracy `971.9 ‰` (`97.19%`), negative precision `0.97`, **positive precision `0.63`, positive recall `14.0%` (`25.4 ‰` false negative rate)** (`0.0082%` exposed to `5–15%`, `0.0026%` `> 15%`). **Key lesson:** high overall accuracy masks an `86%` missed-alarm failure rate on dangerous excursions.

---

### 4. `B3_Li_2023_Different_Prevention_Effects_o.pdf`
*(Li et al., Energies 2023, 16(7):3168, pp. 1–18)*
- **Physical Experimental Apparatus & 3D COMSOL CFD (`pp. 3–6, Tables 1, 3–4`):** Scaled experimental goaf box `2.0 × 1.2 × 0.8 m`, roadways `0.2 × 0.04 × 0.03 m`, working face `1.2 × 0.5 × 0.3 m`; `404 K` heat source, `150 mL/min` He tracer, `0.2 m/s` inlet air, sensors at `z = 1, 8, 20 cm`. COMSOL simulations modeled `40%` CH4 source at goaf temperatures `400 K / 700 K / 900 K`, applying an inlet velocity step **`0.2 m/s -> 1.2 m/s`** at `t = 120 min` and evaluating concentration fields at `t = 160 min`.
- **Thermal Chimney & Inlet vs. Return Hazard Reversal (`pp. 7, 11, 15, 16, Tables 5–6`):**
  - At `400 K`, air density drops `28%`, creating thermal chimney negative pressure that draws floor CH4 upward/outward.
  - **Air-Inlet Side (`0.2 -> 1.2 m/s`):** Peak CH4 drops `~49%`: `400 K: 7.5% -> 3.8%`; `700 K: 11.8% -> 5.9%`; `900 K: 12.7% -> 6.4%`; $\Delta P$ shifts `-0.065 -> +0.015 Pa` at `400 K` (helpful dilution).
  - **Air-Return Side (`0.2 -> 1.2 m/s`):** Peak CH4 drops `~57%` from **above-UEL (`15.5%–23%`) DOWN INTO the `5%–15%` explosive band**: `400 K: 15.5% -> 8.8%`; `700 K: 23% -> 9.8%`; `900 K: 23% -> 9.7%`; $\Delta P$ `-0.18 -> -0.21 Pa`. Proves blind upward airflow boosts near hot/over-rich return zones actively convert non-explosive fuel-rich gas into stoichiometric-explosive mixtures!

---

### 5. `B3_Tutak_Brodny_2018.txt`
*(Tutak & Brodny, Energies 2018, 11(11):3076, DOI `10.3390/en11113076`, pp. 1–28)*
- **Firedamp & Bakke–Leach Layering (`pp. 2–3, Eq. 1`):** Firedamp composition `80–96%` CH4 (+ N2, CO2, C2H4, C2H6, CO, H2S); CH4 density $\rho_{CH4} = 0.656\text{ kg/m}^3$; explosive range `5%–15%` when `O2 ≥ 12%`. Bakke & Leach Layering Number $L = v / [g(\Delta\rho/\rho)(Q/W)]^{1/3}$; methane layer length defined as distance to reach `5%` mean CH4.
- **Polish Statutory Rules (`pp. 2–3, 7`):** Max unliquidated tailgate section behind caving line `≤ 6.0 m` (modeled `4.0 m`); mandatory auxiliary ventilation equipment (AVE) when CH4 release `≤ 15 m³/min` (cross-section `6–8 m²`) or `25 m³/min` (cross-section `> 8 m²`); mandatory CH4 sensor placement **`≤ 10.0 m`** from longwall outlet (`P2` placed at `h = 2.7 m`, `3.5 m` from outlet).
- **GZW W-1 Longwall Case Study (`pp. 7, 12, Table 2`):** Category IV CH4 hazard (`> 8 m³/Mg`): `2.54 m` seam (`3.5 m` modeled height, `116 m` modeled / `216 m` text face length, `1,050 m` panel), tailgate `4.0 × 3.5 m` (`12.283 m²`), maingate airflow `1,000 m³/min` `[p. 7]` / `1,100 m³/min` `[Table 2]`, auxiliary forcing duct `141.0 m³/min` (**`Ø 1.0 m`**, outlet `5.5 m` from liquidation line; brattice curtain `1.0 m` from liquidation line), total CH4 emission `12.36 m³/min`. Swept aux flows tested: `141 -> 165 -> 188 -> 212 m³/min`.
- **In-Situ Validation & Dead-Corner Elimination (`pp. 19–22, Tables 4–5`):** CFD error vs mine sensors `< 12.2%` (`P1` `0.97%` vs `1.1%` = `11.82%` err; `P2` `0.87%` vs `0.99%` = `12.12%` err). Without AVE, roof & dead-corner CH4 spikes to `3.05%` (`P1`) and `1.75%` (`P2`); adding brattice + `Ø 1.0 m` aux duct drops peaks to `0.97%` (`P1`) / `0.87%` (`P2`) and eliminates roof stratification (shifting leftover trace toward goaf sidewall).

---

### 6. `B5_Novella_Rodriguez_2022.pdf`
*(Novella-Rodríguez, Witrant & Commault, Mathematics 2022, 10:1253, DOI `10.3390/math10081253`, pp. 1–18)*
- **Bond-Graph Nonlinear Transient MVN Equations (`pp. 4–7, Eqs. 1–13`):**
  - Branch momentum ODE: $L_f \frac{dQ(t)}{dt} = H(t) - R Q(t)|Q(t)|$ with fluid inertance $L_f = \rho l / S$ (`kg/m⁴`, reciprocal $K = 1/L_f$; note Table 3 prints `K [kg/m^4]` despite text $K_i = 1/L_{fi}$).
  - Atkinson resistance: $R = \rho f \Pi l / (8 S^3)$ (`Ns²/m⁸`).
  - Junction capacitance ODE: $C \frac{dP}{dt} = \sum Q_{in} - \sum Q_{out} - \sqrt{P/R_{shock}}$ where `R_shock = X ρ / (2S²)`.
  - Fan characteristic: $H_f = d - R_f Q_f$.
- **Structural Graph Theorems (`pp. 11–13, Theorem 3 & Ex. 2`):** Any connected ventilation network is structurally controllable via **1 fan** and structurally observable via **1 airflow/pressure sensor**, **EXCEPT** when parallel branches possess exact physical symmetry (`B4 == B5`: even `7` sensors fail observability unless sensors sit directly on `B4`/`B5`).
- **GIPSA-Lab Benchtop Scale Rig (`1:500` cross-section, `pp. 13–15, Table 3, Figs. 6–7`):**
  - Ducts: **`80 mm` ID PVC pipes and joints**.
  - Fan & Drive: **`12 VDC` centrifugal fan (`35 m³/h` = `0.00972 m³/s`)**, H-bridge driver, PWM step sequence **`{75%, 85%, 95%}` switching every `10 s`**, Arduino Mega 2560 DAQ.
  - Branches: `B1` `1.5 m` (`R = 0.57`, `K = 1.05`, orifice plate `Q1`), `B2` `1.0 m` (`R = 0.12`, `K = 1.58`, MAF `Q2`), `B3` `3.0 m` (`R = 0.03`, `K = 0.53`, hot-wire `Q3`).
  - Observer Result: Extended Kalman Filter (EKF) reconstructs unmeasured `Q2`, `Q3`, and node `P` from `Q1` alone; `Fig. 7` shows PWM steps settle cleanly in **`~1–3 s` (`< 10 s`)**.

---

### 7. `B5_Vent_Model_Cal_2018.pdf`
*(Xu, Huang, Nie, Chalmers & Yang, Energies 2018, 11:31, DOI `10.3390/en11010031`, pp. 1–9)*
- **Target Mine & Survey Protocol (`pp. 3–7, Eqs. 1–7, Table 1`):** Shanxi `10 Mt/yr` underground coal mine (`154 junctions`, `185 branches`, `32` independent circuits). Anemometer traverse protocol: **`> 60 s` per traverse**, repeated until **`3` readings agree within `5%`**.
- **Non-Linear RMSD Calibration:** Enforcing tight `±10%` airway resistance bounds proved infeasible; loosening resistance adjustment bounds to **`85%–115%` (`±15%`)** converged in `498` iterations and cut global simulated airflow error from **`17.26%` to `1.42%`**.
- **Low-Flow & Short-Circuit Outlier Errors (`Table 1, pp. 6–7`):** Branches `< 4 m³/s` and leakage shortcuts exhibit severe relative errors ranging from **`-92.06%` to `+196.00%`** (e.g., `Rd 52` measured `1.0 m³/s` vs simulated `0.9 m³/s` = `11.11%`).

---

### 8. `B5_Radoi_2025_Lupeni_Vent_Network.txt`
*(Rădoi et al., MATEC Web Conf. 418:00060, 2025, pp. 1–8)*
- **Mine & Main Fan Station (`pp. 2–7`):** Lupeni coal mine (Romania, `5` active horizons `300–650`); Central Shaft main station `2× VOKD 1.8` axial fans (nominal `6,000 m³/min`, current operating point `2,649 m³/min` at blade pitch `α = 30°`, `44.2 m³/s` station vs `43.2 m³/s` intake).
- **Network Evolution & Short-Circuits:** Over ~5 years Ventsim network changed from `343 nodes / 449 branches` to `408 nodes / 408 branches` (`-47 nodes / -54 branches` closed, `+8 nodes / +11 branches` added in `Pan 7C bis`), with `4.1 m³/s` surface short-circuits measured at elevations `480` & `650`. Confirms need for live Digital Clone topology updates and door/junction short-circuit checks.

---

### 9. `B5_Bowling_2011.txt` *(Actual Author/Work: Edmund Chime Jong, Dec 2013 PhD Dissertation)*
*(Jong 2013, Virginia Tech PhD Dissertation, `192 pp.`, NIOSH `200-2009-31933`)*
- **Tracer Equations (`pp. 6–13, Eqs. 2.1–2.11`):** Constant injection $Q_A = Q_T / C_T$; concentration decay $I = (1/t)\ln(C_{T0}/C_{T1}) = Q_A/V$; **pulse integral mass balance** $Q = M / (\rho_g \int C\,dt)$ (`Eq. 2.11`).
- **Bench Design & Turbulent Flow Rig (`pp. 44–45, 87–108, Table 5.1`):**
  - Initial sizing calculation: `5.08 cm (2 in)` pipe, `5 m/s`, $Q = 0.01\text{ m}^3/\text{s}$.
  - Built test rig: **`Ø 14.60 cm × H 30.27 cm` plastic chamber** + two parallel pumps (`> 100 LPM`) + **`1.58 cm ID × 15.54 cm` outlet pipe** + T septum injection port.
  - `Table 5.1` tested `30–70 LPM`: `Re = 2,759` and `Re = 3,678` (Transitional); `Re = 4,598`, `5,517`, and `6,437` (Turbulent).
- **Critical Mixing Law (`pp. 106–108, 177–178`):** Dense tracer gases (`PMCH 350 g/mol`, `SF6 146 g/mol`) achieve homogeneous duct mixing **ONLY in fully turbulent flow (`Re > 4,500`)**: transitional flow at `40 LPM (Re = 3,678)` produced **`%RSD = 24.35%`** vs **`2.04%` at `70 LPM (Re = 6,437)`**, and caused **`16.8%–34.9%`** calibration error (`~0.50 PPB`).
- **Passive Perfluorocarbon Release (`pp. 134–135, Eq. 6.1/7.1`):** PPRV release rate $R(A, T)$ yields $R^2 = 0.94$, independent of barometric pressure & fill depletion `80–95%`.
- **Full-Scale Midwestern Longwall Field Test (`pp. 146–174`):** Tailgate `1,780–1,900 m³/min`, `802 m` panel advance over `50 days`: `SF6` (`200 SCCM = 1.21 g/min`) mixed in `~30 min` in open turbulent entries, took `4–7+ h` in high-resistance fringe/bleeders, `2–3 h` to travel `61 m` into gob; open stopping door caused **`16%–33%`** SF6 mass-conservation mismatch; `100` PMCH PPRVs measured `3.90 PPTV` vs `3.60 PPTV` expected (`8%` err -> `1,755` vs `1,900 m³/min`).

---

## Part II: Web Corpus (`24 / 24` Articles)

### A. `W5_bundle.md` (`W5_001`–`W5_022`, `22` articles)
- **`W5_001–002, W5_015, W5_021` (`ventsim.com`, `chartindustries.com`, Howden/Chart):** Ventsim DESIGN (`> 2,500` orgs; dynamic blast/gas/heat simulation) & Ventsim CONTROL (`5` automation levels; **`10%–70%` fan energy savings**, ROI payback from **`6 months`**, blast-clearing downtime reduced up to **`3 hours/blast`**, Transurban motorway tunnel `> 10%` power reduction; `W5_021` Howden TMVS cites up to `70%` production gain).
- **`W5_003` (`miningweekly.com`, VUMA 2026):** Digital twin requires 3 pillars: current surveyed mine, calibrated model, trusted sensors/comms; immediately detects open doors or fan trips.
- **`W5_004` (`worldoil.com`, Nov 2024):** Industrial gas IoT demands edge processing, Ex/ruggedized enclosures, and multi-network failover.
- **`W5_005` (`newswise.com`, KICT/PiQuant Nov 2024):** CFD-optimized sensor cover reduces size `> 50%` and gas-intake response lag $\tau_s$; modular O2/CH4/CO/H2S/TVOC over BLE/Wi-Fi/LTE.
- **`W5_006–009` (`new.abb.com`, `search.abb.com`):** ABB Ability™ Ventilation Optimizer (`3` VoD levels on System 800xA DCS using empirical step-response + MPC) delivers up to `50%` energy savings/yr; Sweden `500 m` deep mine (2015, 1 yr trial) saved **`54%` ventilation power & `21%` air heating** (`W5_008`); Chuquicamata Chile targets up to **`US\$3m/yr`** (`W5_009`, ventilation `~50%` mine energy / `15%` OPEX); Vale Creighton **`17.5 MW`** natural heat-exchange system (`C\$1.5M` MIRARCO 2020).
- **`W5_010–013, W5_022` (`maestrodigitalmine.com`, `lenmark.com`):**
  - **Zephyr AQS™:** 3 hot-swappable EZ Cal digital sensors, Modbus TCP/IP & EtherNet/IP (PLC-less, covers `~75%` of VoD applications); `100–240 VAC`, `0.23 A`, **`10 W`**, `NEMA 4X / IP66`, `-20 °C to +85 °C`, `USD 1,575` listed used.
  - **Vigilante AQS™ V2:** up to `8` sensors, PoE / AC / 24 VDC, eliminates `50–80%` CAPEX vs PLC stations, Ventsim/VUMA integration; Coeur Mexicana **`+1 hr/day`** production; MATSA **`20%`** energy savings; Vale Totten & Creighton hundreds of units. Plus ModuDrive™ electric actuators, MaestroFlex™ regulators, and Plexus PowerNet™ PoE+ over coax.
- **`W5_014` (`ausimm.com`, Fosterville Gold Mine IMVC 2024):** `1.35 km` depth, `17` aux fans (`USD 3.5M/yr` at `USD 0.17/kWh` 2017 -> `~USD 1.6M/yr` at `USD 0.08/kWh` before `20%` 2024 hike); **Level 4 VoD** built in `4 months` on `2` virtual servers using Ventsim CONTROL + `6` Maestro Vigilante AQS (`velocity, WB/DB temp, CO, NO2`) + `5` Clemcorp auto-regulators + **dual-wound 2-speed motors (`4-pole 1500 rpm` / `6-pole 1000 rpm`, chosen over VSDs for CAPEX/reliability)** + `bumpless`/`full-speed` PLC fail-safes + local maintenance lockout button; Level 3 switches aux fans off `1 h` twice/day at shift-change firing.
- **`W5_016–017` (`epiroc.com`, `miningmagazine.com` 2019 Mobilaris):** Underground RTLS accuracy: Wi-Fi RSSI `50–75 m`; LTE/4G `couple hundred m` (+ BLE beacons `~50 m`); Mobilaris Hybrid Positioning `5–10 m` `95%` of time infra-free, `600 m` traffic warning, `10–20%` productivity gain (`70 km` drives, `30–40 min` transit), Boliden Kristineberg pilot.
- **`W5_018` (`identecsolutions.com`):** Safety-critical VoD requires conservative fail-safe defaults, sensor health validation, statutory minimum airflows, manual overrides; notes RFID/Wi-Fi/BLE/UWB trade-offs (bundle truncates at line `4921`).
- **`W5_019` (`reactore.com`):** Reactore MineOne™/Devum™ 3D Digital Twin (MQTT, OPC UA, Modbus, REST; GLTF/FBX/OBJ).
- **`W5_020` (`checklistguro.com`):** 12-step automated closed-loop mine ventilation workflow (poll -> avg flow -> gas ratios -> vent eff -> sector status -> auto dispatch -> checklist verify -> safety officer -> emergency SMS -> incident log -> daily summary -> alert clear).

### B. `W7_bundle.md` Assigned Methane Articles (`2` articles)
- **`W7_Coalbed_methane.md` (`lines 673–872`):** "Sweet gas" (lacks H2S); dual porosity (`10–20%` total, **`0.1–1%` cleat**); permeability `0.1–50 mD`; US adsorption `100–800 SCF/ton`; vitrinite reflectance `0.8–1.5%`; dry peak well flow `~8,500 m³/day` (`0.100 m³/s`); Langmuir isotherm storage; India CBM: **GEECL** (Raniganj/Asansol, July 14, 2007 commercial CNG `₹30/kg`), **Essar Oil & Gas** (`5` blocks `~10 TCF`: Raniganj East, Rajmahal, Talcher, Ib Valley, Sohagpur); `TERI` microbial CBM.
- **`W7_Firedamp.md` (`lines 966–1066`):** Firedamp flammable range **`4%–16%`** (peak explosive violence `~10%`), whitedamp = CO, stinkdamp = H2S, blackdamp = CO2/O2-deficient, afterdamp = post-blast CO; historical disasters (Felling 1812 `92` dead, Wallsend 1835 `102` dead), Davy & Geordie flameproof safety lamps (flame-arrestor mesh principle).
