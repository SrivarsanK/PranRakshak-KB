---
type: moc
project: "PranRakshak"
section: "04-Research"
sectionId: "SEC-05"
status: active
updatedAt: "2026-12-09T16:30:00+05:30"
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
| [[04-Research/Master-Source-And-Findings-Index]] | **Master Source, PDF Path & Findings Traceability Index (`293` Sources):** Single clickable provenance hub mapping all `33` research PDFs (`B1`–`B6`), `24` case-study PDFs (`B7`), `184` scraped articles (`W1`–`W7`), and `52` additional reference URLs side-by-side with external source links, local PDF/note hyperlinks → paths, `D1`–`D7` findings links, and 1-line extracted findings |
| [[04-Research/Deep-Research-Empirical-Synthesis-And-Audit]] | **Flagship 57-PDF + 184-Article Synthesis & Spec Audit:** Master Before-vs-After parameter ledger ($\kappa_D$, $f_D$, $L_{\text{mix}}$, $T_{90}/2.3026$, `3:1` Venturi Pitot, NIOSH `27–58 dB` corner loss, `L ≤ 25 m`, `Re > 4,500`, `CMR 2017`) + 1958–2026 Indian & global forensic matrix (`ADR-015`) |
| [[04-Research/First-Principles-Deep-Whys]] | Complete causal "5 Whys" & first-principles breakdown: why legacy systems miss leaks, why passive ppm fails ($Q$-vs-$x_s$), why stored-slug flush $\int u\,\mathrm{d}t$ works, why acoustic-vs-wind separation defeats BLE lag, hardware/sensor whys, and regulatory wedge whys |
| [[04-Research/Indian-Gas-And-Mine-Accident-Case-Studies]] | Real-world gas leaks & underground disasters across **Hyderabad/Telangana** (SCCL Adriyala TBGMS lag, SRP-3 Mancherial, SLBC tunnel, Pashamylaram), **Tamil Nadu** (NLC Neyveli twin blasts, Tiruvallur/Ennore $\text{NH}_3$, Hosur $\text{H}_2\text{S}$), and **Pan-India DGMS inquiries** (Chinakuri, Dhori, New Kenda, Bhatdih–Nagda, Anjan Hill, Jharia, SAIL Bhilai/Rourkela) |
| [[04-Research/Literature-Review-Gas-Leak-Localization]] | Peer-reviewed physics & math: Taylor (1954) turbulent dispersion, Bakke–Leach $\text{CH}_4$ roof layering, Hutchinson et al. (2017) & EnKF/sparse STE inversion, integral displacement upgrade $\int u\,\mathrm{d}t = L - x_s$, IIT-ISM VoD, and Emslie et al. (1975) `2.4 GHz` tunnel waveguide corner loss |
| [[04-Research/Audience-Feasibility-And-Gap-Analysis]] | Strategic verdict: **3-Horizon Core Audience Wedge** (civil tunnels & industrial ducts today → R&D pilots → CIMFR/DGMS-certified OEM coal licensing), **~80% tacklable today vs ~20% hard boundary**, exact 2-stage progressive alerting + integral solution, and production gap roadmap |
| [[04-Research/References-And-Datasheets]] | Stage 2 PDF bibliography (`[1]`–`[6]` + PMC refs), verified KiCad/PCB IC & sensor datasheets, and Gmsh/scikit-fem FEA references |
| [[04-Research/papers/CATALOG]] | **57 Verified Full-Text PDFs (`04-Research/papers/`):** Keyword-gated peer-reviewed papers across dispersion/friction (`B1`), inverse localization (`B2`), methane/VoD (`B3`), BLE tunnel RF (`B4`), lab ventilation rigs (`B5`), gas WSNs/sensors (`B6`), and real-world mine disaster/government-inquiry/digital-twin/WSN/gas-leak case studies (`B7`, `CS_*.pdf`) — ready for Carbon Orchestrator extraction |
| [[04-Research/web-corpus/CATALOG]] | **184 Scraped Full-Text Articles (`209,617` Words) + 217 Harvested Links (`04-Research/web-corpus/`):** News, official PIB/RSHQ/MSHA bulletins, disaster dossiers, commercial VoD/BLE/Digital Twin articles & tech docs across Telangana/Hyderabad (`W1`), Tamil Nadu (`W2`), Pan-India DGMS/PIB (`W3`), Global Mine Disasters (`W4`), Industry VoD/BLE/DT (`W5`), Sensors/Safety Docs (`W6`), and Wikipedia Dossiers (`W7`) — Firecrawl-enriched & Carbon Orchestrator ready |

