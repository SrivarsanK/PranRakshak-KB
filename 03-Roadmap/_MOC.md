---
type: moc
project: "PranRakshak"
section: "03-Roadmap"
sectionId: "SEC-04"
status: active
updatedAt: "2026-12-09T23:12:00+05:30"
tags:
  - moc
  - roadmap
  - project/pranrakshak
  - sec-04
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[STATE|⚡ State]] · [[01-Architecture/_MOC|🏗️ 01 Architecture]] · [[02-Track-Record/_MOC|📜 02 Track Record]] · [[DECISIONS|⚖️ Decisions]] · **[[03-Roadmap/_MOC|🗺️ 03 Roadmap]]** · [[04-Research/_MOC|🔬 04 Research]] · [[05-Sessions/_MOC|📝 05 Sessions]] · [[06-Operations/_MOC|⚙️ 06 Operations]] · [[07-Archive/_MOC|📦 07 Archive]]

# 🗺️ [SEC-04] Roadmap, Blockers & Stage 3 Submission Plan

Actionable roadmap moving PRAN RAKSHAK from Stage 2 design evidence (`aa3cd49`) to the **Dec 20, 2026 Vishwakarma Stage 3 Functional Prototype PPT + Video Submission** and Grand Finale hardware maturity.

## Notes in This Section

| Note | Scope |
|---|---|
| [[03-Roadmap/Hackathon-Build-Plan]] | **Master Dec 9–20 Execution Plan (`ADR-016`):** Wall-mounted fixed-node PoC (`3.0 m Ø110 mm` PVC + `110×63 mm` Venturi), day-by-day 10-day critical path, 5 exit gates, and links to all 3 TDD plans + both printable PDFs |
| [[03-Roadmap/plans/2026-12-09-gateway-core-and-digital-clone]] | **TDD Plan 1 (`gateway/`):** Python 3.12 Core Engine, `11B` BLE codec, SHA-256 SQLite blackbox, 1D-FVM Taylor-ADE twin, 5-gate MAP solver + 25-leak Monte Carlo gate, FastAPI/WS server |
| [[03-Roadmap/plans/2026-12-09-offline-specialist-ui]] | **TDD Plan 2 (`web/`):** `<150 KB` zero-cloud `2D↔2.5D` Canvas console, physics strip-chart, `LIVE HARDWARE LOCK`, and Slide 4 CSV trial logger |
| [[03-Roadmap/plans/2026-12-09-esp32-ble-mesh-firmware]] | **TDD Plan 3 (`firmware/`):** Portable host-tested C11 `10 Hz` Savitzky–Golay/deconvolution DSP, multi-sensor HAL, `3×` ESP32-C3 wall nodes + `1×` USB BLE Mesh bridge / fan PWM driver |
| [[03-Roadmap/Stage-3-PPT-And-Video-Submission-Blueprint]] | **Dec 20 Deliverable Master Guide:** Complete 12-slide Stage 3 PPT breakdown, mandatory `(no simulations!)` bench-test rule, 3-min + 30–60 s raw video specs, mandatory Team Lab ID/Date Card photo, and evidence capture checklist |
| [[03-Roadmap/Open-Engineering-Blockers]] | Prioritized register of all 11 open technical blockers (`BLK-01`–`BLK-11`) across hardware, power, sensors, CAD/FEA, firmware, and gateway |
| [[03-Roadmap/Stage-3-Fabrication-And-Validation-Plan]] | 4-Month Fabrication & Field Demo Plan (Oct 2026 – Jan 2027) with exit criteria and bench/corridor test protocols |

### Printable Field Guides (`03-Roadmap/`)
- `PRAN-RAKSHAK-Hardware-Setup-Guide.pdf` (6-page plain-English assembly, Venturi cutaway, wiring & bench test manual)
- `PRAN-RAKSHAK-Budget-And-Cost-Cut-Plan.pdf` (4-page `₹3,575–₹4,445` Phase 1 PoC shopping list + separated Phase 2 Funded Prototype `₹28,610–₹37,290` & Phase 3 100-Unit Scale BOM)

## Master Phase Board

| Phase | Target Window | Primary Goal | Status |
|---|---|---|---|
| **Stage 2 Design & Evidence** | Oct 2026 | Concept, CAD STEP, 4-sheet KiCad schematic + ERC, PCB carrier + DRC, preliminary lid FEA, Stage 2 PDF (archived cleanly in `phase-2/`) | ✅ **Done** (`aa3cd49` → `9f3a3df`) |
| **Research, Specs & Build Plan Lock** | Dec 8–9, 2026 | `57` PDFs + `184` web articles (`D1`–`D7`), `ADR-011`–`ADR-017`, calibrated specs, 2 printable PDFs, Master Build Plan + 3 TDD plans | ✅ **Done** |
| **Phase 3 Software, Firmware & Digital Clone Portal** | Dec 9, 2026 | Offline gateway + analytics engine, 1D-FVM Taylor-ADE twin + 5-gate MAP solver (`25/25` hits, `0.130 m` median error), ISO C11 ESP32-C3 firmware (`0` warnings), 5-page unslopped Graphite Specialist Portal (`140.95 KiB` CRLF, `43/43` pytest PASS) | ✅ **Done** |
| **Stage 3 Physical Hardware Build & Video Sprint** | Dec 10–19, 2026 | Physical `3.0 m Ø110 mm` PVC rig + `110×63 mm` Venturi + `3` ESP32-C3 wall nodes + `1` USB Bridge + `N ≥ 18` empirical trials in `LIVE BLE HARDWARE LOCK` + 2 videos + 12-slide Stage 3 PPT | 🟡 **Active (Due Dec 20)** |
| **Grand Finale Hardware Polish** | Weeks 1–6 Post-Stage 3 | Funded `₹28.6k–₹37.3k` upgrade: `RPi 4`, `3× SDP810`, electrochem/NDIR gas, unified Rev B SMD PCB (`0`-error DRC), `LiFePO4`, IP66 housings | ⬜ Pending |
