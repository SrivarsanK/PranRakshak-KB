---
type: research
project: "PranRakshak"
section: "04-Research"
sectionId: "SEC-05"
status: active
date: "2026-12-09"
topic: "Sparse roadway inversion, Bayesian/MCMC/Transformer STE error bounds, cotree flow observability, and Stage B mathematical gates from B2 papers."
papers_read: 8
articles_read: 0
updatedAt: "2026-12-09T16:10:00+05:30"
tags:
  - research
  - deep-extraction
  - d2
  - project/pranrakshak
  - sec-05
---

> [!info] Navigation · **PranRakshak Deep Research Extractions**
> [[INDEX|🏠 Home]] · [[04-Research/_MOC|← 04 Research Hub]] · [[04-Research/Deep-Research-Empirical-Synthesis-And-Audit|Synthesis & Audit →]] · [[04-Research/papers/CATALOG|📄 PDF Catalog]] · [[04-Research/web-corpus/CATALOG|🌐 Web Catalog]]

# Deep Extraction D2 — Inverse Gas Source-Term Estimation & Localization Math

> **Coverage:** `8` Full-Text PDFs · `0` Web Articles (`D2_Inverse_STE_Localization`)

---

## Empirical Constants & Quantitative Findings

| Study | Inverse Method & Forward Model | Domain / Flow Scale | Sensors Used | Distance / Support Error | Release Rate `Q` Error | Compute / Sampling Time | Key Failure Modes & Caveats |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`B2_Mine_Roadway_Inversion_2026.pdf`** (Wang et al. 2026) | Projected FISTA: LASSO, Post-LASSO NNLS, EN (`ρ=0.98`), Post-EN NNLS on OpenFOAM 2D RANS `k-ε` (`Sc_t=0.7`) matrix `y = A x` `[pp. 5, 9–12]` | `70 × 4 m` single; `70 × 4 m` + `30 m` branches; `u = 0.5 m/s` `[pp. 5–8]` | `28`, `52`, `56`, `104` virtual grid sensors `[Table 5, p. 13]` | `F1=1.00` (1-src, 0% noise); drops to `F1=0.400` (branch, 5% noise) & `F1=0.545` (3-src, 104s, 5%) `[Tables 10–11]` | `E_x,L2 < 0.001` (noiseless 1-src); `0.511` (branch, 5%); `0.708` (3-src, 52s, 5%); LASSO up to `1.000` downstream `[Tables 10–11]` | Forward CFD `2100 s` pseudo-time (`~10.5k` iters); `80` `λ` × 3-fold CV offline/fast FISTA `[pp. 6, 11]` | Inverse crime (same `A`), `κ(A) = 1.22×10^3..4.24×10^9`, `7–15%` grid error, 2D omits vertical CH4 stratification & 3D junctions `[pp. 7–8, 17, 37–39]` |
| **`B2_Xie_2026_Methane_STE_Review.pdf`** (Xie et al. 2026) | Continuous point-sensor STE review: Bayes (MCMC/SMC/DEMC), adjoint `c = A q`, LES+ANN surrogates `[pp. 3–4, 8–15]` | Oil/gas sites, multi-source industrial facilities (`RMOTC` Travis `[25]`) `[pp. 2, 9]` | Sparse static point arrays (`m=4` RMOTC `[25]`; `21` `[71]`) `[pp. 6–10]` | Field detection prob `30%–90%` (`[33, 34]`); RMOTC 4-sensor ANN error margin `11%` (`[25]`) `[pp. 2, 10]` | Single-blind field `Q` error `-40%` to `+90%` (`[33, 34]`) `[p. 2]` | Gradient real-time (local minima); SMC/DEMC slower; wavelet cuts LES data `10^2×` `[pp. 9–12]` | MOS `TGS 2611-E00` `±1..31 ppm` & drift `[pp. 5–6]`; near-weak vs far-strong `Q`-`x` non-identifiability (`[116]`) & collinearity `[pp. 11, 13]` |
| **`B2_Hutchinson_2017_STE_Review.pdf`** (Hutchinson et al. 2017) | Atmospheric STE review (29 studies): LS, GA, BFGS+SCIPUFF, SMC/ABC-SMC, binary/puff `[pp. 3–12]` | Wind tunnels, Chalk River (`133Xe`), FFT07 field trial `[pp. 5–10]` | `~9` (`[23, 43]`), `64` (`8×8` `[57]`), `3` (`[91, 92]`), `1`+UAV (`[152]`) `[pp. 5–15]` | Sharp degradation `< 8×8` grid `[57]` or when gradients flatten `[24]`; bimodal wake posteriors `[46]` `[pp. 6, 9]` | FFT07 (8 algos `[30]`): only a few within **10×** factor of true `Q`; binary sensors only get `q/C_thresh` `[pp. 7, 10]` | Online real-time (LS) to costly CFD-MCMC (requires static or dynamic temporal models) `[pp. 12, 17]` | Fails at `SNR <= 1` `[57]`; omitting null readings `[24]` or model-error scaling `[91, 92]` breaks coverage `[pp. 3–11]` |
| **`B2_Transformer_Gas_Loc_2024.pdf`** (Son et al. 2024) | Recursive reverse-time Conv2D Transformer (10 frames → roll back 5 steps to `t_0`, argmax) `[pp. 4–6]` | Normalized `40 × 40` 2D grid; Fick's law & NBC_RAMS (`1–7 m/s` wind) `[pp. 4–8]` | Full `40 × 40` (`1600`-pixel dense map) `[pp. 1, 5]` | Mean `1.5617` cells (`3.90%`) Fick; `1.6575` cells (`4.14%`) NBC_RAMS (`46% <= 1 cell`) `[Tables 1–2]` | **None** (normalized `[0, 1]` inputs, `Q` unestimated) `[p. 6]` | Trained 3 epochs on 12k sims; fast recursive inference (5 rollbacks, 2/3-min steps) `[pp. 5–8]` | Needs full dense `1600`-pixel concentration image; accuracy drops under fluctuating winds & 3D mismatch `[pp. 1, 8]` |
| **`B2_Liu_2022_Efficient_Graphical_Algorithm_.pdf`** (Liu et al. 2022) | Spanning tree + mandatory-return cotree + IBFS cut-set matrix `S Q = Q_t` Gaussian elimination `[pp. 6–9, 13–15]` | Jinmei mine (`100` tunnels, `71` nodes, `3` fans); Chinese mines up to `2,061` tunnels `[pp. 2, 10–13]` | Exact topological min: `n - m + k - 1` (`33` sensors / `100` tunnels = `33%`; `<30%` for `>150` tunnels) `[pp. 3–4, 10, 15]` | **Zero structural error** vs MVSS (`Table 4`, incl. reverse branches `-3.84`, `-1.89`) `[pp. 10–13]` | **Flow only** (reconstructs air volume `Q_j`, NOT gas source `Q`) `[p. 16]` | Instant linear elimination (`S_{m×n} Q = Q_t`) `[pp. 6–8]` | Strictly fails if sensors `< n - m + k - 1` (blind branches); avoid low-speed cotrees; **not for gas sensors** `[pp. 13, 15–16]` |
| **`B2_MultiSensor_Gas_STE_2022.pdf`** (Lang et al. 2022) | Offline K-means + SVD + QRDP + CMA-ES; online linear superposition `Q = Q* (\bar{C}* \bar{C}*^T)^{-1} \bar{C}* C` `[pp. 4–10]` | `500 × 5000 × 100 m` domain, 2 sources (`A:(0,0,0), B:(0,50,0)`), `v = 3 m/s` `[pp. 11–13]` | `N = 10` (baseline) and `N = 4` (reduced) downwind sensors (`x = 490 m`) `[pp. 11–16]` | `N=10`: `5.20 m` (`A`, `1.06%`), `2.97 m` (`B`, `0.61%`); `N=4`: `8.60 m` (`A`), `2.74 m` (`B`) `[Tables 5, 7]` | `N=10`: `+0.4..+3.1%` dominant, **`+164.8%`** weak co-source; `N=4`: up to **`+347.6%`** on minor source `[Tables 5, 7]` | Offline training; **real-time** online matrix projection (vs hours–days conventional ATD) `[p. 4]` | Requires steady known meteorology, `N >= \bar{S}` covering sensors, and `M = 1600` offline database `[pp. 4–5, 11]` |
| **`B2_Rahbar_2019.pdf`** (Rahbar et al. 2019) | Single mobile robot MH-MCMC + pseudo-Gaussian plume + POMDP (`V_KLD + V_source`); global vs `2×2 m^2` local `[pp. 5–14]` | `20 × 4 m^2` sim (`0.2 m/s`); `18 × 4 × 1.9 m^3` wind tunnel (`0.6–1.0 m/s`) `[pp. 14–19]` | `1` mobile robot (`MiCS-5521` MOX + anemometer) `[pp. 14–15]` | High wind (`1.0 m/s`): `0.25 m` (`1.4%`) local, `< 1.2 m` (`6.7%`) global; **Low wind (`0.6 / 0.2 m/s`): `11 m` / `16–19 m` failure** `[Figs. 10, 14]` | **Unreported** ("not of primary interest") `[p. 11]` | Stops **`5 s @ 10 Hz`** (`50` samples/pt); `~25–60` iters (`~80–300 m` travel) `[pp. 5, 14–19]` | Total failure at low wind (`0.2–0.6 m/s`) due to flat concentration gradient & memoryless local resets `[pp. 17–19]` |
| **`B2_Gas_Pipeline_Leak_Loc_2012.pdf`** (Wan et al. 2012) | Level-5 `db` wavelet + 3 RBF-SVMs + credibility Dempster–Shafer + pairwise acoustic TDOA weighted average `[pp. 5–16]` | `25 m` steel pipe (`OD 160 mm`, `6 mm` wall, `0.2 MPa`), leak @ `12 m`, `α = 4870 m/s` `[pp. 15–16, 22]` | `5` acoustic sensors at `0, 5, 10, 15, 20 m` (`f_s = 1 MHz`, `2048` samples) `[pp. 15–16]` | Individual TDOA pairs: `0.33–0.57 m` (`2.75–4.75%`); Fused: **`0.21 m` (`1.75%` of `12 m`, `0.84%` of `25 m`)** `[Table 4]` | Acoustic leak-class D-S (`0.4638` belief vs `0.23–0.34`, ignorance `Θ = 0.0044`); no mass `Q` `[Tables 2–3]` | Online D-S + cross-correlation on `2048`-pt @ `1 MHz` windows `[p. 16]` | Pipe-wall structural stress wave (`4870 m/s`), **NOT gas flow**; 1D straight pipe only, untested on bends/branches `[p. 23]` |

