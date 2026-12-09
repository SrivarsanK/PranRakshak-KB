---
type: research
project: "PranRakshak"
section: "04-Research"
sectionId: "SEC-05"
status: active
date: "2026-12-09"
topic: "NIOSH 90-degree corner attenuation, Guan subway 2.4 GHz path loss/fading, Ripple connectivity vs spacing, and 11-byte unsegmented BLE Mesh proof from B4 + W6/W7."
papers_read: 7
articles_read: 4
updatedAt: "2026-12-09T16:10:00+05:30"
tags:
  - research
  - deep-extraction
  - d4
  - project/pranrakshak
  - sec-05
---

> [!info] Navigation · **PranRakshak Deep Research Extractions**
> [[INDEX|🏠 Home]] · [[04-Research/_MOC|← 04 Research Hub]] · [[04-Research/Deep-Research-Empirical-Synthesis-And-Audit|Synthesis & Audit →]] · [[04-Research/papers/CATALOG|📄 PDF Catalog]] · [[04-Research/web-corpus/CATALOG|🌐 Web Catalog]]

# Deep Extraction D4 — Underground 2.4 GHz Waveguide RF & BLE Mesh Protocol Limits

> **Coverage:** `7` Full-Text PDFs · `4` Web Articles (`D4_BLE_Tunnel_RF_And_Mesh`)

---

## Empirical Constants & Quantitative Findings

| Parameter / Metric | Observed Value / Formula | Test / Protocol Condition | Citation |
|---|---|---|---|
| **90° Corner Loss @ 2450 MHz (Far Tx = 70 m, Concrete Tunnel)** | `VVV`: **28 dB** (`3 m` in side); `HHH`: **53 dB** (`5 m`); `HHL`: **58 dB** (`5 m`) | Grand Coulee Dam (`1.8×2.4 m` main, `1.5×2.1 m` side, smooth concrete) | `[B4_Jacksha_Zhou_2016_RF_Corner_Loss.pdf, pp. 4, 19, 21]` |
| **90° Corner Loss @ 2450 MHz (Near Tx = 10 m, Concrete Tunnel)** | `VVV`: **36 dB** (`10 m`); `HHH`: No data; `HHL`: **53 dB** (`10 m`) | Grand Coulee Dam (`1.8×2.4 m` main, `1.5×2.1 m` side) | `[B4_Jacksha_Zhou_2016_RF_Corner_Loss.pdf, pp. 20, 22]` |
| **90° Corner Loss @ 2450 MHz (Far Tx = 70 m, Shotcrete Coal Mine)** | `VVV`: **47 dB** (`10 m`); `HHH`: **45 dB** (`7 m`); `HHL`: **40 dB** (`7 m`) | NIOSH SRCM (`2.7×1.6–2.0 m`, rough shotcrete, steel beams, cables, rails) | `[B4_Jacksha_Zhou_2016_RF_Corner_Loss.pdf, pp. 4, 19, 21]` |
| **90° Corner Loss @ 2450 MHz (Far Tx = 90 m, High-Seam Coal Mine)** | `VVV`: **27 dB** (`7 m`); `HHH`: **41 dB** (`10 m`); `HHL`: **50 dB** (`14 m`) | Western Coal Mine (`5.6–5.9×2.7–3.4 m` main, `5.2–5.3×2.4–2.7 m` crosscut) | `[B4_Jacksha_Zhou_2016_RF_Corner_Loss.pdf, pp. 4, 19, 21]` |
| **90° Corner Loss (Near Tx = 10 m SRCM / 20 m Coal Mine)** | **No apparent corner loss** (smooth near-zone transition into crosscut) | Near-zone propagation extends past junction in rough/wider mines | `[B4_Jacksha_Zhou_2016_RF_Corner_Loss.pdf, pp. 4, 6]` |
| **2.4 GHz Tunnel Path-Loss Model & Reference** | $\text{PL}(d) = \text{PL}(d_0) + 10n\log_{10}(d/d_0) + X_\sigma$, **$d_0 = 1\text{ m}$** | Madrid Subway Line 10 (`2400–2481 MHz`, $+20\text{ dBm}$ TX, $8\text{ dBi}$ ant) | `[B4_Tunnel_24GHz_Meas_2012.pdf, pp. 1–3]` |
| **2.4 GHz Straight/Curved Tunnel Attenuation Slope** | Wide: **69.5 dB/km** (`0.0695 dB/m`); Narrow: **85.9 dB/km** (`0.0859 dB/m`) | Arched subway: Wide (`9.8×6.2 m`) vs Narrow (`4.8×5.3 m`) | `[B4_Tunnel_24GHz_Meas_2012.pdf, p. 4]` |
| **2.4 GHz Tunnel Shadow Fading ($\sigma$) & Fast Fading** | Wide $\sigma = \mathbf{2.75\text{ dB}}$; Narrow $\sigma = \mathbf{4.17\text{ dB}}$; 4-Tx Power-Sum $\sigma = \mathbf{5.8\text{ dB}}$; **Nakagami-m** fast fading (`91`-sample Lee window) | Lognormal Gaussian $X_\sigma$ across NSZ / LOS / FLOS regions (Table I cell values unextracted graphic) | `[B4_Tunnel_24GHz_Meas_2012.pdf, pp. 3–4]` |
| **2.4 GHz Vehicle Near-Shadowing (NSZ) Fade Depth** | Up to **21.4 dB** (wide `9.8×6.2 m`); up to **32.1 dB** (narrow `4.8×5.3 m`, `31.2 dB` in Concl.) | `60 m` 4-car train passing wall-mounted Tx (`4 m` high, `0.25 m` off wall) | `[B4_Tunnel_24GHz_Meas_2012.pdf, pp. 1–4]` |
| **2.4 GHz Underground Path-Loss Exponents ($n$)** | Mock tunnel: **$1.6\text{--}1.75$**; Narrow stope: **$2.3\text{--}2.9$**; Ripple baseline: **$2.0$** | Cited from Ikeda et al. (2021) `[24]` & used in Ripple tunnel simulator | `[B4_Ripple_BLE_Mine_2026.pdf, pp. 3, 8]` |
| **BLE Underground Mine Beacon Config (Field Trial)** | TX **+4 dBm**, period **200 ms (5 Hz)**, IP66 + plastic bag + dehumidifier, max rated `200 m` | Beacon i3 (`CC2541/nRF51822`, `2× AA 2500 mAh` >5 yr) @ 40 limestone mine points | `[B4_Park_Choi_2021.pdf, pp. 7–8, 11]` |
| **Underground Tunnel Relay Spacing vs Connectivity & `<60 s` DR** | `none`: `18.1%` conn, `DR(60s)=25.8%/28.5%`; `100 m`: `22.9%` conn, `32.6%/38.0%`; `50 m`: `45.5%` conn, `43.7%/59.4%`; **`25 m`**: **`97.8%` conn**, **`55.9%` (`83.7%` @ $p=1$) / `86.2%` GS** (`median 1–2 s`) | `2,450 m` tunnel, `R=50 m`, `Lc=30 dB`, `σ=4 dB`, `TTL=7` (`8` hops max), PM vs GS | `[B4_Ripple_BLE_Mine_2026.pdf, pp. 9–11, Tables 5–6]` |
| **BLE Mesh Spec Range, Scale & Hop Limits** | Max **`32,000`** nodes (`127` hops max TTL); `125 kbps–2 Mbps`; `100 m–1 km` (table); **`1–20 ms`/hop** (non-LPN); real-time **`< 500 ms`** | Bluetooth Mesh Profile v1.0/1.0.1; RFC 5826 real-time threshold | `[B4_Natgunanathan_2023.pdf, pp. 12, 14, 16]` |
| **BLE Mesh 1-Hop / Multi-Hop Experimental RTT (`nRF52832`)** | 1-hop RTT: **23.653 ms** (`23.248 ms` theory); 2-hop (6 neighbors): **35.16 ms**; 3-hop: **~3× 1-hop** | `0 dBm`, `1 Mbps`, `10 ms` scan (`100%` duty), `20 ms` max backoff, `41 B` pkt / `40 B` ACK, `TTL=4` | `[B4_BLE_Mesh_Eval_2018.pdf, pp. 13–15]` |
| **BLE Mesh Radio TX & Processing Breakdown** | `0.490 ms`/ch (`41 B` pkt), `0.482 ms`/ch (`40 B` ACK), `0.152 ms` startup -> `1.132 ms` avg TX; processing `1 ms` + `0.8 ms`/extra hop | `1 Mbps` GFSK across channels 37, 38, 39; backoff `[0, 20 ms]` dominates RTT | `[B4_BLE_Mesh_Eval_2018.pdf, p. 13]` |
| **BLE Mesh Retransmission & Interference Impact** | Retransmit (`TTL=4`): **`{0, 280, 280, 560, 1120, 2240, 4480, 8690} ms`** (`8` tries / **`30 s`** timeout); `9` BLE beacons (`20 ms`) raise RTT to **`~280 ms`** | Nordic nRF52832 Mesh stack; Wi-Fi interference reduces 1-hop PDR by **~10%** | `[B4_BLE_Mesh_Eval_2018.pdf, pp. 16–17]`; `[B4_Natgunanathan_2023.pdf, p. 18]` |
| **Linear-Chain Group ACK Collision Loss** | Gateway ACK reception: **`91%`** (`1–5 cm`), **`78%`** (`10 m` star), **`63%`** (**`10 m` linear**, 37% loss) | `10` nodes + `1` gateway (`TTL=4`); simultaneous BLE ads within **`0.1–1 s`** collide | `[B4_Natgunanathan_2023.pdf, pp. 20–21]` |
| **Unsegmented vs Segmented (SAR) PDU Limits** | Unsegmented max = **11 octets** (**3B vendor opcode + 8B payload**, or 2B SIG + 9B); SAR max = **384 B**, max **`4`** retransmits, **`10 s`** Incomplete timer | ESP-BLE-MESH v1.0.1 (`ESP32-C3`); client ACK timeout = **`4 s`** (blocks DST sends) | `[W6_003_ESP_IDF_ESP32_C3_ESP_BLE_MESH_FAQ.md / docs.espressif.com]`; `[W7_Bluetooth_mesh_networking.md / en.wikipedia.org]` |

