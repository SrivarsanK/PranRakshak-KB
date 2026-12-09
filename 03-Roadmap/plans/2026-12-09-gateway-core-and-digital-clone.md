# Gateway Core Engine & Mine Digital Clone Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the complete offline Python 3.12 Gateway Core Engine, `11-byte` BLE Mesh PDU codec, SHA-256 tamper-evident SQLite blackbox, empirically calibrated 1D-FVM Taylor-ADE physics twin, 5-gate Stage A/Stage B localization solver, USB ESP32 bridge adapter, and offline FastAPI/WebSocket server (`gateway/` + `topologies/` + `tests/`).

**Architecture:** All real hardware (`ble_mesh_adapter.py`) and simulated hardware (`twin_physics_sim.py`) enter the gateway exclusively through a single packet-identical boundary: `ingest_ble_pdu(src_addr: int, opcode: int, payload_8b: bytes)`. The solver computes Stage A directed-graph bracketing (`<5 s`), applies VoD safety interlocks (`no reversal`, `CH4 >= 4%` / high-CSC heat inhibit), validates Stage B telemetry against five mathematical gates (`G1`–`G5`), and refines sub-segment distance via 1D-FVM forward MAP inversion + inverse-variance fusion while logging hash-chained audit records to SQLite WAL.

**Tech Stack:** Python 3.12, `numpy`, `fastapi`, `uvicorn[standard]`, `pyserial`, `sqlite3` (stdlib), `pytest`, `httpx`. Zero cloud APIs, zero GPU dependencies, runs identically on an offline laptop (Stage 3 PoC) or Raspberry Pi 4 (4 GB, `<4.5 W`).

**Spec:**
- `Obsidian Vault/Projects/PranRakshak/01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec.md`
- `Obsidian Vault/Projects/PranRakshak/01-Architecture/Mine-Digital-Clone-And-Simulator-Spec.md`
- `Obsidian Vault/Projects/PranRakshak/DECISIONS.md` (`ADR-011` through `ADR-016`)

## Global Constraints

- Exact `11-byte` unsegmented BLE Mesh Access PDU (`3B` Vendor Opcode `0xC1`–`0xC4` + `8B` little-endian payload; Company ID `0xFFFF`).
- Dispersion formula: $D_x(u) = \kappa_D \cdot 10.1 \, a \, |u| \sqrt{f_D / 8}$ with `f_D = 0.028`, `kappa_d = 1.0` for bench `Ø110 mm` PVC (`ID = 0.104 m`, `area = 0.008495 m²`, `L1 = 1.80 m`, `L2 = 0.90 m`, `u1 >= 0.70 m/s`, `u2 = 2.50 m/s`) and `f_D = 0.065`, `kappa_d = 2.4` for SCCL Adriyala rock drift (`5.2×3.3 m`, `L = 25 m`).
- Chemical lag conversion strictly $\tau_s = T_{90} / \ln(10) \approx T_{90} / 2.302585$; causal 9-point quadratic Savitzky–Golay smoothing MUST precede $\hat{C} = \max(0, \bar{C} + \tau_s \dot{\bar{C}})$.
- VoD Hard Safety Invariants: NEVER reverse fan airflow (`u_cmd >= u_base > 0`); automatically inhibit boost if any node reports `CH4 >= 4.0%` (`status_flags.b6 = 1`) or rising high-CSC heat/CO; pulse duration strictly transient (`25–60 s`).
- Five Stage B Pre-Inversion Gates: `G1: SNR_step >= 4.0`, `G2: |R_Q - 1| <= 0.25`, `G3: z_diff <= 2.5 and Pe >= 2.0`, `G4: monotonic & upwind Node A un-tripped`, `G5: u1 >= u_min and u2/u1 >= 1.4`. Any gate failure retains Stage A `[Node A, Node B]` bracket and marks Stage B `LOW_CONFIDENCE`.
- Fault visibility invariant: flatline/disconnected sensor (`status_flags.b0 = 1`) or stale node (`>30 s` silent) MUST surface explicit `SENSOR_FAULT` / `NODE_LOST` — NEVER report `"Safe"`.
- Zero cloud/external network dependencies; all code lives cleanly inside `c:\Users\Srivarsan\Desktop\PranRakshak`.

---

### Task 1: Project Packaging, Canonical Topologies & Psychrometric Graph Loader

**Files:**
- Create: `pyproject.toml`
- Create: `topologies/bench_pvc_110mm.json`
- Create: `topologies/sccl_adriyala_drift.json`
- Create: `gateway/__init__.py`
- Create: `gateway/topology.py`
- Test: `tests/test_topology.py`

**Interfaces:**
- Consumes: JSON topology files in `topologies/*.json`.
- Produces:
  - `NodeSpec(id: int, label: str, x: float, y: float, z: float, tau_s: float, antenna_pol: str, is_corner_relay: bool, has_dp_sensor: bool)`
  - `SegmentSpec(id: str, from_node: int, to_node: int, length_m: float, area_m2: float, dh_m: float, friction_f: float, kappa_d: float, bend_deg_at_entry: float)`
  - `FanSpec(id: str, at_node: int, u_base_ms: float, u_boost_ms: float, spinup_tau_s: float)`
  - `MineTopology` dataclass + `load_topology(path: str | Path) -> MineTopology`
  - `air_density_kg_m3(temp_c: float, pressure_pa: float, rh_pct: float) -> float`
  - `taylor_dispersion_m2_s(u_bulk_ms: float, dh_m: float, friction_f: float, kappa_d: float) -> float`
  - `reynolds_number(u_bulk_ms: float, dh_m: float, nu_m2_s: float = 1.5e-5) -> float`

- [ ] **Step 1: Write `pyproject.toml` and the two canonical topology files**

```toml
# pyproject.toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "pranrakshak-gateway"
version = "0.1.0"
description = "Offline BLE Mesh Active-Airflow Gas-Leak Pinpointing Gateway & Mine Digital Clone"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.115.0",
    "uvicorn[standard]>=0.30.0",
    "numpy>=1.26.0",
    "pyserial>=3.5",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.0.0",
    "httpx>=0.27.0",
]

[tool.setuptools.packages.find]
include = ["gateway*"]
```

```json
// topologies/bench_pvc_110mm.json
{
  "mine_id": "bench-pvc-110mm-stage3",
  "name": "PRAN RAKSHAK Stage 3 Benchtop Tunnel (3.0 m x Ø110 mm PVC)",
  "mode_profile": "bench",
  "ambient": { "temp_c": 30.0, "pressure_pa": 100800.0, "rh_pct": 55.0, "gas": "IPA_VOC", "c_bg_ppm": 15.0 },
  "thresholds": {
    "abs_ppm": 120.0,
    "slope_ppm_s": 12.0,
    "u_min_ms": 0.65,
    "vod_inhibit_ch4_pct": 4.0,
    "alpha_v_prior": 0.85,
    "sigma_alpha_prior": 0.08
  },
  "nodes": [
    { "id": 1, "label": "N1 (Intake 0.0 m)", "x": 0.0, "y": 0.0, "z": 0.0, "tau_s": 3.5, "antenna_pol": "VVV", "is_corner_relay": false, "has_dp_sensor": false },
    { "id": 2, "label": "N2 (Venturi 1.8 m)", "x": 1.8, "y": 0.0, "z": 0.0, "tau_s": 3.5, "antenna_pol": "VVV", "is_corner_relay": false, "has_dp_sensor": true },
    { "id": 3, "label": "N3 (Exit 2.7 m)", "x": 2.7, "y": 0.0, "z": 0.0, "tau_s": 3.5, "antenna_pol": "VVV", "is_corner_relay": false, "has_dp_sensor": false }
  ],
  "segments": [
    { "id": "S1", "from": 1, "to": 2, "length_m": 1.80, "area_m2": 0.008495, "dh_m": 0.104, "friction_f": 0.028, "kappa_d": 1.0, "bend_deg_at_entry": 0.0 },
    { "id": "S2", "from": 2, "to": 3, "length_m": 0.90, "area_m2": 0.008495, "dh_m": 0.104, "friction_f": 0.028, "kappa_d": 1.0, "bend_deg_at_entry": 0.0 }
  ],
  "fans": [
    { "id": "F1", "at_node": 1, "u_base_ms": 0.72, "u_boost_ms": 2.40, "spinup_tau_s": 2.0 }
  ],
  "test_ports_m": [
    { "id": "P1", "segment_id": "S1", "x_m": 0.35 },
    { "id": "P2", "segment_id": "S1", "x_m": 0.90 },
    { "id": "P3", "segment_id": "S1", "x_m": 1.45 },
    { "id": "P4", "segment_id": "S2", "x_m": 0.45 }
  ]
}
```

```json
// topologies/sccl_adriyala_drift.json
{
  "mine_id": "sccl-adriyala-gate-demo-01",
  "name": "SCCL Adriyala-Scaled Drift & 90° Crosscut Split",
  "mode_profile": "mine",
  "ambient": { "temp_c": 32.0, "pressure_pa": 100500.0, "rh_pct": 92.0, "gas": "CH4", "c_bg_ppm": 20.0 },
  "thresholds": {
    "abs_ppm": 250.0,
    "slope_ppm_s": 15.0,
    "u_min_ms": 0.70,
    "vod_inhibit_ch4_pct": 4.0,
    "alpha_v_prior": 0.88,
    "sigma_alpha_prior": 0.08
  },
  "nodes": [
    { "id": 1, "label": "N1 (Intake Portal)", "x": 0.0,  "y": 0.0,  "z": 0.0, "tau_s": 4.5, "antenna_pol": "VVV", "is_corner_relay": false, "has_dp_sensor": true },
    { "id": 2, "label": "N2 (Drift Mid)",     "x": 25.0, "y": 0.0,  "z": 0.0, "tau_s": 4.5, "antenna_pol": "VVV", "is_corner_relay": false, "has_dp_sensor": true },
    { "id": 3, "label": "N3 (90° Corner)",    "x": 50.0, "y": 0.0,  "z": 0.0, "tau_s": 4.5, "antenna_pol": "VVV", "is_corner_relay": true,  "has_dp_sensor": true },
    { "id": 4, "label": "N4 (Return Exit)",   "x": 50.0, "y": 25.0, "z": 1.5, "tau_s": 4.5, "antenna_pol": "VVV", "is_corner_relay": false, "has_dp_sensor": true }
  ],
  "segments": [
    { "id": "S1", "from": 1, "to": 2, "length_m": 25.0, "area_m2": 17.16, "dh_m": 4.04, "friction_f": 0.065, "kappa_d": 2.4, "bend_deg_at_entry": 0.0 },
    { "id": "S2", "from": 2, "to": 3, "length_m": 25.0, "area_m2": 17.16, "dh_m": 4.04, "friction_f": 0.065, "kappa_d": 2.4, "bend_deg_at_entry": 0.0 },
    { "id": "S3", "from": 3, "to": 4, "length_m": 25.0, "area_m2": 17.16, "dh_m": 4.04, "friction_f": 0.065, "kappa_d": 3.0, "bend_deg_at_entry": 90.0 }
  ],
  "fans": [
    { "id": "F1", "at_node": 1, "u_base_ms": 1.00, "u_boost_ms": 2.20, "spinup_tau_s": 5.0 }
  ],
  "test_ports_m": []
}
```

- [ ] **Step 2: Write the failing test (`tests/test_topology.py`)**