---

## Specification Audit Against PRAN RAKSHAK Baseline

# PranRakshak Baseline Spec Audit (`D2_Inverse_STE_Localization`)

Strict verification against the 8 read STE/inversion/ventilation-graph papers (`[Filename.pdf, p. X]`) plus exact mathematical analysis of the baseline equations.

---

## (a) Priors CONFIRMED by Evidence

1. **Active VoD Flow Step (`u1 -> u2 > u1`) & Unbranched 1D `[Node A, Node B]` Bracketing Resolve Steady-State Non-Identifiability**:
   - Passive steady-state point-sensor STE exhibits fundamental `Q`-vs-`x_s` non-identifiability: `[B2_Xie_2026_Methane_STE_Review.pdf, p. 13]` explicitly documents that *"near-field weak sources and far-field strong sources may produce indistinguishable concentration responses"* (`[116]`), alongside collinear plume ambiguity `[pp. 11, 13]` and single-blind continuous-monitoring `Q` errors of `-40%` to `+90%` `[p. 2]`.
   - Across 8 field STE algorithms on FFT07, `[B2_Hutchinson_2017_STE_Review.pdf, p. 10]` (`[30]`) reports that few algorithms consistently recover `Q` even within a **factor of 10 (10× error)**, and specifically recommends using **temporal plume dynamics** `[p. 17]` rather than static snapshots.
   - Binary/single-threshold detection (`Stage A` alone) cannot isolate `Q`, recovering only normalized `q / C_thresh` `[B2_Hutchinson_2017_STE_Review.pdf, pp. 9–10]`. Modulating airflow (`u1 -> u2`) breaks steady-state coupling by inducing an observable mass-dilution transient whose arrival integral encodes distance independently of absolute amplitude `Q`.
2. **Minimum Wind/Airflow Speed Floor Justification**:
   - `[B2_Rahbar_2019.pdf, p. 17, Fig. 14]` proves that low airflow (`0.2 m/s` simulation, `0.6 m/s` wind tunnel) causes median localization errors to collapse to `11 m / 18 m` and `16–19 m / 20 m` (complete failure), vs `0.25 m` (`1.4%`) at `1.0 m/s`. `[B2_Liu_2022_Efficient_Graphical_Algorithm_.pdf, p. 13]` independently instructs keeping low-velocity branches out of cotree placement to preserve measurement SNR. Thus PranRakshak's active step `u2 > u1` and sub-`0.4 m/s` thermal-bridge awareness are physically necessary.
3. **Bracketing via Upstream Null Sensor `Node A` + Downwind `Node B` + Optional `Node C` Calibration**:
   - `[B2_Hutchinson_2017_STE_Review.pdf, pp. 3, 5, 11]` (`[24]`) demonstrates that **null (zero) sensor readings** are crucial to bound the upwind search domain.
   - `[B2_Mine_Roadway_Inversion_2026.pdf, pp. 17, 29–35, Table 6]` proves that placing sensors at key downwind and branch positions slashes true-support condition number `κ(A_S*)` by **~237×** (`7588.35 → 32.00` at 104 sensors, `32.08` with retrospective 52 key-region sensors) and eliminates distal blind zones (`a_min` rises `1.20×10^-3 → 0.341`).
   - `[B2_Gas_Pipeline_Leak_Loc_2012.pdf, pp. 21–23, Table 4]` confirms multi-node inverse-distance / credibility fusion cuts unbranched 1D localization error from `0.33–0.57 m` (single pairs) down to `0.21 m` (`1.75%` of `12 m`).
4. **Why Dense Grid Methods (`10–1600` sensors) Are Avoided**:
   - Dense-field NN/CFD approaches either require an unobservable `40 × 40` (`1600`-pixel) Concentration image (`[B2_Transformer_Gas_Loc_2024.pdf, pp. 1, 5]`), `>= 9..64` crosswind/downwind sensors (`[B2_Hutchinson_2017_STE_Review.pdf, pp. 5–6, 9]`), or `N = 10` downwind sensors where minor co-source `Q` error still reaches `+164.8%` (`+347.6%` at `N = 4`) (`[B2_MultiSensor_Gas_STE_2022.pdf, Tables 5 & 7]`). Fixed inter-node `15–50 m` bracketing (`1.8 m` bench) bypasses crosswind spread uncertainty inside an unbranched duct.

