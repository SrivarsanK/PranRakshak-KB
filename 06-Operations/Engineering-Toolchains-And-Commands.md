---
type: operations
project: "PranRakshak"
section: "06-Operations"
sectionId: "SEC-07"
status: active
updatedAt: "2026-12-09T23:12:00+05:30"
tags:
  - operations
  - runbook
  - kicad
  - fea
  - cli
  - project/pranrakshak
  - sec-07
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[06-Operations/_MOC|← Back to 06 Operations]] · [[07-Archive/_MOC|07 Archive →]]

# Engineering Toolchains, Verification Commands & Vault Sync

All commands below assume working directory `C:\Users\Srivarsan\Desktop\PranRakshak`.

---

## 0. Phase 3 Gateway, Digital Clone Portal & Native C11 Firmware Verification

### Install & Run Full 43-Test Verification Suite
```powershell
python -m pip install -e ".[dev]"
python -m pytest tests/ -v
```
- Verifies `gateway/` (topology, `11B` BLE codec, SHA-256 SQLite blackbox + ops tables, `analytics.py`, 25-leak Monte Carlo Stage A/B MAP solver, LIVE HTTP `403` lock), `web/` (`<150 KB` raw Windows CRLF bundle + `0` external URLs), and native C11 `firmware/common/edge_dsp.c` compiled via MSVC `/std:c11 /W4 /WX` with bit-parity checks against `gateway/protocol.py`.

### Launch Offline Sandbox Digital Clone (5-Page Graphite Specialist Portal)
```powershell
python -m gateway.server --mode sandbox --topology topologies/bench_pvc_110mm.json --host 127.0.0.1 --http-port 8000
```
- Open `http://127.0.0.1:8000` (works 100% offline). Navigation keys: `1`–`5` (`Overview`, `Sensors`, `Health`, `Forecast`, `Logs`), `T` (Light/Dark theme), click any wall node on Tunnel Map to jump straight to `Sensors`.

### Launch `LIVE BLE HARDWARE LOCK` Mode (Physical Bench Rig)
```powershell
python -m gateway.server --mode live --port COM4 --topology topologies/bench_pvc_110mm.json --host 127.0.0.1 --http-port 8000
```
- Enforces `HTTP 403` on all `/api/sim/*` routes and hides the `Demo tools` drawer for physical `(no simulations!)` bench proof.

---

## 1. KiCad 10 Hardware Verification (`phase-2/hardware/`, `kicad-cli` 10.0.7)

### Four-Sheet Schematic ERC (`phase-2/hardware/kicad/`)
Keep all 4 `.kicad_sch` files, `PRAN_RAKSHAK.kicad_pro`, `PRAN.kicad_sym`, and `sym-lib-table` in the same folder (`${KIPRJMOD}` relative paths).
```powershell
kicad-cli sch erc --format json --severity-all --exit-code-violations --output ERC-review.json phase-2/hardware/kicad/PRAN_RAKSHAK.kicad_sch
```
- Expected on Rev A: returns **nonzero** (`0` errors, `68` `footprint_filter` warnings, `0` exclusions).

### Standalone PCB Carrier DRC (`phase-2/hardware/pcb/`)
Runs DRC with in-memory zone refill (does **not** mutate `PRAN_RAKSHAK_RevA.kicad_pcb`):
```powershell
kicad-cli pcb drc --format json --severity-all --all-track-errors --refill-zones --exit-code-violations --output DRC-review.json phase-2/hardware/pcb/PRAN_RAKSHAK_RevA.kicad_pcb
```
- Expected on Rev A: returns **nonzero** (`61` rule violations = `5` errors + `56` warnings, plus `33` unconnected items; `5` default checks ignored).

### Export Native PCB Layer SVG
```powershell
kicad-cli pcb export svg --layers "F.Cu,B.Cu,F.SilkS,Edge.Cuts" --output PCB_Layers_review.svg phase-2/hardware/pcb/PRAN_RAKSHAK_RevA.kicad_pcb
```

---

## 2. Preliminary Lid FEA Pipeline (`phase-2/simulation/lid-pressure/`)

### Setup Isolated Environment
```powershell
python -m venv .venv-fea
.venv-fea\Scripts\python.exe -m pip install -r phase-2/simulation/lid-pressure/requirements.txt
```
Pinned dependencies (`phase-2/simulation/lid-pressure/requirements.txt`): `gmsh==4.15.2`, `scikit-fem==12.0.2`, `numpy==2.5.4`, `scipy==1.18.1`, `matplotlib==3.11.2`, `meshio==5.3.5`.

### Execution Modes
```powershell
# 1. Verify solver only against analytical unit-cube uniaxial tension benchmark
.venv-fea\Scripts\python.exe phase-2/simulation/lid-pressure/run_study.py --verify-only

# 2. Rebuild PNG/SVG figures and Report.html from already-solved .npz data
.venv-fea\Scripts\python.exe phase-2/simulation/lid-pressure/run_study.py --plots-only

# 3. Full solve (edits study.json -> extracts lid from VKA2026.step -> meshes -> solves -> updates results & report)
.venv-fea\Scripts\python.exe phase-2/simulation/lid-pressure/run_study.py

# 4. Inspect STEP body geometry / repackage downloadable study ZIP
.venv-fea\Scripts\python.exe phase-2/simulation/lid-pressure/inspect_geometry.py
.venv-fea\Scripts\python.exe phase-2/simulation/lid-pressure/package_study.py
```
- **Visual inspection:** Open `phase-2/simulation/lid-pressure/Report.html` in browser, `results/meshes/mesh_04.msh` in **Gmsh**, or `results/mesh_04.vtu` in **ParaView** / VTK viewer.

---

## 3. Archived Stage 2 README Visual Asset Generator
Regenerates the 14 Stage 2 programmatic SVGs (`phase-2/assets/readme/`) using Python 3 stdlib only:
```powershell
python phase-2/assets/readme/generate.py
```
Palette tokens: Navy `#0b1728`, Teal `#55dacb`, Safety Amber `#f4c66a`, Off-White `#f2f7fc`. (Does not modify `phase-2/assets/pran-rakshak-banner.png` or scientific FEA plots.)

---

## 4. Git Byte-Preservation Rules (`.gitattributes`)
Never remove `.gitattributes` entries when modifying CAD, KiCad, or simulation files:
- `*.step -text` / `*.pdf binary` — prevents CRLF/LF mutation of `phase-2/cad/VKA2026.step` (SHA-256 checked by FEA script!).
- `phase-2/hardware/kicad/** -text whitespace=cr-at-eol` & `phase-2/hardware/pcb/** -text whitespace=cr-at-eol` — preserves native KiCad archive consistency.
- `phase-2/simulation/** -text whitespace=cr-at-eol` — preserves SHA-256 hashes tracked in `phase-2/simulation/lid-pressure/manifest.json`.

---

## 5. Knowledge OS Vault & NotebookLM Operations

- **Vault Path:** `C:\Users\Srivarsan\Documents\Obsidian Vault\Projects\PranRakshak`
- **Registry:** `C:\Users\Srivarsan\Documents\Obsidian Vault\_system\projects.json`
- **Status Check:** `ctx status`
- **Open Hub in Obsidian:** `ctx open`
- **Quick Session Note:** `ctx note "Decided Rev B power architecture..."`
- **Link & Sync NotebookLM (when ready):**
  ```powershell
  nlm login
  ctx sync --all
  ```
- **Run Cited Deep Research:**
  ```powershell
  ctx research "<topic>"
  ```