---

## Specification Audit Against PRAN RAKSHAK Baseline

# PranRakshak Baseline Spec Audit (RF Propagation, Underground BLE & BLE Mesh)

## (a) Priors CONFIRMED by Evidence

1. **11-Byte Unsegmented Vendor PDU (`3B Vendor Opcode + 8B Params`) — STRONGLY CONFIRMED & OPTIMAL:**
   - Espressif's official ESP32-C3 ESP-BLE-MESH FAQ (`W6_003` §2.8, line 903) confirms verbatim: total unsegmented access payload is **11 octets**, and *"For vendor messages, due to the 3-octets opcode, the remaining payload length is **8 octets**"* (and §1.19 confirms `< 11 bytes` single-packet efficiency for heartbeats).
   - Literature proves avoiding Segmentation and Reassembly (SAR) is vital for underground reliability and `<5 s` / `<60 s` latency:
     - **Shorter PDUs maximize PDR & minimize delay:** `Karlsson [8]` in `[B4_Natgunanathan_2023.pdf, p. 18]` showed PDR drops and latency rises linearly with message size; `Rondón et al. [6]` (`p. 17`) proved shorter `TiPDUs` yield significantly lower congestion probability across all PERs.
     - **SAR failure modes avoided:** Segmented SAR transmits each fragment independently at relays (`W6_003` §2.13), caps retries at **`4`** (`§5.1`), imposes a **`10 s` Incomplete Timer** timeout (`§5.3`), and risks **`CONFIG_BLE_MESH_RX_SEG_MSG_COUNT`** buffer exhaustion (`§5.5`). Fitting `disp_cm` (`uint16`) + Stage B telemetry into ONE unsegmented **11-byte** packet eliminates SAR fragmentation collapse.
2. **Mandatory Corner / Junction Relays — STRONGLY CONFIRMED:**
   - `Jacksha & Zhou (2016)` measured **27–58 dB** around-the-corner attenuation at `2450 MHz` across concrete and coal mines `[B4_Jacksha_Zhou_2016_RF_Corner_Loss.pdf, p. 19]`, while `Ripple (2026)` proved zero propagation through rock (`p. 6`) and showed that placing relays **at junctions** eliminates sensitivity to `20–45 dB` corner losses (`< 0.01%` degree change, `pp. 14–16`). Moreover, `Jacksha & Zhou` showed placing Tx near a corner (`10–20 m` in rough/wide mines) preserves near-zone coupling without a sharp modal-coupling drop (`pp. 4, 6`).
3. **Sub-Second Multi-Hop Mesh Latency for Unsegmented Alerts — CONFIRMED:**
   - `Baert et al. (2018)` measured **23.653 ms** 1-hop RTT (`~11.6 ms` one-way) and linear scaling (`~35 ms` one-way at 3 hops) on `1 Mbps` ADV bearer (`20 ms` max backoff) `[B4_BLE_Mesh_Eval_2018.pdf, pp. 13–15]`, matching `[B4_Natgunanathan_2023.pdf, pp. 12, 14]` (`1–20 ms`/hop for non-LPN nodes). Multi-hop flush delivery easily fits inside PranRakshak's `25–60 s` Stage B window (and `<5 s` Stage A budget) *when links are connected*.
4. **BLE `1 Mbps` ADV-Bearer Default on ESP32-C3 (`ESP-BLE-MESH` / Zephyr Mesh v1.0.1) — CONFIRMED:**
   - `Baert et al. (2018)` proved `2 Mbps` PHY reduces receiver sensitivity/PSD and shrinks range (`pp. 18–20`), while BLE 5 Long Range (`125/500 kbps` Coded PHY) is unsupported by standard Mesh v1.0 ADV stacks (`p. 20`). ESP-BLE-MESH on ESP32-C3 runs certified Mesh Profile v1.0.1 over ADV/GATT bearers (`W6_001`).

---

## (b) Parameters Needing REFINEMENT or CORRECTION

1. **`twin_physics_sim.py` Straight Path Loss (`0.35 dB/m`) — OVERESTIMATES Far-Zone Tunnel Waveguide Attenuation by 4×–5×:**
   - PranRakshak assumes **`0.35 dB/m`** (`350 dB/km`) straight attenuation.
   - `Guan et al. (2012)` measured `2.4 GHz` far-zone attenuation rates of **`69.5 dB/km` (`0.0695 dB/m`)** in a wide (`9.8 × 6.2 m`) tunnel and **`85.9 dB/km` (`0.0859 dB/m`)** in a narrow (`4.8 × 5.3 m`) subway tunnel `[B4_Tunnel_24GHz_Meas_2012.pdf, p. 4]`, with lognormal shadow fading `σ = 2.75–4.17 dB` (`5.8 dB` multi-TX envelope) and near-zone log-distance path-loss exponent $n \approx 1.6\text{--}1.75$ (mock tunnel) to $2.3\text{--}2.9$ (narrow stope) cited in `[B4_Ripple_BLE_Mine_2026.pdf, p. 3]`.
   - **Correction:** Replace constant `0.35 dB/m` in `twin_physics_sim.py` with the **two-regime tunnel model** (`d0 = 1 m` log-distance near zone with $n \approx 2.0\text{--}2.9$ transitioning to far-zone waveguide slope **`0.07–0.09 dB/m`** in wide/smooth drifts, steeper only in rough narrow `≤ 2.7 m` headings) **plus** stochastic shadow fading ($\sigma = 3\text{--}4.2\text{ dB}$) and transient **21–32 dB vehicle near-shadowing** (`Guan et al. 2012, p. 4`).
