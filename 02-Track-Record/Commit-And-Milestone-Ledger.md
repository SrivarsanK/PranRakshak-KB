---
type: track-record
project: "PranRakshak"
section: "02-Track-Record"
sectionId: "SEC-02"
status: active
updatedAt: "2026-12-09T23:14:00+05:30"
tags:
  - track-record
  - git-history
  - milestones
  - project/pranrakshak
  - sec-02
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[02-Track-Record/_MOC|← Back to 02 Track Record]] · [[DECISIONS|⚖️ Decisions →]]

# Commit & Milestone Ledger

Complete chronological record of `SrivarsanK/PranRakshak` (`main` branch, **41 commits** from initial creation on `2026-10-25` through `a0aae1b` on `2026-12-09`).

## Phase 2 (Stage 2) Commit History (`16db822` → `aa3cd49`)

| # | Commit | Timestamp (`+05:30`) | Summary | Key Deliverables Added / Modified |
|---|---|---|---|---|
| 1 | `16db822` | `2026-10-25 19:45` | Initial commit | Seed `README.md` |
| 2 | `54ea6ce` | `2026-10-25 20:03` | Document Pran Rakshak design and publish CAD submission assets | Full initial `README.md`, `cad/VKA2026.step`, `cad/README.md`, 3 CAD JPEGs, `docs/stage-2-submission.pdf` (26 pp), `docs/design-notes.md`, `.gitignore` |
| 3 | `fc7e1da` | `2026-10-25 20:04` | Preserve original STEP bytes across Git line-ending conversion | Added `.gitattributes` (`*.step -text`, `*.pdf binary`) to guarantee byte-exact STEP hash |
| 4 | `bebab5f` | `2026-10-25 20:15` | Redesign README banner from Stage 2 mining safety concept | Generated `assets/pran-rakshak-banner.png` (`2400×800` editorial concept cover), documented exact prompt & design constraints in `docs/banner-design.md`, removed initial SVG banner |
| 5 | `4fe64b5` | `2026-10-25 21:06` | Publish editable KiCad node design and update project documentation | Full 4-sheet KiCad 10 schematic (`hardware/kicad/`), `PRAN.kicad_sym`, `BOM.csv`, `Short_BOM.md`, `Design_Notes.md`, `ERC_Report.json`, `Verification.md`, `PRAN_RAKSHAK.net`, `Schematic_Review.pdf`, `PRAN_RAKSHAK_KiCad.zip`, `assets/schematic/esp32-c3-overview.png` |
| 6 | `e106a6b` | `2026-10-25 21:07` | Recognize preserved KiCad CRLF files in whitespace checks | Updated `.gitattributes` (`hardware/kicad/** -text whitespace=cr-at-eol`) |
| 7 | `ad898c6` | `2026-10-25 21:48` | Publish PCB carrier draft and document native DRC findings | Standalone 52 × 88 mm carrier (`hardware/pcb/`), `PRAN_RAKSHAK_RevA.kicad_pcb`, `build_pran_pcb.py`, BOM, Net Mapping, routing status, `PRAN_RAKSHAK_KiCad_RevA_Design_Package.zip`, native KiCad 10.0.7 `review/DRC_Report.json` + `PCB_Layers.svg`, `assets/pcb/pcb-overview.png` |
| 8 | `2326a01` | `2026-10-25 22:16` | Add preliminary lid FEA with solved mesh convergence and raw results | Full Gmsh + scikit-fem FEA study (`simulation/lid-pressure/`): `run_study.py`, `build_report.py`, `study.json`, 4 meshes (`.msh`, `.vtu`, `.npz`, logs), plots (PNG/SVG), `Report.html`, `manifest.json`, `PranRakshak_Preliminary_Lid_FEA.zip` |
| 9 | `1421a6d` | `2026-10-25 23:37` | Curate Vishwakarma Stage 2 README with original SVG visuals | Added `docs/stage-2-submission-updated.pdf` (29 pp), `docs/preliminary-lid-fea.pdf`, `assets/readme/generate.py` + 14 original SVGs, updated `docs/design-notes.md` |
| 10 | `07c0824` | `2026-10-25 23:53` | Restore 8th commit README structure with new SVG hero | Restored comprehensive technical README layout while keeping SVG visual assets |
| 11 | `aa3cd49` | `2026-10-25 23:56` | Swap hero SVG for original PNG banner, keep SVG section icons | Final Stage 2 `HEAD`: displays `assets/pran-rakshak-banner.png` at top of README |

---

## Phase 3 (Stage 3) Milestone Commit History (`bb36ee0` → `a0aae1b`)

