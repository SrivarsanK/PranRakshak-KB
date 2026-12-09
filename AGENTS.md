# AGENTS.md — AI Agent Operating & Parsing Guide (`PranRakshak-KB`)

> **Scope:** Authoritative machine-navigation manual for **any AI agent** (Antigravity, Codex, Claude Code, Cursor, Windsurf, Gemini CLI, GitHub Copilot, or custom RAG/orchestrator pipelines) reading, querying, or updating the **PRAN RAKSHAK** Obsidian Knowledge Base (`PranRakshak-KB`).  
> **Human / Teammate Setup Guide:** See [`README.md`](./README.md).

---

## 1. Project Identity & Dual-Repository Architecture

- **Project:** **PRAN RAKSHAK** — Vishwakarma Awards 2026–27 (Stage 2 → Stage 3, Theme 5: Sustainable Mining), **Team Codemium (`VK26-IITH-SM-0275`)**.
- **Core Technical Concept:** Offline underground mine & industrial-corridor gas-leak pinpointing platform using:
  1. **Stage A (`<5 s` Fail-Safe Local Alarm):** Dense fixed **ESP32-C3 BLE Mesh** nodes (`L ≤ 25 m`) trigger local audio/visual alarms on concentration or slope surges and bracket the leak to `[Node A, Node B]`.
  2. **Stage B (Active Unidirectional VoD Pinpointing):** Safe **upward-only** airflow step (`u1 → u2 > u1`, NEVER reverse flow), `10 Hz` Savitzky–Golay + first-order sensor lag deconvolution (`τ_s = T_90 / ln(10)`), on-node displacement integral (`∫ u dt`), `11-byte` unsegmented BLE Mesh vendor PDU (`3 B` opcode + `8 B` payload), and **offline `<4.5 W` Raspberry Pi 4** 1D-FVM forward MAP inversion + `5` confidence gates + `2D Schematic ↔ 2.5D Isometric` Graph Digital Clone.
- **Two Repositories (Do Not Conflate):**
  - **Knowledge Base (this repo):** `PranRakshak-KB` (`https://github.com/SrivarsanK/PranRakshak-KB`) — specs, ADRs, roadmap, `57` PDFs, `184` scraped articles, `D1`–`D7` dossiers, session logs.
  - **Code & Hardware Repo:** `PranRakshak` (`https://github.com/SrivarsanK/PranRakshak`) — Stage 2 KiCad 10 schematic, standalone PCB draft, `VKA2026.step` CAD, Gmsh/scikit-fem lid FEA, and future Stage 3 firmware/digital-clone code.

---

## 2. Token-Budgeted Reading Order (Mandatory Boot Sequence)

**NEVER dump `04-Research/papers/` (`225 MB`) or `04-Research/web-corpus/articles/` (`209,617` words) wholesale into context.** Follow this 3-tier hierarchy:

### Tier 0 — Mandatory Context Load (~5K tokens, read FIRST every session)
1. `STATE.md` — Current live status, git HEADs, recent changes, immediate next steps.
2. `INDEX.md` — Master Control Hub and **Honest Evidence Maturity Matrix** (what exists in code/hardware vs. spec-only).
3. `DECISIONS.md` — Settled Architecture Decision Records (`ADR-001`–`ADR-015`). Pay special attention to `ADR-002` (evidence honesty) and `ADR-011`–`ADR-015` (Stage 3 calibrated architecture).

### Tier 1 — Task-Routed Deep Context (read ONLY the notes matching the task)

