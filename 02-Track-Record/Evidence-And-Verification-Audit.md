---
type: audit
project: "PranRakshak"
section: "02-Track-Record"
sectionId: "SEC-02"
status: active
updatedAt: "2026-12-09T23:14:00+05:30"
tags:
  - audit
  - verification
  - provenance
  - stage-2
  - project/pranrakshak
  - sec-02
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[02-Track-Record/_MOC|← Back to 02 Track Record]] · [[02-Track-Record/Commit-And-Milestone-Ledger|Commit Ledger →]]

# Evidence & Verification Audit

Authoritative record separating **published, verified PRAN RAKSHAK artifacts** from **Stage 2 proposals** and **excluded template-example slides** (compiled from `docs/design-notes.md`, `hardware/kicad/Verification.md`, `hardware/pcb/review/README.md`, and `simulation/lid-pressure/README.md`).

---

## 1. Stage 2 Submission PDF Provenance & Exclusion Rules

Two Stage 2 PDFs are retained in `docs/`:
- **Updated 29-page submission:** `docs/stage-2-submission-updated.pdf` (`6,318,041` bytes — supplied as `Vishwakarma Awards 2026-27 Stage 2 Submission Template.pptx-1.pdf`).
- **Original 26-page submission:** `docs/stage-2-submission.pdf` (`4,540,038` bytes — SHA-256 `4b5448da5c5a61dc3077283433aa02a93aeb5ae52d017d186b8bf58525b33745` referenced by KiCad `Verification.md`). Preserved unchanged for historical links and banner provenance.