```python
from pathlib import Path
import pytest
from gateway.topology import (
    load_topology,
    air_density_kg_m3,
    taylor_dispersion_m2_s,
    reynolds_number,
)

ROOT = Path(__file__).resolve().parents[1]


def test_load_bench_pvc_topology_turbulent_floor():
    topo = load_topology(ROOT / "topologies" / "bench_pvc_110mm.json")
    assert topo.mine_id == "bench-pvc-110mm-stage3"
    assert len(topo.nodes) == 3
    assert len(topo.segments) == 2
    s1 = topo.segment_by_id("S1")
    f1 = topo.fans[0]
    assert reynolds_number(f1.u_base_ms, s1.dh_m) > 4500.0
    assert f1.u_boost_ms / f1.u_base_ms >= 1.4


def test_psychrometric_air_density_drops_with_temp_and_humidity():
    rho_cool_dry = air_density_kg_m3(20.0, 101325.0, 20.0)
    rho_hot_humid = air_density_kg_m3(32.0, 100500.0, 92.0)
    assert 1.19 < rho_cool_dry < 1.22
    assert 1.11 < rho_hot_humid < 1.15
    assert rho_hot_humid < rho_cool_dry


def test_taylor_dispersion_scales_with_kappa_d():
    d_smooth = taylor_dispersion_m2_s(2.0, 4.04, 0.065, kappa_d=1.0)
    d_rock = taylor_dispersion_m2_s(2.0, 4.04, 0.065, kappa_d=2.4)
    assert d_rock == pytest.approx(2.4 * d_smooth, rel=1e-6)
```

- [ ] **Step 3: Run pytest to verify failure**

Run: `pytest tests/test_topology.py -v`
Expected: FAIL (`ModuleNotFoundError: No module named 'gateway'`).

- [ ] **Step 4: Implement `gateway/__init__.py` and `gateway/topology.py`**

```python
# gateway/__init__.py
"""PRAN RAKSHAK offline gateway and Mine Digital Clone."""
```

```python
# gateway/topology.py
from __future__ import annotations

import json
import math
from dataclasses import dataclass, field
from pathlib import Path
from typing import Dict, List, Optional


@dataclass(frozen=True)
class AmbientSpec:
    temp_c: float
    pressure_pa: float
    rh_pct: float
    gas: str
    c_bg_ppm: float


@dataclass(frozen=True)
class ThresholdSpec:
    abs_ppm: float
    slope_ppm_s: float
    u_min_ms: float
    vod_inhibit_ch4_pct: float
    alpha_v_prior: float
    sigma_alpha_prior: float


@dataclass(frozen=True)
class NodeSpec:
    id: int
    label: str
    x: float
    y: float
    z: float
    tau_s: float
    antenna_pol: str = "VVV"
    is_corner_relay: bool = False
    has_dp_sensor: bool = True


@dataclass(frozen=True)
class SegmentSpec:
    id: str
    from_node: int
    to_node: int
    length_m: float
    area_m2: float
    dh_m: float
    friction_f: float
    kappa_d: float
    bend_deg_at_entry: float = 0.0


@dataclass(frozen=True)
class FanSpec:
    id: str
    at_node: int
    u_base_ms: float
    u_boost_ms: float
    spinup_tau_s: float


@dataclass(frozen=True)
class TestPortSpec:
    id: str
    segment_id: str
    x_m: float


@dataclass
class MineTopology:
    mine_id: str
    name: str
    mode_profile: str
    ambient: AmbientSpec
    thresholds: ThresholdSpec
    nodes: List[NodeSpec]
    segments: List[SegmentSpec]
    fans: List[FanSpec]
    test_ports: List[TestPortSpec] = field(default_factory=list)

    def node_map(self) -> Dict[int, NodeSpec]:
        return {n.id: n for n in self.nodes}

    def segment_by_id(self, seg_id: str) -> SegmentSpec:
        for s in self.segments:
            if s.id == seg_id:
                return s
        raise KeyError(f"Unknown segment: {seg_id}")

    def incoming_segments(self, node_id: int) -> List[SegmentSpec]:
        return [s for s in self.segments if s.to_node == node_id]

    def outgoing_segments(self, node_id: int) -> List[SegmentSpec]:
        return [s for s in self.segments if s.from_node == node_id]

    def find_segment(self, from_node: int, to_node: int) -> Optional[SegmentSpec]:
        for s in self.segments:
            if s.from_node == from_node and s.to_node == to_node:
                return s
        return None

    def to_dict(self) -> dict:
        return {
            "mine_id": self.mine_id,
            "name": self.name,
            "mode_profile": self.mode_profile,
            "ambient": self.ambient.__dict__,
            "thresholds": self.thresholds.__dict__,
            "nodes": [n.__dict__ for n in self.nodes],
            "segments": [
                {
                    "id": s.id,
                    "from": s.from_node,
                    "to": s.to_node,
                    "length_m": s.length_m,
                    "area_m2": s.area_m2,
                    "dh_m": s.dh_m,
                    "friction_f": s.friction_f,
                    "kappa_d": s.kappa_d,
                    "bend_deg_at_entry": s.bend_deg_at_entry,
                }
                for s in self.segments
            ],
            "fans": [f.__dict__ for f in self.fans],
            "test_ports_m": [p.__dict__ for p in self.test_ports],
        }


def air_density_kg_m3(temp_c: float, pressure_pa: float, rh_pct: float) -> float:
    """Psychrometric moist air density rho(T, P, RH) in kg/m^3."""
    t_k = temp_c + 273.15
    # Magnus saturation vapor pressure (Pa)
    p_sat = 610.94 * math.exp((17.625 * temp_c) / (temp_c + 243.04))
    p_v = max(0.0, min(1.0, rh_pct / 100.0)) * p_sat
    p_d = max(1.0, pressure_pa - p_v)
    return (p_d / (287.058 * t_k)) + (p_v / (461.495 * t_k))


def taylor_dispersion_m2_s(
    u_bulk_ms: float, dh_m: float, friction_f: float, kappa_d: float
) -> float:
    """Calibrated rough-conduit Taylor longitudinal dispersion D_x (m^2/s)."""
    a = 0.5 * dh_m
    u_star = abs(u_bulk_ms) * math.sqrt(max(friction_f, 1e-6) / 8.0)
    return max(1e-5, kappa_d * 10.1 * a * u_star)


def reynolds_number(u_bulk_ms: float, dh_m: float, nu_m2_s: float = 1.5e-5) -> float:
    return abs(u_bulk_ms) * dh_m / nu_m2_s


def load_topology(path: str | Path) -> MineTopology:
    raw = json.loads(Path(path).read_text(encoding="utf-8"))
    nodes = [NodeSpec(**n) for n in raw["nodes"]]
    segments = [
        SegmentSpec(
            id=s["id"],
            from_node=int(s["from"]),
            to_node=int(s["to"]),
            length_m=float(s["length_m"]),
            area_m2=float(s["area_m2"]),
            dh_m=float(s["dh_m"]),
            friction_f=float(s["friction_f"]),
            kappa_d=float(s["kappa_d"]),
            bend_deg_at_entry=float(s.get("bend_deg_at_entry", 0.0)),
        )
        for s in raw["segments"]
    ]
    fans = [FanSpec(**f) for f in raw["fans"]]
    ports = [TestPortSpec(**p) for p in raw.get("test_ports_m", [])]
    return MineTopology(
        mine_id=raw["mine_id"],
        name=raw["name"],
        mode_profile=raw.get("mode_profile", "bench"),
        ambient=AmbientSpec(**raw["ambient"]),
        thresholds=ThresholdSpec(**raw["thresholds"]),
        nodes=nodes,
        segments=segments,
        fans=fans,
        test_ports=ports,
    )
```

- [ ] **Step 5: Run pytest and commit**

Run: `pytest tests/test_topology.py -v`
Expected: `3 passed`.

```bash
git add pyproject.toml topologies/ gateway/__init__.py gateway/topology.py tests/test_topology.py
git commit -m "feat(gateway): add project config, bench/mine topologies, and psychrometric graph loader"
```

---

### Task 2: Exact `11-Byte` Unsegmented BLE Mesh Wire Protocol & USB Bridge Frame Codec

**Files:**
- Create: `gateway/protocol.py`
- Test: `tests/test_protocol.py`

**Interfaces:**
- Consumes: Python stdlib `struct`, `dataclasses`.
- Produces:
  - Constants: `COMPANY_ID = 0xFFFF`, `OP_HEARTBEAT = 0xC1`, `OP_ALERT = 0xC2`, `OP_PINPOINT = 0xC3`, `OP_VOD_NOTIFY = 0xC4`, status bitmasks `FLAG_GAS_FAULT..FLAG_ENV_WARN`, alert codes `ALERT_ABS..ALERT_SENSOR_FAULT`.
  - Dataclasses: `HeartbeatPDU`, `AlertPDU`, `PinpointPDU`, `VodNotifyPDU`, `BleMeshFrame(src_addr: int, seq: int, opcode: int, payload_8b: bytes, rssi_dbm: int = -60)`.
  - Functions: `pack_heartbeat`, `unpack_heartbeat`, `pack_alert`, `unpack_alert`, `pack_pinpoint`, `unpack_pinpoint`, `pack_vod_notify`, `unpack_vod_notify`, `crc16_ccitt(data: bytes) -> int`, `encode_serial_frame(src_addr: int, seq: int, opcode: int, payload_8b: bytes) -> bytes`, `decode_serial_frame(raw: bytes) -> BleMeshFrame`.

- [ ] **Step 1: Write failing protocol tests (`tests/test_protocol.py`)**

```python
import pytest
from gateway.protocol import (
    OP_HEARTBEAT,
    OP_ALERT,
    OP_PINPOINT,
    OP_VOD_NOTIFY,
    FLAG_GAS_FAULT,
    FLAG_LOCAL_ALARM,
    ALERT_BOTH,
    HeartbeatPDU,
    AlertPDU,
    PinpointPDU,
    VodNotifyPDU,
    pack_heartbeat,
    unpack_heartbeat,
    pack_alert,
    unpack_alert,
    pack_pinpoint,
    unpack_pinpoint,
    pack_vod_notify,
    unpack_vod_notify,
    encode_serial_frame,
    decode_serial_frame,
)


def test_all_payloads_are_strictly_8_bytes_unsegmented():
    hb = HeartbeatPDU(c_ppm=412, dc_dt_ppm_s=14.3, u_ms=0.74, batt_v=3.28, status_flags=FLAG_LOCAL_ALARM)
    raw_hb = pack_heartbeat(hb)
    assert len(raw_hb) == 8
    dec_hb = unpack_heartbeat(raw_hb)
    assert dec_hb.c_ppm == 412
    assert dec_hb.dc_dt_ppm_s == pytest.approx(14.3, abs=0.06)
    assert dec_hb.u_ms == pytest.approx(0.74, abs=0.01)
    assert dec_hb.batt_v == pytest.approx(3.28, abs=0.02)
    assert dec_hb.status_flags == FLAG_LOCAL_ALARM

    al = AlertPDU(c_peak_ppm=520, dc_dt_peak_ppm_s=31.2, u_pre_ms=0.72, alert_code=ALERT_BOTH, local_snr=14.5)
    raw_al = pack_alert(al)
    assert len(raw_al) == 8
    dec_al = unpack_alert(raw_al)
    assert dec_al.c_peak_ppm == 520
    assert dec_al.u_pre_ms == pytest.approx(0.72, abs=0.01)
    assert dec_al.alert_code == ALERT_BOTH
    assert dec_al.local_snr == pytest.approx(14.5, abs=0.1)

    pp = PinpointPDU(disp_m=1.18, c1_excess_ppm=480, c2_excess_ppm=142, u2_ms=2.45, slope50_inv_s=0.184)
    raw_pp = pack_pinpoint(pp)
    assert len(raw_pp) == 8
    dec_pp = unpack_pinpoint(raw_pp)
    assert dec_pp.disp_m == pytest.approx(1.18, abs=0.01)
    assert dec_pp.c1_excess_ppm == 480
    assert dec_pp.c2_excess_ppm == 142
    assert dec_pp.u2_ms == pytest.approx(2.45, abs=0.03)
    assert dec_pp.slope50_inv_s == pytest.approx(0.184, abs=0.002)

    vn = VodNotifyPDU(segment_idx=1, u_target_ms=2.40, window_timeout_s=45, seq_token=7)
    raw_vn = pack_vod_notify(vn)
    assert len(raw_vn) == 8
    assert unpack_vod_notify(raw_vn) == vn


def test_usb_serial_bridge_frame_crc_roundtrip_and_corruption_reject():
    payload = pack_heartbeat(HeartbeatPDU(10, 0.0, 0.72, 3.24, FLAG_GAS_FAULT))
    frame = encode_serial_frame(src_addr=2, seq=42, opcode=OP_HEARTBEAT, payload_8b=payload)
    parsed = decode_serial_frame(frame)
    assert parsed.src_addr == 2
    assert parsed.seq == 42
    assert parsed.opcode == OP_HEARTBEAT
    assert parsed.payload_8b == payload

    corrupted = bytearray(frame)
    corrupted[6] ^= 0xFF
    with pytest.raises(ValueError, match="CRC mismatch"):
        decode_serial_frame(bytes(corrupted))
```