| If the task involves... | Read these exact files |
|---|---|
| **Any citation, source URL, PDF path, or quick finding lookup** | `04-Research/Master-Source-And-Findings-Index.md` |
| **Empirical parameter audit & Before-vs-After spec calibration** | `04-Research/Deep-Research-Empirical-Synthesis-And-Audit.md` |
| **BLE Mesh, ESP32-C3 hardware, sensors, Pitot/Venturi, Stage A/B math** | `01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec.md`, `04-Research/extractions/D4-BLE-Mesh-And-Tunnel-RF-Propagation.md`, `04-Research/extractions/D5-Gas-Sensors-MEMS-Pitot-And-Intrinsic-Safety.md` |
| **Raspberry Pi 4 Digital Clone, 1D-FVM simulator, 2D/2.5D UI, VoD ODE** | `01-Architecture/Mine-Digital-Clone-And-Simulator-Spec.md`, `04-Research/extractions/D3-Mine-VoD-Methane-And-Lab-Rigs.md`, `04-Research/extractions/D7-Global-Disasters-Reversal-And-Digital-Twins.md` |
| **Advection-dispersion physics, `κ_D`, friction `f_D`, `L_mix`, inverse STE** | `04-Research/Literature-Review-Gas-Leak-Localization.md`, `04-Research/extractions/D1-Dispersion-Friction-And-Mixing.md`, `04-Research/extractions/D2-Inverse-Gas-STE-And-Localization.md` |
| **Indian mines/tunnels/factories (Telangana, TN, DGMS, SCCL, CIMFR)** | `04-Research/Indian-Gas-And-Mine-Accident-Case-Studies.md`, `04-Research/extractions/D6-Indian-Mine-Tunnel-And-Industrial-Forensics.md` |
| **Global disasters (Pike River, UBB, Soma, Karadon, Tabas, reversal)** | `04-Research/extractions/D7-Global-Disasters-Reversal-And-Digital-Twins.md` |
| **Problem motivation, target audience, feasibility (~80% vs ~20%)** | `04-Research/First-Principles-Deep-Whys.md`, `04-Research/Audience-Feasibility-And-Gap-Analysis.md` |
| **Stage 3 submission PPT, demo video, blockers, build plan** | `03-Roadmap/Stage-3-PPT-And-Video-Submission-Blueprint.md`, `03-Roadmap/Stage-3-Fabrication-And-Validation-Plan.md`, `03-Roadmap/Open-Engineering-Blockers.md` |
| **Stage 2 KiCad ERC/DRC, CAD/FEA, verification commands** | `01-Architecture/Hardware-Schematic-RevA.md`, `01-Architecture/PCB-Carrier-Draft.md`, `01-Architecture/Mechanical-CAD-And-FEA.md`, `06-Operations/Engineering-Toolchains-And-Commands.md` |

### Tier 2 — Targeted Raw Evidence Retrieval (JSON-first, never bulk-read)
Only open raw files in `04-Research/papers/*.pdf` or `04-Research/web-corpus/articles/*.md` when you need a verbatim quote, figure check, or table not already extracted in `04-Research/extractions/D1`–`D7`:
1. Filter `04-Research/papers/manifest.json` or `04-Research/web-corpus/web_manifest.json` with Python/jq to pinpoint the exact `1–3` target files.
2. For PDFs, extract only matching pages using `pymupdf` (`fitz`) — never stream a 404-page PDF (`CS_Pike_River_Royal_Commission_Vol2_2012.pdf`) raw into context.
3. For web articles, search `04-Research/web-corpus/articles/` with regex/grep before opening specific `.md` files.

---

## 3. How to Parse This Vault Programmatically

### 3.1 Section Taxonomy & YAML Frontmatter Schema
Every authored note (outside raw scraped articles) begins with YAML frontmatter:
```yaml
---
type: research | architecture | roadmap | track-record | operations | moc | project-index | state | decisions | session
project: "PranRakshak"
section: "04-Research"        # 00-Home | 01-Architecture | 02-Track-Record | 03-Roadmap | 04-Research | 05-Sessions | 06-Operations | 07-Archive
sectionId: "SEC-05"           # SEC-00..SEC-08
status: active
updatedAt: "YYYY-MM-DDTHH:MM:SS+05:30"
tags: [...]
---
```
Every numbered folder (`01-Architecture/` through `07-Archive/`) has a Map of Content (`_MOC.md`) listing all notes inside it.

