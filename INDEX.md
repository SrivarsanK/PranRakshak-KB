---
type: project-index
project: "PranRakshak"
section: "00-Home"
sectionId: "SEC-00"
status: active
stage: "Vishwakarma Awards 2026-27 · Stage 2 → Stage 3 BLE Leak Pinpointing & Digital Clone"
team: "Team Codemium"
teamId: "VK26-IITH-SM-0275"
repoPath: "C:/Users/Srivarsan/Desktop/PranRakshak"
notebookId: "cb64a3ed-66ca-4fd2-86ce-000639111ed5"
createdAt: "2026-12-08T14:55:47.913Z"
updatedAt: "2026-12-09T23:14:00+05:30"
tags:
  - project
  - project/pranrakshak
  - moc
  - sec-00
  - hardware
  - mining-safety
  - digital-twin
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> **[[INDEX|🏠 Home]]** · [[STATE|⚡ State]] · [[01-Architecture/_MOC|🏗️ 01 Architecture]] · [[02-Track-Record/_MOC|📜 02 Track Record]] · [[DECISIONS|⚖️ Decisions]] · [[03-Roadmap/_MOC|🗺️ 03 Roadmap]] · [[04-Research/_MOC|🔬 04 Research]] · [[05-Sessions/_MOC|📝 05 Sessions]] · [[06-Operations/_MOC|⚙️ 06 Operations]] · [[07-Archive/_MOC|📦 07 Archive]]

# 🏠 PRAN RAKSHAK — Master Control Hub

![[01-Architecture/assets/pran-rakshak-banner.png]]

