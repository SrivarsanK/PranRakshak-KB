---
type: roadmap
project: "PranRakshak"
section: "03-Roadmap"
sectionId: "SEC-04"
status: active
date: "2026-12-09"
deadline: "2026-12-20"
updatedAt: "2026-12-09T19:18:00+05:30"
tags:
  - roadmap
  - build-plan
  - stage-3
  - hackathon
  - execution
  - project/pranrakshak
  - sec-04
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[STATE|⚡ State]] · [[03-Roadmap/_MOC|← 03 Roadmap]] · [[DECISIONS#ADR-016|⚖️ ADR-016]] · [[03-Roadmap/Stage-3-PPT-And-Video-Submission-Blueprint|Stage 3 PPT Blueprint]]

# PRAN RAKSHAK — Master Stage 3 Build Plan (`Dec 9 – Dec 20, 2026`)

> [!abstract] Execution Summary (Wall-Mounted Fixed-Node PoC · `1–2` Builders · No 3D Printer · `₹3.6k–₹4.4k` Cash Spend)
> End-to-end engineering execution plan transforming our empirically audited specs (`ADR-011`–`ADR-016`, `57` PDFs + `184` web articles) into a working physical benchtop mine-gas leak pinpointing prototype, offline Digital Clone console, `N ≥ 18` empirical physical test trials, two Stage 3 videos, and clean 12-slide Vishwakarma Stage 3 PPT (`VK26-IITH-SM-0275`) before **Dec 20, 2026**.

---

## 1. Companion Deliverables & Detailed TDD Subsystem Plans

| Document | Purpose | Link |
|---|---|---|
| **Plain-English Hardware Setup Guide (6-Page PDF)** | Visual side-view rig, `110×63 mm` Venturi cutaway, ESP32-C3/WROOM wiring, `12 V` fan/E-Stop schematic, calibration & bench test checklist | `03-Roadmap/PRAN-RAKSHAK-Hardware-Setup-Guide.pdf` |
| **Cost-Cut PoC Budget & Post-Funding Upgrade (3-Page PDF)** | `₹3,575–₹4,445` itemized PoC shopping list, 6 surgical cost cuts (`~₹10.5k` saved), `₹25.5k–₹33.6k` post-qualification grant roadmap, 100-unit scale BOM | `03-Roadmap/PRAN-RAKSHAK-Budget-And-Cost-Cut-Plan.pdf` |
| **TDD Implementation Plan 1 — Gateway Core & Digital Clone** | Bite-sized pytest-first tasks for `gateway/` (`protocol.py`, `topology.py`, `blackbox_store.py`, `twin_physics_sim.py`, `pinpoint_solver.py`, `ble_mesh_adapter.py`, `server.py`) | [[03-Roadmap/plans/2026-12-09-gateway-core-and-digital-clone]] |
| **TDD Implementation Plan 2 — Offline Specialist UI (`<150 KB`)** | Bite-sized tasks for `web/` (`index.html`, `styles.css`, `map_canvas.js` `2D↔2.5D`, `strip_chart.js`, `app.js`, `LIVE HARDWARE LOCK` + CSV trial logger) | [[03-Roadmap/plans/2026-12-09-offline-specialist-ui]] |
| **TDD Implementation Plan 3 — ESP32-C3 BLE Mesh Firmware** | Bite-sized host-tested C/PlatformIO tasks for `firmware/` (`edge_dsp`, `protocol_wire`, multi-sensor HAL, `sensor_node` ×3, `portal_bridge` + PWM fan controller) | [[03-Roadmap/plans/2026-12-09-esp32-ble-mesh-firmware]] |
| **Stage 3 PPT & Video Submission Blueprint** | Exact 12-slide rules, `(no simulations!)` mandate, template bug fixes, 3-min + 30–60 s video scripts, mandatory Team Lab ID/Date Card photo | [[03-Roadmap/Stage-3-PPT-And-Video-Submission-Blueprint]] |

---

## 2. Locked System Architecture & Clean Code Repository Map

All code lives inside `c:\Users\Srivarsan\Desktop\PranRakshak` (keeping research/planning docs exclusively in Obsidian Vault). Every subsystem communicates strictly across the **`11-byte` unsegmented BLE Mesh PDU boundary** (`3B` Vendor Opcode `0xC1`–`0xC4` + `8B` little-endian parameters):

```text
PranRakshak/
├── pyproject.toml                       # Python 3.12 deps: fastapi, uvicorn, numpy, pyserial, pytest, httpx
├── topologies/
│   ├── bench_pvc_110mm.json             # Live Stage 3 rig: 3.0 m Ø110 mm PVC, L1=1.8 m, L2=0.9 m, f_D=0.028, κ_D=1.0
│   └── sccl_adriyala_drift.json         # Full-scale mine profile: 5.2×3.3 m, L=25 m, f_D=0.065, κ_D=2.4, 90° corner
├── gateway/                             # Runs identically on Offline Laptop (PoC) or Raspberry Pi 4 (Funded)
│   ├── __init__.py
│   ├── topology.py                      # JSON graph loader, psychrometric ρ(T,P,RH), Re & L_mix helpers
│   ├── protocol.py                      # Exact 8B struct codecs (0xC1–0xC4) + CRC-16 USB bridge framing
│   ├── blackbox_store.py                # Offline SQLite WAL (30-day prune) + SHA-256 tamper-evident chain + CSV export
│   ├── twin_physics_sim.py              # 1D-FVM Taylor-ADE + fan inertia + virtual 10 Hz ESP32 DSP + 2.4 GHz tunnel RF
│   ├── pinpoint_solver.py               # Stage A graph bracket + VoD safety interlocks + 5 Stage B gates + 1D-FVM MAP
│   ├── ble_mesh_adapter.py              # USB-Serial reader for ESP32 #4 Bridge + VoD PWM command dispatch (no-reverse lock)
│   └── server.py                        # Offline FastAPI + WebSocket diff stream (LIVE / SANDBOX / HYBRID modes)
├── web/                                 # Zero-build <150 KB offline console served directly by gateway/server.py
│   ├── index.html                       # 4-panel layout, LIVE HARDWARE LOCK badge, 5-Gate LEDs, Trial CSV Logger
│   ├── styles.css                       # High-contrast dark slate industrial control room theme
│   ├── map_canvas.js                    # Unified 2D Schematic ↔ 2.5D Axonometric Canvas renderer (λ ∈ [0,1])
│   ├── strip_chart.js                   # Explainable Physics dual-axis u_B(t) integral vs deconvolved C_hat_B(t) plot
│   └── app.js                           # Event-driven WebSocket client, alert dispatch banner, collapsible sandbox drawer
├── firmware/                            # PlatformIO / ESP-IDF for 4× ESP32-C3 SuperMini (or ESP32 DevKit)
│   ├── common/
│   │   ├── protocol_wire.h              # Byte-identical C structs matching gateway/protocol.py (compile-time sizeof=8)
│   │   ├── edge_dsp.h                   # Portable 10 Hz DSP API (host-testable on PC with gcc!)
│   │   └── edge_dsp.c                   # MOX Rs→ppm, 9-pt causal Savitzky-Golay, τ_s=T90/2.3026, I_50, S_50, flatline fault
│   ├── sensor_node/                     # Flashed to N1 (0.0 m), N2 (1.8 m, Venturi), N3 (2.7 m, multi-hop relay)
│   │   ├── platformio.ini               # Compile flags: NODE_ID, DP_SENSOR_TYPE, GAS_SENSOR_TYPE, TAU_S_SEC
│   │   └── src/
│   │       ├── sensors.h / sensors.c    # HAL for MQ-2/MQ-4/ZE07-CO + XGZP6897D/MPXV7002DP/SDP810 + 0.4× ADC1 eFuse
│   │       └── main.c                   # FreeRTOS 10 Hz loop, TWDT, autonomous <5 s 85 dB buzzer/LED, ESP-BLE-MESH server
│   └── portal_bridge/                   # Flashed to N0 (4th ESP32-C3 plugged into Laptop/RPi USB)
│       ├── platformio.ini
│       └── src/main.c                   # ESP-BLE-MESH Provisioner/Client ↔ CRC-16 USB-UART + 25 kHz LEDC Fan PWM driver
└── tests/                               # Full automated verification suite (run via pytest)
    ├── test_topology.py
    ├── test_protocol.py
    ├── test_blackbox_store.py
    ├── test_twin_and_solver.py          # Includes 100-Leak Monte Carlo Acceptance Gate!
    ├── test_server_ws.py
    └── test_edge_dsp_native.py          # Compiles firmware/common/edge_dsp.c natively & verifies bit-parity w/ Python!
```

---

## 3. Master Day-by-Day Critical Path (`Dec 9 – Dec 20, 2026`)

Designed specifically for **1–2 builders** so **software is 100% built & verified before hardware even arrives**, eliminating last-minute integration panic:

| Day | Date | Builder 1 (Software & Firmware Track) | Builder 2 / Parallel (Procurement & Physical Rig Track) | Mandatory Exit Gate / Artifact |
|---|---|---|---|---|
| **Day 0** | **Dec 9 (Tonight)** | Execute Plan 1 Tasks 1–3 (`topology.py`, `protocol.py`, `blackbox_store.py`) with full `pytest` green | Finalize shopping list from `PRAN-RAKSHAK-Budget-And-Cost-Cut-Plan.pdf`; order/reserve `4× ESP32-C3`, `3× MQ-2`, `1× XGZP6897D`/`MPXV7002DP`, `12 V` fan, `IRLZ44N`, `SS14` | `pytest tests/test_topology.py tests/test_protocol.py tests/test_blackbox_store.py` **PASS** |
| **Day 1** | **Dec 10** | Execute Plan 1 Tasks 4–6 (`twin_physics_sim.py`, `pinpoint_solver.py`, `ble_mesh_adapter.py`, `server.py`) | Buy local plumbing & hardware store parts (`3 m Ø110 mm` agri PVC, `2× 110×63 mm` reducers, `Ø63 mm` scrap, straws, OHP sheet, IPA bubbler kit) | **GATE 1:** 100-Leak Monte Carlo test passes (`100%` Stage A, median Stage B error `≤ 0.12 L`, `100%` puff & fault catch) |
| **Day 2** | **Dec 11** | Execute Plan 2 Tasks 1–3 (`web/` offline `2D↔2.5D` Canvas UI, Physics Strip-Chart, `LIVE HARDWARE LOCK`, Trial CSV Logger) | Cut & mark `3.0 m` PVC pipe (`N1=0.0, P1=0.35, P2=0.90, P3=1.45, N2=1.80, P4=2.25, N3=2.70 m`), assemble `110×63 mm` Venturi + throat Pitot tubes (`<15 cm` hoses), glue straw straightener + `2 cm` baffle ring, build IPA steady bubbler | **Capture Slide 8 workshop fabrication photos!** Offline UI verified end-to-end in Sandbox mode |
| **Day 3** | **Dec 12** | Execute Plan 3 Task 1 (`firmware/common/edge_dsp.c` + `protocol_wire.h`) + native PC C-vs-Python parity test (`test_edge_dsp_native.py`) | Assemble `12 V` fan + red E-Stop + `IRLZ44N` MOSFET + `SS14` diode; mount viewing windows; pre-power multimeter beep-check all boards & `150k/100k` dividers | Native C DSP test passes (`0` drift vs Python); E-Stop cuts fan instantaneously |
| **Day 4** | **Dec 13** | Execute Plan 3 Tasks 2–4 (flash `portal_bridge` on `N0` + `sensor_node` on `N1, N2, N3` with vertical `VVV` antenna mount) | Wire `3` wall nodes (`MQ-2` + dividers + `85 dB` buzzers/LEDs + `XGZP6897D`/`MPXV7002DP` on `N2`) onto outside of PVC pipe; verify `5 V 2 A` charger rail (`~0.75 A`) | **GATE 2:** All `3` ESP32 wall nodes streaming live `11B` BLE Mesh `OP_HEARTBEAT` into Laptop/RPi `LIVE HARDWARE LOCK` console! |
| **Day 5** | **Dec 14** | Tune `ble_mesh_adapter.py` + `N0` PWM duty cycle for `u1 ≥ 0.70 m/s` (`Re > 4,500`) & `u2 = 2.2–2.5 m/s` | **Empirical Calibration Day:** (1) Measure real `T90` of `MQ-2` *with dust mesh installed* → flash exact `τ_s = T90 / 2.3026`; (2) Calibrate `N2` Venturi `C_d` against lab anemometer (or timed smoke/IPA front transit) | **GATE 3:** `u1 ≈ 0.70–0.80 m/s`, `u2 ≈ 2.2–2.5 m/s`, `C_hat` step response shows `<10%` overshoot |
| **Day 6** | **Dec 15** | Dry-run full Stage A → VoD Boost → Stage B pipeline across `P1, P2, P3`; tune `α_v` and `Θ_abs / Θ_slope` if needed | Measure actual node active/idle Voltage × Current with multimeter for Slide 4; check zero air leaks at unused ports | First 3 full physical trials pass Stage B within `±25 cm` |
| **Day 7** | **Dec 16** | Run **Official Empirical Trial Campaign (`N ≥ 18` trials):** `6×` at `P1 (0.35 m)`, `6×` at `P2 (0.90 m)`, `6×` at `P3 (1.45 m)` using steady IPA bubbler + CSV export | Run **Mandatory Fail-Safe Proofs:** (1) `3×` syringe transient-puff rejections (`Gate G2`); (2) unplug `N2` gas wire → `SENSOR FAULT` + `[N1↔N3]` widen; (3) unplug Laptop/Portal → autonomous `N2` `85 dB` buzzer `<5 s`! | **GATE 4:** Frozen verified `trials_slide4.csv` + multimeter power log + zero fabricated numbers (`ADR-002`) |
| **Day 8** | **Dec 17** | Reserve buffer day for re-testing any outlier port & verifying `3×` consecutive flawless end-to-end demo takes | Print bold **Team ID Card (`VK26-IITH-SM-0275 · 17 Dec 2026`)** + paper rig labels (`Fan`, `N1`, `P1–P3`, `Venturi+N2`, `N3`, `Portal`) | **Shoot Slide 3 labelled rig photo + Slide 8 Team Lab ID/Date Card photo!** |
| **Day 9** | **Dec 18** | Record **Video 2 (Slide 8):** `30–60 s` single-take UNEDITED raw phone bench video + **Video 1 (Slide 5):** polished `3-min` demo video (`0:00–0:45` startup, `0:45–2:00` P1 & P3 live pinpoint, `2:00–3:00` fail-safes) | Upload both videos to Google Drive / YouTube (`Anyone with link`), test playback in **Incognito browser** | Both Stage 3 video links verified working in Incognito |
| **Day 10** | **Dec 19 (24h Buffer)** | Build clean **12-slide Stage 3 PPT** from official template (populate real Slide 4 table, fix all 5 template glitches, delete ALL yellow instruction bars, replace stock images, update Slide 12 attributions) | Peer review every slide against [[03-Roadmap/Stage-3-PPT-And-Video-Submission-Blueprint]]; commit final code + trial CSV + push Obsidian KB | **GATE 5:** Final PDF/PPTX submitted before **Dec 20, 2026** deadline! |

---

## 4. Stage 2 → Stage 3 Pivot Narrative (How to Present Wall-Node Upgrade on Slides 1, 2 & 7)

Instead of treating the removal of the wearable helmet pod as a scope cut, present it transparently as a **research-driven engineering breakthrough** backed by `57` peer-reviewed papers and Indian mine disaster forensics (`ADR-013`, `ADR-015`, `ADR-016`):
1. **Why we evolved from wearable helmet pods (Stage 2) to fixed wall-mounted tunnel nodes (Stage 3):**
   - Stage 2 Rev A analysis honestly exposed two physical limits: `2.4–3.1 h` helmet battery life vs `8 h` shift (`BLK-04`) and `MQ-7B` `150 s` heater-cycle blindness (`BLK-05`).
   - Forensic audits of Indian & global disasters (`Tiruvallur 18`, `Hosur 3`, `Karadon 30`, `Pike River 29`) proved wearable-only alarms leave visiting/contract personnel unprotected.
   - Moving sensing to **fixed rib/wall nodes** powered by feeder/LiFePO4 protects **100% of workers**, unlocks **active-airflow sub-segment pinpointing (`u1 → u2` flush integral)**, and slashes commercial node cost to `~₹1,430–₹1,980` at 100-unit scale!
2. **Evidence Honesty Disclosure (`ADR-002`):**
   - Bench PoC (`₹3.6k–₹4.4k`) validates 100% of the physics, BLE Mesh protocol, and fail-safes using safe IPA vapor + `MQ-2` + `110×63 mm` plumbing Venturi + offline laptop portal.
   - Slide 8 (Grand Finale Roadmap, Weeks 1–6 post-funding) explicitly budgets the `₹25.5k–₹33.6k` upgrade to `Raspberry Pi 4`, `3× SDP810-125Pa`, continuous electrochemical `CO/H2S/NH3` + `INIR2-ME5` NDIR, `0`-error Rev B 2-layer SMD PCBs, `3.2 V LiFePO4`, and IP66 housings — with CSIR-CIMFR `Ex ia` + DGMS Form K required prior to gassy coal faces (`Horizon 3`).

---

## 5. Pre-Submission Zero-Failure Risk Mitigations

| Risk | Likelihood | Pre-Built Mitigation |
|---|---|---|
| `XGZP6897D` vs `MPXV7002DP` vs `SDP810` stockout | Medium | `firmware/sensor_node/src/sensors.c` ships compile-time drivers for **all three** (`#define DP_SENSOR_TYPE`); swap in 1 line! |
| `ESP-BLE-MESH` provisioning snag on Day 4 | Medium | `firmware/portal_bridge` uses deterministic static auto-provisioning (hardcoded NetKey/AppKey for bench `0x0001..0x0004`) — zero manual phone-app pairing needed! |
| `MQ-2` nonlinear resistance distorts `S_50` / `t_50` | High (if raw ADC used!) | `edge_dsp.c` converts raw `V_adc` → `R_s / R_0` → power-law linearized `ppm` **before** Savitzky–Golay smoothing & `τ_s` deconvolution (`D5` rule). |
| No handheld anemometer available on calibration day | Low | Built-in **Two-Port Transit Calibration Mode**: inject sharp IPA puff at `P1 (0.35 m)` and measure arrival time `Δt` at `N2 (1.80 m)` → `u_true = 1.45 / Δt` directly calibrates Venturi `C_d` with `₹0` extra tools! |
| Judge asks if Digital Clone is a "simulation" | High | UI locks into **`LIVE HARDWARE LOCK`** mode (green badge + sandbox drawer hidden + live raw `11B` hex packet counter ticking from real ESP32 USB bridge!). |