### 3.2 Obsidian Wikilink Resolution Rules
When parsing Markdown links in this repository:
- **Path style:** Vault-root-relative (e.g., `[[04-Research/extractions/D1-Dispersion-Friction-And-Mixing]]`).
- **Extensions:** Markdown notes omit `.md` (`[[STATE]]`, `[[04-Research/_MOC]]`); non-Markdown binaries include their extension (`[[04-Research/papers/B1_Niubo_2025.pdf]]`, `![[01-Architecture/assets/pran-rakshak-banner.png]]`).
- **Aliased links inside GFM tables:** Pipes are escaped as `\|` (`[[target\|Display Label]]`). Strip `\\?\|.*$` before resolving the file path.
- **In-note heading anchors:** Start with `#` (e.g., `[[#1. Peer-Reviewed Research Papers (33 PDFs)\|Section 1 ↓]]`).
- **Cross-file heading anchors:** Split on `#` first (`file_part, heading = target.split("#", 1)`).

### 3.3 Machine-Readable Manifest Schemas

#### A. `04-Research/papers/manifest.json` (`57` verified PDFs)
- **Top-level keys:** `generated_at`, `count` (`57`), `buckets`, `papers` (array of 57 objects).
- **Per-paper keys:** `file`, `bucket`, `bucket_name`, `title`, `authors`, `year`, `venue`, `doi`, `cites`, `source_url`, `pages`, `size_bytes`, `chars`, `score`, `matched_must`, `matched_domain`, `matched_quant`.
- **Important caveats:**
  - `4` entries use non-`10.*` synthetic IDs in `doi` (`vtech:2011_bowling`, `msha:ubb_2010`, `nzgov:pikeriver_vol1_2012`, `nzgov:pikeriver_vol2_2012`) — use `source_url` directly instead of prepending `https://doi.org/`.
  - `B5_Bowling_2011.pdf` contains E. C. Jong's Dec 2013 Virginia Tech PhD dissertation (`192 pp.`, NIOSH `200-2009-31933`).

#### B. `04-Research/web-corpus/web_manifest.json` (`184` full-text `.md` articles)
- **Top-level keys:** `generated_at`, `scraped_count` (`184`), `total_words` (`209617`), `total_links_collected` (`217`), `track_counts`, `track_words`, `skip_reason_counts`, `articles` (array of 184 objects).
- **Per-article keys:** `file`, `track`, `track_prefix`, `title`, `url`, `domain`, `published`, `words`, `keywords`, `extlinks_count`, `scraped_at`.
- **File location:** `04-Research/web-corpus/articles/<file>`.

#### C. `04-Research/web-corpus/news_feed_links.json` (`217` harvested feed URLs)
- **Top-level keys:** `generated_at`, `count` (`217`), `links` (array of 217 objects).
- **Per-link keys:** `track`, `prefix`, `query`, `title`, `url`, `norm_url`, `source`, `published`, `snippet`, `channel`, `scraped`, `scraped_file`, `skip_reason`.
- **Deduplication accounting:** `162` scraped RSS links + `22` `W7` Wikipedia dossiers = `184` full-text articles. Of `55` rows with `scraped: false`, `3` Wikipedia URLs were ingested as `W7` dossiers, leaving `52` unique unscraped reference links (`57 PDFs + 184 scraped + 52 unscraped = 293` unique traced sources).

### 3.4 Exact Evidence Partition (`B1`–`B7` & `W1`–`W7` → `D1`–`D7`)