> [!abstract] Project Snapshot (Verified 2026-12-09)
> - **Core System:** Offline wall-mounted underground mine & industrial-corridor gas-leak localization platform (`ADR-016`, `ADR-017`) combining **fixed ESP32-C3 BLE Mesh wall nodes + dedicated USB Portal Bridge** and an **offline Python FastAPI/SQLite Gateway + 5-Page Graphite Specialist Mine Control Portal** — detecting gas threshold/slope surges, sounding immediate local alarms (`<5 s` `[Node A, Node B]` bracket), and **pinpointing exact meter leak coordinates ($\hat{x}_s \pm \sigma_x$) via safe unidirectional VoD airflow step-up + on-node $\int u\,\mathrm{d}t$ flush integration + 5-gate 1D-FVM MAP solver**.
> - **Master Design Specs & Field Build Guides:**
>   - [[01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec|📐 BLE + Active-Airflow Gas-Leak Pinpointing Spec]] · [[01-Architecture/Mine-Digital-Clone-And-Simulator-Spec|🖥️ Mine Digital Clone (2D + 2.5D Isometric) & Physics Simulator Spec]]
>   - [[03-Roadmap/Hackathon-Build-Plan|🛠️ Dec 9–20 Hackathon Build Plan]] · `03-Roadmap/PRAN-RAKSHAK-Hardware-Setup-Guide.pdf` (6 pp.) · `03-Roadmap/PRAN-RAKSHAK-Budget-And-Cost-Cut-Plan.pdf` (4 pp.)
> - **Competition & Team:** Vishwakarma Awards 2026–27 (Stage 3 Functional Prototype, due **Dec 20, 2026**) · **Theme 5: Sustainable Mining — Worker Health, Safety & Environmental Hazard Tracking** · **Team Codemium** (`VK26-IITH-SM-0275`) · Leader: **Kaaviya Varshini V**
> - **Repository:** `C:/Users/Srivarsan/Desktop/PranRakshak` ([GitHub `SrivarsanK/PranRakshak`](https://github.com/SrivarsanK/PranRakshak)) · **Branch:** `main` (`a0aae1b`, `41` commits, `43/43` pytest PASS, Phase 2 cleanly archived in `phase-2/`)
> - **Database Views:** [[PranRakshak.base|📊 Open PranRakshak Bases Dashboard]]

---

## 🎯 Honest Evidence Maturity Matrix

A core engineering principle of PRAN RAKSHAK ([[DECISIONS#ADR-002 · Strict Evidence Honesty & Template-Example Exclusion|ADR-002]]) is separating **verified repository artifacts** from **pending physical hardware measurements**:

| Domain | Artifact | Status | Key Note / Limitation |
|---|---|---|---|
| **Phase 3 Gateway & 5-Gate Solver** | `gateway/` + `topologies/` + `tests/` | ✅ **Built & Verified (`43/43` pytest)** | `11B` BLE codec (`0xC1–0xC4`), SHA-256 WAL blackbox + ops tables, `analytics.py`, 1D-FVM twin, **25/25** Stage A/B Monte Carlo (`0.130 m` / `7.22%` median error), `LIVE` HTTP `403` lock |
| **Phase 3 5-Page Specialist Portal** | `web/` (`140.95 KiB` CRLF, `0` CDNs) | ✅ **Built & Verified (Playwright + Live Chrome)** | Unslopped Graphite Light/Dark UI (`Overview`/`Sensors`/`Health`/`Forecast`/`Logs`), `1`–`5` & `T` keys, map click-through, `0` WCAG AA / console errors (`1440`/`1280`/`1840`/`375px`) |
| **Phase 3 ESP32-C3 Edge Firmware** | `firmware/` (`common/`, `sensor_node/`, `portal_bridge/`) | ✅ **Host-Compiled & Parity-Verified** | ISO C11 `10 Hz` Savitzky–Golay + `T90/2.3026` DSP compiled `/std:c11 /W4 /WX` (`0` warnings), bit-exact `8B` PDU & `20B` CRC-16 parity; awaiting physical ESP32-C3 flashing |
| **Physical `3.0 m Ø110 mm` PVC Rig** | `03-Roadmap/PRAN-RAKSHAK-Hardware-Setup-Guide.pdf` | 🟡 **Procurement & Assembly (`Dec 10–19`)** | `₹3,575–₹4,445` PoC BOM locked; requires physical `N ≥ 18` bench trials (`LIVE BLE HARDWARE LOCK`) + 2 videos + Team ID/Date Card photo before Dec 20 |
| **Case Studies & Literature** | [[04-Research/_MOC\|Research Corpus (`04-Research/`)]] | ✅ **Grounded & Cited** | `57` PDFs + `184` web articles (`D1`–`D7` dossiers, Master Source Index, Telangana/TN/Pan-India disasters, Taylor/STE/BLE calibration) |
| **Stage 2 Schematic, PCB, CAD & FEA** | Archived intact in `phase-2/` (`9f3a3df`) | 📦 **Archived Stage 2 Baseline** | 4-sheet KiCad Rev A (`0` ERC err, `68` warnings), standalone PCB carrier (`5` DRC err), `VKA2026.step` + 4-mesh P2 lid FEA (`42,564` DOFs, `<2%` conv.) |

---

## 🧭 Section Directory (Jump Anywhere)

| Marker | Section | What Lives Here | Primary Entry |
|---|---|---|---|
| `SEC-00` | ⚡ **Live Handoff** | Current git HEAD (`a0aae1b`), verified Phase 3 software/portal/firmware stack, Dec 10–19 hardware sprint, recent sessions | [[STATE]] |
| `SEC-01` | 🏗️ **01 Architecture** | Phase 3 codebase overview, BLE Leak-Pinpointing Spec, Mine Digital Clone Spec, archived Stage 2 KiCad/PCB/CAD/FEA/FMEA notes | [[01-Architecture/_MOC]] |
| `SEC-02` | 📜 **02 Track Record** | Stage 2 PDF provenance, excluded template claims, Phase 2 & Phase 3 verification audits, 41-commit ledger | [[02-Track-Record/_MOC]] |
| `SEC-03` | ⚖️ **Decisions (ADRs)** | Settled hardware, power, BLE protocol, localization math, Digital Clone, empirical calibration, frugal PoC, and UI ADRs (`ADR-001`–`ADR-017`) | [[DECISIONS]] |
| `SEC-04` | 🗺️ **03 Roadmap** | Master Dec 9–20 Build Plan, 3 TDD plans, 2 printable field PDFs, Stage 3 PPT/Video blueprint, and 11-blocker register (`BLK-01`–`BLK-11`) | [[03-Roadmap/_MOC]] |
| `SEC-05` | 🔬 **04 Research** | First-principles whys, Indian accident case studies, STE/BLE literature review, audience/feasibility verdict, datasheets | [[04-Research/_MOC]] |
| `SEC-06` | 📝 **05 Sessions** | Auto-captured (`Stop` hook) and manual (`ctx note`) engineering session logs | [[05-Sessions/_MOC]] |
| `SEC-07` | ⚙️ **06 Operations** | Reproducible KiCad 10 CLI ERC/DRC, Python 3.12 FEA pipeline, SVG generator, `.gitattributes`, `ctx` CLI & Drive links | [[06-Operations/_MOC]] |
| `SEC-08` | 📦 **07 Archive** | Earlier 26-page Stage 2 PDF vs 29-page update, `MineSense` lineage, and excluded TerraWeed template slides | [[07-Archive/_MOC]] |

---

## 🚦 Live Pulse (Quick Links)

- **🔥 Stage 3 Deliverable (Due Dec 20, 2026):**
  - [[03-Roadmap/Stage-3-PPT-And-Video-Submission-Blueprint|Stage 3 12-Slide PPT & Hardware Demo Video Submission Blueprint]]
- **Review New Core Specifications:**
  - [[01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec|BLE + Active-Airflow Gas-Leak Pinpointing Specification]]
  - [[01-Architecture/Mine-Digital-Clone-And-Simulator-Spec|Mine Digital Clone (2D + 2.5D Isometric) & Physics Simulator Specification]]
- **Research & First-Principles Foundation:**
  - [[04-Research/Master-Source-And-Findings-Index|Master Source, PDF Path & Extracted Findings Index (`293` Sources)]]
  - [[04-Research/Deep-Research-Empirical-Synthesis-And-Audit|Flagship 57-PDF + 184-Article Empirical Synthesis & Spec Audit (`ADR-015`)]]
  - [[04-Research/First-Principles-Deep-Whys|First-Principles Deep Analysis of Why's]]
  - [[04-Research/Indian-Gas-And-Mine-Accident-Case-Studies|Indian Mine & Industrial Gas Leak Case Studies (Telangana, TN & Pan-India)]]
  - [[04-Research/Literature-Review-Gas-Leak-Localization|Literature Review: Advection-Dispersion, STE & BLE Tunnel Propagation]]
  - [[04-Research/Audience-Feasibility-And-Gap-Analysis|Core Audience, Tacklability Verdict & Gap Analysis]]
- **Stage 2 Hardware & Simulation Baselines:** [[03-Roadmap/Open-Engineering-Blockers|11 Blockers (`BLK-01`–`BLK-11`)]] · [[01-Architecture/Hardware-Schematic-RevA|4-Sheet KiCad Schematic]] · [[01-Architecture/PCB-Carrier-Draft|PCB Carrier Draft]] · [[01-Architecture/Mechanical-CAD-And-FEA|VKA2026 CAD & Lid FEA]]

---

## 🔗 Connected Tools & Commands

- **Repo root:** `C:/Users/Srivarsan/Desktop/PranRakshak`
- **Obsidian Folder:** `C:/Users/Srivarsan/Documents/Obsidian Vault/Projects/PranRakshak`
- **Knowledge Base Git Repo:** [GitHub `SrivarsanK/PranRakshak-KB` (Private)](https://github.com/SrivarsanK/PranRakshak-KB) · [[README|📖 Obsidian & Teammate Setup (`README.md`)]] · [[AGENTS|🤖 AI Agent Guide (`AGENTS.md`)]]
- **NotebookLM Brain:** [`cb64a3ed-66ca-4fd2-86ce-000639111ed5`](https://notebook.google.com/notebook/cb64a3ed-66ca-4fd2-86ce-000639111ed5) (`PranRakshak — Project Brain`, synced via `ctx sync --all`)
- **Deep Research:** `ctx research "<topic>"` → writes cited report to `04-Research/` → syncs to NotebookLM
- **Quick Note:** `ctx note "<decision or progress>"` → appends to `05-Sessions/`
- **Check Status:** `ctx status` · **Open in Obsidian:** `ctx open`