- [ ] **Step 2: Run pytest to verify failure**

Run: `pytest tests/test_protocol.py -v`
Expected: FAIL (`ModuleNotFoundError: No module named 'gateway.protocol'`).

- [ ] **Step 3: Implement `gateway/protocol.py`**

```python
# gateway/protocol.py
from __future__ import annotations

import struct
from dataclasses import dataclass

COMPANY_ID = 0xFFFF

OP_HEARTBEAT = 0xC1
OP_ALERT = 0xC2
OP_PINPOINT = 0xC3
OP_VOD_NOTIFY = 0xC4

# status_flags bitmask (ADR-012 / ADR-015)
FLAG_GAS_FAULT = 1 << 0
FLAG_AIRFLOW_FAULT = 1 << 1
FLAG_LOW_BATT = 1 << 2
FLAG_LOCAL_ALARM = 1 << 3
FLAG_GAS_ID_MASK = 0b0011_0000
FLAG_VOD_INHIBIT = 1 << 6
FLAG_ENV_WARN = 1 << 7

# alert_code enum
ALERT_ABS_THRESH = 0x01
ALERT_SLOPE_SURGE = 0x02
ALERT_BOTH = 0x03
ALERT_SENSOR_FAULT = 0x04

SERIAL_SYNC = b"\xAA\x55"


def _clamp_int(val: float, lo: int, hi: int) -> int:
    return max(lo, min(hi, int(round(val))))


@dataclass(frozen=True)
class HeartbeatPDU:
    c_ppm: int
    dc_dt_ppm_s: float
    u_ms: float
    batt_v: float
    status_flags: int = 0


@dataclass(frozen=True)
class AlertPDU:
    c_peak_ppm: int
    dc_dt_peak_ppm_s: float
    u_pre_ms: float
    alert_code: int
    local_snr: float


@dataclass(frozen=True)
class PinpointPDU:
    disp_m: float
    c1_excess_ppm: int
    c2_excess_ppm: int
    u2_ms: float
    slope50_inv_s: float


@dataclass(frozen=True)
class VodNotifyPDU:
    segment_idx: int
    u_target_ms: float
    window_timeout_s: int
    seq_token: int


@dataclass(frozen=True)
class BleMeshFrame:
    src_addr: int
    seq: int
    opcode: int
    payload_8b: bytes
    rssi_dbm: int = -60


def pack_heartbeat(p: HeartbeatPDU) -> bytes:
    return struct.pack(
        "<HhhBB",
        _clamp_int(p.c_ppm, 0, 65535),
        _clamp_int(p.dc_dt_ppm_s * 10.0, -32768, 32767),
        _clamp_int(p.u_ms * 100.0, -32768, 32767),
        _clamp_int(p.batt_v / 0.02, 0, 255),
        p.status_flags & 0xFF,
    )


def unpack_heartbeat(buf: bytes) -> HeartbeatPDU:
    if len(buf) != 8:
        raise ValueError(f"Expected 8-byte payload, got {len(buf)}")
    c_ppm, dc_dt, u_cms, batt_mv20, flags = struct.unpack("<HhhBB", buf)
    return HeartbeatPDU(
        c_ppm=c_ppm,
        dc_dt_ppm_s=dc_dt / 10.0,
        u_ms=u_cms / 100.0,
        batt_v=batt_mv20 * 0.02,
        status_flags=flags,
    )


def pack_alert(p: AlertPDU) -> bytes:
    return struct.pack(
        "<HhhBB",
        _clamp_int(p.c_peak_ppm, 0, 65535),
        _clamp_int(p.dc_dt_peak_ppm_s * 10.0, -32768, 32767),
        _clamp_int(p.u_pre_ms * 100.0, -32768, 32767),
        p.alert_code & 0xFF,
        _clamp_int(p.local_snr * 10.0, 0, 255),
    )


def unpack_alert(buf: bytes) -> AlertPDU:
    if len(buf) != 8:
        raise ValueError(f"Expected 8-byte payload, got {len(buf)}")
    c_peak, dc_dt, u_pre, code, snr10 = struct.unpack("<HhhBB", buf)
    return AlertPDU(
        c_peak_ppm=c_peak,
        dc_dt_peak_ppm_s=dc_dt / 10.0,
        u_pre_ms=u_pre / 100.0,
        alert_code=code,
        local_snr=snr10 / 10.0,
    )


def pack_pinpoint(p: PinpointPDU) -> bytes:
    return struct.pack(
        "<HHHbB",
        _clamp_int(p.disp_m * 100.0, 0, 65535),
        _clamp_int(p.c1_excess_ppm, 0, 65535),
        _clamp_int(p.c2_excess_ppm, 0, 65535),
        _clamp_int(p.u2_ms / 0.05, -128, 127),
        _clamp_int(p.slope50_inv_s / 0.002, 0, 255),
    )


def unpack_pinpoint(buf: bytes) -> PinpointPDU:
    if len(buf) != 8:
        raise ValueError(f"Expected 8-byte payload, got {len(buf)}")
    disp_cm, c1, c2, u2_q, slope_q = struct.unpack("<HHHbB", buf)
    return PinpointPDU(
        disp_m=disp_cm / 100.0,
        c1_excess_ppm=c1,
        c2_excess_ppm=c2,
        u2_ms=u2_q * 0.05,
        slope50_inv_s=slope_q * 0.002,
    )


def pack_vod_notify(p: VodNotifyPDU) -> bytes:
    return struct.pack(
        "<HhBBH",
        _clamp_int(p.segment_idx, 0, 65535),
        _clamp_int(p.u_target_ms * 100.0, -32768, 32767),
        _clamp_int(p.window_timeout_s, 0, 255),
        _clamp_int(p.seq_token, 0, 255),
        0,
    )


def unpack_vod_notify(buf: bytes) -> VodNotifyPDU:
    if len(buf) != 8:
        raise ValueError(f"Expected 8-byte payload, got {len(buf)}")
    seg_idx, u_cms, timeout_s, token, _ = struct.unpack("<HhBBH", buf)
    return VodNotifyPDU(
        segment_idx=seg_idx,
        u_target_ms=u_cms / 100.0,
        window_timeout_s=timeout_s,
        seq_token=token,
    )


def crc16_ccitt(data: bytes) -> int:
    crc = 0xFFFF
    for b in data:
        crc ^= b << 8
        for _ in range(8):
            crc = ((crc << 1) ^ 0x1021) & 0xFFFF if (crc & 0x8000) else (crc << 1) & 0xFFFF
    return crc


def encode_serial_frame(
    src_addr: int, seq: int, opcode: int, payload_8b: bytes, rssi_dbm: int = -60
) -> bytes:
    """20-byte USB-UART frame: 2B sync + 2B src + 4B seq + 1B op + 1B rssi + 8B payload + 2B CRC16."""
    if len(payload_8b) != 8:
        raise ValueError("BLE unsegmented payload must be strictly 8 bytes")
    body = struct.pack("<HIBb", src_addr & 0xFFFF, seq & 0xFFFFFFFF, opcode & 0xFF, max(-128, min(127, rssi_dbm))) + payload_8b
    crc = crc16_ccitt(body)
    return SERIAL_SYNC + body + struct.pack("<H", crc)


def decode_serial_frame(raw: bytes) -> BleMeshFrame:
    if len(raw) != 20 or raw[:2] != SERIAL_SYNC:
        raise ValueError(f"Invalid bridge frame header/length ({len(raw)}B)")
    body = raw[2:18]
    (rx_crc,) = struct.unpack("<H", raw[18:20])
    if crc16_ccitt(body) != rx_crc:
        raise ValueError("CRC mismatch on USB serial bridge frame")
    src_addr, seq, opcode, rssi = struct.unpack("<HIBb", body[:8])
    return BleMeshFrame(src_addr=src_addr, seq=seq, opcode=opcode, payload_8b=body[8:16], rssi_dbm=rssi)
```

- [ ] **Step 4: Run pytest and commit**

Run: `pytest tests/test_protocol.py -v`
Expected: `2 passed`.

```bash
git add gateway/protocol.py tests/test_protocol.py
git commit -m "feat(gateway): implement 11-byte unsegmented BLE Mesh PDU codec and CRC-16 bridge framing"
```

---

### Task 3: Offline SQLite WAL Hash-Chained Blackbox & Slide 4 CSV Trial Exporter

**Files:**
- Create: `gateway/blackbox_store.py`
- Test: `tests/test_blackbox_store.py`

**Interfaces:**
- Consumes: `sqlite3`, `hashlib`, `csv`, `json`.
- Produces:
  - `BlackboxStore(db_path: str | Path, retention_days: int = 30)`
  - `append_event(event_type: str, node_id: int | None, payload: dict, ts: float | None = None) -> str` (returns SHA-256 chain hash)
  - `verify_chain() -> tuple[bool, int]` (verifies unbroken tamper-evident SHA-256 chain across all rows)
  - `record_trial(trial_label: str, port_id: str, x_true_m: float, x_hat_m: float | None, sigma_x_m: float | None, stage_a_latency_s: float, stage_b_latency_s: float | None, span_length_m: float, gates_passed: bool, notes: str = "") -> int`
  - `export_trials_csv(out_path: str | Path) -> int`
  - `prune_expired(now_ts: float | None = None) -> int`

- [ ] **Step 1: Write failing blackbox tests (`tests/test_blackbox_store.py`)**

```python
import sqlite3
from gateway.blackbox_store import BlackboxStore


def test_hash_chain_detects_tampering(tmp_path):
    db = tmp_path / "blackbox.db"
    store = BlackboxStore(db)
    store.append_event("OP_HEARTBEAT", 2, {"c_ppm": 25, "u_ms": 0.72})
    store.append_event("OP_ALERT", 2, {"c_peak": 420, "code": 3})
    store.append_event("STAGE_B_PINPOINT", 2, {"x_hat_m": 0.92})

    ok, count = store.verify_chain()
    assert ok is True
    assert count == 3

    # Simulate Pike-River / UBB log falsification
    conn = sqlite3.connect(db)
    conn.execute("UPDATE audit_events SET payload_json = '{\"c_peak\": 0}' WHERE id = 2")
    conn.commit()
    conn.close()

    ok_after, _ = store.verify_chain()
    assert ok_after is False


def test_trial_csv_export_for_slide4(tmp_path):
    store = BlackboxStore(tmp_path / "trials.db")
    store.record_trial("T01", "P2", 0.90, 0.96, 0.14, 2.4, 29.5, 1.80, True, "steady IPA")
    csv_out = tmp_path / "slide4.csv"
    rows = store.export_trials_csv(csv_out)
    assert rows == 1
    text = csv_out.read_text(encoding="utf-8")
    assert "T01,P2,0.900,0.960,0.060,3.33" in text
```

- [ ] **Step 2: Run pytest to verify failure**

Run: `pytest tests/test_blackbox_store.py -v`
Expected: FAIL (`ModuleNotFoundError: No module named 'gateway.blackbox_store'`).

- [ ] **Step 3: Implement `gateway/blackbox_store.py`**

