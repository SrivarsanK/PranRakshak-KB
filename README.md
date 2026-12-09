# PRAN RAKSHAK — Knowledge Base (`PranRakshak-KB`)

> **Vishwakarma Awards 2026–27 (Stage 2 → Stage 3)** · Theme 5: Sustainable Mining — Worker Health, Safety & Environmental Hazard Tracking  
> **Team Codemium (`VK26-IITH-SM-0275`)** · Sibling Hardware/Code Repository: [`SrivarsanK/PranRakshak`](https://github.com/SrivarsanK/PranRakshak)

This repository is the **authoritative Obsidian Knowledge Base** for **PRAN RAKSHAK** — an offline underground mine & industrial-corridor gas-leak localization platform combining dense **ESP32-C3 BLE Mesh** sensing nodes, safe **unidirectional Ventilation-on-Demand (VoD)** airflow step-up (`u1 → u2 > u1`), on-node flush integration (`∫ u dt`), and an offline **`<4.5 W` Raspberry Pi 4 Graph Digital Clone (`2D Schematic ↔ 2.5D Isometric`)**.

It stores all architecture specifications, Architecture Decision Records (`ADR-001`–`ADR-015`), open blockers, Stage 3 PPT/video submission plans, **`57` verified full-text peer-reviewed & case-study PDFs (`1,644` pages)**, **`184` full-text scraped web/news/government/technical articles (`209,617` words)**, **`7` domain extraction dossiers (`D1`–`D7`)**, and our **Master Source & Findings Traceability Index (`293` unique sources)** — keeping the main code repository clean of research artifacts.

---

## Quick Start: Set Up in Obsidian (Teammates)

Everything works natively in **Obsidian** with **zero required plugins** (native `[[wikilinks]]`, built-in PDF viewer, Mermaid diagrams, and KaTeX math).

### 1. Install Prerequisites
- **Obsidian** (`v1.8+`, or `v1.9+` if using `.base` database views): [obsidian.md/download](https://obsidian.md/download)
- **Git**: [git-scm.com/downloads](https://git-scm.com/downloads)

### 2. Clone the Knowledge Base
> **Size note:** This repository includes `57` verified full-text PDFs (`~225 MB`) plus `184` Markdown articles.

**Fast shallow clone (recommended for teammates):**
```bash
git clone --depth 1 https://github.com/SrivarsanK/PranRakshak-KB.git
```

**Full history clone:**
```bash
git clone https://github.com/SrivarsanK/PranRakshak-KB.git
```

### 3. Open as an Obsidian Vault
1. Launch **Obsidian**.
2. Click **Open folder as vault** → **Open**.
3. Select the cloned `PranRakshak-KB` folder directly (the folder containing `INDEX.md`, `STATE.md`, `DECISIONS.md`, and `04-Research/`).
4. Trust the folder if prompted.
5. Open **[`INDEX.md`](./INDEX.md)** (Master Control Hub) or **[`04-Research/Master-Source-And-Findings-Index.md`](./04-Research/Master-Source-And-Findings-Index.md)** (all `293` sources, PDFs, links, and extracted findings).

### 4. Recommended Obsidian Settings
In **Settings → Files and links**:
- **Use `[[Wikilinks]]`:** `ON`
- **New link format:** `Relative path to file` (this vault uses Vault-root relative paths such as `04-Research/papers/<file>.pdf` and `04-Research/extractions/D1-...`)
- **Automatically update internal links:** `ON`

> **Note on `PranRakshak.base`:** The Obsidian Bases file ([`PranRakshak.base`](./PranRakshak.base)) filters `file.inFolder("Projects/PranRakshak")` for multi-project vaults. If you open `PranRakshak-KB` as a standalone vault, navigate via `INDEX.md`, `STATE.md`, and section `_MOC.md` hubs (every wikilink resolves cleanly in standalone mode).

### 5. Teammate Git Sync Workflow
`.gitignore` already excludes `.obsidian/workspace.json` and `.obsidian/workspace-mobile.json` so your open tabs never create merge conflicts.

```bash
# Before starting work, always pull latest notes
git pull --rebase origin main

# After editing notes
git status
git add -A
git commit -m "Describe your update clearly"
git push origin main
```

- **Optional GUI sync inside Obsidian:** Install the **Obsidian Git** community plugin (*Settings → Community plugins → Browse → Obsidian Git*) for one-click pull/commit/push.
- **Windows TLS proxy troubleshooting:** If `git push` fails with `schannel: SEC_E_UNTRUSTED_ROOT` inside an environment that sets `GIT_SSL_CAINFO`, use Git's built-in OpenSSL backend (full TLS verification remains active):
  ```powershell
  git -c http.sslBackend=openssl push origin main
  ```

---

## Start Here — Key Entry Points

| Priority | File | Purpose |
|---:|---|---|
| 1 | [`INDEX.md`](./INDEX.md) | Master Control Hub, Honest Evidence Maturity Matrix, section jump links |
| 2 | [`STATE.md`](./STATE.md) | Live project status, latest milestones, and immediate next actions |
| 3 | [`DECISIONS.md`](./DECISIONS.md) | Architecture Decision Records (`ADR-001`–`ADR-015`), including empirical calibration lock-ins |
| 4 | [`04-Research/Master-Source-And-Findings-Index.md`](./04-Research/Master-Source-And-Findings-Index.md) | **One-page provenance table (`293` sources):** external DOI/URL, local PDF/note path, `D1`–`D7` findings link, and 1-line extracted finding |
| 5 | [`04-Research/Deep-Research-Empirical-Synthesis-And-Audit.md`](./04-Research/Deep-Research-Empirical-Synthesis-And-Audit.md) | Flagship Before-vs-After empirical audit across all `57` PDFs + `184` web articles |
| 6 | [`01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec.md`](./01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec.md) | Calibrated Stage 3 BLE Mesh (`11 B` PDU), `3:1` Venturi Pitot, `τ_s = T_90/2.3026`, `5` MAP gates, `Re > 4,500` rig |
| 7 | [`01-Architecture/Mine-Digital-Clone-And-Simulator-Spec.md`](./01-Architecture/Mine-Digital-Clone-And-Simulator-Spec.md) | Calibrated offline `<4.5 W` RPi 4 FastAPI + SQLite + 1D-FVM Taylor-ADE simulator + `2D ↔ 2.5D` UI |
| 8 | [`03-Roadmap/Stage-3-PPT-And-Video-Submission-Blueprint.md`](./03-Roadmap/Stage-3-PPT-And-Video-Submission-Blueprint.md) | 12-slide Vishwakarma Stage 3 PPT + hardware prototype demo video blueprint |

---

## Repository Structure (`SEC-00`–`SEC-08`)

| Path | Section ID | Contents |
|---|---|---|
| `INDEX.md`, `STATE.md`, `PranRakshak.base` | `SEC-00` | Master hub, live handoff state, Obsidian Bases dashboard |
| [`01-Architecture/`](./01-Architecture/_MOC.md) | `SEC-01` | Calibrated BLE pinpointing & Digital Clone specs, Stage 2 Rev A schematic/PCB/CAD/FEA docs, Safety/FMEA, visual assets |
| [`02-Track-Record/`](./02-Track-Record/_MOC.md) | `SEC-02` | Commit & milestone ledger, Stage 2 PDF evidence & SHA-256 verification audit |
| [`DECISIONS.md`](./DECISIONS.md) | `SEC-03` | `15` Architecture Decision Records (`ADR-001`–`ADR-015`) |
| [`03-Roadmap/`](./03-Roadmap/_MOC.md) | `SEC-04` | Open blockers (`BLK-01`–`BLK-11`), Stage 3 fabrication & validation plan, Stage 3 PPT & video blueprint |
| [`04-Research/`](./04-Research/_MOC.md) | `SEC-05` | Flagship synthesis, Master Index (`293` sources), `7` dossiers (`extractions/D1..D7`), `57` PDFs (`papers/`), `184` scraped articles (`web-corpus/`), literature review, Indian case studies, deep whys, feasibility verdict |
| [`05-Sessions/`](./05-Sessions/_MOC.md) | `SEC-06` | Chronological engineering session logs |
| [`06-Operations/`](./06-Operations/_MOC.md) | `SEC-07` | KiCad 10 CLI ERC/DRC commands, Gmsh/scikit-fem FEA pipeline, `.gitattributes` & vault sync commands |
| [`07-Archive/`](./07-Archive/_MOC.md) | `SEC-08` | Historical Stage 2 lineage and retired references (context only) |
| [`AGENTS.md`](./AGENTS.md) / [`AGENT.md`](./AGENT.md) | — | AI agent parsing protocol, reading order, JSON schemas, calibrated invariants, and edit rules |

---

## Using This Knowledge Base with Any AI Agent

This repository ships with a dedicated AI-agent manual at **[`AGENTS.md`](./AGENTS.md)** (also accessible via [`AGENT.md`](./AGENT.md)).

- **Auto-discovered by coding agents:** Antigravity, Codex, Cursor, Windsurf, GitHub Copilot, Gemini CLI, and OpenCode automatically read `AGENTS.md` at repository root.
- **For Claude Code / ChatGPT / NotebookLM / custom agents:** Point the agent to `AGENTS.md` first using this starter prompt:

```text
Read AGENTS.md first and follow its Tier 0 -> Tier 1 -> Tier 2 reading order.
Treat STATE.md, DECISIONS.md (ADR-001..ADR-015), and 04-Research/Deep-Research-Empirical-Synthesis-And-Audit.md
as authoritative ground truth. Do NOT bulk-load 04-Research/papers/ or 04-Research/web-corpus/articles/ into context;
query manifest.json, web_manifest.json, or 04-Research/extractions/D1..D7.md instead.
```

---

## Core Contribution & Evidence Rules

1. **Strict Evidence Honesty (`ADR-002`):** Clearly distinguish **verified code/hardware artifacts** (in `SrivarsanK/PranRakshak`) from **calibrated design specifications** (in `01-Architecture/`) and **open blockers** (`BLK-01`–`BLK-11`). Never claim a spec is already fabricated or tested.
2. **Keep the Code Repo Clean:** Research notes, PDFs, scraped articles, and session summaries belong here in `PranRakshak-KB`, never in the tracked `main` branch of `SrivarsanK/PranRakshak`.
3. **Never Commit Secrets:** Never place API keys, tokens, or credentials in Markdown notes, session logs, or scripts.
4. **Preserve Link Integrity:** Keep all `[[wikilinks]]` Vault-root-relative, escape pipes as `\|` inside Markdown table cells (`[[path\|Label]]`), and percent-encode `$` as `%24` inside URLs so Obsidian KaTeX renders cleanly.
