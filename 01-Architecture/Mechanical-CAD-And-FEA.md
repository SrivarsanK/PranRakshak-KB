---
type: architecture
project: "PranRakshak"
section: "01-Architecture"
sectionId: "SEC-01"
status: active
updatedAt: "2026-12-08T20:32:00+05:30"
tags:
  - architecture
  - mechanical
  - cad
  - fea
  - gmsh
  - scikit-fem
  - project/pranrakshak
  - sec-01
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[01-Architecture/_MOC|← Back to 01 Architecture]] · [[01-Architecture/Safety-FMEA-And-Reliability|Safety & FMEA →]]

# Mechanical CAD Assembly & Preliminary Lid FEA

---

## 1. Sensor-Pod CAD Assembly (`cad/VKA2026.step`)

![[01-Architecture/assets/assembly-overview.jpeg]]
*CAD assembly overview showing the housing, internal component layout, wiring harness, and exploded lid (`assets/cad/assembly-overview.jpeg`).*

### Provenance & Measured Geometry
| Property | Verified Value |
|---|---|
| **File & Integrity** | `cad/VKA2026.step` (`1,406,956` bytes) · SHA-256: `8857d052af91eca43b5cf8fd16ea1c35b9f05d296f065b5a0be92e9c094a27be` |
| **Schema & Exporter** | ISO 10303-21 STEP (`AUTOMOTIVE_DESIGN` / AP214) · Open CASCADE STEP processor 7.9 (`2026-10-25T13:48:32`) |
| **Root Product Name** | `MineSense_Presentation_Assembly` (original CAD internal name preserved; PRAN RAKSHAK is submission name) |
| **Assembly Tree** | 75 product definitions, 74 occurrence records (NOT a fabrication BOM count) |
| **Measured Enclosure Envelope** | **100 × 70 × 25 mm** |
| **Measured Lid Envelope** | **100 × 70 × 3 mm** (`20,884.55 mm³`), elevated +37 mm in exploded view, with **4 × Ø3.5 mm** corner holes at `(7,7)`, `(93,7)`, `(7,63)`, `(93,63)` mm |
| **Parametric History** | Not included (STEP exchange geometry only; original sketches/constraints live outside repo) |

### Modeled Internal Components & Wire Colour Key
Inside the STEP assembly (`assets/cad/enclosure-components.jpeg` & `assembly-wiring.jpeg`):
- **Housing & Standoffs:** Enclosure, Exploded Lid, and 4 × 4 mounting standoffs (for ESP32, Power, Gas, Temp/Humidity boards).
- **Boards/Sensors Modeled:** Generic ESP32 controller + 20 header pins + USB connector; Power management board + regulator + terminals; 1 cylindrical Gas sensor can/cap; 1 Temperature-Humidity sensor package/cover.
- **Wire Colour Key Plate:** `Red` = +V / VIN / VCC · `Black` = GND · `Yellow` = Gas signal → ADC · `Blue` = Gas VCC rail · `Orange` = Temp sensor data → GPIO.

> [!warning] Major Mechanical Packaging Mismatch (`BLK-08`)
> 1. **Dimensions:** Actual CAD enclosure (`100 × 70 × 25 mm` + `3 mm` lid) does **not** match the Stage 2 wearable helmet pod target (`52 × 88 × 28 mm`, ~120 g).
> 2. **Component Fidelity:** The CAD model shows only one generic gas sensor and a temperature/humidity sensor — it does **not** package three gas channels (MQ-4 + MQ-7B + H2S AFE), SPS30 dust fan, SH1106 OLED, panic switch, vibration motor, 2500 mAh LiPo, `SW3` charge/run switch, or sintered flame-arrestor diffusion ports.
> 3. **No Material or IP67 Proof:** Polymer grade, gasket groove, wall-thickness mass budget, and helmet mounting clip are unresolved.

---

## 2. Preliminary Enclosure-Lid FEA (`simulation/lid-pressure/`)

An authentic, scripted finite-element study was solved on the **actual lid extracted from `VKA2026.step`** (`results/lid.step`, translated `z = -37 mm` to `z ∈ [0, 3] mm`) using **Gmsh 4.15.2** and **scikit-fem 12.0.2** (Python 3.12.14).

![[01-Architecture/assets/setup.png]]
*Analysis setup: extracted 100 × 70 × 3 mm lid, uniform 10 N downward top-face load (`loaded_top`), and fixed screw-hole walls (`screw_walls`).*

