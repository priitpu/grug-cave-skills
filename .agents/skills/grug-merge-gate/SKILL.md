---
name: grug-merge-gate
description: "Check the exact revision before a merge. Use in the ship stage of grug-stack or on its own when this check is needed."
---

# merge gate

## Run

Check the current PR head, target branch, required checks and review state. Recheck if the head changes. Never merge without release authorization or bypass gates.

## Return

Head SHA, base, check status, and merge readiness.

If the step is irrelevant, mark N/A and give a reason. If you need a decision, state the consequence and ask one question. Do not invent evidence or take actions outside the request.
