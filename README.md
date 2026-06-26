# Zero-Touch RevOps Analytics

A Power BI / Microsoft Fabric **automation capstone** — taking Revenue Operations data
from raw source to a governed, published, auto-refreshing report with as few human
clicks as possible, plus a documented **Human Checkpoint Map** of exactly where
automation stops and human judgment begins.

**Scenario:** a B2B SaaS sales team — pipeline health, forecast, win rates, quota
attainment.

## Repository layout

| Path | Purpose |
|---|---|
| `data/` | Synthetic data generator + its output |
| `model/` | Power BI model as code (TMDL) + the RevOps metric catalog |
| `scripts/` | Deterministic automation (deploy, refresh, govern) |
| `agentic/` | AI-assisted authoring (prompts, Semantic Link notebooks) |
| `.github/workflows/` | CI/CD pipeline (dev → test → prod, with a review gate) |
| `docs/` | Write-ups, including the Human Checkpoint Map |

## Status

🚧 **In progress** — Phase 1 (environment setup).

## Quickstart

```powershell
# 1. Create and populate the project's isolated Python toolbox
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

# 2. Generate the synthetic RevOps dataset
.\.venv\Scripts\python.exe data\generate_revops.py
```