---

## (b) Parameters & Assumptions Needing REFINEMENT or CORRECTION

### 1. Stage B Formula Bias: `t_50` vs Centroid `t_mean` & Low-Peclet Dispersion Skew
- **Current Baseline**: Integrates displacement strictly to midpoint normalized drop `C_tilde(t_50) = 0.5`: `d_adv = α_v ∫_{t_flow}^{t_50} |u_B(τ)| dτ`, assuming `x_s = L - d_adv` (for node spacing `L`) aligns cleanly with midpoint arrival before Taylor slope `S_50 = |dC_tilde/dt|_{t_50}` MAP fusion.
- **Mathematical Critique**:
  - Under 1D advection–dispersion (`∂C/∂t + u ∂C/∂x = D_x ∂^2C/∂x^2`), continuous leak dilution from steady concentration `C_1 = Q / (u_1 A_c)` to `C_2 = Q / (u_2 A_c)` produces a **positively skewed (right-tailed)** washout breakthrough curve parameterized by local Peclet number `Pe = u_2 (L - x_s) / D_x`.
  - In exact advection–dispersion theory, the **median arrival time `t_50` strictly precedes the true advective transit time (and first temporal moment `t_mean`)** whenever longitudinal dispersion is non-negligible (moderate/low `Pe`, which occurs in both the short `L = 1.8 m` Ø150 mm PVC benchtop rig if `u_2` is low and in rough rock mines with high `D_x`). Specifically, approximating the inverse-Gaussian / erfc washout shift shows `t_50` leads `t_adv = (L - x_s) / u_2` by `O(D_x / u_2^2)` — meaning **`I_50` systematically underestimates `(L - x_s)` and biases `x_s` too close to Node B** unless `d_adv` is explicitly Peclet-corrected inside the 1D Finite-Volume Digital Clone rather than inverted via linear plug-flow `x_s = L - α_v I_50`.
  - Additionally, the **peak derivative time `t_peak_slope`** (`max |dC_tilde/dt|`) leads `t_50`, whereas `t_mean = ∫_0^∞ C_tilde(t) dt` (for step dilution `1 → 0`) matches true mean washout residence `(L - x_s)/u_2 + τ_flow_ramp` independently of symmetric vs skewed dispersion tails, provided baseline `C_2` has stabilized and SNR is adequate.
- **Refinement**: Keep `C_tilde(t_50)` as a fast online trigger on the ESP32-C3, **but compute final `x_s` on the RPi 4 by likelihood/MAP matching against the 1D FVM ADE forward model** (which inherently models dispersive skew, finite fan ramp `u(t)`, and finite pipe Peclet effects), rather than closed-form `L - α_v I_50`.

### 2. Unsteady `Q(t)` Failure Mode
- **Vulnerability**: Normalized progress `C_tilde(t) = (C_hat(t) - C_2) / (C_1 - C_2)` implicitly assumes constant source strength `Q(t) = Q_0` across the entire pre-step equilibrium, `25–60 s` VoD step, and post-step tail `C_2`.
  - `[B2_Hutchinson_2017_STE_Review.pdf, p. 12 Table 3]` explicitly highlights release-type variability and finite duration as key STE failure modes (`[39]` dynamic puff cannot separate `M`, `Δt`, and `U`, `[p. 7]`).
  - If `Q(t)` rises during `[t_flow, t_50]`, `C_hat` dips less or even climbs, artificially delaying or preventing `C_tilde = 0.5` (`x_s` falsely pushed upstream toward Node A or unlocalizable). Conversely, if a transient pocket depletes (`Q(t) → 0`), `C_hat` plunges faster than step dilution alone, making `t_50` arrive early (`x_s` falsely pulled next to Node B) and inflating apparent `S_50`.
- **Refinement**: Compute upstream/downwind mass-balance conservation ratio `R_Q = (u_2 * C_2_hat) / (u_1 * C_1_hat)` (after removing Node A baseline `C_A`), since steady `Q` requires `u_1 C_1 = u_2 C_2`, i.e., `R_Q ≈ 1.0`. Gate Stage B inversion on `|R_Q - 1| <= ε_Q`.

### 3. Derivative Deconvolution Explosion (`C_hat = C_bar + τ_s dC_bar/dt`) & Low SNR `(C_1 - C_2) / σ`
- **Quantified Vulnerability**:
  - Sampling `@ 10 Hz` (`Δt = 0.1 s`), raw finite-difference differentiation has a worst-case discrete noise multiplier of `2 / Δt = 20 s^-1` (or `10 s^-1` for central difference). Multiplying by sensor time constant `τ_s` (e.g., `5–15 s` for diffusion-capped electrochemical/MOS sensors) amplifies raw sample noise `σ_meas` by **`τ_s / Δt ≈ 50× to 150×`**!
  - `[B2_Xie_2026_Methane_STE_Review.pdf, Table 1 p. 5 & pp. 5–6]` shows `Figaro TGS 2611-E00` has only `1 ppm` resolution and `±1 ppm` (`< 28 ppm`) to `±31 ppm` (`< 1000 ppm`) precision plus uncompensated drift; `[B2_Allen & Haupt [57] in Hutchinson 2017, p. 6]` shows STE fails completely once noise approaches signal (`SNR <= 1`); `[B2_MultiSensor_Gas_STE_2022.pdf, Table 5]` shows `±5%` concentration noise alone creates `+164.8%` `Q` error on minor sources; and `[B2_Mine_Roadway_Inversion_2026.pdf, Table 11]` shows `5%` noise drops sparse branch `F1` from `1.000` to `0.400` (`E_x,L2 = 0.511`).
  - Crucially, `SNR_step = |C_1 - C_2| / σ_C = [Q / (A_c u_1)] (1 - u_1/u_2) / σ_C`. Both **`S_50 = |dC_tilde/dt|`** and **`t_50`** collapse under low `SNR_step`: zero-crossings of `C_tilde - 0.5` trigger early on noise spikes!
- **Refinement**: Replace bare finite-difference `dC_bar/dt` with a zero-phase smoothed derivative (Savitzky–Golay polynomial filter or causal 2nd-order Butterworth + Tikhonov / level-5 wavelet denoising per `[B2_Gas_Pipeline_Leak_Loc_2012.pdf, p. 8]`), AND enforce explicit pre-inversion `SNR_step` & `σ_D + σ_M` weighting (proven essential in `[B2_Rahbar_2019.pdf, pp. 11–14]` and `[B2_Hutchinson_2017_STE_Review.pdf, p. 9]` citing `[91, 92]`).

