---
type: moc
project: "PranRakshak"
section: "04-Research"
sectionId: "SEC-05"
status: active
updatedAt: "2026-12-08T21:32:00+05:30"
tags:
  - moc
  - research
  - project/pranrakshak
  - sec-05
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[STATE|⚡ State]] · [[01-Architecture/_MOC|🏗️ 01 Architecture]] · [[02-Track-Record/_MOC|📜 02 Track Record]] · [[DECISIONS|⚖️ Decisions]] · [[03-Roadmap/_MOC|🗺️ 03 Roadmap]] · **[[04-Research/_MOC|🔬 04 Research]]** · [[05-Sessions/_MOC|📝 05 Sessions]] · [[06-Operations/_MOC|⚙️ 06 Operations]] · [[07-Archive/_MOC|📦 07 Archive]]

# 🔬 [SEC-05] Technical Research, Case Studies & Literature

Authoritative knowledge base of **Indian gas & mine accident case studies**, **peer-reviewed advection-dispersion / inverse source-localization / BLE waveguide literature**, **target audience & feasibility verdict**, **first-principles deep causal "Why's"**, and verified component datasheets.

## Notes in This Section

| Note | Scope |
|---|---|
| [[04-Research/First-Principles-Deep-Whys]] | Complete causal "5 Whys" & first-principles breakdown: why legacy systems miss leaks, why passive ppm fails ($Q$-vs-$x_s$), why stored-slug flush $\int u\,\mathrm{d}t$ works, why acoustic-vs-wind separation defeats BLE lag, hardware/sensor whys, and regulatory wedge whys |
| [[04-Research/Indian-Gas-And-Mine-Accident-Case-Studies]] | Real-world gas leaks & underground disasters across **Hyderabad/Telangana** (SCCL Adriyala TBGMS lag, SRP-3 Mancherial, SLBC tunnel, Pashamylaram), **Tamil Nadu** (NLC Neyveli twin blasts, Tiruvallur/Ennore $\text{NH}_3$, Hosur $\text{H}_2\text{S}$), and **Pan-India DGMS inquiries** (Chinakuri, Dhori, New Kenda, Bhatdih–Nagda, Anjan Hill, Jharia, SAIL Bhilai/Rourkela) |
| [[04-Research/Literature-Review-Gas-Leak-Localization]] | Peer-reviewed physics & math: Taylor (1954) turbulent dispersion, Bakke–Leach $\text{CH}_4$ roof layering, Hutchinson et al. (2017) & EnKF/sparse STE inversion, integral displacement upgrade $\int u\,\mathrm{d}t = L - x_s$, IIT-ISM VoD, and Emslie et al. (1975) `2.4 GHz` tunnel waveguide corner loss |
| [[04-Research/Audience-Feasibility-And-Gap-Analysis]] | Strategic verdict: **3-Horizon Core Audience Wedge** (civil tunnels & industrial ducts today → R&D pilots → CIMFR/DGMS-certified OEM coal licensing), **~80% tacklable today vs ~20% hard boundary**, exact 2-stage progressive alerting + integral solution, and production gap roadmap |
| [[04-Research/References-And-Datasheets]] | Stage 2 PDF bibliography (`[1]`–`[6]` + PMC refs), verified KiCad/PCB IC & sensor datasheets, and Gmsh/scikit-fem FEA references |
| [[04-Research/papers/CATALOG]] | **57 Verified Full-Text PDFs (`04-Research/papers/`):** Keyword-gated peer-reviewed papers across dispersion/friction (`B1`), inverse localization (`B2`), methane/VoD (`B3`), BLE tunnel RF (`B4`), lab ventilation rigs (`B5`), gas WSNs/sensors (`B6`), and real-world mine disaster/government-inquiry/digital-twin/WSN/gas-leak case studies (`B7`, `CS_*.pdf`) — ready for Carbon Orchestrator extraction |
| [[04-Research/web-corpus/CATALOG]] | **184 Scraped Full-Text Articles (`209,617` Words) + 217 Harvested Links (`04-Research/web-corpus/`):** News, official PIB/RSHQ/MSHA bulletins, disaster dossiers, commercial VoD/BLE/Digital Twin articles & tech docs across Telangana/Hyderabad (`W1`), Tamil Nadu (`W2`), Pan-India DGMS/PIB (`W3`), Global Mine Disasters (`W4`), Industry VoD/BLE/DT (`W5`), Sensors/Safety Docs (`W6`), and Wikipedia Dossiers (`W7`) — Firecrawl-enriched & Carbon Orchestrator ready |

## High-Value Deep Research Queue (`ctx research`)

Run any of these directly from the repo root to save cited Markdown reports here and sync to NotebookLM:
1. `ctx research "Low-power electrochemical CO and H2S modules with buffered 3.3V output for ESP32-C3 mine helmet node"` *(targets `BLK-04`, `BLK-05`, `BLK-06`)*
2. `ctx research "Low-power CH4 methane sensing alternatives to MQ-4 for 8-hour 2500mAh LiPo wearable monitor"` *(targets `BLK-04`)*
3. `ctx research "JEITA single-cell LiPo charger IC with power-path and NTC short detection replacing TP4056"` *(targets `BLK-07`)*
4. `ctx research "Underground mine tunnel 2.4 GHz Wi-Fi vs BLE Mesh vs sub-GHz LoRa propagation and RSSI zone localization"` *(targets `BLK-09`, `BLK-10`)*
5. `ctx research "IEC 60079-11 intrinsic safety fundamentals and UL94 V-0 PC-ABS enclosure design for portable gas detectors"` *(targets `BLK-08` & safety roadmap)*
