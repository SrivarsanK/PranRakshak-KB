---
type: research
project: "PranRakshak"
section: "04-Research"
sectionId: "SEC-05"
status: active
date: "2026-12-09"
topic: "Taylor dispersion rough-mine multiplier kappa_D, Darcy/Atkinson friction factors, and SF6 cross-sectional mixing distance L_mix from B1 papers + W7 dossiers."
papers_read: 6
articles_read: 2
updatedAt: "2026-12-09T16:10:00+05:30"
tags:
  - research
  - deep-extraction
  - d1
  - project/pranrakshak
  - sec-05
---

> [!info] Navigation · **PranRakshak Deep Research Extractions**
> [[INDEX|🏠 Home]] · [[04-Research/_MOC|← 04 Research Hub]] · [[04-Research/Deep-Research-Empirical-Synthesis-And-Audit|Synthesis & Audit →]] · [[04-Research/papers/CATALOG|📄 PDF Catalog]] · [[04-Research/web-corpus/CATALOG|🌐 Web Catalog]]

# Deep Extraction D1 — Longitudinal Dispersion, Mine Friction Factors & Mixing Length

> **Coverage:** `6` Full-Text PDFs · `2` Web Articles (`D1_Dispersion_Mixing`)

---

## Empirical Constants & Quantitative Findings

| Parameter / Phenomenon | Observed Value / Formula | Context / Conditions | Source Citation |
|---|---|---|---|
| **Smooth Circular Pipe Taylor Dispersion ($D_x$)** | $E = 5.05 \, d \, u^* = 10.1 \, a \, u^*$, $u^* = U_m \sqrt{f/8}$ ($\pm 10\%$ fit) | Turbulent pipe flow, **$Re > 2 \times 10^4$**; molecular diffusion matters below $Re \le 4.2 \times 10^4$ | `[B1_Widiatmojo_Sasaki_2013.pdf, p. 1–2]` |
| **Smooth Pipe DTPM Calibration & Test** | $\beta = 0.043$ ($0.040\text{–}0.045$); $f = 0.0211$ ($d=0.5\text{ m}, 1.5\text{ m/s}$), $0.01315$ ($2\text{ m}, 4\text{ m/s}$), $0.0112$ ($4\text{ m}, 5\text{ m/s}$), $0.035$ ($0.025\text{ m}, 3.87\text{ m/s}$) | Lab pipe $L=30\text{ m}, d=0.025\text{ m}$ ($L/d=1200$), $Re=6085$ | `[B1_Widiatmojo_Sasaki_2013.pdf, p. 6–10]` |
| **Regular Mine Tunnel $\kappa_D = D/D_T$** | **$\kappa_D = 1.6\text{–}3.5$** ($D = 0.83\text{–}1.98\text{ m}^2/\text{s}$ vs. $D_T = 0.40\text{–}0.82\text{ m}^2/\text{s}$) | Baulmes Mine ($L=128\text{–}360\text{ m}$, $d=2.6\text{ m}$, $U_p=0.36\text{–}0.64\text{ m/s}$, $Re \sim 10^5$, $f=0.06\text{–}0.10$); $D$ decreases with $L$ | `[B1_Pastore_2024_Tracer_Dispersion.pdf, p. 7, 9, T3]` |
| **Branched Mine w/ Cavities $\kappa_D = D/D_T$** | **$D/D_T \approx 12\text{–}13$** (2011, $Re \sim 1.1\times 10^6$) & **$\approx 32\text{–}33$** (1997, $Re \sim 1.8\times 10^6$); text cites $D/(d u^*)$ $16.5\text{–}65.5\times$ Taylor $5.05$ | Kushiro Coal Mine (Widiatmojo et al. 2015): side cavities trap & delay tracer | `[B1_Pastore_2024_Tracer_Dispersion.pdf, p. 2, 9–10, Fig. 8]` |
| **Empirical Coal-Mine Dispersion $E_c$ & Multi-Path $k = E/E_c$** | $E_c = 65.47 u r \sqrt{f_{\text{Atk}}}$; **$k = 1.05\text{–}1.10$** (straight main/panels, $E=0.31$ vs $0.29\text{ m}^2/\text{s}$ at Pt 5); **$k = 2.40$** (aux fan on path); **$k = 4.00$** (area changes/bends) | Operating coal mine ($L=632\text{–}3341\text{ m}$, $u=1.56\text{–}8.10\text{ m/s}$); dynamic $v, k$ improves fit **$70\% \to >95\%$** | `[B1_Wang_2025_Dynamic_Multi_Path_Airflow_Ana.pdf, p. 1, 8, 17, T9]` |
| **Rectangular vs. Flat-Plate Geometry Ratio** | **$8.75\times$** dispersion difference | Infinitely thin rectangular channel vs. infinite parallel plates (sidewall effect) | `[W7_Taylor_dispersion.md / en.wikipedia.org]` |
| **1D ADE Breakdown in Complex Conduits** | Caves: **$Q$ error $33\text{–}47\%$**, **$A$ error $20\text{–}74\%$**, asymmetric tails ($t/t_{\text{peak}}=1.5\text{–}2.5$); Contraction ($12.3 \to 8.7\text{ m}^2$): **$+23\%$ residence time**, **$+7\text{ min}$ delay** | Natural caves (`Milandre`, `Longeaigue` w/ $53\%$ leak) & abrupt contraction vortices (Pt 1); conventional multi-entry error **$>30\%$** | `[B1_Pastore_2024_Tracer_Dispersion.pdf, p. 5–9]`; `[B1_Wang_2025_Dynamic_Multi_Path_Airflow_Ana.pdf, p. 1, 18]` |
| **Darcy $f_D$ & Atkinson $k$ — Rough Mine Airways** | **Baulmes rock ($\varepsilon=10\text{–}30\text{ cm}$):** $f_D = \mathbf{0.06\text{–}0.10}$; **Hard rock drift (bolts/mesh):** $k=0.0088\text{–}0.0101\text{ kg/m}^3$ ($f_D \approx \mathbf{0.059\text{–}0.067}$); **Ramps/conveyors:** $k=0.0112\text{–}0.0187$ ($f_D \approx \mathbf{0.075\text{–}0.125}$) | Survey air-resistance error $>30\%$; CFD predicts $17\%$ lower loss than Atkinson | `[B1_Pastore_2024_Tracer_Dispersion.pdf, p. 9]`; `[B1_Niubo_2025.pdf, p. 2, 4–5, 7, T1–5]` |
| **Darcy $f_D$ & Atkinson $k$ — Coal / Soft Rock / TBM** | **Soft rock/coal rect. (clean/irreg.):** $k=0.0075\text{–}0.0100$ ($f_D \approx \mathbf{0.050\text{–}0.067}$); **Longwall headgate:** $k=0.0056$ ($f_D \approx \mathbf{0.037}$); **Longwall tailgate (timber):** $k=0.1142$ ($f_D \approx \mathbf{0.761}$); **Cribbed:** $k=0.068\text{–}0.095$ ($f_D \approx \mathbf{0.45\text{–}0.63}$); **TBM / Bored raise:** $k=0.0037\text{–}0.0050$ ($f_D \approx \mathbf{0.025\text{–}0.033}$) | `Niubo_2025` Eq. (3)–(4) uses Fanning $f = 2k/\rho = f_D/4$; climatic roughness varies annually in evaporite mines | `[B1_Niubo_2025.pdf, p. 3, 5–6, 8, T6–12]` |
| **3D Cross-Section Mixing Distance ($L_{\text{mix}}/D_h$)** | **Rect. mine ($3.1\text{–}4.0\text{ m}$):** $L_{\text{mix}} = 258\text{–}335\text{ m}$ (**$L_{\text{mix}}/D_h = 83.2\text{–}83.8$**); **Arch tunnel:** $220\text{–}286\text{ m}$ (**$70.8\text{–}71.5 \, L$**); **Lab duct ($0.3\text{ m}$):** **$30.5\text{ m}$ ($L_{\text{mix}}/D_h = 101.7$)** | $C_{\min}/C_{\max} \ge 0.9$, $\Delta=0.05\text{ m}$ mine / $0.0005\text{ m}$ duct; $y \propto L^{1.04} \lg(3.7L/\Delta)$; gravity adds $+17\text{ m}$ for SF6 | `[B1_Xu_2025_SF6_Tracer_Diffusion.pdf, p. 11–18]` |
| **Mixing Stabilization Time & Low-Speed Breakdown** | **$t_{\text{mix}} = 165\text{ s}$** ($90.12\%$ ratio, $2.59\%$ error) / **$180\text{ s}$** ($<1\%$ error) vs. **$83.75\text{ s}$** transit ($\approx 2\times t_{\text{adv}}$); **$< 2\text{ m/s}$** mixing erratic; **$v_{\min,\text{turb}} = 0.37\text{ m/s}$** ($4\text{ m}$ tunnel) / **$6.44\text{ m/s}$** ($0.3\text{ m}$ duct) | $4\times 4\text{ m}$ tunnel at $4\text{ m/s}$; Nikuradse complete turbulence $Re > 4160(L/2\Delta)^{0.85}$; CH4 stratifies in $5\text{ min}$ standing | `[B1_Xu_2025_SF6_Tracer_Diffusion.pdf, p. 2, 7, 11, 16, 18]` |
| **Heading Forced-Jet Zones & Spin-Up Time** | Effective range $L_s \le 1.5\sqrt{S}$ ($\le 3\text{ m}$ for $4\text{ m}^2$); optimal $V=2\text{ m/s}, L_s=1.8\text{ m}$; **3 zones (jet, vortex, reflux) stabilize at $t \approx 40\text{–}60\text{ s}$**; breathing-zone speed dips to $0.10\text{–}0.14\text{ m/s}$ at $0.315\text{ m}$ | 1:2 coal heading rig ($2\times 2\times 9\text{ m}$, $0.4\text{ m}$ duct, roadheader); unilateral accumulation opposite duct; CFD error $6.5\text{–}12.9\%$ | `[B1_Coal_Heading_Vent_2024.pdf, p. 2, 6, 10–14, 16]` |
| **Statutory Mine Limits (CMR 2017 / Safety)** | **$O_2 \ge 19\%$**, **$CO_2 \le 0.5\%$**, **$CH_4 \le 0.75\%$** (district return) / **$1.25\%$** (anywhere); **$\ge 6\text{ m}^3/\text{min/person}$** or **$\ge 2.5\text{ m}^3/\text{min/daily ton}$**; **$u \ge 1.0\text{ m/s}$** if $T_{wb} > 30.5\,^\circ\text{C}$ ($T_{wb} \le 33.5\,^\circ\text{C}$) | Indian CMR 153-2-(i)(2017) & mine safety limits; auxiliary ventilation must not recirculate or operate improperly in gassy zones | `[W7_Underground_mine_ventilation.md / en.wikipedia.org]` |

