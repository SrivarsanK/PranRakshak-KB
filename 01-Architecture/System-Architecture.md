---
type: architecture
project: "PranRakshak"
section: "01-Architecture"
sectionId: "SEC-01"
status: active
updatedAt: "2026-12-08T20:32:00+05:30"
tags:
  - architecture
  - system-design
  - iot
  - mqtt
  - mining-safety
  - project/pranrakshak
  - sec-01
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[01-Architecture/_MOC|← Back to 01 Architecture]] · [[01-Architecture/Hardware-Schematic-RevA|Hardware Schematic →]]

# System Architecture & Target Specifications

## 1. Problem Context & Three Connected Gaps

Underground miners (face miners, drillers, loaders), ventilation officers, surface environmental teams, and mine rescue squads operate in subterranean shafts and galleries with severe GPS/cellular dead zones, limited visibility, and toxic atmospheric hazards.

The Vishwakarma Awards 2026–27 Stage 2 submission (`docs/stage-2-submission-updated.pdf`, pp. 2–5) defines three linked operational failures:

1. **Intermittent Hazard Detection:** Handheld periodic checks miss rapid buildup of methane ($\text{CH}_4$), carbon monoxide ($\text{CO}$), hydrogen sulfide ($\text{H}_2\text{S}$), and respirable coal/mine dust between inspections.
2. **Fragmented Safety & Blind Rescue:** Traditional hard hats lack automated man-down detection or panic triggers, and disconnected wired/radio systems leave rescue squads searching blind galleries when a worker collapses during an RF dropout.
3. **Delayed Environmental Runoff Detection:** Toxic mine drainage can contaminate surrounding waterways for days or weeks before periodic manual grab-sampling returns lab results.

## 2. Proposed Solution & User Flow

PRAN RAKSHAK unifies wearable protection, tunnel infrastructure sensing, and offline surface/underground supervision:

- **Wearable Smart Helmet Nodes:** Personal ESP32-C3 sensor pods monitor gas/motion right in the worker's breathing zone and trigger **immediate on-node alerts** (haptic motor, buzzer, OLED warning) independent of network state.
- **Fixed Monitoring Nodes:** Stationed along mapped tunnel galleries (and planned catchment discharge points) to extend atmospheric, dust, and mine-runoff coverage and serve as proximity anchors for worker localization.
- **Offline Local Gateway:** On-site **Raspberry Pi 4 (4 GB)** running a local **Mosquitto MQTT broker**, rule engine, offline storage (≥7 days on 64 GB microSD), tunnel zone dashboard, OLED status display, and audible siren — zero surface internet required.

### Before vs. Proposed After State

| Dimension | Current Underground Baseline ("Before") | Proposed PRAN RAKSHAK Flow ("After") |
|---|---|---|
| **Gas / Dust Monitoring** | Manual periodic handheld checks; unmonitored pockets | Continuous helmet + fixed-node telemetry; local threshold checks + timestamped gateway logging |
| **Worker Distress** | No automated fall detection; delayed shift-lead discovery | Manual panic button + automatic 30 s inactivity man-down alert broadcast to gateway |
| **Localization** | Blind gallery search with no sub-surface coordinates | Workers mapped to nearest fixed-node zone on tunnel layout with last-seen timestamp retained |
| **Connectivity** | Wired phones / LTE dead zones / radio dropouts | Offline local Wi-Fi + MQTT QoS 1 baseline (with Kinetic Mesh & sub-GHz fallback proposed for future expansion) |
| **Runoff Quality** | Manual grab samples with days/weeks lab delay | Fixed environmental runoff monitoring subsystem *(conceptual — sensors not yet specified)* |

## 3. Data Flow & Communication Architecture

```mermaid
sequenceDiagram
    participant S as Sensors (CH4/CO/H2S/IMU/Panic)
    participant N as ESP32-C3 Helmet Node
    participant A as Local Alert (Haptic/OLED)
    participant B as RPi 4 Mosquitto Broker
    participant E as Gateway Rules & Zone Map

    loop Every 1 s (Target 1 Hz)
        S->>N: Sample gas ADC + IMU motion + Panic state
        N->>N: Attach node_id + capture timestamp
        alt Threshold crossed OR Panic OR Man-down (>30s)
            N->>A: Trigger immediate local alarm (no gateway needed)
        end
        N->>B: Publish MQTT QoS 1: sensors/<node_id>/telemetry
    end

    B->>E: Deliver telemetry + /status heartbeats
    E->>E: Reject packets >10 s stale, flag node lost if silent >30 s
    E->>E: Update worker nearest-node zone & write offline log
    opt Area hazard / cross-node evacuation
        E->>B: Publish gateway/alerts
        B->>N: Push warning to affected helmet nodes
    end
```

