---
type: decisions
project: "PranRakshak"
section: "03-Decisions"
sectionId: "SEC-03"
status: active
updatedAt: "2026-12-09T16:30:00+05:30"
tags:
  - decisions
  - adr
  - project/pranrakshak
  - sec-03
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[STATE|⚡ State]] · [[01-Architecture/_MOC|🏗️ 01 Architecture]] · [[02-Track-Record/_MOC|📜 02 Track Record]] · **[[DECISIONS|⚖️ Decisions]]** · [[03-Roadmap/_MOC|🗺️ 03 Roadmap]] · [[04-Research/_MOC|🔬 04 Research]] · [[05-Sessions/_MOC|📝 05 Sessions]] · [[06-Operations/_MOC|⚙️ 06 Operations]] · [[07-Archive/_MOC|📦 07 Archive]]

# ⚖️ PRAN RAKSHAK — Architecture Decision Records (ADRs)

Authoritative log of settled design decisions, engineering compromises, and evidence invariants. Log new decisions using `vault_log_decision` MCP tool or append below in `_system/templates/ADR.md` format.

---

## ADR-001 · Offline-First Local Gateway with On-Node Threshold Alarms (`2026-10-25`)
- **Context:** Underground mine galleries experience severe GPS, LTE, and surface-internet blackouts, plus intermittent tunnel-bend RF dropouts. Relying on cloud APIs or even central-gateway round-trips for worker warnings creates fatal alert latency when links drop.
- **Decision:** Run an on-site **Raspberry Pi 4 (4 GB)** gateway hosting a local **Mosquitto MQTT broker** (QoS 1), rule engine, OLED/siren interface, and ≥7-day microSD logging without internet dependency. Simultaneously run **local threshold checks directly on each ESP32-C3 helmet node** to drive immediate haptic/buzzer/OLED warnings even if the gateway link fails.
- **Consequences:** Workers retain immediate hazard protection during gateway or mesh outages. Gateway detects missing nodes via heartbeat timeout (>30 s) and rejects stale packets (>10 s) before zone localization. Multi-hop Kinetic Mesh / sub-GHz fallback remain planned extensions beyond baseline Wi-Fi/MQTT.

## ADR-002 · Strict Evidence Honesty & Template-Example Exclusion Policy (`2026-10-25`)
- **Context:** The Vishwakarma Awards Stage 2 submission PDFs (both the original 26-page and updated 29-page versions) retain template exemplar slides ("Project TerraWeed Example" agricultural rover — updated pages 8, 10, 12, 19; earlier pages 6, 9, 11, 13, 16) containing unrelated rover specs, an unverified ₹13,630 BOM, >16 h battery claims, 2.0 m granite drop-test claims, and faculty sign-off text.
- **Decision:** Strictly exclude all example-labeled slides and unmeasured performance claims from repository documentation and engineering status. Every published artifact must state exact verification results, tool versions, assumptions, and failure counts (e.g., failing PCB DRC, 2.4–3.1 h calculated runtime, non-IS bench-only status).
- **Consequences:** High technical credibility with reviewers and zero false safety claims. All verified vs. excluded claims are tracked in [[02-Track-Record/Evidence-And-Verification-Audit]].

## ADR-003 · Break-Before-Make Charge/Run Interlock (`SW3`) for TP4056 Safety (`2026-10-25`)
- **Context:** A bare TP4056 LiPo charger cannot safely charge a cell while a continuous multi-hundred-milliamp system load (MQ gas heaters + ESP32-C3) draws from the same `BAT` node; the system load prevents the charger from detecting the C/10 charge-termination threshold, risking continuous overcharge and thermal runaway.
- **Decision:** Insert a **≥3 A DC break-before-make SPDT switch (`SW3`)** between the fused protected battery pack (`PACK_FUSED`) and the two mutually exclusive paths (`CHARGE_BAT` to TP4056 vs. `BAT_RUN` to the TPS61023 boost converter). Charge only in non-hazardous areas via keyed 5 V input `J3` (`0.5 A` fuse `F2`), with `R8 = 6.04 kΩ` (~182–199 mA charge current) and `R9 = 6.8 kΩ` for 10k B3435 NTC window (~1–41 °C).
- **Consequences:** Eliminates TP4056 load-sharing termination errors without adding a power-path PMIC. Trade-off: node cannot operate while charging, full 2500 mAh charge takes >12 hours at ~200 mA, and **an NTC short-to-ground still disables TP4056 temperature sensing** (logged as open safety blocker `BLK-07`).

