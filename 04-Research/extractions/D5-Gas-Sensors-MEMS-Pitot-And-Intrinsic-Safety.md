---
type: research
project: "PranRakshak"
section: "04-Research"
sectionId: "SEC-05"
status: active
date: "2026-12-09"
topic: "T90-to-tau_s deconvolution law, Sensirion SDP810 low-speed Venturi Pitot audit, tube-bundle lag, CMR 2017 & IS/IEC 60079-11 rules from B6 + W6 + W7."
papers_read: 3
articles_read: 14
updatedAt: "2026-12-09T16:10:00+05:30"
tags:
  - research
  - deep-extraction
  - d5
  - project/pranrakshak
  - sec-05
---

> [!info] Navigation · **PranRakshak Deep Research Extractions**
> [[INDEX|🏠 Home]] · [[04-Research/_MOC|← 04 Research Hub]] · [[04-Research/Deep-Research-Empirical-Synthesis-And-Audit|Synthesis & Audit →]] · [[04-Research/papers/CATALOG|📄 PDF Catalog]] · [[04-Research/web-corpus/CATALOG|🌐 Web Catalog]]

# Deep Extraction D5 — Gas Sensor Lag, MEMS Pitot Low-Speed Physics & Intrinsic Safety

> **Coverage:** `3` Full-Text PDFs · `14` Web Articles (`D5_Sensors_Pitot_And_Safety`)

---

## Empirical Constants & Quantitative Findings

| Parameter / Metric | Observed Value / Formula | Source Citation | Audit Relevance to PranRakshak |
|---|---|---|---|
| `INIR-ME 5%` NDIR CH4 ranges & resolution | `0–1%` (LOW), `1–4%` (MID), `4–5%` (HIGH) v.v.; **`10 ppm`** res; `12-bit DAC` + UART | `[B6_Stoicuta_2023.pdf, p. 18]` | Viable O2-independent Group I CH4 sensor |
| `INIR-ME 5%` warm-up & response time | **`45 s`** heating; **`T90 = 30 s`** max (without dust filter) | `[B6_Stoicuta_2023.pdf, p. 18]` | True $\tau_s = 30/\ln(10) = \mathbf{13.03\text{ s}}$ (even higher w/ dust filter) |
| MOX (`TGS26xx`) operating temp & air resistance | **`200–500 °C`** heated SnO2; **`10–500 kΩ`** baseline in air | `[W7_Gas_detector.md / en.wikipedia.org]` | Thermal ignition hazard in CH4; nonlinear `Rs` needs linearization |
| 16-MOX array (`TGS2600/02/11/20`) power & sampling | **`~1.0 A @ 12 V` (`~12 W` total, `~750 mW/ch`)** w/ `500 mW` fan; **`10 Hz` / `10-bit ADC`** (`RL=10 kΩ`, `3.3 V`) | `[B6_Palacin_2019.pdf, pp. 4–5]` | Confirms `10 Hz` sampling; refutes `<5 mW` battery feasibility for continuous MOX |
| MOX duty-cycle power savings (lit.) | **`10×` to `20×`** energy reduction (pulsed reading) | `[B6_Palacin_2019.pdf, p. 5]` | Still far exceeds `<5 mW`; breaks isothermal baseline if off |
| MOX LOD & cross-sensitivity | **`~1 ppm`** LOD w/ humidity interference (`OH-` on oxide); peak shifted `~5 m` downstream | `[B6_Palacin_2019.pdf, pp. 2, 9; W7_Gas_detector.md]` | Humidity compensation + in-situ calibration required |
| Electrochemical sensor lifespan | **`1–2 years`** before replacement (corrosive/contaminant poisoning) | `[W7_Gas_detector.md / en.wikipedia.org]` | Consumable maintenance burden on fixed underground nodes |
| Untested gas detector failure rate | **`1 in 2,500`** fails to respond to dangerous concentration | `[W7_Gas_detector.md / en.wikipedia.org]` | Daily bump test (portable) / quarterly-annual cal (fixed) mandatory |
| SignalFire `AirQ Scout` MEMS CH4 | `50–1,000,000 ppm`; `15+ yr` life; `-40..75 °C`; `100% RH`; `72 Ah` (`3 yr`); `800 m` (`900 MHz`) | `[W6_004_SignalFire...md / www.worldoil.com]` | Commercial low-power MEMS CH4 benchmark (`C1D1 IS` pending) |
| `T90` vs first-order $\tau_s$ identity | $\tau_s = T_{90}/\ln(10) \approx T_{90}/2.3026$ ($\approx 0.4343\,T_{90}$) | Derived from 1st-order ODE + `INIR` `T90=30 s` | Plugging $T_{90}$ directly adds $+1.303\,\tau_s\dot{\bar{C}}$ (`+130%` step overshoot, `-17 s` error for INIR) |
| `Sensirion SDP810-125Pa / 500Pa` specs | Range `±125 / ±500 Pa`; span **`3% m.v.`**; speed **`0.5 ms` (`2 kHz`)**; I2C; `3.8 mA` avg (`5.5 mA` max @ `2.7–5.5 V`) | `[W6_008, W6_009 / sensirion.com]` | CMOSens thermal flow-through beats piezo-resistive (`XGZP6897D`) on drift/hysteresis |
| `SDP810` detection floor & zero accuracy | Lowest detectable: **`< 0.01 Pa` (`125 Pa`)**, `< 0.02 Pa` (`500 Pa`); Zero-point accuracy: **`0.1 Pa`** (`SDP810-500Pa`) | `[W6_008, W6_009 / sensirion.com]` | `0.1 Pa` zero spec exceeds bare Pitot $\Delta P$ at `0.3–0.4 m/s`! |
| Bare Pitot $\Delta P$ (`ρ=1.16 kg/m³`) @ `0.3..1.5 m/s` | `0.0522` (`0.3`), `0.0928` (`0.4`), `0.2088` (`0.6`), `0.5800` (`1.0`), `1.3050 Pa` (`1.5 m/s`) | Derived ($\Delta P = 0.5\rho u^2$) | Bare SNR vs `0.1 Pa`: `0.52` (`0.3`), `0.93` (`0.4`), `2.09` (`0.6`), `5.80` (`1.0`), `13.05` (`1.5`) |
| Bare Pitot velocity error (vs `0.1 Pa + 3%`) | `-100..+71.6%` (`0.3`), `-100..+45.2%` (`0.4`), **`-29.9..+22.8%`** (`0.6`), `-10.7..+9.7%` (`1.0`), `-5.5..+5.2%` (`1.5`) | Derived from `[W6_009]` specs | Bare Pitot unusable `<= 0.6 m/s` under `0.1 Pa` spec (`±11%` even at `0.01 Pa` floor @ `0.3 m/s`) |
| `3:1` Venturi (`K^2=9×`, `Ø150 -> Ø86.6 mm`) | $\Delta P_{9\times} = 0.470$ (`0.3`), `0.835` (`0.4`), `1.879` (`0.6`), `5.220` (`1.0`), `11.745 Pa` (`1.5`); error vs `0.1 Pa`: **`-13..+11.5%` (`0.3`), `-4.3..+4.1%` (`0.6`)** | Derived (`K^2=9×` Pitot; `8×` Bernoulli wall-tap) | Solves `Ø150 mm` bench rig low-speed Pitot SNR crisis |
| Tube bundle + micro-GC lag & gob scales | Tube lag `∝` length; micro-GC analysis **`2–3 min`**; `1950 m` gob, `1000 m` lines, `3×6 m` airways, `30 m³/s` | `[W6_013 / amsj.com.au; W6_014 / pmc.ncbi.nlm.nih.gov]` | Main return is worst sampling point; tubes fail in fires/roof falls |
| Acoustic/optical alarms (Stoicuta cap lamp) | Buzzer **`75 dB(A) @ 10 cm`** (`4 kHz`); optical LED blink `0.625 s` | `[B6_Stoicuta_2023.pdf, pp. 14, 19]` | Baseline `85 dB` local strobe/buzzer feasible (`Ex` permitting) |
| `SR EN 60079-28 "op is"` optical limits (Group I) | CW **`<= 35 mW`** (or `<= 150 mW` `I/IIA T1-T3`, `<= 15 mW` all) or **`<= 5 mW/mm²`**; pulses **`<= 0.1 mJ/mm²`** w/ **`>= 5 s`** interval | `[B6_Stoicuta_2023.pdf, pp. 4–5]` | Constrains `85 dB` strobe optical output in dusty CH4 mines |
| `DGMS` Ex standards & Zone rules | `Ex-ia` (`IS/IEC 60079-11`, **2-fault**, Zone `0/1/2`); `Ex-d` (`IS/IEC 60079-1`, **`1.5× P_max`**, `Ra < 6.3 µm`, Zone `1/2`); `Ex-n` (`Zone 2` ONLY) | `[W6_005_DGMS...md / onlineminingexam.graphy.com]` | `Ex-n`/unprotected electronics strictly barred in Degree II/III mines |
| `BS EN IEC 60079-11:2024` Li-cell update | Mandatory spark ignition check for **single Li cells `< 4.5 V` w/ high short-circuit current** + connector disconnection IS | `[W6_007_BS_EN_IEC_60079_11...md / bsigroup.com]` | Directly impacts PranRakshak **`3.2 V LiFePO4`** node safety! |
| `IT2FLC` multi-sensor fire inference | `R² = 0.991`, `RMSE = 0.104` (Table 2) / `R² = 0.99, RMSE = 2.10` (10 test sets, p. 10) vs `T1FLC` `R² = 0.953` | `[B6_Basu_2019...pdf, pp. 9–10]` | Multi-feature (`dC/dt`, multi-gas) outperforms brittle single thresholds |

