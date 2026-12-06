# Required items (gold): how they were made

This document records how `gold/required_items.json` was produced,
following the labeling flow of requirement C11 (draft, confirm,
record) for requirements M3 and C12. All counts below are from the
gold-building session of 2026-12-06.

## What the gold is

For each of the 6 evaluation tasks in `multi_agent_lab/evaluate.py`,
the gold file lists the required items an output must meet to count
as one C12 outcome ("an output that passes gold checking"). A
required item is a pair: a claim, and the corpus passage that is its
evidence. There are 17 required items across the 6 tasks (2 or 3 per
task).

Passage IDs have the form `{source}#{n}`, where `n` is the 0-based
paragraph position within `corpus/{source}`, in the order returned
by `multi_agent_lab.corpus.load_passages`. The corpus has 30
passages (10 files, 3 paragraphs each). The same ID appears in
worker outputs as the citation string `[source: {source}#{n}]`.

## How each item was derived

The derivation was deterministic from the task inputs, in this
sense: no item introduces a fact from outside the task's own corpus.

1. For each task, the corpus files that the task is about were read
   in full (the same files the lab's retriever ranks highest for
   that task: for example `hybrid_search.txt` for task 1,
   `langgraph.txt` for task 5).
2. Each required claim is a close compression of one passage of
   those files, written so that the passage alone is sufficient
   evidence for the claim. Where a task asks two things (for
   example task 3 asks both which stopping conditions and why they
   matter for cost), items were taken from the two passages that
   answer the two halves (`browser_agents.txt#1` and
   `agents.txt#1`).
3. Every item was checked against its evidence passage by reading:
   the claim states nothing the passage does not state, and the
   passage is the passage a correct answer would have to rest on.

The one judgment call: task 5 has two items on the same passage
(`langgraph.txt#1`), because that single passage carries both
halves of the task (what a checkpointer does, and why that makes
recovery possible). They are separate claims and are checked
separately.

## How outputs are checked against the gold

Two layers, both recorded in the run record
(`results/real_model/`):

- Rule-based citation check: a required item counts as met when
  the output cites the item's evidence passage. Separately, the
  output's claim bullets are counted: a bullet that carries no
  citation to an existing corpus passage counts as a claim without
  evidence (a citation to a passage ID that does not exist counts
  as no evidence). Bullets the worker explicitly marks as
  `NO EVIDENCE` (a stated gap, not a claim about the world) are
  excluded from the claim count.
- Full review: the confirmer reads every output in full and checks
  that each cited claim is actually stated in the output and
  actually supported by the cited passage, and that no uncited
  claim escaped the bullet count. Discrepancies between the rule
  check and the review are recorded in the run summary, and the
  stricter result is the one reported as the outcome.

An output passes when every required item is met and the count of
claims without evidence is zero.

## Who made it, and the limit of that

The gold was authored by an AI agent (Muse) in the 2026-12-06
work session, by reading the corpus. Requirement C11 assigns
confirmation of gold data to a human. The repository owner has not
yet confirmed these items line by line, so the gold is provisional:
measurements taken against it (the real-model run in
`results/real_model/`) are reported as measurements against
provisional gold. The change record for this gold is in
`changes.json` / `changes.md`, recorded separately from
implementation changes as C13 requires, with the approver recorded
as Jeff under the 2026-12-06 delegation of judgment.

There is a single author and a single confirmer so far (the same
session), so no inter-labeler disagreement rate exists for this
gold. The label-quality number available at this point is the
derivation discipline above: 17 of 17 claims are compressions of
their cited passage, verified by reading at authoring time.