## ADR-004 · Boost-First Power Tree (`LiPo → 5 V Boost → 3.3 V & 1.5 V LDOs`) (`2026-10-25`)
- **Context:** A 1S LiPo spans 3.0–4.2 V. Running a standard 3.3 V LDO directly from the cell drops out before full discharge, while MQ-4 and MQ-7B sensors strictly require `5.0 V ± 0.1 V` regulated heater/sense rails (and MQ-7B needs a `1.5 V` low-heat phase).
- **Decision:** Boost `BAT_RUN` to a precision-trimmed `V5` rail using **TI TPS61023DRLR** (`U3`, Coilcraft `1 µH` `Isat ≥ 5 A` inductor `L1`, `R10 = 698 kΩ` + `RV1 = 100 kΩ` 10-turn trimmer to hit `5.000 V` on bench). Derive `V3V3` from `V5` via ceramic-stable **ST LDL1117S33R** (`U4`, 1.2 A) and `V1V5` from `V5` via **TI TLV1117-15IDCYR** (`U5`, with `R19 = 0.22 Ω` ESR control resistor).
- **Consequences:** Guarantees clean 3.3 V regulation down to deep LiPo discharge and tight 5.0 V MQ accuracy. Trade-offs: LDO heat dissipation from 5 V→3.3 V (`0.425 W` at 250 mA, `0.85 W` at 500 mA; tab is `VOUT`, not `GND`), boost peak battery draw reaches `~2.21 A` at 3.2 V / 1.2 A 5 V load, and cumulative losses push total endurance down to `2.4–3.1 hours` (`BLK-04`).

## ADR-005 · ESP32-C3 ADC1-Only Gas Sensing with 0.4× Precision RC Dividers (`2026-10-25`)
- **Context:** ESP32-C3 ADC2 conflicts with Wi-Fi operation under current ESP-IDF drivers, and ADC1 at 12 dB attenuation has a usable measurable range up to ~2.5 V, whereas MQ gas sensors output up to ~5 V (`V5`) and LiPo voltage reaches 4.2 V.
- **Decision:** Route all four analog channels exclusively to **ADC1** (`GPIO0`=CH4, `GPIO1`=CO, `GPIO3`=H2S, `GPIO4`=Battery; leave `GPIO5`/ADC2 for I2C SDA). Condition every channel through matched `150 kΩ / 100 kΩ` (0.1%) dividers + `100 nF` shunt capacitors (gain = `0.4`, Thevenin $R = 60\text{ k}\Omega$, $\tau = 6\text{ ms}$, $f_c \approx 26.5\text{ Hz}$).
- **Consequences:** Maps 5.25 V max gas output to `2.10 V`, 3.3 V H2S to `1.32 V`, and 4.25 V battery to `1.70 V` safely inside ADC1 range. Effective MQ load resistance shifts from `10 kΩ` to `9.615 kΩ` (`10 kΩ || 250 kΩ`), requiring end-to-end calibration. Note: the separate PCB carrier draft instead uses an external **ADS1115** I2C 16-bit ADC (`12k/20k` dividers) — must be reconciled in `BLK-01`.

