# RevOps Metric Catalog (Certified)

This is the authoritative definition of every measure in the `RevOps` semantic model.
Each metric was authored via `pbi-cli`, **validated by executing it against the live model**,
and reviewed for business correctness before sign-off.

> **Certification**
> Reviewed and certified by **Raj Mishra (Revenue Operations Analyst)** on **2026-06-27**,
> against model commit `32217e2`. "Would I bet the quarter's forecast on this model?" — Yes.

All measures live in the `_Measures` table. Validated values below are at the **all-data
(unfiltered)** level, on the seeded synthetic dataset (`SEED=42`).

---

## Definitional decisions (the business judgment calls)

| Decision | Choice made | Why it matters |
|---|---|---|
| Win Rate denominator | **Won ÷ Closed** (open deals excluded) | Standard sales definition; you're judged on decided deals |
| Quota Attainment / Coverage horizon | Compared to the **annual** quota | Read these **inside a year/quarter filter** to be meaningful |
| "Qualified" opportunity | **Open & stage probability ≥ 25%** (past Prospecting) | Drives Pipeline Velocity |
| Sales cycle window | **Created → Close, won deals only** | Measures time to *win*, not time to lose |
| Activities per Won Deal | Touches **tied to won deals** (via `opp_id`) | Avoids inflating with activity on lost/open deals |

**Deferred (not built — noted, not silently skipped):**
- **Net New ARR** — the dataset has no new-vs-expansion/renewal flag; would duplicate Closed Won ARR. Add once deal-type is modeled.
- **Stage-to-stage conversion funnel** — needs additional modeling; planned as a follow-up.

---

## Base measures

| Measure | Business definition | Validated |
|---|---|---|
| **Opp Count** | Number of opportunities in context | 2,000 |
| **Closed Opps** | Deals that have closed (won or lost) | 883 |
| **Won Opps** | Deals won | 404 |
| **Win Rate** | Share of closed deals that were won | 45.8% |

```dax
Opp Count   = COUNTROWS(opportunities)
Closed Opps = CALCULATE([Opp Count], opportunities[is_closed] = TRUE())
Won Opps    = CALCULATE([Opp Count], opportunities[is_won] = TRUE())
Win Rate    = DIVIDE([Won Opps], [Closed Opps])
```

## Pipeline & revenue

| Measure | Business definition | Validated |
|---|---|---|
| **Open Pipeline** | Total value of deals still open | $37,432,148 |
| **Weighted Pipeline (Forecast)** | Open value risk-adjusted by stage probability | $14,899,184 |
| **Closed Won ARR** | Total value of won deals | $14,737,662 |

```dax
Open Pipeline =
    CALCULATE(SUM(opportunities[amount]), opportunities[is_closed] = FALSE())

Weighted Pipeline (Forecast) =
    SUMX(
        FILTER(opportunities, opportunities[is_closed] = FALSE()),
        opportunities[amount] * opportunities[stage_probability]
    )

Closed Won ARR =
    CALCULATE(SUM(opportunities[amount]), opportunities[is_won] = TRUE())
```

## Performance & capacity

| Measure | Business definition | Validated |
|---|---|---|
| **Avg Deal Size** | Average value per won deal | $36,479 |
| **Avg Sales Cycle** | Average days from created to close, won deals | 83 days |
| **Quota Attainment** | Won ARR as a share of total quota *(use within a period filter)* | 52.6% |
| **Pipeline Coverage** | Open pipeline as a multiple of total quota *(use within a period filter)* | 1.3× |

```dax
Avg Deal Size = DIVIDE([Closed Won ARR], [Won Opps])

Avg Sales Cycle =
    AVERAGEX(
        FILTER(opportunities, opportunities[is_won] = TRUE()),
        DATEDIFF(opportunities[created_date], opportunities[close_date], DAY)
    )

Quota Attainment  = DIVIDE([Closed Won ARR], SUM(reps[annual_quota]))
Pipeline Coverage = DIVIDE([Open Pipeline], SUM(reps[annual_quota]))
```

## Advanced

| Measure | Business definition | Validated |
|---|---|---|
| **Qualified Opps** | Open deals at qualification or beyond (prob ≥ 25%) | 844 |
| **Pipeline Velocity** | Dollars generated per day by the pipeline engine | $168,723/day |
| **Rep Leaderboard Rank** | Reps ranked by Closed Won ARR *(use in a per-rep visual)* | per-rep |
| **Activities on Won Deals** | Activity touches tied to won deals | 2,060 |
| **Activities per Won Deal** | Average touches behind each won deal | 5.1 |
| **Gap to Quota** | (Won ARR + Weighted Forecast) − total quota | +$1,636,846 |

```dax
Qualified Opps =
    CALCULATE([Opp Count], opportunities[is_closed] = FALSE(), opportunities[stage_probability] >= 0.25)

Pipeline Velocity =
    DIVIDE([Qualified Opps] * [Win Rate] * [Avg Deal Size], [Avg Sales Cycle])

Rep Leaderboard Rank = RANKX(ALL(reps[name]), [Closed Won ARR], , DESC)

Activities on Won Deals =
    CALCULATE(
        COUNTROWS(activities),
        USERELATIONSHIP(activities[opp_id], opportunities[opp_id]),
        opportunities[is_won] = TRUE()
    )

Activities per Won Deal = DIVIDE([Activities on Won Deals], [Won Opps])

Gap to Quota = ([Closed Won ARR] + [Weighted Pipeline (Forecast)]) - SUM(reps[annual_quota])
```