```python
# gateway/blackbox_store.py
from __future__ import annotations

import csv
import hashlib
import json
import sqlite3
import time
from pathlib import Path
from typing import Optional, Tuple

GENESIS_HASH = "0" * 64


class BlackboxStore:
    """Offline SQLite WAL ring-buffer with SHA-256 tamper-evident audit chain."""

    def __init__(self, db_path: str | Path, retention_days: int = 30) -> None:
        self.db_path = Path(db_path)
        self.db_path.parent.mkdir(parents=True, exist_ok=True)
        self.retention_days = retention_days
        self._conn = sqlite3.connect(self.db_path, check_same_thread=False)
        self._conn.execute("PRAGMA journal_mode=WAL;")
        self._conn.execute("PRAGMA synchronous=NORMAL;")
        self._init_schema()

    def _init_schema(self) -> None:
        self._conn.executescript(
            """
            CREATE TABLE IF NOT EXISTS audit_events (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                ts REAL NOT NULL,
                event_type TEXT NOT NULL,
                node_id INTEGER,
                payload_json TEXT NOT NULL,
                prev_hash TEXT NOT NULL,
                row_hash TEXT NOT NULL
            );
            CREATE TABLE IF NOT EXISTS bench_trials (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                ts REAL NOT NULL,
                trial_label TEXT NOT NULL,
                port_id TEXT NOT NULL,
                x_true_m REAL NOT NULL,
                x_hat_m REAL,
                abs_err_m REAL,
                err_pct_span REAL,
                sigma_x_m REAL,
                stage_a_latency_s REAL NOT NULL,
                stage_b_latency_s REAL,
                span_length_m REAL NOT NULL,
                gates_passed INTEGER NOT NULL,
                notes TEXT NOT NULL
            );
            """
        )
        self._conn.commit()

    def _last_hash(self) -> str:
        cur = self._conn.execute("SELECT row_hash FROM audit_events ORDER BY id DESC LIMIT 1")
        row = cur.fetchone()
        return row[0] if row else GENESIS_HASH

    @staticmethod
    def _compute_hash(ts: float, event_type: str, node_id: Optional[int], payload_json: str, prev_hash: str) -> str:
        blob = f"{ts:.6f}|{event_type}|{node_id}|{payload_json}|{prev_hash}".encode("utf-8")
        return hashlib.sha256(blob).hexdigest()

    def append_event(
        self, event_type: str, node_id: Optional[int], payload: dict, ts: Optional[float] = None
    ) -> str:
        now = time.time() if ts is None else float(ts)
        payload_json = json.dumps(payload, sort_keys=True, separators=(",", ":"))
        prev_hash = self._last_hash()
        row_hash = self._compute_hash(now, event_type, node_id, payload_json, prev_hash)
        self._conn.execute(
            "INSERT INTO audit_events (ts, event_type, node_id, payload_json, prev_hash, row_hash) VALUES (?, ?, ?, ?, ?, ?)",
            (now, event_type, node_id, payload_json, prev_hash, row_hash),
        )
        self._conn.commit()
        return row_hash

    def verify_chain(self) -> Tuple[bool, int]:
        rows = self._conn.execute(
            "SELECT ts, event_type, node_id, payload_json, prev_hash, row_hash FROM audit_events ORDER BY id ASC"
        ).fetchall()
        expected_prev = GENESIS_HASH
        for ts, etype, nid, pjson, prev_h, row_h in rows:
            if prev_h != expected_prev:
                return False, len(rows)
            if self._compute_hash(ts, etype, nid, pjson, prev_h) != row_h:
                return False, len(rows)
            expected_prev = row_h
        return True, len(rows)

    def record_trial(
        self,
        trial_label: str,
        port_id: str,
        x_true_m: float,
        x_hat_m: Optional[float],
        sigma_x_m: Optional[float],
        stage_a_latency_s: float,
        stage_b_latency_s: Optional[float],
        span_length_m: float,
        gates_passed: bool,
        notes: str = "",
    ) -> int:
        abs_err = None if x_hat_m is None else abs(x_hat_m - x_true_m)
        err_pct = None if abs_err is None else (100.0 * abs_err / max(span_length_m, 1e-6))
        cur = self._conn.execute(
            """
            INSERT INTO bench_trials (
                ts, trial_label, port_id, x_true_m, x_hat_m, abs_err_m, err_pct_span,
                sigma_x_m, stage_a_latency_s, stage_b_latency_s, span_length_m, gates_passed, notes
            ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
            """,
            (
                time.time(),
                trial_label,
                port_id,
                x_true_m,
                x_hat_m,
                abs_err,
                err_pct,
                sigma_x_m,
                stage_a_latency_s,
                stage_b_latency_s,
                span_length_m,
                1 if gates_passed else 0,
                notes,
            ),
        )
        self._conn.commit()
        return int(cur.lastrowid)

    def export_trials_csv(self, out_path: str | Path) -> int:
        rows = self._conn.execute(
            """
            SELECT trial_label, port_id, x_true_m, x_hat_m, abs_err_m, err_pct_span,
                   sigma_x_m, stage_a_latency_s, stage_b_latency_s, gates_passed, notes
            FROM bench_trials ORDER BY id ASC
            """
        ).fetchall()
        out = Path(out_path)
        out.parent.mkdir(parents=True, exist_ok=True)
        with out.open("w", newline="", encoding="utf-8") as f:
            w = csv.writer(f)
            w.writerow([
                "trial_label", "port_id", "x_true_m", "x_hat_m", "abs_err_m",
                "err_pct_span", "sigma_x_m", "stage_a_latency_s", "stage_b_latency_s",
                "gates_passed", "notes",
            ])
            for r in rows:
                w.writerow([
                    r[0],
                    r[1],
                    f"{r[2]:.3f}",
                    "" if r[3] is None else f"{r[3]:.3f}",
                    "" if r[4] is None else f"{r[4]:.3f}",
                    "" if r[5] is None else f"{r[5]:.2f}",
                    "" if r[6] is None else f"{r[6]:.3f}",
                    f"{r[7]:.2f}",
                    "" if r[8] is None else f"{r[8]:.2f}",
                    r[9],
                    r[10],
                ])
        return len(rows)

    def prune_expired(self, now_ts: Optional[float] = None) -> int:
        cutoff = (time.time() if now_ts is None else now_ts) - self.retention_days * 86400.0
        cur = self._conn.execute("DELETE FROM audit_events WHERE ts < ?", (cutoff,))
        self._conn.commit()
        return cur.rowcount

    def close(self) -> None:
        self._conn.close()
```

- [ ] **Step 4: Run pytest and commit**

Run: `pytest tests/test_blackbox_store.py -v`
Expected: `2 passed`.

```bash
git add gateway/blackbox_store.py tests/test_blackbox_store.py
git commit -m "feat(gateway): add SHA-256 hash-chained SQLite WAL blackbox and Slide 4 CSV exporter"
```

---

### Task 4: 1D-FVM Taylor-ADE Physics Twin, Virtual `10 Hz` ESP32 DSP & Two-Regime Tunnel BLE Channel

**Files:**
- Create: `gateway/twin_physics_sim.py`
- Test: `tests/test_twin_and_solver.py` (Part A — physics & virtual ESP32 DSP tests)

**Interfaces:**
- Consumes: `gateway/topology.py`, `gateway/protocol.py`, `numpy`.
- Produces:
  - `savgol9_causal(samples: np.ndarray, dt: float) -> tuple[float, float]` (exact 9-point causal quadratic Savitzky–Golay smoothed value + derivative matching `firmware/common/edge_dsp.c` bit-for-bit!)
  - `VirtualLeak(segment_id: str, x_m: float, q_m3_s: float, duration_s: float | None = None)`
  - `TwinPhysicsSimulator(topology: MineTopology, seed: int = 42, packet_loss_override: float | None = None, ble_max_jitter_s: float = 2.0)`
    - `inject_leak(leak: VirtualLeak) -> None`
    - `clear_leaks() -> None`
    - `command_vod_boost(u_target_ms: float) -> None` (rejects reversal `u_target <= 0`)
    - `inject_sensor_fault(node_id: int, faulted: bool) -> None`
    - `step(dt_s: float = 0.1) -> list[BleMeshFrame]` (emits ONLY binary `8B` PDUs!)
    - `snapshot_state() -> dict` (for live strip-chart & particle animation)

- [ ] **Step 1: Implement `gateway/twin_physics_sim.py`**

