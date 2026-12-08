---
type: roadmap
project: "PranRakshak"
section: "03-Roadmap"
sectionId: "SEC-04"
status: active
updatedAt: "2026-12-08T20:34:00+05:30"
tags:
  - roadmap
  - stage-3
  - fabrication
  - validation
  - project/pranrakshak
  - sec-04
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[03-Roadmap/_MOC|← Back to 03 Roadmap]] · [[04-Research/_MOC|04 Research →]]

# Stage 3 Fabrication & Field Validation Plan

Follows the 4-month roadmap from `docs/stage-2-submission-updated.pdf` (pp. 22–23) mapped directly to PRAN RAKSHAK's verified blockers (`BLK-01`–`BLK-11`).

---

## Month 1 (Oct 2026 Target) — Hardware Convergence, Procurement & Calibration
- **Design Lock:** Reconcile 4-sheet schematic and standalone PCB carrier into unified **Revision B** (`BLK-01`). Resolve all 68 schematic footprints (`BLK-03`), route 100% of PCB nets, fix 5 starved thermals, and pass native KiCad 10 ERC + DRC + schematic parity (`BLK-02`).
- **Component & Safety Closure:** Lock H2S module/AFE (`BLK-06`), resolve TP4056 NTC-short gap (`BLK-07`), and decide MQ-7B vs electrochemical CO / power budget (`BLK-04`, `BLK-05`).
- **Procurement & Quotes:** Collect real vendor quotes and replace the excluded ₹13,630 template BOM with a verified project budget.
- **Sensor Calibration:** Bench-calibrate $\text{CH}_4$, $\text{CO}$, and $\text{H}_2\text{S}$ sensors against certified reference gases (recording baseline $R_0$, temperature/humidity, settling curve, and known error bounds).
- **Publishable Evidence:** Clean Rev B KiCad files, `0`-error ERC/DRC reports, vendor BOM quotes, and reference-gas calibration logs.

## Month 2 (Nov 2026 Target) — Prototype Assembly & Gateway Bring-Up
- **Hardware Bring-Up:** Follow [[01-Architecture/Safety-FMEA-And-Reliability#3. Bench Testing Pre-Flight Checklist (Mandatory Before First Power-Up)|Bench Pre-Flight Checklist]] (battery simulator charger test, dummy-load `5.000 V` boost trim, LDO thermal check, panic/boot strap tests).
- **Node Fleet Assembly:** Assemble **4 fixed sensor nodes** + **1 wearable helmet unit** inside updated enclosures (`BLK-08`).
- **Firmware & Gateway (`BLK-09`, `BLK-10`):**
  - Flash ESP32-C3 telemetry, local alarm, man-down, panic, and watchdog firmware.
  - Provision Raspberry Pi 4 (4 GB) with Mosquitto MQTT broker, local threshold rules, 64 GB microSD offline logger, 1.3" OLED, and 85 dB siren.
- **Phase Exit Criterion:** Every node streams capture-timestamped telemetry to the offline Raspberry Pi gateway, and a gas threshold crossing triggers an immediate local helmet alert with zero external internet connection.

## Month 3 (Dec 2026 Target) — Integration, Fault Injection & Corridor Localization
- **Network & Link-Loss Trials:** Test Wi-Fi/MQTT (and evaluate multi-hop mesh/reconnect behavior) across obstructed corridor bends; verify gateway flags a disconnected node **`LOST` within 30 s** and node continues autonomous local alarms.
- **Man-Down & Distress Trials:** Measure manual panic latency and tune LIS3DH 30-second inactivity man-down detection against normal walking/drilling motion to quantify false-alarm rate.
- **Fault-Injection Suite:**
  - Inject stale packets (>10 s old) → verify gateway discards before localization.
  - Disconnect/clamp gas sensor (>60 s flatline) → verify explicit `SENSOR FAULT` alert (never "safe").
  - Test hardware watchdog hang recovery and supply brownout reset diagnostics.
- **Corridor Localization:** Run multi-node localization trials on a mapped corridor/ventilation blueprint comparing ground-truth worker zone vs gateway reported nearest-node zone.
- **Publishable Evidence:** Timestamped MQTT logs, latency measurements, fault-injection logs, and corridor localization accuracy table.

## Month 4 (Jan 2027 Target) — Endurance Soak Test & Stage 3 Demonstration
- **Long-Duration Soak Test:** Measure real continuous discharge curve, current profile across Wi-Fi/heater/haptic peaks, thermal rise, and multi-hour sensor baseline drift; compare objectively against the 8-hour shift target.
- **Mechanical Verification:** Weigh completed helmet pod against 120 g target; update FEA `study.json` with chosen polymer properties and full assembly constraints; verify environmental sealing/filtration.
- **Stage 3 Rehearsal:** End-to-end live demonstration covering gas threshold alert, panic button, man-down trigger, lost-node flagging, offline logging, and corridor zone tracking.
- **Publishable Evidence:** Soak-test battery & drift plots, final measured vs target scorecard, and Stage 3 demo artifacts.
