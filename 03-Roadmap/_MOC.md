---
type: moc
project: "PranRakshak"
section: "03-Roadmap"
sectionId: "SEC-04"
status: active
updatedAt: "2026-12-08T20:34:00+05:30"
tags:
  - moc
  - roadmap
  - project/pranrakshak
  - sec-04
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[STATE|⚡ State]] · [[01-Architecture/_MOC|🏗️ 01 Architecture]] · [[02-Track-Record/_MOC|📜 02 Track Record]] · [[DECISIONS|⚖️ Decisions]] · **[[03-Roadmap/_MOC|🗺️ 03 Roadmap]]** · [[04-Research/_MOC|🔬 04 Research]] · [[05-Sessions/_MOC|📝 05 Sessions]] · [[06-Operations/_MOC|⚙️ 06 Operations]] · [[07-Archive/_MOC|📦 07 Archive]]

# 🗺️ [SEC-04] Roadmap, Blockers & Stage 3 Plan

Actionable engineering roadmap moving PRAN RAKSHAK from Stage 2 design evidence (`aa3cd49`) to a reconciled, fabricated, calibrated, and field-demonstrated Stage 3 prototype.

## Notes in This Section

| Note | Scope |
|---|---|
| [[03-Roadmap/Open-Engineering-Blockers]] | Prioritized register of all 11 open technical blockers (`BLK-01`–`BLK-11`) across hardware, power, sensors, CAD/FEA, firmware, and gateway |
| [[03-Roadmap/Stage-3-Fabrication-And-Validation-Plan]] | 4-Month Fabrication & Field Demo Plan (Oct 2026 – Jan 2027) with exit criteria and bench/corridor test protocols |

## Master Phase Board

| Phase | Target Window | Primary Goal | Status |
|---|---|---|---|
| **Stage 2 Design & Evidence** | Oct 2026 | Concept, CAD STEP, 4-sheet KiCad schematic + ERC, PCB carrier + DRC, preliminary lid FEA, Stage 2 PDF | ✅ **Done** (`aa3cd49`) |
| **Rev B Hardware Convergence** | Month 1 (Pre-Fab) | Close `BLK-01`–`BLK-07`: unify schematic & PCB, resolve DRC/footprints, lock H2S AFE & power/CO trade-offs, procure & calibrate sensors | 🔴 **Next Up (Blocked on `BLK-01`)** |
| **Node & Gateway Bring-Up** | Month 2 | Close `BLK-08`–`BLK-10`: fabricate & assemble 4 fixed nodes + helmet unit, write ESP32-C3 firmware & RPi 4 Mosquitto gateway + OLED/siren | ⬜ Pending |
| **Integration & Corridor Trials** | Month 3 | Multi-node corridor localization, link-loss (<30 s), man-down (30 s), watchdog/brownout, stale packet (>10 s) validation | ⬜ Pending |
| **Soak Test & Stage 3 Demo** | Month 4 | Endurance & drift soak test, full benchmark table, rehearsed Vishwakarma Stage 3 demonstration | ⬜ Pending |