2. **`twin_physics_sim.py` 90° Corner Penalty (`30 dB`) — OPTIMISTIC UNDERESTIMATE for Horizontal/Small Rough Headings:**
   - At `2450 MHz` (`2.4 GHz`), `Jacksha & Zhou (2016)` measured `90°` corner losses spanning **`27 to 58 dB`** `[B4_Jacksha_Zhou_2016_RF_Corner_Loss.pdf, p. 19]`:
     - **`30 dB` is ONLY valid for `VVV` (vertical) polarization in smooth concrete (`28 dB`) or wide high-seam coal (`27 dB`)**.
     - In a **small rough shotcrete coal mine (SRCM `2.7 × 1.6–2.0 m`)**, `VVV` hit **`47 dB`** (`HHH = 45 dB`, `HHL = 40 dB`).
     - With **`HHH` / `HHL`** (horizontal PCB/ceramic antennas mounted on ribs/roof), corner loss reached **`40–58 dB`** across all three sites!
   - **Correction:** Mandate **vertical (`VVV`) antenna mounting** on tunnel ribs (`1.2 m+` height) or place a relay **directly at every junction (`< 5–10 m`)**, and parameterize corner loss in `twin_physics_sim.py` as **`27–47 dB` (`VVV`) / `40–58 dB` (`HHH/HHL`)** rather than fixed `30 dB`.
3. **Node Spacing (`L = 15..50 m`) — `L = 50 m` Fails Under Shadowing & Single-Relay Outages; Target `L ≤ 25 m` (or `≤ R/2`):**
   - `Ripple (2026)` proved that when nominal BLE range $R = 50\text{ m}$ and relays are spaced at **`50 m`**, correlated shadowing ($\sigma = 4\text{ dB}$) leaves nodes connected only **`45.5%`** of the time and `<60 s` delivery at **`43.7%–59.4%`** (falling to **`38.1%`** at `50%` relay availability) `[B4_Ripple_BLE_Mine_2026.pdf, pp. 9–12, Tables 5–6]`.
   - At **`L = 25 m`** (`2-hop overlap`, $\le R/2$), connectivity jumps to **`97.8%`** and `<60 s` delivery reaches **`83.7%–86.2%`** (median `1–2 s`).
   - Also, `Park & Choi (2021)` required **`+4 dBm`** TX power and **`200 ms` (`5 Hz`)** beacons inside a wet limestone mine, while indoor BLE Mesh trials showed sharp degradation past **`24 m`** `[B4_Natgunanathan_2023.pdf, pp. 9, 11]`.
   - **Correction:** Cap real-mine spacing at **`L = 15–25 m`** (for 2-hop bypass resilience if one relay dies or a vehicle causes a `32 dB` NSZ shadow) and set `TTL ≥ (max gallery hops + margin)` (default `TTL = 7` caps at `8` hops = `200 m` at `25 m` spacing; BT Mesh permits up to `TTL = 127` `[B4_Natgunanathan_2023.pdf, p. 12]`).
4. **BLE Mesh Transport Mode (`Unacked Server Publish` vs `Acked Client Send`) & Flood Suppression:**
   - **Avoid simultaneous multi-node ACKs:** `Natgunanathan et al. (2023)` proved in a **`10 m` linear tunnel-like array** that **37% of ACKs (`63%` reception)** were lost due to `0.1–1 s` BLE advertising collisions `[pp. 20–21]`.
   - **Avoid blocking Client ACK waits:** ESP-BLE-MESH `esp_ble_mesh_client_model_send_msg()` defaults to a **`4 s` response timeout** and **blocks** new sends to that unicast DST (`Error Busy sending message to DST xxxx`) `[W6_003 §2.4, §5.7]`.
   - **Avoid probabilistic relay suppression on linear chains:** `Ripple (2026)` showed adaptive probabilistic relaying (`p < 1`) cuts floods fatally in 1D chains where every node is a cut vertex (`55.9%` vs `84.1%` at `25 m`, `p. 11, p. 15`).
   - **Correction:** Send the 11-byte Stage B `I_50` payload as **unacknowledged (`esp_ble_mesh_server_model_send_msg` / `esp_ble_mesh_model_publish`)** with **Network Transmit repeats** (BLE Mesh natively repeats 3 channels), **deterministic relaying (`p = 1`)** (`TTL > 1`), randomized backoff/reporting jitter, and **application-level sequence ID + optional staggered retry** (instead of synchronous group ACKs). Also verify **NVS provisioning persistence** (`W6_003` §1.16 vs §2.15 — self-configured keys vanish on reboot!).
5. **Benchtop `Ø150 mm` PVC Rig Does NOT Test Underground RF Attenuation:**
   - `Jacksha & Zhou (2016)` explicitly used **PVC** to build an **RF-transparent** test cart (`p. 2`). At `2.4 GHz`, a `1.8 m` / `3.6 m` `Ø150 mm` PVC tube in open lab air passes BLE straight through the pipe wall—it tests firmware/mesh packet logic and gas/airflow physics, **NOT** underground rock blockage, `27–58 dB` corner loss, or waveguide path loss. (If RF attenuation testing is needed on benchtop, use metallic foil/mesh shielding or TX power attenuation `-30 dBm`.)

---

## (c) Hard PHYSICAL & REGULATORY Boundaries (~20% Un-Tacklable Limit)

1. **100% RX Duty-Cycle Relay Power vs. `3.2V LiFePO4` Battery Supply (Hard Protocol-Physics Boundary):**
   - `Baert et al. (2018)` (`pp. 4, 23`) and `Natgunanathan et al. (2023)` (`pp. 13–14`) prove standard **Bluetooth Mesh Relay nodes MUST scan continuously (100% RX duty cycle)** and **cannot operate in Low-Power Node (LPN) mode** (*"not suited to implement a mesh network consisting of solely power limited nodes"* `[B4_BLE_Mesh_Eval_2018.pdf, p. 23]`).
   - **Impact:** A pure battery-powered (`3.2V LiFePO4`) ESP32-C3 acting as an always-on BLE Mesh Relay draws continuous RX radio current (draining batteries in days/weeks, vs multi-year LPN lifetimes `[B4_Natgunanathan_2023.pdf, p. 19]`). Fixed relays along a gallery either require **intrinsically safe mains/rail power** or a **non-standard synchronized wake/duty-cycled protocol** (which breaks standard Bluetooth Mesh interoperability and adds wake latency).
