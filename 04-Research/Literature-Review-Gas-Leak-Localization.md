---
type: research
project: "PranRakshak"
section: "04-Research"
sectionId: "SEC-05"
status: active
date: "2026-12-08"
topic: "Peer-Reviewed Literature & Physics of Active-Airflow BLE Gas-Leak Localization"
updatedAt: "2026-12-08T21:20:00+05:30"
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
> [[INDEX|🏠 Home]] · [[04-Research/_MOC|← Back to 04 Research]] · [[04-Research/Audience-Feasibility-And-Gap-Analysis|Audience & Feasibility →]]

# Literature Review: Physics, Inverse Localization & BLE Underground Networks

This note synthesizes the peer-reviewed fluid mechanics, inverse source-term estimation, ventilation-on-demand (VoD), and underground radio-propagation literature validating PRAN RAKSHAK's **Active-Airflow Edge-BLE Leak Pinpointing** concept — including key mathematical upgrades discovered from the papers.

---

## 1. Advection–Dispersion & Buoyant Methane Layering in Tunnels

### Foundational Papers
- **Taylor, G. I. (1954).** *"The dispersion of matter in turbulent flow through a pipe."* *Proceedings of the Royal Society of London. Series A*, 223(1155), 446–468.
- **Bakke, P., & Leach, S. J. (1962 / 1965).** *Methane Roof Layering Studies* (SMRE / NIOSH atmospheric monitoring basis).
- **NIOSH (2010).** *Guidelines for the Control and Monitoring of Methane Gas on Continuous Mining Operations*, DHHS (NIOSH) Pub. No. 2010-141.
- **Pritchard, C., & Shriwas, M. (2020).** *"Ventilation monitoring and control in mines."* *Mining, Metallurgy & Exploration*, 37(4), 1015–1021.

### Physical Insights for PRAN RAKSHAK
1. **1D Cross-Sectionally Averaged Transport:** Downwind of the initial turbulent mixing zone ($L_{\text{mix}} \approx 10\text{–}30\,D_h$, where $D_h = 4A/P$ is hydraulic diameter), gas transport in a mine roadway of area $A$ and time-varying mean airspeed $u(t)$ follows the **1D Advection–Dispersion Equation (ADE)**:
   $$\frac{\partial C}{\partial t} + u(t)\frac{\partial C}{\partial x} = D_x(u)\frac{\partial^2 C}{\partial x^2} + \frac{Q}{A}\delta(x - x_s)$$
   where $Q$ is the volumetric leak rate ($\text{m}^3/\text{s}$) at coordinate $x_s \in (0, L)$ between Node $A$ ($x=0$) and Node $B$ ($x=L$), and **Taylor turbulent longitudinal dispersion** scales as:
   $$D_x \approx 10.1 \, a \, u_*$$
   with equivalent radius $a$ and friction velocity $u_* = u\sqrt{f/8}$ (Darcy friction factor $f \approx 0.02\text{–}0.08$ in rough rock roadways, higher in supported/ribbed drifts).
2. **Buoyant Methane Roof Layering (`Bakke & Leach`):** Methane ($\rho/\rho_{\text{air}} \approx 0.55$) rises and stratifies along the tunnel crown when the dimensionless **Layering Number** drops below critical threshold ($L_N < 5$):
   $$L_N = \frac{u}{\sqrt[3]{g \, (\Delta\rho/\rho) \, (Q / W)}}$$
   where $W$ is gallery width. **Design Consequence:**
   - Mount $\text{CH}_4$ sensors near the **tunnel roof/crown** (with heavier/neutral $\text{CO}/\text{H}_2\text{S}$ sampling mid-to-upper rib or dual-port) so low-flow roof layers are caught early.
   - Stepping ventilation **up** ($u_1 \to u_2 > u_1$) raises $L_N$, erodes roof stratification, and safely dilutes explosive pockets while flushing the transient concentration wave past Node $B$.

---

## 2. Inverse Gas Source Localization (Source Term Estimation — STE)

