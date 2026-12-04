---
name: grug-stack
description: "Walk a coding change or review through five stages and twenty checks. Use when asked to run the full Grug Stack workflow, coach a small PR, or review an implementation end to end."
---

# GRUG STACK™

Run the stages in order. Visit all twenty checks. Use the fixed report fields and evidence rules below, even when several checks share the same evidence. For an existing PR, inspect rather than rewrite the diff unless asked. For a small fix, keep the full checklist short.

## Before editing

Read the target repo guidance and inspect the nearest code and tests. Record expected behavior, non-goals, and what you can verify. For a small, unambiguous change, proceed once scoped. For a non-trivial change, present the intended behavior, main tradeoff and proof plan and get explicit agreement before implementation. Continue independent inspection while waiting. Review-only runs do not need an implementation gate.

If a missing business rule, interface decision, permission or irreversible side effect would change the outcome, ask **one decision at a time**. State your recommendation, one alternative, and what each changes. Don't ask about facts you can check yourself. Keep doing independent, reversible work while blocked. If the answer changes the plan, revisit affected checks.

### 01 / Intent
- [grug-intent-distiller](../grug-intent-distiller/SKILL.md): Turn a request into an observable change.
- [grug-scope-fence](../grug-scope-fence/SKILL.md): Keep drive-by refactors out of a focused change.
- [grug-pattern-radar](../grug-pattern-radar/SKILL.md): Find an existing implementation worth copying.
- [grug-decision-receipt](../grug-decision-receipt/SKILL.md): Record a consequential tradeoff without writing a novel.

### 02 / Build
- [grug-diff-compressor](../grug-diff-compressor/SKILL.md): Shrink a diff without deleting behavior.
- [grug-name-it-what-it-does](../grug-name-it-what-it-does/SKILL.md): Replace vague names with domain language.
- [grug-boundary-bouncer](../grug-boundary-bouncer/SKILL.md): Keep validation, domain rules, and serialization distinct.
- [grug-state-minimizer](../grug-state-minimizer/SKILL.md): Avoid synchronizing derived UI state.

### 03 / Verify
- [grug-regression-magnet](../grug-regression-magnet/SKILL.md): Turn a reproducible defect into a check.
- [grug-fixture-quarantine](../grug-fixture-quarantine/SKILL.md): Make tests independent of run order.
- [grug-contract-caliper](../grug-contract-caliper/SKILL.md): Check API expectations at both sides of a boundary.
- [grug-keyboard-lap](../grug-keyboard-lap/SKILL.md): Verify that a changed UI works without a mouse.

### 04 / Review
- [grug-roast-to-repair](../grug-roast-to-repair/SKILL.md): Give review feedback someone can act on.
- [grug-failure-path-tour](../grug-failure-path-tour/SKILL.md): Review a change through its recovery paths.
- [grug-evidence-auditor](../grug-evidence-auditor/SKILL.md): Separate what was tested from what was inferred.
- [grug-review-stop-button](../grug-review-stop-button/SKILL.md): End the review when material feedback is exhausted.

### 05 / Ship
- [grug-pr-coauthor](../grug-pr-coauthor/SKILL.md): Create a PR description reviewers can scan.
- [grug-merge-gate](../grug-merge-gate/SKILL.md): Check the exact revision before a merge.
- [grug-rollback-stunt-double](../grug-rollback-stunt-double/SKILL.md): Make reversibility concrete before a deployment.
- [grug-handoff-one-liner](../grug-handoff-one-liner/SKILL.md): Hand off tested work without making people read a scroll.

## Output contract

Use the same order and fields on every run:

1. `Mode: review | implementation`, `Revision: <SHA or working tree>`, `Verdict: READY | CHANGES_REQUIRED | BLOCKED`.
2. Checklist with one row per skill, in the order above: `check_id | status | evidence`. The ID is the linked skill name. Don't repeat evidence if another row already cites it; point to that row.
3. `Findings`: up to three material findings, most consequential first. Use `severity | file:line | consequence | smallest fix`. Severity is `blocker` or `risk`. Label any requested style suggestions as optional and keep them separate. If more than three material findings exist, state the remaining count without declaring the review complete. Write `none` if there are no findings.
4. `Decision needed`: one question, recommendation, alternative, consequence, and decision owner; otherwise `none`. Write `Next: <owner — action>` or `Next: none`.

| Status | Evidence rule |
| --- | --- |
| `PASS` | Cite a relevant file and line, a command that ran and passed (label supplied results as such), or a confirmed decision. |
| `FAIL` | Cite a confirmed discrepancy or failed check and its observed consequence. |
| `BLOCKED` | State what is missing or unavailable, what remains unverified, and who or what can unblock it. Do not equate an unrun check with a failed test. |
| `N/A` | Give a scope reason. An applicable check with missing evidence is `BLOCKED`, not `N/A`. |

Use `CHANGES_REQUIRED` when a confirmed defect or failed required check needs a fix; this takes precedence over `BLOCKED` at the report level, but list every blocked row. Otherwise use `BLOCKED` when a required check or decision is unresolved. Use `READY` only when there are no confirmed blockers and every required check has passed or is genuinely not applicable. A non-blocking risk or style preference alone does not change the verdict. `READY` is readiness for the current task, not release approval.

Only ask a decision question after checking sources available in scope. Ask if the answer changes the behavior, implementation choice, or accepted risk. If multiple decisions are missing, ask about the earliest one that affects the rest; reassess after the reply.

See [repeatability fixtures](../../../evals/repeatability.md) for expected outcomes.

## Finish

In coaching mode, show the smallest fix and let the author make it. For review-only work, never push, merge or deploy. For implementation work, show the exact revision, checks, and residual risk before asking for release authorization; never treat an acknowledgment or silence as approval. If no blocker remains, stop.
