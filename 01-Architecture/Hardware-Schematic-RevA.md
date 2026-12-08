---
type: architecture
project: "PranRakshak"
section: "01-Architecture"
sectionId: "SEC-01"
status: active
updatedAt: "2026-12-08T20:32:00+05:30"
tags:
  - architecture
  - hardware
  - kicad
  - schematic
  - esp32-c3
  - power-electronics
  - project/pranrakshak
  - sec-01
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[01-Architecture/_MOC|← Back to 01 Architecture]] · [[01-Architecture/PCB-Carrier-Draft|PCB Carrier Draft →]]

# Hardware Schematic — Revision A (4-Sheet KiCad 10)

> [!warning] Bench Prototype Only
> Location: `hardware/kicad/PRAN_RAKSHAK.kicad_pro` (archived unchanged in `hardware/PRAN_RAKSHAK_KiCad.zip`).
> **Not intrinsically safe, not orderable for PCB fab (68 unassigned footprints), and NOT electrically synchronized with the separate carrier board in `hardware/pcb/`.**

![[01-Architecture/assets/esp32-c3-overview.png]]
*Top-level `PRAN_RAKSHAK.kicad_sch` controller sheet exported from KiCad 10.0.7 (`hardware/kicad/Schematic_Review.pdf` contains all 4 pages).*

---

## 1. Hierarchical Sheet Structure & Symbols

The project uses KiCad 10 with a portable project-local symbol library (`${KIPRJMOD}/PRAN.kicad_sym` registered in `sym-lib-table`). Total exported count: **81 components**, **53 netlist nets** (including intentional no-connects).

| Sheet File | Responsibility | Key Global Nets |
|---|---|---|
| `PRAN_RAKSHAK.kicad_sch` | ESP32-C3-WROOM-02-N4 (`U1`), EN reset RC (`R1`/`C1`/`SW1`), BOOT (`R2`/`SW2`), Strap IO2 (`R3`), self-powered Micro-USB debug (`J1`, `R4`/`R5` 22 Ω), battery divider (`R6`/`R7`/`C4`), child sheet hierarchy | `V3V3`, `ESP_EN`, `BAT_RUN`, `BAT_ADC`, `CH4_ADC`, `CO_ADC`, `H2S_ADC`, `I2C_SDA`, `I2C_SCL`, `CO_HEAT_HIGH`, `PANIC_N`, `BOOT_N`, `STRAP_IO2`, `HAPTIC_EN`, `DUST_TX`, `DUST_RX`, `USB_DM/DP` |
| `Power.kicad_sch` | Protected 1S pack input (`J2`, `F1` 3 A), `SW3` CHARGE/RUN SPDT interlock, 5 V charge input (`J3`, `F2` 0.5 A), `U2` TP4056 charger, `U3` TPS61023 5 V boost (`L1`, `RV1`), `U4` LDL1117S33R 3.3 V LDO | `PACK_PLUS`, `PACK_NTC`, `PACK_FUSED`, `CHARGE_BAT`, `BAT_RUN`, `CHG_5V_IN`, `CHG_5V`, `CHG_PROG`, `BOOST_FB`, `BOOST_SW`, `V5`, `FB_TRIM`, `V3V3`, `LD33_ESR` |
| `Gas_Sensors.kicad_sch` | Raw 6-pin `S1` MQ-4 (CH4) & `S2` MQ-7B (CO), 0.4× RC dividers, `U5` TLV1117-15 1.5 V LDO, `K1` Omron G5V-1 SPDT heater relay (`Q1` AO3400A, `D1` SS14, `R20` 6.8 Ω), `J4` conditioned H2S module contract | `V5`, `V1V5`, `V3V3`, `CH4_RAW/ADC`, `CO_RAW/ADC`, `CO_HEATER`, `CO_HEAT_HIGH`, `CO_GATE`, `COIL_PLUS/LOW`, `LD15_ESR`, `H2S_RAW/ADC` |
| `User_And_Environment.kicad_sch` | `J5` Sensirion SPS30 UART dust interface, `U6` ST LIS3DHTR I2C accelerometer, `J6` 1.3" SH1106 I2C OLED, `J7` 3.3 V I2C expansion, `SW4` PANIC button, `J8` 3 V ERM haptic motor driver (`Q2` AO3400A, `D2` SS14) | `V5`, `V3V3`, `DUST_RX`, `DUST_TX`, `I2C_SDA`, `I2C_SCL`, `PANIC_N`, `HAPTIC_EN`, `HAPTIC_GATE`, `MOTOR_LOW` |

