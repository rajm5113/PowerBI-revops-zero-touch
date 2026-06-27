# Zero-Touch RevOps Analytics

A Power BI / Microsoft Fabric **automation capstone**: take Revenue Operations data from
raw source to a **governed, published, auto-refreshing** report with as few human clicks as
possible — and produce a documented map of exactly **where automation stops and human
judgment begins**.

**Status:** Phases A–D complete (ingest → model → report → deploy + scheduled refresh).
Built and deployed at **$0 cloud spend** on a Power BI trial. Semantic model + report are
live in the Power BI Service and refresh on a schedule via an on-premises gateway.

---

## Why this project

Most BI portfolios show a dashboard. This one shows the **engineering discipline** behind one —
data-as-code, model-as-code, AI-authored-and-*validated* metrics, version control, deployment,
scheduled refresh — **and** an honest account of the automation/judgment boundary that nobody
else's portfolio documents.

**Scenario:** a B2B SaaS sales team — pipeline health, weighted forecast, win rates, quota
attainment, rep performance.

## The maturity ladder

Manual clicks → scripted tasks → **model-as-code** → **agent-assisted authoring** →
(with capacity/admin) governed agentic analytics.

This build reached **agent-assisted authoring + live deployment** — rungs 1–4 plus a real
cloud deploy — entirely on a free trial. The top rung and a few advanced pieces are
*documented* as requiring capacity/admin (see the Checkpoint Map).

## How it was built (the two tracks)

- **Deterministic track** — a seeded Python generator produces the data; the model is stored
  as plain-text **TMDL** (`.pbip`) under git; everything is reproducible and diffable.
- **Agentic track** — an AI agent authored the **17-measure DAX catalog** and the report page
  via [`pbi-cli`](https://github.com/MinaSaad1/pbi-cli), **executing each measure against the
  live model to prove the number before it was trusted** — author *with* validation, not blind
  generation.

## Repository layout

| Path | Purpose |
|---|---|
| `data/generate_revops.py` | Seeded synthetic-data generator (5 tables) |
| `model/RevOps.pbip` | Power BI model + report as code (TMDL + PBIR) |
| `docs/metric-catalog.md` | The **certified** 17-measure catalog (definitions + DAX) |
| `docs/human-checkpoint-map.md` | 🏆 The **Human Checkpoint Map** — the headline deliverable |
| `requirements.txt` | Pinned Python dependencies |

## Quickstart

```powershell
# 1. Create the isolated Python toolbox and install deps
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

# 2. Generate the synthetic RevOps dataset (reproducible; change SEED for new data)
.\.venv\Scripts\python.exe data\generate_revops.py

# 3. Open model\RevOps.pbip in Power BI Desktop
```

## What's automated vs. what needs a human/admin

**Fully automated:** data generation, model-as-code, DAX authoring + validation, report
assembly, publish, scheduled refresh, version control.

**Requires a human (by design):** metric definitions, model certification, gateway install,
report design fit, row-level-security policy, production promotion.

**Requires capacity/admin (documented, not done here):** XMLA partition refresh, Fabric data
agent, fully unattended dev→test→prod CI/CD (needs a service principal — blocked on a tenant
where you're not the admin).

See **[`docs/human-checkpoint-map.md`](docs/human-checkpoint-map.md)** for the full map.

## Tech stack

Python (faker, pandas, pyarrow) · Power BI Desktop (`.pbip` / TMDL / PBIR) · `pbi-cli` ·
Power BI Service · on-premises data gateway · git.
