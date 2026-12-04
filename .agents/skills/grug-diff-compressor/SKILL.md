---
name: grug-diff-compressor
description: "Shrink a diff without deleting behavior. Use in the build stage of grug-stack or on its own when this check is needed."
---

# diff compressor

## Run

Remove unrelated formatting and speculative helpers. Keep reused logic only if it reduces real duplication or clarifies an invariant. Do not trade clarity for line count.

## Return

A focused diff and one sentence per justified new abstraction.

If the step is irrelevant, mark N/A and give a reason. If you need a decision, state the consequence and ask one question. Do not invent evidence or take actions outside the request.
