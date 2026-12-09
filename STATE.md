---
type: state
project: "PranRakshak"
section: "00-Home"
sectionId: "SEC-00"
status: active
updatedAt: "2026-12-09T15:25:00+05:30"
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
- **Core Specs & Evidence Corpus Complete (`SEC-01` & `SEC-05`):**
  - [[01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec]] & [[01-Architecture/Mine-Digital-Clone-And-Simulator-Spec]] written (`ADR-011`–`ADR-014` logged in [[DECISIONS]]).
  - **Full-Text PDF Library ([[04-Research/papers/CATALOG]]):** `57` verified English PDFs locally on disk (`B1`–`B6` core physics/STE/VoD/BLE/rigs/sensors + `B7` `24` real-world Indian & global case studies including CSIR-CIMFR, IIT-ISM Dhanbad, SCCL Adriyala, NIOSH, MSHA Upper Big Branch, NZ Pike River Vol 1 & 2; raw PDFs gitignored, catalog & manifest synced to `PranRakshak-KB`).
  - **Scraped Web & News Corpus ([[04-Research/web-corpus/CATALOG]]):** `184` full-text Markdown articles (`209,617` words) + `217` harvested URLs across `W1`–`W7` (Telangana/Hyderabad, Tamil Nadu, Pan-India DGMS/PIB, Global Mine Disasters, Commercial VoD/BLE/Digital Twin, Sensors/CMR 2017/ESP-BLE-MESH, Wikipedia Dossiers) — Firecrawl-enriched and tracked directly in `PranRakshak-KB` for teammates.
- **Sharing & Sync Live:**
  - Private KB GitHub repo: `https://github.com/SrivarsanK/PranRakshak-KB`
  - NotebookLM Brain: `cb64a3ed-66ca-4fd2-86ce-000639111ed5` (`PranRakshak — Project Brain`)
  - Code Repo (`PranRakshak`, `main` @ `aa3cd49`): clean working tree, zero code written yet.

## Next Decision Gate

- **Carbon Orchestrator Deep Reading & Empirical Constant Extraction → Lock Build Plan (`03-Roadmap/Hackathon-Build-Plan.md`):**
  - Feed `04-Research/papers/` (`57` PDFs) + `04-Research/web-corpus/articles/` (`184` Markdown articles) into **Carbon Orchestrator** to extract verified mine dispersion $D_x$, friction factor $f$, Bakke–Leach layering $u_{\text{crit}}$, NIOSH `90°` corner attenuation (`dB`), VoD $\tau_{\text{fan}}$, and STE error bounds.
  - Lock day-by-day Dec 9–19 implementation plan: physical `2.5–3.0 m` clear duct rig + `2–3` ESP32 BLE nodes + RPi 4 live Digital Clone + `≥15` real bench trials + Slide 3/4/5/8 photo/video capture.

## Open Questions

- **Q1 (Hardware Availability Dec 9):** Which exact gas & airflow sensor modules (`MQ-4`/`MQ-2`, `ME2-CO`/`ZE07-CO`, `MPXV7002DP`/`XGZP6897D` or dual-NTC, `ESP32-C3`/`ESP32`, `12 V` PWM fan, `RPi 4`) are already on hand vs. purchasable locally tomorrow?
- **Q2 (Teammate Access):** Share GitHub usernames / Gmail addresses to add teammates directly to `PranRakshak-KB` and NotebookLM.

## Recent Sessions

<!-- knowledge-os:sessions:start -->
- [[05-Sessions/2026-12-09-1ecfc3f7|2026-12-09-1ecfc3f7.md]] — as soon as the setup is done continue with the research "also go through articles, news, c
- [[05-Sessions/2026-12-08-1ecfc3f7|2026-12-08-1ecfc3f7.md]] — this is the ppt we need to submit along with the video demonstrating our hardware prototyp
- **2026-12-08:** [[05-Sessions/2026-12-08-knowledge-base-init|Knowledge Base Initialization & Full Repository Comprehension]] — Onboarded `PranRakshak` via `ctx init`, audited all hardware/CAD/FEA/PDF artifacts, authored `SEC-00`–`SEC-08` notes and `ADR-001`–`ADR-010`.
<!-- knowledge-os:sessions:end -->