### Explicit Study Assumptions (`study.json`)
| Parameter | Assumed Value | Limitation |
|---|---|---|
| **Material** | Homogeneous isotropic linear-elastic polymer: **$E = 2000\text{ MPa}$**, **$\nu = 0.35$** | Illustrative only — no polymer grade, yield strength, anisotropy, or 3D-print process selected |
| **Load** | Uniform **$10\text{ N}$** downward on top face (`6,963.25 mm²` → `0.00143611 MPa`) | Illustrative static load — not an impact, drop, or rockfall service load |
| **Supports** | Fully fixed ($u_x = u_y = u_z = 0$) on all 4 cylindrical screw-hole walls | Idealized rigid clamp — overestimates stiffness vs real bolts/preload/base flexibility |
| **Formulation** | 3D small-displacement linear elasticity, **P2 quadratic displacement tetrahedra** (`ElementVector(ElementTetP2())`) | Curved hole walls meshed with straight-sided geometric facets |
| **Excluded Physics** | Base housing, gasket contact, bolts/preload, electronics, helmet mount, impact/drop, creep, fatigue, plasticity, thermal, IP67 sealing | **No safety factor or strength pass/fail is claimed** |

### Independent Analytical Verification (`solver_verification.json`)
Before solving the lid, the identical elasticity assembly, traction integration, boundary-DOF enforcement, and stress-probe pipeline passed an analytical **unit-cube uniaxial tension + Poisson contraction** benchmark:
- **Relative displacement error:** `2.420 × 10⁻¹⁵`
- **Maximum stress-component error:** `8.216 × 10⁻¹⁵ MPa`
- **Status:** `PASSED`

### 4-Level Mesh Refinement & Convergence Results (`mesh_statistics.csv`)

Criterion configured in `study.json`: `< 2.0%` successive relative change ($100\times |x_{\text{new}} - x_{\text{old}}| / |x_{\text{new}}|$) across **2 consecutive refinements** with at least 4 mesh levels for both:
1. Centre downward deflection $|u_z|$ at `(50, 35, 1.5) mm`
2. Unsmoothed arithmetic mean von Mises stress across a 9-point fixed central patch (`x = 48/50/52`, `y = 33/35/37`, `z = 2.7 mm`)

| Level | Target $h$ (mm) | Tetrahedra | Geom. Vertices | P2 Nodes | DOFs | Centre $|u_z|$ (mm) | Probe Mean VM (MPa) | $\Delta u_z$ | $\Delta \sigma_{\text{probe}}$ | Min / P05 / Mean SICN | Force Rel. Err |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `mesh_01` | 10.0 | 2,449 | 772 | 4,630 | 13,890 | `0.063697` | `0.232387` | — | — | `0.176 / 0.387 / 0.670` | `8.53e-13` |
| `mesh_02` | 8.0 | 3,490 | 1,062 | 6,473 | 19,419 | `0.065384` | `0.238192` | `2.581%` | `2.437%` | `0.342 / 0.510 / 0.735` | `1.62e-12` |
| `mesh_03` | 6.0 | 4,822 | 1,508 | 9,116 | 27,348 | `0.066020` | `0.241465` | **`0.962%`** | **`1.355%`** | `0.325 / 0.569 / 0.781` | `3.35e-12` |
| `mesh_04` | 4.0 | 7,411 | 2,353 | 14,188 | 42,564 | **`0.066230`** | **`0.241233`** | **`0.319%`** | **`0.096%`** | `0.338 / 0.628 / 0.786` | `3.26e-12` |

- **Convergence Criterion:** ✅ **MET** (two successive steps below 2%: `mesh_02→03` and `mesh_03→04`).
- **Final Free-DOF Relative Residual (`mesh_04`):** `1.378 × 10⁻¹⁰` · Applied Z force: `-10.000000000 N` vs Support Z reaction: `+10.000000000 N`.
- **Conditional Displacement:** `0.06623 mm` (~`2.21%` of 3 mm lid thickness).
- **Clamp-Region Peak Stress Caveat:** Global quadrature maximum von Mises stress on `mesh_04` is **`2.91548 MPa`** near the idealized rigid screw clamps. Because sharp rigid boundaries introduce mesh-sensitive stress concentrations, this global max is **not** claimed as a converged strength limit.

![[01-Architecture/assets/convergence.png]]
*Mesh refinement convergence across 4 tetrahedral levels (`simulation/lid-pressure/results/plots/convergence.png`).*

![[01-Architecture/assets/response.png]]
*Solved displacement and von Mises stress distribution on `mesh_04` (`simulation/lid-pressure/results/plots/response.png`).*

## Next Mechanical Steps
1. Lock physical pod dimensions (`52 × 88 × 28 mm` vs revised geometry) and package all actual Stage 3 electronics (`BLK-08`).
2. Select actual flame-retardant polymer (e.g., UL94 V-0 PC-ABS datasheet $E$, $\nu$, $\sigma_y$, notched Izod impact) and update `study.json`.
3. Expand FEA to full base+lid assembly with bolt preload, gasket compliance, and drop/impact load cases; perform physical IP67/ingress & mechanical drop tests.
