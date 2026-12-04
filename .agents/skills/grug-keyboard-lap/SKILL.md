---
name: grug-keyboard-lap
description: "Verify a changed UI in the browser for hierarchy, responsive layout, and keyboard use. Use for visual changes or interaction review during the verify stage."
---

# UI and keyboard lap

1. **Establish the baseline.** Use the approved frame, the shipped view, or the user's reference. Pick the one task the screen must make obvious. If no approved visual reference exists, distinguish a design recommendation from a defect.
2. **Look before reviewing code.** Open before and after at the same viewport and state. Check which element the eye reaches first, whether the title and action compete, and whether type, spacing, and alignment form a consistent hierarchy. For a typography complaint, name the exact element and inspect text size, line height, and tracking before changing it.
3. **Try the narrow view.** Check one representative desktop width and one narrow mobile width, including a long label. Look for overflow, awkward wrapping, clipped focus rings, and controls that disappear or move out of reach. Check contrast and read the actual screen, not just the CSS. For animation, verify pause and the system reduced-motion setting.
4. **Do the task without a mouse.** Walk it with Tab, Shift+Tab, activation, and Escape where applicable. Verify visible focus and where it goes after open, close, and failure. Check accessible names and state changes.
5. **Change one thing at a time.** Make the smallest adjustment that fixes the observation, then repeat the same check in the same viewport. A taste preference is not a blocker; report concrete user impact first.

Return the before/after revision or reference, widths and states checked, the specific visual or keyboard issue, and what was still unverified. If browser evidence is required but missing, report BLOCKED. If the check does not apply, report N/A with a reason. Do not invent screenshots or passing runs.