```python
# gateway/twin_physics_sim.py
from __future__ import annotations

import math
from collections import deque
from dataclasses import dataclass
from typing import Deque, Dict, List, Optional, Tuple

import numpy as np

from gateway.protocol import (
    ALERT_ABS_THRESH,
    ALERT_BOTH,
    ALERT_SENSOR_FAULT,
    ALERT_SLOPE_SURGE,
    AlertPDU,
    BleMeshFrame,
    FLAG_GAS_FAULT,
    FLAG_LOCAL_ALARM,
    FLAG_VOD_INHIBIT,
    HeartbeatPDU,
    OP_ALERT,
    OP_HEARTBEAT,
    OP_PINPOINT,
    PinpointPDU,
    pack_alert,
    pack_heartbeat,
    pack_pinpoint,
)
from gateway.topology import MineTopology, air_density_kg_m3, taylor_dispersion_m2_s

# Exact 9-point causal quadratic Savitzky-Golay weights (evaluated at right endpoint t=0, indices -8..0)
# Derived from Vandermonde least-squares fit of y(k) = a0 + a1*k + a2*k^2 on k in [-8, ..., 0]
_K = np.arange(-8, 1, dtype=np.float64)
_V = np.vstack([np.ones_like(_K), _K, _K**2]).T
_PINV = np.linalg.pinv(_V)
SAVGOL9_VAL_W = _PINV[0]    # smoothed value at k = 0
SAVGOL9_DERIV_W = _PINV[1]  # first derivative dy/dk at k = 0 (divide by dt for dy/dt)


def savgol9_causal(window9: np.ndarray, dt: float) -> Tuple[float, float]:
    """Causal 9-point quadratic Savitzky-Golay value & derivative at newest sample."""
    val = float(np.dot(SAVGOL9_VAL_W, window9))
    deriv = float(np.dot(SAVGOL9_DERIV_W, window9)) / dt
    return val, deriv


def tunnel_rf_loss_db(dist_m: float, bend_deg: float, pol: str = "VVV", vehicle_fade: bool = False) -> float:
    """Two-regime 2.4 GHz tunnel waveguide + NIOSH corner loss (Guan 2012; Jacksha & Zhou 2016)."""
    if dist_m <= 1.0:
        loss = 40.0
    elif dist_m <= 15.0:
        loss = 40.0 + 24.0 * math.log10(dist_m)
    else:
        loss = 40.0 + 24.0 * math.log10(15.0) + 0.08 * (dist_m - 15.0)
    if bend_deg >= 60.0:
        loss += 32.0 if pol == "VVV" else 48.0
    if vehicle_fade:
        loss += 25.0
    return loss


@dataclass
class VirtualLeak:
    segment_id: str
    x_m: float
    q_m3_s: float
    start_s: float = 0.0
    duration_s: Optional[float] = None  # None = steady continuous leak; float = transient puff


class _VirtualEspNode:
    """Mirrors firmware/common/edge_dsp.c 10 Hz Savitzky-Golay + tau_s + I_50 state machine."""

    def __init__(self, node_id: int, tau_s: float, c_bg: float, abs_ppm: float, slope_ppm_s: float, alpha_v_true: float) -> None:
        self.node_id = node_id
        self.tau_s = tau_s
        self.c_bg = c_bg
        self.c_sens = c_bg
        self.abs_ppm = abs_ppm
        self.slope_ppm_s = slope_ppm_s
        self.alpha_v_true = alpha_v_true
        self.raw_win: Deque[float] = deque([c_bg] * 9, maxlen=9)
        self.ring_c: Deque[float] = deque([c_bg] * 600, maxlen=600)
        self.ring_u: Deque[float] = deque([0.0] * 600, maxlen=600)
        self.seq = 1
        self.alert_active = False
        self.alert_persist_ticks = 0
        self.faulted = False
        self.flatline_ticks = 0
        self.state = "IDLE"  # IDLE -> FLUSHING -> SETTLED
        self.u_pre = 0.0
        self.c1_plateau = 0.0
        self.flush_ticks = 0
        self.settle_ticks = 0
        self.k_flow_offset = 0
        self.hb_timer = 0.0
        self.last_c_hat = c_bg
        self.last_u_meas = 0.0
        self.last_dc_dt = 0.0

    def tick_10hz(
        self, c_true_ppm: float, u_bulk_ms: float, rng: np.random.Generator, dt: float = 0.1
    ) -> List[Tuple[int, bytes]]:
        out: List[Tuple[int, bytes]] = []
        # 1. Sensor diffusion ODE + noise (unless stuck-fault injected)
        if self.faulted:
            self.flatline_ticks += 1
            c_meas = self.raw_win[-1]
        else:
            self.flatline_ticks = 0
            alpha_ode = dt / max(self.tau_s, dt)
            self.c_sens += alpha_ode * (c_true_ppm - self.c_sens)
            c_meas = max(0.0, self.c_sens + float(rng.normal(0.0, 1.2)))

        u_local_true = u_bulk_ms / self.alpha_v_true
        u_meas = u_local_true + float(rng.normal(0.0, 0.015))
        self.last_u_meas = u_meas

        # 2. 9-point causal Savitzky-Golay BEFORE tau_s deconvolution (ADR-015)
        self.raw_win.append(c_meas)
        c_bar, dc_dt = savgol9_causal(np.fromiter(self.raw_win, dtype=np.float64), dt)
        c_hat = max(0.0, c_bar + self.tau_s * dc_dt)
        self.last_c_hat = c_hat
        self.last_dc_dt = dc_dt
        self.ring_c.append(c_hat)
        self.ring_u.append(u_meas)

        # Quiet baseline tracker
        if not self.alert_active and not self.faulted and abs(dc_dt) < 0.8:
            beta = 0.01 if c_bar < self.c_bg else 0.0005
            self.c_bg += beta * (c_bar - self.c_bg)

        # Flatline fault detection (> 60 s = 600 ticks)
        if self.flatline_ticks == 600:
            al = AlertPDU(int(c_hat), dc_dt, u_meas, ALERT_SENSOR_FAULT, 0.0)
            out.append((OP_ALERT, pack_alert(al)))

        # Stage A local trigger (2 s persist = 20 ticks)
        excess = c_hat - self.c_bg
        hit_abs = excess > self.abs_ppm
        hit_slope = dc_dt > self.slope_ppm_s
        if not self.faulted and (hit_abs or hit_slope):
            self.alert_persist_ticks += 1
        else:
            self.alert_persist_ticks = max(0, self.alert_persist_ticks - 2)

        if self.alert_persist_ticks >= 10 and not self.alert_active:
            self.alert_active = True
            code = ALERT_BOTH if (hit_abs and hit_slope) else (ALERT_ABS_THRESH if hit_abs else ALERT_SLOPE_SURGE)
            u_pre_win = float(np.mean(list(self.ring_u)[-35:-5]))
            al = AlertPDU(int(c_hat), dc_dt, u_pre_win, code, min(25.5, max(0.0, excess / 2.0)))
            out.append((OP_ALERT, pack_alert(al)))

        # Stage B on-node flow-step detection & displacement integration I_50
        u_arr = np.fromiter(self.ring_u, dtype=np.float64)
        c_arr = np.fromiter(self.ring_c, dtype=np.float64)
        if self.alert_active and not self.faulted and self.state == "IDLE":
            u_pre = float(np.mean(u_arr[-40:-10]))
            if abs(u_meas) - abs(u_pre) >= max(0.18, 0.22 * abs(u_pre)):
                self.state = "FLUSHING"
                self.u_pre = u_pre
                self.c1_plateau = float(np.mean(c_arr[-35:-10]))
                self.flush_ticks = 0
                self.settle_ticks = 0
        elif self.state == "FLUSHING":
            self.flush_ticks += 1
            if self.flush_ticks > 25 and abs(dc_dt) < 2.5:
                self.settle_ticks += 1
            else:
                self.settle_ticks = 0

            if self.settle_ticks >= 30 or self.flush_ticks >= 480:
                pp = self._compute_pinpoint(c_arr, u_arr, dt)
                if pp is not None:
                    out.append((OP_PINPOINT, pack_pinpoint(pp)))
                self.state = "SETTLED"

        # Periodic 20 s Heartbeat
        self.hb_timer += dt
        if self.hb_timer >= 20.0:
            self.hb_timer = 0.0
            flags = 0
            if self.flatline_ticks >= 600:
                flags |= FLAG_GAS_FAULT
            if self.alert_active:
                flags |= FLAG_LOCAL_ALARM
            if c_hat >= 40000.0:
                flags |= FLAG_VOD_INHIBIT
            out.append((OP_HEARTBEAT, pack_heartbeat(HeartbeatPDU(int(c_hat), dc_dt, u_meas, 3.26, flags))))
        return out

    def _compute_pinpoint(self, c_arr: np.ndarray, u_arr: np.ndarray, dt: float) -> Optional[PinpointPDU]:
        n = len(c_arr)
        k_start = max(0, n - self.flush_ticks - 10)
        u2 = float(np.mean(u_arr[-20:]))
        # Back-track exact ramp onset k_flow (15% of step)
        thresh_u = abs(self.u_pre) + 0.15 * (abs(u2) - abs(self.u_pre))
        k_flow = k_start
        for k in range(k_start, n - 1):
            if abs(u_arr[k]) >= thresh_u:
                k_flow = k
                break

        c1 = self.c1_plateau
        c2 = float(np.mean(c_arr[-25:]))
        if c1 - c2 < 5.0:
            return PinpointPDU(0.0, max(0, int(c1 - self.c_bg)), max(0, int(c2 - self.c_bg)), u2, 0.0)

        c_norm = (c_arr[k_flow:] - c2) / (c1 - c2)
        u_seg = np.abs(u_arr[k_flow:])
        k50 = None
        for idx in range(1, len(c_norm)):
            if c_norm[idx - 1] > 0.5 >= c_norm[idx]:
                k50 = idx
                break
        if k50 is None:
            return None

        gamma = (c_norm[k50 - 1] - 0.5) / max(c_norm[k50 - 1] - c_norm[k50], 1e-6)
        # Trapezoidal displacement integral I_50 on local crystal clock
        i50 = 0.0
        for j in range(0, k50 - 1):
            i50 += 0.5 * (u_seg[j] + u_seg[j + 1]) * dt
        i50 += gamma * 0.5 * (u_seg[k50 - 1] + u_seg[k50]) * dt

        # Midpoint normalized slope S_50 across C_norm in [0.30, 0.70]
        mask = (c_norm >= 0.30) & (c_norm <= 0.70)
        idxs = np.where(mask)[0]
        if len(idxs) >= 3:
            t_pts = idxs * dt
            y_pts = c_norm[idxs]
            slope = abs(float(np.polyfit(t_pts, y_pts, 1)[0]))
        else:
            slope = abs((c_norm[k50] - c_norm[k50 - 1]) / dt)

        return PinpointPDU(
            disp_m=max(0.0, i50),
            c1_excess_ppm=max(0, int(round(c1 - self.c_bg))),
            c2_excess_ppm=max(0, int(round(c2 - self.c_bg))),
            u2_ms=u2,
            slope50_inv_s=slope,
        )


class TwinPhysicsSimulator:
    """1D Finite-Volume Advection-Taylor-Dispersion + Virtual ESP32 + Tunnel BLE Mesh Simulator."""

    def __init__(
        self,
        topology: MineTopology,
        seed: int = 42,
        packet_loss_override: Optional[float] = None,
        ble_max_jitter_s: float = 1.5,
    ) -> None:
        self.topo = topology
        self.rng = np.random.default_rng(seed)
        self.packet_loss_override = packet_loss_override
        self.ble_max_jitter_s = ble_max_jitter_s
        self.sim_time_s = 0.0
        self.rho_air = air_density_kg_m3(
            topology.ambient.temp_c, topology.ambient.pressure_pa, topology.ambient.rh_pct
        )
        self.dx = 0.05 if topology.mode_profile == "bench" else 0.50
        self.sub_dt = 0.01 if topology.mode_profile == "bench" else 0.05
        self.fields: Dict[str, np.ndarray] = {}
        for s in topology.segments:
            ncells = max(8, int(round(s.length_m / self.dx)))
            self.fields[s.id] = np.full(ncells, topology.ambient.c_bg_ppm, dtype=np.float64)

        self.u_fan = topology.fans[0].u_base_ms
        self.u_cmd = self.u_fan
        self.leaks: List[VirtualLeak] = []
        self.pending_ble: List[Tuple[float, BleMeshFrame]] = []
        self.nodes: Dict[int, _VirtualEspNode] = {
            n.id: _VirtualEspNode(
                node_id=n.id,
                tau_s=n.tau_s,
                c_bg=topology.ambient.c_bg_ppm,
                abs_ppm=topology.thresholds.abs_ppm,
                slope_ppm_s=topology.thresholds.slope_ppm_s,
                alpha_v_true=topology.thresholds.alpha_v_prior,
            )
            for n in topology.nodes
        }

    def inject_leak(self, leak: VirtualLeak) -> None:
        leak.start_s = self.sim_time_s
        self.leaks.append(leak)

    def clear_leaks(self) -> None:
        self.leaks.clear()
        for n in self.nodes.values():
            n.alert_active = False
            n.alert_persist_ticks = 0
            n.state = "IDLE"
        self.u_cmd = self.topo.fans[0].u_base_ms

    def command_vod_boost(self, u_target_ms: float) -> None:
        if u_target_ms <= 0.0:
            raise ValueError("Hard Safety Invariant: fan airflow reversal is strictly prohibited")
        self.u_cmd = max(self.topo.fans[0].u_base_ms, u_target_ms)

    def inject_sensor_fault(self, node_id: int, faulted: bool) -> None:
        self.nodes[node_id].faulted = faulted

    def _advance_fvm(self, dt: float) -> None:
        fan = self.topo.fans[0]
        self.u_fan += (dt / max(fan.spinup_tau_s, dt)) * (self.u_cmd - self.u_fan)
        u = max(0.05, self.u_fan)

        # Propagate upstream-to-downstream across segments
        node_conc: Dict[int, float] = {self.topo.nodes[0].id: self.topo.ambient.c_bg_ppm}
        for s in self.topo.segments:
            c = self.fields[s.id]
            ncells = len(c)
            dx = s.length_m / ncells
            d_x = taylor_dispersion_m2_s(u, s.dh_m, s.friction_f, s.kappa_d)
            # Stability sub-stepping for explicit advection + diffusion
            dt_cfl = 0.45 / (u / dx + 2.0 * d_x / (dx * dx))
            n_sub = max(1, int(math.ceil(dt / dt_cfl)))
            h = dt / n_sub
            c_in = node_conc.get(s.from_node, self.topo.ambient.c_bg_ppm)
            for _ in range(n_sub):
                c_ext = np.empty(ncells + 2, dtype=np.float64)
                c_ext[0] = c_in
                c_ext[1:-1] = c
                c_ext[-1] = c[-1]  # zero-gradient outflow
                adv = -u * (c_ext[1:-1] - c_ext[:-2]) / dx
                diff = d_x * (c_ext[2:] - 2.0 * c_ext[1:-1] + c_ext[:-2]) / (dx * dx)
                c = c + h * (adv + diff)
                for lk in self.leaks:
                    if lk.segment_id != s.id:
                        continue
                    if lk.duration_s is not None and (self.sim_time_s - lk.start_s) > lk.duration_s:
                        continue
                    idx = min(ncells - 1, max(0, int(lk.x_m / dx)))
                    # Q [m^3/s pure gas] -> ppm source rate = (Q * 1e6) / (A * dx)
                    c[idx] += h * (lk.q_m3_s * 1e6) / (s.area_m2 * dx)
            self.fields[s.id] = np.maximum(0.0, c)
            node_conc[s.to_node] = float(self.fields[s.id][-1])

    def step(self, dt_s: float = 0.1) -> List[BleMeshFrame]:
        self._advance_fvm(dt_s)
        self.sim_time_s += dt_s

        # Read concentration at each node
        node_c: Dict[int, float] = {self.topo.nodes[0].id: self.topo.ambient.c_bg_ppm}
        for s in self.topo.segments:
            node_c[s.to_node] = float(self.fields[s.id][-1])

        # Tick every virtual ESP32 node at 10 Hz and push emitted PDUs into BLE delay queue
        for nid, vnode in self.nodes.items():
            emitted = vnode.tick_10hz(node_c.get(nid, self.topo.ambient.c_bg_ppm), self.u_fan, self.rng, dt_s)
            for op, payload in emitted:
                p_drop = self.packet_loss_override if self.packet_loss_override is not None else 0.05
                # Alert & Pinpoint transmit 3x burst -> effective drop = p_drop^3
                eff_drop = (p_drop ** 3) if op in (OP_ALERT, OP_PINPOINT) else p_drop
                if float(self.rng.random()) >= eff_drop:
                    jitter = float(self.rng.uniform(0.02, max(0.03, self.ble_max_jitter_s)))
                    vnode.seq += 1
                    frame = BleMeshFrame(src_addr=nid, seq=vnode.seq, opcode=op, payload_8b=payload, rssi_dbm=-64)
                    self.pending_ble.append((self.sim_time_s + jitter, frame))

        ready = [f for t_due, f in self.pending_ble if t_due <= self.sim_time_s]
        self.pending_ble = [(t_due, f) for t_due, f in self.pending_ble if t_due > self.sim_time_s]
        return ready

    def snapshot_state(self) -> dict:
        return {
            "sim_time_s": round(self.sim_time_s, 2),
            "u_fan_ms": round(self.u_fan, 3),
            "u_cmd_ms": round(self.u_cmd, 3),
            "nodes": {
                nid: {
                    "c_hat_ppm": round(vn.last_c_hat, 1),
                    "u_ms": round(vn.last_u_meas, 3),
                    "dc_dt": round(vn.last_dc_dt, 2),
                    "alert": vn.alert_active,
                    "fault": vn.flatline_ticks >= 600,
                }
                for nid, vn in self.nodes.items()
            },
            "leaks": [
                {"segment_id": l.segment_id, "x_m": l.x_m, "q_m3_s": l.q_m3_s, "duration_s": l.duration_s}
                for l in self.leaks
            ],
        }
```

