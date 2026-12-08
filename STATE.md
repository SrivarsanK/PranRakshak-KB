---
type: state
project: "PranRakshak"
section: "00-Home"
sectionId: "SEC-00"
status: active
updatedAt: "2026-12-08T22:12:00+05:30"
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
- **Core Specs & Research Complete (`SEC-01` & `SEC-05`):**
  - [[01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec]] & [[01-Architecture/Mine-Digital-Clone-And-Simulator-Spec]] written (`ADR-011`–`ADR-014` logged in [[DECISIONS]]).
  - Full 5-note research corpus in [[04-Research/_MOC]] ready to cross-check against full-text university library papers tomorrow (Dec 9).
- **Sharing & Sync Live:**
  - Private KB GitHub repo: `https://github.com/SrivarsanK/PranRakshak-KB`
  - NotebookLM Brain: `cb64a3ed-66ca-4fd2-86ce-000639111ed5` (`PranRakshak — Project Brain`)
  - Code Repo (`PranRakshak`, `main` @ `aa3cd49`): clean working tree, zero code written yet.

## Next Decision Gate

- **Dec 9 Library Paper Verification → Lock Build Plan (`03-Roadmap/Hackathon-Build-Plan.md`):**
  - Verify empirical mine dispersion $D_x$, Bakke-Leach layering $u_{\text{crit}}$, Emslie corner attenuation, and VoD ramp times from full-text IEEE/ScienceDirect papers.
  - Lock day-by-day Dec 9–19 implementation plan: physical `2.5–3.0 m` clear duct rig + `2–3` ESP32 BLE nodes + RPi 4 live Digital Clone + `≥15` real bench trials + Slide 3/4/5/8 photo/video capture.

## Open Questions

- **Q1 (Hardware Availability Dec 9):** Which exact gas & airflow sensor modules (`MQ-4`/`MQ-2`, `ME2-CO`/`ZE07-CO`, `MPXV7002DP`/`XGZP6897D` or dual-NTC, `ESP32-C3`/`ESP32`, `12 V` PWM fan, `RPi 4`) are already on hand vs. purchasable locally tomorrow?
- **Q2 (Teammate Access):** Share GitHub usernames / Gmail addresses to add teammates directly to `PranRakshak-KB` and NotebookLM.

## Recent Sessions

<!-- knowledge-os:sessions:start -->
- [[05-Sessions/2026-12-08-1ecfc3f7|2026-12-08-1ecfc3f7.md]] — can u tell me which file writes down the plan for building
- **2026-12-08:** [[05-Sessions/2026-12-08-knowledge-base-init|Knowledge Base Initialization & Full Repository Comprehension]] — Onboarded `PranRakshak` via `ctx init`, audited all hardware/CAD/FEA/PDF artifacts, authored `SEC-00`–`SEC-08` notes and `ADR-001`–`ADR-010`.
<!-- knowledge-os:sessions:end -->