---

## Specification Audit Against PRAN RAKSHAK Baseline

### (a) Priors CONFIRMED by Evidence
1. **`10 Hz` Gas Sampling & Fast Slope/Change Trigger (`Stage A` & `B`):** `B6_Palacin_2019.pdf [pp. 4, 9]` directly validates `10 Hz` ADC sampling of gas sensors paired with fast cumulative-change thresholding, and `B6_Basu_2019 [p. 5]` confirms that raw single-threshold alarms miss nascent events near boundary — supporting PranRakshak's dual `C > Θ_abs OR dC/dt > Θ_slope` trigger.
2. **Sensirion `SDP810-125Pa` Advantage Over Piezo-Resistive `XGZP6897D`:** `W6_008` & `W6_009` confirm CMOSens thermal flow-through sensors achieve `< 0.01 Pa` (`125 Pa` model) / `< 0.02 Pa` (`500 Pa` model) detection resolution, `0.5 ms` (`2 kHz`) I2C speed, low current (`3.8 mA` avg), mass-flow compensation without external density correction, and decisively beat traditional piezo-resistive membrane sensors (`XGZP6897D`) on zero-point drift, hysteresis, position sensitivity, and temperature stability.
3. **Need for Thermal Flow Option at Ultra-Low Speeds (`< 0.4–0.6 m/s`) & O2-Independent CH4 Detection:** Physics confirms quadratic Pitot ΔP collapses below `0.6 m/s`, validating a thermal anemometer complement; `W7_Gas_detector` & `B6_Stoicuta_2023 [p. 18]` confirm NDIR (`INIR-ME5%`, `10 ppm` res) avoids pellistor poisoning (`H2S`/silicones) and O2-starvation blindness.
4. **Superiority of In-Situ Distributed Nodes Over Tube-Bundle Return Monitoring:** `W6_013` & `W6_014` confirm tube bundles suffer length-dependent transport lag (`+ 2–3 min` micro-GC run), return airways give the worst/most-diluted early signal across all 5 NIOSH CFD coal-source scenarios, and unarmored sample tubes are damaged in fires/explosions.
5. **Horizon 1 (Civil/Industrial Tunnels) vs Horizon 2 (Gassy Coal Mines):** `W6_005`, `W6_011`, `W6_012`, & `B6_Stoicuta_2023` confirm immediate viability in non-coal civil/industrial ventilation tunnels vs multi-stage `CIMFR/ERTL -> DGMS Form K` certification barriers for coal.

