---
type: research
project: "PranRakshak"
section: "04-Research"
sectionId: "SEC-05"
status: active
date: "2026-12-08"
topic: "Peer-Reviewed Literature & Physics of Active-Airflow BLE Gas-Leak Localization"
updatedAt: "2026-12-09T16:25:00+05:30"
tags:
  - research
  - literature-review
  - advection-diffusion
  - taylor-dispersion
  - ble-mesh
  - source-localization
  - project/pranrakshak
  - sec-05
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[04-Research/_MOC|← Back to 04 Research]] · [[04-Research/Deep-Research-Empirical-Synthesis-And-Audit|📊 Full Empirical Synthesis (57 PDFs + 184 Web) →]] · [[04-Research/Audience-Feasibility-And-Gap-Analysis|Audience & Feasibility →]]

# Literature Review: Physics, Inverse Localization & BLE Underground Networks

This note synthesizes the peer-reviewed fluid mechanics, inverse source-term estimation, ventilation-on-demand (VoD), and underground radio-propagation literature validating PRAN RAKSHAK's **Active-Airflow Edge-BLE Leak Pinpointing** concept — including key mathematical upgrades discovered from the papers.

---

## 1. Advection–Dispersion & Buoyant Methane Layering in Tunnels

### Foundational Papers
- **Taylor, G. I. (1954).** *"The dispersion of matter in turbulent flow through a pipe."* *Proceedings of the Royal Society of London. Series A*, 223(1155), 446–468.
- **Bakke, P., & Leach, S. J. (1962 / 1965).** *Methane Roof Layering Studies* (SMRE / NIOSH atmospheric monitoring basis).
- **NIOSH (2010).** *Guidelines for the Control and Monitoring of Methane Gas on Continuous Mining Operations*, DHHS (NIOSH) Pub. No. 2010-141.
- **Pritchard, C., & Shriwas, M. (2020).** *"Ventilation monitoring and control in mines."* *Mining, Metallurgy & Exploration*, 37(4), 1015–1021.

- **Xu, F., Liu, J., Wang, D., & Liu, X. (2025).** *"Diffusion principles of $\text{SF}_6$ tracer gas: constraints on $\text{SF}_6$ mixing distance in mine tunnels."* *Scientific Reports* (`B1_Xu_2025_SF6_Tracer_Diffusion.pdf`) — proves uniform mixing (`≥ 0.9`) requires $L_{\text{mix}} / D_h = 71\text{–}84$ in rough tunnels and `101.7` in smooth ducts.
- **Pastore, C. et al. (2024).** *"Dispersion of artificial tracers in ventilated caves."* *Int. J. Speleology* (`B1_Pastore_2024_Tracer_Dispersion.pdf`) — proves regular rock tunnel dispersion exceeds smooth Taylor by $\kappa_D = 1.6\text{–}3.5\times$ (`12–33×` in branched cavities).
- **Niubó, M. et al. (2025).** *"Assessing mine ventilation optimization and friction factor determination for underground mines."* (`B1_Niubo_2025.pdf`) — provides empirical Fanning/Darcy/Atkinson friction tables across hard-rock, coal, and TBM drifts.
- **Novella-Rodríguez, D. F., Witrant, E., & Commault, C. (2022) & Bowling, M. / Jong, E. (2011/2013).** Small-scale mine ventilation transient ODEs and physical lab PVC duct tracer scaling (`Re > 4,500` turbulent mixing threshold; `B5` bucket).

### Physical Insights for PRAN RAKSHAK
1. **1D Cross-Sectionally Averaged Transport & Roughness Scaling ($\kappa_D$):** Downwind of the transverse mixing zone ($L_{\text{mix}} / D_h \approx 71\text{–}84$ rough tunnels, `~102` smooth ducts per `Xu [2025]`), gas transport in a mine roadway of area $A$ and time-varying mean airspeed $u(t)$ follows the **1D Advection–Dispersion Equation (ADE)**:
   $$\frac{\partial C}{\partial t} + u(t)\frac{\partial C}{\partial x} = D_x(u)\frac{\partial^2 C}{\partial x^2} + \frac{Q}{A}\delta(x - x_s)$$
   where $Q$ is the volumetric leak rate ($\text{m}^3/\text{s}$) at coordinate $x_s \in (0, L)$ between Node $A$ ($x=0$) and Node $B$ ($x=L$), and calibrated longitudinal dispersion scales as:
   $$D_x \approx \kappa_D \cdot 10.1 \, a \, u_*$$
   with equivalent radius $a$, friction velocity $u_* = u\sqrt{f_D/8}$ (Darcy friction factor **`f_D = 0.050–0.100`** in rough/supported rock roadways vs `0.024–0.035` in `Ø150 mm` PVC), and empirical roughness enhancement factor **$\kappa_D \approx 1.6\text{–}3.5$** (`Pastore 2024`; `1.0` in smooth PVC ducts). *(Full quantitative tables in [[04-Research/Deep-Research-Empirical-Synthesis-And-Audit]] and [[04-Research/extractions/D1-Dispersion-Friction-And-Mixing]].)*