| # | Commit | Timestamp (`+05:30`) | Milestone Summary | Key Deliverables Added / Modified |
|---|---|---|---|---|
| 12–15 | `bb36ee0`–`f1779e8` | `2026-12-09 19:25–19:28` | Core Gateway, Topologies, Blackbox & 1D-FVM Twin | `pyproject.toml`, `topologies/bench_pvc_110mm.json` & `sccl_adriyala_drift.json`, `gateway/topology.py`, `protocol.py` (`11B` BLE PDU + CRC-16 bridge), `blackbox_store.py` (SHA-256 WAL + CSV exporter), `twin_physics_sim.py` (1D-FVM Taylor-ADE + 10 Hz virtual ESP32 DSP + two-regime RF) |
| 16 | `a47b2dc` | `2026-12-09 19:31` | Initial `<150 KB` Offline 2D/2.5D Digital Clone UI | `web/index.html`, `styles.css`, `app.js`, `map_canvas.js`, `strip_chart.js` (`2D ↔ 2.5D` Canvas, physics strip-chart, `LIVE` lock) |
| 17–21 | `175e4b2`–`59c466b` | `2026-12-09 19:34–19:35` | Portable ISO C11 Edge DSP, Multi-Sensor HAL & ESP32-C3 Firmware | `firmware/common/protocol_wire.h`, `edge_dsp.h/c`, `firmware/sensor_node/` (`XGZP6897D`/`MPXV7002DP`/`SDP810` + `MQ-2`/`MQ-4`/`ZE07-CO`), `firmware/portal_bridge/` (`PORTAL_ADDR = 0x0010`, `25 kHz` PWM fan), native C11 parity tests |
| 22–24 | `9c971fe`–`5639a7d` | `2026-12-09 19:35–19:38` | 5-Gate Stage A/B MAP Solver, USB Bridge & FastAPI/WS Server | `gateway/pinpoint_solver.py` (25/25 Monte Carlo hits, `0.130 m` median error), `ble_mesh_adapter.py`, `server.py` (HTTP `403` `LIVE BLE HARDWARE LOCK`) |
| 25–28 | `5bbb441`–`2d86c07` | `2026-12-09 19:45–19:47` | Integration QA Hardening | Full `/api/sim/clear` reset (twin fields + `pending_ble` + solver state), drawer clipping, canvas label overlap, slider snap fixes |
| 29 | `9f3a3df` | `2026-12-09 20:01` | Separate Archived Phase 2 into `phase-2/` | `git mv` Stage 2 `assets/`, `cad/`, `docs/`, `hardware/`, `simulation/`, `README.md` → `phase-2/`; updated `.gitattributes` to `phase-2/...`; added Phase 3 root `README.md` |
| 30–36 | `8a37056`–`17c1479` | `2026-12-09 20:22–20:44` | Analytics Engine & 5-Page Specialist Mine Control Portal | `gateway/analytics.py` (`UptimeTracker`, `PatternForecaster`, CMR Reg 166 `DispatchAdvisor`, `IncidentRecorder`), SQLite ops tables, `/api/logs`, `/api/faults`, `/api/calibrations`, `/api/incidents`, `/api/sim/topology`, `web/views.js` + QA fixes |
| 37–38 | `fda20d2`–`62698c9` | `2026-12-09 21:21–21:41` | `dashboard-design-skill` Redesign & 10-Defect QA | Light/Dark token system, wordless uptime/sparkline craft, Stage B `2σ` consistency, mobile `375px` layout, CRLF `<147 KB` trim |
| 39–40 | `5403693`–`bd44b55` | `2026-12-09 22:31–22:47` | `unslop` + `frontend-design` Graphite Overhaul & QA | Purged random badges/pills/eyebrows/middle-dots/tick-bars; `1`–`5` & `T` shortcuts; Tunnel Map click-through to `Sensors`; collapsed `Demo tools` drawer; `140.95 KiB` CRLF, `0` WCAG AA / console errors |
| 41 | `a0aae1b` | `2026-12-09 23:12` | Sync Root README with Final Phase 3 Portal & 43-Test Suite | Updated root `README.md` with 5-page Graphite portal, `analytics.py`, `140.95 KiB` CRLF bundle, and `43/43` pytest results |

---

## External Provenance Folders (Recorded in Stage 2 Submission PDF)

From `phase-2/docs/stage-2-submission-updated.pdf` (pp. 13, 16–19):
- **GitHub Repository:** `https://github.com/SrivarsanK/PranRakshak`
- **KiCad Schematics Drive Folder:** `https://drive.google.com/drive/folders/15X_x7dBfrwkh-Dxh-tOKbknpaBImvr9N?usp=sharing`
- **KiCad PCB Drive Folder:** `https://drive.google.com/drive/folders/14xDrxjfyS91qGC_mshUwT2NkXfo6L4GV?usp=sharing`
- **AutoCAD / CAD Drive Folder:** `https://drive.google.com/drive/folders/1SFh4BCX0wZwIrOmNC6qaMer0btrjspzQ?usp=sharing`
- **PCB Draft Source Chat Reference:** `https://chatgpt.com/share/6ade29ec-7dcc-83ee-a8ff-30b51f544990` ("Explain KiCad EDA Layout")

## Repository Integrity Invariants (`.gitattributes` & `.gitignore`)
- `*.step -text` and `*.pdf binary` ensure STEP and PDF checksums stay byte-exact across Windows/Linux clones.
- `phase-2/hardware/kicad/**`, `phase-2/hardware/pcb/**`, and `phase-2/simulation/**` use `-text whitespace=cr-at-eol` (with `-whitespace` on exported SVGs and numerical results) so SHA-256 digests in `phase-2/simulation/lid-pressure/manifest.json` and KiCad archives remain verifiable.
- `.gitignore` excludes `/tmp/`, KiCad lock/recovery files (`*.kicad_prl`, `*.lck`, `_autosave-*.kicad_sch`, `**/*-backups/`), SQLite runtime files (`*.db`, `*.db-wal`, `*.db-shm`), and Python virtualenvs (`.venv-fea/`, `__pycache__/`).