**5 Custom Project-Local Symbols (`PRAN.kicad_sym`):**
- `LIS3DH_I2C` (configured specifically for I2C mode: `SA0` input low → `0x18`, `SDA` bidirectional, unused auxiliary ADCs grounded)
- `USB_B_Micro_SelfPowered` (supply pins passive; `VBUS` deliberately unconnected, shield tied to `GND`)
- `LDL1117S33R` (ceramic-stable 1.2 A LDO; tab is `VOUT`, not `GND`)
- `TPS61023DRLR` (SOT-563 5 V boost: `FB=1, EN=2, VIN=3, GND=4, SW=5, OUT=6`)
- `MQ_RAW_6PIN` (raw Winsen 6-pin sensor: pins 1/3 Electrode A, 4/6 Electrode B, 2/5 Heater — **NOT interchangeable with common 4-pin MQ breakout modules**)

---

## 2. Complete ESP32-C3-WROOM-02-N4 Pin & Boot-Strap Map

| ESP32-C3 GPIO | Module Pin | Net Name | Function & Hardware Notes |
|---|---|---|---|
| `GPIO0` | 18 | `CH4_ADC` | **ADC1_CH0** — MQ-4 methane conditioned output (0.4× divider) |
| `GPIO1` | 17 | `CO_ADC` | **ADC1_CH1** — MQ-7B CO conditioned output (0.4× divider) |
| `GPIO2` | 16 | `STRAP_IO2` | **Boot strap** — Reserved high with external `10 kΩ` pullup (`R3`) |
| `GPIO3` | 15 | `H2S_ADC` | **ADC1_CH3** — Conditioned H2S module output (`J4`, 0.4× divider) |
| `GPIO4` | 3 | `BAT_ADC` | **ADC1_CH4** — `BAT_RUN` voltage monitor (0.4× divider: `4.25 V → 1.70 V`) |
| `GPIO5` | 4 | `I2C_SDA` | **I2C SDA** (`4.7 kΩ` pullup `R25`, 100 kHz default). Deliberately NOT used as ADC because GPIO5 is ADC2 (Wi-Fi conflict in ESP-IDF) |
| `GPIO6` | 5 | `I2C_SCL` | **I2C SCL** (`4.7 kΩ` pullup `R26`). Shared by `U6` LIS3DH (`0x18`), `J6` SH1106 OLED (`0x3C/0x3D`), and `J7` expansion |
| `GPIO7` | 6 | `CO_HEAT_HIGH` | Drives `Q1` (`AO3400A`) for `K1` relay: `HIGH = 5 V` (60 s purge), `LOW = 1.5 V` (90 s sense; fail-safe reset default) |
| `GPIO8` | 7 | `PANIC_N` | **Boot strap** — Active-low manual panic (`SW4`, `10 kΩ` pullup `R27`, `100 nF` debounce `C23`). **Must be released during USB download mode** |
| `GPIO9` | 8 | `BOOT_N` | **Boot strap** — `SW2` BOOT pushbutton (`10 kΩ` pullup `R2`). High = normal SPI boot; hold low with `GPIO2/8` high = download |
| `GPIO10` | 10 | `HAPTIC_EN` | Drives `Q2` (`AO3400A`, `R28` 100 Ω, `R29` 100 kΩ) low-side ERM vibration motor (`J8`, `D2` SS14 flyback, ≤100 mA stall) |
| `GPIO18` | 13 | `USB_DM` | Native USB `D-` via `22 Ω` (`R4`) to `J1` self-powered Micro-USB |
| `GPIO19` | 14 | `USB_DP` | Native USB `D+` via `22 Ω` (`R5`) to `J1` self-powered Micro-USB |
| `GPIO20` | 11 | `DUST_RX` | UART0 RX ← SPS30 TX (`J5` pin 3). Firmware must reject ROM startup chatter |
| `GPIO21` | 12 | `DUST_TX` | UART0 TX → SPS30 RX (`J5` pin 2). Firmware must disable application console output on UART0 |
| `EN` | 2 | `ESP_EN` | `10 kΩ` (`R1`) / `1 µF` (`C1`) reset delay + `SW1` RESET switch |

