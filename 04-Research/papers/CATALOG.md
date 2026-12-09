---
type: research
project: "PranRakshak"
section: "04-Research"
sectionId: "SEC-05"
status: active
date: "2026-12-09"
topic: "Downloaded Full-Text Research Paper & Case-Study Corpus"
updatedAt: "2026-12-09T14:53:36+05:30"
tags:
  - research
  - papers
  - case-studies
  - catalog
  - carbon-ready
  - project/pranrakshak
  - sec-05
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[STATE|⚡ State]] · [[04-Research/_MOC|← Back to 04 Research]]

# Full-Text Research Paper & Case-Study Corpus (`57` Verified PDFs)

All `57` English-language full-text PDFs stored locally in `04-Research/papers/` (`manifest.json`), gated by automated `%PDF` readability, page/character counts, and domain/keyword verification (`35/57` from `2022–2026`, `18` from `2024–2026`). Includes core physics/RF/STE papers (`B1`–`B6`) plus real-world Indian & global mine explosion, government inquiry, digital twin, WSN/IoT, and industrial gas leak case studies (`B7`, `CS_*.pdf`). Ready for **Carbon Orchestrator** reading and empirical parameter extraction.

---

## Bucket Coverage Summary

| Bucket ID | Evidence Topic | Verified PDFs | Primary Target Constants / Claims for Extraction |
|---|---|---:|---|
| `B1_Dispersion_Friction` | Longitudinal Dispersion & Airway Friction Factors | **6** | Mine roadway dispersion $D_x$ ($\text{m}^2/\text{s}$), Darcy/Atkinson friction factors $f$, $\text{SF}_6$/$\text{CO}_2$ tracer curves, mixing distance |
| `B2_Inverse_Localization` | Gas Leak Source Localization & Inverse STE | **8** | Sparse roadway inversion, continuous methane STE reviews, localization errors (`m` / `%`), Bayesian/graphical & Transformer tracking |
| `B3_Methane_VoD_Layering` | Methane Roof Layering, Aux Ventilation & VoD | **5** | Indian coal mine VoD (IIT-ISM Dhanbad), tailgate $\text{CH}_4$ dilution velocities ($\text{m/s}$), fan/VFD scaling, explosion alerts |
| `B4_BLE_Tunnel_RF` | `2.4 GHz` / BLE / BLE Mesh Underground Propagation | **7** | NIOSH `90°` corner attenuation (`dB`), mine/subway `2.4 GHz` path loss, BLE Mesh hop latency (`ms`), PDR, payload limits |
| `B5_Lab_Ventilation_Rig` | Small-Scale Ventilation Network & Lab Duct Rigs | **4** | Physical duct/fan inertance & resistance equations, small-scale simulator geometry, mine network calibration |
| `B6_Sensors_Safety_WSN` | Underground Gas WSNs, Sensor Lag & Calibration | **3** | MOX/electrochemical response times $\tau_s$, baseline drift, mine WSN node power & reliability |
| `B7_Case_Studies` | Mine Disaster, Digital Twin, WSN & Gas Leak Case Studies (`CS_*.pdf`) | **24** | Adriyala SCCL Telangana longwall & ventilation, CSIR-CIMFR Indian coal mine explosions review, MSHA Upper Big Branch, NZ Pike River Vol 1 & 2, IEEE IoTJ mine survey, Digital Twins & IoT/WSN, reversal ventilation, spontaneous combustion $\text{CO}$, confined-space toxic gas & $\text{NH}_3$ leaks |
| **Total** | **All 7 Evidence Buckets** | **57** | Complete coverage (`min 3` / `max 24` PDFs per bucket) |

---

## Complete Verified Paper & Case-Study Manifest