---

## Specification Audit Against PRAN RAKSHAK Baseline

## Pran Rakshak Baseline Spec Audit (D1: Dispersion, Friction & Mixing)

### (a) Priors CONFIRMED by Evidence
1. **Smooth-Pipe Taylor Dispersion Form (`D_x = 10.1 * a * u_*`):** Confirmed for straight, smooth circular pipes at `Re > 2 × 10^4` (`E = 5.05 d u_* = 10.1 a u_*` within `±10%` error bars and linear match with DTPM at `\beta = 0.043`) `[B1_Widiatmojo_Sasaki_2013.pdf, p. 1–2, 7–10]`.
2. **Dual-Observable Fusion (`I_50` advection + `S_50` dispersion) & Node-C Auto-Calibration:** `B1_Wang_2025_Dynamic_Multi_Path_Airflow_Ana.pdf` proves peak arrival time is governed by mean velocity (`v = U_c / U`) whereas pulse width/peak magnitude is governed by longitudinal dispersion (`E = k * E_c`), and dynamic calibration of both raises accuracy from `70%` to `>95%` `[B1_Wang_2025_Dynamic_Multi_Path_Airflow_Ana.pdf, p. 1, 16, 19]`. Online Node-C calibration is essential because `D` also varies systematically with `L` `[B1_Pastore_2024_Tracer_Dispersion.pdf, p. 7, 9]`.
3. **Unidirectional VoD Airflow Step (`u_1 -> u_2 > u_1`, never reversing):** Confirmed safe and necessary against methane recirculation `[W7_Underground_mine_ventilation.md / en.wikipedia.org]`.
4. **Incompressible 1D ADE for Regular Mine Airways (`< 500 m` depth):** Density variation is negligible up to `500 m` depth `[B1_Niubo_2025.pdf, p. 2]`, and 1D ADE fits regular, single-path mine tunnels accurately (`Q` within `<5%`, `A` within `1.5–3.2%`, `R^2 = 0.98`, arrival `98.5%` accurate) **once empirical `D_x` is calibrated** `[B1_Pastore_2024_Tracer_Dispersion.pdf, p. 6–7, 9]`, `[B1_Wang_2025_Dynamic_Multi_Path_Airflow_Ana.pdf, p. 17]`.

### (b) Parameters Needing REFINEMENT or CORRECTION
1. **Rough-Conduit Dispersion Enhancement Multiplier (`\kappa_D`) — CRITICAL:**
   - Using raw Taylor `D_x = 10.1 * a * u_*` in real mines systematically underestimates `D_x`:
     - Regular rock mine tunnel without cavities (`Baulmes`, `Re ~ 10^5`): **`\kappa_D = 1.6 – 3.5`** `[B1_Pastore_2024_Tracer_Dispersion.pdf, p. 7, 9, T3]`.
     - Coal mine airway w/ auxiliary fan or bends (`Wang 2025`, relative to empirical `E_c`): **`k = 2.40`** (aux fan) to **`k = 4.00`** (bends/area shifts), vs `1.05–1.10` in straight panels `[B1_Wang_2025_Dynamic_Multi_Path_Airflow_Ana.pdf, p. 17, T9]`.
     - Branched mines with side cavities/dead-end workings (`Kushiro Mine`): **`D / D_T ~ 12–13` to `32–33`** (`Fig. 8`, text cites `16.5–65.5×`) `[B1_Pastore_2024_Tracer_Dispersion.pdf, p. 2, 9–10]`.
     - Rectangular vs parallel-plate shear shape introduces up to **`8.75×`** geometry sensitivity `[W7_Taylor_dispersion.md / en.wikipedia.org]`.
   - **Impact on `S_50` inversion:** Because `S_50 \propto \sqrt{u^3 / (D_x x)}`, uncalibrated Taylor `D_x` causes `S_50`-only range estimation (`x \propto 1/(D_x S_50^2)`) to **overestimate distance `x` by factor `\kappa_D` (`1.6–3.5×` in clean tunnels, `>10×` near cavities)**. Replace hardcoded `10.1` in mine mode with `10.1 * \kappa_D` (`\kappa_D \approx 2.0–3.5` initial rock prior, dynamically updated by Node-C calibration).
