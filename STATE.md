---
type: state
project: "PranRakshak"
section: "00-Home"
sectionId: "SEC-00"
status: active
updatedAt: "2026-12-09T23:14:00+05:30"
tags:
  - state
  - handoff
  - project/pranrakshak
  - sec-00
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · **[[STATE|⚡ State]]** · [[01-Architecture/_MOC|🏗️ 01 Architecture]] · [[02-Track-Record/_MOC|📜 02 Track Record]] · [[DECISIONS|⚖️ Decisions]] · [[03-Roadmap/_MOC|🗺️ 03 Roadmap]] · [[04-Research/_MOC|🔬 04 Research]] · [[05-Sessions/_MOC|📝 05 Sessions]] · [[06-Operations/_MOC|⚙️ 06 Operations]] · [[07-Archive/_MOC|📦 07 Archive]]

# ⚡ PRAN RAKSHAK — Live State & Handoff

> Location: `Obsidian Vault/Projects/PranRakshak/STATE.md` (auto-injected by Knowledge OS `SessionStart` hook).

## Now

- **Active Deadline — Vishwakarma Stage 3 Functional Prototype PPT + Video (Due Dec 20, 2026):**
  - Analyzed the official 12-page Stage 3 template (`VK26-IITH-SM-0275`) and created [[03-Roadmap/Stage-3-PPT-And-Video-Submission-Blueprint]] capturing:
    - Slide 3 explicit **`(no simulations!)`** physical bench-test mandate (Digital Clone must be demonstrated live off real ESP32 BLE nodes inside our physical `2.5–3.0 m` test duct).
    - **Two required videos:** 3-minute working prototype demonstration (Slide 5) + 30–60 s unedited raw bench proof (Slide 8).
    - **Mandatory Authenticity Sign-Off (Slide 8):** Post-Stage 2 fabrication/wiring photos + team photo in university lab holding printed **Team ID (`VK26-IITH-SM-0275`) + Date Card** next to prototype.
- **Deep Research & Empirical Spec Calibration COMPLETE (`SEC-05`, `SEC-01`, `ADR-015`):**
  - Executed 7 parallel deep-reading agents across all **`57` verified full-text PDFs (`1,644` pages)** and **`184` scraped web articles (`209,617` words)**, producing `D1`–`D7` extraction dossiers (`04-Research/extractions/`) and the flagship audit report [[04-Research/Deep-Research-Empirical-Synthesis-And-Audit]].
  - Empirically recalibrated [[01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec]] & [[01-Architecture/Mine-Digital-Clone-And-Simulator-Spec]] (`ADR-015`): rough-airway $\kappa_D \in [1.6, 3.5]$, $f_D \in [0.050, 0.100]$ rock / `0.028` PVC, $\tau_s = T_{90}/2.3026$ + pre-derivative smoothing, `3:1` benchtop Venturi (`9×` $\Delta P$) + `u1 ≥ 0.55 m/s` (`Re > 4,500`) → `u2 = 2.0–2.5 m/s`, `5` Stage B mathematical gates + 1D-FVM inverse, `VVV` `L ≤ 25 m` BLE spacing (`27–47 dB` corner loss), thermal/goaf VoD interlocks, and Horizon 1 `NH3`/`O2` cartridges.
- **Stage 3 Final Build Plan, `ADR-016` & Field PDFs LOCKED (`Dec 9, 2026`):**
  - Locked **wall-mounted fixed tunnel PoC only (no wearable helmet)** for `1–2` builders with zero 3D printer (`ADR-016`): `3.0 m × Ø110 mm` agri PVC + `1× 110×63 mm` plumbing Venturi (`10.4×` ΔP) at `N2` + `4× ESP32-C3 SuperMini` (`3` wall nodes `N1–N3` + `1` USB BLE Mesh Portal Bridge `N0` driving `12 V` PWM fan) + `3× MQ-2` + `1× XGZP6897D`/`MPXV7002DP` + safe IPA steady bubbler + offline Laptop/RPi 4 portal (`₹3,575–₹4,445` total cash spend; `₹25.5k–₹33.6k` post-qualification grant upgrade path).
  - Created printable field manuals: `03-Roadmap/PRAN-RAKSHAK-Hardware-Setup-Guide.pdf` (6 pp., visually verified) & `03-Roadmap/PRAN-RAKSHAK-Budget-And-Cost-Cut-Plan.pdf` (4 pp., visually verified — Phase 1 PoC `₹3,575–₹4,445`, separated Phase 2 Funded Prototype `₹28,610–₹37,290`, separated Phase 3 100-Unit Scale).
  - Authored complete Master Day-by-Day Plan [[03-Roadmap/Hackathon-Build-Plan]] + 3 bite-sized TDD subsystem plans: [[03-Roadmap/plans/2026-12-09-gateway-core-and-digital-clone]], [[03-Roadmap/plans/2026-12-09-offline-specialist-ui]], and [[03-Roadmap/plans/2026-12-09-esp32-ble-mesh-firmware]].
  - **5-PAGE SPECIALIST MINE CONTROL PORTAL (UNSLOPPED + DIRECT NAVIGATION) VERIFIED (`main` @ `a0aae1b`, `ADR-017`, `43/43` pytest PASS):**
    - `gateway/` + `topologies/`: `11B` BLE Mesh PDU codec (`0xC1–0xC4`), SHA-256 tamper-evident SQLite WAL blackbox (`audit_events`, `bench_trials`, `fault_verifications`, `calibration_records`, `incidents`), `gateway/analytics.py` (`UptimeTracker`, deterministic `PatternForecaster` + ETA, CMR Reg 166 `DispatchAdvisor`, `IncidentRecorder`), 1D-FVM Taylor-ADE physics twin, 5-gate Stage B MAP solver (**25/25 Stage A & Stage B hits, `0.130 m` / `7.22%` median error**), USB ESP32 bridge adapter, offline FastAPI/WS server with HTTP `403` `LIVE BLE HARDWARE LOCK` + 1-click sandbox topology switcher.
    - `web/`: `140.95 KiB` CRLF (`<145 KB`, zero CDNs) unslopped per `heydamir/unslop` + `anthropics/frontend-design`: pure Graphite Light/Dark tokens (`#fafafa`/`#ffffff` & `#141415`/`#19191b`), zero random badges/jargon pills/middle-dot strings/ALL-CAPS eyebrows, flat clickable 4-stat strip above a ~69%-width interactive Tunnel Map (click any wall node → jumps to `Sensors` focused on that node; `1`–`5` & `T` shortcuts; `View uptime` ↔ `Calibrate` cross-links; `Demo tools` collapsible drawer housing Sim/5-Gate/Trial Logger; `Audit chain verified` strictly on `Logs`), `0` WCAG AA / console errors across `1440`, `1280`, `1840`, and `375px` phone.
    - `firmware/`: Portable ISO C11 `edge_dsp.c` + `protocol_wire.h` (`_Static_assert sizeof == 8`, MSVC `/std:c11 /W4 /WX` compiled + bit-parity verified against `gateway.protocol`), multi-sensor HAL (`XGZP6897D`/`MPXV7002DP`/`SDP810` + `MQ-2`/`MQ-4`/`ZE07-CO`), `3×` ESP32-C3 wall nodes + `1×` USB BLE Mesh bridge (`PORTAL_ADDR = 0x0010`) with forward-only `25 kHz` fan PWM.