---

### (b) Parameters Needing REFINEMENT or CORRECTION
1. **CRITICAL BUG — `T90` vs $\tau_s$ Deconvolution (`C_hat = C_bar + tau_s * dC_bar/dt`):**
   - Must enforce **$\tau_s = T_{90} / \ln(10) \approx T_{90} / 2.3026$** (`13.03 s` for `INIR-ME5%` `T90 = 30 s` without dust filter `[B6_Stoicuta_2023, p. 18]`).
   - Mistakenly plugging `T90` as `tau_s` creates $+1.3026\,\tau_s \dot{\bar{C}}$ excess lead: **+130.3% step overshoot**, **$-17.0\text{ s}$ premature $t_{50}$ shift** (`-17 m` distance error at `1 m/s`; complete false-crossing on `3.6 m` bench duct!), and **`2.30×` noise amplification**.
   - Must also: (i) characterize `T90` *with* dust/flameproof filters installed `[B6_Stoicuta_2023, p. 20]`, (ii) linearize MOX `Rs` (`10–500 kΩ`) to ppm *before* differentiating `[W7_Gas_detector]`, and (iii) apply low-pass smoothing before `dC_bar/dt` on `10 Hz` quantized data.
   - **Benchtop Stage A (< 5 s) Flag:** `INIR-ME5%` (`tau_s = 13.0 s`, `45 s` warm-up) will miss `< 5 s` threshold crossing on slow leaks unless `dC/dt` triggers early; on benchtop mains `MQ-4` / fast MOX is required for `< 5 s` Stage A, with humidity/VOC compensation.
2. **CRITICAL CORRECTION — Bare Pitot Failure at `u <= 0.6 m/s` (`SDP810` Audit):**
   - Against `SDP810-500Pa` published `0.1 Pa` zero-point accuracy (`W6_009`), bare Pitot $\Delta P = 0.052\text{ Pa}$ (`0.3 m/s`, **SNR `0.52`**) and `0.093 Pa` (`0.4 m/s`, **SNR `0.93`**) lie **below the zero-point error floor** (`-100%` to `+72%` / `+45%` error), and `0.6 m/s` (`0.209 Pa`, SNR `2.09`) still suffers **`-29.9%` to `+22.8%`** velocity error! Even at `SDP810-125Pa`'s `< 0.01 Pa` detection limit (`W6_008`), `0.3 m/s` has `±11%` error.
   - **Actionable Fix 1 (Dec 20 `Ø150 mm` Bench Duct):** Replace bare Pitot with a **`3:1` Venturi throat (`Ø150 mm -> Ø86.6 mm`, `K^2 = 9×` Pitot ΔP boost / `8×` Bernoulli wall-tap)**, lifting `0.3–1.5 m/s` to `0.47–11.75 Pa` (`SNR 4.7–117.5` vs `0.1 Pa`, velocity error `±1.9%..7.8%` for `0.4–1.5 m/s`).
   - **Actionable Fix 2 (Full-Scale Tunnel):** Raise thermal-anemometer-to-Pitot crossover from **`0.4 m/s` to `>= 0.7–1.0 m/s`** (bare Pitot achieves `~±10%` error only at `1.0 m/s`), OR house `SDP810-125Pa` in Sensirion's **bypass-orifice shroud** `[W6_008]`. Drop `XGZP6897D` for low-speed Pitot work in favor of `SDP810-125Pa`, and keep Pitot tubing short due to `SDP810`'s thermal flow-through channel `[W6_008]`.
3. **Power Budget Correction (`TGS2611-E00` / `MQ-4` vs `< 5 mW` Node Spec):**
   - Electrochemical CO/H2S fits `< 5 mW`, **but heated MOX (`TGS2611` / `MQ-4`, `200–500 °C` `[W7_Gas_detector]`) does NOT**: Palacin's continuous array burned `~750 mW/channel` (`~12 W` / 16 channels) `[B6_Palacin_2019, pp. 4–5]`; even `10–20×` duty cycling violates `< 5 mW` and degrades isothermal stability. Field battery nodes must use low-power MEMS (`SignalFire AirQ Scout`: `3 yr` on `72 Ah`) or intermittent/wake-triggered `INIR-ME5%` (`Stoicuta 2023`), reserving `TGS2611`/`MQ-4` for mains-powered fixed hubs or benchtop demo.
4. **Optical Strobe & Buzzer Tuning (`Stage A`):**
   - Cap-lamp baseline uses `75 dB(A) @ 10 cm` (`4 kHz`) and `0.625 s` blink `[B6_Stoicuta_2023, p. 19]`. For coal mines (`Group I`), any optical strobe MUST meet `SR EN 60079-28 "op is"` (`<= 35 mW` / `<= 5 mW/mm²` CW or `<= 0.1 mJ/mm²` at `>= 5 s` pulse interval) `[B6_Stoicuta_2023, pp. 4–5]`.

---