## ADR-006 · Bench-Only SPDT Relay (`Omron G5V-1`) for MQ-7B Heater Cycling (`2026-10-25`)
- **Context:** Winsen MQ-7B CO sensing mandates a 150-second thermal cycle: 60 s high-temperature purge at `5.0 V` followed by 90 s low-temperature measurement at `1.5 V`. Driving dual rails with discrete semiconductors introduces reverse-conduction / body-diode back-feeding complexity in an initial bench prototype.
- **Decision:** Use an **Omron G5V-1 DC3 SPDT relay (`K1`)** driven by low-side MOSFET `Q1` (`AO3400A`) on `GPIO7` (`CO_HEAT_HIGH`) with `SS14` flyback diode `D1` and `R20 = 6.8 Ω` coil dropper. NC contact defaults safely to `1.5 V` (low heat); NO contact selects `5.0 V`.
- **Consequences:** Clean galvanic rail isolation on the bench and fail-safe low-heat default on MCU reset. **Explicit compromises:** mechanical wear, coil power overhead, contact arcing (disqualifies explosive atmospheres), and the underlying **150 s MQ-7B thermal cycle physically conflicts with the <10 s CO alert target** (`BLK-05`).

## ADR-007 · Conditioned H2S Module Interface Contract (`J4`) Over Raw Bare Cell (`2026-10-25`)
- **Context:** The Stage 2 submission specifies an electrochemical $\text{H}_2\text{S}$ sensor without locking an exact manufacturer/MPN. Bare 2- or 3-electrode electrochemical cells require cell-specific bias voltages, transimpedance gains, zero-current offsets, and polarity matching that cannot be designed safely without a confirmed datasheet.
- **Decision:** Define `J4` strictly as a **conditioned H2S module contract** (`3.3 V` supply ≤20 mA, buffered nonnegative ground-referenced `0–3.3 V` analog output) and explicitly prohibit connecting a bare electrochemical cell directly to `J4`.
- **Consequences:** Prevents invalid or dangerous AFE guesswork in Rev A while keeping the ADC1 channel (`GPIO3`) ready. Procurement and exact H2S module/AFE selection remain open (`BLK-06`).

## ADR-008 · Self-Powered Micro-USB Debug Port (`J1`) & ESP32-C3 Boot-Strap Hygiene (`2026-10-25`)
- **Context:** Connecting USB `VBUS` directly to battery or regulated rails risks back-powering the LiPo, conflicting with `SW3` CHARGE/RUN isolation, or overloading a host USB port during MQ heater startup. Meanwhile, ESP32-C3 strapping pins (`GPIO2`, `GPIO8`, `GPIO9`) control SPI boot vs. download mode.
- **Decision:** Leave `J1` `VBUS` deliberately unconnected (self-powered debug/flashing while node runs on battery in `RUN` mode; USB shield bonded to `GND`; `22 Ω` series resistors `R4`/`R5` on `GPIO18`/`GPIO19`). Reserve `GPIO2` with external `10 kΩ` pullup (`STRAP_IO2`), put `PANIC_N` on `GPIO8` with `10 kΩ` pullup (must release during download), and `BOOT_N` on `GPIO9` with `10 kΩ` pullup.
- **Consequences:** Safe bench debugging with zero USB back-feeding risk; clean boot behavior. Firmware must still disable console output on `UART0` (`GPIO20`/`GPIO21`) because it connects to the proposed SPS30 dust sensor.

## ADR-009 · Preserve Schematic & Standalone PCB Drafts Separately Until Explicit Reconciliation (`2026-10-25`)
- **Context:** Two separate hardware design packages (4-sheet KiCad schematic in `hardware/kicad/` and programmatic 52 × 88 mm carrier board in `hardware/pcb/`) were produced independently and both labeled "Revision A". Their ADC architectures, power schemes, sensor interfaces, and GPIO maps diverge significantly.
- **Decision:** Publish both packages unmodified with original archives, run native KiCad 10.0.7 ERC (schematic) and DRC (PCB, zones filled in memory without mutating the board), and document every divergence transparently rather than silently fabricating parity or patching one to hide errors.
- **Consequences:** Audit trail is 100% reproducible and honest. Neither artifact can be sent to a fab until **Revision B** explicitly merges them (`BLK-01`–`BLK-03`).