- **Sharing & Sync Status (Local Repos Updated; GitHub Push Blocked by Campus TLS Proxy `SEC_E_UNTRUSTED_ROOT`):**
  - Private KB GitHub repo (`PranRakshak-KB`): all Phase 3 docs, `ADR-016`–`ADR-017`, `INDEX.md`, `STATE.md`, `01`–`06` updates, 3 TDD plans, and both field PDFs committed locally; run `git push origin main` once off campus proxy.
  - NotebookLM Brain: `cb64a3ed-66ca-4fd2-86ce-000639111ed5` (`PranRakshak — Project Brain`, synced via `ctx sync`).
  - Code Repo (`PranRakshak`, `main` @ `a0aae1b`, `30` commits ahead of `origin/main`): Phase 2 archived cleanly under `phase-2/` (`assets/`, `cad/`, `docs/`, `hardware/`, `simulation/`, `phase-2/README.md`), Phase 3 live at root (`gateway/`, `web/`, `firmware/`, `topologies/`, `tests/`, `pyproject.toml`, updated `README.md`), `43/43` tests passing; run `git push origin main` once off campus proxy.

## Next Decision Gate

- **Procure `₹3.6k–₹4.4k` Bench Parts & Build Physical PVC Tunnel (`Dec 10–15`):**
  - Follow `03-Roadmap/PRAN-RAKSHAK-Budget-And-Cost-Cut-Plan.pdf` + `03-Roadmap/PRAN-RAKSHAK-Hardware-Setup-Guide.pdf` to assemble the `3.0 m Ø110 mm` PVC tunnel + `110×63 mm` Venturi + IPA steady bubbler, flash `firmware/portal_bridge` + `3× firmware/sensor_node`, calibrate `T90 / 2.3026`, run `N ≥ 18` physical bench trials in `LIVE BLE HARDWARE LOCK` mode, and record both Stage 3 videos + Team ID/Date Card photo before **Dec 20, 2026**.

## Open Questions

- **Q1 (Exact ΔP Sensor Bought):** Confirm whether you purchase `XGZP6897D` (I2C, `DP_SENSOR_TYPE=1`), `MPXV7002DP` (ADC1, `DP_SENSOR_TYPE=2`), or `SDP810-125Pa` (I2C, `DP_SENSOR_TYPE=3`) so `firmware/sensor_node/platformio.ini` compiles for your exact chip.
- **Q2 (Teammate Access):** Share GitHub usernames / Gmail addresses to add teammates directly to `PranRakshak-KB` and NotebookLM.

## Recent Sessions

<!-- knowledge-os:sessions:start -->
- [[05-Sessions/2026-12-09-44bd9c62|2026-12-09-44bd9c62.md]] — https://github.com/heydamir/unslop use this skill and https://github.com/anthropics/skills
- [[05-Sessions/2026-12-09-939534c6|2026-12-09-939534c6.md]] — Session captured
- [[05-Sessions/2026-12-09-1ecfc3f7|2026-12-09-1ecfc3f7.md]] — Create a readme, make agent.md file with instructions how to setup obsidian and how to par
- [[05-Sessions/2026-12-08-1ecfc3f7|2026-12-08-1ecfc3f7.md]] — this is the ppt we need to submit along with the video demonstrating our hardware prototyp
- **2026-12-08:** [[05-Sessions/2026-12-08-knowledge-base-init|Knowledge Base Initialization & Full Repository Comprehension]] — Onboarded `PranRakshak` via `ctx init`, audited all hardware/CAD/FEA/PDF artifacts, authored `SEC-00`–`SEC-08` notes and `ADR-001`–`ADR-010`.
<!-- knowledge-os:sessions:end -->