---

## 3. Power Architecture & Electrical Calculations

```mermaid
flowchart LR
    Pack["J2: Protected 1S 2500 mAh LiPo<br/>(≥3 A discharge, 10k B3435 NTC)"] --> F1["F1: 3 A Fast Fuse"]
    F1 --> SW3{"SW3: Break-Before-Make<br/>SPDT (≥3 A DC)"}
    SW3 -->|"Pos 2: CHARGE"| TP["U2: TP4056-42-ESOP8<br/>R8=6.04k (~182–199 mA)<br/>R9=6.8k (NTC ~1–41 °C)"]
    J3["J3: 5 V Charge Input<br/>+ F2 (0.5 A)"] --> TP
    SW3 -->|"Pos 3: RUN"| U3["U3: TPS61023DRLR Boost<br/>L1=1 µH (Isat ≥ 5 A)<br/>R10=698k + RV1=100k Trim"]
    U3 --> V5["V5: 5.000 V Trimmed Rail<br/>(Peak budget 1.2 A → ~2.21 A @ 3.2 V)"]
    V5 --> MQ4["S1: MQ-4 Heater (~1 W)"]
    V5 --> K1["K1: G5V-1 NO Contact (MQ-7B 5 V)"]
    V5 --> SPS["J5: SPS30 Dust (65–80 mA)"]
    V5 --> U4["U4: LDL1117S33R (1.2 A LDO)"]
    V5 --> U5["U5: TLV1117-15 (R19=0.22 Ω ESR)"]
    U4 --> V33["V3V3: ESP32-C3, LIS3DH, OLED,<br/>H2S AFE (J4), Haptic (J8), K1 Coil"]
    U5 --> V15["V1V5: 1.5 V Rail → K1 NC Contact<br/>(MQ-7B Low-Heat Phase)"]
```

### Verified Calculations & Thermal Constraints (`hardware/kicad/Design_Notes.md`)
- **Charging (`U2` TP4056):**
  - `R8 = 6.04 kΩ` → **182 mA** (`1100/RPROG` TOPPOWER law) or **199 mA** (`1200/RPROG` variant). Confirm procured IC datasheet!
  - Power dissipation at 200 mA (`5.25 V` in, `3.0 V` cell): **0.45 W** (exposed pad tied to `GND` with thermal vias).
  - Full 2500 mAh charge time: **>12 hours** including CV phase.
  - NTC window (`R9 = 6.8 kΩ` + 10k B3435 NTC, `0.80/0.45` thresholds): nominally **1 °C to 41 °C**. Open NTC inhibits charging, **but a short-to-ground on TEMP disables temperature sensing** (release blocker `BLK-07` for unattended charging).
- **5 V Boost (`U3` TPS61023DRLR):**
  - Reference $V_{\text{FB}} = 0.595\text{ V}$ typ: $V_5 = V_{\text{FB}}(1 + R_{\text{top}}/100\text{ k}\Omega)$. `R10 = 698 kΩ` + `RV1 = 100 kΩ` 10-turn trimmer tuned to $R_{\text{top}} \approx 740\text{ k}\Omega$ for `5.000 V` on bench under dummy load (required to stay inside MQ `4.90–5.10 V` tolerance).
  - Peak 5 V load budget `1.2 A` at `3.2 V` cell / `85%` boost efficiency = **`~2.21 A` battery draw**. `L1` Coilcraft `XEL4030-102ME` (`1 µH`, `Isat ≥ 5 A`), `C7` ≥10 µF effective after DC bias; `C8/C9` 16 V rated `22 µF X7R`.
- **3.3 V LDO (`U4` LDL1117S33R) & 1.5 V LDO (`U5` TLV1117-15IDCYR):**
  - `U4` loss: $(5 - 3.3)\times I = 0.425\text{ W}$ at 250 mA, **$0.85\text{ W}$ at 500 mA** (tab is `VOUT`, not `GND` — size copper pour). Ceramic-stable (`R12 = 0 Ω`). Never drop in a legacy LM1117 without ESR verification.
  - `U5` loss: ~`0.175 W` at 50 mA (`R19 = 0.22 Ω` series ESR resistor with `C16 = 47 µF X7R`).

