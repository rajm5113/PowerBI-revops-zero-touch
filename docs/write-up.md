# Write-up: The Maturity Ladder I Climbed

A short reflection on what this project demonstrates and what I learned about the
boundary between automation and human judgment.

## The ladder

Most analytics teams are stuck on rung two. I wanted to climb the whole ladder and be
honest about each rung.

1. **Manual clicks.** The baseline — building a model and report by hand in the UI.
2. **Scripted tasks.** I generate the dataset with a seeded Python script instead of
   downloading a static file, so ingestion is automated and *reproducible* — same data
   every run, by design, until I deliberately change the seed.
3. **Model-as-code.** The Power BI model is saved as plain-text **TMDL** (`.pbip`) and
   version-controlled in git. Relationships, the date table, and every measure are now
   diffable text — I can see exactly what changed between commits, and roll back.
4. **Agent-assisted authoring.** An AI agent authored the entire DAX metric catalog and the
   report page — but crucially, through `pbi-cli` it **executed each measure against the live
   model and proved the number** before I accepted it. The base measures returned 2,000 /
   883 / 404 / 45.8% — exactly matching the data generator's own sanity numbers. Validation,
   not blind trust.
5. **Governed agentic analytics.** The top rung (a natural-language data agent over the
   certified model) needs a Fabric capacity and a tenant-admin setting I don't control — so
   it's *documented* as future work rather than faked.

## What I learned about the boundary

The most important thing this project taught me is that **agents collapse the cost of
*producing* BI artifacts, which raises — not lowers — the value of the human work that
remains.**

When an AI can write and validate a flawless `Win Rate` measure in seconds, the scarce,
valuable skill is no longer *writing DAX*. It's:

- **Defining the metric.** Is win rate Won ÷ Closed, or Won ÷ all deals? Both are "correct"
  code; only a human decides which is correct for the business. I made that call explicitly
  and wrote it down.
- **Certifying the model.** Someone has to stake their name on "would I bet the quarter's
  forecast on this?" I did, in `metric-catalog.md`.
- **Designing for the audience** and **deciding who's allowed to see what.**

## The walls I hit (and why they're the point)

This wasn't a frictionless demo. The university tenant was **maxed out on free trial
capacities**, and I'm **not its admin** — so the unattended-automation and data-agent paths
were closed to me. Cloud refresh of local files required installing and signing into an
**on-premises gateway** by hand.

I routed around every one of these at **$0**: built locally, deployed on the free Power BI
trial, and turned each wall into a documented row on the **Human Checkpoint Map**. Knowing
*exactly* where the automation ends — and being able to explain why — is the real deliverable.

## Future work (with capacity / admin)

- XMLA partition-level refresh and Semantic Link (SemPy) automation.
- A Fabric data agent for natural-language Q&A over the certified model.
- Fully unattended dev→test→prod CI/CD with a service principal and a manual prod-approval gate.
- Row-level security tied to real user identities.

## Closing

I set out to automate RevOps reporting end to end and to be honest about the limits. The
result: a reproducible, governed, AI-authored, live, auto-refreshing report — and a map of
the human judgment that automation can't replace. That map is what I'm proudest of.
