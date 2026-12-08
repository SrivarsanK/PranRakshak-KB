---
type: state
project: "PranRakshak"
section: "00-Home"
sectionId: "SEC-00"
status: active
updatedAt: "2026-12-08T21:45:00+05:30"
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

- **Active Focus — BLE + Active-Airflow Gas-Leak Pinpointing & Mine Digital Clone Specs Written (`SEC-01`):**
  - Authored complete architecture & mathematical specifications in Obsidian Vault (strictly zero code added to git repo yet):
    1. [[01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec]] — Fixed ESP32-C3 (`3.2 V LiFePO4` + continuous `<5 mW` electrochemical $\text{CO}/\text{H}_2\text{S}$ + low-power $\text{CH}_4$ + I2C MEMS $\Delta P$ Pitot + `85 dB` local alarm), exact `11-byte` unsegmented BLE Mesh wire protocol (`0xC1..0xC4` with `8-byte` payloads), `10 Hz` on-node $\tau_s$ deconvolution & $\int u\,\mathrm{d}t$ flush integral (`1 cm` resolution `disp_cm`), MAP fusion with Taylor dispersion slope & Node-C auto-calibration, fault matrix, and 2-scale validation protocol.
    2. [[01-Architecture/Mine-Digital-Clone-And-Simulator-Spec]] — Offline Raspberry Pi 4 (`<4.5 W`) FastAPI + SQLite WAL + WebSocket architecture sharing the **exact `8-byte` binary BLE payload boundary** across Live BLE Hardware, 1D Finite-Volume Taylor-ADE + Fan-Inertia + Emslie BLE Simulator, and Hybrid Hardware-in-the-Loop mode, rendered on a `<150 KB` HTML5 Canvas/SVG `2D Statutory Schematic ↔ 2.5D Axonometric Isometric` Specialist Console.
  - Logged settled decisions `ADR-011` through `ADR-014` in [[DECISIONS]] and completed 5-note research corpus in [[04-Research/_MOC]] (including [[04-Research/First-Principles-Deep-Whys]]).
- **Repository (`PranRakshak`, branch `main` @ `aa3cd49`, synced cleanly with `origin/main`):**
  - Clean working tree (`git status` empty); Stage 2 deliverables preserved untouched.

## Next Decision Gate

- **User Spec Review Gate (before implementation plan / coding):**
  - Review [[01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec]] and [[01-Architecture/Mine-Digital-Clone-And-Simulator-Spec]].
  - Once approved, create implementation plan (`writing-plans`) to build **Phase 1: Mine Digital Clone + 1D Taylor-ADE Physics Simulator + Pinpointing Solver** (followed by ESP32-C3 BLE Mesh firmware).

## Open Questions

- **Q1 (Spec Review):** Any adjustments needed to the `11-byte` BLE Mesh wire protocol, $\int u\,\mathrm{d}t$ MAP fusion math, or `2D + 2.5D Isometric` Digital Clone layout before writing the implementation plan?
- **Q2 (NotebookLM Sync):** Ready to run `nlm login` + `ctx sync --all` to sync all 29 Obsidian notes into a dedicated PranRakshak NotebookLM brain?

## Recent Sessions

<!-- knowledge-os:sessions:start -->
- [[05-Sessions/2026-12-08-1ecfc3f7|2026-12-08-1ecfc3f7.md]] — how do i share obsidian notes to my teammates (i will be doing more research tomorrow as i
- **2026-12-08:** [[05-Sessions/2026-12-08-knowledge-base-init|Knowledge Base Initialization & Full Repository Comprehension]] — Onboarded `PranRakshak` via `ctx init`, audited all hardware/CAD/FEA/PDF artifacts, authored `SEC-00`–`SEC-08` notes and `ADR-001`–`ADR-010`.
<!-- knowledge-os:sessions:end -->
