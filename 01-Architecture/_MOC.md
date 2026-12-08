---
type: moc
project: "PranRakshak"
section: "01-Architecture"
sectionId: "SEC-01"
status: active
updatedAt: "2026-12-08T21:44:00+05:30"
tags:
  - moc
  - architecture
  - project/pranrakshak
  - sec-01
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[STATE|⚡ State]] · **[[01-Architecture/_MOC|🏗️ 01 Architecture]]** · [[02-Track-Record/_MOC|📜 02 Track Record]] · [[DECISIONS|⚖️ Decisions]] · [[03-Roadmap/_MOC|🗺️ 03 Roadmap]] · [[04-Research/_MOC|🔬 04 Research]] · [[05-Sessions/_MOC|📝 05 Sessions]] · [[06-Operations/_MOC|⚙️ 06 Operations]] · [[07-Archive/_MOC|📦 07 Archive]]

# 🏗️ [SEC-01] Architecture & System Design

Authoritative engineering blueprint of **PRAN RAKSHAK** across the **BLE + Active-Airflow Gas-Leak Pinpointing System**, **Offline Mine Digital Clone & Physics Simulator**, and the published Stage 2 electrical/mechanical/FEA design baselines.

## Core Next-Gen Specifications (Active Focus)

| Specification | Scope & Key Contents |
|---|---|
| [[01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec]] | **Master Pinpointing & BLE Spec:** Fixed ESP32-C3 (`LiFePO4` + continuous gas + MEMS $\Delta P$ Pitot) + Raspberry Pi 4 architecture, exact `11-byte` unsegmented BLE Mesh wire protocol (`0xC1..0xC4`), `10 Hz` on-node $\tau_s$ deconvolution & $\int u\,\mathrm{d}t$ integral math, MAP Taylor-slope fusion, Node-C auto-calibration, fault matrix, and 2-scale validation |
| [[01-Architecture/Mine-Digital-Clone-And-Simulator-Spec]] | **Master Digital Clone & Simulator Spec:** Offline RPi 4 (`<4.5 W`) FastAPI + SQLite + WebSocket stack, packet-identical Live/Sim/Hybrid bus, `mine_topology.json` schema, 1D Finite-Volume Taylor-ADE + Fan-Inertia + Emslie BLE Simulator, and `2D Statutory Schematic ↔ 2.5D Isometric` Canvas/SVG Specialist UI |

## Stage 2 Baseline & Hardware Artifacts

| Note | Scope & Key Artifacts |
|---|---|
| [[01-Architecture/System-Architecture]] | Stage 2 problem statement, user journey, Helmet Node + Fixed Nodes + Raspberry Pi 4 Offline Gateway overview, target specs vs gaps |
| [[01-Architecture/Hardware-Schematic-RevA]] | 4-sheet KiCad 10 schematic (`hardware/kicad/`), ESP32-C3 pin map, power tree math, gas/dust/IMU conditioning, battery endurance calculation (`2.4–3.1 h`), ERC verification |
| [[01-Architecture/PCB-Carrier-Draft]] | Standalone 52 × 88 mm 2-layer carrier (`hardware/pcb/`), ADS1115 + J1–J13 pinouts, Schematic-vs-PCB Reconciliation Diff Matrix, native KiCad 10 DRC breakdown |
| [[01-Architecture/Mechanical-CAD-And-FEA]] | `VKA2026.step` (`MineSense_Presentation_Assembly`, 100 × 70 × 25 mm), packaging mismatch vs 52 × 88 × 28 mm target, Gmsh + scikit-fem P2 lid FEA convergence & verification |
| [[01-Architecture/Safety-FMEA-And-Reliability]] | Stage 2 Design FMEA, embedded fail-safes (>60 s drift fault, >30 s lost node, >10 s stale cutoff), local alert independence, and intrinsic-safety / Ex gap analysis |

## Embedded Engineering Visuals (`01-Architecture/assets/`)

- `pran-rakshak-banner.png` — Concept cover illustration (`INDEX.md`)
- `esp32-c3-overview.png` — Main KiCad 10 ESP32-C3 controller sheet (`Hardware-Schematic-RevA.md`)
- `pcb-overview.png` — Standalone 52 × 88 mm PCB carrier copper/placement preview (`PCB-Carrier-Draft.md`)
- `assembly-overview.jpeg`, `assembly-wiring.jpeg`, `enclosure-components.jpeg` — CAD assembly workspace captures (`Mechanical-CAD-And-FEA.md`)
- `setup.png`, `convergence.png`, `response.png` — Solved Gmsh/scikit-fem lid FEA plots (`Mechanical-CAD-And-FEA.md`)
