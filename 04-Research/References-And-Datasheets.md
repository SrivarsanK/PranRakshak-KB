---
type: research
project: "PranRakshak"
section: "04-Research"
sectionId: "SEC-05"
status: active
updatedAt: "2026-12-08T20:36:00+05:30"
tags:
  - research
  - datasheets
  - literature
  - mining-safety
  - project/pranrakshak
  - sec-05
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[04-Research/_MOC|← Back to 04 Research]] · [[05-Sessions/_MOC|05 Sessions →]]

# References, Mining Safety Literature & Verified Datasheets

---

## 1. Mining Safety & Underground WSN Literature (Stage 2 Submission, pp. 27–29)

1. **Zhang, X.-D., Fan, S.-X., Zhang, H.-W., & Zhang, Y. (2013).** *Mine-Tunnel Design & Monitoring Analysis for Major Faults and Complex Geological Conditions.* TELKOMNIKA Indonesian Journal of Electrical Engineering, 11. DOI: `10.11591/telkomnika.v11i3.2302`. [ResearchGate](https://www.researchgate.net/publication/270723039)
2. **NIOSH (2010).** *Guidelines for the Control and Monitoring of Methane Gas on Continuous Mining Operations.* DHHS (NIOSH) Publication No. 2010-141, CDC. [CDC Link](https://www.cdc.gov/niosh/publications/numbered/2010-141.html)
3. **NIOSH (n.d.).** *Atmospheric Monitoring.* Centers for Disease Control and Prevention. [CDC Archive](https://archive.cdc.gov/www_cdc_gov/niosh/mining/topics/atmosphericmonitoring.html)
4. **Pritchard, C., & Shriwas, M. (2020).** *Ventilation Monitoring and Control in Mines.* Mining, Metallurgy & Exploration, 37(4), 1015–1021. [CDC Stacks](https://stacks.cdc.gov/view/cdc/230545)
5. **Sadeghi, S., Soltanmohammadlou, N., & Nasirzadeh, F. (2022).** *Applications of Wireless Sensor Networks to Improve Occupational Safety and Health in Underground Mines.* Journal of Safety Research, 83, 8–25. DOI: `10.1016/j.jsr.2022.07.016`.
6. **Damiano, N. W., Homce, G. T., & Jacksha, R. (2014).** *A Review of Underground Coal Mine Emergency Communications and Tracking System Installations.* NIOSH.
7. **Additional Stage 2 Visual/Architecture References:**
   - [PMC11902780](https://pmc.ncbi.nlm.nih.gov/articles/PMC11902780/) — Underground tunnel sensor placement reference
   - [PMC3348832](https://pmc.ncbi.nlm.nih.gov/articles/PMC3348832/) — Multi-node communication & airflow/gas sensing reference
   - [ElectronicWings ESP32 Smart Gas Leak Detector](https://www.electronicwings.com/users/KhushaliVadaliya/projects/5953/smart-gas-leak-detector-using-esp32-and-blynk) — Initial sensor-to-MCU conceptual inspiration

---

## 2. Verified Hardware Datasheets (Checked `2026-10-25`)

| Component | Subsystem | Official Datasheet / Reference | Key Verified Engineering Constraints |
|---|---|---|---|
| **ESP32-C3-WROOM-02-N4** | MCU (`U1`) | [Datasheet PDF](https://www.espressif.com/sites/default/files/documentation/esp32-c3-wroom-02_datasheet_en.pdf) · [HW Checklist](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c3/schematic-checklist.html) · [ADC1 Oneshot](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-reference/peripherals/adc/adc_oneshot.html) | RISC-V 160 MHz, Wi-Fi/BLE 5; ADC1 usable up to ~2.5 V @ 12 dB; avoid ADC2 (`GPIO5`) with Wi-Fi; straps on `GPIO2/8/9`; all-layer antenna keepout |
| **Winsen MQ-4** | CH4 Sensor (`S1`) | [MQ-4 Manual PDF](https://www.winsen-sensor.com/d/files/manual/mq-4.pdf) | Raw 6-pin (1/3 A, 4/6 B, 2/5 H); `5.0 V ± 0.1 V`; up to `1 W` heater; ≥48 h initial preheat |
| **Winsen MQ-7B** | CO Sensor (`S2`) | [MQ-7B Manual PDF](https://www.winsen-sensor.com/d/files/manual/mq-7b.pdf) | Raw 6-pin; mandatory `60 s @ 5 V` / `90 s @ 1.5 V` thermal cycle (`150 s` total); ~30 Ω nominal heater (~0.38 W avg) |
| **TOPPOWER TP4056** | LiPo Charger (`U2`) | [LCSC C16581 PDF](https://www.lcsc.com/datasheet/C16581.pdf) | Verify exact lot law (`1100/RPROG` vs `1200/RPROG`); TEMP ratios `0.80`/`0.45`; **TEMP short to GND disables NTC check** |
| **TI TPS61023DRLR** | 5 V Boost (`U3`) | [TI Datasheet PDF](https://www.ti.com/lit/ds/symlink/tps61023.pdf) | SOT-563; `VFB = 0.595 V` typ; 3.7 A typ valley switch limit; tight switching loop; `C7 ≥ 10 µF` effective after DC bias |
| **ST LDL1117S33R** | 3.3 V LDO (`U4`) | [ST Datasheet PDF](https://www.st.com/resource/en/datasheet/ldl1117.pdf) | 1.2 A ceramic-capacitor-stable LDO; tab is `VOUT` (not `GND`); thermal check mandatory at `5 V → 3.3 V` |
| **TI TLV1117-15** | 1.5 V LDO (`U5`) | [TI Datasheet PDF](https://www.ti.com/lit/ds/symlink/tlv1117.pdf) | Output cap ESR control (`R19 = 0.22 Ω` series with `47 µF` ceramic; confirm against exact procured revision) |
| **Omron G5V-1 DC3** | Heater Relay (`K1`) | [Omron PDF](https://omronfs.omron.com/en_US/ecb/products/pdf/en-g5v_1.pdf) | 3 V / 60 Ω coil (`+6.8 Ω` dropper → `2.96 V` @ 3.3 V); SPDT NC=`1.5 V`, NO=`5 V`; bench-only (arcing/wear) |
| **ST LIS3DHTR** | Motion / Man-Down (`U6`) | [ST Datasheet PDF](https://www.st.com/resource/en/datasheet/lis3dh.pdf) | LGA-16 3×3 mm; I2C mode (`CS=HIGH`, `SA0=LOW` → `0x18`); interrupt pins unused in Rev A (firmware polls) |
| **Sensirion SPS30** | Proposed Dust (`J5`) | [Sensirion PDF](https://sensirion.com/media/documents/8600FF88/64A3B8D6/Sensirion_PM_Sensors_Datasheet_SPS30.pdf) | 5 V supply, 65 mA measuring / 80 mA fan startup; 3.3 V UART (`SEL` float); fan/airflow conflicts with IP67 helmet pod |
| **TI ADS1115IDGST** | PCB Carrier ADC (`U2`) | [TI Datasheet PDF](https://www.ti.com/lit/ds/symlink/ads1115.pdf) | VSSOP-10 16-bit I2C ADC (`ADDR=GND` → `0x48`); used on standalone PCB carrier only (`12k/20k` → `3.125 V` max) |

---

## 3. Numerical FEA & Documentation Method References

- **Gmsh 4.15.2:** [Gmsh Manual](https://gmsh.info/doc/texinfo/gmsh.html) — OpenCASCADE STEP import, physical group tagging (`loaded_top`, `screw_walls`), SICN tetrahedral mesh quality.
- **scikit-fem 12.0.2:** [3D Elasticity Example (`ex11.py`)](https://github.com/kinnala/scikit-fem/blob/12.0.2/docs/examples/ex11.py) & [How-To Docs](https://scikit-fem.readthedocs.io/en/stable/howto.html) — P2 quadratic tetrahedra linear elasticity, Dirichlet boundary DOFs, VTU export.
- **Mesh Convergence Guidance:** [Autodesk Fusion Simulate Convergence Guide](https://help.autodesk.com/cloudhelp/ENU/Fusion-Simulate/files/SIM-MESH-CONVERGENCE.htm) — Consistent physical probe locations across refinement levels.
- **README Editorial Structure Reference:** [dmunish/reach](https://github.com/dmunish/reach#readme) — Structural inspiration for captioned visuals and roadmap (all artwork and claims original to PRAN RAKSHAK).