## Domain Deep-Extraction Dossiers (`04-Research/extractions/`)

| Dossier | Coverage | Key Calibrated Findings |
|---|---|---|
| [[04-Research/extractions/D1-Dispersion-Friction-And-Mixing]] | `6` PDFs (`B1`) + `2` Web (`W7`) | Rough rock $\kappa_D = 1.6\text{–}3.5\times$ (`12–33×` w/ cavities), Darcy $f_D = 0.050\text{–}0.100$ (`0.024–0.035` PVC), `Xu (2025)` $L_{\text{mix}}/D_h = 71\text{–}102$ |
| [[04-Research/extractions/D2-Inverse-Gas-STE-And-Localization]] | `8` PDFs (`B2`) | `Xie 2026`/`Hutchinson 2017` static STE limits, `Liu 2022` $n-m+k-1$ cotrees, Low-`Pe` $t_{50}$ FVM inverse, `5` Stage B confidence gates |
| [[04-Research/extractions/D3-Mine-VoD-Methane-And-Lab-Rigs]] | `9` PDFs (`B3`/`B5`) + `24` Web (`W5`/`W7`) | IIT-ISM Tandsi India VoD, `Novella-Rodríguez 2022` `Ø80 mm` PWM rig (`1–3 s`), `Bowling 2011` `Re > 4,500` lab floor, `Li 2023` over-rich interlock |
| [[04-Research/extractions/D4-BLE-Mesh-And-Tunnel-RF-Propagation]] | `7` PDFs (`B4`) + `4` Web (`W6`/`W7`) | NIOSH `Jacksha & Zhou 2016` `27–47 dB` (`VVV`) vs `40–58 dB` (`HHH`) corner loss, `Guan 2012` `0.07–0.09 dB/m`, `Ripple 2026` `L ≤ 25 m` (`97.8%`), `Baert 2018` `11B` unsegmented RTT |
| [[04-Research/extractions/D5-Gas-Sensors-MEMS-Pitot-And-Intrinsic-Safety]] | `3` PDFs (`B6`) + `14` Web (`W6`/`W7`) | $\tau_s = T_{90}/2.3026$ identity, `SDP810` `0.1 Pa` zero floor → `3:1` benchtop Venturi (`9×` ΔP) + `0.7–1.0 m/s` thermal crossover, `CMR 2017` & `IS/IEC 60079-11:2024` |
| [[04-Research/extractions/D6-Indian-Mine-Tunnel-And-Industrial-Forensics]] | `5` PDFs (`CS_India`) + `113` Web (`W1`–`W3`/`W7`) | CSIR-CIMFR (`9` blasts/`202` dead), SCCL Adriyala (`1.0–2.91 m/s`, `100% RH`, `1,200 GPM`), SLBC/Sigachi/Patancheru, Ennore/Tiruvallur/Hosur (`NH3`/`O2` H1 slots), Jharia/SAIL |
| [[04-Research/extractions/D7-Global-Disasters-Reversal-And-Digital-Twins]] | `19` PDFs (`CS`) + `27` Web (`W4`/`W7`) | `Reversal Vent 2025` (`1.22–1.51×` hazard), `SponComb 2020` (brief pulse only), Pike River/UBB/Turkey/Tabas/Grosvenor/Listvyazhnaya, `IEEE IoTJ 2023` BLE vs LoRaWAN |

## High-Value Deep Research Queue (`ctx research`)

Run any of these directly from the repo root to save cited Markdown reports here and sync to NotebookLM:
1. `ctx research "Low-power electrochemical CO and H2S modules with buffered 3.3V output for ESP32-C3 mine helmet node"` *(targets `BLK-04`, `BLK-05`, `BLK-06`)*
2. `ctx research "Low-power CH4 methane sensing alternatives to MQ-4 for 8-hour 2500mAh LiPo wearable monitor"` *(targets `BLK-04`)*
3. `ctx research "JEITA single-cell LiPo charger IC with power-path and NTC short detection replacing TP4056"` *(targets `BLK-07`)*
4. `ctx research "Underground mine tunnel 2.4 GHz Wi-Fi vs BLE Mesh vs sub-GHz LoRa propagation and RSSI zone localization"` *(targets `BLK-09`, `BLK-10`)*
5. `ctx research "IEC 60079-11 intrinsic safety fundamentals and UL94 V-0 PC-ABS enclosure design for portable gas detectors"` *(targets `BLK-08` & safety roadmap)*