2. **Intrinsic Safety & Mine Regulatory Certification (`IEC 60079-11` / `MINER Act 2006`) (Hard Regulatory Boundary):**
   - Off-the-shelf `ESP32-C3`, `RPi 4`, `3.2V LiFePO4` cells, and uncertified `2.4 GHz` radios are **prohibited in explosive methane/coal-dust atmospheres** without **IEC 60079-11 Intrinsic Safety (`Ex ia / Ex ib`)** or **Ex-d flameproof** certification (`[B4_Ripple_BLE_Mine_2026.pdf, pp. 3, 16–17]`; `[B4_Jacksha_Zhou_2016_RF_Corner_Loss.pdf, p. 1]`). Any real gassy coal deployment requires full Ex-certified enclosures, energy-limited barriers, and DGMS/MSHA approval.
3. **Zero Through-Rock Penetration & Roof-Fall / Flood Isolation (Hard EM Boundary):**
   - At `2.4 GHz`, RF signals cannot penetrate solid rock strata (`[B4_Ripple_BLE_Mine_2026.pdf, pp. 3, 6, 16]`; `[B4_BLE_Underground_Mine_2022.pdf, p. 16]`). A single roof fall, flooded dip, or dead-end heading breakdown that severs a linear chain (`>2` consecutive relay span lost) permanently partitions the mesh unless a parallel drift or wired/TTE backup exists.
4. **Heavy Vehicle / Conveyor Transient Fade (`21–32 dB` NSZ) & Harsh Moisture/Dust Corrosion (Hard Environmental Boundary):**
   - Passing haul trucks/machinery in narrow headings create **`21.4–32.1 dB` near-shadowing dropouts** (`[B4_Tunnel_24GHz_Meas_2012.pdf, p. 4]`), while mine groundwater and dust degrade unsealed boards and antennas unless IP66+ sealed with desiccant (`[B4_Park_Choi_2021.pdf, p. 7]`).
5. **2.4 GHz Co-Channel Contention & Wi-Fi Coexistence Ceiling (Hard Spectrum Boundary):**
   - External BLE beacons (`9` beacons @ `20 ms` -> `280 ms` RTT spike `[B4_BLE_Mesh_Eval_2018.pdf, p. 17]`) and underground Wi-Fi APs (`~10%` 1-hop PDR loss `[B4_Natgunanathan_2023.pdf, p. 18]`, rising to `38.21%` loss in Wi-Fi-dense offices `[p. 11]`) compete directly with BLE Mesh channels 37/38/39. On ESP32-C3, enabling simultaneous Wi-Fi + ESP-BLE-MESH is restricted to Wi-Fi Station mode and throttles Wi-Fi/radio throughput (`W6_003` §3.1–3.2) — **keep the RPi 4 gateway / ESP32 bridge wired via UART/USB rather than running concurrent Wi-Fi + BLE Mesh on the same ESP32-C3 radio**.

---

## Full Page-Cited Evidence Extraction

# Full Literature Extraction: 2.4 GHz Tunnel Propagation, Underground BLE, and BLE Mesh Protocol Limits

---

## 1. NIOSH 90° Corner Attenuation & Underground Propagation (`B4_Jacksha_Zhou_2016_RF_Corner_Loss.pdf`)
- **Citation & Scope:** R. Jacksha and C. Zhou, *Measurement of RF propagation around corners in underground mines and tunnels*, Trans. Soc. Min. Metall. Explor. Inc., 2016, 340(1): 30–37 (`22 pp.`) `[B4_Jacksha_Zhou_2016_RF_Corner_Loss.pdf, p. 1]`.
- **Motivation & Apparatus:** Driven by the U.S. **MINER Act (2006)** post-accident two-way wireless communication and tracking mandate at **455, 915, 2450, and 5800 MHz** `[p. 1]`. Stationary CW Tx + mobile cart Rx with omnidirectional J-pole antennas at **1.2 m (4 ft)** height; cart built of **PVC**, carbon fiber, plastic, and plywood (**RF-transparent materials**) placing operator ~**2 m (6.6 ft)** ahead of Rx antenna; 10-m distance markers via 50 Ω switch nulls `[pp. 2–3]`.
- **Three Test Sites `[pp. 3–4, 19]`:**
  1. **Grand Coulee Dam (concrete tunnel):** Main tunnel **1.8 m (W) × 2.4 m (H)** (arched ceiling from 1.5 m); side tunnel **1.5 m (W) × 2.1 m (H)** (arched ceiling from 1.4 m); very smooth concrete walls with single ceiling conduit pipe. Tx placed at **70 m** (far zone) and **10 m** (near zone) from crosscut centerline (`< 3 m` width rule).
  2. **NIOSH Safety Research Coal Mine (SRCM):** Small-dimension shotcrete-lined coal mine; main entry & crosscut **2.7 m (W) × 1.6–2.0 m (H)**; very rough shotcrete walls/ceiling, steel support beams under shotcrete, electric/comms cables on both walls, floor rails. Tx placed at **70 m** and **10 m**.
  3. **Western High-Seam Coal Mine:** Main entry **5.6–5.9 m (W) × 2.7–3.4 m (H)**; crosscut **5.2–5.3 m (W) × 2.4–2.7 m (H)**; heavily rock-dusted walls/floor; ceiling ground control (roof bolts, steel mesh, support cables). Tx placed at **90 m** and **20 m** (`> 3 m` width rule).
- **Polarization Notation (`TxRxRx`) `[p. 5, Fig. 4 p. 11]`:**
  - `VVV`: Tx vertical, Rx vertical in main and crosscut.
  - `HHH`: Tx horizontal, Rx horizontal in main, stays horizontal relative to cart after 90° turn (becomes orthogonal to main-entry Tx in crosscut).
  - `HHL`: Tx horizontal, Rx horizontal in main, rotated 90° on cart at corner to become **longitudinal** (re-aligned parallel to main-entry Tx).
- **Measured 90° Around-the-Corner Signal Loss (`dB`) — Far Tx (70 m / 90 m) `[Table 1, p. 19]` & Crosscut Measurement Distances `[Table 3, p. 21]`:**
  - **2450 MHz (2.45 GHz — direct BLE audit band):**
    - Coulee Dam (`1.8×2.4` / `1.5×2.1 m`, Tx @ 70 m): **`VVV = 28 dB`** (`3 m` into side), **`HHH = 53 dB`** (`5 m`), **`HHL = 58 dB`** (`5 m`).
    - SRCM (`2.7×1.6–2.0 m`, Tx @ 70 m): **`VVV = 47 dB`** (`10 m` into crosscut), **`HHH = 45 dB`** (`7 m`), **`HHL = 40 dB`** (`7 m`).
    - Western Coal Mine (`5.6–5.9×2.7–3.4` / `5.2–5.3×2.4–2.7 m`, Tx @ 90 m): **`VVV = 27 dB`** (`7 m`), **`HHH = 41 dB`** (`10 m`), **`HHL = 50 dB`** (`14 m`).
  - **Other Bands (`455 / 915 / 5800 MHz`, Far Tx) `[Table 1, p. 19; Table 3, p. 21]`:**
    - `455 MHz`: Coulee Dam `45 / 38 / 38 dB` (`VVV/HHH/HHL` @ `11/11/5 m`); SRCM `10 / 36 / 48 dB` (`6/8/10 m`); Coal Mine `30 / 45 / 53 dB` (`7/10/12 m`).
    - `915 MHz`: Coulee Dam `47 / 43 / 55 dB` (`6/5/9 m`); SRCM `40 / 48 / 55 dB` (`9/8/9 m`); Coal Mine `30 / 35 / 48 dB` (`10/10/13 m`).
    - `5800 MHz`: Coulee Dam `40 / 56 / 75 dB` (`9/6/10 m`); SRCM `33 / 33 / 50 dB` (`10/9/9 m`); Coal Mine `32 / 38 / 52 dB` (`8/7/14 m`).