### (c) Hard PHYSICAL / REGULATORY Boundaries (~20% Un-Tacklable Limit)
1. **Mandatory Statutory Certification & Non-Bypassable Ex Boundaries (Coal Mines):**
   - Under **India `CMR 2017` (`Mines Act 1952`) & DGMS rules** `[W6_005, W6_011, W6_012]`: any electrical node in Degree II/III coal mines or Zone 0/1 requires `Form B/C -> CIMFR/ERTL/CPRI ExTR testing -> Factory QAR -> DGMS Form K` (`IS/IEC 60079-11 Ex-ia` for Zone 0; `Ex-ia / Ex-ib / Ex-d` for Zone 1; `Ex-n` strictly barred). Uncertified `ESP32-C3` + `2.4 GHz` BLE is restricted/forbidden in firedamp headings without `Ex ia` certification `[B6_Stoicuta_2023, pp. 10, 35]`.
   - **`BS EN IEC 60079-11:2024` `3.2 V LiFePO4` Short-Circuit Trap `[W6_007]`:** Single Li cells `< 4.5 V` explicitly fail bare IS assumptions due to high short-circuit spark ignition risk; `200–500 °C` MOX beads (`TGS2611`/`MQ-4`) fail bare surface-temperature rules `[W7_Gas_detector, W7_Intrinsic_safety]`.
2. **Mandatory Evacuation Override (`CMR 2017 Reg 166`) `[W6_011]`:** Upon gas detection in coal seams, law mandates **immediate human evacuation** and forbids re-entry until cleared by flame safety lamp/detector — VoD airflow stepping (`Stage B`) cannot substitute for or delay evacuation in active coal headings.
3. **Physical Destruction & Maintenance Failure Floor `[W6_013, W7_Gas_detector]`:**
   - **Catastrophic post-blast/fire survivability (`W6_013`):** Fixed underground electronic sensors AND sample tubes can be destroyed by heat/explosions/roof falls; remote surface boreholes/tube-bundle micro-GCs remain indispensable for post-sealing rescue decisions.
   - **Sensor aging & latent unresponsiveness (`W7_Gas_detector`):** Electrochemical cells expire every **`1–2 years`**, catalytic beads poison on sulfur/silicones and fail at low O2, MOX drifts with humidity (`~1 ppm` LOD floor `[B6_Palacin_2019, p. 9]`), and **`1 in 2,500`** untested detectors fails outright — imposing an irreducible floor of periodic bump-tests/calibration (`daily` portable / `quarterly–annual` fixed).

---

## Full Page-Cited Evidence Extraction

# D5 Extraction & Engineering Audit: Gas Sensors, Pitot ΔP Physics, Tube Bundles & Ex/DGMS Safety

---

## 1. Gas Sensor Dynamics, Drift, Power & Deconvolution Audit

### 1.1 Observed Sensor Characteristics Across Corpus
1. **NDIR Infrared CH4 Transducer (`INIR-ME 5%` / `INIR-ME 100%`, Amphenol SGX Sensortech)** `[B6_Stoicuta_2023.pdf, pp. 18, 20]`:
   - **Architecture:** Integrated `ARM7TDMI` MCU; dual output: UART (`8 data bits, 1 stop, no parity`) and `12-bit DAC` analog; factory calibrated; `3.3 Vdc` system rail.
   - **Ranges & Resolution:** Triple auto-switching `LOW: 0%–1% v.v.`, `MID: 1%–4% v.v.`, `HIGH: 4%–5% v.v.` (or `4%–100% v.v.` on `INIR-ME 100%`); resolution **`10 ppm`**.
   - **Dynamics:** Warm-up/heating time **`45 s`** after start; max response time **`T90 = 30 s` (without dust filter)** `[B6_Stoicuta_2023.pdf, p. 18]`. Adding a charcoal dust filter at the enclosure inlet `[B6_Stoicuta_2023.pdf, p. 20]` introduces additional diffusion lag above `30 s`.
   - **Power / Sampling Context:** Stoicuta interrogates `INIR-ME5%` every `4 min` (transmits every `5 min 30 s` via VLC / u-Blox `ODIN-W262` BLE fallback) to preserve battery (`17.6 Ah` 8-cell Li-ion in GEN4 cap lamp, `< 970 mA` max assembly draw on comparable `IYONI II` CH4+CO+3W halogen cap lamp) `[B6_Stoicuta_2023.pdf, pp. 14–19]`. Standalone continuous mW draw of `INIR-ME5%` is not printed in this extract.
   - **IR Wavelength Note:** CO absorbs at **`4.2–4.5 μm`**; IR point detectors function independently of ambient oxygen and avoid catalytic poisoning `[W7_Gas_detector.md / en.wikipedia.org]`.

