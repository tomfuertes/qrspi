---
name: implement
description: "QRSPI step 5: Execute the plan. Each task is a checkable unit."
disable-model-invocation: true
argument-hint: <feature> [step number or range]
---

# /qrspi:implement — Execute

Feature: $ARGUMENTS

## Steps

1. Parse `$ARGUMENTS`: first token is feature name. Optional second token is step number or range (e.g., "3" or "3-5"). Default: all steps.
2. Read `./qrspi/<feature>/plan.md`. If missing, tell the user to run `/qrspi:plan` first and stop.
3. Read `./qrspi/<feature>/spec.md` for acceptance criteria reference.
4. Create a task list from the plan steps (TaskCreate for each).
5. For each step in order (or specified range):
   a. Mark task in_progress.
   b. Read the files listed in "Touch" to confirm current state.
   c. Execute the "Do" action.
   d. Run the "Verify" check.
   e. If verify fails: fix, re-verify, or stop and report.
   f. Mark task completed.
6. After all steps: run full verification against acceptance criteria from spec.md.
7. Report: steps completed, criteria met, any deviations from the plan with reasoning.

## Rules

- Follow the plan. Deviate only with stated reason.
- One step at a time. Do not batch unless the plan marks steps as parallelizable.
- If a verify step fails twice, stop and ask the user. Do not loop.
