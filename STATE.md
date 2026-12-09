---
type: state
project: "PranRakshak"
section: "00-Home"
sectionId: "SEC-00"
status: active
updatedAt: "2026-12-09T16:30:00+05:30"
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
- **Sharing & Sync Live (Local Commits Ready to Push Off-Campus):**
  - Private KB GitHub repo: `https://github.com/SrivarsanK/PranRakshak-KB` (`2` local commits `5a5205e`, `81a4ea6` + new synthesis/spec calibration ready to push once off campus TLS proxy)
  - NotebookLM Brain: `cb64a3ed-66ca-4fd2-86ce-000639111ed5` (`PranRakshak — Project Brain`)
  - Code Repo (`PranRakshak`, `main` @ `aa3cd49`): clean working tree, zero code written yet.

## Next Decision Gate

- **Lock Day-by-Day Stage 3 Implementation Plan (`03-Roadmap/Hackathon-Build-Plan.md`) & Start Build (`Dec 9–19`):**
  - Confirm physical benchtop hardware inventory (`ESP32-C3`, `RPi 4`, gas modules, `Sensirion SDP810-125Pa` + `3:1` 3D-printed Venturi, `12 V` PWM fan, `3.6 m × Ø150 mm` clear PVC duct).
  - Build RPi 4 Core Engine + Offline 2D/2.5D Digital Clone (`FastAPI` + `NumPy` + `twin_physics_sim.py` + `pinpoint_solver.py`), flash `ESP-BLE-MESH` firmware to `3` ESP32-C3 nodes, run `≥ 15` physical tunnel leak trials, and capture the Stage 3 PPT + two videos before **Dec 20, 2026**.

## Open Questions

- **Q1 (Hardware Availability Dec 9):** Which exact gas & airflow sensor modules (`MQ-4`/`MQ-2`, `ME2-CO`/`ZE07-CO`, `MPXV7002DP`/`XGZP6897D` or dual-NTC, `ESP32-C3`/`ESP32`, `12 V` PWM fan, `RPi 4`) are already on hand vs. purchasable locally tomorrow?
- **Q2 (Teammate Access):** Share GitHub usernames / Gmail addresses to add teammates directly to `PranRakshak-KB` and NotebookLM.

## Recent Sessions

<!-- knowledge-os:sessions:start -->
- [[05-Sessions/2026-12-09-1ecfc3f7|2026-12-09-1ecfc3f7.md]] — create a obsidian note which has the source link and hyperlink to the pdf-> path, article 
- [[05-Sessions/2026-12-08-1ecfc3f7|2026-12-08-1ecfc3f7.md]] — this is the ppt we need to submit along with the video demonstrating our hardware prototyp
- **2026-12-08:** [[05-Sessions/2026-12-08-knowledge-base-init|Knowledge Base Initialization & Full Repository Comprehension]] — Onboarded `PranRakshak` via `ctx init`, audited all hardware/CAD/FEA/PDF artifacts, authored `SEC-00`–`SEC-08` notes and `ADR-001`–`ADR-010`.
<!-- knowledge-os:sessions:end -->