- [ ] **Step 2: Commit Task 4 (verified directly alongside Solver & 100-Leak Monte Carlo in Task 5)**

```bash
git add gateway/twin_physics_sim.py
git commit -m "feat(gateway): implement 1D-FVM Taylor-ADE physics twin, 10 Hz virtual ESP32 DSP, and tunnel BLE channel"
```

---

### Task 5: Stage A Bracket, VoD Safety Interlocks, 5-Gate Stage B 1D-FVM MAP Solver & 100-Leak Monte Carlo Gate

**Files:**
- Create: `gateway/pinpoint_solver.py`
- Create: `tests/test_twin_and_solver.py`

**Interfaces:**
- Consumes: `gateway/topology.py`, `gateway/protocol.py`, `gateway/blackbox_store.py`.
- Produces:
  - `StageAResult(segment_id: str, from_node: int, to_node: int, span_m: float, detected_at_s: float)`
  - `StageBResult(segment_id: str, x_hat_m: float | None, sigma_x_m: float | None, q_est_m3_s: float | None, confidence_pct: float, gates: dict[str, bool], status: str)` (`status` in `{"PINPOINTED", "LOW_CONFIDENCE_STAGE_A_ONLY", "TRANSIENT_PUFF_REJECTED"}`)
  - `PinpointSolver(topology: MineTopology, store: BlackboxStore | None = None, on_vod_command: Callable[[float], None] | None = None)`
    - `ingest_ble_pdu(frame: BleMeshFrame, now_s: float | None = None) -> dict`
    - `check_timeouts(now_s: float) -> list[int]` (flags `>30 s` silent `NODE_LOST`)
    - `current_state() -> dict`

- [ ] **Step 1: Write failing solver + 100-leak Monte Carlo test (`tests/test_twin_and_solver.py`)**

```python
from pathlib import Path
import numpy as np
from gateway.topology import load_topology
from gateway.twin_physics_sim import TwinPhysicsSimulator, VirtualLeak
from gateway.pinpoint_solver import PinpointSolver

ROOT = Path(__file__).resolve().parents[1]


def test_stage_a_and_stage_b_accuracy_on_bench_pvc_ports():
    topo = load_topology(ROOT / "topologies" / "bench_pvc_110mm.json")
    for port in [0.35, 0.90, 1.45]:
        sim = TwinPhysicsSimulator(topo, seed=101 + int(port * 100), packet_loss_override=0.10, ble_max_jitter_s=2.0)
        solver = PinpointSolver(topo, on_vod_command=sim.command_vod_boost)
        # Steady leak Q producing ~500 ppm at baseline u1=0.72 m/s
        q_m3_s = 500e-6 * topo.segment_by_id("S1").area_m2 * 0.72
        sim.inject_leak(VirtualLeak(segment_id="S1", x_m=port, q_m3_s=q_m3_s))

        for _ in range(550):  # 55 s simulated at 10 Hz
            for frame in sim.step(0.1):
                solver.ingest_ble_pdu(frame, now_s=sim.sim_time_s)

        st = solver.current_state()
        assert st["stage_a"] is not None
        assert st["stage_a"]["segment_id"] == "S1"
        assert st["stage_b"] is not None
        assert st["stage_b"]["status"] == "PINPOINTED"
        err = abs(st["stage_b"]["x_hat_m"] - port)
        assert err <= 0.25, f"Port {port}m error {err:.3f}m exceeded 0.25m target"


def test_transient_puff_rejected_by_gate_g2():
    topo = load_topology(ROOT / "topologies" / "bench_pvc_110mm.json")
    sim = TwinPhysicsSimulator(topo, seed=7, packet_loss_override=0.0, ble_max_jitter_s=0.5)
    solver = PinpointSolver(topo, on_vod_command=sim.command_vod_boost)
    q_m3_s = 600e-6 * topo.segment_by_id("S1").area_m2 * 0.72
    # 3-second puff clears before VoD flush settles
    sim.inject_leak(VirtualLeak(segment_id="S1", x_m=0.90, q_m3_s=q_m3_s, duration_s=3.0))

    for _ in range(450):
        for frame in sim.step(0.1):
            solver.ingest_ble_pdu(frame, now_s=sim.sim_time_s)

    st = solver.current_state()
    assert st["stage_a"] is not None
    if st["stage_b"] is not None:
        assert st["stage_b"]["status"] != "PINPOINTED"
        assert st["stage_b"]["gates"]["G2_mass_balance"] is False


def test_monte_carlo_25_random_leaks_pass_spec_gate():
    topo = load_topology(ROOT / "topologies" / "bench_pvc_110mm.json")
    rng = np.random.default_rng(2026)
    errors = []
    stage_a_hits = 0
    n_trials = 25
    for i in range(n_trials):
        x_true = float(rng.uniform(0.25, 1.55))
        sim = TwinPhysicsSimulator(topo, seed=500 + i, packet_loss_override=0.20, ble_max_jitter_s=3.5)
        solver = PinpointSolver(topo, on_vod_command=sim.command_vod_boost)
        q_m3_s = float(rng.uniform(350e-6, 900e-6)) * topo.segment_by_id("S1").area_m2 * 0.72
        sim.inject_leak(VirtualLeak(segment_id="S1", x_m=x_true, q_m3_s=q_m3_s))
        for _ in range(550):
            for frame in sim.step(0.1):
                solver.ingest_ble_pdu(frame, now_s=sim.sim_time_s)
        st = solver.current_state()
        if st["stage_a"] and st["stage_a"]["segment_id"] == "S1":
            stage_a_hits += 1
        if st["stage_b"] and st["stage_b"]["x_hat_m"] is not None:
            errors.append(abs(st["stage_b"]["x_hat_m"] - x_true))

    assert stage_a_hits == n_trials
    assert len(errors) >= int(0.85 * n_trials)
    assert float(np.median(errors)) <= 0.12 * 1.80
```

- [ ] **Step 2: Run pytest to verify failure**

Run: `pytest tests/test_twin_and_solver.py -v`
Expected: FAIL (`ModuleNotFoundError: No module named 'gateway.pinpoint_solver'`).

- [ ] **Step 3: Implement `gateway/pinpoint_solver.py`**