2. **Metal-Oxide Semiconductor (MOX) Sensors (`Figaro TGS2600/2602/2611/2620`)** `[B6_Palacin_2019.pdf, pp. 2, 4–13; W7_Gas_detector.md / en.wikipedia.org]`:
   - **Physics & Drift:** SnO2 layer heated to **`200 °C – 500 °C`** (`10–500 kΩ` baseline resistance in air, drops in reducing gas) `[W7_Gas_detector.md / en.wikipedia.org]`. Suffers cross-sensitivity to humidity (hydroxyl ion `OH-` interaction with oxide surface) and multiple VOCs/reducing gases `[B6_Palacin_2019.pdf, p. 2; W7_Gas_detector.md / en.wikipedia.org]`.
   - **Power Consumption:** Must stay continuously heated for isothermal stability (`"always turned on... even in the case of battery recharge"` / robot powered off) `[B6_Palacin_2019.pdf, pp. 4–5]`. In Palacin's 16-MOX array (`6.5 V` heater PWM @ `500 Hz`, duty cycles `25%, 50%, 62.5%, 75%` + `500 mW` `25×25×8 mm` extractor fan at `6 V`, `3.2 m³/h` + Arduino Mega), total draw is **`~1.0 A @ 12 V DC` (`~12 W`, or `~750 mW/channel` incl. fan/overhead)** `[B6_Palacin_2019.pdf, pp. 4–5]`. Literature duty-cycling achieves `10×–20×` power reduction `[B6_Palacin_2019.pdf, p. 5]` (still tens of mW/sensor, far above `<5 mW` electrochemical cells).
   - **Sampling Rate & Readout:** `RL = 10 kΩ` voltage divider to `VREF = 3.3 V`, **`10-bit ADC` @ `10 Hz`** `[B6_Palacin_2019.pdf, p. 4]`.
   - **LOD & Plume Lag:** Achieves **`~1 ppm` LOD** under humidity interference (`1.1 ppm` ethanol, `2.2 ppm` acetone vs `ppbRAE 3000 PID`) `[B6_Palacin_2019.pdf, p. 9]`. In corridor trials (`0.13–0.16 m/s`, HVAC on), peak array conductance occurred **`~5 m`** past the source due to advection/height (`55 cm` vs floor), and PID data had to be excluded from MOX classifier training because *"the response time of both devices was significantly different"* `[B6_Palacin_2019.pdf, pp. 7, 9–10]`.

3. **Electrochemical, Catalytic Bead (Pellistor), & MEMS Methane Sensors**:
   - **Electrochemical** `[W7_Gas_detector.md / en.wikipedia.org]`: Porous physical diffusion barrier yields better stability/lower maintenance than early technologies, customizable concentration range, **BUT** susceptible to corrosive/chemical contamination with **`1–2 year` operating lifetime** before replacement. Fixed underground telemetry cells have *"limited range of detection, can be cross sensitive to some products of combustion and may provide erroneous data"* during fires `[W6_013_Keep_an_eye_on_the_gas_Gas_monitoring_in_u.md / www.amsj.com.au]`.
   - **Catalytic Bead (Pellistor)** `[W7_Gas_detector.md / en.wikipedia.org]`: Range few hundred ppm to few vol% (`LEL–UEL`); heated platinum coil through sintered flame arrestor; **fails without minimum few % O2** (critical blind spot in inerted/post-blast zones) and poisoned by silicones, mineral acids, chlorinated organics, and **sulfur compounds (e.g., H2S)**.
   - **MEMS Methane (`SignalFire AirQ Scout`)** `[W6_004_SignalFire_launches_AirQ_Scout_for_wireles.md / www.worldoil.com]`: `50 ppm – 1,000,000 ppm` CH4, `15+ yr` sensor life, poisoning-immune, `-40 to +75 °C`, up to `100% RH`, `72 Ah` battery up to `3 yr`, `900 MHz` up to `0.5 mi (800 m)`, detects `2 SCFH` at `30 ft`, pending Class 1 Div 1 IS.
   - **Calibration & Failure Risk** `[W7_Gas_detector.md / en.wikipedia.org]`: **`1 in 2,500`** untested detectors fails to respond to a dangerous concentration; portables require daily bump test + monthly calibration, fixed systems require quarterly/bi-annual/annual calibration.
   - **Multi-Sensor Uncertainty Fusion (`IT2FLC`)** `[B6_Basu_2019_Fire_monitoring_in_coal_mines_.pdf, pp. 5, 9–10]`: Single crisp thresholds fail to alarm just below trigger values; Interval Type-2 Fuzzy Logic (`T, CO, CO2, O2` -> Fire Intensity) achieves `R² = 0.991` (Table 2, `RMSE = 0.104`, `MAPE = 4.703`, `MAE = 0.072`) / `R² = 0.99`, `RMSE = 2.10` (10 test sets, p. 10) vs `T1FLC` (`R² = 0.953`), `MLR` (`R² = 0.9714`), `ANFIS` (`R² = 0.9811`).

### 1.2 Mathematical Audit: `T90` vs First-Order Time Constant `τ_s`
- **Exact First-Order Derivation:**
  For first-order sensor lag $\tau_s \frac{d\bar{C}}{dt} + \bar{C} = C_{\text{true}}(t)$, unit step response is $\bar{C}(t) = 1 - e^{-t/\tau_s}$. Setting $\bar{C}(T_{90}) = 0.90$:
  $$1 - e^{-T_{90}/\tau_s} = 0.90 \implies \tau_s = \frac{T_{90}}{\ln(10)} \approx \frac{T_{90}}{2.302585} \approx 0.4343 \, T_{90}$$
  For `INIR-ME5%` (`T90 = 30 s` without dust filter `[B6_Stoicuta_2023.pdf, p. 18]`):
  $$\tau_s = \frac{30\text{ s}}{2.302585} = \mathbf{13.03\text{ s}}$$
