# The Human Checkpoint Map

**The headline deliverable of this project.**

The goal of Zero-Touch RevOps was to automate the path from raw data to a governed,
published, auto-refreshing report with as few human clicks as possible — and then to
be honest about exactly where automation *stops* and human judgment (or an admin, or a
one-time interactive setup) is still required.

This map is that honest accounting. Every row below was **encountered for real** while
building this project — not hypothesized. The lesson at the bottom is the point:
**AI collapses the cost of *producing* BI artifacts, which raises — not lowers — the
value of the human work that remains.**

---

## The map

| Stage | Automatable? | Who/what is still required | What actually happened in this build |
|---|---|---|---|
| **Capacity & licensing** | ❌ No | Procurement + tenant admin | The university tenant was **maxed out on trial capacities** ("this tenant has reached the maximum number of trial capacities allowed"). A student can't raise that. Routed around it: built local-first, then deployed on the free Power BI trial. |
| **Tenant admin settings** (service-principal API access, Fabric data agents) | ❌ No | A tenant administrator | On the university tenant we are **not the admin**, so unattended automation (service principal) and the natural-language data agent stayed out of reach. Documented, not forced. |
| **Metric definitions** ("what *is* win rate?") | ❌ No | The RevOps analyst (business judgment) | We explicitly chose **Win Rate = Won ÷ Closed** (not ÷ all deals), sales cycle = created→close on won deals, "qualified" = stage probability ≥ 25%, etc. AI wrote flawless DAX for whichever definition — only a human decides which is *correct*. |
| **Model certification** | ❌ No | A person who stakes their name on the numbers | The 17-measure catalog was reviewed and **signed off** (see `metric-catalog.md`): "Would I bet the quarter's forecast on this model?" |
| **Data-source credentials / on-prem gateway** | ⚠️ Mostly no | Interactive install + sign-in | Cloud refresh of local CSVs required installing the **on-premises data gateway (personal mode)**, signing in, and setting credentials per source. A script cannot install and authenticate a gateway. |
| **Visual design / accessibility / stakeholder fit** | ⚠️ Partial | AI drafts; human judges | AI authored the Pipeline Overview page (cards, stage chart, leaderboard); a human approved whether it actually *reads well* and answers the stakeholder's question. |
| **Promotion to production** | ⚙️ Gated | A person approves the release | We deployed to a **dev** workspace. Promotion to prod is intentionally a human-gated step; full unattended dev→test→prod also needs a service principal + capacity (see above). |
| **Row-level security design** | ❌ No | A security/authorization decision | "Who is allowed to see what" is a human policy call, not something AI should decide. |
| **Tile / dashboard cache refresh** | ❌ No (cache) | A user opening the report | Even with data refreshed, cached tiles update when a user views — a limit to note, not fight. |
| **Everything else** — data generation, model build, DAX authoring & validation, report assembly, deploy, scheduled refresh, version control | ✅ **Yes** | — | Fully hands-free: Python generator → TMDL model-as-code → pbi-cli-authored & query-validated measures → pbi-cli-authored report → git history → publish → gateway-backed scheduled refresh. |

---

## What was automated vs. human, in this specific build

**Automated (machine did it, reliably):**
- Synthetic data generation (seeded, reproducible Python).
- The semantic model as plain-text code (TMDL), version-controlled in git.
- The entire DAX metric catalog — **authored *and* validated** by AI via `pbi-cli` (every measure run against live data before it was trusted).
- The report page — authored by AI via `pbi-cli`.
- Publishing and scheduled refresh.

**Human-required (and rightly so):**
- Deciding what each metric *means* and certifying the model.
- Judging whether the report *lands* for its audience.
- The one-time interactive setups (Fabric/Azure sign-in, gateway install).
- Anything gated by a tenant admin or by capacity/licensing.

---

## The lesson

Agents made *producing* the model and report nearly free. That did not make the analyst
redundant — it moved the analyst's value up the stack: from **typing DAX** to **defining
metrics, certifying numbers, designing for the audience, and deciding who sees what.**

The maturity ladder climbed here: **manual clicks → scripted tasks → model-as-code →
agent-assisted authoring → (with capacity/admin) governed agentic analytics.** The walls
we hit — a maxed tenant, no admin rights, a required gateway — are not gaps in the work;
they are the map. Knowing precisely where the automation ends is the skill.