- **Near-Corner Tx Measurements (10 m / 20 m) `[pp. 4–5; Table 2, p. 20; Table 4, p. 22]`:**
  - **Coulee Dam (Tx @ 10 m, small smooth concrete):** `455 MHz`: `36 / 43 / 39 dB` (`10/10/10 m`); `915 MHz`: `44 / 40 / 50 dB` (`11/11/8 m`); **`2450 MHz`**: **`VVV = 36 dB`** (`10 m`), `HHH = No data`, **`HHL = 53 dB`** (`10 m`); `5800 MHz`: `30 / 39 / 53 dB` (`5/10/12 m`).
  - **SRCM (10 m) & Western Coal Mine (20 m):** **"no apparent around-the-corner signal loss"** — no definitive NLOS break point; near-zone propagation continued smoothly into the crosscut `[pp. 4, 6]`.
- **Diffraction & Propagation Regimes `[pp. 5–6]`:**
  - Three stages: (1) main entry propagation, (2) transitional coupling loss = **modal coupling between main entry & crosscut** (modeled by **Uniform Theory of Diffraction (UTD)**, dominant loss) + smaller **secondary near-zone propagation** in crosscut, (3) far-zone crosscut propagation.
  - Best straight-tunnel polarization (e.g., `HHH` in wider-than-tall coal mines per Emslie et al. 1975 / Zhou et al. 2013) **does not necessarily equate to best around-the-corner performance** (at 2450 MHz in the Western coal mine, `VVV` had `27 dB` corner loss vs `41 dB` `HHH` and `50 dB` `HHL`) `[p. 5, p. 19]`.
  - *Extraction limitation:* Straight-entry `dB/m` path-loss slopes are plotted in Figs. 3, 8, 9, 10, 11 (`pp. 10, 15–18`), which are non-OCR figures in the PDF; no numeric straight `dB/m` slope appears in the extracted text.

---

## 2. 2.4 GHz Realistic Subway Tunnel Measurements (`B4_Tunnel_24GHz_Meas_2012.pdf`)
- **Citation & Scope:** K. Guan, Z. Zhong, J. I. Alonso, and C. Briso-Rodríguez, *Measurement of Distributed Antenna Systems at 2.4 GHz in a Realistic Subway Tunnel Environment*, IEEE Trans. Veh. Technol., 61(2), Feb 2012, pp. 834–837 `[B4_Tunnel_24GHz_Meas_2012.pdf, p. 1]`.
- **Environment & Setup `[pp. 1–2]`:**
  - Madrid Subway Line 10 (`1,863 m` track, Tribunal–Príncipe Pío), arched cross-sections approximated as rectangles: three wide double-track sections (`9.6×6.1 m`, `9.8×6.2 m`, `9.7×6.1 m`) and one narrow single-track section (`4.8×5.3 m`).
  - 4 base Tx at `455, 664, 946, 1228 m` (`4 m` height, `25 cm` from wall), operating at **`2481, 2454, 2427, 2400 MHz`**; TX output **`+20 dBm`** through `3 dB` splitter into two **`8 dBi`** circularly polarized directive antennas (`HyperLink HG2409P`) pointing both directions.
  - Mobile Rx on front and rear cars of **`60-m` 4-car standard train** (`2.2 m` from nearest wall, `4.5 m` above track), vertically polarized `65°` H/V beamwidth antennas + **`30 dB` LNA**; dynamic range **`-80 to -10 dBm`**, noise floor **`-90 dBm`**, CBTC minimum useful signal **`-70 dBm`** (`-80 dBm` link floor); `100 samples/s` (1 sample per `0.44 λ` at `20 km/h`).