2. **Darcy Friction Factor `f` Priors (`rock f = 0.045`, `duct f = 0.020`) — NEEDS CORRECTION + UNIT HYGIENE:**
   - **Mine rock `f = 0.045` is TOO LOW** (corresponds to `k = \rho f_D / 8 = 0.00675 kg/m^3` at `\rho=1.2`, which only matches smooth TBM drifts `f_D = 0.025–0.033`, bored raises `0.027–0.033`, or bolted headgates `0.037`). Real rough/supported mine roadways have:
     - Soft rock / coal rectangular airways: **`f_D = 0.050 – 0.067`** (`k = 0.0075–0.0100`) `[B1_Niubo_2025.pdf, T6–9]`.
     - Hard rock level drifts (bolts/mesh): **`f_D = 0.059 – 0.067`** (`k = 0.0088–0.0101`, max `0.159`) `[B1_Niubo_2025.pdf, T1–5]`.
     - Baulmes rough rock tunnel (`\varepsilon = 10–30 cm`): **`f_D = 0.060 – 0.100`** `[B1_Pastore_2024_Tracer_Dispersion.pdf, p. 9]`.
     - Ramps / conveyors: **`f_D = 0.075 – 0.095`** (`0.125` spiral); Cribbed / timber tailgates: **`f_D = 0.45 – 0.76`** (`max 1.21`) `[B1_Niubo_2025.pdf, T2–7, T10]`.
   - **Unit trap:** `B1_Niubo_2025.pdf` Eq. (3)–(4) uses **Fanning `f = 2k/\rho = f_D / 4`**, while `B1_Wang_2025_Dynamic_Multi_Path_Airflow_Ana.pdf` Eq. (14) uses Atkinson `k`, and `B1_Pastore_2024_Tracer_Dispersion.pdf` / `B1_Widiatmojo_Sasaki_2013.pdf` use **Darcy `f_D = 8k/\rho`**. Enforce strict `f_D` conversion in the RPi 4 Digital Clone.
   - **Bench PVC `duct f = 0.020`:** Valid only at high `Re` (`\ge 5\times 10^4`, e.g., `0.0211` at `d=0.5 m, 1.5 m/s` `[B1_Widiatmojo_Sasaki_2013.pdf, p. 6]`). For the **`Ø150 mm` benchtop PVC duct at `Re = 6,000–25,000` (`u = 0.6–2.5 m/s`)**, smooth-pipe `f_D` is **`0.024 – 0.035`** (`Fig. 14` uses `f = 0.035` at `Re = 6085` `[B1_Widiatmojo_Sasaki_2013.pdf, p. 10]`).