## ADR-010 · Reproducible Open-Source Preliminary FEA Pipeline & Byte-Exact Artifact Preservation (`2026-10-25`)
- **Context:** Enclosure polymer grade and physical mine service loads were not yet finalized for Stage 2, yet mechanical stiffness evaluation of the actual `VKA2026.step` lid geometry was needed with full scientific reproducibility rather than unverified screenshots.
- **Decision:** Build a scripted open-source Python 3.12 FEA pipeline (`simulation/lid-pressure/run_study.py`) using **Gmsh 4.15.2** (OpenCASCADE STEP import + tagged 3D meshes) and **scikit-fem 12.0.2** (P2 quadratic displacement tetrahedra), verified against an analytical unit-cube uniaxial-tension benchmark before solving 4 mesh refinement levels. Lock binary/text line endings across STEP, KiCad, and simulation outputs via `.gitattributes` (`-text`) and SHA-256 `manifest.json`.
- **Consequences:** Any engineer can reproduce exact mesh statistics, VTU fields, and convergence plots locally and immediately re-run with real polymer properties (`E`, `ν`, yield strength) and realistic boundary conditions once material selection closes (`BLK-08`).


## ADR-011 · Active Unidirectional VoD Dilution Step + On-Node Displacement Integral (`2026-12-08`)
- **Context:** In 1D well-mixed tunnel drifts ($d > L_{\text{mix}}$), steady passive concentration $C - C_{\text{bg}} = \frac{Q}{A u}$ loses all dependence on source coordinate $x_s$ ($Q$-vs-$x_s$ degeneracy). Reversing ventilation in gassy mines is unsafe ($\text{CH}_4$ LEL risk), cyclic fan modulation wastes power ($P_{\text{fan}} \propto u^3$) and wears dampers, and real fans take `3–10 s` to spin up.
- **Decision:** Use a **two-stage progressive localization loop**: Stage A (`< 5 s`) triggers local buzzer/strobe and brackets `[Node A, Node B]`; Stage B piggybacks on a **single safe unidirectional Ventilation-on-Demand (VoD) dilution boost ($u_1 \to u_2 > u_1$)**. Downwind ESP32-C3 deconvolves sensor lag ($\hat{C} = \bar{C} + \tau_s \dot{\bar{C}}$) and integrates local airflow displacement $I_{50} = \int_{t_{\text{flow}}}^{t_{50}} |u(\tau)|\,\mathrm{d}\tau$ at `10 Hz` on its own crystal clock, fused on Raspberry Pi with Taylor dispersion slope $S_{50}$ (and optional Node-C auto-calibration).
- **Consequences:** Cancels unknown leak size $Q$, tunnel area $A$, fan spin-up inertia, and BLE network delay simultaneously; degrades safely to Stage A `[Node A, Node B]` bracket if turbulence or transient puffs fail quality gates. Full math in [[01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec]].

## ADR-012 · 11-Byte Unsegmented BLE Mesh Wire Protocol & `90°` Corner Relay Rule (`2026-12-08`)
- **Context:** Multi-hop BLE Mesh in rock tunnels suffers heavy SAR packet collisions and `0.5–10 s` jitter when payloads exceed the `11-byte` unsegmented Upper Transport Access limit (`3B` Vendor Opcode + `8B` parameters), and `2.4 GHz` microwaves lose `25–40 dB` diffracting around sharp `90°` crosscut pillars (`Emslie et al., 1975`).
- **Decision:** Restrict all sensor, alert, and pinpoint frames (`0xC1 OP_HEARTBEAT`, `0xC2 OP_ALERT`, `0xC3 OP_PINPOINT`, `0xC4 OP_VOD_NOTIFY`) strictly to **8 parameter bytes (`11B` unsegmented BLE Mesh Access PDU)** by sending pre-integrated scalar `disp_cm` (`uint16`, `1 cm` resolution up to `655.35 m`), and mandate a BLE relay/sensing node at **every `90°` tunnel corner or T-junction**.
- **Consequences:** Eliminates BLE multi-packet segmentation loss, cuts idle radio airtime by `>99%`, bridges waveguide corners reliably, and guarantees branch airflow observability at splits.