| Dossier (`04-Research/extractions/`) | PDFs Included (`57` total) | Web Articles Included (`184` total) |
|---|---|---|
| `D1-Dispersion-Friction-And-Mixing.md` | `B1_Dispersion_Friction` (`6`) | `W7_Taylor_dispersion.md`, `W7_Underground_mine_ventilation.md` (`2`) |
| `D2-Inverse-Gas-STE-And-Localization.md` | `B2_Inverse_Localization` (`8`) | — (`0`) |
| `D3-Mine-VoD-Methane-And-Lab-Rigs.md` | `B3_Methane_VoD_Layering` (`5`) + `B5_Lab_Ventilation_Rig` (`4`) | `W5_Industry_VoD_BLE_DigitalTwin` (`22`) + `W7_Coalbed_methane.md`, `W7_Firedamp.md` (`2`) |
| `D4-BLE-Mesh-And-Tunnel-RF-Propagation.md` | `B4_BLE_Tunnel_RF` (`7`) | `W6_001`–`W6_003` (`3`) + `W7_Bluetooth_mesh_networking.md` (`1`) |
| `D5-Gas-Sensors-MEMS-Pitot-And-Intrinsic-Safety.md` | `B6_Sensors_Safety_WSN` (`3`) | `W6_004`–`W6_015` (`12`) + `W7_Gas_detector.md`, `W7_Intrinsic_safety.md` (`2`) |
| `D6-Indian-Mine-Tunnel-And-Industrial-Forensics.md` | `CS_India_*` (`5`) | `W1` (`33`) + `W2` (`32`) + `W3` (`41`) + `7` India `W7` dossiers (`113`) |
| `D7-Global-Disasters-Reversal-And-Digital-Twins.md` | Non-India `CS_*` (`19`) | `W4` (`19`) + `8` Global `W7` dossiers (`27`) |

### 3.5 Quick Python Query Pattern for Agents
```python
import json, pathlib

root = pathlib.Path(".")  # PranRakshak-KB root
papers = json.loads((root / "04-Research/papers/manifest.json").read_text(encoding="utf-8"))["papers"]
articles = json.loads((root / "04-Research/web-corpus/web_manifest.json").read_text(encoding="utf-8"))["articles"]

# Example: find all BLE tunnel papers
ble_papers = [p for p in papers if p["bucket"] == "B4_BLE_Tunnel_RF"]
```

---

## 4. Calibrated Parameters & Non-Negotiable Invariants (`ADR-011`–`ADR-015`)

Do **NOT** revert to outdated pre-audit assumptions when generating code, math, slides, or architecture updates:

| Parameter / Rule | Authoritative Calibrated Value | Source / ADR |
|---|---|---|
| **Invariant 1 (Fail-Safe Local Alarm)** | On-node `<5 s` audio/visual alarm works even if RPi 4 or BLE Mesh dies | `ADR-001`, `D6`, `D7` |
| **Invariant 2 (NEVER Reverse Airflow)** | Unidirectional upward boost ONLY (`u1 → u2 > u1`, `25–60 s` pulse); reversal increases face `CH4` exposure `1.22–1.51×` | `ADR-011`, `CS_Reversal_Vent_Gas_2025` |
| **DGMS India Main-Fan Rule** | Main coal mine fans cannot be throttled below statutory baseline; Stage B boosts from statutory floor & enforces `CH4 ≥ 4%` + `CO`/Graham interlock | `B3_Kumar_Maity_2022`, `B3_Li_2023`, `CS_Vent_Methane_Spont_Comb_2020` |
| **Rough-Tunnel Dispersion `κ_D`** | `D_x = κ_D · 10.1 a u_*` with `κ_D = 1.6–3.5×` (regular rock; `12–33×` with cavities); Darcy `f_D = 0.050–0.100` (`0.024–0.035` PVC); `L_mix/D_h = 71–84` mine / `102` smooth duct | `ADR-015`, `D1` |
| **Sensor Deconvolution Constant** | Always `τ_s = T_90 / ln(10) ≈ T_90 / 2.3026` (never raw `T_90`), with Savitzky–Golay smoothing BEFORE derivative | `ADR-015`, `D5` |
| **Stage 3 Benchtop Rig Floor** | `Ø150 mm` PVC duct requires **`Re > 4,500`** (`u1 ≥ 0.55 m/s` → `u2 = 2.0–2.5 m/s`) + mixing baffle + **`3:1` 3D-printed Venturi (`9×` ΔP)** for `SDP810` low-speed SNR | `ADR-015`, `B5_Bowling_2011` (`Jong 2013`), `D5` |
| **BLE Mesh Spacing & PDU** | `L ≤ 25 m` (`97.8%` conn. vs `45.5%` @ `50 m`), mandatory `90°` corner relay (`27–47 dB` `VVV` vs `40–58 dB` `HHH`), far-zone `0.07–0.09 dB/m`, `11 B` unsegmented vendor PDU (`3 B` opcode + `8 B` payload) | `ADR-012`, `ADR-015`, `D4` |
| **Stage B Confidence Gates** | Must evaluate all `5` gates (`SNR_step ≥ 4.0`, `abs(R_Q − 1) ≤ 0.25`, `z_diff ≤ 2.5`, `Pe ≥ 2.0`, null `Node A`); fall back cleanly to `[Node A, Node B]` bracket if any gate fails | `ADR-015`, `D2` |
| **Horizon 1 Gas Suite & Integrity** | Modular `NH3` / `O2` slots for industrial/tunnel wedge; unclipped sensor ceilings + tamper/freeze `status_flags` + hash-chained SQLite logs; heated MOX (`~750 mW/ch`) is bench/mains only (NDIR `INIR2-ME5` for Ex zones) | `ADR-015`, `D5`, `D6`, `D7` |

