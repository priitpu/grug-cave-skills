---
name: grug-failure-path-tour
description: "Review a change through its recovery paths. Use in the review stage of grug-stack or on its own when this check is needed."
---

# failure path tour

## Run

Trace the happy path and one failure at each boundary. Check whether retry is safe, partial data is recoverable, and messages tell users what to do next.

## Return

A failure-to-recovery map with missing cases.

If the step is irrelevant, mark N/A and give a reason. If you need a decision, state the consequence and ask one question. Do not invent evidence or take actions outside the request.
