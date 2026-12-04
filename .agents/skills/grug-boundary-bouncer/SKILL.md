---
name: grug-boundary-bouncer
description: "Keep validation, domain rules, and serialization distinct. Use in the build stage of grug-stack or on its own when this check is needed."
---

# boundary bouncer

## Run

Validate untrusted input at the boundary, enforce business invariants where all callers share them, and map to an external payload last. Do not hide policy in format conversion.

## Return

The owner of each rule and one rejected-input test.

If the step is irrelevant, mark N/A and give a reason. If you need a decision, state the consequence and ask one question. Do not invent evidence or take actions outside the request.