### 4. Critical Architecture Gap: Single 11-Byte BLE Mesh PDU (`disp_cm uint16`) Starves RPi 4 MAP Fusion
- **Inconsistency**: Baseline Spec says Node B integrates `I_50` and *"sends ONE 11-byte unsegmented BLE Mesh PDU (3B Vendor Opcode + 8B params incl. disp_cm uint16). RPi 4 fuses flush integral (d_adv = α_v * I_50) with Taylor dispersion slope S_50 = |dC_tilde/dt|_{t_50}"*.
- **Correction**: If Node B only transmits `disp_cm` (2 bytes of the 8-byte parameter block), RPi 4 **cannot compute `S_50`, `SNR_step`, `C_1/C_2` mass consistency, or confidence gating** unless those remaining 6 parameter bytes explicitly pack them!
- **Concrete 8-Byte Parameter Packing Fix (fitting inside 1 single 11B unsegmented BLE Mesh PDU)**:
  - Bytes `0–1` (`uint16`): `disp_cm` (`I_50` in cm, `0–655.35 m`, `1 cm` res)
  - Bytes `2–3` (`uint16`): `S50_mHz` (`|dC_tilde/dt|_{t_50}` scaled ×1000, `0–65.535 s^-1`)
  - Byte `4` (`uint8`): `snr_step_x4` (`|C_1 - C_2|/σ_C` in `0.25` steps, range `0–63.75`)
  - Byte `5` (`uint8`): `q_ratio_x50` (`(u_2 C_2)/(u_1 C_1)` around `1.0`, `0.02` steps, `0–5.10`)
  - Byte `6` (`uint8`): `t_rise_ds` (10%→90% or 20%→80% transition width in `0.2 s` steps as non-parametric skewness/variance check against `S_50`)
  - Byte `7` (`uint8`): `flags_conf` (bitfield: steady-state lock, monotonic-drop check, `u_B > u_min`, Pitot saturation, `Node A` clean null, deconvolved peak bounce).

### 5. Flow Profile Factor `α_v`, Wall Friction `f`, and Forward Dispersion Model Error
- **Evidence**:
  - `[B2_Liu_2022_Efficient_Graphical_Algorithm_.pdf, p. 2]` (citing Hu 2021 `[10]`) confirms mine tunnel wall roughness causes significant cross-sectional velocity distortion (`u_local != u_mean`), meaning a Pitot tube at the tunnel roof or wall does NOT measure bulk cross-sectional velocity without an empirically calibrated `α_v(Re)` profile factor (`α_v != 1`, especially between Ø150 mm smooth PVC duct `Re` and rough rock mine cross-section!).
  - `[B2_Mine_Roadway_Inversion_2026.pdf, pp. 5–8]` shows real NIOSH mine gallery validation of RANS `k–ε` (`Sc_t = 0.7`) already carries `NMSE = 0.178`, `RMSE = 0.201`, `FAC2 = 0.833`, and `7.04%–15.41%` mesh discretization uncertainty; 2D simplification also misses vertical CH4 buoyancy/roof stratification and 3D junction vortices `[pp. 7–8, 39]`.
  - Therefore RPi 4 MAP fusion **must include explicit forward-model variance `σ_M^2`** alongside sensor noise variance `σ_D^2` in its posterior weighting (`[B2_Xie_2026_Methane_STE_Review.pdf, p. 11 Eqs. 5–6]`; `[B2_Hutchinson_2017_STE_Review.pdf, p. 9]` citing `[91, 92]`; `[B2_Rahbar_2019.pdf, pp. 11–14]`).

### 6. Branched Mine Topology & Cotree Airflow Coverage
- **Critique**: `[B2_Gas_Pipeline_Leak_Loc_2012.pdf, p. 23]` expressly warns 1D linear transit localization breaks down on bends and branches; `[B2_Mine_Roadway_Inversion_2026.pdf, Table 11]` proves branched geometries suffer sharp accuracy collapse under `5%` noise (`F1 = 0.400`).
- **Correction via `[B2_Liu_2022_Efficient_Graphical_Algorithm_.pdf, pp. 3–4, 9, 13–16]`**: For any branched segment between Node A and Node B with `m` junctions, `n` branches, and `k` inlets/outlets, mass conservation leaves strictly `n - m + k - 1` degrees of freedom. You **must monitor every cotree branch** (prioritizing return airways per `GB/T51272-2018` / `AQ2031-2011`, excluding dead/low-speed branches from cotrees where possible) using airspeed sensors (`n - m + k - 1` minimum). Gas sensors alone cannot resolve flow splits `[p. 16]`. If a junction/crosscut sits unmonitored inside `[A, B]`, `C_2` undergoes unknown branch dilution and `u_B(t) != u_leak(t)`, breaking `d_adv = α_v I_50`.

---

## (c) Concrete Mathematical Confidence Gates for Stage B MAP Fusion

Before fusing `(d_adv, S_50)` into a deterministic coordinate `x_s`, RPi 4 / Node B should evaluate 5 quantitative gates (returning an explicit **segment-only bracket `[A, B]`** or **low-confidence interval** rather than a hallucinated meter-level pinpoint whenever any gate trips):

1. **Step-Amplitude SNR Gate**:
   $$\text{SNR}_{\text{step}} = \frac{|\hat{C}_1 - \hat{C}_2|}{\hat{\sigma}_C \sqrt{2 / N_{\text{win}}}} \ge 4.0 \quad \text{(hard floor } > 1.0 \text{ per [Hutchinson 2017, p. 6])}$$
   where $\hat{\sigma}_C$ is pre-step equilibrium RMS noise over baseline window $N_{\text{win}}$. If violated, set $\sigma_{I_{50}}, \sigma_{S_{50}} \to \infty$ (drop Stage B point estimate; report Stage A segment `[A, B]` only).
2. **Steady-Leak Mass-Balance Conservation Gate (Guards Against Unsteady `Q(t)`)**:
   $$R_Q = \frac{\bar{u}_2 (\hat{C}_2 - C_{A,2})}{\bar{u}_1 (\hat{C}_1 - C_{A,1})}, \qquad |R_Q - 1| \le 0.25$$
   If $|R_Q - 1| > 0.25$, leak emission $Q(t)$ shifted mid-interrogation (or upstream leak/branch dilution corrupted the step). Reject `I_50` inversion or expand credible interval to full `[A, B]`.
3. **Advective-Dispersive Consistency & Peclet Gate (Catches Skew, Fan Ramp Failure & Deconvolution Ringing)**:
   Check dimensionless Peclet bound and agreement between integral-derived $\hat{x}_I$ and slope-derived $\hat{x}_S$:
   $$\widehat{\text{Pe}} = \frac{\bar{u}_2 \hat{d}_{\text{adv}}}{D_x(\bar{u}_2)}, \qquad z_{\text{diff}} = \frac{|\hat{x}_I - \hat{x}_S|}{\sqrt{\sigma_{x,I}^2 + \sigma_{x,S}^2 + \sigma_M^2}} \le 2.5$$
   When $z_{\text{diff}} > 2.5$ (conflicting evidence, akin to Dempster–Shafer high-conflict states in `[Gas Pipeline 2012]`) or $\widehat{\text{Pe}} < 2$, inflate posterior variance (report wide Bayesian interval; do not snap to MAP).
4. **Monotonicity & Null-Upstream Sanity Gate**:
   Verify $\hat{C}(t)$ has zero overshoot outside noise band during $[t_{\text{flow}}, t_{90}]$ (catches derivative bounce from $\tau_s d\bar{C}/dt$) and confirm upstream `Node A` reads baseline (`C_A` flat / sub-threshold per null-reading constraint in `[Hutchinson 2017, pp. 3, 5, 11]`).
5. **Velocity-Floor Gate**:
   Require $u_1 \ge u_{\min}$ (`0.4 m/s` Pitot floor; avoid `< 0.6 m/s` stagnant failure regime per `[Rahbar 2019, p. 17]`) and measurable step contrast $u_2 / u_1 \ge 1.4$ so $(1 - u_1/u_2) \ge 0.29$.

---

## (d) Hard Physical & Regulatory Boundaries (~20% Un-Tacklable Limit)

