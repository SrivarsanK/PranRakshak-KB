---
type: track-record
project: "PranRakshak"
section: "02-Track-Record"
sectionId: "SEC-02"
status: active
updatedAt: "2026-12-08T20:34:00+05:30"
tags:
  - track-record
  - git-history
  - milestones
  - project/pranrakshak
  - sec-02
---

> [!info] Navigation · **PranRakshak Knowledge Hub**
> [[INDEX|🏠 Home]] · [[02-Track-Record/_MOC|← Back to 02 Track Record]] · [[DECISIONS|⚖️ Decisions →]]

# Commit & Milestone Ledger

Complete chronological record of `SrivarsanK/PranRakshak` (`main` branch, 11 commits from initial creation on `2026-10-25`).

## Chronological Commit History (`main`)

| # | Commit | Timestamp (`+05:30`) | Summary | Key Deliverables Added / Modified |
|---|---|---|---|---|
| 1 | `16db822` | `2026-10-25 19:45` | Initial commit | Seed `README.md` |
| 2 | `54ea6ce` | `2026-10-25 20:03` | Document Pran Rakshak design and publish CAD submission assets | Full initial `README.md`, `cad/VKA2026.step`, `cad/README.md`, 3 CAD JPEGs, `docs/stage-2-submission.pdf` (26 pp), `docs/design-notes.md`, `.gitignore` |
| 3 | `fc7e1da` | `2026-10-25 20:04` | Preserve original STEP bytes across Git line-ending conversion | Added `.gitattributes` (`*.step -text`, `*.pdf binary`) to guarantee byte-exact STEP hash |
| 4 | `bebab5f` | `2026-10-25 20:15` | Redesign README banner from Stage 2 mining safety concept | Generated `assets/pran-rakshak-banner.png` (`2400×800` editorial concept cover), documented exact prompt & design constraints in `docs/banner-design.md`, removed initial SVG banner |
| 5 | `4fe64b5` | `2026-10-25 21:06` | Publish editable KiCad node design and update project documentation | Full 4-sheet KiCad 10 schematic (`hardware/kicad/`), `PRAN.kicad_sym`, `BOM.csv`, `Short_BOM.md`, `Design_Notes.md`, `ERC_Report.json`, `Verification.md`, `PRAN_RAKSHAK.net`, `Schematic_Review.pdf`, `PRAN_RAKSHAK_KiCad.zip`, `assets/schematic/esp32-c3-overview.png` |
| 6 | `e106a6b` | `2026-10-25 21:07` | Recognize preserved KiCad CRLF files in whitespace checks | Updated `.gitattributes` (`hardware/kicad/** -text whitespace=cr-at-eol`) |
| 7 | `ad898c6` | `2026-10-25 21:48` | Publish PCB carrier draft and document native DRC findings | Standalone 52 × 88 mm carrier (`hardware/pcb/`), `PRAN_RAKSHAK_RevA.kicad_pcb`, `build_pran_pcb.py`, BOM, Net Mapping, routing status, `PRAN_RAKSHAK_KiCad_RevA_Design_Package.zip`, native KiCad 10.0.7 `review/DRC_Report.json` + `PCB_Layers.svg`, `assets/pcb/pcb-overview.png` |
| 8 | `2326a01` | `2026-10-25 22:16` | Add preliminary lid FEA with solved mesh convergence and raw results | Full Gmsh + scikit-fem FEA study (`simulation/lid-pressure/`): `run_study.py`, `build_report.py`, `study.json`, 4 meshes (`.msh`, `.vtu`, `.npz`, logs), plots (PNG/SVG), `Report.html`, `manifest.json`, `PranRakshak_Preliminary_Lid_FEA.zip` |
| 9 | `1421a6d` | `2026-10-25 23:37` | Curate Vishwakarma Stage 2 README with original SVG visuals | Added `docs/stage-2-submission-updated.pdf` (29 pp), `docs/preliminary-lid-fea.pdf`, `assets/readme/generate.py` + 14 original SVGs, updated `docs/design-notes.md` |
| 10 | `07c0824` | `2026-10-25 23:53` | Restore 8th commit README structure with new SVG hero | Restored comprehensive technical README layout while keeping SVG visual assets |
| 11 | `aa3cd49` | `2026-10-25 23:56` | Swap hero SVG for original PNG banner, keep SVG section icons | Final `HEAD`: displays `assets/pran-rakshak-banner.png` at top of README |

---

## External Provenance Folders (Recorded in Stage 2 Submission PDF)

From `docs/stage-2-submission-updated.pdf` (pp. 13, 16–19):
- **GitHub Repository:** `https://github.com/SrivarsanK/PranRakshak`
- **KiCad Schematics Drive Folder:** `https://drive.google.com/drive/folders/15X_x7dBfrwkh-Dxh-tOKbknpaBImvr9N?usp=sharing`
- **KiCad PCB Drive Folder:** `https://drive.google.com/drive/folders/14xDrxjfyS91qGC_mshUwT2NkXfo6L4GV?usp=sharing`
- **AutoCAD / CAD Drive Folder:** `https://drive.google.com/drive/folders/1SFh4BCX0wZwIrOmNC6qaMer0btrjspzQ?usp=sharing`
- **PCB Draft Source Chat Reference:** `https://chatgpt.com/share/6ade29ec-7dcc-83ee-a8ff-30b51f544990` ("Explain KiCad EDA Layout")

## Repository Integrity Invariants (`.gitattributes` & `.gitignore`)
- `*.step -text` and `*.pdf binary` ensure STEP and PDF checksums stay byte-exact across Windows/Linux clones.
- `hardware/kicad/**`, `hardware/pcb/**`, and `simulation/**` use `-text whitespace=cr-at-eol` (with `-whitespace` on exported SVGs and numerical results) so SHA-256 digests in `simulation/lid-pressure/manifest.json` and KiCad archives remain verifiable.
- `.gitignore` excludes `/tmp/`, KiCad lock/recovery files (`*.kicad_prl`, `*.lck`, `_autosave-*.kicad_sch`, `**/*-backups/`), and Python FEA virtualenvs (`.venv-fea/`, `__pycache__/`).