2. **Buoyant Methane Roof Layering (`Bakke & Leach`):** Methane ($\rho/\rho_{\text{air}} \approx 0.55$) rises and stratifies along the tunnel crown when the dimensionless **Layering Number** drops below critical threshold ($L_N < 5$):
   $$L_N = \frac{u}{\sqrt[3]{g \, (\Delta\rho/\rho) \, (Q / W)}}$$
   where $W$ is gallery width. **Design Consequence:**
   - Mount $\text{CH}_4$ sensors near the **tunnel roof/crown** (with heavier/neutral $\text{CO}/\text{H}_2\text{S}$ sampling mid-to-upper rib or dual-port) so low-flow roof layers are caught early.
   - Stepping ventilation **up** ($u_1 \to u_2 > u_1$) raises $L_N$, erodes roof stratification, and safely dilutes explosive pockets while flushing the transient concentration wave past Node $B$.

---

## 2. Inverse Gas Source Localization (Source Term Estimation — STE)

### Key Literature
- **Xie, Z., Tang, J., Li, R. et al. (2026).** *"A Review of Source-Term Estimation for Continuous Methane Monitoring."* *ACS Omega* (`B2_Xie_2026_Methane_STE_Review.pdf`) — documents static `-40%` to `+90%` $Q$ errors, near-weak vs far-strong non-identifiability, and MOX drift limits.
- **Hutchinson, M., Oh, H., & Chen, W.-H. (2017).** *"A review of source term estimation methods for atmospheric dispersion events using static or mobile sensors."* *Information Fusion*, 36, 130–148 (`B2_Hutchinson_2017_STE_Review.pdf`).
- **Liu, J. et al. (2022).** *"Efficient Graphical Algorithm of Sensor Distribution and Air Volume Reconstruction for a Smart Mine Ventilation Network."* (`B2_Liu_2022_Efficient_Graphical_Algorithm_.pdf`) — proves topological $n - m + k - 1$ cotree flow sensor rule.
- **Wang et al. / MDPI (2026).** *"Air-Dispersion-Model-Based Identification and Sparse Regression Inversion of Radon Sources in Uranium-Mine Roadways."* (`B2_Mine_Roadway_Inversion_2026.pdf`).
- **Zhang, M. & Li, Z. (2025).** *"Simulation of Gas Migration in Mines During Reversal Ventilation: A Case Study."* *Fire* (`CS_Reversal_Vent_Gas_2025.pdf`) — proves fan reversal produces `1.22–1.51×` gas exposure across working faces.
- **PDE-Constrained Active Source Identification (ASI) & 1D FVM Forward Matching:** Using the ESP32-C3 $I_{50}$ flush integral alongside $(S_{50}, C_1, C_2)$ inside a 5-gate 1D FVM MAP solver avoids both static non-identifiability and low-Péclet $t_{50}$ skewness bias (`D2` dossier).

### Mathematical Proof: Why Static Sensors Fail Without Active Airflow Perturbation
Under steady unidirectional ventilation $u = u_1$ and full cross-sectional mixing downstream of a continuous leak $Q$:
$$C_{\text{steady}}(x) - C_{\text{bg}} = \frac{Q}{A \, u_1} \qquad \text{for all } x > x_s + L_{\text{mix}}$$
Notice **$x_s$ disappears completely** from steady-state concentration! One node reading $C_B$ has **two unknowns** $(Q, x_s)$ and **one equation** — a huge leak far away ($x_s \approx 0$) produces the exact same steady ppm at Node $B$ as a small leak right beside Node $B$ ($x_s \approx L$).

### Mathematical Proof: Why Stepping Airflow $u_1 \to u_2 > u_1$ Restores Observability
When the Raspberry Pi / mine VoD steps intake airflow upward from $u_1$ to $u_2$ starting at $t_0$:
- At $t < t_0$, the air column between the leak $x_s$ and Node $B$ ($x_B = L$) holds higher gas concentration $C_1 = C_{\text{bg}} + \frac{Q}{A u_1}$.
- After the step, newly diluted air at $C_2 = C_{\text{bg}} + \frac{Q}{A u_2}$ advects downstream from $x_s$ across distance $d_B = L - x_s$.
- Because air pressure changes propagate at acoustic speed ($c \approx 343\text{ m/s}$), **Node $B$'s local airflow sensor observes the speed rise $u_B(t)$ virtually instantaneously**, while the gas concentration drop takes advective transit time to cover $d_B = L - x_s$.

