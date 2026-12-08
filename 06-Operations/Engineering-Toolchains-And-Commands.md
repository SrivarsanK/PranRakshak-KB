---
type: operations
project: "PranRakshak"
section: "06-Operations"
sectionId: "SEC-07"
status: active
updatedAt: "2026-12-08T20:36:00+05:30"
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

## 1. KiCad 10 Hardware Verification (`kicad-cli` 10.0.7)

### Four-Sheet Schematic ERC (`hardware/kicad/`)
Keep all 4 `.kicad_sch` files, `PRAN_RAKSHAK.kicad_pro`, `PRAN.kicad_sym`, and `sym-lib-table` in the same folder (`${KIPRJMOD}` relative paths).
```powershell
kicad-cli sch erc --format json --severity-all --exit-code-violations --output ERC-review.json hardware/kicad/PRAN_RAKSHAK.kicad_sch
```
- Expected on Rev A: returns **nonzero** (`0` errors, `68` `footprint_filter` warnings, `0` exclusions).

### Standalone PCB Carrier DRC (`hardware/pcb/`)
Runs DRC with in-memory zone refill (does **not** mutate `PRAN_RAKSHAK_RevA.kicad_pcb`):
```powershell
kicad-cli pcb drc --format json --severity-all --all-track-errors --refill-zones --exit-code-violations --output DRC-review.json hardware/pcb/PRAN_RAKSHAK_RevA.kicad_pcb
```
- Expected on Rev A: returns **nonzero** (`61` rule violations = `5` errors + `56` warnings, plus `33` unconnected items; `5` default checks ignored).

### Export Native PCB Layer SVG
```powershell
kicad-cli pcb export svg --layers "F.Cu,B.Cu,F.SilkS,Edge.Cuts" --output PCB_Layers_review.svg hardware/pcb/PRAN_RAKSHAK_RevA.kicad_pcb
```

---

## 2. Preliminary Lid FEA Pipeline (Python 3.12 · Gmsh 4.15.2 · scikit-fem 12.0.2)

### Setup Isolated Environment
```powershell
python -m venv .venv-fea
.venv-fea\Scripts\python.exe -m pip install -r simulation/lid-pressure/requirements.txt
```
Pinned dependencies (`simulation/lid-pressure/requirements.txt`): `gmsh==4.15.2`, `scikit-fem==12.0.2`, `numpy==2.5.4`, `scipy==1.18.1`, `matplotlib==3.11.2`, `meshio==5.3.5`.

### Execution Modes
```powershell
# 1. Verify solver only against analytical unit-cube uniaxial tension benchmark
.venv-fea\Scripts\python.exe simulation/lid-pressure/run_study.py --verify-only

# 2. Rebuild PNG/SVG figures and Report.html from already-solved .npz data
.venv-fea\Scripts\python.exe simulation/lid-pressure/run_study.py --plots-only

# 3. Full solve (edits study.json -> extracts lid from VKA2026.step -> meshes -> solves -> updates results & report)
.venv-fea\Scripts\python.exe simulation/lid-pressure/run_study.py

# 4. Inspect STEP body geometry / repackage downloadable study ZIP
.venv-fea\Scripts\python.exe simulation/lid-pressure/inspect_geometry.py
.venv-fea\Scripts\python.exe simulation/lid-pressure/package_study.py
```
- **Visual inspection:** Open `simulation/lid-pressure/Report.html` in browser, `results/meshes/mesh_04.msh` in **Gmsh**, or `results/mesh_04.vtu` in **ParaView** / VTK viewer.

---

## 3. README Visual Asset Generator
Regenerates the 14 programmatic SVGs (`hero.svg`, `badges.svg`, `architecture.svg`, `evidence-strip.svg`, plus 10 line icons) using Python 3 stdlib only:
```powershell
python assets/readme/generate.py
```
Palette tokens: Navy `#0b1728`, Teal `#55dacb`, Safety Amber `#f4c66a`, Off-White `#f2f7fc`. (Does not modify `assets/pran-rakshak-banner.png` or scientific FEA plots.)

---

## 4. Git Byte-Preservation Rules (`.gitattributes`)
Never remove `.gitattributes` entries when modifying CAD, KiCad, or simulation files:
- `*.step -text` / `*.pdf binary` — prevents CRLF/LF mutation of `VKA2026.step` (SHA-256 checked by FEA script!).
- `hardware/kicad/** -text whitespace=cr-at-eol` & `hardware/pcb/** -text whitespace=cr-at-eol` — preserves native KiCad archive consistency.
- `simulation/** -text whitespace=cr-at-eol` — preserves SHA-256 hashes tracked in `simulation/lid-pressure/manifest.json`.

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
