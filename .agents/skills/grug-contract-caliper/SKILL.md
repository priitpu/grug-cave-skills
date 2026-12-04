---
name: grug-contract-caliper
description: "Check API expectations at both sides of a boundary. Use in the verify stage of grug-stack or on its own when this check is needed."
---

# contract caliper

## Run

Compare implementation, written contract and caller assumptions. Check one valid request, one invalid input and one relevant failure; mark undocumented behavior as unknown.

## Return

A compact expected/observed contract table.

If the step is irrelevant, mark N/A and give a reason. If you need a decision, state the consequence and ask one question. Do not invent evidence or take actions outside the request.