1. **Stagnant / Sub-Threshold Airflow Zones (`u < 0.4–0.6 m/s`)**: Below Pitot dynamic-pressure resolution and in blind headings where VoD cannot sweep a controlled velocity step, diffusion-dominated flattened gradients yield severe STE breakdown (`11–19 m` error on `18–20 m` ducts in `[Rahbar 2019, p. 17]`).
2. **Low-Contrast / Small-Step `Q` Regimes**: Because `C_1 - C_2 = (Q / A_c)(1/u_1 - 1/u_2)`, small leaks near `TGS 2611-E00` noise/drift floors (`±1..31 ppm`, `[B2_Xie_2026_Methane_STE_Review.pdf, p. 5]`) cannot exceed `SNR > 1` `[B2_Hutchinson_2017_STE_Review.pdf, p. 6]` without unacceptable ventilation latency or unsafe fan pressures.
3. **MOS Sensor Drift & Binary Saturation**: Time-varying MOS drift cannot be uniquely separated from shifting `Q(t)` downstream `[B2_Xie_2026_Methane_STE_Review.pdf, pp. 5–6]`; any saturated or binary-clipped channel loses `t_50`, `S_50`, and `Q` observability simultaneously (`q/C_thresh` limit, `[B2_Hutchinson_2017_STE_Review.pdf, pp. 9–10]`).
4. **Topological Underdeterminacy (`< n - m + k - 1` Flow Sensors)**: Proven mathematically by `[B2_Liu_2022_Efficient_Graphical_Algorithm_.pdf, pp. 15–16]` — an unmonitored junction split or crosscut bypass inside `[A, B]` leaves branch airflows and mass dilution strictly unidentifiable regardless of gas-sensor algorithm sophistication.
5. **Turbulent Obstacle Wakes & Unmodeled 3D/Thermal Physics**: Standing roof falls, mining equipment, and 3D junction vortices induce **bimodal posteriors** `[B2_Hutchinson_2017_STE_Review.pdf, p. 9]` and `7–15%` CFD discretization / `0.17–0.20` RANS `NMSE/RMSE` ceilings `[B2_Mine_Roadway_Inversion_2026.pdf, pp. 7–8]`, bounding achievable field localization and `Q` accuracy even with full digital-twin priors (`-40%` to `+90%` real-world `Q` bounds `[B2_Xie_2026_Methane_STE_Review.pdf, p. 2]`).

---

## Full Page-Cited Evidence Extraction

# D2 Inverse STE, Localization & Graphical Flow Reconstruction — Full Extraction

All 8 assigned PDFs (`papers_read_count = 8`, `articles_read_count = 0`) were read in full and verified directly against page markers `[Filename.pdf, p. X]`.

---

## 1. Sparse Mine Roadway Inversion (`B2_Mine_Roadway_Inversion_2026.pdf`)
*Wang et al. (2026), Applied Sciences 16, 8570 (43 pp).*

### Geometry & OpenFOAM Forward Model
- **Domains**:
  - Single straight uranium mine roadway: physical `4.0 m × 2.2 m × 70 m`, reduced to 2D plan-view `4.0 m × 70 m` `[p. 6]`.
  - Main–branch roadway network: `70 m × 4 m` main roadway with `30 m` perpendicular branches on both sides `[pp. 6–8, Figs. 4–5]`.
  - Inlet mean velocity: `0.5 m s^-1` `[pp. 5–6]`.
- **Flow & Scalar Equations**: Steady incompressible OpenFOAM RANS using standard `k–ε` (`C_ε1 = 1.45`, `C_ε2 = 1.92`, `σ_k = 1.0`, `σ_ε = 1.3` — text p. 5 contains typo `σ_g = 1.3`) + passive scalar advection–diffusion with `D_eff = D_m + ν_t / Sc_t`, turbulent Schmidt number `Sc_t = 0.7` (standard range `0.3–1.2`) `[p. 5]`. Radioactive decay is neglected (`λ t_adv = 2.94 × 10^-4`, corresponding to `0.029%` over `140 s` transit) `[p. 5]`. Unit point source `q_ref = 1 Bq s^-1` injected via `fvOptions`; pseudo-time termination at `2100 s` (`~10,500` iterations) `[pp. 5–6]`.
- **NIOSH Gallery Validation (Table 1)** (`Wala` NIOSH `5.0 m × 2.2 m` gallery, `0.016 m^3/s` CH4, `2.8 m^3/s` air, `36` sensors) `[pp. 6–8]`:
  - OpenFOAM–SA: `FB = +0.182`, `NMSE = 0.171`, `FAC2 = 0.861`, `RMSE = 0.168`.
  - Fluent–SA: `FB = +0.246`, `NMSE = 0.218`, `FAC2 = 0.889`, `RMSE = 0.184`.
  - OpenFOAM–standard `k–ε`: `FB = -0.136` (Table 1 omits minus sign: prints `0.14`), `NMSE = 0.178` (`0.17`), `FAC2 = 0.833` (`0.83`), `RMSE = 0.201` (`0.20`).
- **Grid Independence (`280 × 40` medium vs `560 × 80` fine mesh, Tables 2–3)**: Mean relative discretization error `E_y^grid = 7.04%` upstream, `11.83%` midstream, `15.41%` downstream, `10.63%` junction (`r = 0.9904–1.0000`) `[pp. 7–8]`.

### Forward Matrix Structure & Identifiability (`y = A x`, Tables 5–6)
- **5 Configurations (`Table 5`)**:
  - `C1`: `28 × 70` (single main, `2 × 2 m` candidate grid nodes)
  - `C2`: `28 × 280` (single main, finer grid)
  - `C3`: `56 × 280` (single main, doubled sensors)
  - `C4`: `52 × 115` (main–branch)
  - `C5`: `104 × 115` (main–branch, doubled sensors)
- **Global vs True-Support Conditioning (`Table 6`)**:
  - Margin from strict coherence bound `1 - μ` is near zero across all geometries (`1.8 × 10^-10` C1, `1.7 × 10^-13` C2, `4.4 × 10^-12` C3, `2.0 × 10^-4` C4, `4.9 × 10^-4` C5), confirming global coherence guarantees fail.
  - Effective rank stays low: `11.86–26.86`.
  - Global condition number `κ(A) = 1.22 × 10^3` to `4.24 × 10^9`. Crucially, doubling sensors `52 → 104` (C4 → C5) **increased** global `κ(A)` (`2.74 × 10^5 → 4.24 × 10^9`), while collapsing true-support condition number `κ(A_S*)` ~237× (`7588.35 → 32.00`) and raising the minimum distal column norm `1.20 × 10^-3 → 0.341`. Retrospective key-region 52-sensor placement also achieved `κ(A_S*) = 32.08` (vs random 52-sensor median `37.08`, IQR `27.32–87.73`) `[pp. 15–19, Table 6]`.

