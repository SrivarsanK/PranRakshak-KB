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
updatedAt: "2026-12-08T21:44:00+05:30"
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

> [!abstract] Project Snapshot (Verified 2026-12-08)
> - **Core System:** Offline underground mine & industrial-corridor gas-leak localization platform combining **dense ESP32-C3 BLE Mesh sensing nodes** and an **on-site Raspberry Pi 4 gateway + Mine Digital Clone** — detecting $\text{CH}_4$, $\text{CO}$, $\text{H}_2\text{S}$ threshold/slope surges, sounding immediate local worker alarms (`<5 s` `[Node A, Node B]` bracket), and **pinpointing exact meter leak coordinates ($\hat{x}_s \pm \sigma_x$) via safe unidirectional VoD airflow step-up + local $\int u\,\mathrm{d}t$ flush integration**.
> - **Master Design Specs (Ready for Review):**
>   - [[01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec|📐 BLE + Active-Airflow Gas-Leak Pinpointing Spec]]
>   - [[01-Architecture/Mine-Digital-Clone-And-Simulator-Spec|🖥️ Mine Digital Clone (2D + 2.5D Isometric) & Physics Simulator Spec]]
> - **Competition & Team:** Vishwakarma Awards 2026–27 (Stage 2 → Stage 3) · **Theme 5: Sustainable Mining — Worker Health, Safety & Environmental Hazard Tracking** · **Team Codemium** (`VK26-IITH-SM-0275`) · Leader: **Kaaviya Varshini V**
> - **Repository:** `C:/Users/Srivarsan/Desktop/PranRakshak` ([GitHub `SrivarsanK/PranRakshak`](https://github.com/SrivarsanK/PranRakshak)) · **Branch:** `main` (`aa3cd49`, 11 commits, clean working tree)
> - **Database Views:** [[PranRakshak.base|📊 Open PranRakshak Bases Dashboard]]

---

## 🎯 Honest Evidence Maturity Matrix

A core engineering principle of PRAN RAKSHAK ([[DECISIONS#ADR-002 · Strict Evidence Honesty & Template-Example Exclusion|ADR-002]]) is separating **verified repository artifacts** from **design specifications** and **open blockers**:

| Domain | Artifact | Status | Key Note / Limitation |
|---|---|---|---|
| **BLE Leak-Pinpointing Spec** | [[01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec]] | ✅ **Spec Complete (No Code Yet)** | `11-byte` unsegmented BLE Mesh protocol, `10 Hz` $\tau_s$ deconvolution + $\int u\,\mathrm{d}t$ integral, MAP fusion, `LiFePO4` + solid-state Pitot node BOM |
| **Mine Digital Clone Spec** | [[01-Architecture/Mine-Digital-Clone-And-Simulator-Spec]] | ✅ **Spec Complete (No Code Yet)** | Offline RPi 4 (`<4.5 W`) FastAPI + SQLite + 1D Finite-Volume Taylor-ADE simulator + `2D ↔ 2.5D Isometric` specialist console |
| **Case Studies & Literature** | [[04-Research/_MOC\|Research Corpus (`04-Research/`)]] | ✅ **Grounded & Cited** | `57` PDFs + `184` web articles (`D1`–`D7` dossiers, Master Source Index, Telangana/TN/Pan-India disasters, Taylor/STE/BLE calibration) |
| **Schematic (Stage 2 Rev A)** | 4-sheet KiCad 10 project (`hardware/kicad/`) | ✅ **0 ERC errors**, 125 netlist checks | ⚠️ 68 unassigned footprints; wearable-helmet variant (`2.4–3.1 h` runtime, `150 s` `MQ-7B` cycle) |
| **PCB Draft (Stage 2 Rev A)** | Standalone 2-layer 52 × 88 mm carrier (`hardware/pcb/`) | ❌ **Fails native DRC** (`5` err, `56` warn, `33` unconn.) | ❌ Divergent circuitry (`ADS1115`, no charger/regulators) — unsynchronized with schematic |
| **CAD & Lid FEA** | `cad/VKA2026.step` + `simulation/lid-pressure/` | ✅ 4 solved P2 meshes (`42,564` DOFs, `<2%` conv.) | ⚠️ `100 × 70 × 25 mm` housing; assumed polymer (`E=2000 MPa`), `10 N` load, non-IS bench prototype |

---

## 🧭 Section Directory (Jump Anywhere)

| Marker | Section | What Lives Here | Primary Entry |
|---|---|---|---|
| `SEC-00` | ⚡ **Live Handoff** | Current git HEAD (`aa3cd49`), written BLE & Digital Clone specs awaiting review, recent sessions | [[STATE]] |
| `SEC-01` | 🏗️ **01 Architecture** | BLE Leak-Pinpointing Spec, Mine Digital Clone Spec, Stage 2 KiCad schematic, PCB DRC diff, CAD/FEA, Safety/FMEA | [[01-Architecture/_MOC]] |
| `SEC-02` | 📜 **02 Track Record** | Page-by-page Stage 2 PDF provenance, excluded template claims, SHA-256 verification audit, 11-commit ledger | [[02-Track-Record/_MOC]] |
| `SEC-03` | ⚖️ **Decisions (ADRs)** | Settled hardware, power, BLE protocol, localization math, Digital Clone, and evidence ADRs (`ADR-001`–`ADR-014`) | [[DECISIONS]] |
| `SEC-04` | 🗺️ **03 Roadmap** | Prioritized 11-blocker register (`BLK-01`–`BLK-11`) & Stage 3 fabrication/validation plan | [[03-Roadmap/_MOC]] |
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
