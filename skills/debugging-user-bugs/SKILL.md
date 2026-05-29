---
name: debugging-user-bugs
description: Debug user-reported bugs by reproducing from the user's perspective, diagnosing root cause by working through the stack from UI down, and validating the fix with the same steps. Use when a user reports a bug, when investigating a regression, or when an issue is filed that describes unexpected behavior from a user's point of view.
---

# Debugging User-Reported Bugs

A three-phase discipline: Reproduce, Diagnose, Validate.

## Phase 1: Reproduce

Walk the same steps the user walked. See what they saw.

1. Read the bug report. Extract the exact sequence of actions the user took.
2. Reproduce the issue from the user's perspective. Use the same interface they used — for a desktop app, launch it and follow the steps; for a website, use Playwright or a browser; for a CLI, run the same commands.
3. If you cannot reproduce the issue, say so. Report what you tried and what differed from the user's description. Some "bugs" are misunderstandings of application state or intent — reproducing from the user's seat reveals this.
4. Once reproduced, capture the errant behavior precisely: what was expected, what actually happened, and under what conditions.

**Do not** skip to the code. A bug you cannot reproduce is a bug you cannot verify a fix for.

## Phase 2: Diagnose

Start at the UI observation and work down through the stack.

1. Identify the layer where the symptom is visible (the view, the panel, the rendered output).
2. Ask: what is the most likely cause at the layer directly below this one? Check there first. It might be a display bug — wrong value shown, stale state rendered, missing condition.
3. If the immediate layer is not the cause, go one layer deeper. Repeat. Each layer has its own failure modes:
   - **UI layer**: stale bindings, missing re-renders, wrong conditional, accessibility label vs. displayed value
   - **Coordinator/Controller layer**: cached stale state, wrong event routing, race condition, missing refresh after mutation
   - **Bridge/FFI layer**: type mismatch, serialization error, method not called, wrong argument order
   - **Core/Engine layer**: logic error, off-by-one, wrong data structure, invariant violation
4. When you find a possible cause, go one layer further. The first thing you find may itself be a symptom of a deeper root cause. Keep going until you reach a layer where the cause is self-contained — nothing below it is producing the wrong input.
5. You may need to fix symptoms at multiple layers. But the root must be found before any fix is committed.

**Do not** guess and patch. **Do not** fix a symptom without checking if something deeper caused it. **Do not** start at the core and work up — you'll waste time on code that isn't involved.

## Phase 3: Validate

The fix is not complete until you can walk the same reproduction steps and get the intended result.

1. Re-run the exact steps from Phase 1. The errant behavior must be gone.
2. The expected behavior must be present — not just "no error," but the correct outcome a user would see.
3. If the fix required changes at multiple layers, verify each layer's output, not just the final UI.
4. Check adjacent behavior. The fix should not break anything the reproduction steps didn't cover — run existing tests, check nearby features.

**Do not** declare a fix complete based on a unit test alone. The user's steps are the acceptance test. A unit test proves the code works in isolation; the user's steps prove it works in reality.

## Rules of This Discipline

- Reproduce first, always. No reproduction, no diagnosis.
- Work from the UI down, not from the core up.
- When you find a cause, go one layer deeper before fixing.
- Validate with the same steps that exposed the bug.
- If you cannot reproduce, say so. Do not assume the bug exists.
- If the root cause spans multiple layers, fix all of them. Do not leave a deeper cause unaddressed.
- A fix is not done until a user walking the same steps gets the intended result.