- **Measured 2.4 GHz Channel Characteristics `[pp. 2–4]`:**
  - **Path-Loss Equation `[Eq. (1), p. 3]`:** $\text{PL}(d)[\text{dB}] = \text{PL}(d_0) + 10\,n\,\log_{10}(d/d_0) + X_\sigma$, with reference distance **`d0 = 1 m`**.
  - **Attenuation Rates (Far-Zone Slopes) `[p. 4]`:**
    - Wide tunnel (`9.8 × 6.2 m`): **`69.5 dB/km` (`0.0695 dB/m`)**.
    - Narrow tunnel (`4.8 × 5.3 m`): **`85.9 dB/km` (`0.0859 dB/m`)**.
  - **Near-Shadowing Phenomenon (Region I, NSZ) `[pp. 2–4]`:** When the 60-m train passes in front of a wall-mounted Tx, train carriages block LOS in narrow tunnels and create deep multipath fading of up to **`21.4 dB`** in the wide tunnel (`9.8 × 6.2 m`) and **`32.1 dB`** in the narrow tunnel (`4.8 × 5.3 m`) (also quoted as `31.2 dB` in Conclusion `[p. 4]`), lasting `2×` train length or up to several seconds.
  - **Three Statistical Shadow-Fading Regions (`X_σ`, zero-mean Gaussian in dB / lognormal) `[pp. 3–4]`:**
    1. Region I (`NSZ`): blocked LOS by train, largest `σ`.
    2. Region II (`LOS`): clear LOS near Tx, smallest `σ`.
    3. Region III (`FLOS`, Far LOS around smooth tunnel curves): attenuated direct wave, reflected wave dominant, intermediate `σ`.
    - Measured overall shadow-fading standard deviations: **`σ = 2.75 dB`** (wide tunnel) and **`σ = 4.17 dB`** (narrow tunnel) `[p. 4]`.
    - Power-sum envelope across 4 Tx along track: Gaussian with **`σ = 5.8 dB`** `[p. 3]`.
  - **Fast Fading `[p. 3]`:** Fitted using **Nakagami-m** distribution (Lee's Criteria window = **`91` samples** to separate local mean from fast fading; not Ricean K/Rayleigh).
  - *Extraction limitation:* `TABLE I: GLOBAL MEASUREMENT RESULTS` (`p. 3`) was embedded as an image/graphic in the source PDF, so exact numerical cells for `n`, Nakagami-`m`, LCR, and AFD were not extracted in the `.txt` file.

---

## 3. Underground Mine BLE & Mesh Simulation (`B4_Ripple_BLE_Mine_2026.pdf`)
- **Citation & Scope:** V. Manihar et al. (VIT-AP University), *Messaging Without Infrastructure in Underground Mines: A Simulation Study of Bluetooth Low Energy Mesh Messaging*, 2026 (`21 pp.`) `[B4_Ripple_BLE_Mine_2026.pdf, p. 1]`.
- **Source-Verified Ripple Protocol Mechanics (Oct 2026 Android code) `[pp. 4–5, Table 3]`:**
  - **Private Messages (`Ripple-PM`):** Noise XX (`X25519`, `ChaCha20-Poly1305`) E2E encrypted; **no relay custody** (relays never cache encrypted payloads); flooded once with **`TTL = 7`** (max **`8` hops**); delivery ACK updates UI only (no retry); outbox holds `24 h` only if recipient not in peer list.
  - **Public Messages (`Ripple-GS`):** Initial `TTL = 7` flood + **30-s neighbour gossip sync** using 256-byte Golomb-coded-set (GCS) filter (`Nmax = 227` IDs, 1% FPR); missing copies returned with `TTL = 0` (1-hop store-carry-forward); **180-s staleness rule** prunes stored messages if sender's announcement (30 s foreground, 60–300 s background) is older than 180 s; 5-min (`300 s`) duplicate packet-ID cache.
  - **Adaptive Relay Rule:** Always relay if decremented `TTL >= 4` or `<= 10` known peers; otherwise relay with probability **`p(N) ∈ {0.85, 0.70, 0.55, 0.40}`** for up to `30, 50, 100, >100` known peers `[Table 3, p. 5]`.
  - **BLE Link Constraints:** Max **`8` simultaneous BLE GATT connections**; scan duty cycle `8 s on / 2 s off`.
- **Tunnel & Channel Model `[pp. 5–8, Table 4]`:**
  - Mine level: **`2,450 m`** total tunnel (`1,200 m` haulage drive + 5 junctions spaced `200 m` apart, each with `150 m` + `100 m` crosscuts; refuge station at center junction); 20 workers (`0.8–1.4 m/s`).
  - **Link-Margin Model `[Eq. (1)–(2), p. 6]`:**
    $$M_{ij}(t) = 10\,n\,\log_{10}\!\left(\frac{R}{\max(d_{ij}, 1\text{ m})}\right) - L_c\,k_{ij} + X_{ij}(t)$$
    with AR(1) correlated shadowing $X_{ij}(t) = \rho X_{ij}(t-\Delta t) + \sqrt{1-\rho^2}\,\sigma\,\varepsilon$, $\rho = e^{-\Delta t/\tau}$. Link exists iff $M_{ij}(t) \ge 0$, $d_{ij} \le 4R$, **no propagation through rock**.
  - Baseline parameters `[Table 4, p. 8]`: $\Delta t = 2\text{ s}$, nominal LOS range **`R = 50 m`** (varied `30, 100 m`), **`n = 2.0`** (cites Ikeda et al. 2021 `[24]` measurements: **`n ≈ 1.6–1.75`** in mock tunnel and **`2.3–2.9`** in narrow stope `[p. 3]`), corner loss **`L_c = 30 dB`** (varied `20, 45 dB`; cites Jacksha & Zhou `27–58 dB`), junction zone **`w = 5 m`** (varied `2, 15, 30 m`), **`σ = 4 dB`** (varied `8 dB`), **`τ = 10 s`**, 20 seeds per setting (800 runs total).
- **Key Quantitative Results (`E1`–`E5`) `[pp. 9–15, Tables 5–8]`:**
  - **Relay Spacing vs. Connectivity & Delivery (`E1`, Tables 5–6, `R = 50 m`):**
    - `None` (`21` nodes, deg `1.19`): `18.1%` connected, `18.1%` within 8 hops; `DR(60 s) / DR(1800 s)`: PM **`25.8% / 48.7%`**, GS **`28.5% / 94.4%`** (median `212 s`), Direct `27.2% / 87.3%`.
    - `200 m` (`27` nodes, deg `1.29`): `18.7%` connected; PM `27.7% / 44.1%`, GS `30.9% / 96.9%` (median `168 s`).
    - `100 m` (`43` nodes, deg `1.54`): `22.9%` connected; PM `32.6% / 41.9%`, GS `38.0% / 97.8%` (median `121 s`).
    - **`50 m`** (`70` nodes, deg `2.31`): **`45.5%` connected**, `43.7%` within 8 hops; PM `43.7% / 44.3%` (`p=1*`: `53.1% / 55.6%`), GS **`59.4% / 100.0%`** (median `32 s`, `975 Tx/del`).
    - **`25 m`** (`119` nodes, deg `4.18`): **`97.8%` connected**, **`79.1%` within 8 hops**; PM `55.9% / 55.9%` (`p=1*`: **`83.7% / 84.1%`**, median `1 s`), PM+retry* `63.2% / 98.4%` (`965 Tx/del`), GS **`86.2% / 100.0%`** (median `2 s`, `1258 Tx/del`).
  - **TTL & Adaptive Relay Failure (`E2`, p. 12):** At `25 m` spacing, worker reachability within `TTL+1` hops rose from `40.6%` (`TTL=3`) to `79.1%` (`TTL=7`) to `97.8%` (`TTL=15`); `Ripple-PM` rose from `54.3%` (`TTL=7`) to `80.3%` (`TTL=10`) to `97.7%` (`TTL=15`); `Ripple-GS` `DR(60 s)` rose from `64.6%` (`TTL=3`) to **`99.0%` (`TTL=15`)**.
  - **Relay Availability (`E3`, p. 12):** Markov failure (mean down `120 s`): at `50 m` spacing, `Ripple-GS` `DR(60 s)` fell from `59.4%` (`A=1.0`) to `54.2%` (`A=0.9`) and `38.1%` (`A=0.5`); at `25 m` spacing, `DR(60 s)` fell from `86.2%` to **`50.1%`** (`A=0.5`).
  - **Sensitivity (`E5`, Table 8, p. 15, `50 m` relay baseline):**
    - Nominal range `R` dominates: **`R = 30 m`** -> deg `1.16`, PM **`20% / 35%`**, GS **`23% / 95%`**; **`R = 100 m`** (2-hop overlap) -> deg `4.53`, PM **`90% / 90%`**, GS **`100% / 100%`**.
    - Corner loss `L_c = 20 dB` or `45 dB` produced **identical** delivery to `30 dB` baseline (`<0.01%` degree change) because relays are placed at junctions; any corner loss in `20–45 dB` kills direct around-corner links outside junctions.
  - **Regulatory Notes `[pp. 3, 16–17]`:** Non-certified phones/devices violate **IEC 60079-11** intrinsic safety `"i"` in gassy/coal mines and do not meet **MINER Act (2006)** post-accident criteria.

---

## 4. Bluetooth Mesh State-of-the-Art & Group/Linear Chain Limits (`B4_Natgunanathan_2023.pdf`)
- **Citation & Scope:** I. Natgunanathan, N. Fernando, S. W. Loke, and C. Weerasuriya, *Bluetooth Low Energy Mesh: Applications, Considerations and Current State-of-the-Art*, Sensors 2023, 23, 1826 (`25 pp.`) `[B4_Natgunanathan_2023.pdf, p. 1]`.
- **Protocol Constants & Spec Limits `[pp. 3–6, 12–16]`:**
  - Uses BLE **nonconnectable undirected** advertising on channels **37, 38, 39** (`ADV` bearer) + `GATT` bearer (Proxy) `[pp. 3–4]`.
  - Spec bounds: up to **`32,000 nodes`**, **`127` hops max TTL**, **`125 kbps – 2 Mbps`** PHY, **`100 m – 1 km`** theoretical/multi-hop range table `[pp. 12, 14, Table 3 p. 16]`.
  - Responsiveness: IETF RFC 5826 real-time threshold **`< 500 ms`**; typical BT Mesh hop latency **`1–20 ms`** (unless destination is an LPN polling a Friend) `[pp. 12, 14]`.
  - Security: `256-bit` ECC + OOB provisioning, `128-bit AES-CCM`, `NetKey`, `AppKey`, `DevKey`, header obfuscation; vulnerabilities include hardware DPA/fault key extraction, TTL malformation, and Friend DoS/impersonation `[pp. 6, 13]`.
- **Literature Benchmarks Synthesized `[pp. 9–11 Table 2, 17–20]`:**
  - **Smart doorbell `[15]` / LED extension `[21]`:** Low packet loss at `≤ 10 m`, `≤ 20%` loss at `≤ 24 m`; transfer rate drops dramatically after **`24 m`** `[pp. 9, 11]`.
  - **Monitoring `[13, 24, 25, 26]`:** Water-leak sensor limited alerts to max **1 msg / 4 s**; 33-node 500 m² studies conclude BT Mesh suits **low-rate / event-driven** traffic and **not continuous high-rate streaming** `[p. 9]`.
  - **Smart factory `[28]` (nRF52840 + RPi):** 500 msgs: min avg total `6,569 ms`, min avg interval **`13 ms`**, max rate **`76 msg/s`**, min RTT **`109 ms`**, `0` lost `[p. 11]`.
  - **Disaster comms (`Bluemergency` `[27]`, nRF52840 + RPi 3 + Nexus 6P):** Smart home: **`995.53 ms`** response time, **`8.5%`** packet loss; Smart office (Wi-Fi interference): **`1,053.13 ms`** response time, **`38.21%`** packet loss `[pp. 10–11]`.
  - **Rondón et al. `[6]` (simulation, `9 m` range, `39-octet` max PDU, office WLAN interference):** **Shorter `TiPDUs`** yield significantly lower congestion probability across all PERs and lower average/maximum delay `[p. 17]`.
  - **Karlsson `[8]` (experimental traffic framework):** **PDR decreases** with larger message sizes and longer distance; **latency increases linearly with message size**; relaying increases delay variance due to collision probability `[p. 18]`.
  - **Romero `[56]` (33-node indoor office):** ~**`10%` reduction in 1-hop PDR** from Wi-Fi interference; relays have a finite packet processing capacity and become **unreliable when overloaded**, causing large multi-hop PDR variation by node position `[pp. 18–19]`.
  - **Sánchez `[57]` (nRF51):** Non-linear RTT rise with node count; battery life **`< 2 years`** (vs 10-year expectation) and highly sensitive to receive window size `[p. 19]`. (BTLBT Friendship `[55]` improved LPN lifetime by `19.81%` `[p. 13]`.)
  - **Power Constraint `[pp. 13–14]`:** **Relay nodes cannot use LPN mode** and must scan continuously (`100%` RX duty cycle); real firmware/hardware gaps also prevent truly zero-gap continuous scanning, though 3-channel transmission mitigates non-ACK loss `[p. 22]`.
- **Authors' Group Messaging Experiments (`10` nodes + `1` gateway, `TTL = 4`, `10` trials/test) `[pp. 20–21]`:**
  - Topologies: **Test 1** (`1–5 cm` proximity), **Test 2** (`~10 m` star), **Test 3** (`~10 m` **linear arrangement**).
  - **Visual delivery vs. Gateway ACK delivery:** All nodes visually received the command (`LED ON/OFF`), **yet gateway ACK reception fell sharply**:
    - Test 1 (`1–5 cm`): **`91%` ACKs received** (even at `<5 cm`, **`5%–11%`** of ACKs detoured over multi-hop paths).
    - Test 2 (`10 m` star): **`78%` ACKs received**.
    - Test 3 (`10 m` linear): **`63%` ACKs received** (**37% ACK loss**!).
  - **Cause:** Simultaneous BLE advertising collisions when multiple nodes transmit responses within **`0.1–1 s`** `[p. 21]` (citing Ghamari `[59]`); requires randomized response delay jitter (Pierleoni et al. `[38]`, `[p. 12]`).

---

## 5. Underground Mine BLE Systems (`B4_Park_Choi_2021.pdf` & `B4_BLE_Underground_Mine_2022.pdf`)
- **`B4_Park_Choi_2021.pdf` (S. Park and Y. Choi, *Sustainability* 2021, 13, 2281, `14 pp.`):**
  - Field deployment in **Seongshin Minefield** underground limestone mine (Jeongseon, Korea; room-and-pillar, `3,500 t/day`, `1M t/yr`, `25–40 t` dump trucks, high humidity, **groundwater flowing down walls**, heavy blasting/haulage dust) `[p. 2]`.
  - **Hardware & RF Settings `[pp. 6–8, Table 1]`:** `40` fixed/loader **Beacon i3** units (`CC2541 / nRF51822`, BLE 4.0, **IP66**, `-20°C to +70°C`, `2× AA 2500 mAh` > 5 yr, max rated recognition `200 m`) + vehicle **RECO Beacons** (`CR2450`, 24 mo). Tuned to maximum TX power **`+4 dBm`** and **`200 ms` (`5 Hz`)** broadcast period to overcome rough/irregular walls and moving-truck speeds `[pp. 6–8]`.
  - **Environmental Hardening `[p. 7]`:** Rubber-gasket sealing + **plastic bag containing a dehumidifying agent** to prevent corrosion and water damage; adjustable brackets to aim signals away from irregular rock contours `[p. 7]`.
  - **Architecture & Field Outcome `[pp. 8, 11, 13]`:** Point-to-tablet BLE beacons (NOT multi-hop BLE mesh) + Wi-Fi APs at Crushers 2 and electrical office. Reception worked at all `40` sites during 2-day field test; missed beacon logs occurred only when haul routes were **temporarily closed, under maintenance, or flooded by groundwater** `[p. 11]`.
- **`B4_BLE_Underground_Mine_2022.pdf` (S. K. Pattnaik et al., *Sensors* 2022, 22, 3438, `30 pp.`):**
  - General IoT/6G survey (`pp. 1–16`) + conceptual BLE employee-RTLS architecture (`pp. 16–20`): wearable BLE beacons (`60-bit` bundle with `10-bit` major/minor) scanned by fixed **SBC gateways**, forwarded via cellular BS (`BS 0 / BS 1`) to local/cloud server `[pp. 17–19]`.
  - Comparative BLE baseline parameters (`Table 4, p. 11`): range **`50–70 m`**, max data rate **`1 Mbps`**, `2.4 GHz`, current **`< 12.5 mA`**, GFSK/FHSS, AES-128. Lists underground constraints qualitatively (`p. 16`): restricted TX power, high rock-wall attenuation, low EM penetration. Contains no measured underground RF/PDR data (`Fig. 9` shows uncalibrated simulation discovery-time plot).

---

## 6. Bluetooth Mesh Standard Experimental & Analytical Latency (`B4_BLE_Mesh_Eval_2018.pdf`)
- **Citation & Scope:** M. Baert, J. Rossey, A. Shahid, and J. Hoebeke, *The Bluetooth Mesh Standard: An Overview and Experimental Evaluation*, Sensors 2018, 18, 2409 (`24 pp.`) `[B4_BLE_Mesh_Eval_2018.pdf, p. 1]`.
- **Protocol Timing Mechanics `[pp. 4–11]`:**
  - Uses BLE advertising channels **37, 38, 39**; **100% scan duty cycle** (`scan window == scan interval`, switching channel every scan interval) `[p. 4]`.
  - **Managed flooding:** Relay only if not in message cache and **`TTL > 1`** (decrement `TTL` by 1) `[p. 5]`. Random backoff in `[0, t_maximum]` before TX `[p. 7]`.
  - **RTT Formula `[Eqs. (1)–(3), pp. 8–9]`:** $t_{\text{RTT}} = \sum_{i=1}^{n}(t_{\text{Backoff}_i} + t_{\text{TX}_i}) + t_{\text{Processing,total}} + \sum_{i=1}^{m} t_{\text{Retransmit}_i}$ (`n = 2 × hops`).
  - **Multi-Neighbor Earliest Relay Expectation `[Eq. (5), p. 11]`:** With `n` neighbors, channel-switch increment $Q$, and $B = t_{\max}$ ($Q < B/2$),
    $$E[T] = \frac{(-B+Q)\!\left(\frac{B-Q}{Q}\right)^n + Q(3^{-n}+1)\!\left(\frac{Q}{B}\right)^n - \left(\frac{-Q+3B}{B}\right)^n (-Q+3B)3^{-n} + 6B}{2n+2}$$
    (reduces to $B/(n+1)$ when all listen on same channel, Eq. 4).
- **Nordic nRF52832 & 22-Node OfficeLab (`40 m × 25 m`) Parameters & Measurements `[Table 1, pp. 12–20]`:**
  - Config: **`0 dBm`** TX power, **`10 ms`** scan interval (`100%` duty), **`20 ms`** max backoff (`10 ms` mean), **`1 Mbps`** PHY, **`41-byte`** data packet, **`40-byte`** ACK, **`TTL = 4`**, base retransmit **`10 × B_max = 200 ms`**, per-TTL retransmit **`20 ms`** `[Table 1, p. 13]`.
  - **Per-Channel Radio Air Time `[p. 13]`:** `0.490 ms/ch` for 41-B packet, `0.482 ms/ch` for 40-B ACK, plus `0.152 ms` radio startup overhead -> expected total TX across random RX channel = **`1.132 ms`** (data) and **`1.116 ms`** (ACK). Processing = **`1 ms`** for 1 hop + **`0.8 ms`** per extra hop.
  - **Baseline 1-Hop RTT `[p. 13]`:** Measured **`23.653 ms`** vs theoretical `23.248 ms` (⇒ **~11.6–11.8 ms one-way single hop**).
  - **2-Hop with 6 Neighbors `[pp. 13–14]`:** Measured **`35.16158 ms`** (`35.16 ms`) vs theoretical `31.965 ms` (6-neighbor earliest relay $E[T] = 3.32\text{ ms}$).
  - **Multi-Hop Linear Scaling `[p. 15]`:** RTT scales nearly linearly with hop count (e.g., 3-hop RTT ≈ **3×** 1-hop RTT), dominated overwhelmingly by `[0, 20 ms]` random backoff (`Fig. 15`).
  - **Retransmission Schedule (`TTL = 4`, Table 2, p. 16):** Base `200 ms + 4 × 20 ms = 280 ms`, then exponential doubling across **`8` total transmissions** within **`30 s` default timeout**: **`{0, 280, 280, 560, 1120, 2240, 4480, 8690} ms`**.
  - **External BLE Interference `[pp. 16–17]`:** Interfering BLE beacons (all 3 adv channels every `20 ms`): even **`1` beacon** triggers retransmissions; **`9` beacons** push average RTT up to **`~280 ms`**.
  - **PHY Tradeoff (`1 Mbps` vs `2 Mbps` vs Long Range) `[pp. 18–20]`:**
    - `2 Mbps` GFSK uses wider bandwidth inside the `2 MHz` channel -> lower PSD at equal TX power -> lower Rx sensitivity -> **shorter coverage range / sparser graph** (`Fig. 20`).
    - BLE 5 Long Range (`125/500 kbps` Coded PHY) was **not supported** by the Nordic Mesh v1.0 stack (`p. 20`).
  - **Power Conclusion `[p. 23]`:** *"The technology in its current state is not suited to implement a mesh network consisting of solely power limited nodes"* because relay backbone requires 100% RX scanning.

---

## 7. Espressif ESP-BLE-MESH & Wikipedia Bluetooth Mesh Docs (`W6_001`–`W6_003`, `W7`)
- **`W6_001_ESP_IDF_ESP32_C3_ESP_BLE_MESH_Overview.md` (`docs.espressif.com`):**
  - Built on Zephyr Bluetooth Mesh stack, certified to **Mesh Profile v1.0.1**; supports Proxy, Relay, Low Power, Friend, Vendor Client/Server, Sensor Client/Server (`ESP32-C3` examples) `[W6_001 / docs.espressif.com]`.
  - Fast provisioning achieves up to **`100` devices in `60 s`** (and `~50 s` cited in `W6_003` §4.1).
  - Supports **Wi-Fi + ESP-BLE-MESH coexistence** (`wifi_coexist`) and Mesh v1.1 **directed forwarding** & remote provisioning examples (`only nodes along the path forward directed messages`) `[W6_001 / docs.espressif.com]`.
- **`W6_002_ESP_IDF_ESP32_C3_ESP_BLE_MESH_Architecture.md` (`docs.espressif.com`):**
  - Five modules: Mesh Networking (Access, Upper/Lower Transport SAR + AppKey crypto, Network relay + NetKey), Mesh Provisioning (PB-ADV & PB-GATT), Mesh Models (SIG + Vendor), Network Management (Node removal, IV Update/Recovery, Key Refresh, **NVS storage**), Bearers (`ADV` via non-connectable BLE ads; `GATT` via Proxy) `[W6_002 / docs.espressif.com]`.
- **`W6_003_ESP_IDF_ESP32_C3_ESP_BLE_MESH_FAQ.md` (`docs.espressif.com`):**
  - **Exact Unsegmented PDU Size (§2.8):** *"The total payload length (which can be set by users) of unsegmented message is **11 octets**, so if the opcode of the message is 2 octets, then the message can carry 9-octets of valid information. For vendor messages, due to the **3-octets opcode**, the remaining payload length is **8 octets**."* (§1.19 also specifies heartbeat `< 11 bytes` single packet for efficiency.) `[W6_003 / docs.espressif.com]`
  - **Segmented (SAR) Failure Modes (§2.13, §5.1, §5.3, §5.5):**
    - Relays forward **each segment immediately** without waiting for full message assembly (§2.13).
    - Max segment retransmission attempts = **`4`** (`Warning ran out of retransmit attempts`, §5.1).
    - **`10 seconds`** Incomplete Timer expiry if any segment is missed (`Warning Incomplete timer expired`, §5.3).
    - Limited RX segment slots (`Warning No free slots for new incoming segmented messages`, controlled by `CONFIG_BLE_MESH_RX_SEG_MSG_COUNT`, §5.5).
  - **Acknowledged vs. Unacknowledged Sending & Client Blocking (§2.4, §2.5, §5.7):**
    - `esp_ble_mesh_client_model_send_msg()` defaults to **`4 seconds`** response timeout (`msg_timeout = 0`) and **blocks concurrent sends to the same unicast destination** (`Error Busy sending message to DST xxxx`) until ACK/timeout!
    - `esp_ble_mesh_server_model_send_msg()` is **always unacknowledged**; `esp_ble_mesh_model_publish()` uses Model Publication period/count.
  - **Relay Conditions (§2.12):** In network, not addressed to self unicast, and **`TTL > 1`**.
  - **Wi-Fi Coexistence (§3.1–3.2):** Station mode only; lower Wi-Fi throughput unless software coex + dynamic allocation + BLE full scan configured.
  - **NVS Persistence (§1.16, §2.15):** Self-assigned group addresses/AppKeys are **lost on power-off** even with NVS enabled; only Configuration Client-provisioned state persists in NVS.
- **`W7_Bluetooth_mesh_networking.md` (`en.wikipedia.org`):**
  - Adopted **July 13, 2017**; managed flooding (`TTL >= 2` to relay, decremented by 1, message cache + sequence-number replay protection); messages up to **`384 bytes`** via SAR, or **`11 bytes`** unsegmented (`1B` special, `2B` standard, `3B` vendor opcodes); P256 ECDH provisioning + `DevKey`/`NetKey`/`AppKey` (`Configuration Server` & `Health Server` mandatory); open stacks include BlueZ 5.47+ (not Mesh-qualified), **Apache Mynewt NimBLE 1.2.0** (QDID `131934`), **Zephyr OS Mesh 1.14.x** (QDID `139259`) `[W7_Bluetooth_mesh_networking.md / en.wikipedia.org]`.