### Sparse Solvers, Internal Discrepancies & Localization Results (Tables 7–11)
- **Solvers & Hyperparameters**: Projected monotone FISTA enforcing `x_j >= 0`, column-normalized `a_j / ||a_j||_2`: LASSO, Post-LASSO NNLS (refit active set `x_j > 10^-3 max(x)`), Elastic Net (`ρ = α = 0.98`), Post-EN NNLS; `80` log-spaced `λ/λ_max ∈ [10^-4, 1]` chosen via `K = 3` spatial block cross-validation; evaluation uses exact-node matching (`r_m = 0 m`) `[pp. 9–12, 20]`.
- **Internal Discrepancies Observed**:
  1. Sec. 2.3 `[p. 10]` states evaluation threshold `τ_eval = 10^-2 max(x̂)`, whereas Sec. 2.7 `[p. 20]` and Sec. 3.8 `[p. 37]` use `τ_eval = 10^-3 max(x̂)`.
  2. Main–branch Case 6 text `[p. 27]` lists coordinates `(68, -2)`, whereas Fig. 13 caption `[p. 28]` and Sec. 3.5 `[p. 31]` state `(68, -28)`.
- **Diagnostic Correlations (`Tables 7–9`)**: Local mutual coherence `μ_local (6 m)` correlates with spurious mass ratio `R_spu` for LASSO (`ϱ = 0.735, p = 0.0018`) and EN (`ϱ = 0.673, p = 0.0059`), not Post-LASSO NNLS (`0.137`, NS). Conversely, `κ(A_S*)` strongly governs L2 strength error `E_x,L2` in Post-LASSO NNLS (`ϱ = 0.831, p = 0.0001`), vs NS for others (`0.408–0.442`).
- **Noiseless Performance (`Table 10`)**:
  - Post-LASSO NNLS: `E_x,L2 < 0.001, F1 = 1.000` on all 3 single-main 1-source cases, all 6 main–branch 1-source cases, 2/4 single-main 2-source cases (fails Cases 2 & 4 with `E_x,L2 = 0.560, 0.710`), and 3-source 104-sensor (`< 0.001, F1 = 1.000`); misses 1 of 3 sources at 52 sensors (`E_x,L2 = 0.314, F1 = 0.800`).
  - LASSO: suffers amplitude shrinkage and `M/N = 15/1` spurious plume splits (`E_x,L2 = 1.000` downstream).
  - EN / Post-EN: fail completely downstream (`F1 < 0.001, M/N = 0/1`) and in branch Case 6 (`M/N = 2/1`).
- **50-MC Noise Stress Test (`δ ∈ {1%, 3%, 5%}`, `Table 11`, medians)**:
  - Upstream single-main Post-NNLS stays `<= 0.054` even at `5%` noise.
  - Main–branch 1-source Post-LASSO NNLS degrades `< 0.001 → 0.109 (1%) → 0.307 (3%) → 0.511 (5%)` (`F1 = 0.400`), whereas LASSO maintains low L2 error `0.003` (`F1 = 0.113`) via distributed regularization.
  - 3-source network: `52` sensors degrade `0.323 (1%) → 0.456 (3%) → 0.708 (5%)`; `104` sensors degrade `0.085 (1%) → 0.178 (3%) → 0.292 (5%)` (`F1 = 0.545`).
- **Methodological Caveats**: Model-consistent "inverse crime" (synthetic data generated from the same CFD matrix `A`), retrospective placement of key-region sensors, off-grid testing via linear column interpolation rather than independent CFD runs, and 2D physics omitting buoyant roof CH4 stratification and 3D junction vortices `[pp. 7–8, 37–39]`.

---

## 2. Methane Point-Sensor STE Review (`B2_Xie_2026_Methane_STE_Review.pdf`)
*Xie et al. (2026), ACS Omega 11, 18570–18589 (20 pp).*

- **Field Performance Benchmark (`p. 2`)**: Single-blind continuous-monitoring trials `[33]` Bell et al. 2023 and `[34]` Chen et al. 2024 demonstrate real-world sparse static point-sensor detection probabilities of `30%–90%` and release-rate `Q` errors spanning `-40%` to `+90%`.
- **Sensor Specifications (`Table 1, p. 5; pp. 5–6`)**:
  - **NDIR**: precision `1 ppm`, range `0.1–5000 ppm`, resolution `0.1 ppm`.
  - **MOS** (e.g., Figaro `TGS 2611-E00` `[49]`): precision `±1 ppm` below `28 ppm`, `±31 ppm` below `1000 ppm`, range `2–1000 ppm`, resolution `1 ppm`; characterized by high detection thresholds and time-varying systematic drift that is difficult to compensate inside STE models `[pp. 5–6]`.
  - **TDLAS**: precision `0.125 ppm`, range `0–100 ppm`, resolution `0.1 ppm` (`1651 nm`, Fig. 3c).
  - **CRDS**: precision/resolution `1 ppb`, range `1.5–30 ppm`.
- **Sensor Network Placement (`Table 2, pp. 6–8, 15`)**: Chen `[24]` found sensor count `m` impacts detection probability more than detection threshold; Tornyeviadzi `[71]` required `21` pressure sensors for `95.45%` water-network coverage. Critically, existing optimization maximizes detection probability or static annual wind entropy rather than minimizing STE posterior uncertainty under shifting or reversing flows `[pp. 1, 6, 8, 15]`.
- **Forward Models & Surrogates (`Table 3, pp. 3–4, 8–10`)**:
  - Transient advection–diffusion `∂C/∂t + ∇·(uC) = ∇·(D∇C) + S` (Eq. 1) vs backward adjoint linear operator `c = A q` (Eqs. 2–3), which is underdetermined/ill-posed for `m < n` and acutely sensitive to `κ(A)`.
  - Wavelet compression shrinks LES/turbulent flow data up to 2 orders of magnitude `[85, 86]`; Travis `[25]` LES + ANN surrogate on RMOTC field test using `4` sensors (`1(3 m), 2(2 m), 3(2 m), 0(2 m)` heights, Fig. 5c) achieved an `11%` error margin `[pp. 9–10]`.
- **Inversion & Identifiability Limits (`Tables 4–7, pp. 10–15`)**:
  - Explicit steady-state non-identifiability (`[116]`): *"near-field weak sources and far-field strong sources may produce indistinguishable concentration responses"* `[p. 13]`, compounded by collinear plume merging under directional flow `[pp. 11, 13]`.
  - Bayesian formulations (Eqs. 5–6) commonly scale total error variance `σ_d^2 + σ_m^2` to measured concentration (`[83]`), alongside log-normal `[125]` and Poisson–Bernoulli `[126]` likelihoods.
  - Gradient optimization is real-time capable but traps in local minima and omits UQ; Differential Evolution Markov Chain (DEMC `[140]`) tolerates up to `25%` noise `[p. 12]`; Sequential Monte Carlo (SMC `[135]`) outperforms MCMC for 5D localization, yet `Q` accuracy remains bounded by forward-model error `[p. 12]`.

---

## 3. Atmospheric & Hazardous Release STE Review (`B2_Hutchinson_2017_STE_Review.pdf`)
*Hutchinson, Oh & Chen (2017), Information Fusion 36, 130–148 (20 pp).*

- **Simulation vs Real Field Benchmark Gap**: Platt & DeRiggi `[30]` evaluated 8 STE algorithms on the FFT07 field trial and found **only a few algorithms could consistently estimate release rate `Q` within a factor of 10 (up to 10× error)** `[p. 10]`, contrasting sharply with near-exact synthetic twin-experiment benchmarks `[pp. 4, 7]`.
- **Sensor Count, Spatial Gradients & SNR Requirements**:
  - Singh & Rani `[23]` (FFT07, regularized LS): required `~9` sensors on average (`m = 9`), with accuracy sensitive to downwind and crosswind array geometry `[p. 5]`.
  - Allen & Haupt `[57]` (GA + Gaussian plume): accuracy degraded sharply when grid resolution fell below `8 × 8` (`64` sensors) and failed whenever noise exceeded signal (`SNR <= 1`) `[p. 6]`.
  - Gunatilaka `[43]` (SMC-PC, turbulent diffusion): solved synthetic localization down to `3 × 3` (`9` sensors) `[p. 9]`.
  - Kuroki `[152]`: needed `1` ground sensor only when paired with active mobile UAV plume sweeps `[p. 15]`.
  - Bieringer `[24]` (BFGS + SCIPUFF on FFT07): degraded wherever concentration gradients flattened (long travel distances / sparse sensor spacing); **null (zero) sensor readings** are vital to bound plume extent and shrink the admissible domain `[pp. 3, 5, 11]`.