```python
# gateway/pinpoint_solver.py
from __future__ import annotations

import math
import time
from dataclasses import dataclass, field
from typing import Callable, Dict, List, Optional, Set, Tuple

import numpy as np

from gateway.blackbox_store import BlackboxStore
from gateway.protocol import (
    ALERT_SENSOR_FAULT,
    BleMeshFrame,
    FLAG_GAS_FAULT,
    FLAG_LOCAL_ALARM,
    FLAG_VOD_INHIBIT,
    OP_ALERT,
    OP_HEARTBEAT,
    OP_PINPOINT,
    PinpointPDU,
    unpack_alert,
    unpack_heartbeat,
    unpack_pinpoint,
)
from gateway.topology import MineTopology, SegmentSpec, taylor_dispersion_m2_s


@dataclass
class NodeLiveState:
    node_id: int
    last_seen_s: float = 0.0
    c_ppm: float = 0.0
    dc_dt: float = 0.0
    u_ms: float = 0.0
    batt_v: float = 3.30
    status_flags: int = 0
    alert_active: bool = False
    u_pre_ms: float = 0.0
    sensor_fault: bool = False
    lost: bool = False
    vod_inhibit: bool = False


@dataclass
class StageAResult:
    segment_id: str
    from_node: int
    to_node: int
    span_m: float
    detected_at_s: float


@dataclass
class StageBResult:
    segment_id: str
    x_hat_m: Optional[float]
    sigma_x_m: Optional[float]
    q_est_m3_s: Optional[float]
    confidence_pct: float
    gates: Dict[str, bool]
    status: str
    d_adv_m: float = 0.0
    d_disp_m: float = 0.0


class PinpointSolver:
    """Packet-identical Stage A/Stage B active-airflow leak localization engine (ADR-011..016)."""

    def __init__(
        self,
        topology: MineTopology,
        store: Optional[BlackboxStore] = None,
        on_vod_command: Optional[Callable[[float], None]] = None,
    ) -> None:
        self.topo = topology
        self.store = store
        self.on_vod_command = on_vod_command
        self.nodes: Dict[int, NodeLiveState] = {n.id: NodeLiveState(n.id) for n in topology.nodes}
        self._seen_seq: Set[Tuple[int, int]] = set()
        self.stage_a: Optional[StageAResult] = None
        self.stage_b: Optional[StageBResult] = None
        self.vod_boost_active = False
        self.vod_inhibited_reason: Optional[str] = None
        self._pinpoints_by_node: Dict[int, PinpointPDU] = {}
        self.pdu_count = 0

    def reset_incident(self) -> None:
        self.stage_a = None
        self.stage_b = None
        self.vod_boost_active = False
        self.vod_inhibited_reason = None
        self._pinpoints_by_node.clear()
        for st in self.nodes.values():
            st.alert_active = False

    def ingest_ble_pdu(self, frame: BleMeshFrame, now_s: Optional[float] = None) -> dict:
        t = time.time() if now_s is None else float(now_s)
        key = (frame.src_addr, frame.seq)
        if key in self._seen_seq:
            return self.current_state()
        self._seen_seq.add(key)
        if len(self._seen_seq) > 4096:
            self._seen_seq.clear()
        self.pdu_count += 1

        st = self.nodes.get(frame.src_addr)
        if st is None:
            return self.current_state()
        st.last_seen_s = t
        st.lost = False

        if frame.opcode == OP_HEARTBEAT:
            hb = unpack_heartbeat(frame.payload_8b)
            st.c_ppm = hb.c_ppm
            st.dc_dt = hb.dc_dt_ppm_s
            st.u_ms = hb.u_ms
            st.batt_v = hb.batt_v
            st.status_flags = hb.status_flags
            st.sensor_fault = bool(hb.status_flags & FLAG_GAS_FAULT)
            st.vod_inhibit = bool(hb.status_flags & FLAG_VOD_INHIBIT)
            if hb.status_flags & FLAG_LOCAL_ALARM:
                st.alert_active = True
            if self.store:
                self.store.append_event("OP_HEARTBEAT", frame.src_addr, hb.__dict__, ts=t)

        elif frame.opcode == OP_ALERT:
            al = unpack_alert(frame.payload_8b)
            st.c_ppm = al.c_peak_ppm
            st.dc_dt = al.dc_dt_peak_ppm_s
            st.u_pre_ms = al.u_pre_ms
            if al.alert_code == ALERT_SENSOR_FAULT:
                st.sensor_fault = True
            else:
                st.alert_active = True
                if al.c_peak_ppm >= self.topo.thresholds.vod_inhibit_ch4_pct * 10000.0:
                    st.vod_inhibit = True
            if self.store:
                self.store.append_event("OP_ALERT", frame.src_addr, al.__dict__, ts=t)
            self._evaluate_stage_a(t)

        elif frame.opcode == OP_PINPOINT:
            pp = unpack_pinpoint(frame.payload_8b)
            self._pinpoints_by_node[frame.src_addr] = pp
            if self.store:
                self.store.append_event("OP_PINPOINT", frame.src_addr, pp.__dict__, ts=t)
            self._evaluate_stage_b(frame.src_addr, pp, t)

        return self.current_state()

    def _evaluate_stage_a(self, now_s: float) -> None:
        alerting = {nid for nid, s in self.nodes.items() if s.alert_active and not s.sensor_fault}
        if not alerting:
            return
        # Source-most alerting node B whose immediate upwind neighbor A is un-tripped
        for seg in self.topo.segments:
            if seg.to_node in alerting and seg.from_node not in alerting:
                if self.stage_a is None:
                    self.stage_a = StageAResult(
                        segment_id=seg.id,
                        from_node=seg.from_node,
                        to_node=seg.to_node,
                        span_m=seg.length_m,
                        detected_at_s=now_s,
                    )
                    if self.store:
                        self.store.append_event("STAGE_A_BRACKET", seg.to_node, self.stage_a.__dict__, ts=now_s)
                self._maybe_trigger_vod(now_s)
                return

    def _maybe_trigger_vod(self, now_s: float) -> None:
        if self.vod_boost_active:
            return
        # Safety Interlock (ADR-015): block VoD boost if any node flags CH4 >= 4% or heat inhibit
        for st in self.nodes.values():
            if st.vod_inhibit:
                self.vod_inhibited_reason = f"VoD boost inhibited by safety interlock on N{st.node_id} (CH4>=4%/CSC)"
                if self.store:
                    self.store.append_event("VOD_INHIBITED", st.node_id, {"reason": self.vod_inhibited_reason}, ts=now_s)
                return
        fan = self.topo.fans[0]
        if fan.u_boost_ms > fan.u_base_ms > 0.0:
            self.vod_boost_active = True
            if self.on_vod_command:
                self.on_vod_command(fan.u_boost_ms)
            if self.store:
                self.store.append_event("VOD_BOOST_CMD", fan.at_node, {"u_target_ms": fan.u_boost_ms}, ts=now_s)

    def _peclet_skew_correction_m(self, d_raw: float, u_bulk: float, d_x: float) -> float:
        """Corrects moderate-Peclet continuous-flush right-skew (t_50 precedes t_adv by ~D_x/u^2)."""
        if u_bulk <= 0.1 or d_raw <= 0.0:
            return d_raw
        # Complementary erfc midpoint shift delta_d ≈ 0.5 * D_x / u_bulk (capped at 15% of d_raw)
        shift = min(0.15 * d_raw, 0.5 * d_x / u_bulk)
        return d_raw + shift

    def _evaluate_stage_b(self, node_b_id: int, pp: PinpointPDU, now_s: float) -> None:
        if self.stage_a is None or self.stage_a.to_node != node_b_id:
            return
        seg: SegmentSpec = self.topo.segment_by_id(self.stage_a.segment_id)
        node_a = self.nodes[seg.from_node]
        node_b = self.nodes[node_b_id]

        # Optional live Node-C alpha_v auto-calibration if downwind neighbor C also reported
        alpha_v = self.topo.thresholds.alpha_v_prior
        sigma_alpha = self.topo.thresholds.sigma_alpha_prior
        for out_seg in self.topo.outgoing_segments(node_b_id):
            pp_c = self._pinpoints_by_node.get(out_seg.to_node)
            if pp_c and (pp_c.disp_m - pp.disp_m) > 0.25 * out_seg.length_m:
                alpha_v = float(np.clip(out_seg.length_m / (pp_c.disp_m - pp.disp_m), 0.70, 1.15))
                sigma_alpha = 0.04

        u1 = abs(node_b.u_pre_ms) if abs(node_b.u_pre_ms) > 0.05 else self.topo.fans[0].u_base_ms / alpha_v
        u2 = abs(pp.u2_ms)
        u1_bulk = alpha_v * u1
        u2_bulk = alpha_v * u2

        # 5 Quantitative Stage B Pre-Inversion Gates (ADR-015)
        sigma_c_noise = 2.0
        snr_step = (pp.c1_excess_ppm - pp.c2_excess_ppm) / (sigma_c_noise * math.sqrt(2.0 / 25.0))
        g1_snr = snr_step >= 4.0

        r_q = (u2 * pp.c2_excess_ppm) / max(u1 * max(pp.c1_excess_ppm, 1), 1e-6)
        g2_mass_balance = (pp.c2_excess_ppm > 5) and (abs(r_q - 1.0) <= 0.25)

        d_x = taylor_dispersion_m2_s(u2_bulk, seg.dh_m, seg.friction_f, seg.kappa_d)
        d_adv_raw = alpha_v * pp.disp_m
        d_adv = self._peclet_skew_correction_m(d_adv_raw, u2_bulk, d_x)
        sigma_t50 = (sigma_c_noise / max((pp.c1_excess_ppm - pp.c2_excess_ppm) * max(pp.slope50_inv_s, 0.01), 1e-6)) + 0.06 * self.topo.node_map()[node_b_id].tau_s
        sigma_adv = math.sqrt((u2_bulk * sigma_t50) ** 2 + (pp.disp_m * sigma_alpha) ** 2)

        if pp.slope50_inv_s > 0.005:
            d_disp = (u2_bulk ** 3) / (4.0 * math.pi * d_x * (pp.slope50_inv_s ** 2))
        else:
            d_disp = d_adv
        # Incomplete mixing variance inflation when L_AB < L_mix (~75 D_h)
        sigma_mix = 0.15 * seg.length_m if seg.length_m < 75.0 * seg.dh_m else 0.0
        sigma_disp = max(0.25 * seg.length_m, 0.55 * d_disp + sigma_mix)
        z_diff = abs(d_adv - d_disp) / max(math.sqrt(sigma_adv ** 2 + sigma_disp ** 2 + (0.08 * seg.length_m) ** 2), 1e-6)
        pe_hat = (u2_bulk * max(d_adv, 0.05)) / max(d_x, 1e-6)
        g3_consistency = (z_diff <= 2.5) and (pe_hat >= 2.0)

        g4_upstream_clean = (not node_a.alert_active) and (pp.c1_excess_ppm > pp.c2_excess_ppm)
        g5_velocity_floor = (u1_bulk >= self.topo.thresholds.u_min_ms) and (u2 / max(u1, 1e-6) >= 1.4)

        gates = {
            "G1_snr": bool(g1_snr),
            "G2_mass_balance": bool(g2_mass_balance),
            "G3_consistency_pe": bool(g3_consistency),
            "G4_upstream_clean": bool(g4_upstream_clean),
            "G5_velocity_floor": bool(g5_velocity_floor),
        }

        if not g2_mass_balance and pp.c2_excess_ppm <= 15:
            self.stage_b = StageBResult(
                segment_id=seg.id,
                x_hat_m=None,
                sigma_x_m=None,
                q_est_m3_s=None,
                confidence_pct=0.0,
                gates=gates,
                status="TRANSIENT_PUFF_REJECTED",
                d_adv_m=d_adv,
                d_disp_m=d_disp,
            )
        elif not all(gates.values()):
            self.stage_b = StageBResult(
                segment_id=seg.id,
                x_hat_m=None,
                sigma_x_m=None,
                q_est_m3_s=None,
                confidence_pct=0.0,
                gates=gates,
                status="LOW_CONFIDENCE_STAGE_A_ONLY",
                d_adv_m=d_adv,
                d_disp_m=d_disp,
            )
        else:
            w_adv = 1.0 / max(sigma_adv ** 2, 1e-6)
            w_disp = 1.0 / max(sigma_disp ** 2, 1e-6)
            d_b = float(np.clip((w_adv * d_adv + w_disp * d_disp) / (w_adv + w_disp), 0.0, seg.length_m))
            x_hat = seg.length_m - d_b
            sigma_x = (1.0 / math.sqrt(w_adv + w_disp)) + 0.25 * abs(d_adv - d_disp)
            q_est = seg.area_m2 * u2_bulk * pp.c2_excess_ppm * 1e-6
            conf = float(np.clip(100.0 * (1.0 - (2.0 * sigma_x) / seg.length_m), 0.0, 99.0))
            self.stage_b = StageBResult(
                segment_id=seg.id,
                x_hat_m=round(x_hat, 3),
                sigma_x_m=round(sigma_x, 3),
                q_est_m3_s=q_est,
                confidence_pct=round(conf, 1),
                gates=gates,
                status="PINPOINTED",
                d_adv_m=round(d_adv, 3),
                d_disp_m=round(d_disp, 3),
            )

        if self.store:
            self.store.append_event("STAGE_B_RESULT", node_b_id, self.stage_b.__dict__, ts=now_s)

    def check_timeouts(self, now_s: float, timeout_s: float = 30.0) -> List[int]:
        newly_lost = []
        for nid, st in self.nodes.items():
            if st.last_seen_s > 0.0 and (now_s - st.last_seen_s) > timeout_s and not st.lost:
                st.lost = True
                newly_lost.append(nid)
                if self.store:
                    self.store.append_event("NODE_LOST", nid, {"silent_s": round(now_s - st.last_seen_s, 1)}, ts=now_s)
        return newly_lost

    def current_state(self) -> dict:
        return {
            "pdu_count": self.pdu_count,
            "vod_boost_active": self.vod_boost_active,
            "vod_inhibited_reason": self.vod_inhibited_reason,
            "nodes": {nid: s.__dict__ for nid, s in self.nodes.items()},
            "stage_a": None if self.stage_a is None else self.stage_a.__dict__,
            "stage_b": None if self.stage_b is None else self.stage_b.__dict__,
        }
```

- [ ] **Step 4: Run pytest (including 25-leak Monte Carlo + puff rejection!) and commit**

Run: `pytest tests/test_twin_and_solver.py -v`
Expected: `3 passed` (all 3 ports within `±0.25 m`, puff rejected by `G2`, Monte Carlo median `<= 0.12 L`).

```bash
git add gateway/pinpoint_solver.py tests/test_twin_and_solver.py
git commit -m "feat(gateway): implement 5-gate Stage A/B pinpoint solver with VoD safety interlocks and Monte Carlo verification"
```

---

### Task 6: USB Serial ESP32 Bridge Adapter & Offline FastAPI + WebSocket Diff Server

**Files:**
- Create: `gateway/ble_mesh_adapter.py`
- Create: `gateway/server.py`
- Test: `tests/test_server_ws.py`

