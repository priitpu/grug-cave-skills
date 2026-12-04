---
name: grug-scope-fence
description: "Keep drive-by refactors out of a focused change. Use in the intent stage of grug-stack or on its own when this check is needed."
---

# scope fence

## Run

List affected entry points and explicitly exclude unrelated cleanup. If a necessary cross-cutting change cannot be kept small, explain why before editing.

## Return

A short in-scope/out-of-scope list.

If the step is irrelevant, mark N/A and give a reason. If you need a decision, state the consequence and ask one question. Do not invent evidence or take actions outside the request.