Integrating the transient 1D ADE for a smooth/stepped velocity ramp $u(t)$ gives the analytical concentration profile at Node $B$:
$$C_B(t) \approx C_2 + (C_1 - C_2) \cdot \frac{1}{2}\operatorname{erfc}\!\left(\frac{\int_{t_0}^{t} u(\tau)\,\mathrm{d}\tau - (L - x_s)}{2\sqrt{\int_{t_0}^{t} D_x(u(\tau))\,\mathrm{d}\tau}}\right)$$

Normalizing to dimensionless concentration $\tilde{C}_B(t) = \frac{C_B(t) - C_2}{C_1 - C_2} \in [0, 1]$ **cancels unknown leak rate $Q$ and unknown tunnel cross-sectional area $A$ completely**:

1. **Primary Locator — Local Airflow Displacement Integral at Half-Drop ($\tilde{C}_B = 0.5$):**
   Since $\operatorname{erfc}(0) = 1 \implies \frac{1}{2}\operatorname{erfc}(0) = 0.5$, the gas dilution midpoint arrives at deconvolved time $t_{50}$ when:
   $$\hat{x}_{s,\text{adv}} = L - \int_{t_{\text{flow}}}^{t_{50}} u_B(\tau)\,\mathrm{d}\tau$$
   > **Critical Upgrade Over Constant-$u_2$ Assumption:** Real industrial VFD fans and dampers take `3–10 s` to accelerate from $u_1$ to $u_2$. Integrating the locally measured velocity curve $u_B(\tau)$ in ESP32-C3 RAM **eliminates fan spin-up inertia error** and removes dependence on BLE packet latency!

2. **Secondary Cross-Check — Taylor Dispersion Slope at $t_{50}$:**
   Differentiating $\tilde{C}_B(t)$ at $\tilde{C}_B = 0.5$ gives:
   $$\left|\frac{\mathrm{d}\tilde{C}_B}{\mathrm{d}t}\right|_{t_{50}} = \frac{u_2}{\sqrt{4\pi \, D_{x,\text{eff}} \, \Delta t_{50}}} \quad \Longrightarrow \quad d_{B,\text{disp}} \propto \frac{u_2^3}{4\pi \, D_{x,2} \, S_{50}^2}$$
   Fusing $\hat{x}_{s,\text{adv}}$ and $\hat{x}_{s,\text{disp}}$ via inverse-variance weighting acts as an internal consistency check against false triggers or multi-source leaks.

3. **Sensor Lag Deconvolution on ESP32-C3:**
   Electrochemical and MOS sensors exhibit first-order response lag $\tau_s$ (typically `2–12 s`). Before locating $t_{50}$, the ESP32-C3 applies Savitzky–Golay / EMA-smoothed inverse filtering:
   $$\hat{C}_{\text{gas}}(t) = C_{\text{meas}}(t) + \tau_s \frac{\mathrm{d}C_{\text{meas}}}{\mathrm{d}t}$$
   (with continuous $\tau_s \lesssim 10\text{ s}$ mandatory — explaining why `150 s` relay-cycled `MQ-7B` cannot perform transient pinpointing).

4. **Downwind Node $C$ Auto-Calibration:**
   When the same dilution front passes the next sequential node $C$ at $x_C = L + L_{BC}$, the observed integral $\int_{t_{50,B}}^{t_{50,C}} u_B(\tau)\,\mathrm{d}\tau$ over known fixed distance $L_{BC}$ directly measures the **true velocity-calibration factor** $\alpha = \frac{L_{BC}}{\int_{t_{50,B}}^{t_{50,C}} u(\tau)\,\mathrm{d}\tau}$ (correcting wall-boundary anemometer placement bias automatically!) and measures live $D_x$.

---

## 3. Ventilation-on-Demand (VoD) in Indian Coal Mines

- **Kumar, M., Maity, T., & Kirar, M. K. (2022).** *"Energy Savings Through VOD (Ventilation-on-Demand) Analysis in Indian Underground Coal Mine."* *IEEE Access* (IIT (ISM) Dhanbad).
- **Kumar, M., Maity, T., & Kirar, M. K. (2024).** *"Energy savings by optimizing the speed of the primary ventilation fans in Indian underground coal mines based on VOD and TOU tariffs."* *Energy Efficiency*.