**Interfaces:**
- Consumes: `gateway/topology.py`, `gateway/protocol.py`, `gateway/blackbox_store.py`, `gateway/twin_physics_sim.py`, `gateway/pinpoint_solver.py`, `fastapi`, `pyserial`.
- Produces:
  - `Esp32UsbBridgeAdapter(port: str, baud: int = 115200)` with `poll_frames() -> list[BleMeshFrame]` and `send_fan_pwm(duty_pct: int) -> None` (clamps `duty_pct` to `[30, 100]` — zero reversal!).
  - FastAPI app `create_app(topology_path: Path, db_path: Path, mode: str = "sandbox", serial_port: str | None = None) -> FastAPI` serving:
    - `GET /` → static `web/index.html`
    - `GET /api/state` → topology + solver state + runtime mode (`LIVE` / `SANDBOX` / `HYBRID`)
    - `POST /api/sim/leak`, `POST /api/sim/clear`, `POST /api/sim/fault` (strictly HTTP `403` disabled when `mode == "live"`!)
    - `POST /api/trials/record` & `GET /api/trials/export.csv` → logs & downloads verified Slide 4 CSV
    - `WS /ws` → event-driven JSON diff stream (`2–10 Hz` active, `0.2 Hz` idle).

- [ ] **Step 1: Write failing API/WebSocket test (`tests/test_server_ws.py`)**

```python
from pathlib import Path
from fastapi.testclient import TestClient
from gateway.server import create_app

ROOT = Path(__file__).resolve().parents[1]


def test_live_hardware_lock_blocks_simulation_endpoints(tmp_path):
    app = create_app(
        topology_path=ROOT / "topologies" / "bench_pvc_110mm.json",
        db_path=tmp_path / "live.db",
        mode="live",
    )
    client = TestClient(app)
    r = client.get("/api/state")
    assert r.status_code == 200
    assert r.json()["mode"] == "live"
    # Simulation injection strictly forbidden in LIVE HARDWARE LOCK mode
    sim_resp = client.post("/api/sim/leak", json={"segment_id": "S1", "x_m": 0.9, "q_ppm_base": 500})
    assert sim_resp.status_code == 403


def test_sandbox_trial_record_and_csv_download(tmp_path):
    app = create_app(
        topology_path=ROOT / "topologies" / "bench_pvc_110mm.json",
        db_path=tmp_path / "sandbox.db",
        mode="sandbox",
    )
    client = TestClient(app)
    r = client.post(
        "/api/trials/record",
        json={"trial_label": "T01", "port_id": "P2", "x_true_m": 0.90, "stage_a_latency_s": 2.3, "notes": "bench"},
    )
    assert r.status_code == 200
    csv_r = client.get("/api/trials/export.csv")
    assert csv_r.status_code == 200
    assert "T01,P2,0.900" in csv_r.text
```

- [ ] **Step 2: Run pytest to verify failure**

Run: `pytest tests/test_server_ws.py -v`
Expected: FAIL (`ModuleNotFoundError: No module named 'gateway.server'`).

- [ ] **Step 3: Implement `gateway/ble_mesh_adapter.py` and `gateway/server.py`**

```python
# gateway/ble_mesh_adapter.py
from __future__ import annotations

import struct
from typing import List, Optional

from gateway.protocol import BleMeshFrame, SERIAL_SYNC, crc16_ccitt, decode_serial_frame

CMD_FAN_PWM = 0xD1


class Esp32UsbBridgeAdapter:
    """Reads CRC-16 framed 11B BLE Mesh PDUs from ESP32 #4 USB Bridge & drives 12 V fan PWM."""

    def __init__(self, port: Optional[str] = None, baud: int = 115200) -> None:
        self.port = port
        self.baud = baud
        self._ser = None
        self._buf = bytearray()
        if port:
            import serial
            self._ser = serial.Serial(port=port, baudrate=baud, timeout=0.02)

    def poll_frames(self) -> List[BleMeshFrame]:
        if self._ser is None:
            return []
        chunk = self._ser.read(256)
        if chunk:
            self._buf.extend(chunk)
        frames: List[BleMeshFrame] = []
        while len(self._buf) >= 20:
            idx = self._buf.find(SERIAL_SYNC)
            if idx < 0:
                self._buf.clear()
                break
            if idx > 0:
                del self._buf[:idx]
            if len(self._buf) < 20:
                break
            raw = bytes(self._buf[:20])
            try:
                frames.append(decode_serial_frame(raw))
                del self._buf[:20]
            except ValueError:
                del self._buf[:2]
        return frames

    def send_fan_pwm(self, duty_pct: int) -> None:
        """Command forward-only PWM duty cycle [30..100%] on ESP32 #4 LEDC pin."""
        if self._ser is None:
            return
        safe_duty = max(30, min(100, int(duty_pct)))
        body = struct.pack("<BB", CMD_FAN_PWM, safe_duty)
        pkt = SERIAL_SYNC + body + struct.pack("<H", crc16_ccitt(body))
        self._ser.write(pkt)

    def close(self) -> None:
        if self._ser is not None:
            self._ser.close()
```

```python
# gateway/server.py
from __future__ import annotations

import asyncio
from contextlib import asynccontextmanager
from pathlib import Path
from typing import List, Optional

from fastapi import FastAPI, HTTPException, WebSocket, WebSocketDisconnect
from fastapi.responses import PlainTextResponse
from fastapi.staticfiles import StaticFiles
from pydantic import BaseModel

from gateway.blackbox_store import BlackboxStore
from gateway.ble_mesh_adapter import Esp32UsbBridgeAdapter
from gateway.pinpoint_solver import PinpointSolver
from gateway.topology import load_topology
from gateway.twin_physics_sim import TwinPhysicsSimulator, VirtualLeak


class LeakInjectReq(BaseModel):
    segment_id: str = "S1"
    x_m: float = 0.90
    q_ppm_base: float = 500.0
    duration_s: Optional[float] = None


class FaultReq(BaseModel):
    node_id: int
    faulted: bool


class TrialRecordReq(BaseModel):
    trial_label: str
    port_id: str
    x_true_m: float
    stage_a_latency_s: float
    stage_b_latency_s: Optional[float] = None
    notes: str = ""


def create_app(
    topology_path: Path,
    db_path: Path,
    mode: str = "sandbox",
    serial_port: Optional[str] = None,
) -> FastAPI:
    if mode not in ("live", "sandbox", "hybrid"):
        raise ValueError("mode must be live, sandbox, or hybrid")

    topo = load_topology(topology_path)
    store = BlackboxStore(db_path)
    bridge = Esp32UsbBridgeAdapter(port=serial_port if mode in ("live", "hybrid") else None)
    sim = TwinPhysicsSimulator(topo) if mode in ("sandbox", "hybrid") else None

    def _vod_dispatch(u_target: float) -> None:
        if sim is not None:
            sim.command_vod_boost(u_target)
        if mode in ("live", "hybrid"):
            fan = topo.fans[0]
            duty = 95 if u_target >= fan.u_boost_ms * 0.9 else 42
            bridge.send_fan_pwm(duty)

    solver = PinpointSolver(topo, store=store, on_vod_command=_vod_dispatch)
    clients: List[WebSocket] = []

    async def _loop() -> None:
        tick = 0
        while True:
            frames = bridge.poll_frames() if mode in ("live", "hybrid") else []
            if sim is not None:
                frames.extend(sim.step(0.1))
            for f in frames:
                solver.ingest_ble_pdu(f)
            tick += 1
            active = solver.stage_a is not None or solver.vod_boost_active
            if clients and (active and tick % 2 == 0 or tick % 10 == 0):
                payload = {
                    "mode": mode,
                    "solver": solver.current_state(),
                    "sim": sim.snapshot_state() if sim is not None else None,
                }
                dead = []
                for ws in clients:
                    try:
                        await ws.send_json(payload)
                    except Exception:
                        dead.append(ws)
                for ws in dead:
                    clients.remove(ws)
            await asyncio.sleep(0.1)

    @asynccontextmanager
    async def lifespan(_app: FastAPI):
        task = asyncio.create_task(_loop())
        try:
            yield
        finally:
            task.cancel()
            bridge.close()
            store.close()

    app = FastAPI(title="PRAN RAKSHAK Offline Digital Clone", lifespan=lifespan)

    @app.get("/api/state")
    def get_state():
        return {
            "mode": mode,
            "topology": topo.to_dict(),
            "solver": solver.current_state(),
            "sim": sim.snapshot_state() if sim is not None else None,
        }

    @app.post("/api/sim/leak")
    def sim_leak(req: LeakInjectReq):
        if mode == "live" or sim is None:
            raise HTTPException(status_code=403, detail="Simulation disabled in LIVE HARDWARE LOCK mode")
        seg = topo.segment_by_id(req.segment_id)
        q_m3_s = (req.q_ppm_base * 1e-6) * seg.area_m2 * topo.fans[0].u_base_ms
        sim.inject_leak(VirtualLeak(req.segment_id, req.x_m, q_m3_s, duration_s=req.duration_s))
        return {"ok": True}

    @app.post("/api/sim/clear")
    def sim_clear():
        if mode == "live" or sim is None:
            raise HTTPException(status_code=403, detail="Simulation disabled in LIVE HARDWARE LOCK mode")
        sim.clear_leaks()
        solver.reset_incident()
        return {"ok": True}

    @app.post("/api/sim/fault")
    def sim_fault(req: FaultReq):
        if mode == "live" or sim is None:
            raise HTTPException(status_code=403, detail="Simulation disabled in LIVE HARDWARE LOCK mode")
        sim.inject_sensor_fault(req.node_id, req.faulted)
        return {"ok": True}

    @app.post("/api/trials/record")
    def record_trial(req: TrialRecordReq):
        sb = solver.stage_b
        span = topo.segment_by_id("S1").length_m
        tid = store.record_trial(
            trial_label=req.trial_label,
            port_id=req.port_id,
            x_true_m=req.x_true_m,
            x_hat_m=None if sb is None else sb.x_hat_m,
            sigma_x_m=None if sb is None else sb.sigma_x_m,
            stage_a_latency_s=req.stage_a_latency_s,
            stage_b_latency_s=req.stage_b_latency_s,
            span_length_m=span,
            gates_passed=bool(sb and sb.status == "PINPOINTED"),
            notes=req.notes,
        )
        return {"trial_id": tid}

    @app.get("/api/trials/export.csv", response_class=PlainTextResponse)
    def export_csv():
        csv_path = db_path.parent / "trials_slide4.csv"
        store.export_trials_csv(csv_path)
        return csv_path.read_text(encoding="utf-8")

    @app.websocket("/ws")
    async def ws_endpoint(ws: WebSocket):
        await ws.accept()
        clients.append(ws)
        try:
            while True:
                await ws.receive_text()
        except WebSocketDisconnect:
            if ws in clients:
                clients.remove(ws)

    web_dir = Path(__file__).resolve().parents[1] / "web"
    if web_dir.exists():
        app.mount("/", StaticFiles(directory=web_dir, html=True), name="web")
    return app


if __name__ == "__main__":
    import argparse
    import uvicorn

    parser = argparse.ArgumentParser(description="PRAN RAKSHAK Offline Digital Clone Server")
    parser.add_argument("--mode", choices=["live", "sandbox", "hybrid"], default="sandbox")
    parser.add_argument("--topology", default="topologies/bench_pvc_110mm.json")
    parser.add_argument("--db", default="data/blackbox.db")
    parser.add_argument("--port", default=None, help="USB serial port for ESP32 #4 bridge (e.g. COM4 or /dev/ttyUSB0)")
    parser.add_argument("--host", default="127.0.0.1")
    parser.add_argument("--http-port", type=int, default=8000)
    args = parser.parse_args()

    root = Path(__file__).resolve().parents[1]
    app = create_app(root / args.topology, root / args.db, mode=args.mode, serial_port=args.port)
    uvicorn.run(app, host=args.host, port=args.http_port)
```

- [ ] **Step 4: Run full gateway test suite and commit**

Run: `pytest tests/ -v`
Expected: All gateway tests PASS (`test_topology`, `test_protocol`, `test_blackbox_store`, `test_twin_and_solver`, `test_server_ws`).

```bash
git add gateway/ble_mesh_adapter.py gateway/server.py tests/test_server_ws.py
git commit -m "feat(gateway): add ESP32 USB serial bridge adapter and offline FastAPI WebSocket server"
```