### Battery Endurance Budget (Critical Target Conflict — `BLK-04`)
- Nominal pack energy: $3.7\text{ V} \times 2.5\text{ Ah} = \mathbf{9.25\text{ Wh}}$.
- Applying `80%` usable capacity and `85%` boost efficiency: $9.25 \times 0.80 \times 0.85 = \mathbf{6.29\text{ Wh}}$ delivered at 5 V.
- Load breakdown at 5 V:
  - MQ-4 heater (continuous): **~1.00 W** (48 h initial manufacturer preheat; uncalibrated duty cycling invalidates readings).
  - MQ-7B heater (60 s @ 5 V + 90 s @ 1.5 V on ~30 Ω nominal): **~0.38 W** average.
  - Plus ESP32-C3 Wi-Fi bursts + SPS30 dust fan (65–80 mA @ 5 V ≈ 0.33–0.40 W) + OLED + LDO heat losses + relay coil → **2.0–2.6 W average**.
- **Resulting calculated runtime:** $6.29 / (2.0\text{–}2.6) = \mathbf{2.4\text{–}3.1\text{ hours}}$ (far short of the **8-hour shift** target; even at the claimed 1 W load, conservative usable energy gives ~6.3 hours).

---

## 4. Sensor Conditioning & Performance Constraints

- **Precision ADC1 Dividers (`R14/15`, `R17/18`, `R23/24`, `R6/7`):**
  - All four channels use `150 kΩ` / `100 kΩ` (`0.1%`) + `100 nF` shunt capacitor.
  - Gain = $100 / (150 + 100) = \mathbf{0.4}$; Thevenin $R = 60\text{ k}\Omega$; $\tau = 6\text{ ms}$; low-pass pole $f_c \approx \mathbf{26.5\text{ Hz}}$.
  - Scaled voltages stay well inside ESP32-C3 ADC1 `2.5 V` max (12 dB atten): `5.25 V → 2.10 V` (CH4/CO), `3.3 V → 1.32 V` (H2S), `4.25 V → 1.70 V` (Battery).
  - Effective MQ load resistance: $R_{L,\text{eff}} = 10\text{ k}\Omega \parallel 250\text{ k}\Omega = \mathbf{9.615\text{ k}\Omega}$ (must calibrate complete circuit).
- **CO Timing Incompatibility (`BLK-05`):** MQ-7B requires 60 s high-temp cleaning (`5 V`) and 90 s low-temp measurement (`1.5 V`) = **150-second cycle**. Polling ADC1 at 1 Hz does **not** deliver fresh calibrated CO within 10 s across all phases.
- **H2S Interface Contract (`J4`, `BLK-06`):** Requires external conditioned module (`3.3 V`, ≤20 mA, buffered `0–3.3 V` GND-referenced output). **Never connect a bare electrochemical cell.**
- **SPS30 Dust (`J5`) & LIS3DH Motion (`U6`):** SPS30 (`SEL` floating → UART mode) draws 65–80 mA and requires fan airflow (challenging IP67 and compact helmet pod mass/volume). LIS3DH has no interrupt wires routed — firmware must poll I2C (`0x18`).

---

## 5. ERC & Netlist Verification (`hardware/kicad/Verification.md`)

- **Tool:** Native KiCad `10.0.7` (`kicad-cli sch erc --format json --severity-all`), run `2026-10-25`, reproduced on repo copy.
- **Result:** **0 electrical errors**, **68 `footprint_filter` warnings**, **0 exclusions**, **0 ignored checks** (all 4 normally disabled KiCad checks explicitly enabled in `PRAN_RAKSHAK.kicad_pro`).
- **All 68 warnings** are intentionally unassigned footprints (`C1–C23`, `D1–D2`, `F1–F2`, `J1–J8`, `L1`, `R1–R29`, `RV1`, `S1–S2`, `SW1–SW4`, `U4–U5`) pending final part selection (`BLK-03`). Only `U1`, `U2`, `U3`, `U6`, `K1`, `Q1`, `Q2` currently carry footprint assignments.
- **Netlist Assertions:** 125 independent connectivity/structural assertions verified directly against exported `PRAN_RAKSHAK.net` (all 19 ESP module pins, CHARGE/RUN isolation, boost inductor loop, dividers, relay contacts, UART crossing, I2C pulls/addresses, flyback polarity, and intentional no-connects).