---

## 5. Rules for AI Agents Editing This Vault

1. **Strict Evidence Honesty (`ADR-002`):** Never label design specs (`01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec.md`, `Mine-Digital-Clone-And-Simulator-Spec.md`) as built/tested hardware or firmware until verified code/test output exists in `SrivarsanK/PranRakshak`.
2. **Repository Separation:** Write planning, research, extractions, ADRs, and session notes in `PranRakshak-KB` — never pollute the `main` branch of `SrivarsanK/PranRakshak` with raw research dumps.
3. **Update Governance Notes:** Whenever a meaningful technical decision settles, append an ADR to `DECISIONS.md` and update `STATE.md`. When creating a new note inside a numbered folder, register it in that folder's `_MOC.md`.
4. **Obsidian Markdown Hygiene:**
   - Use Vault-root-relative `[[wikilinks]]` and verify `0` broken links before finishing.
   - Inside Markdown tables, always escape wikilink alias pipes as `\|` (`[[path\|Label]]`).
   - Percent-encode `$` as `%24` in external URLs and escape literal currency `\$` (or wrap in backticks) so Obsidian KaTeX never misparses text between two `$` symbols.
   - Quote Mermaid labels containing parentheses/brackets (`id["Label (Detail)"]`) and avoid HTML tags inside Mermaid diagrams.
5. **Security & TLS Hygiene:**
   - Never commit API keys, OAuth tokens, `.env` files, or credentials. Scan modified files before committing.
   - Never disable TLS verification (`http.sslVerify=false`). On Windows inside an environment providing `GIT_SSL_CAINFO`, use `git -c http.sslBackend=openssl` so Git validates certificates properly against the environment CA bundle.

---

## 6. Obsidian Onboarding Checklist (When Helping a Human User)

If a human asks you how to set up Obsidian for this repo, guide them through:
1. Clone `https://github.com/SrivarsanK/PranRakshak-KB.git` (offer `--depth 1` for faster download due to `225 MB` of PDFs).
2. Open the cloned folder directly via Obsidian → **Open folder as vault** (no plugins required).
3. Point them to `INDEX.md` (overview) and `04-Research/Master-Source-And-Findings-Index.md` (every PDF, external URL, web article, and extracted finding).
4. Ensure Obsidian **Use `[[Wikilinks]]`** is enabled and advise `git pull --rebase origin main` before making edits.