- **Structural Ambiguities, Binary Thresholds & Model Error**:
  - Binary threshold sensors (`[45, 47]`) recover `(x, y)` and wind `U`, **but cannot isolate absolute `Q`**, identifying only the ratio `q / C_thresh` `[pp. 9–10]`. Similarly, dynamic puff inversion `[39]` could not separate mass `M`, duration `Δt`, and `U`, yielding only `M / (U Δt)` `[p. 7]`.
  - Obstacles create **bimodal localization posteriors** (Ristic `[46]`, ABC-SMC in COANDA water channel) `[p. 9]`.
  - Model-error misspecification: Yee `[91, 92]` (`133Xe` Chalk River, `3` stations) showed true source fell outside Bayesian credible intervals unless multiplicative model-error scaling was introduced `[p. 9]`. Hirst `[153]` aircraft CH4 inversion created a spurious downwind source purely from wind-direction bias `[p. 16]`.
- **Synthesis Tables & Temporal Recommendation**: Catalogs 29 STE studies (`Table 2, p. 12`) and enumerates core STE failure drivers (`Table 3, p. 12`: meteorological/bounds priors, noise, bias/drift, sampling rate, insufficient triggered sensors, compute latency, release regime), explicitly recommending dynamic plume **temporal variations** to break static indeterminacy `[p. 17]`.

---

## 4. Deep Learning Spatio-Temporal Reverse Gas Localization (`B2_Transformer_Gas_Loc_2024.pdf`)
*Son et al. (2024), IEEE Access 12, 40105–40113 (9 pp).*

- **Architecture & Training**: Recursive reverse-time Conv2D Transformer ingesting `10` chronological `40 × 40` concentration frames (`n+9..n`) to predict frame `n-1`, rolled backward `5` steps to release onset `t_0`; `argmax` pixel locates source `[pp. 5–6]`. Model specs: `d_model = 64`, 3 encoder + 3 decoder layers, `16` attention heads, `3×3` CNN (`128 → 64`), trained `3` epochs on `12,000` of `15,000` 2D Fick's-law Green's-function simulations (`80/10/10` split, min–max normalized `[0, 1]`) `[pp. 4–6]`.
- **Quantitative Accuracy**:
  - **2D Fick's Law Test (`1500` cases, Table 1, p. 7)**: Mean Euclidean error `1.5617` cells (`3.90%` of 40-cell width), SD `0.7686` cells; `<= 1`-cell accuracy = `59%`; `<= 2`-cell accuracy = `95%`.
  - **NBC_RAMS Lagrangian Test (`100` cases, `10–20 kg` Sarin/GB, wind `1–7 m/s`, `2/3-min` intervals, Table 2, p. 8)**: `<= 1`-cell accuracy falls to `46%`; `<= 2`-cell accuracy = `95%`; Mean = `1.6575` cells (`4.14%`), SD = `0.8550` cells.
- **Hard Operational Limitations**: Requires dense full-field `40 × 40` (`1600`-pixel) spatial input (`[p. 1]` admits finite sensor arrays cannot directly measure full maps), operates on normalized `[0, 1]` concentrations (zero `Q` estimation), and degrades under stochastic wind fluctuations and 3D Lagrangian/topography mismatch `[p. 8]`.

---

## 5. Graphical Airflow Sensor Placement & Network Reconstruction (`B2_Liu_2022_Efficient_Graphical_Algorithm_.pdf`)
*Liu et al. (2022), Sensors 22, 2096 (17 pp).*