|   # | Bucket | File (Obsidian Link)                                                   | Year | Venue                          | Pages |      Size | DOI                              | Matched Keywords                                                                                              |
| --: | ------ | ---------------------------------------------------------------------- | ---: | ------------------------------ | ----: | --------: | -------------------------------- | ------------------------------------------------------------------------------------------------------------- |
|   1 | `B1`   | [[04-Research/papers/B1_Coal_Heading_Vent_2024.pdf]]                   | 2024 | International Journal of Coa…  |    17 |  4,533 KB | `10.1007/s40789-024-00667-z`     | `ventilation`, `mine`, `dispersion`, `coal`, `m/s`, `table`                                                   |
|   2 | `B1`   | [[04-Research/papers/B1_Niubo_2025.pdf]]                               | 2025 | Arabian Journal of Geosciences |    11 |    595 KB | `10.1007/s12517-025-12205-5`     | `dispersion`, `friction factor`, `tracer`, `turbulent diffusion`, `atkinson`, `taylor`, `mine`                |
|   3 | `B1`   | [[04-Research/papers/B1_Pastore_2024_Tracer_Dispersion.pdf]]           | 2024 | International Journal of Spe…  |    12 |  1,897 KB | `10.5038/1827-806x.53.1.2497`    | `dispersion`, `tracer`, `co2`, `mine`, `conduit`, `airflow`, `velocity`                                       |
|   4 | `B1`   | [[04-Research/papers/B1_Wang_2025_Dynamic_Multi_Path_Airflow_Ana.pdf]] | 2025 | Processes                      |    21 |  1,681 KB | `10.3390/pr13072214`             | `dispersion`, `tracer`, `turbulent diffusion`, `mine`, `airway`, `roadway`, `tunnel`                          |
|   5 | `B1`   | [[04-Research/papers/B1_Widiatmojo_Sasaki_2013.pdf]]                   | 2013 | Journal of Flow Control Meas…  |    12 |  1,036 KB | `10.4236/jfcmv.2013.12008`       | `dispersion`, `friction factor`, `tracer`, `turbulent diffusion`, `taylor`, `mine`, `airway`                  |
|   6 | `B1`   | [[04-Research/papers/B1_Xu_2025_SF6_Tracer_Diffusion.pdf]]             | 2025 | Scientific Reports             |    20 |  3,245 KB | `10.1038/s41598-025-86864-x`     | `dispersion`, `tracer`, `sf6`, `mine`, `tunnel`, `mixing distance`                                            |
|   7 | `B2`   | [[04-Research/papers/B2_Gas_Pipeline_Leak_Loc_2012.pdf]]               | 2012 | Sensors                        |    26 |    483 KB | `10.3390/s120100189`             | `leak localization`, `gas`, `sensor`, `pipeline`, `error`, `meter`                                            |
|   8 | `B2`   | [[04-Research/papers/B2_Hutchinson_2017_STE_Review.pdf]]               | 2017 | Information Fusion             |    20 |  1,267 KB | `10.1016/j.inffus.2016.11.010`   | `source term estimation`, `dispersion`, `bayesian`, `inverse`, `sensor`, `localization`                       |
|   9 | `B2`   | [[04-Research/papers/B2_Liu_2022_Efficient_Graphical_Algorithm_.pdf]]  | 2022 | Sensors                        |    17 |  2,336 KB | `10.3390/s22062096`              | `inverse`, `gas`, `methane`, `tunnel`, `mine`, `sensor`, `error`                                              |
|  10 | `B2`   | [[04-Research/papers/B2_Mine_Roadway_Inversion_2026.pdf]]              | 2026 | Applied Sciences               |    43 | 20,914 KB | `10.3390/app16178570`            | `source identification`, `inverse`, `dispersion`, `mine`, `roadway`, `ventilation`, `sparse`                  |
|  11 | `B2`   | [[04-Research/papers/B2_MultiSensor_Gas_STE_2022.pdf]]                 | 2022 | Processes                      |    19 |  2,003 KB | `10.3390/pr10081633`             | `source term estimation`, `inverse`, `gas`, `plume`, `sensor`, `error`                                        |
|  12 | `B2`   | [[04-Research/papers/B2_Rahbar_2019.pdf]]                              | 2019 | Sensors                        |    21 |  4,285 KB | `10.3390/s19030656`              | `source localization`, `source term estimation`, `gas`, `plume`, `advection`, `dispersion`, `tunnel`          |
|  13 | `B2`   | [[04-Research/papers/B2_Transformer_Gas_Loc_2024.pdf]]                 | 2024 | IEEE Access                    |     9 |  1,470 KB | `10.1109/access.2024.3375884`    | `source localization`, `gas`, `dispersion`, `sensor`, `tracking`, `error`                                     |
|  14 | `B2`   | [[04-Research/papers/B2_Xie_2026_Methane_STE_Review.pdf]]              | 2026 | ACS Omega                      |    20 | 10,817 KB | `10.1021/acsomega.5c13215`       | `source-term estimation`, `methane`, `continuous monitoring`, `inverse`, `localization`, `sensor`, `error`    |
|  15 | `B3`   | [[04-Research/papers/B3_Casota_2026.pdf]]                              | 2026 | Revista minelor                |    14 |    744 KB | `10.2478/minrv-2026-0056`        | `ventilation-on-demand`, `vod`, `mine`, `coal`, `roadway`, `fan`, `m³/s`                                      |
|  16 | `B3`   | [[04-Research/papers/B3_Kumar_Maity_2022_India_VOD_Tandsi.pdf]]        | 2022 | IEEE Access                    |     9 |  5,018 KB | `10.1109/access.2022.3203710`    | `ventilation-on-demand`, `vod`, `indian coal mine`, `fan`, `vfd`, `airflow`, `kw`                             |
|  17 | `B3`   | [[04-Research/papers/B3_Li_2023_Different_Prevention_Effects_o.pdf]]   | 2023 | Energies                       |    18 |  6,137 KB | `10.3390/en16073168`             | `methane`, `auxiliary ventilation`, `mine`, `coal`, `tailgate`, `longwall`, `roadway`                         |
|  18 | `B3`   | [[04-Research/papers/B3_Tutak_Brodny_2018.pdf]]                        | 2018 | Energies                       |    28 |  9,579 KB | `10.3390/en11113076`             | `methane`, `auxiliary ventilation`, `layering`, `mine`, `coal`, `tailgate`, `longwall`                        |
|  19 | `B3`   | [[04-Research/papers/B3_Vallejo_Molina_2024.pdf]]                      | 2024 | Mining Metallurgy & Explorat…  |    14 |  4,437 KB | `10.1007/s42461-024-01008-z`     | `methane`, `layering`, `mine`, `coal`, `longwall`, `roadway`, `gallery`                                       |
|  20 | `B4`   | [[04-Research/papers/B4_BLE_Mesh_Eval_2018.pdf]]                       | 2018 | Sensors                        |    24 |  1,367 KB | `10.3390/s18082409`              | `bluetooth`, `mesh`, `iot`, `latency`, `ms`, `byte`, `hop`                                                    |
|  21 | `B4`   | [[04-Research/papers/B4_BLE_Underground_Mine_2022.pdf]]                | 2022 | Sensors                        |    30 |  2,646 KB | `10.3390/s22093438`              | `ble`, `bluetooth`, `2.4 ghz`, `mine`, `underground`, `rssi`, `meter`                                         |
|  22 | `B4`   | [[04-Research/papers/B4_Jacksha_Zhou_2016_RF_Corner_Loss.pdf]]         | 2016 | Trans. SME (NIOSH)             |    22 |    958 KB | `10.19150/trans.7324`            | `rf propagation`, `90° corner`, `2.4 ghz`, `mine`, `tunnel`, `attenuation`, `db`                              |
|  23 | `B4`   | [[04-Research/papers/B4_Natgunanathan_2023.pdf]]                       | 2023 | Sensors                        |    25 |  1,613 KB | `10.3390/s23041826`              | `bluetooth`, `ble`, `2.4 ghz`, `mesh`, `mine`, `tunnel`, `underground`                                        |
|  24 | `B4`   | [[04-Research/papers/B4_Park_Choi_2021.pdf]]                           | 2021 | Sustainability                 |    14 |  7,648 KB | `10.3390/su13042281`             | `bluetooth`, `ble`, `mesh`, `mine`, `tunnel`, `underground`, `iot`                                            |
|  25 | `B4`   | [[04-Research/papers/B4_Ripple_BLE_Mine_2026.pdf]]                     | 2026 | Zenodo (CERN European Organi…  |    21 |    406 KB | `10.5281/zenodo.24391823`        | `bluetooth`, `ble`, `2.4 ghz`, `mesh`, `waveguide`, `corner`, `mine`                                          |
|  26 | `B4`   | [[04-Research/papers/B4_Tunnel_24GHz_Meas_2012.pdf]]                   | 2012 | IEEE Transactions on Vehicul…  |     4 |    648 KB | `10.1109/tvt.2011.2178623`       | `2.4 ghz`, `tunnel`, `path loss`, `fading`, `attenuation`, `db`                                               |
|  27 | `B5`   | [[04-Research/papers/B5_Bowling_2011.pdf]]                             | 2011 | Curated Seed                   |   192 |  2,372 KB | `vtech:2011_bowling`             | `ventilation network`, `mine simulator`, `small-scale`, `fan`, `duct`, `airflow`, `mine`                      |
|  28 | `B5`   | [[04-Research/papers/B5_Novella_Rodriguez_2022.pdf]]                   | 2022 | Mathematics                    |    18 |  3,798 KB | `10.3390/math10081253`           | `ventilation network`, `small-scale`, `fan`, `duct`, `airflow`, `mine`, `ventilation`                         |
|  29 | `B5`   | [[04-Research/papers/B5_Radoi_2025_Lupeni_Vent_Network.pdf]]           | 2025 | MATEC Web of Conferences       |     8 |    709 KB | `10.1051/matecconf/202541800060` | `ventilation network`, `coal`, `mine`, `airflow`, `resistance`, `fan`                                         |
|  30 | `B5`   | [[04-Research/papers/B5_Vent_Model_Cal_2018.pdf]]                      | 2018 | Energies                       |     9 |  1,894 KB | `10.3390/en11010031`             | `ventilation network`, `airflow`, `mine`, `ventilation`, `airway`, `pa`, `m3/s`                               |
|  31 | `B6`   | [[04-Research/papers/B6_Basu_2019_Fire_monitoring_in_coal_mines_.pdf]] | 2019 | International Journal of Coa…  |    12 |  2,865 KB | `10.1007/s40789-019-0244-7`      | `wireless sensor network`, `methane`, `carbon monoxide`, `mine`, `underground`, `coal`, `safety`              |
|  32 | `B6`   | [[04-Research/papers/B6_Palacin_2019.pdf]]                             | 2019 | Sensors                        |    16 | 15,560 KB | `10.3390/s19091957`              | `gas sensor`, `methane`, `response time`, `mine`, `safety`, `monitoring`, `calibration`                       |
|  33 | `B6`   | [[04-Research/papers/B6_Stoicuta_2023.pdf]]                            | 2023 | Sensors                        |    39 | 10,381 KB | `10.3390/s23020692`              | `gas sensor`, `wireless sensor network`, `methane`, `response time`, `electrochemical`, `mine`, `underground` |
|  34 | `B7`   | [[04-Research/papers/CS_Ammonia_Refrig_Accidents_2022.pdf]]            | 2022 | International Journal of Env…  |    17 |  4,577 KB | `10.3390/ijerph19148230`         | `case study`, `mine`, `explosion`, `ammonia`, `fire`, `coal`                                                  |
|  35 | `B7`   | [[04-Research/papers/CS_China_Coal_Explosion_Factors_2022.pdf]]        | 2022 | International Journal of Env…  |    18 |  1,406 KB | `10.3390/ijerph19021002`         | `case study`, `mine`, `explosion`, `ventilation`, `methane`, `spontaneous combustion`, `india`                |
|  36 | `B7`   | [[04-Research/papers/CS_Coal_Mine_Digital_Twin_2023.pdf]]              | 2023 | Heliyon                        |    12 |  4,210 KB | `10.1016/j.heliyon.2023.e13608`  | `case study`, `mine`, `explosion`, `ventilation`, `methane`, `digital twin`, `toxic gas`                      |
|  37 | `B7`   | [[04-Research/papers/CS_Confined_Space_Toxic_Gas_2023.pdf]]            | 2023 | Sensors                        |    16 |  5,995 KB | `10.3390/s23031590`              | `mine`, `explosion`, `ventilation`, `methane`, `ammonia`, `wireless sensor`, `carbon monoxide`                |
|  38 | `B7`   | [[04-Research/papers/CS_Deep_Mine_Spont_Comb_2023.pdf]]                | 2023 | Fire                           |    18 |  4,366 KB | `10.3390/fire6100396`            | `case study`, `mine`, `methane`, `carbon monoxide`, `spontaneous combustion`, `fire`, `india`                 |
|  39 | `B7`   | [[04-Research/papers/CS_Heading_Fire_Aux_Vent_2025.pdf]]               | 2025 | Safety in Extreme Environments |    21 |  2,192 KB | `10.1007/s42797-025-00119-0`     | `mine`, `explosion`, `ventilation`, `methane`, `carbon monoxide`, `spontaneous combustion`, `fire`            |
|  40 | `B7`   | [[04-Research/papers/CS_IEEE_IoTJ_Mine_Monitoring_2023.pdf]]           | 2023 | IEEE Internet of Things Jour…  |    20 |  8,494 KB | `10.1109/jiot.2023.3267828`      | `case study`, `mine`, `ventilation`, `methane`, `wireless sensor`, `toxic gas`, `spontaneous combustion`      |
|  41 | `B7`   | [[04-Research/papers/CS_India_Adriyala_Experience_2016.pdf]]           | 2016 | Conference on Recent Advance…  |     8 |    651 KB | `10.2991/rare-16.2016.9`         | `mine`, `ventilation`, `spontaneous combustion`, `fire`, `india`, `coal`                                      |
|  42 | `B7`   | [[04-Research/papers/CS_India_Adriyala_Ventilation_2015.pdf]]          | 2015 | Procedia Earth and Planetary…  |     9 |    631 KB | `10.1016/j.proeps.2015.06.057`   | `case study`, `mine`, `ventilation`, `india`, `coal`                                                          |
|  43 | `B7`   | [[04-Research/papers/CS_India_Coal_Explosions_Review_2022.pdf]]        | 2022 | Int. J. Mining Sci. Technol.   |    15 |  1,609 KB | `10.1016/j.ijmst.2022.02.001`    | `case study`, `mine`, `explosion`, `ventilation`, `methane`, `carbon monoxide`, `toxic gas`                   |
|  44 | `B7`   | [[04-Research/papers/CS_India_Coal_SelfHeating_2014.pdf]]              | 2014 | Archives of Mining Sciences    |    16 |    862 KB | `10.2478/amsc-2014-0073`         | `mine`, `ventilation`, `carbon monoxide`, `spontaneous combustion`, `fire`, `india`, `coal`                   |
|  45 | `B7`   | [[04-Research/papers/CS_India_Coal_WSN_Safety_2022.pdf]]               | 2022 | Indian Journal of Science an…  |     9 |  1,164 KB | `10.17485/ijst/v15i19.686`       | `case study`, `mine`, `explosion`, `ventilation`, `wireless sensor`, `carbon monoxide`, `india`               |
|  46 | `B7`   | [[04-Research/papers/CS_MSHA_Upper_Big_Branch_2010.pdf]]               | 2011 | US MSHA Investigation Report   |    40 |  6,046 KB | `msha:ubb_2010`                  | `mine`, `explosion`, `ventilation`, `methane`, `coal`                                                         |
|  47 | `B7`   | [[04-Research/papers/CS_Mine_Ascensional_Fire_Exp_2024.pdf]]           | 2024 | Fire                           |    14 |  4,773 KB | `10.3390/fire7070223`            | `mine`, `ventilation`, `carbon monoxide`, `toxic gas`, `reversal`, `spontaneous combustion`, `fire`           |
|  48 | `B7`   | [[04-Research/papers/CS_Mine_Fire_Fuzzy_SHAW_2020.pdf]]                | 2020 | Safety and Health at Work      |    13 |  3,096 KB | `10.1016/j.shaw.2020.06.005`     | `case study`, `mine`, `explosion`, `ventilation`, `methane`, `wireless sensor`, `carbon monoxide`             |
|  49 | `B7`   | [[04-Research/papers/CS_Mine_MultiLayer_Digital_Twin_2025.pdf]]        | 2025 | Sensors                        |    41 |  5,882 KB | `10.3390/s25216650`              | `case study`, `mine`, `explosion`, `ventilation`, `methane`, `digital twin`, `wireless sensor`                |
|  50 | `B7`   | [[04-Research/papers/CS_Mine_Roadway_Smoke_Test_2023.pdf]]             | 2023 | Scientific Reports             |    11 |  2,892 KB | `10.1038/s41598-023-30779-6`     | `mine`, `ventilation`, `carbon monoxide`, `reversal`, `fire`, `coal`                                          |
|  51 | `B7`   | [[04-Research/papers/CS_Pike_River_Royal_Commission_Vol1_2012.pdf]]    | 2012 | NZ Royal Commission            |    44 |  1,452 KB | `nzgov:pikeriver_vol1_2012`      | `mine`, `explosion`, `ventilation`, `methane`, `fire`, `coal`                                                 |
|  52 | `B7`   | [[04-Research/papers/CS_Pike_River_Royal_Commission_Vol2_2012.pdf]]    | 2012 | NZ Royal Commission            |   404 |  5,645 KB | `nzgov:pikeriver_vol2_2012`      | `mine`, `explosion`, `ventilation`, `methane`, `carbon monoxide`, `spontaneous combustion`, `fire`            |
|  53 | `B7`   | [[04-Research/papers/CS_Polish_High_Methane_Mines_2020.pdf]]           | 2020 | Mining Metallurgy & Explorat…  |    13 |    616 KB | `10.1007/s42461-020-00190-0`     | `case study`, `mine`, `explosion`, `ventilation`, `methane`, `spontaneous combustion`, `fire`                 |
|  54 | `B7`   | [[04-Research/papers/CS_Reversal_Vent_Gas_2025.pdf]]                   | 2025 | Fire                           |    12 |  3,795 KB | `10.3390/fire8040158`            | `case study`, `mine`, `explosion`, `ventilation`, `methane`, `carbon monoxide`, `toxic gas`                   |
|  55 | `B7`   | [[04-Research/papers/CS_Turkish_Mine_Vent_Failures_2026.pdf]]          | 2026 | International Journal of Coa…  |    26 | 10,068 KB | `10.1007/s40789-026-00894-6`     | `mine`, `explosion`, `ventilation`, `methane`, `carbon monoxide`, `toxic gas`, `reversal`                     |
|  56 | `B7`   | [[04-Research/papers/CS_Underground_Mine_IoT_WSN_2024.pdf]]            | 2024 | Sensors                        |    31 |  4,544 KB | `10.3390/s24216971`              | `case study`, `mine`, `explosion`, `ventilation`, `digital twin`, `wireless sensor`, `toxic gas`              |
|  57 | `B7`   | [[04-Research/papers/CS_Vent_Methane_Spont_Comb_2020.pdf]]             | 2020 | Energies                       |    31 |  9,983 KB | `10.3390/en13184891`             | `case study`, `mine`, `explosion`, `ventilation`, `methane`, `carbon monoxide`, `spontaneous combustion`      |

---

## Full Titles & Download Provenance (`manifest.json`)

1. **`B1_Coal_Heading_Vent_2024.pdf`:** *Experimental and numerical simulation study on forced ventilation and dust removal of coal mine heading surface* (2024)
2. **`B1_Niubo_2025.pdf`:** *Assessing mine ventilation optimization and friction factor determination for underground mines* (Maria Niubó, José Juan de Felipe, Marc Bascompta et al., 2025)
3. **`B1_Pastore_2024_Tracer_Dispersion.pdf`:** *Dispersion of artificial tracers in ventilated caves* (Claudio Pastore, et al., 2024)
4. **`B1_Wang_2025_Dynamic_Multi_Path_Airflow_Ana.pdf`:** *Dynamic Multi-Path Airflow Analysis and Dispersion Coefficient Correction for Enhanced Air Leakage Detection in Complex Mine Ventilation Systems* (Yadong Wang, Shaobin Jia, Mingze Guo et al., 2025)
5. **`B1_Widiatmojo_Sasaki_2013.pdf`:** *Discrete Tracer Point Method to Evaluate Turbulent Diffusion in Circular Pipe Flow* (Arif Widiatmojo, Kyuro Sasaki, Nuhindro Priagung Widodo et al., 2013)
6. **`B1_Xu_2025_SF6_Tracer_Diffusion.pdf`:** *Diffusion principles of SF6 tracer gas: constraints on SF6 mixing distance in mine tunnels* (Fang Xu, Jian Liu, Dong Wang et al., 2025)
7. **`B2_Gas_Pipeline_Leak_Loc_2012.pdf`:** *Hierarchical Leak Detection and Localization Method in Natural Gas Pipeline Monitoring Sensor Networks* (2012)
8. **`B2_Hutchinson_2017_STE_Review.pdf`:** *A review of source term estimation methods for atmospheric dispersion events using static or mobile sensors* (Michael Hutchinson, Hyondong Oh, Wen-Hua Chen, 2017)
9. **`B2_Liu_2022_Efficient_Graphical_Algorithm_.pdf`:** *Efficient Graphical Algorithm of Sensor Distribution and Air Volume Reconstruction for a Smart Mine Ventilation Network* (Yujiao Liu, Zeyi Liu, Ke Gao et al., 2022)
10. **`B2_Mine_Roadway_Inversion_2026.pdf`:** *Air-Dispersion-Model-Based Identification and Sparse Regression Inversion of Radon Sources in Uranium-Mine Roadways* (2026)
11. **`B2_MultiSensor_Gas_STE_2022.pdf`:** *A Novel Multi-Sensor Data-Driven Approach to Source Term Estimation of Hazardous Gas Leakages in the Chemical Industry* (2022)
12. **`B2_Rahbar_2019.pdf`:** *Design and Performance Evaluation of an Algorithm Based on Source Term Estimation for Odor Source Localization* (Faezeh Rahbar, Ali Marjovi, Alcherio Martinoli, 2019)
13. **`B2_Transformer_Gas_Loc_2024.pdf`:** *Source Localization of the Chemical Gas Dispersion Using Recursive Tracking With Transformer* (Jungjae Son, Minjae Kang, Byungheon Lee et al., 2024)
14. **`B2_Xie_2026_Methane_STE_Review.pdf`:** *A Review of Source-Term Estimation for Continuous Methane Monitoring: From Data Acquisition to Modeling and Estimation* (Zhengyi Xie, Jianfeng Tang, Rongqiang Li et al., 2026)
15. **`B3_Casota_2026.pdf`:** *Influence of Airflow Rate and Relative Humidity on the Thermal Efficiency and Energy Consumption of Underground Mine Ventilation Systems* (Maria-Isabela CAȘOTĂ (Ghicajanu), Dan Codruț Petrilean, 2026)
16. **`B3_Kumar_Maity_2022_India_VOD_Tandsi.pdf`:** *Energy Savings Through VOD (Ventilation-on-Demand) Analysis in Indian Underground Coal Mine* (Manoj Kumar, Tanmoy Maity, Mukesh Kumar Kirar, 2022)
17. **`B3_Li_2023_Different_Prevention_Effects_o.pdf`:** *Different Prevention Effects of Ventilation Dilution on Methane Accumulation at High Temperature Zone in Coal Mine Goafs* (Lin Li, Tiantian Liu, Zhiqiang Li et al., 2023)
18. **`B3_Tutak_Brodny_2018.pdf`:** *Analysis of the Impact of Auxiliary Ventilation Equipment on the Distribution and Concentration of Methane in the Tailgate* (Magdalena Tutak, Jarosław Brodny, 2018)
19. **`B3_Vallejo_Molina_2024.pdf`:** *Application of Artificial Intelligence to the Alert of Explosions in Colombian Underground Mines* (Luis Fernando Vallejo-Molina, Astrid Blandón, Sebastian Lopez et al., 2024)
20. **`B4_BLE_Mesh_Eval_2018.pdf`:** *The Bluetooth Mesh Standard: An Overview and Experimental Evaluation* (2018)
21. **`B4_BLE_Underground_Mine_2022.pdf`:** *Future Wireless Communication Technology towards 6G IoT: An Application-Based Analysis of IoT in Real-Time Location Monitoring of Employees Inside Underground Mines by Using BLE* (2022)
22. **`B4_Jacksha_Zhou_2016_RF_Corner_Loss.pdf`:** *Measurement of RF propagation around corners in underground mines and tunnels* (Ronald Jacksha, Chenming Zhou, 2016)
23. **`B4_Natgunanathan_2023.pdf`:** *Bluetooth Low Energy Mesh: Applications, Considerations and Current State-of-the-Art* (Iynkaran Natgunanathan, Niroshinie Fernando, Seng W. Loke et al., 2023)
24. **`B4_Park_Choi_2021.pdf`:** *Bluetooth Beacon-Based Mine Production Management Application to Support Ore Haulage Operations in Underground Mines* (Sebeom Park, Yosoon Choi, 2021)
25. **`B4_Ripple_BLE_Mine_2026.pdf`:** *Messaging Without Infrastructure in Underground Mines: A Simulation Study of Bluetooth Low Energy Mesh Messaging* (Vaibhav, Abhinav, Meghana et al., 2026)
26. **`B4_Tunnel_24GHz_Meas_2012.pdf`:** *Measurement of Distributed Antenna Systems at 2.4 GHz in a Realistic Subway Tunnel Environment* (Ke Guan, Zhangdui Zhong, José I. Alonso et al., 2012)
27. **`B5_Bowling_2011.pdf`:** *Design of an Experimental Mine Simulator for the Development of a Procedure for Utilization Multiple Tracer Gases in Underground Mines* (2011)
28. **`B5_Novella_Rodriguez_2022.pdf`:** *Physical Modeling and Structural Properties of Small-Scale Mine Ventilation Networks* (David Fernando Novella Rodríguez, Emmanuel Witrant, Christian Commault, 2022)
29. **`B5_Radoi_2025_Lupeni_Vent_Network.pdf`:** *Updated analysis of the complex ventilation network of the Lupeni Mine* (Florin Rădoi, Corneliu Boantă, Androo Paul Gherghelaș et al., 2025)
30. **`B5_Vent_Model_Cal_2018.pdf`:** *Calibration of Mine Ventilation Network Models Using the Non-Linear Optimization Algorithm* (2018)
31. **`B6_Basu_2019_Fire_monitoring_in_coal_mines_.pdf`:** *Fire monitoring in coal mines using wireless underground sensor network and interval type-2 fuzzy logic controller* (Sweta Basu, Sutapa Pramanik, Sanghamitra Dey et al., 2019)
32. **`B6_Palacin_2019.pdf`:** *Application of an Array of Metal-Oxide Semiconductor Gas Sensors in an Assistant Personal Robot for Early Gas Leak Detection* (Jordi Palacín, David Martínez, Eduard Clotet et al., 2019)
33. **`B6_Stoicuta_2023.pdf`:** *Application of Optical Communication for an Enhanced Health and Safety System in Underground Mine* (Olimpiu Stoicuța, Simona Mirela Riurean, Sorin Burian et al., 2023)
34. **`CS_Ammonia_Refrig_Accidents_2022.pdf`:** *Study on the Regularity of Ammonia-Related Refrigeration Accidents in China from 2010 to 2020* (Cong Luo, Yunsheng Zhao, Ke Xu, 2022)
35. **`CS_China_Coal_Explosion_Factors_2022.pdf`:** *Analysis of the Interaction Mechanism of the Risk Factors of Gas Explosions in Chinese Underground Coal Mines* (Jinjia Zhang, Yiping Zeng, Genserik Reniers et al., 2022)
36. **`CS_Coal_Mine_Digital_Twin_2023.pdf`:** *Research on coal mine safety management based on digital twin* (Jiaqi Wang, Yanli Huang, Wenrui Zhai et al., 2023)
37. **`CS_Confined_Space_Toxic_Gas_2023.pdf`:** *Helmet-Mounted Real-Time Toxic Gas Monitoring and Prevention System for Workers in Confined Spaces* (Janani Priyanka Perumpally Rajakumar, Jaeho Choi, 2023)
38. **`CS_Deep_Mine_Spont_Comb_2023.pdf`:** *Study on Spontaneous Combustion Characteristics and Early Warning of Coal in a Deep Mine* (Caiping Wang, Yuxin Du, Yin Deng et al., 2023)
39. **`CS_Heading_Fire_Aux_Vent_2025.pdf`:** *A CFD analysis of equipment fires in an underground development heading for improved auxiliary ventilation* (Oluwafemi B. Salami, Jürgen F. Brune, Guang Xu, 2025)
40. **`CS_IEEE_IoTJ_Mine_Monitoring_2023.pdf`:** *Recent Advancements in IoT Implementation for Environmental, Safety, and Production Monitoring in Underground Mines* (Huili Zhang, Binghao Li, Mahmoud Karimi et al., 2023)
41. **`CS_India_Adriyala_Experience_2016.pdf`:** *Construction and operation of high capacity longwall project - Adriyala experience* (Kumar B Ramesh, S. Chandrasekhar, Reddy B Veera, 2016)
42. **`CS_India_Adriyala_Ventilation_2015.pdf`:** *Planning of Ventilation Requirements for Deep Mechanised Long Wall Faces – A Case Study of Adriyala Longwall Project of The Singareni Collieries Company Limited (SCCL)* (A. Manohar Rao, S. V. S. S. Ramalingeswarudu, G. Venkateswarlu, 2015)
43. **`CS_India_Coal_Explosions_Review_2022.pdf`:** *Review of preventive and constructive measures for coal mine explosions: An Indian perspective* (Santosh Kumar Ray, Asfar Mobin Khan, Niroj Kumar Mohalik et al., 2022)
44. **`CS_India_Coal_SelfHeating_2014.pdf`:** *Assessment of Self-Heating Susceptibility of Indian Coal Seams – A Neural Network Approach* (Durga Charan Panigrahi, Santosh Kumar Ray, 2014)
45. **`CS_India_Coal_WSN_Safety_2022.pdf`:** *Optimization of Environmental Data to Improve Safety in Coal Mine using Wireless Sensor Network* (Syed Jalal Ahmad, Mohammed Moyed Ahmed, Ishrath Unissa, 2022)
46. **`CS_MSHA_Upper_Big_Branch_2010.pdf`:** *Report of Investigation — Fatal Underground Mine Explosion, Upper Big Branch Mine-South* (Norman G. Page et al. (MSHA), 2011)
47. **`CS_Mine_Ascensional_Fire_Exp_2024.pdf`:** *Experiments on a Mine System Subjected to Ascensional Airflow Fire and Countermeasures for Mine Rescue* (Mingqian Zhang, Zongxiang Li, 2024)
48. **`CS_Mine_Fire_Fuzzy_SHAW_2020.pdf`:** *Application of Fuzzy Logic for Predicting of Mine Fire in Underground Coal Mine* (Esmatullah Danish, Mustafa Onder, 2020)
49. **`CS_Mine_MultiLayer_Digital_Twin_2025.pdf`:** *Development of an Advanced Multi-Layer Digital Twin Conceptual Framework for Underground Mining Operations* (Carlos Cacciuttolo, Edison Atencio, Seyedmilad Komarizadehasl et al., 2025)
50. **`CS_Mine_Roadway_Smoke_Test_2023.pdf`:** *Smoke dispersion test and emergency control plan of fire in mine roadway during downward ventilation* (Dongjie Hu, Zongxiang Li, Haiwen Wang et al., 2023)
51. **`CS_Pike_River_Royal_Commission_Vol1_2012.pdf`:** *Royal Commission on the Pike River Coal Mine Tragedy — Volume 1: Overview* (Royal Commission on the Pike River Coal Mine Tragedy, 2012)
52. **`CS_Pike_River_Royal_Commission_Vol2_2012.pdf`:** *Royal Commission on the Pike River Coal Mine Tragedy — Volume 2: Detailed Findings* (Royal Commission on the Pike River Coal Mine Tragedy, 2012)
53. **`CS_Polish_High_Methane_Mines_2020.pdf`:** *Enhancing Safety in the Polish High-Methane Coal Mines: an Overview* (Nikodem Szlazak, Dariusz Obracaj, Justyna Swolkień, 2020)
54. **`CS_Reversal_Vent_Gas_2025.pdf`:** *Simulation of Gas Migration in Mines During Reversal Ventilation: A Case Study* (Mingqian Zhang, Zongxiang Li, 2025)
55. **`CS_Turkish_Mine_Vent_Failures_2026.pdf`:** *Failure to learn from the past: Persistent ventilation vulnerabilities in Turkish underground coal mines* (K. Baris, 2026)
56. **`CS_Underground_Mine_IoT_WSN_2024.pdf`:** *Internet of Things Long-Range-Wide-Area-Network-Based Wireless Sensors Network for Underground Mine Monitoring* (Carlos Cacciuttolo, Edison Atencio, Seyedmilad Komarizadehasl et al., 2024)
57. **`CS_Vent_Methane_Spont_Comb_2020.pdf`:** *The Impact of the Ventilation System on the Methane Release Hazard and Spontaneous Combustion of Coal in the Area of Exploitation — A Case Study* (Magdalena Tutak, Jarosław Brodny, Dawid Szurgacz et al., 2020)
