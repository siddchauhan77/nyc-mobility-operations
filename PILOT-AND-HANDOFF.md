# Stakeholder handoff and pilot protocol
Status: historical decision-support prototype; not an autonomous dispatch system. Owner: Sidd Chauhan.
## Evidence
3,724,889 January 2026 official TLC records, 8 quarantined, 194,928 zone-hour cells, 8,423 first-pass alerts reduced to 436 prompts (94.8%), 436 evidence receipts. See [run metrics](pipeline/phase-3/reports/run_metrics.json). Reported tests: Phase 2 1/1, Phase 3 8/8. No new execution implied.
## Pilot
Sponsor: fleet operations manager. Reviewers: dispatch supervisor and data analyst. Research reviewer: TLC Policy Research. Completed trips are not unmet demand, available supply, passenger wait or empty miles.
1. Freeze the two alert configurations and evaluate on a later month, using only prior data for each baseline. Keep thresholds fixed; report missing data and eligibility.
2. Select a stratified random sample from retained and removed alerts, plus unflagged eligible cells. Have two reviewers independently classify useful investigation, expected calendar effect, reporting artifact or unresolved; reconcile disagreement. Report sampling weights, uncertainty, useful-alert yield and missed-event estimates only where labels permit.
3. Compare investigation time and quality between existing manual review and evidence-linked queue using equivalent blinded cases. Log actual decisions, elapsed time and evidence.
4. If useful, agree a limited operational trial with fleet sponsor. Use actual driver online hours, empty mileage, pickup delay and revenue logs with consent. Randomize or match comparable shifts/zones where feasible; record weather, events, closures and spillover. No autonomous dispatch.
5. Stop on safety or service degradation, data-access issues, or unacceptable missed events. Human operator owns all actions.
## Acceptance
Proposed gates: evidence available for every reviewed prompt, no unexplained broken records, agreed useful-alert and missed-event tolerances met on untouched data; sponsor approval before operational intervention. No claim of causal or monetary impact without comparison evidence.
## Value
Measured queue reduction is not measured labor savings. Net review value = actual hours avoided * loaded hourly cost minus incremental system cost. Fleet outcome metrics: trips per online driver-hour, revenue per online hour, empty miles, pickup delay. Measure baseline and intervention; report confounders and uncertainty.
## Handoff
Demo: https://nyc-mobility-operations.vercel.app/?v=3ps . Source: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page .
Record each review: alert ID, retained/removed/unflagged group, signal, evidence, context, disposition, reviewer, elapsed minutes, action hypothesis. No passenger/driver identifiers in public output.
Closeout: documented historical prototype; holdout backtest, human review and fleet pilot pending.