3. **Benchtop `Re > 2 × 10^4` Operating Window:** On `Ø150 mm` PVC, `Re = 2 × 10^4` requires **`u \ge 2.0 m/s`** (`u = 0.4–1.5 m/s` falls in the transitional `Re = 4,000–15,000` regime where Taylor's `10.1 a u_*` under-accounts for viscous sublayer and molecular diffusivity `[B1_Widiatmojo_Sasaki_2013.pdf, p. 1–2]`). Set bench Stage B step `u_2 \ge 2.0–2.5 m/s` when testing Taylor slope calibration.
4. **Near-Source Incomplete Mixing (`L / D_h < 71–102`) & Stage B Window (`25–60 s`):**
   - Uniform cross-sectional mixing (`C_min/C_max \ge 0.9`) requires **`L_mix / D_h \approx 71–84`** in rough mine tunnels and **`~102`** in smooth ducts, and `t_mix \approx 2 \times` transit time `[B1_Xu_2025_SF6_Tracer_Diffusion.pdf, p. 11–18]`. Pran Rakshak's `L = 1.8 m` bench (`12 D_h`) and `L = 15–50 m` mine segments (`3.75–16.7 D_h`) lie inside the incomplete transverse mixing region if gas enters at a wall point without radial mixing. Single-point roof/wall sensors experience strong cross-sectional gradients (`Xu_2025` corners, `Coal_Heading_Vent_2024` unilateral accumulation). Use cross-sectional mixing aids (or multi-point / Node B–C differential slope) on the benchtop rig and ensure `L / u_2 \le 25–30 s` so Stage B fits inside `25–60 s` despite `40–60 s` heading vortex spin-up `[B1_Coal_Heading_Vent_2024.pdf, p. 11–12]`.

### (c) Hard PHYSICAL & REGULATORY Boundaries (~20% Un-tacklable Limit)
1. **Blind-Heading Jet/Vortex/Reflux Zones:** Inside forced-ventilation headings (`L_s \le 1.5\sqrt{S}`, `0.10–0.14 m/s` stagnant eddies behind roadheaders, `40–60 s` flow spin-up, strong unilateral wall accumulation), 1D ADE advection-dispersion breaks down physically `[B1_Coal_Heading_Vent_2024.pdf, p. 2, 6, 11–14]`.
2. **Severe Geometric Singularities, Branching & Unmodeled Leakage:** Abrupt contractions (`12.3 \to 8.7 m^2`, `+23%` residence time, `+7 min` lag), caved chambers (`Milandre`/`Longeaigue` `33–47%` flow error, `74%` area error, long non-Gaussian tails `t/t_peak = 1.5–2.5`), and concealed bypass leaks (`53%` loss) break 1D ADE mass conservation and make single-path `S_50` inversion invalid without multi-path/dead-zone modeling `[B1_Pastore_2024_Tracer_Dispersion.pdf, p. 5–9]`, `[B1_Wang_2025_Dynamic_Multi_Path_Airflow_Ana.pdf, p. 1, 17–18]`.
3. **Low-Velocity Turbulence Collapse & Density Stratification:** Below **`u < 2.0 m/s`** in confluence tunnels, lateral mixing distance shows "no obvious pattern" `[B1_Xu_2025_SF6_Tracer_Diffusion.pdf, p. 16]`; below **`u < 0.37 m/s`** (`4 m` tunnel, `\Delta=0.05 m`), complete rough turbulence ceases `[p. 7]`, and `CH_4` stratifies toward the roof within `5 min` `[p. 2]`.
4. **Static Resistance & Seasonal Drift Uncertainty:** Handbook `k` tables carry `>30%` survey error (`>100%` for legacy tables) and vary seasonally with mine humidity/temperature `[B1_Niubo_2025.pdf, p. 2, 4, 8]`.
5. **Indian CMR 2017 & Safety Lower Bounds on `u_1`:** Stage B baseline `u_1` cannot be reduced arbitrarily to widen `u_2/u_1` because statutory minimums mandate `CH_4 \le 0.75%` (return) / `1.25%` (anywhere), `O_2 \ge 19%`, `CO_2 \le 0.5%`, **`\ge 6 m^3/min/person` or `\ge 2.5 m^3/min/daily ton`** (CMR 153-2-(i)(2017)), and **`u \ge 1.0 m/s`** wherever `T_{wb} > 30.5 °C` (`33.5 °C` ceiling) `[W7_Underground_mine_ventilation.md / en.wikipedia.org]`.

---

## Full Page-Cited Evidence Extraction

# Full Extraction — D1 Dispersion, Friction & Mixing (`6` PDFs + `2` Web Articles)

---

## 1. `B1_Widiatmojo_Sasaki_2013.pdf` (12 pp., *J. Flow Control Meas. & Vis.*, 2013, 1, 57–68)

**Citation:** Widiatmojo, A., Sasaki, K., Widodo, N. P., & Sugai, Y. (2013). *Discrete Tracer Point Method to Evaluate Turbulent Diffusion in Circular Pipe Flow.*

### Core Equations & Validity Domain
- **Taylor (1954) turbulent longitudinal dispersion in circular pipe** (`d = 2a`) [p. 1, Eq. (1)]:
  $$E = 5.05 \, d \, u^* = 10.1 \, a \, u^*$$
- **Friction / shear velocity** [p. 1, Eq. (2)]:
  $$u^* = \sqrt{\frac{\tau}{\rho}} = U_m \sqrt{\frac{f}{8}}$$
  where $f$ is the dimensionless **Darcy–Weisbach friction factor**, $U_m$ is cross-sectional mean velocity ($\text{m/s}$), and $\rho$ is fluid density ($\text{kg/m}^3$).
- **Taylor Validity Limit** [p. 1]: Strictly valid only at high Reynolds number **$Re > 2 \times 10^4$**, where viscous sublayer and transition layer are negligibly thin and molecular diffusion is negligible relative to turbulent eddy mixing.
  - At lower $Re$, Keyes (1955) and Taylor (1953) showed **molecular diffusion cannot be neglected**; Tichacek et al. (1957) showed significant calculation deviations near **$Re \approx 4.2 \times 10^4$** depending on velocity profile [p. 2].
- **Smooth-pipe Colebrook friction factor** [p. 4, Eq. (11)]:
  $$\frac{1}{\sqrt{f}} = 2.0 \log_{10}\!\left(Re \sqrt{f}\right) - 0.8$$
- **Nikuradse/Kenyon universal velocity profile** [p. 4, Eqs. (6)–(10)]:
  - Viscous sublayer ($y^+ \le 5$): $U^+ = y^+$
  - Buffer layer ($5 < y^+ \le 30$): $U^+ = 5.0 \ln y^+ - 3.05$
  - Turbulent core ($y^+ > 30$): $U^+ = 2.5 \ln y^+ + 5.5$
  where $U^+ = U/u^*$ and $y^+ = (R - r) u^* / \nu$.
- **Laufer (1954) turbulence intensities** [p. 3–4, Fig. 4]: $u'_{\text{rms}}/u^* \approx 0.75$ (centerline $r/R=0$) rising to $\approx 2.6$ near wall ($r/R \to 1$); $v'_{r(\text{rms})}/u^* \approx 0.75\text{–}1.05$; $v'_{\phi(\text{rms})}/u^* \approx 0.75\text{–}1.7$; Reynolds stress correlation $-\overline{u'v'_r} > 0$ [p. 4, Eq. (12)].
- **1D Gaussian advection-dispersion solution** [p. 5, Eq. (14)]:
  $$\frac{A \cdot C(x, t)}{\Gamma} = \frac{1}{2\sqrt{\pi E t}} \exp\!\left(\frac{-(x - U_m t)^2}{4 E t}\right)$$

### Numerical DTPM & Smooth-Pipe Experimental Constants
- **Wall boundary condition** [p. 5, Figs. 5–6]: Reflection BC ($r' = 2R - r$) enforces zero-flux and preserves near-wall low-velocity retention; random rearrangement under-predicts dispersion.
- **Dimensionless mixing-length / time-step ratio** [p. 6–8, Eq. (16), Figs. 10–11]:
  $$\beta = \frac{(u'_{\text{rms}})_{r=0} \, \Delta t}{d}$$
  DTPM matches Taylor Eq. (1) linearly across $Re = 5\times 10^5, 7.5\times 10^5, 9.4\times 10^5, 1.25\times 10^6$ for **$\beta = 0.040\text{–}0.045$**, optimal **$\beta = 0.043$** [p. 1, 7, 10].
- **Simulated smooth circular cases:**
  - $d = 0.5\text{ m}, U_m = 1.5\text{ m/s}, f = 0.0211, \Delta t = 1\text{ s}$: pulse asymmetry diminishes gradually from $t = 11.16\text{ s}$ ($x \approx 17\text{ m}$) to $55.8\text{ s}$ ($x \approx 84\text{ m}$, $L/d \approx 168$) [p. 6, Fig. 7].
  - $d = 2\text{ m}, U_m = 4\text{ m/s}, Re = 5\times 10^5, f = 0.01315$: $E = 1.45\text{–}2.0\text{ m}^2/\text{s}$ ($\Delta t = 1\text{–}0.5\text{ s}$) [p. 7, Fig. 8].
  - $d = 4\text{ m}, U_m = 5\text{ m/s}, Re = 1.25\times 10^6, f = 0.0112$: $E = 3.0\text{–}4.1\text{ m}^2/\text{s}$ ($\Delta t = 2\text{–}1\text{ s}$) [p. 7, Fig. 9].
- **Lab smooth-pipe CH4 experiment (Widodo [32])** [p. 7–10, Figs. 12–14]:
  - Horizontal smooth pipe: $d = 0.025\text{ m}$, $L = 30\text{ m}$ ($L/d = 1200$), $U_m = 3.87\text{ m/s}$, $Re = 6085$, $\Delta t = 0.0092\text{ s}$; $f = 0.035$ in Fig. 14 caption [p. 10] (Fig. 13 caption prints $f = 0.0211$ [p. 9]).
  - Point source $(x_0=0, r_0=0)$, uniform radial $(0 \le r_0 < R)$, and $x_0 \pm 2d$ all converge to identical BTCs at $L/d = 1200$ [p. 9–10, Fig. 14]. Higher $Re$ failed experimentally due to insufficient IR sensor sampling rate [p. 8].
- **Literature summary (Fig. 1, p. 2):** $E / (U_m d)$ vs $Re \in [10^4, 10^7]$ shows Taylor Eq. (1) with $\pm 10\%$ error bars fits smooth-pipe data (Taylor 1953, Keyes 1955, Sittel et al. 1968, Tichacek et al. 1957), whereas **rough/bent long pipelines (Hull & Kent 1952, Davidson et al. 1955) and underground mine airways (Widodo et al. 2008) exhibit systematically higher $E / (U_m d)$** ($\approx 0.35\text{–}0.7$) than smooth-pipe Taylor theory [p. 2].

---

## 2. `B1_Pastore_2024_Tracer_Dispersion.pdf` (12 pp., *Int. J. Speleology*, 2024, 53(1), 51–62)

**Citation:** Pastore, C., Weber, E., Doumenc, F., Jeannin, P.-Y., & Luetscher, M. (2024). *Dispersion of artificial tracers in ventilated caves.*

### Sites, Instrumentation & Equations
- **Baulmes Mine (Tunnel #10, Switzerland):** Regular artificial tunnel (flat floor, vertical walls, barrel-vaulted ceiling, no side inlets/cavities), $L = 360\text{ m}$, $A_{\text{avg}} = 6.6 \pm 1.4\text{ m}^2$ ($n = 37$ sections), aeraulic diameter $d = 4A/p = 2.6\text{ m}$, $Re \sim 10^5$ ($\nu = 1.43 \times 10^{-5}\text{ m}^2/\text{s}$), estimated wall roughness $\varepsilon = 10\text{–}30\text{ cm}$, Moody Darcy friction factor **$f = 0.06\text{–}0.10$** [p. 3–4, 7, 9].
- **Milandre Cave & Longeaigue Cave:** Natural limestone conduits with chambers, $0.5\text{–}1.1\text{ m}^2$ squeezes, collapses, and air splitting ($53\%$ divergence in Longeaigue between `Lo_239` and `Lo_294`) [p. 3–4, 8].
- **Sensors:** $0.78\text{–}1.00\text{ kg}$ CO2 pulse ($1\text{–}2\text{ min}$ release); Adafruit **SCD-41** I2C CO2 loggers ($\pm 50\text{ ppmv} + 5\%$ reading, overall concentration error $10\text{–}15\%$, logged every $60\text{ s}$ in Baulmes / $20\text{ s}$ in caves); Testo 425 hot-wire anemometer ($\pm 0.03\text{ m/s} + 5\%$, 6-point cross-section average over $30\text{ s}$) [p. 4–5].
- **Governing equations** [p. 5, 9]:
  - Airflow gauging & volume: $Q = m / \int c(t)\,dt$ [Eq. (1)], $U_p = L / t_{\text{peak}}$ [Eq. (2)], $\bar{t} = \int_0^\infty t C Q\,dt / \int_0^\infty C Q\,dt$ [Eq. (3)], $V = Q \bar{t}$ [Eq. (4)], $A = V/L$ [Eq. (5)].
  - 1D ADE & asymptotic BTC [Eqs. (6)–(7)], valid for **$t \gg D/U^2$**:
    $$C(t) = \frac{m}{A \sqrt{4 \pi D t}} \exp\!\left[-\frac{(L - U t)^2}{4 D t}\right]$$
  - Chatwin linear transform [Eqs. (8)–(9)]:
    $$\sqrt{t_i \ln\!\left(\frac{C_{\text{peak}}\sqrt{t_{\text{peak}}}}{C_i\sqrt{t_i}}\right)} = \left|\frac{L}{2\sqrt{D}} - \frac{U}{2\sqrt{D}} t_i\right|$$
  - Taylor prediction [Eqs. (10)–(11)]: $D_T = 5.05 \, d \, U^*$, $U^* = U_p \sqrt{f/8}$.

### Empirical Results: Mine Tunnel vs. Caves vs. Taylor Theory
- **Baulmes Mine (Regular Artificial Conduit) — `Table 1, 2, 3` [p. 6–7, 9]:**
  - $Q_{\text{CO2}}$ vs anemometer $Q_m$: within **$0\%\text{–}5\%$** (`2.3 vs 2.3 m³/s` upward; `3.8 vs 4.0 m³/s` downward) [Table 1].
  - $A_{\text{CO2}}$ vs surveyed $A_{\text{avg}}$: within **`-3% to +3%`** (`1.5%–3.2%`, instrument accuracy $\pm 5\text{–}7\%$) [Table 2, p. 6, 8].
  - Chatwin fit $R^2 \ge 0.97$ (specifically $0.98$ in Baulmes); $(U - U_p)/U_p \le \pm 2\%$; symmetric near-Gaussian BTCs [p. 5, 7].
  - **Measured $D$ vs Taylor $D_T$ (`Table 3`, $d = 2.6\text{ m}$):**
    - Upward (`St_B3`, $L=128\text{ m}, U_p=0.36\text{ m/s}$): $D = 1.39\text{ m}^2/\text{s}$, $D_T = [0.40\text{–}0.51]$, **$D/D_T = 2.7\text{–}3.5$**.
    - Upward (`St_B4`, $L=300\text{ m}, U_p=0.36\text{ m/s}$): $D = 0.83\text{ m}^2/\text{s}$, $D_T = [0.40\text{–}0.51]$, **$D/D_T = 1.6\text{–}2.1$**.
    - Upward (`St_B5`, $L=360\text{ m}, U_p=0.36\text{ m/s}$): $D = 0.87\text{ m}^2/\text{s}$, $D_T = [0.40\text{–}0.51]$, **$D/D_T = 1.7\text{–}2.2$**.
    - Downward (`St_B3`, $L=232\text{ m}, U_p=0.64\text{ m/s}$): $D = 1.98\text{ m}^2/\text{s}$, $D_T = [0.64\text{–}0.82]$, **$D/D_T = 2.4\text{–}3.1$**.
    - Downward (`St_B2`, $L=270\text{ m}, U_p=0.56\text{ m/s}$): $D = 1.71\text{ m}^2/\text{s}$, $D_T = [0.64\text{–}0.82]$, **$D/D_T = 2.1\text{–}2.7$**.
    - Downward (`St_B1`, $L=357\text{ m}, U_p=0.56\text{ m/s}$): $D = 1.30\text{ m}^2/\text{s}$, $D_T = [0.64\text{–}0.82]$, **$D/D_T = 1.6\text{–}2.0$**.
  - **Key Takeaways for Baulmes Mine:**
    1. Even in a straight, cavity-free mine tunnel at $Re \sim 10^5$, real $D$ is **$1.6\text{–}3.5\times$ larger** than Taylor's $D_T$ (beyond $\pm 15\%$ measurement uncertainty), due to non-circular barrel-vault shape and cross-sectional variations [p. 9].
    2. **$D$ decreases systematically with $L$**: assigning a shorter-range $D$ overestimates peak concentrations downstream [p. 7, 9].
- **Kushiro Coal Mine Benchmark (Widiatmojo et al. 2015) [p. 2, 9–10, Fig. 8]:**
  - Fig. 8 [p. 10] plots Kushiro Mine **$D / D_T \approx 12\text{–}13$** (2011 campaign, $Re \sim 1.1\times 10^6$) and **$D / D_T \approx 32\text{–}33$** (1997 campaign, $Re \sim 1.8\times 10^6$). (Text [p. 2] states for Widodo 2008 / Sasaki 2009 / Widiatmojo 2015 that $D / (d U^*)$ was *"between $16.5$ and $65.5$ times higher than Taylor's proportionality coefficient of $5.05$"*.) Enhanced dispersion attributed to **cavities/dead-end mine branches** that trap tracer and release it with delay [p. 9].
- **Natural Caves (`Milandre` & `Longeaigue`) — 1D ADE Failure:**
  - Strong asymmetric BTC tailing at $t^* = t/t_{\text{peak}} = 1.5\text{–}2.5$ [p. 5, Fig. 6]; $Q$ deviations of **$33\%$** (`Mil_20`) and **$+17\%$ to $-47\%$** (`Lo_239` to `Lo_294`, $53\%$ air-splitting leak) [Table 1, p. 6, 8]; $A$ errors of **$-20\%$** (`Mil_90`) and **$+49\%$ to $+74\%$** (`Longeaigue`) [Table 2].
  - 1D ADE **cannot fit BTC tailing**; authors conclude discussing $D$ estimated via Eq. (7) in irregular conduits is **"not meaningful"** [p. 7, 9].

---

## 3. `B1_Niubo_2025.pdf` (11 pp., *Arabian J. Geosciences*, 2025, 18:72)

**Citation:** Niubó, M., de Felipe, J. J., Bascompta, M., Pérez-Ràfols, F., Vives-Costa, J., Sanmiquel, L., & López, J.-A. (2025). *Assessing mine ventilation optimization and friction factor determination for underground mines.*

### Governing Pressure-Drop Equations & System Insights
- **Atkinson square law & friction factor** [p. 3, Eqs. (1)–(2)]:
  $$\Delta p = R Q^2, \qquad \Delta P = K \cdot L \frac{per}{A} v^2 \quad (\text{Pa})$$
  where $K$ is Atkinson's friction factor ($\text{N}\cdot\text{s}^2/\text{m}^4$ or $\text{kg/m}^3$, usually standardized to $\rho = 1.2\text{ kg/m}^3$).
- **Chézy–Darcy / Fanning formulation** [p. 3, Eqs. (3)–(4)]:
  $$\Delta P = f \frac{\rho}{2} L \frac{per}{A} v^2, \qquad f = \frac{2k}{\rho} = \frac{1}{4\left[2\left(\frac{D_h}{e}\right) + 1.14\right]^2}$$
  *(Audit note: Because $D_h = 4A/per$, $f$ in Eq. (3)–(4) is the **Fanning friction factor**, i.e., $f_{\text{Darcy}} = 4 f = 8 k / \rho$; also note the paper's Eq. (4) omitted $\log_{10}$ before $(D_h/e)$ in typesetting.)*
- **Operational & modeling findings:**
  - Mine ventilation reaches up to **60%** of total mine energy cost (Shook et al. 2017) [p. 1].
  - Air density change is negligible up to **$500\text{ m}$ depth** (McPherson 1993) [p. 2].
  - Air resistance survey errors **may exceed $30\%$** due to inaccurate handbook friction factors (Xu et al. 2018); diagonal branches are highly sensitive to resistance changes [p. 2].
  - McElroy (1935) igneous-rock friction factors are **over $100\%$ higher** than modern Mine Ventilation Services (MVS) values [p. 4].
  - **CFD vs Atkinson:** Across `138` circular tunnels (Diego et al. 2011), CFD air losses were **constantly $17\%$ below** traditional calculations; surface roughness details below **$500\text{ mm}$** need not be meshed explicitly [p. 7].
  - **Auxiliary duct diameter:** Increasing duct diameter from `0.6 m` to `0.8 m` cuts fan power by **$74\%$** (Menéndez et al. 2023) [p. 8].
  - **Seasonal roughness drift:** In potash (evaporitic) mines, wall/roof roughness varies annually with outside temperature and humidity (Bascompta et al. 2019) [p. 8].
  - **CFD roughness wall-function limit:** Levin et al. (2014) formula valid for $\alpha > 0.0003$ (real mine workings always $> 0.0006$) [p. 8].

### Empirical Atkinson Friction Factors $k$ ($\text{kg/m}^3 = \text{N}\cdot\text{s}^2/\text{m}^4$) & Derived $f_D = 8k/\rho$ ($\rho = 1.2\text{ kg/m}^3$)

| Excavation / Support Type | Source (`Niubo_2025` Tables 1–12) | Mean $k$ ($\text{kg/m}^3$) | Min–Max $k$ (SD, $n$) | Derived $f_D = 8k/1.2$ | Page |
|---|---|---|---|---|---|
| **Hard Rock** Level drift (bolts/mesh) | Gangal et al. (1985) | `0.01010` | `0.00850–0.01210` (SD `0.00180`, $n=4$) | `0.067` (`0.057–0.081`) | [p. 4, T1] |
| Hard Rock Level drift (bolts/mesh) | McPherson (1993) | `0.01000` | — | `0.067` | [p. 4, T2] |
| Hard Rock Level drift (bolts/mesh) | Prosser & Wallace (1999) | `0.00879` | `0.00468–0.01284` (SD `0.00239`, $n=40$) | `0.059` (`0.031–0.086`) | [p. 5, T3] |
| Hard Rock Level drift (drill/blast, bolts) | Fytas & Gagnon (2008) | `0.00970` | `0.00160–0.02390` (SD `0.00518`, $n=45$) | `0.065` (`0.011–0.159`) | [p. 5, T4] |
| Hard Rock Level drift (bolts/mesh/shotcrete) | Duckworth et al. (2012) | `0.00990` | `0.00390–0.01770` ($n=71$) | `0.066` (`0.026–0.118`) | [p. 5, T5] |
| Hard Rock Small drift (`2×2 m`) | Fytas & Gagnon (2008) | `0.00950` | `0.00200–0.02230` (SD `0.00500`, $n=28$) | `0.063` (`0.013–0.149`) | [p. 5, T4] |
| Hard Rock Ramp / Spiral drift | McPherson / Prosser / Fytas / Duckworth | `0.01120–0.01400` (`0.01870` spiral) | `0.00300–0.02790` | `0.075–0.093` (`0.125` spiral) | [p. 4–5, T2–5] |
| Hard Rock Conveyor drift | McPherson / Prosser / Duckworth | `0.01399–0.01430` | `0.00910–0.01810` | `0.093–0.095` | [p. 4–5, T2,3,5] |
| Hard Rock Alimak raise / Bored raise | McPherson / Prosser / Duckworth / Fytas | `0.01126–0.01320` (Alimak); `0.00410–0.00500` (Bored) | Alimak max `0.03590`; Bored `0.00230–0.00698` | `0.075–0.088` / `0.027–0.033` | [p. 4–5, T2–5] |
| Metal Mine Rectangular irregular drift | Kalenga & Akande (2021) | `0.010390` | SD `0.001140` ($n=32$) | `0.069` | [p. 5] |
| **Soft Rock / Coal** Rect. clean airway | McPherson / Hartman / Prosser / Bascompta | `0.00753–0.0090` | `0.00482–0.01148` | `0.050–0.060` | [p. 5–6, T6–9] |
| Soft Rock / Coal Rect. irregular airway | McPherson / Hartman / Prosser / Bascompta | `0.00762–0.0100` | `0.00566–0.01133` (Potash SD `0.0002`, $n=61$) | `0.051–0.067` | [p. 5–6, T6–9] |
| Soft Rock Conveyor drift | McPherson / Prosser & Wallace | `0.008–0.01058` | `0.00459–0.11` | `0.053–0.071` | [p. 5, T6–7] |
| Soft Rock **Cribbed drift** | McPherson / Prosser & Wallace | `0.06781–0.095` | `0.04522–0.14409` | `0.452–0.633` (max `0.961`) | [p. 5, T6–7] |
| **Longwall Coal** Headgate (roof bolts) | Duckworth & Prosser (1997) | `0.0056` | `0.0036–0.0088` | `0.037` (`0.024–0.059`) | [p. 6, T10] |
| **Longwall Coal** Tailgate (timber support) | Duckworth & Prosser (1997) | `0.1142` | `0.0726–0.1808` | `0.761` (`0.484–1.205`) | [p. 6, T10] |
| Longwall faceline | McPherson (1993) | `0.05` (typical) | `0.035` (good) – `0.065` (rough) | `0.333` (`0.233–0.433`) | [p. 6] |
| **TBM Drift** (bolts & mesh) | McPherson / Hartman / Prosser | `0.0037–0.0050` (`0.00440` meas.) | `0.00341–0.00560` (SD `0.00111`, $n=3$) | `0.025–0.033` (`0.029` meas.) | [p. 6, T11–12] |

---

## 4. `B1_Wang_2025_Dynamic_Multi_Path_Airflow_Ana.pdf` (21 pp., *Processes* 2025, 13, 2214)

**Citation:** Wang, Y., Jia, S., Guo, M., Zhang, Y., & Wang, Y. (2025). *Dynamic Multi-Path Airflow Analysis and Dispersion Coefficient Correction for Enhanced Air Leakage Detection in Complex Mine Ventilation Systems.*

### Equations & Experimental Protocol
- **Mine context:** Ventilation consumes **$30\text{–}50\%$** of mine energy [p. 2]. Conventional tracer methods show **$>30\%$ errors** in multi-entry networks due to static dispersion coefficients and humidity/dust attenuation (which underestimates SF6) [p. 1–2, 5, 18].
- **1D ADE impulse & Chen Kaiyan dispersion model** [p. 8, Eqs. (13)–(14)]:
  $$C(x,t) = \frac{V}{2A\sqrt{\pi E t}} \exp\!\left[-\frac{(x - u t)^2}{4 E t}\right], \qquad E = 65.47 \, u \, r \sqrt{f}$$
  where $r$ is hydraulic radius ($\text{m}$) and $f$ is empirical Atkinson friction coefficient ($\text{kg/m}^3$), with mean $\mu = u t$ and variance $\sigma^2 = 2 E t$.
- **Multi-path network convolution** [p. 8, Eq. (16)]:
  $$C_i = \int_0^t \frac{c_{i-1}(\tau) Q_i}{2 A_i (\pi E_i (t - \tau))^{1/2}} \exp\!\left(-\frac{(L_i - u_i(t - \tau))^2}{4 E_i(t - \tau)}\right) d\tau$$
- **Dynamic correction & arrival time** [p. 16–17, Eqs. (24)–(26)]:
  $$v = \frac{U_c}{U}, \qquad E = k \times E_c, \qquad T_p = \int_0^L \frac{1}{u(x)} dx + \frac{L^2}{2E} \ln\!\left(\frac{C_{\max}}{C_0}\right)$$
  **Wind speed deviation dominates peak timing errors; dispersion coefficient deviation dominates peak amplitudes** [p. 16, 19].
- **Field protocol:** Staggered SF6 releases ($17,657\text{–}21,098\text{ mL}$ at $3\text{–}12\text{ min}$ intervals) across 5 points in an underground coal mine (`MIVENA` 3D model), sampled every **$60\text{ s}$** by **Bruel & Kiaer 1302** at the return shaft portal [p. 9–10].
- **Path topology (Tables 3–8, p. 12–13):**
  - Pt 1: `8` branches, $L = 2059\text{–}3341\text{ m}$, $u = 1.56\text{–}2.04\text{ m/s}$, $T_p = 19.3\text{–}33.7\text{ min}$.
  - Pt 2: `12` branches, $L = 1458\text{–}1872\text{ m}$, $u = 2.08\text{–}3.69\text{ m/s}$, $T_p = 6.6\text{–}14.1\text{ min}$.
  - Pt 3: `12` branches, $L = 1372\text{–}1786\text{ m}$, $u = 2.28\text{–}4.78\text{ m/s}$, $T_p = 4.8\text{–}12.2\text{ min}$.
  - Pt 4: `4` branches, $L = 1251\text{–}1368\text{ m}$, $u = 2.71\text{–}4.96\text{ m/s}$, $T_p = 4.6\text{–}7.7\text{ min}$.
  - Pt 5: `1` single return airway, $L = 632\text{ m}$, $u = 8.10\text{ m/s}$, $T_p = 1.3\text{ min}$.

### Empirical Dispersion Multipliers $k$ & Deviation Classes
- **Dynamic dispersion adjustment factor $k = E / E_c$ (`Table 9`, p. 17):**
  - Pt 5 (single straight main return): **$k = 1.10$** — measured $E = 0.31\text{ m}^2/\text{s}$ vs empirical $E = 0.29\text{ m}^2/\text{s}$ ($6.9\%$ difference) at $Re = 3.2\times 10^5$ [p. 17].
  - Pt 3: **$k = 1.05$**; Pt 2: **$k = 1.10$**.
  - Pt 1 (**local ventilator** on path): **$k = 2.40$** [p. 17].
  - Pt 4 (**cross-section changes & bends**): **$k = 4.00$** [p. 17].
- **Accuracy boost:** Introducing $v$ and $k$ raised simulation–measurement accuracy from **$70\%$ to $>95\%$** ($92\%$ of points in $D_{\text{score}} \in [0, 0.5]$, steady state $>40\text{ min}$ has $D_{\text{score}} < 0.2$) [p. 1, 15–16, 19].
- **Three Deviation Classes [p. 14, 17–18]:**
  1. **Class A ($\Delta T \le 1.5\text{ min}$):** Single-path Pt 5 ($T_p = 1.3\text{ min}$ vs $1.28\text{ min}$, **$98.5\%$ accuracy**).
  2. **Class B ($1.5 < \Delta T \le 4\text{ min}$ or local acceleration):** Path 11 of Pt 2 arrived $0.23\text{ min}$ early ($6.37$ vs $6.6\text{ min}$) due to **Venturi acceleration** in a contracted section.
  3. **Class C ($\Delta T > 4\text{ min}$):** Path 1–2 of Pt 1 experienced abrupt contraction from **$12.3\text{ m}^2$ to $8.7\text{ m}^2$**, triggering **recirculating vortices** that increased residence time by **$23\%$** and delayed the peak by **$7\text{ min}$** ($40.65$ vs $33.5\text{–}33.7\text{ min}$). Delayed peak at $61.65\text{ min}$ identified concealed leakage between Nodes 1 and 4.

---

## 5. `B1_Xu_2025_SF6_Tracer_Diffusion.pdf` (20 pp., *Scientific Reports*, 2025, 15:10880)

**Citation:** Xu, F., Liu, J., Wang, D., & Liu, X. (2025). *Diffusion principles of SF6 tracer gas: constraints on SF6 mixing distance in mine tunnels.*

### Physical Model, Uniformity Criterion & Scaling Laws
- **Model:** RNG $k\text{–}\varepsilon$ CFD ($y^+ \in [60, 300]$, first grid height $0.012\text{ m}$) for a confluence crossing tunnel (`Tunnel 1` pure air + `Tunnel 2` air+SF6 $\to$ `Tunnel 3` length $800\text{ m}$), validated with a `0.3 × 0.3 m` ($35\text{ m}$ long) lab T-duct [p. 5–6, 16].
- **Gas properties ($298.15\text{ K}, 1\text{ atm}$):** $\rho_{\text{air}} = 1.185\text{ kg/m}^3$, $\rho_{\text{SF6}} = 5.97\text{ kg/m}^3$ ($5\times$ air), binary diffusivity $D_{\text{air-SF6}} = 9.281\times 10^{-6}\text{ m}^2/\text{s}$ [p. 6–8]. Cites Ren et al.: **CH4–air mixtures affected by gravity form a bottom-to-top concentration gradient after standing $5\text{ min}$** in a confined space [p. 2].
- **Nikuradse complete-turbulence criterion** [p. 7, Eq. (18)]:
  $$Re > 4160 \left(\frac{L}{2\Delta}\right)^{0.85}$$
  - For $4\text{ m}$ mine tunnel ($\Delta = 0.05\text{ m}$): **$v_{\min} = 0.37\text{ m/s}$** (regulations cited: face $0.25\text{–}4\text{ m/s}$, main $8\text{ m/s}$) [p. 7].
  - For $0.3\text{ m}$ experimental duct ($\Delta = 0.0005\text{ m}$): **$v_{\min} = 6.438\text{ m/s}$** [p. 16].
- **Three mixing stages & uniform threshold** [p. 3–5, Eq. (16)]:
  1. Concentration change (velocity equilibration).
  2. Transverse diffusion: $C_{\min} / C_{\max} < 0.9$ — **1D well-mixed concentration $C_c$ CANNOT be accurately measured by single-point sampling** [p. 4].
  3. Longitudinal dispersion: **$C_{\min} / C_{\max} \ge 0.9$** marks start of valid 1D region ($L_{\text{mix}} =$ sum of stages 1 + 2).
- **Analytical lateral turbulent diffusivity & mixing scaling laws** [p. 16, Eqs. (25)–(29)]:
  $$E_r = 0.038 \, L \sqrt{\alpha} \, v \, Re^{-0.04}, \qquad y \propto L^{1.04} \lg\!\left(\frac{3.7 L}{\Delta}\right)$$
  $$y \propto \begin{cases} v_c^{-0.08}, & 2 < v_c \le 4\text{ m/s} \\ v_c^{-0.04}, & 4 < v_c \le 8\text{ m/s} \end{cases}$$
  **Critical velocity breakdown:** **When wind speed $< 2\text{ m/s}$, turbulence weakens and mixing distance has "no obvious pattern"**, requiring direct case-by-case measurement [p. 16].

### Quantified Mixing Distances ($L_{\text{mix}}$ & $L_{\text{mix}}/D_h$) & Mixing Times
- **Benchmark (`4×4 m` rect, $v_1=v_2=2\text{ m/s} \Rightarrow v_3=4\text{ m/s}$, $90^\circ$, $C_3 = 40\text{ mL/m}^3$, $\Delta = 0.05\text{ m}$):**
  - With gravity ($9.8\text{ m/s}^2$): **$L_{\text{mix}} = 335\text{ m}$ ($L_{\text{mix}}/D_h = 83.75$)** [p. 11, 18].
  - Without gravity ($g = 0$): $318\text{ m}$ ($17\text{ m}$ shorter) [p. 11, 18].
  - **Mixing stabilization time:** Plug-flow transit at $4\text{ m/s}$ is $83.75\text{ s}$ (first trace $>0.01\text{ mL/m}^3$ arrives at $80\text{ s}$), but **$C_{\min}/C_{\max} = 90.12\%$ ($2.59\%$ avg error) takes $165\text{ s}$ ($\approx 2\times$ transit time)**, and $<1\%$ error ($0.94\%$) requires **$180\text{ s}$** ($+15\text{ s}$) [p. 11, 18].
- **Cross-section size & shape (`v_3 = 4 m/s`, `90°`, $C_3 = 40\text{ mL/m}^3$):**
  - Rectangular ($L = 3.1, 3.4, 3.7, 4.0\text{ m}$): **$258, 283, 310, 335\text{ m}$** $\Rightarrow$ **$L_{\text{mix}}/D_h = 83.2\text{–}83.8$** ($+25\text{–}27\text{ m}$ per $+0.3\text{ m}$) [p. 13].
  - Semi-circular arch ($L = 3.1, 3.4, 3.7, 4.0\text{ m}$): **$220, 243, 262, 286\text{ m}$** $\Rightarrow$ **$L_{\text{mix}}/L = 70.8\text{–}71.5$** ($38\text{–}49\text{ m}$ shorter due to curved-roof vortex; reverses top/bottom max-min corners vs rectangular) [p. 11–13].
- **SF6 concentration ($10, 20, 30, 40\text{ mL/m}^3$ in Tunnel 3):** `323, 328, 332, 335 m` [p. 14, 18].
- **Velocity ($v_1=v_2 = 1.0, 1.5, 2.0, 2.5, 3.0, 3.5, 4.0\text{ m/s}$):** `350, 343, 335, 330, 327, 325, 324 m` ($L_{\text{mix}}/D_h = 87.5 \to 81.0$) [p. 14, 18].
- **Junction angle ($30^\circ, 60^\circ, 90^\circ, 120^\circ$):** `388, 361, 335, 315 m` [p. 15, 19].
- **Lab T-duct experiment (`0.3 × 0.3 m`, $35\text{ m}$ long, $\Delta = 0.0005\text{ m}$, $v = 6.5\text{ m/s}$):**
  - Measured **$L_{\text{mix}} = 30.5\text{ m}$ ($L_{\text{mix}}/D_h = 101.7$)** ($\approx 30\text{ m}$ invariant across $5\text{–}15\text{ m/s}$). Scaling via Eq. (26) predicts $331.1\text{ m}$ for the $4\text{ m}$ tunnel vs CFD $335\text{ m}$ [p. 17–18].
  - Intersection vortices rapidly enhance mixing in the **first $7\text{ m}$ ($23.3 \, D_h$)**, then vortex mixing fades and turbulent lateral mixing slows down ($7\text{–}30.5\text{ m}$) [p. 17].

---

## 6. `B1_Coal_Heading_Vent_2024.pdf` (17 pp., *Int. J. Coal Sci. & Technol.*, 2024, 11:13)

**Citation:** Zheng, H., Jiang, B., Wang, H., & Zheng, Y. (2024). *Experimental and numerical simulation study on forced ventilation and dust removal of coal mine heading surface.*

### Heading Prototype, Similarity Rig & Forced-Jet Rules
- **Prototype (Hongliulin 25212 roadhead):** $4\text{ m} \times 4\text{ m}$, $1000\text{ mm}$ anti-static press-in duct on top-right, $2 \times 55\text{ kW}$ FBD fans ($680\text{–}880\text{ m}^3/\text{min}$); fan delivers $975\text{ m}^3/\text{min}$ but face receives max $412\text{ m}^3/\text{min}$ (high duct leakage over up to $3200\text{ m}$ supply) [p. 2].
- **1:2 Similarity Testbed & CFD:** $2\text{ m} \times 2\text{ m} \times 9\text{ m}$ roadway, $0.4\text{ m}$ duct, $15\text{ kW}$ VFD fan, $3 \times 1.3 \times 1\text{ m}$ roadheader inside heading; `k-ε` CFD ($20\text{ m/s}$ inlet velocity, $3.07\%$ turbulent intensity, $D_h = 1\text{ m}$), validated within **`6.5%–12.9%` error** across test points [p. 1–2, 6–7, 10, 16].
- **Effective jet range constraint** [p. 2, Eq. (1)]:
  $$L_s \le 1.5 \sqrt{S} \quad (\le 3\text{ m for } S = 4\text{ m}^2)$$

### Velocity Profiles, Zones & Transient Stabilization
- **Three Airflow Zones:** (I) **Jet zone** (duct outlet to face), (II) **Reflux / backflow zone** (confined return flow), (III) **Vortex zone** (low-speed rotational shear eddies at jet/return boundary; two distinct eddies form in front of the roadheader) [p. 1, 10–12].
- **Breathing-zone axial velocity profile (Fig. 8, p. 6):** peaks at $0.08\text{ m}$ from face (`0.66–0.71 m/s`), drops sharply to a valley at $0.315\text{ m}$ (`0.10–0.14 m/s`), fluctuates chaotically across $0.3\text{–}1.3\text{ m}$ due to equipment eddies, then decays monotonically beyond $2.76\text{ m}$ [p. 6].
- **Transient stabilization time ($V = 2\text{ m/s}, L_s = 1.8\text{ m}$):**
  - $t = 10\text{ s}$: jet & opposite-side reflux form (disorderly).
  - $t = 40\text{ s}$: duct-side return forms.
  - $t = 50\text{ s}$: jet & return clear; vortex still weak.
  - **$t = 60\text{ s}$**: all 3 zones AND pollutant concentration field reach steady state [p. 11–12].
- **Unilateral accumulation & optimal velocity:** Pollutant accumulates strongly on the wall **away from the air duct** (return/low-pressure side) and behind roadheader obstructions; optimal $V = 2\text{ m/s}, L_s = 1.8\text{ m}$ gave `~30 mg/m³` vs `510 mg/m³` at $L_s = 1\text{ m}$ (premature backflow) and `130 mg/m³` at $V = 3\text{ m/s}, L_s = 2.2\text{ m}$ (resistance + floor re-suspension above $2\text{ m/s}$ for $L > 1.4\text{ m}$) [p. 7–10, 13–14].

---

## 7. `W7_Taylor_dispersion.md` (`en.wikipedia.org`, 1,447 words)

- **Laminar Taylor–Aris dispersion (Poiseuille pipe radius $a$, mean velocity $\bar{w}$, diffusivity $D$):**
  $$D_{\text{eff}} = D \left(1 + \frac{a^2 \bar{w}^2}{48 D^2}\right) = D \left(1 + \frac{Pe^2}{48}\right), \qquad Pe = \frac{a \bar{w}}{D}$$
- **Radial homogenization validity limits:**
  $$t' \gg \frac{a^2}{D}, \qquad L \gg \frac{a^2 \bar{w}}{D} = a \cdot Pe$$
  At shorter times/distances, $c'$ is **not** $\ll \bar{c}$ (significant radial concentration non-uniformity persists).
- **Non-circular geometry sensitivity:** Dispersion between two infinite flat plates vs. an infinitely thin rectangular channel differs by approximately **$8.75\times$** due to thin-sidewall shear boundary layers.

---

## 8. `W7_Underground_mine_ventilation.md` (`en.wikipedia.org`, 748 words)

- **Power share:** Fan electricity accounts for **$\sim 1/3$ ($\approx 33\%$)** of a typical underground mine's total electrical power cost.
- **Auxiliary ventilation rules:** Forcing vs. exhausting mode; must prevent return air from recirculating into intake; ***"Auxiliary ventilation must not be used in underground mining operations where mine gases are present. Vortex ducts are used to mix methane concentrations into the air stream, particularly in mechanized drivage operations."***
- **Statutory Gas, Airflow & Thermal Limits (incl. Indian CMR 153-2-(i)(2017)):**
  - **O2:** $\ge 19\%$; **CO2:** $\le 0.5\%$.
  - **Inflammable gas (CH4):** $\le 0.75\%$ in general body of return air of any ventilating district; $\le 1.25\%$ in any place in the mine.
  - **Indian CMR 153-2-(i)(2017):** Minimum airflow along the last ventilation connection of every ventilating district = **$\max\!\left(6\text{ m}^3/\text{min per person on largest shift},\; 2.5\text{ m}^3/\text{min per daily ton output}\right)$**.
  - **Wet-bulb temperature & velocity:** $T_{wb} \le 33.5\,^\circ\text{C}$; where $T_{wb} > 30.5\,^\circ\text{C}$, air current velocity must be **$\ge 1\text{ m/s}$**.
