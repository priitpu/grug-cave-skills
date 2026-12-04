---
name: grug-fixture-quarantine
description: "Make tests independent of run order. Use in the verify stage of grug-stack or on its own when this check is needed."
---

# fixture quarantine

## Run

Give each test its own fixtures or reset state explicitly. Keep timestamps and randomness controlled; use obviously synthetic values. Verify the case alone and alongside its neighbours.

## Return

Fixture lifetime and the two run results.

If the step is irrelevant, mark N/A and give a reason. If you need a decision, state the consequence and ask one question. Do not invent evidence or take actions outside the request.
