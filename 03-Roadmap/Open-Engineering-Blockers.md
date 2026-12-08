---
type: roadmap
project: "PranRakshak"
section: "03-Roadmap"
sectionId: "SEC-04"
status: active
updatedAt: "2026-12-08T20:34:00+05:30"
tags:
  - roadmap
  - blockers
  - hardware
  - firmware
  - project/pranrakshak
  - sec-04
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[03-Roadmap/_MOC|← Back to 03 Roadmap]] · [[03-Roadmap/Stage-3-Fabrication-And-Validation-Plan|Stage 3 Plan →]]

# Open Engineering Blockers Register (`BLK-01`–`BLK-11`)

Every blocker below is derived directly from verified repository diagnostics (`ERC_Report.json`, `DRC_Report.json`, `Design_Notes.md`, `cad/README.md`, `simulation/lid-pressure/README.md`).

---

## P0 — Fabrication & Architecture Blockers (Must Solve Before Ordering PCBs)

### `BLK-01` · Schematic vs. PCB Carrier Divergence
- **Status:** 🔴 Open (Highest Priority)
- **Root Cause:** `hardware/kicad/` (ESP32-C3 ADC1, onboard TP4056/TPS61023/LDL1117/TLV1117, SPS30 UART, LIS3DH onboard, MQ-7B relay, GPIO8 Panic) and `hardware/pcb/` (ADS1115 I2C ADC, external 3.3 V/5 V power, analog dust placeholder, external IMU header, GPIO10 Panic, buzzer + status LED) are two completely different electrical designs both labeled "Rev A".
- **Decision Required:** Choose **Option A** (single integrated Rev B board merging onboard power + best GPIO map, e.g. Panic on GPIO10 + buzzer + status LED) or **Option B** (explicit 2-board stack: Power/Charger Board + 52 × 88 mm Sensor/MCU Carrier Board, with a matching native `.kicad_sch` for each).
- **Exit Criterion:** Single synchronized `.kicad_pro` / `.kicad_sch` / `.kicad_pcb` pair passing KiCad *Update PCB from Schematic* with `0` schematic parity errors.

### `BLK-02` · Standalone PCB Routing & Native DRC Failures
- **Status:** 🔴 Open
- **Root Cause:** `hardware/pcb/review/DRC_Report.json` reports **5 errors** (`starved_thermal` on `U1` p9, `U2` p3, `C3` p2, `C4` p2, `C5` p2), **33 unconnected items** (broken `3V3`, `SDA`, `SCL`, `GND`, `EN`, `CH4_AIN`, `DUST_AIN`, `PANIC`, `MOTOR_GATE`, `MOTOR_GATE_SRC`, `VBAT_RAW`), **49 `lib_footprint_issues`**, and **7 silkscreen warnings**.
- **Exit Criterion:** Manual/clean routing completion, verified official footprints (Espressif `ESP32-C3-WROOM-02`, TI `ADS1115` VSSOP-10), proper GND stitching vias, and native KiCad 10 DRC = **0 errors, 0 unconnected items**, with no ignored critical checks.

### `BLK-03` · 68 Unassigned Schematic Footprints
- **Status:** 🔴 Open
- **Root Cause:** `hardware/kicad/ERC_Report.json` reports 68 `footprint_filter` warnings across passives (`R1–R29`, `C1–C23`), diodes (`D1–D2`), fuses (`F1–F2`), connectors (`J1–J8`), inductor (`L1`), trimmer (`RV1`), sensors (`S1–S2`), switches (`SW1–SW4`), and LDOs (`U4–U5`).
- **Exit Criterion:** Every BOM part locked to an exact MPN + verified KiCad footprint (matching thermal/voltage/package ratings, e.g., 16 V X7R `C8/C9`, `VOUT`-tabbed `LDL1117S33R` copper pad); KiCad ERC = **0 errors, 0 warnings**.

### `BLK-06` · Unresolved H2S Sensor Cell & Analog Front End (`J4`)
- **Status:** 🔴 Open
- **Root Cause:** Neither the schematic nor PCB contains an electrochemical transimpedance AFE; `J4` is strictly a placeholder contract (`3.3 V`, ≤20 mA, buffered `0–3.3 V` output). Raw bare cells cannot attach directly.
- **Options:** Procure a pre-conditioned 3.3 V H2S electrochemical module (e.g., Winsen ZE03/ZE25/ME3 + UART/analog board, DFRobot Gravity SEN0467 I2C/analog, or Alphasense/SPEC ULPSM-H2S analog board) OR design a dedicated LMP91000 / OPA333 potentiostat AFE around a confirmed 3-electrode cell datasheet.
- **Exit Criterion:** Exact H2S MPN + datasheet locked, connector pinout verified, and bias/gain/range calibrated.

### `BLK-07` · TP4056 NTC Short-to-Ground Safety Gap
- **Status:** 🔴 Open (Release Blocker for Unattended Charging)
- **Root Cause:** In `Power.kicad_sch`, `R9 = 6.8 kΩ` + 10k B3435 NTC gives a ~1–41 °C window, and open NTC stops charging — **but a short to GND on `TEMP` disables TP4056 temperature sensing entirely** (per TP4056 datasheet behavior). Also no reverse-polarity protection on `J2`.
- **Options:** Replace TP4056 with a modern JEITA-compliant charger IC with fault detection and power-path management (e.g., TI BQ24074 / BQ25601 / MCP73871) — which would simultaneously solve `SW3` load-sharing — OR add an independent NTC-short comparator + keyed reverse-polarity P-MOSFET.
- **Exit Criterion:** Verified open-NTC AND short-NTC charge inhibition on bench using a battery simulator.