- **Mine Context**: `573` Chinese miner fatalities in `434` accidents (2020) `[p. 1]`; Changcun mine = `2,061` tunnels `[p. 2, Fig. 1]`; surveyed mine topology linear fit: Junctions `y = 0.7591 x - 1.5768` (`R^2 = 0.9870`) `[p. 4, Fig. 2]`. Notes Hu (2021 `[10]`) finding that tunnel wall roughness strongly distorts cross-sectional velocity profiles `[p. 2]`.
- **Exact Sensor Placement & Coverage Rules**:
  - Directed ventilation network `G = (V, E)` with `m = |V|` junctions, `n = |E|` branches, and `k` total external sources + sinks `[pp. 3–4, 15]`.
  - Merging external sources/sinks via a virtual junction produces `m - 1` (single source/sink) independent mass-conservation equations, dictating an **exact topological minimum sensor count**:
    - Single source/sink: `n - m + 1` sensors.
    - Multi-source/sink (`k` boundaries): `n - m + k - 1` sensors `[pp. 3–4, 15]`.
  - **Spanning Tree + Cotree Rule (`Sec. 3.2 & 6, pp. 9, 13–15`)**: Mandatory statutory roadways (`GB/T51272-2018` & `AQ2031-2011`: main return, mining-area return, sublevel return, plus main fan shafts `[pp. 9, 13]`) are forced into the **cotree** (complement of spanning tree `T` built via Kruskal's algorithm). Branches with low airspeed, throttles, or confined walls should be excluded from cotrees and relegated to `T` so measured cotree branches retain high airflow SNR `[p. 13]`.
  - **Cut-Set Flow Solver**: Iterative IBFS + cumulative row-sum elimination on the `0, ±1` incidence matrix `L_{m×n}` yields an independent cut-set system `S_{m×n} Q = Q_t` (Eqs. 5–10), solved in one pass via Gaussian elimination `[pp. 6–8]`.
- **Scaling & Jinmei Mine Field Validation (`Fig. 4, Table 4`)**:
  - Sensor-to-tunnel ratio `RST < 30%` for networks with `> 150–200` tunnels, rising up to `63%` in smaller networks (`< 150` tunnels) `[pp. 4, 15]`.
  - **Jinmei Mine (`|E| = 100, |V| = 71`, 3 main fans `e_9, e_39, e_78`)**: `33` airspeed sensors (`30` cotrees + `3` fan shafts) reconstructed all 100 tunnel airflows with **zero structural error** against full MVSS measurements (`Table 4`), accurately capturing even reverse-flow branches (`-3.84` on `e_31`, `-1.89` on `e_48`) `[pp. 10–13]`.
- **Explicit Boundaries (`pp. 15–16`)**: Cannot handle underdetermined networks with strictly `< n - m + k - 1` sensors (blind branches unsolvable); reconstruction precision strictly mirrors physical sensor accuracy; method applies **exclusively to airflow/velocity sensors, NOT hazardous gas sensors** `[p. 16]`.

---

## 6. Linear Superposition Multi-Source Real-Time STE (`B2_MultiSensor_Gas_STE_2022.pdf`)
*Lang et al. (2022), Processes 10, 1633 (19 pp).*

- **IHGLS Formulation**: Assumes known steady meteorology, small-concentration linear additivity `C = ∑ α_j \bar{C}_j` (Eq. 4), and covering sensors `N >= \bar{S}` (Assumption 2). Offline pipeline: K-means clusters `M` snapshots into `K*` centroids, SVD truncation `σ_{k*} / σ_1 <= ε` estimates active source count `\bar{S}`, QRDP extracts `\bar{S}` linearly independent rows `\bar{C}*`, and CMA-ES runs once offline on `\bar{C}*`. Online step computes `Q = Q* (\bar{C}* \bar{C}*^T)^{-1} \bar{C}* C` in **real time** (vs "hours to days" for online ATD metaheuristics `[p. 4]`).
- **Benchmark (`500 × 5000 × 100 m` industrial park, `v = 3 m/s`, `Tables 1–7, pp. 11–16`)**:
  - Two sources `A:(0,0,0), B:(0,50,0)`, `N = 10` sensors at `x = 490 m, z = 9 m`, `M = 1600` datasets with `±5%` uniform noise, `K* = 14, ε = 0.02 -> \bar{S} = 2`.
  - **Location Error (`Table 5`, online mean of Scenarios 1–2)**: `A_hat = (-4.9097, 0.3517, 1.6813)` → `5.20 m` 3D error (`1.06%` of 490 m fetch); `B_hat = (2.6974, 51.1144, -0.562)` → `2.97 m` (`0.61%`). Degrades at `4` sensors (`Table 7`): `A_hat = (-7.6791, 3.5176, -1.6206)` (`8.60 m`), `B_hat = (-0.1989, 52.5589, -0.9563)` (`2.74 m`).
  - **Release Rate `Q` Error (`Table 5`, `N = 10`, `±5%` noise)**: High accuracy on single or dominant sources (`(20, 2) -> (20.08, 2.06)` = `+0.4% / +3.1%`; `(6, 0) -> (5.94, -0.012)` = `-1.0%`), **severe error on weaker co-leaking sources** (`(1, 12) -> (2.65, 12.61)` = `+164.8%` on `Q_A`; `(1, 3.5) -> (1.47, 3.68)` = `+47.4%`; `(9, 9) -> (10.15, 9.44)` = `+12.8% / +4.9%`), plus Scenario 1 offline CMA-ES baseline bias (`5 -> 7.018`, `+40.4%`). Dropping to `N = 4` sensors (`Table 7`) severely inflates minor-source error: `(20, 2) -> (19.94, 7.33)` (`+266.4%` on `Q_B`), `(13, 1) -> (12.90, 4.48)` (`+347.6%`), `(1, 12) -> (3.34, 11.73)` (`+234.0%`).

---

## 7. Single-Robot Active POMDP + MCMC Localization (`B2_Rahbar_2019.pdf`)
*Rahbar, Marjovi & Martinoli (2019), Sensors 19, 656 (21 pp).*

- **Hardware & Algorithm**: `Khepera III` (Webots 3D `20 × 4 m^2`) and `Khepera IV` carrying `MiCS-5521` MOX CO/VOC sensor + ultrasonic/anemometer in `18 × 4 × 1.9 m^3` wind tunnel (honeycomb+filter quasi-laminar flow `Re = 4000–6000`). Stops **`5 s @ 10 Hz`** (`50` samples) per measurement waypoint. Infers 6D state `{Q, x_s, y_s, z_s, a, b}` via MH-MCMC + pseudo-Gaussian plume; POMDP utility `V = α V_KLD + (1-α) V_source` (`α = 0.5`, `σ_M = 30`, `σ_D = 125 mV`, grid `0.5 m` in X, `0.2 m` in Y/Z). Local mode restricts to `2 × 2 m^2` sliding window (`B_0 = 7`), forgetting prior global maps on MAP jumps `[pp. 5–14]`.
- **Quantitative Results & Wind Sensitivity (`Figs. 7, 9, 10, 13–15`)**:
  - **Global Simulation (`20 × 4 m^2`, Fig. 7 & Fig. 15)**: `~25–60` iterations, `~300 m` travel; `X` error `~1 m` (`Y, Z ~0.1–0.2 m`), with low-wind outliers `> 10 m` in `X` and `-1.8 m` in `Y`.
  - **Global Wind Tunnel (`18 × 4 m^2`, `0.6 / 1.0 m/s`, `70% / 100%` valve, max 50 iters, Fig. 10)**: Mean `X < 1.2 m` (`< 6.7%` of 18 m), `Y < 0.1 m` (Condition A outlier `4.7 m`).
  - **Local Wind Tunnel (`Fig. 14`)**: At high wind (`1.0 m/s`), mean `X = 0.25 m` (`1.4%`), `Y < 1 m`, `~3×` shorter travel (`~80–100 m`), though Condition D shows IQR `0.5–3.2 m` and a `12 m` outlier. **At low wind (`0.6 m/s` tunnel / `0.2 m/s` sim), local STE fails catastrophically** (`11 m` median `X` error in `18 m` tunnel; `16–19 m` median error in `20 m` sim) due to flat diffuse plume gradients and memoryless resets `[pp. 16–19]`.
  - **`Q` Error & Likelihood Error Tuning**: `Q` accuracy omitted ("not of primary interest" `[p. 11]`); parameter sweep `[pp. 11–14]` shows localization error directly depends on joint modeling of `σ_M` (forward model error) and `σ_D ∈ [100, 150] mV` (measurement noise).

---

## 8. Gas Pipeline Acoustic Multi-Sensor D-S + TDOA Localization (`B2_Gas_Pipeline_Leak_Loc_2012.pdf`)
*Wan et al. (2012), Sensors 12, 189–214 (26 pp).*

- **Physical Apparatus**: `25 m` steel gas pipeline (`OD 160 mm`, `6 mm` wall, `0.2 MPa` internal pressure), `5` acoustic nodes at `0, 5, 10, 15, 20 m`, leak at `12 m`; `f_s = 1 MHz` (`2048`-sample windows), using **pipe-wall structural stress-wave speed `α = 4,870 m/s`** (NOT gas advection speed `[p. 16]`).
- **Pipeline**: Level-5 `db` wavelet denoising (`f_s / 2^(n+1) >= f_min`) → 9 statistical/spectral features → 3 RBF-SVMs (`120` samples, `60/60` split) + Platt sigmoid → distance/credibility-weighted Dempster–Shafer fusion (`Cred_i = (d_min / d_i)^{1/p}`, `p = 8`, `ε_1 = 0.15, ε_2 = 0.1`) → pairwise TDOA cross-correlation `X = (L - α Δt)/2` → inverse-distance weighted position `P_leak = ∑ (Con / L_j) P_j`.
- **Accuracy (`Tables 2–4`)**:
  - D-S belief fusion elevates weak/small-leak correct-state probability from `0.2344..0.3400` (single sensors) to `0.4638`, while cutting ignorance uncertainty `Θ` from `0.137–0.248` down to `0.0044` (`Tables 2–3`).
  - Individual TDOA pairs yield `0.33–0.57 m` error (`2.75%–4.75%` of `12 m`). Inverse-distance multi-pair fusion yields `P_leak = 11.79 m`, **error `0.21 m` (`1.75%` of `12 m`, `0.84%` of `25 m` pipe)** (`Table 4`).
- **Explicit Scope Constraint (`[pp. 16, 23]`)**: Validated exclusively on an **unbranched 1D straight pipeline** (`α` must be calibrated empirically); expressly untested on elbows, bends, zig-zags, or branched junctions.
