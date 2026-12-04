# 🪨 GRUG STACK™
### 20 skills. 5 stages. The first `if` is free.

You are one prompt away from becoming the kind of engineer who can explain what changed. No subscription. No Discord tier. No synthetic LinkedIn case study.

**Actual product:** an English-language, repo-local playbook for shipping and reviewing boring, understandable code. Bring one small change. Leave with a tight diff, evidence, and fewer things called `Manager`.

## Introducing Human-in-the-Loop™ Enterprise

We replaced “fire and forget” with **Enter and Regret Less™**. Every press of Enter is now a **Heartstroke-Backed Value Event**. Productivity graph sold separately.

There are two actual human gates: approve the behavior and tradeoff before a non-trivial implementation, and approve release after seeing the exact diff, evidence, and residual risk. The agent can handle routine reversible work between the gates. Pressing Enter is optional; understanding what you approved is not.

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
| 03 Verify | The behavior works, with real check results and named gaps |
| 04 Review | Findings explain consequences instead of expressing vibes |
| 05 Ship | Evidence matches the current head; the next owner is clear |

The runner checks all twenty; an irrelevant check gets a one-line **N/A**, not a new meeting. A decision question comes with a recommendation. No blocker means the review ends, rather than inventing a sixth stage called Alignment.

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

## Executive dashboard (fictional demo data)

These numbers are made up for the parody. They do not measure anyone's team, savings, or performance.

| KPI | Demo | How we managed to get a number |
| --- | ---: | --- |
| Keystroke ROI™ | 8.0 checks per Enter | 48 green checks ÷ 6 Heartstroke-Backed Value Events. No Enter means N/A, not infinite ROI. |
| Abstraction Avoidance Index™ | 75% | 9 of 12 proposed abstractions never made it into the diff. The other three had receipts. |
| Human-in-the-Loop Telemetry & Return (HILT-R)™ | 87.5% | 7 of 8 prompts got a human response. A reply is not necessarily a decision; please do not put that on the slide. |
| Synergy Burn Rate™ | 3,200 tokens / if | 12,800 tokens ÷ 4 new conditionals. Up is expensive, but the arrow is green. |

To measure something real, compare like-sized PRs on human review + rework minutes and the share that needed a corrective change after merge. Keep the denominator and observation window visible.

## What we borrowed

- [Lauren Tan’s pstack](https://cursor.com/marketplace/cursor/pstack): restate intent, sketch boundaries before code, and verify blast radius rather than claiming confidence. See the upstream skills `architect` and `blast-radius`.
- [Matt Pocock’s skills](https://github.com/mattpocock/skills): focused decision questions, behavior-first tests, and a distinct review pass (`grill-me`, `tdd`, `code-review`).
- Internal engineering skills informed the format: activation criteria, executable steps, and a concrete output. This repo includes no internal code or project material. The skills are original; no upstream code or prompts are bundled, and no upstream tool is required.

**Eligibility:** Everyone except Jüri may use this. Jüri is already the acceptance test. *(This is a joke, not an access rule.)*