---

## P1 — Physics & Specification Conflicts (Design Decisions Needed for Stage 3)

### `BLK-04` · Battery Runtime Gap (`2.4–3.1 h` Calculated vs. `8 h` Shift Target)
- **Status:** 🟠 Open (Architectural Trade-Off)
- **Root Cause:** `9.25 Wh` 1S 2500 mAh LiPo → `6.29 Wh` usable @ 5 V (80% DoD × 85% boost eff). Continuous MQ-4 heater (`~1.0 W`) + MQ-7B (`~0.38 W`) + SPS30 (`~0.35 W`) + ESP32-C3 + LDO losses = `2.0–2.6 W` → **`2.4–3.1 hours`**.
- **Paths Forward:**
  1. **Sensor Migration (Best Engineering Fix):** Replace power-hungry metal-oxide MQ-4/MQ-7B heaters with ultra-low-power electrochemical CO/H2S (~mW) + pulsed MEMS/NDIR CH4 sensor, AND move SPS30 dust sensing to AC/larger-battery fixed tunnel nodes.
  2. **Power Architecture Upgrade:** Replace `5 V → 3.3 V` LDO (`U4`, dissipating up to 0.85 W heat) with a high-efficiency synchronous buck-boost directly from the LiPo for `3.3 V`, plus larger cell capacity (e.g., 1S2P 5000 mAh = 18.5 Wh — checking weight target).
  3. **Scoped Stage 3 Demo Disclosure:** If budget forces MQ sensors for Stage 3 bench demo, explicitly document bench runtime vs production electrochemical roadmap.

### `BLK-05` · MQ-7B 150-Second Thermal Cycle vs. `<10 s` CO Alert Target
- **Status:** 🟠 Open (Physics Conflict)
- **Root Cause:** MQ-7B requires 60 s purge @ 5 V + 90 s sense @ 1.5 V (`150 s` cycle), plus mechanical relay `K1` wear/arcing. Polling ADC1 at 1 Hz does **not** produce valid calibrated CO during the 60 s purge or settling window.
- **Paths Forward:** Replace MQ-7B with a continuous-reading electrochemical CO sensor (e.g., Winsen ME2-CO / ZE07-CO / SPEC ULPSM-CO — microwatt draw, <30 s T90 response, zero heater cycling, eliminates `U5` 1.5 V LDO AND `K1` relay!), OR amend CO alert latency spec for MQ-7B bench prototype.

### `BLK-08` · Mechanical Enclosure Size Mismatch, Material Selection & Full FEA
- **Status:** 🟠 Open
- **Root Cause:** `VKA2026.step` measures **`100 × 70 × 25 mm` (+3 mm lid)** vs **`52 × 88 × 28 mm` / 120 g** target; packages only generic ESP32 + 1 gas + temp/humidity; polymer grade, IP67 gasket, flame arrestor ports, and helmet mount are unselected.
- **Exit Criterion:** Parametric CAD matching unified Rev B PCB + battery + actual sensors, selected UL94 V-0 PC-ABS (or equivalent) datasheet properties entered into `simulation/lid-pressure/study.json`, full housing+lid FEA + physical drop/mass/ingress check.

---

## P2 — Software & Environmental Subsystems (Unstarted)

### `BLK-09` · ESP32-C3 Node Firmware
- **Status:** ⬜ Not Started
- **Scope:** ESP-IDF (or Arduino/PlatformIO) firmware implementing:
  - ADC1 eFuse-calibrated sampling (`CH4`, `CO`, `H2S`, `BAT`) with averaging & baseline-drift/60 s flatline fault detection
  - MQ-7B 60 s / 90 s heater state machine (if MQ-7B retained)
  - LIS3DH I2C polling & 30 s man-down inactivity detector (with fall/false-alarm filtering)
  - `PANIC` interrupt/debounce, local threshold alarms (haptic/buzzer/SH1106 OLED) independent of Wi-Fi
  - Wi-Fi auto-reconnect + MQTT QoS 1 publishing (`sensors/<id>/telemetry`, `/status`), `gateway/alerts` subscription, capture timestamps
  - UART0 console disabled cleanly (if SPS30 attached), hardware WDT, brownout detection & reset-cause logging

### `BLK-10` · Raspberry Pi 4 Offline Gateway Software
- **Status:** ⬜ Not Started
- **Scope:** Local Mosquitto MQTT broker (no internet required), Python/Node supervisor service, ≥7-day SQLite/CSV telemetry logger on 64 GB microSD, rule engine (>10 s stale packet rejection, >30 s missing-node detection), nearest-node tunnel-map web/local dashboard, and RPi GPIO driver for gateway 1.3" SH1106 OLED + 85 dB siren.

### `BLK-11` · Environmental Subsystems (Dust & Mine-Runoff Water Quality)
- **Status:** ⬜ Not Started
- **Scope:** Validate whether SPS30 optical dust sensor survives coal dust & IP67 filtration (or relocate exclusively to fixed tunnel nodes); define concrete mine-runoff water-quality sensor suite (e.g., pH, turbidity, TDS/EC, heavy-metal proxy) and separate fixed catchment-node hardware.
