---
type: architecture
project: "PranRakshak"
section: "01-Architecture"
sectionId: "SEC-01"
status: active
updatedAt: "2026-12-08T20:32:00+05:30"
tags:
  - architecture
  - safety
  - fmea
  - intrinsic-safety
  - reliability
  - project/pranrakshak
  - sec-01
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[01-Architecture/_MOC|← Back to 01 Architecture]] · [[02-Track-Record/_MOC|02 Track Record →]]

# Safety, Design FMEA & Intrinsic-Safety Gap Analysis

> [!caution] Critical Hazardous-Atmosphere Boundary
> **No design artifact in PRAN RAKSHAK is intrinsically safe (IS / Ex ia / MSHA / DGMS certified) or safe for deployment in explosive methane/coal-dust atmospheres.**
> All current schematics, PCB drafts, CAD files, and FEA studies are strictly **non-hazardous bench prototypes**.

---

## 1. Design FMEA & Planned Embedded Protections

Consolidated from `docs/stage-2-submission-updated.pdf` (pp. 20–26) and `README.md`. All software mitigations below are **specified requirements pending firmware/gateway implementation** (`BLK-09`, `BLK-10`).

| Failure Mode | Potential Hazard / Effect | Planned Embedded / System Fail-Safe |
|---|---|---|
| **Gas sensor drift or dead/stuck sensor** (MQ-4 / MQ-7B / H2S) | False "safe" reading keeps worker in toxic/explosive zone | Baseline-drift check on boot; reading flat-lined/stuck for **>60 s** triggers explicit **`SENSOR FAULT`** alert (node must **never** display "safe" on fault); multi-point calibration & plausibility checks |
| **Node loses gateway link** (tunnel bends / branches / RF blockage) | Worker unlocatable; central warnings delayed | On-node ESP32-C3 threshold evaluation drives local buzzer/vibration/OLED immediately with zero server dependency; auto-reconnect + MQTT QoS 1 retries; gateway flags node **`LOST`** if last-seen **>30 s** |
| **Stale or clock-skewed packets** | Wrong worker localization or erroneous leak-source attribution | Capture-timestamp every reading on node; sync node clocks; gateway discards packets **>10 s old** before localization |
| **Power drop, low battery, or brownout** | Sudden node or sensor shutdown underground | Continuous `BAT_ADC` monitoring (`GPIO4`), low-power warning, hardware watchdog timer, brownout detector, reset diagnostics, controlled shutdown |
| **False or missed alarms** | Worker ignores alerts (alarm fatigue) or fails to evacuate | Signal filtering, threshold validation, startup alarm self-tests, calibrated reference-gas thresholds |
| **Gateway / Raspberry Pi server failure** | Loss of central supervision and map | Preserve autonomous node-level hazard alarms; gateway health monitoring + offline local buffering |
| **Ventilation shift or poor node placement** | Inaccurate airflow leak-source prediction or blind zones | Map tunnel layout prior to placement; measure airflow direction/velocity regularly; revert dispersion model to historical ventilation baseline if anemometers clog |

---

## 2. Unresolved Ignition & Electrical Safety Gaps (Why Current Rev A Is Bench-Only)

Documented directly in `hardware/kicad/Design_Notes.md` and `hardware/pcb/PRAN_RAKSHAK_RevA_README.md`:

| Ignition / Safety Hazard | Current Rev A State | Required Engineering / Certification Path |
|---|---|---|
| **Hot Metal-Oxide Heaters (`S1`, `S2`)** | MQ-4 (~1 W) and MQ-7B run continuous/cycled resistive heaters above methane ignition thresholds if housing breaches | Replace with certified low-power electrochemical / pellistor / NDIR modules inside qualified flameproof sintered-metal arrestors (IEC 60079-1 / 60079-11) |
| **Electromechanical Relay Arcing (`K1`)** | Omron G5V-1 SPDT switches MQ-7B heater rail (`5 V`/`1.5 V`) — mechanical contact arcing | Eliminate mechanical relay completely (use solid-state switching or eliminate heated MQ-7B altogether) |
| **LiPo Energy & Stored Reactance** | 3.7 V 2500 mAh LiPo (`9.25 Wh`), `F1` ordinary 3 A fuse (not IS barrier), boost inductor `L1` (`1 µH`), bulk capacitors (`C7–C10`, `C12`, `C16`, `C19` up to 100 µF) | Requires IEC 60079-11 energy-limiting series resistors/Zener barriers, potting/encapsulation, fault-counted current/voltage limits, and certified IS battery pack |
| **TP4056 NTC Short-to-Ground Gap (`BLK-07`)** | Open NTC stops charging, **but a short to GND on `TEMP` disables thermal monitoring** | Add independent NTC-short detection / window comparator or upgrade to full JEITA-compliant charger IC with fault reporting before any unattended charging |
| **Input Reverse Polarity & ESD** | `J2` battery pack has no electronic reverse-polarity protection; ADC dividers (`150k/100k`) are not surge/ESD clamps; exposed sensor headers on PCB carrier | Add keyed connectors + P-MOSFET/ideal-diode reverse protection + TVS ESD diodes on USB/external harnesses |
| **PCB Carrier Back-Powering (`J1` `VBAT_RAW`)** | On standalone PCB, `VBAT_RAW` feeds `GPIO4` via `100k/100k` even when external `3V3` is powered off | Add switched high-side divider or high-impedance clamp-safe buffer so battery sense cannot back-power unpowered MCU ESD diodes |
| **Enclosure Dust, Slurry & Sealing** | `VKA2026.step` has no gasket, no verified UL94 V-0 PC-ABS, no anti-static surface resistivity check, and SPS30 fan conflicts with IP67 | Redesign mechanical housing with hydrophobic PTFE membrane + dual-stage sintered flame arrestor, qualified anti-static enclosure material, and third-party IP67/drop tests |

---

## 3. Bench Testing Pre-Flight Checklist (Mandatory Before First Power-Up)

From `hardware/kicad/Design_Notes.md`:
1. Confirm exact procured TP4056 IC revision (`1100/RPROG` vs `1200/RPROG`) and verify charge current, `4.2 V` termination, and NTC open/short fault behavior using a **battery simulator** before attaching a real LiPo.
2. Disconnect all gas sensors (`S1`, `S2`, `J4`); power boost converter `U3` into a dummy load and trim `RV1` to **`5.000 V`** (confirm `4.90–5.10 V` across battery voltage and load).
3. Verify `U4` (`LDL1117S33R`) and `U5` (`TLV1117-15`) startup stability and thermal rise under peak Wi-Fi + motor + relay coil load.
4. Test ESP32-C3 boot/download behavior with `SW4` (`PANIC_N`) released and pressed.
5. Never hot-plug gas modules or connect a bare electrochemical H2S cell to `J4`.
6. Charge exclusively in a non-hazardous, attended bench area with `SW3` in `CHARGE` position.
