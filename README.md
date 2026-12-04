# 🪨 GRUG STACK™
### A five-stage workflow for agent-assisted software delivery

GRUG STACK is a repo-local toolkit for scoping, implementing, verifying, and reviewing changes. It includes 20 focused skills and one entry point that runs them in sequence.

## Human approval

For non-trivial implementation, agree on the intended behavior, main tradeoff, and verification plan before editing. Before release, review the exact revision, check results, and remaining risks. The agent can handle routine, reversible work between those decisions. Approval requires an explicit decision; a reply or keypress alone does not count.

## Start here

Copy `.agents/skills/` into the target repo without overwriting existing skills. In Codex, invoke `$grug-stack` and name the task. Or ask any agent that can read the checkout to follow [the workflow](.agents/skills/grug-stack/SKILL.md). No installs or external calls required to read the skills.

```text
$grug-stack Review this PR. Keep it read-only. Work through every stage,
ask only when the answer changes the outcome, and report at most three findings.
```

| Stage | What the agent has to prove |
| --- | --- |
| 01 Intent | What changes, what stays put, and which repo pattern fits |
| 02 Build | The diff is small and the rule lives in the right place |
| 03 Verify | The behavior is supported by test results and known gaps |
| 04 Review | Findings identify consequences and propose actionable fixes |
| 05 Ship | Evidence matches the current head; the next owner is clear |

The runner evaluates all twenty checks and marks irrelevant ones **N/A** with a reason. When a decision changes the outcome, it asks one question and gives a recommendation. The review ends when there are no outstanding blockers.

## The catalogue

### 01 / Intent
- [grug-intent-distiller](.agents/skills/grug-intent-distiller/SKILL.md) · Turn a request into an observable change
- [grug-scope-fence](.agents/skills/grug-scope-fence/SKILL.md) · Keep drive-by refactors out of a focused change
- [grug-pattern-radar](.agents/skills/grug-pattern-radar/SKILL.md) · Find an existing implementation worth copying
- [grug-decision-receipt](.agents/skills/grug-decision-receipt/SKILL.md) · Record a consequential tradeoff without writing a novel

### 02 / Build
- [grug-diff-compressor](.agents/skills/grug-diff-compressor/SKILL.md) · Shrink a diff without deleting behavior
- [grug-name-it-what-it-does](.agents/skills/grug-name-it-what-it-does/SKILL.md) · Replace vague names with domain language
- [grug-boundary-bouncer](.agents/skills/grug-boundary-bouncer/SKILL.md) · Keep validation, domain rules, and serialization distinct
- [grug-state-minimizer](.agents/skills/grug-state-minimizer/SKILL.md) · Avoid synchronizing derived UI state

### 03 / Verify
- [grug-regression-magnet](.agents/skills/grug-regression-magnet/SKILL.md) · Turn a reproducible defect into a check
- [grug-fixture-quarantine](.agents/skills/grug-fixture-quarantine/SKILL.md) · Make tests independent of run order
- [grug-contract-caliper](.agents/skills/grug-contract-caliper/SKILL.md) · Check API expectations at both sides of a boundary
- [grug-keyboard-lap](.agents/skills/grug-keyboard-lap/SKILL.md) · Verify that a changed UI works without a mouse

### 04 / Review
- [grug-roast-to-repair](.agents/skills/grug-roast-to-repair/SKILL.md) · Give review feedback someone can act on
- [grug-failure-path-tour](.agents/skills/grug-failure-path-tour/SKILL.md) · Review a change through its recovery paths
- [grug-evidence-auditor](.agents/skills/grug-evidence-auditor/SKILL.md) · Separate what was tested from what was inferred
- [grug-review-stop-button](.agents/skills/grug-review-stop-button/SKILL.md) · End the review when material feedback is exhausted

### 05 / Ship
- [grug-pr-coauthor](.agents/skills/grug-pr-coauthor/SKILL.md) · Create a PR description reviewers can scan
- [grug-merge-gate](.agents/skills/grug-merge-gate/SKILL.md) · Check the exact revision before a merge
- [grug-rollback-stunt-double](.agents/skills/grug-rollback-stunt-double/SKILL.md) · Make reversibility concrete before a deployment
- [grug-handoff-one-liner](.agents/skills/grug-handoff-one-liner/SKILL.md) · Hand off tested work without making people read a scroll

## Measuring outcomes

Start with comparable PRs. Record the repository, change size, sample count, observation window, and whether the workflow was used. There is no measured baseline yet.

| Metric | Definition |
| --- | --- |
| Human review and rework time | Median minutes a person spends reviewing and requesting or making corrections per PR. Exclude unattended agent and CI time. |
| Post-merge correction rate | Share of merged PRs that need a corrective change or revert within a fixed follow-up window. |
| HILT-R (Human-in-the-Loop Response Rate) | Required decision requests that receive an explicit response, divided by all required decision requests. Report the counts and distinguish approval from rejection. |
| Check coverage | Applicable checks backed by evidence, divided by all applicable checks. Report blocked and not-applicable checks separately. |

Compare review time and correction rate together: a faster review is not an improvement if more defects escape. Use decision response rate and check coverage to diagnose where the workflow stalls or lacks evidence.

## References and influences

- [Lauren Tan’s pstack](https://cursor.com/marketplace/cursor/pstack): restate intent, sketch boundaries before code, and verify blast radius rather than claiming confidence. See the upstream skills `architect` and `blast-radius`.
- [Matt Pocock’s skills](https://github.com/mattpocock/skills): focused decision questions, behavior-first tests, and a distinct review pass (`grill-me`, `tdd`, `code-review`).
- Internal engineering skills informed the format: activation criteria, executable steps, and a concrete output. This repo includes no internal code or project material. The skills are original; no upstream code or prompts are bundled, and no upstream tool is required.