### Design Takeaway
Indian mining VoD literature confirms that variable-frequency drives (VFDs) on auxiliary and section fans are the established energy-saving control paradigm. Because fan power scales as $P_{\text{fan}} \propto u^3$:
- **Cyclic Lock-In Modulation (Approach 2)** wastes significant energy and stresses VFD contactors/dampers.
- **Single Unidirectional Boost (Approach 1)** uses the **mandatory hazard-dilution step** already required when gas rises — achieving dual-purpose energy sustainability and exact leak localization with one fan command.

---

## 4. Underground `2.4 GHz` BLE Waveguide Physics & TBGMS vs. WSN Comparison

### Key Radio & WSN Literature
- **Emslie, A. G., Lagace, R. L., & Strong, P. F. (1975) & Jacksha, R. & Zhou, C. (2016).** NIOSH empirical `2450 MHz` measurements (`B4_Jacksha_Zhou_2016_RF_Corner_Loss.pdf`) establish **`27–47 dB` (`VVV`)** vs **`40–58 dB` (`HHH/HHL`)** `90°` corner attenuation, while **Guan et al. (2012)** (`B4_Tunnel_24GHz_Meas_2012.pdf`) measures `0.0695–0.0859 dB/m` far-zone subway waveguide attenuation (`21.4–32.1 dB` vehicle fades).
- **Vaibhav et al. (2026), Baert et al. (2018), Natgunanathan et al. (2023) & Park & Choi (2021).** Prove `L ≤ 25 m` (`97.8%` vs `45.5%` connectivity at `50 m`), `+4 dBm` TX, `23.65 ms` 1-hop RTT, and `11-byte` unsegmented (`8B` payload) superiority (`B4` bucket).
- **Ray, S. K., Khan, A. M., Mohalik, N. K., et al. (2022) & Manohar Rao, A. et al. (2015).** CSIR-CIMFR Dhanbad Indian coal explosion synthesis and SCCL Adriyala longwall ventilation field parameters (`D6` dossier).

### Critical RF Rules for PRAN RAKSHAK BLE Mesh
1. **Two-Regime Tunnel Waveguide (`0.07–0.09 dB/m` Far Zone) & `25 m` Overlap Rule:** Straight drifts guide `2.4 GHz` BLE well, **but** shadow fading ($\sigma = 2.75\text{–}4.17\text{ dB}$) and relay outages drop `50 m` spacing to `45.5%` connectivity (`Ripple 2026`); targeting **`L = 15–25 m`** raises connectivity to **`97.8%`**.
2. **Corner Attenuation Cliff (`27–58 dB`):** `Jacksha & Zhou (2016)` proves **`VVV` vertical polarization cuts `90°` corner loss by `13–20+ dB`** compared to horizontal (`HHH/HHL`). **Rule:** Mount rib antennas vertically (`VVV`) and place a BLE Mesh relay within `< 10–20 m` of every `90°` junction.
3. **11-Byte Unsegmented PDU Discipline:** Slow multi-hop flooded BLE Mesh degrades sharply under segmented SAR PDUs (`10 s` Incomplete Timer, max `4` retries per `Espressif FAQ §5`). Computing telemetry locally on ESP32-C3 and transmitting **one 11-byte unsegmented BLE Mesh PDU** makes timing accuracy 100% immune to multi-hop RF jitter.

### Monitoring Architecture Comparison

| System Architecture | Detection Lag | Spatial Resolution | Can Pinpoint Leak Between Nodes? | Network Resilience | Deployment Cost |
|---|---|---|---|---|---|
| **SIMTARS Tube Bundle (TBGMS)** *(e.g., SCCL Adriyala)* | **15–45 min** pneumatic suction delay | Very sparse (20 points over km) | ❌ No | Immune to underground RF dropouts; vulnerable to crushed tubes | High (~₹50L–₹2Cr+ surface GC + tubing) |
| **Traditional Wired ETMS / SCADA** *(CMR 2017 trunk)* | Real-time (`1–5 s`) | Sparse (key splits/returns, `200–500 m` apart) | ❌ Segment level only (wide span) | Vulnerable to rockfall cable cuts | High (armored fiber/cabling + Ex-d outstations) |
| **PRAN RAKSHAK Dense BLE + Active-VoD** | **< 5 s** local alarm & segment bracket; **25–60 s** pinpoint | Dense (`20–50 m` nodes + meter-level $x_s$) | ✅ **Yes** (within `[Node A, Node B]` via $\int u\,\mathrm{d}t$) | Multi-hop BLE Mesh + autonomous node buzzers | **Low** (~₹800–1,200/node prototype; software portable to Ex-ia hardware) |