- **Error When `T90` Is Mistakenly Plugged Directly as `τ_s` ($\tau_{\text{wrong}} = T_{90} = 2.3026\,\tau_s$):**
  $$\hat{C}_{\text{wrong}}(t) = \bar{C}(t) + T_{90}\frac{d\bar{C}}{dt} = C_{\text{true}}(t) + (\ln(10) - 1)\,\tau_s \frac{d\bar{C}}{dt} = C_{\text{true}}(t) + \mathbf{1.3026\,\tau_s \frac{d\bar{C}}{dt}}$$
  1. **Step Overshoot:** At $t = 0^+$, $\frac{d\bar{C}}{dt} = \frac{1}{\tau_s}$, yielding $\hat{C}_{\text{wrong}}(0^+) = \mathbf{2.3026}$ (**+130.3% overshoot** above true plateau!).
  2. **Premature Midpoint $t_{50}$ Bias:** Near the inflection point $t_{50}$ where slope $S_{50} = |d\tilde{C}/dt|$ peaks, the excess lead term $+1.3026\,\tau_s\,\dot{\bar{C}}$ advances the apparent $0.5$ crossing earlier by $\Delta t \approx -1.3026\,\tau_s$:
     - For `INIR-ME5%` ($\tau_s = 13.03\text{ s}$): **$t_{50}$ arrives $\sim 17.0\text{ s}$ too early** $\implies$ at $u_2 = 1.0\text{ m/s}$, $d_{\text{adv}} = \alpha_v I_{50}$ **underestimates leak distance by $\sim 17.0\text{ m}$** (and on a `3.6 m` bench duct at `0.5–1.5 m/s`, triggers false $t_{50}$ before the physical gas front arrives!).
     - Even for a faster `T90 = 10 s` sensor ($\tau_s = 4.34\text{ s}$), $t_{50}$ shifts **$-5.66\text{ s}$** ($\sim 5.7\text{ m}$ error at `1.0 m/s`).
  3. **Derivative Noise Gain:** High-frequency ADC/quantization noise in `dC_bar/dt` (e.g., `10 ppm` steps on `INIR-ME5%` or `10-bit` MOX @ `10 Hz`) is amplified by **$2.3026\times$**.
  4. **Stage A & Filter Caveats:** With `INIR-ME5%` $\tau_s = 13.03\text{ s}$ (even slower behind a dust filter), `< 5 s` Stage A requires a fast rate-of-rise `dC/dt > Θ_slope` trigger rather than waiting for `C > Θ_abs`, and $\tau_s$ must be empirically identified *with* the actual dust filter/shroud mounted. Also, MOX `Rs` is nonlinear (`10–500 kΩ` `[W7_Gas_detector.md]`), so concentration linearization must precede linear deconvolution!

---

## 2. Critical Pitot ΔP Low-Speed Audit (`Sensirion SDP810`)

### 2.1 Observed Sensor Specs `[W6_008, W6_009, W6_010 / sensirion.com]`
- **Technology:** Patented `CMOSens` thermal flow-through differential pressure chip (`SDP810-125Pa` and `SDP810-500Pa`, tube ports; `SDP800` manifold) `[W6_008, W6_009]`.
- **Published Performance (`SDP810-125Pa` & `SDP810-500Pa`):**
  - Range (bidirectional): `±125 Pa` (`0.5" H2O`) and `±500 Pa` (`2" H2O`) `[W6_008, W6_009]`.
  - Span accuracy: **`3% m.v.`** (`±3%` of measured value) `[W6_008, W6_009]`.
  - Zero-point accuracy: **`0.1 Pa`** explicitly specified for `SDP810-500Pa` `[W6_009]` (`W6_008` marketing flyer notes `"No zero-point offset, no drift"` and lowest detectable `< 0.01 Pa` for `125 Pa` / `< 0.02 Pa` for `500 Pa`; exact `SDP810-125Pa` datasheet zero-point accuracy/repeatability table is not printed in `W6_008..010`, so we audit against BOTH the explicit `0.1 Pa` zero-point spec and the `< 0.01 Pa` detection limit).
  - Interface & Speed: `I2C`, **`0.5 ms`** (`2 kHz`) measurement speed `[W6_008, W6_009]`.
  - Supply & Current: `2.7–5.5 V` (`3–5.5 V` in flyer), **`3800 µA` avg / `5500 µA` max** (`~12.5 mW` avg @ `3.3 V`) `[W6_008, W6_009]`.
  - **Key Physics Advantage over `XGZP6897D`:** `[W6_008]` & `[W6_009]` state CMOSens thermal flow-through sensors outperform traditional **piezo-resistive membrane sensors** on low-ΔP sensitivity, offset drift, hysteresis, position sensitivity, shock resistance, and temperature variation — and output mass-flow-compensated ΔP without external air-density compensation. (Because it is flow-through, bypass/Pitot tubing must stay short & unobstructed `[W6_008]`.)

### 2.2 Exact Low-Speed ΔP, SNR & Velocity Error Table (`ρ = 1.16 kg/m³` @ 30 °C)
Using $\Delta P_{\text{bare}} = \frac{1}{2}\rho u^2 = 0.58\,u^2$, total pressure bound $\delta P = \delta P_0 + 0.03\,\Delta P$, and $u_{\min/\max} = \sqrt{\max(0, \Delta P \mp \delta P)/(0.58\,K^2)}$:
- **Bare Pitot ($K=1$)** vs **3:1 Venturi Contraction** ($A_{\text{duct}}/A_{\text{throat}} = 3 \implies K^2 = 9\times$ $\Delta P$ boost for Pitot-total vs throat-static, or $(K^2-1)=8\times$ for upstream-wall-static vs throat-static; `Ø150 mm` duct $\to$ `Ø86.6 mm` throat):

