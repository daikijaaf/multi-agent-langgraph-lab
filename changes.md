# Change log

Human-readable list of changes. The machine-readable record is
[changes.json](changes.json), which carries the full fields for each
change: datetime, requirement IDs, purpose, change type, author,
outcome metrics before and after, regression result, reviewer,
approver, and the decision with its reason.

Rules for this log:

- One entry per change, appended in chronological order.
- A field whose value is not known is written as 記録なし (no
  record). It is never filled in by guesswork.
- Changes to the evaluation side (gold data, scoring code, pass
  conditions) are recorded separately from implementation changes
  and require human approval.
- A change is adopted only after the regression check passes.
  Outcome metrics are the layer 1 outcome of the README (C12);
  intermediate metrics belong in the breakdown, not here.

## Entries

| Date | Requirements | Purpose | Decision |
| --- | --- | --- | --- |
| 2026-12-06 | C7 | Align the comparison wording everywhere: 10.0 vs 8.83 is a structural comparison of two templates (the single-agent critique output is one fixed line), not a measured effect of role separation. Numbers unchanged. | adopted |
| 2026-12-06 | C9 | Add generate_docs.py: the project generates its own BRD, PRD, SDD, TSD and traceability into docs/generated/, regenerated on every evaluate run and via the docs subcommand. | adopted |
| 2026-12-06 | C8 | Add test CI (.github/workflows/test.yml). CI success on GitHub not confirmed at the time of this record. | adopted |
| 2026-12-06 | C7, C12 | Restructure README metrics into the C12 three layers with the outcome stated as not measured, rename the rubric score to structure check and completion rate to run completion rate, and add the structural-comparison note to the showcase demo. Evaluation re-run reproduces the published numbers; tests pass (4). | adopted |

Changes before 2026-12-06 (the initial build of this lab) have no
per-change record: 記録なし. The initial state is the first commit
of this repository.