## ADR-013 · Sustainable Fixed-Node Hardware Baseline (`LiFePO4` + Continuous Gas + Solid-State Pitot) (`2026-12-08`)
- **Context:** Stage 2 Rev A used a `150 s` relay-cycled `MQ-7B` CO sensor (blind to `15–45 s` airflow transients, arcing relay `K1`), `3.7 V LiPo` (`300–500` cycle life, thermal-runaway oxygen risk, lossy `5V→3.3V` LDO), and lacked local airflow sensing (while mechanical vane anemometers cost `₹5,000+` and clog in wet coal dust).
- **Decision:** Standardize fixed corridor/tunnel ESP32-C3 nodes on **`3.2 V LiFePO4`** direct rail (`2,000–4,000` cycles = `8–10 yr` life), **continuous `<5 mW` electrochemical $\text{CO}/\text{H}_2\text{S}$** + low-power $\text{CH}_4$ (`TGS2611-E00` / NDIR), **solid-state I2C MEMS differential-pressure bidirectional Pitot (`XGZP6897D` / `SDP810`)** behind sintered dust filters, and autonomous on-node `85 dB` buzzer + strobe.
- **Consequences:** Zero moving parts, zero arcing relays, `<1,250 INR` prototype node BOM, fast `<10 s` continuous chemical response, and immediate protection for contract/nearby workers even during gateway blackouts.

## ADR-014 · Packet-Identical Offline Graph Digital Clone (`2D Schematic + 2.5D Isometric Toggle`) (`2026-12-08`)
- **Context:** Cloud/Unity/3D-CFD digital twins violate offline mine operation, cost, `<4.5 W` Raspberry Pi 4 power budgets, and rapid scalability across new tunnels. Yet specialists and judges need transparent spatial leak visualization and realistic physics testing prior to live mine entry.
- **Decision:** Host an offline **Graph-Based Digital Clone** (`Python FastAPI` + `NumPy` + `SQLite WAL` + `<150 KB` HTML5 Canvas/SVG `2D Schematic ↔ 2.5D Axonometric Isometric` UI) directly on the Raspberry Pi 4, sharing the **exact `8-byte` binary BLE payload boundary** between real ESP32-C3 hardware, the built-in 1D Finite-Volume Taylor-ADE + Emslie BLE Simulator, and Hybrid Hardware-in-the-Loop mode.
- **Consequences:** Zero cloud/GPU cost, `5-minute` JSON topology onboarding for any new tunnel/corridor, `<8%` RPi 4 CPU during active 20-drift physics simulation, and seamless transition from simulated demo to live hardware. Specified in [[01-Architecture/Mine-Digital-Clone-And-Simulator-Spec]].