### Proposed MQTT Topics (Stage 2 Submission)
- `sensors/<node_id>/telemetry` — Timestamped CH4, CO, H2S, dust, battery, and motion/panic payload (QoS 1).
- `sensors/<node_id>/status` — Periodic node heartbeat, sensor fault flags, battery state, and last-will status.
- `gateway/alerts` — Broadcast warnings pushed from supervisor gateway back to helmet nodes.

> [!warning] Software & Network Status
> No ESP32-C3 firmware or Raspberry Pi 4 gateway code currently exists in the repository (`BLK-09`, `BLK-10`). Advanced Stage 2 proposals — **Kinetic Mesh / BreadCrumb multi-hop routing**, **long-range sub-GHz distress fallback**, and **airflow-aware pre-threshold leak-source estimation** — remain unimplemented architectural concepts requiring ventilation instrumentation and field trials.

## 4. Engineering Targets vs. Current Reality

All targets originate from the project-specific target specification paragraph in `docs/stage-2-submission.pdf` (p. 7) / `stage-2-submission-updated.pdf` (p. 6). Example-slide claims ("Project TerraWeed" rover specs, >16 h runtime, 2.0 m granite drop test) are excluded per [[DECISIONS#ADR-002 · Strict Evidence Honesty & Template-Example Exclusion|ADR-002]].

| Parameter | Stage 2 Target | Current Design Reality (Verified Status) | Gap / Blocker |
|---|---|---|---|
| **Gas Sampling** | 1 Hz for $\text{CH}_4$, $\text{CO}$, $\text{H}_2\text{S}$ | ESP32-C3 ADC1 (schematic) / ADS1115 (PCB) can poll at 1 Hz, **but MQ-7B requires a 150 s thermal cycle** | `BLK-05` — 1 Hz ADC ≠ fresh calibrated CO |
| **End-to-End Alert Latency** | < 10 s (threshold → helmet vibration & OLED) | On-node local check architecture supports <10 s for CH4/H2S/panic; **CO cannot meet <10 s across all MQ-7B phases** | `BLK-05`, `BLK-09` |
| **Battery Endurance** | 8 hours (1 full shift) on 3.7 V, 2500 mAh LiPo | Rev A schematic math estimates **2.4–3.1 hours** at 2.0–2.6 W 5 V load (even at 1 W → ~6.3 h usable) | `BLK-04` |
| **Average Node Power** | ~1 W (duty-cycled heaters proposed) | MQ-4 alone is ~1 W continuous (untested duty cycling invalidates calibration); MQ-7B adds ~0.38 W avg | `BLK-04` |
| **Wearable Pod Envelope** | ~52 × 88 × 28 mm, ~120 g | PCB draft is 52 × 88 mm, **but `VKA2026.step` enclosure measures 100 × 70 × 25 mm (+3 mm lid)** | `BLK-08` |
| **Ingress Protection** | IP67 target | No material selected, no gasket/sealing design, no ingress test; SPS30 fan airflow conflicts with IP67 | `BLK-08`, `BLK-11` |
| **Offline Gateway Logging** | ≥ 7 days local storage on RPi 4 (64 GB microSD) | Specified; software and storage schema not yet implemented | `BLK-10` |
| **Missing-Node Detection** | Flag lost node within 30 s | Specified via MQTT heartbeat timeout; pending firmware & gateway | `BLK-09`, `BLK-10` |
| **Man-Down Detection** | Trigger after 30 s without motion | LIS3DH accelerometer included in schematic; algorithm & false-alarm tuning pending | `BLK-09` |
| **Worker Localization** | Nearest-node zone on mapped tunnel layout | Conceptual proximity-zone mapping; corridor testing scheduled for Dec 2026 | `BLK-10` |
| **Mine-Runoff Monitoring** | Detect toxic water contamination | Out of scope for wearable node; no fixed-node water-quality sensors selected yet | `BLK-11` |

## Cross-Links
- Electrical realization: [[01-Architecture/Hardware-Schematic-RevA]] and [[01-Architecture/PCB-Carrier-Draft]]
- Mechanical housing & structural analysis: [[01-Architecture/Mechanical-CAD-And-FEA]]
- Fail-safes & hazardous-area gaps: [[01-Architecture/Safety-FMEA-And-Reliability]]
- Open blockers to close before Stage 3: [[03-Roadmap/Open-Engineering-Blockers]]