| Velocity $u$ (m/s) | Bare $\Delta P$ (Pa) | Bare SNR vs `0.1 Pa` | Bare Velocity Error vs `0.1 Pa` + `3% m.v.` | Bare SNR vs `0.01 Pa` (`125Pa` min) | Bare Velocity Error vs `0.01 Pa` + `3% m.v.` | 3:1 Venturi $\Delta P_{9\times}$ (Pa) [`8×` wall tap] | Venturi `9×` SNR vs `0.1 Pa` | Venturi `9×` Velocity Error vs `0.1 Pa` + `3% m.v.` | Venturi `9×` Error vs `0.01 Pa` |
|---:|---:|---:|---|---:|---|---:|---:|---|---|
| **0.3** | `0.0522` | **0.52** (`-2.8 dB`) | **`-100%` to `+71.6%`** (`0–0.515 m/s`, below floor!) | `5.22` (`7.2 dB`) | `-11.8%` to `+10.5%` | `0.4698` [`0.4176`] | **4.70** (`6.7 dB`) | **`-13.0%` to `+11.5%`** [`-14.8%..+12.9%`] | `±2.5%` |
| **0.4** | `0.0928` | **0.93** (`-0.3 dB`) | **`-100%` to `+45.2%`** (`0–0.581 m/s`, below floor!) | `9.28` (`9.7 dB`) | `-7.1%` to `+6.7%` | `0.8352` [`0.7424`] | **8.35** (`9.2 dB`) | **`-7.8%` to `+7.2%`** | `±2.1%` |
| **0.6** | `0.2088` | **2.09** (`3.2 dB`) | **`-29.9%` to `+22.8%`** (`0.420–0.737 m/s`) | `20.88` (`13.2 dB`) | `-4.0%` to `+3.8%` | `1.8792` [`1.6704`] | **18.79** (`12.7 dB`) | **`-4.3%` to `+4.1%`** | `±1.8%` |
| **1.0** | `0.5800` | **5.80** (`7.6 dB`) | **`-10.7%` to `+9.7%`** (`0.893–1.097 m/s`) | `58.00` (`17.6 dB`) | `-2.4%` to `+2.3%` | `5.2200` [`4.6400`] | **52.20** (`17.2 dB`) | **`-2.5%` to `+2.4%`** | `±1.6%` |
| **1.5** | `1.3050` | **13.05** (`11.2 dB`) | **`-5.5%` to `+5.2%`** (`1.418–1.578 m/s`) | `130.50` (`21.2 dB`) | `±1.9%` | `11.7450` [`10.4400`] | **117.45** (`20.7 dB`) | **`±1.9%`** | `±1.5%` |

- **Critical Conclusion:** On `Ø150 mm` PVC benchtop duct, **bare Pitot CANNOT be used below `~0.8–1.0 m/s`** (`u = 0.3–0.4 m/s` is literally below `0.1 Pa` zero-point accuracy; `0.6 m/s` has `-30%/+23%` error). Either:
  1. Fit a **`3:1` Venturi throat (`Ø86.6 mm`)** on the bench rig (gives `9×` boost $\to$ `±4.1–7.8%` down to `0.4 m/s` even under `0.1 Pa` zero error, and `±2.1%` near zero-tare), OR
  2. In full-scale tunnels where a `3:1` gallery Venturi is impossible (`3 m × 6 m` airways `[W6_014]`), use a **shrouded thermal anemometer / dual-NTC thermal bridge** below **`0.6–0.8 m/s`** (not `0.4 m/s`, where bare Pitot still sees `-30%/+23%` error at `0.6 m/s`!) or Sensirion's **bypass orifice shroud** `[W6_008]`.

---

## 3. Tube Bundle Response Lag & Failure Modes `[W6_013, W6_014, W6_015]`

1. **Transport Lag & Analysis Delay:**
   - Tube bundle systems draw underground air via long tubes to surface analysers; *"the lag time for sample retrieval is dependent on the length of tubes"* `[W6_013 / www.amsj.com.au]`.
   - Standard tube bundle analysers cover `O2, CH4, CO, CO2`, omitting key combustion markers (`H2, ethylene, acetylene`), requiring an ultra-fast micro-GC that takes **`2 to 3 minutes`** per complete multi-gas analysis once sample reaches surface `[W6_013 / www.amsj.com.au]`.
   - Note: Neither `W6_013`, `W6_014`, nor `W6_015` (a 233-word HathiTrust catalog record stub for Dalverny, Fink & Weinheimer 1975) reports explicit tube-bundle transport time bounds in seconds/minutes — do NOT extrapolate unprinted transit times.
2. **Sampling Geometry & Sensitivity (`NIOSH` CFD)** `[W6_014 / pmc.ncbi.nlm.nih.gov]`:
   - Modeled `300 m` bleeder vs `1950 m` (`6500 ft`) bleederless longwall gob (`375 m` wide, `10 m` high, `3×6 m` airways, `30 m³/s` intake, `-0.747` to `-0.872 kPa`), with 8 tube-bundle lines up to `1000 m` from face.
   - Across all 5 coal-source scenarios, **sampling at the main return airway was the LEAST effective location** for early heating detection (`>2000–2910 ppm` CO inside gob vs small diluted fraction at return over 5 days). Optimal points sit at regulators (bleeder) or headgate/behind shields/tailgate-near-face depending on crushed-pillar vs rider-seam geometry `[W6_014]`.