### Page Map (Updated 29-Page Submission)
| Pages | Content | Audit Treatment |
|---|---|---|
| `1–5` | Team identity (`VK26-IITH-SM-0275`), mining problem statement, beneficiaries, Before/After worker journey | ✅ Used as project scope; `<5 min` rescue & early leak pinpointing treated as aspirations |
| `6–7, 9` | Proposed architecture, project-specific target spec paragraph, hardware selections | ✅ Used; rover-style small spec box on p. 6 excluded |
| `8, 10, 12, 19` | **Template Example Slides** retaining "Project TerraWeed Example" labels (rover platform, 2.1 s vortex port, 2.0 m granite drop test, >16 h battery, ₹13,630 BOM, domestic procurement claims, SRM IST faculty sign-off) | ⛔ **EXCLUDED** as demonstrated PRAN RAKSHAK achievements per [[DECISIONS#ADR-002 · Strict Evidence Honesty & Template-Example Exclusion|ADR-002]] |
| `11` | Electronics narrative (schematics, gateway, BOM scope) | ✅ Used as planned design narrative |
| `13–18` | GitHub & Google Drive links + CAD/schematic/PCB/FEA evidence slides | ✅ Used; p. 14 local Windows `file:///C:/Users/HEMA/...` URL replaced by portable repo FEA report & PDF |
| `20–26` | Planned safeguards, Design FMEA, 4-month Oct 2026–Jan 2027 fabrication plan, technical challenges & mitigations | ✅ Used; leftover "Tiller Stone Jam" template prefix on p. 22 stripped |
| `27–29` | Image source attributions & academic/NIOSH references `[1]`–`[6]` | ✅ Indexed in [[04-Research/References-And-Datasheets]] |

---

## 2. Cryptographic & Tool-Verified Artifact Ledger

| Artifact | Path | Verified Hash / Evidence | Tool & Result |
|---|---|---|---|
| **CAD STEP Assembly** | `cad/VKA2026.step` | SHA-256 `8857d052af91eca43b5cf8fd16ea1c35b9f05d296f065b5a0be92e9c094a27be` | Open CASCADE 7.9 AP214; `1,406,956` B; 75 product defs; `100×70×25 mm` box + `100×70×3 mm` lid |
| **4-Sheet Schematic** | `hardware/kicad/PRAN_RAKSHAK.kicad_pro` | Packaged unchanged in `hardware/PRAN_RAKSHAK_KiCad.zip` | KiCad `10.0.7` ERC: **0 errors, 68 `footprint_filter` warnings, 0 exclusions**; 125 netlist assertions passed |
| **Standalone PCB Draft** | `hardware/pcb/PRAN_RAKSHAK_RevA.kicad_pcb` | Packaged unchanged in `hardware/PRAN_RAKSHAK_KiCad_RevA_Design_Package.zip` | KiCad `10.0.7` DRC (zones refilled in memory): **5 errors (`starved_thermal`), 56 warnings, 33 unconnected items**; 5 default checks ignored; parity untested |
| **Preliminary Lid FEA** | `simulation/lid-pressure/` | Full 53-file SHA-256 ledger in `simulation/lid-pressure/manifest.json` + ZIP | Gmsh `4.15.2` + scikit-fem `12.0.2`: unit-cube error `2.42e-15`; 4 meshes up to `42,564` DOFs; convergence `<2%` met (`0.319%` disp, `0.096%` stress probe) |
| **FEA Printable PDF** | `docs/preliminary-lid-fea.pdf` | `1,844,303` bytes (5-page visually verified export) | Preserved binary copy of `Report.html` study output |
| **CAD Screenshots** | `assets/cad/*.jpeg` | 3 unedited captures (`WhatsApp Image 2026-10-25 at 7.27.24/7.27.43/7.28.04 PM.jpeg`) | Renamed for clean README links; visual evidence unchanged |

---

## 3. Master 12-Item Validation Evidence Matrix

Tracks what must be measured and published to graduate PRAN RAKSHAK from Stage 2 design concept to a validated Stage 3 hardware prototype:

| # | Validation Gate | Current Status | Evidence Required to Close |
|---|---|---|---|
| 1 | **Schematic ERC** | 🟡 Partial (`0` errors, `68` warnings) | Assign verified footprints to all 68 remaining references; achieve `0` errors / `0` warnings |
| 2 | **PCB DRC** | 🔴 Failing (`5` errors, `56` warnings, `33` unconnected) | Complete routing, fix starved thermals & silkscreen, verify footprints, `0` errors / `0` unconnected |
| 3 | **Schematic ↔ PCB Parity** | 🔴 Unchecked (divergent designs) | Reconcile ADC, power, sensor, actuator, and GPIO maps into unified Rev B + pass parity check |
| 4 | **Enclosure FEA** | 🟡 Preliminary lid-only solved | Re-run on real packaged geometry with selected UL94 V-0 polymer properties, base+lid, bolt preload, and drop load |
| 5 | **Gas Calibration & Drift** | ⬜ Not started | Reference gas concentrations ($\text{CH}_4/\text{CO}/\text{H}_2\text{S}$), sensor IDs, ambient conditions, error curves, repeat readings |
| 6 | **Alert Latency (<10 s)** | ⬜ Not started (CO physics conflict open) | Timestamped gas threshold crossing vs observed local vibration/OLED actuation |
| 7 | **Missing-Node Flag (<30 s)** | ⬜ Not started | Last heartbeat timestamp vs gateway `LOST` flag timestamp upon RF disconnect |
| 8 | **Man-Down Behavior (30 s)** | ⬜ Not started | Inactivity & motion trials, trigger latency, false-alarm rate under normal mining motion |
| 9 | **Offline Gateway Operation** | ⬜ Not started | Telemetry, local alerts, and 7-day logging verified with zero internet/WAN interface |
| 10 | **Zone Localization** | ⬜ Not started | Mapped corridor blueprint: ground-truth worker position vs gateway reported nearest-node zone |
| 11 | **Power & 8 h Endurance** | ⬜ Not started (2.4–3.1 h calc. gap) | Measured current profile across heater/Wi-Fi/motor peaks, thermal image, full discharge curve |
| 12 | **Fault Handling** | 🟡 Software/Firmware Verified (`43/43` pytest) | Hardware-in-loop confirmation of stale packet (`>10 s`), stuck sensor (`>60 s`), watchdog reset, and brownout recovery on physical ESP32-C3 nodes |

---

## 4. Phase 3 Verified Software, Firmware, Physics Twin & Portal Audit (`main` @ `a0aae1b`)

All Stage 2 artifacts above remain preserved byte-exact under `phase-2/` (`9f3a3df`). Phase 3 active verification at repo root:

| Check | Scope / Path | Verified Result (`2026-12-09`) |
|---|---|---|
| **Integrated `pytest` Suite** | `tests/` (`8` test modules) | ✅ **`43 / 43` passed** (`30.22 s`, Python 3.14.6) |
| **25-Leak Monte Carlo Gate** | `gateway/pinpoint_solver.py` + `twin_physics_sim.py` (`bench_pvc_110mm.json`, `20%` BLE drop, `3.5 s` jitter) | ✅ **`25/25`** Stage A (`100%`), **`25/25`** Stage B (`100%`), median error **`0.130 m` (`7.22%` of `1.80 m` span)**; **`100%`** transient `3 s` puff rejection (`G2_mass_balance`) |
| **Native ISO C11 Firmware Parity** | `firmware/common/edge_dsp.c` + `protocol_wire.h` | ✅ Compiled MSVC `/std:c11 /W4 /WX` with **`0` warnings**; bit-exact `8B` LE BLE PDU & `20B` CRC-16 serial parity with `gateway/protocol.py` |
| **Offline Bundle & Live Lock** | `web/*` + `gateway/server.py` | ✅ **`140.95 KiB`** (`144,332 B` raw Windows CRLF `< 150 KB`), **`0` external URLs**, `LIVE BLE HARDWARE LOCK` returns `HTTP 403` on all `/api/sim/*` |
| **Playwright & Live Chrome QA** | Light + Dark (`1440×900`, `1280×800`, `1840px`, `375×812` mobile) | ✅ **`0` console/page/network errors**, **`0` WCAG AA contrast failures**, **`0` slop tells**, keyboard `1`–`5`/`T` & Tunnel Map click-through verified |
| **Physical Bench Rig Proof** | `3.0 m × Ø110 mm` PVC + `3×` ESP32-C3 + `1×` USB Bridge | ⬜ Pending Dec 10–19 assembly & `N ≥ 18` empirical trials (`LIVE BLE HARDWARE LOCK` + `/api/trials/export.csv`) |