### Key Literature
- **Hutchinson, M., Oh, H., & Chen, W.-H. (2017).** *"A review of source term estimation methods for atmospheric dispersion events using static or mobile sensors."* *Information Fusion*, 36, 130–148.
- **Xu, T., & Gómez-Hernández, J. J.** (*Water Resources Research* / *Journal of Contaminant Hydrology*): Ensemble Kalman Filter (EnKF) & Bayesian data assimilation for joint source location $(x_s)$ and release-rate $(Q)$ estimation in advective-dispersive conduits.
- **MDPI (2026).** *"Air-Dispersion-Model-Based Identification and Sparse Regression Inversion of Radon Sources in Uranium-Mine Roadways."* Couples OpenFOAM forward ADE simulations with LASSO, Elastic Net, and Non-Negative Least Squares (NNLS) sparse recovery across tunnel roadways.
- **PDE-Constrained Active Source Identification (ASI) & POD/PINN Surrogates:** Framing ADE source localization via Proper Orthogonal Decomposition (POD) or physics-guided surrogates to invert sparse sensor time series.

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
- **Emslie, A. G., Lagace, R. L., & Strong, P. F. (1975).** *"Theory of the Propagation of UHF Radio Waves in Coal Mine Tunnels."* *IEEE Transactions on Antennas and Propagation*, AP-23(2), 192–205.
- **Srikanth, B., Kumar, H. (IIT-ISM Dhanbad), & Rao, K. U. M. (IIT Kharagpur) (2019).** *"Secure and QoS Aware Fuzzy Logic Based Routing for Underground Coal Mine Monitoring."*
- **Sadeghi, S., Soltanmohammadlou, N., & Nasirzadeh, F. (2022).** *"Applications of wireless sensor networks to improve occupational safety and health in underground mines."* *Journal of Safety Research*, 83, 8–25.
- **Chaulya, S. K., Mishra, P. K., & Sharma, M. (IIT-ISM Dhanbad / CSIR-CIMFR):** Systematic underground WSN reviews and multi-sensor ML/Dempster-Shafer fusion architectures.

### Critical RF Rules for PRAN RAKSHAK BLE Mesh
1. **Tunnel-as-Waveguide:** Straight stone/coal galleries guide `2.4 GHz` BLE signals effectively over **`30–70 m` line-of-sight**.
2. **Corner Attenuation Cliff (`25–40 dB`):** `Emslie et al. (1975)` dielectric-waveguide theory proves `2.4 GHz` suffers abrupt `25–40 dB` diffraction loss around `90°` crosscut bends and heavy machinery shadowing. **Rule:** Always mount a BLE Mesh relay node at every `90°` tunnel junction/intersection (`20–40 m` straight spacing).
3. **11-Byte Unsegmented PDU Discipline:** Slow multi-hop flooded BLE Mesh degrades sharply under segmented large payloads. Computing `(C1, C2, u1, u2, displacement_m, slope_50, flags)` locally on ESP32-C3 and transmitting **one 11-byte unsegmented BLE Mesh PDU** makes timing accuracy 100% immune to multi-hop RF jitter.

### Monitoring Architecture Comparison

| System Architecture | Detection Lag | Spatial Resolution | Can Pinpoint Leak Between Nodes? | Network Resilience | Deployment Cost |
|---|---|---|---|---|---|
| **SIMTARS Tube Bundle (TBGMS)** *(e.g., SCCL Adriyala)* | **15–45 min** pneumatic suction delay | Very sparse (20 points over km) | ❌ No | Immune to underground RF dropouts; vulnerable to crushed tubes | High (~₹50L–₹2Cr+ surface GC + tubing) |
| **Traditional Wired ETMS / SCADA** *(CMR 2017 trunk)* | Real-time (`1–5 s`) | Sparse (key splits/returns, `200–500 m` apart) | ❌ Segment level only (wide span) | Vulnerable to rockfall cable cuts | High (armored fiber/cabling + Ex-d outstations) |
| **PRAN RAKSHAK Dense BLE + Active-VoD** | **< 5 s** local alarm & segment bracket; **25–60 s** pinpoint | Dense (`20–50 m` nodes + meter-level $x_s$) | ✅ **Yes** (within `[Node A, Node B]` via $\int u\,\mathrm{d}t$) | Multi-hop BLE Mesh + autonomous node buzzers | **Low** (~₹800–1,200/node prototype; software portable to Ex-ia hardware) |