3. **Failure Modes During Fires / Explosions / Roof Falls** `[W6_013 / www.amsj.com.au]`:
   - Fire- and explosion-proof sampling lines are rarely installed during mine development.
   - Underground tubes, inlet filters, and fittings *"are likely to have sustained damage"* during fires/explosions; operators lose critical time diagnosing which lines survived vs leaked/diluted.
   - However, **in-situ electronic telemetry sensors are also destroyed** by heat/blast/power-cut `[W6_013]` (leaving surface tube-bundle/boreholes as the sole post-sealing option; air-free and ratio indices like Graham's/CO-CO2/Jones-Trickett/H2-CO can also be invalidated if `CO2`/`N2` inertisation like GAG jet / Tomlinson boiler is injected `[W6_013]`).

---

## 4. DGMS `CMR 2017` & `IS/IEC 60079-11 / -28` Regulatory Audit

1. **Coal Mines Regulations 2017 (`CMR 2017`) under Mines Act 1952 (Assent `27.11.2017`)** `[W6_011 / www.iea.org; W6_012 / minemountain.in]`:
   - Administered by **DGMS** (Ministry of Labour & Employment).
   - **Regulation 166:** Upon detection of inflammable or noxious gas in coal seams via methane detector, **all persons must evacuate**, designated person improves ventilation to remove gas, **no re-entry** until examined safe by flame safety lamp or suitable detector; records mandatory `[W6_011]`.
   - **Regulation 153:** Governs minimum air quantity (updated via DGMS Circular No. 02 of 2025 for continuous-miner and longwall panels) `[W6_012]`.
   - **Regulations 218–234:** Chief Inspector notification, ventilation plan (`Sec 223, 227`), and daily safety examinations (`Sec 228–234`) for coal-seam methane extraction `[W6_011]`.
   - *(Note: `W6_011` and `W6_012` do not print the raw numerical `% CH4`, `ppm CO`, or `m/s` limits from CMR 2017 text.)*

2. **DGMS Explosion Protection & Certification Pipeline** `[W6_005 / onlineminingexam.graphy.com; W6_006 / conspec-controls.com; W6_007 / knowledge.bsigroup.com; W7_Intrinsic_safety.md / en.wikipedia.org; B6_Stoicuta_2023.pdf, pp. 2–5]`:
   - **Zones & Mandatory Protection Classes `[W6_005]`:**
     - **Zone 0** (gas continuous, e.g., sealed areas): **`Ex-ia`** (`IS/IEC 60079-11`, **2-fault tolerant**) ONLY.
     - **Zone 1** (gas likely in operation, e.g., development headings): `Ex-ia`, `Ex-ib` (1-fault), or **`Ex-d`** (`IS/IEC 60079-1` Flameproof: withstands **`1.5×` max explosion pressure**, flamepath **`Ra < 6.3 µm`**, FLP cable glands `IS/IEC 60079-0/1/7`).
     - **Zone 2** (gas unlikely/return): `Ex-ia`, `Ex-ib`, `Ex-d`, or `Ex-n` (`IS/IEC 60079-15`, **FORBIDDEN in Degree II & III gassy mines and Zones 0/1**).
   - **DGMS Approval Workflow `[W6_005]`:** `Form B/C submission -> DGMS scrutiny -> Testing at CIMFR / ERTL / CPRI / ETDC (ExTR: spark, thermal, 2-fault, pressure, flame transmission) -> Factory QAR/QAN audit -> Field trial -> DGMS Form K approval`. Imported gear needs **ATEX + IECEx + BIS compliance + Indian lab verification** `[W6_005]`.
   - **Critical Hardware Compliance Traps for PranRakshak:**
     1. **Single-Cell `3.2 V LiFePO4` Spark Risk (`BS EN IEC 60079-11:2024`) `[W6_007]`:** The 2024 revision explicitly adds *"a new requirement to consider the spark ignition risk of single lithium cells of less than 4.5 V with high short circuit current"*, plus encapsulation routine verification, thermal device tests, and maintaining IS after connector disconnection. A bare `3.2 V LiFePO4` cell requires encapsulated current-limiting protection + Zener/galvanic barrier + fuse (cf. `Stoicuta 2023` p. 17: EMI filter + 3 Zener diodes + fuse on `3.3 V` rail).
     2. **Heated MOX (`TGS2611` / `MQ-4`) Thermal Limit `[W7_Gas_detector.md; W7_Intrinsic_safety.md]`:** Sensing bead at `200–500 °C` risks component thermal ignition unless enclosed in certified flame-arrested/flameproof housing (not `Ex ia` open PCB) or replaced by certified `Ex ia` NDIR (`INIR-ME5%`) / MEMS (`SignalFire`) / electrochemical cells.
     3. **Optical Strobe (`SR EN 60079-28 "op is"`) `[B6_Stoicuta_2023.pdf, pp. 4–5]`:** Group I EPL `Ma/Mb` optical strobes/LEDs must satisfy **`<= 35 mW`** (or `<= 150 mW` `IIA T1–T3 and I`, `<= 15 mW` all atmospheres) or **`<= 5 mW/mm²`** CW, and **`<= 0.1 mJ/mm²`** for pulses spaced **`>= 5 s`** (faster pulses `< 5 s` count as CW!) because suspended coal dust absorbs optical energy into hot spots.
     4. **2.4 GHz RF Restrictions `[B6_Stoicuta_2023.pdf, pp. 7, 10, 15, 17, 35]`:** Coal mines severely restrict or ban uncertified RF (`2.4 GHz`); commercial coal-rated wireless uses certified `Ex ia` RF (`u-Blox ODIN-W262` ATEX BLE/Wi-Fi or `BM25` `<100 mW` `IEEE 802.15.4` powered by IS source).

---

## 5. Source Traceability & Corpus Completeness Notes
- **3 PDFs Fully Read:** `B6_Stoicuta_2023.pdf` (39 pp), `B6_Palacin_2019.pdf` (16 pp), `B6_Basu_2019_Fire_monitoring_in_coal_mines_.pdf` (12 pp).
- **14 Web Articles Fully Read:** `W6_004` through `W6_015`, `W7_Gas_detector.md`, `W7_Intrinsic_safety.md`.
- **Corpus Limitations / Gaps Observed:**
  - `W6_015` (Joanne mine tube bundles, Dalverny et al. 1975) is only a 233-word HathiTrust catalog metadata stub (no lag measurements).
  - `W6_014` (PMC4512943) truncates in `W6_bundle.md` after Reference 10 (`[... truncated at 45,000 chars ...]`), though full results/conclusions are intact.
  - `W6_011` and `W6_012` do not quote exact numerical `CMR 2017` `% CH4` or `m/s` threshold values; `W6_008..010` do not print the `SDP810-125Pa` separate datasheet's zero-point accuracy or repeatability number (only `< 0.01 Pa` lowest detectable pressure and `0.1 Pa` zero-point accuracy on `SDP810-500Pa`), and `XGZP6897D` / `MQ-4` / `INIR-ME5%` mW draws are absent from this subset.
