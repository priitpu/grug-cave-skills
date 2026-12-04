---
name: grug-state-minimizer
description: "Avoid synchronizing derived UI state. Use in the build stage of grug-stack or on its own when this check is needed."
---

# state minimizer

## Run

Identify the authoritative input. Derive values during rendering when possible and use effects only to synchronize with an external system. Demonstrate that edits and resets stay consistent.

## Return

One source of truth and one state transition test.

If the step is irrelevant, mark N/A and give a reason. If you need a decision, state the consequence and ask one question. Do not invent evidence or take actions outside the request.