## ADR-015 · Empirical Literature Calibration of Dispersion ($\kappa_D, L_{\text{mix}}$), Sensor Lag ($T_{90}/2.3026$), Low-Speed Venturi/Thermal Airflow Floor & NIOSH Corner Loss (`2026-12-09`)
- **Context:** Exhaustive deep reading (`D1`–`D7` dossiers across `57` full-text PDFs / `1,644` pages and `184` scraped web articles / `209,617` words) audited every baseline assumption in PRAN RAKSHAK's specs. While core pillars (`Stage A <5 s`, unidirectional VoD step, on-node `I_50` integration, `11B` unsegmented BLE Mesh PDU, offline RPi 4 1D-FV clone) were confirmed, seven quantitative flaws were uncovered: (1) smooth Taylor $10.1\,a\,u_*$ underestimates rough rock mine dispersion by `1.6–3.5×` (`Pastore 2024`) and rock $f_D = 0.045$ is too low (`0.050–0.100`, `Niubó 2025`); (2) plugging datasheet $T_{90}$ directly for $\tau_s$ instead of $T_{90}/\ln(10)$ creates `+130.3%` step overshoot and `-17 s` error, while `10 Hz` raw derivatives amplify noise `50–150×`; (3) bare Pitot $\Delta P$ at `≤ 0.4–0.6 m/s` (`0.093–0.209 Pa`) fails `SDP810-500Pa` `0.1 Pa` zero specs (`-100%..+72%` error), and `u1 = 0.4 m/s` on `Ø150 mm` PVC sits below the `Re > 4,500` lab turbulent mixing threshold (`Bowling 2011/2013`: `24.35% RSD` at `Re=3,678` vs `2.04%` at `Re=6,437`); (4) steady-flow `I_50` inversion exhibits moderate-Péclet right-skew bias (`t_50 < t_adv`) and fails under unsteady $Q(t)$ or low `SNR_step`; (5) `Jacksha & Zhou (2016)` & `Guan (2012)` show `2.4 GHz` far-zone straight loss is `0.07–0.09 dB/m` (`27–47 dB VVV` vs `40–58 dB HHH` corner loss), while `Ripple (2026)` proves `L = 50 m` drops mesh connectivity to `45.5%` vs `97.8%` at `L ≤ 25 m`; (6) `Li (2023)` & `Tutak (2020)` warn against flushing near-UEL `≥ 4–5%` CH4 or applying sustained airflow boosts in high-CSC goafs; (7) Indian Horizon 1 fatalities (`Tiruvallur 18`, `Ennore 67.6 t`, `Hosur 3`) are dominated by `NH3` and `O2` depletion.
- **Decision:** Propagate all empirically calibrated parameters and safeguards directly into [[01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec]], [[01-Architecture/Mine-Digital-Clone-And-Simulator-Spec]], and [[04-Research/Deep-Research-Empirical-Synthesis-And-Audit]]: (a) set $D_x = \kappa_D \cdot 10.1\,a\,u_*$ (`κ_D = 1.0` PVC, `2.0–3.5` rock; `f_D = 0.065` rock, `0.028` Ø150 PVC, `L_mix` variance $\sigma_{M,\text{mix}}$); (b) enforce causal Savitzky–Golay smoothing BEFORE $\tau_s = T_{90}/2.3026$ deconvolution + RPi 4 1D-FVM forward MAP matching gated by `SNR_step >= 4.0`, `|R_Q - 1| <= 0.25`, `z_diff <= 2.5`, and `Pe >= 2.0`; (c) add a `3:1` 3D-printed Venturi (`9×` ΔP) to the `Ø150 mm` benchtop rig, raise benchtop velocities to `u1 ≥ 0.55 m/s` (`Re > 4,500`) → `u2 = 2.0–2.5 m/s` (`Re ≥ 2×10^4`), and raise mine Pitot/thermal crossover to `0.7–1.0 m/s` (`SDP810-125Pa`/`500Pa` w/ PTFE condensate trap); (d) tighten underground spacing to `L ≤ 25 m` with vertical (`VVV`) antennas & `< 10–20 m` corner relays; (e) mandate transient-only VoD pulses with `≥ 4% CH4` / Graham-Ratio heat interlocks, `INIR2-ME5` for Ex zones (`MQ-4`/`TGS2611` bench/H1 only), tamper/flatline `status_flags`, hash-chained RPi audit logs, and modular `NH3` / `O2` Horizon 1 cartridges.
- **Consequences:** Eliminates six verified lab/field failure modes before Dec 10–19 hardware fabrication while preserving zero-cloud `< 4.5 W` edge operation and full dynamic similarity (`Re`, `Pe`) between our `Ø150 mm` PVC rig and full SCCL Adriyala galleries. Full derivations in [[04-Research/Deep-Research-Empirical-Synthesis-And-Audit]].
