---
name: plan
description: "QRSPI step 4: Atomic implementation steps. The how. Each step is checkable."
disable-model-invocation: true
argument-hint: <feature> [extra constraints]
allowed-tools: Read Glob Grep Write AskUserQuestion
---

# /qrspi:plan — Implementation Steps

Feature: $ARGUMENTS

## Steps

1. Parse `$ARGUMENTS`: first token is feature name, remainder is extra constraints.
2. Read `./qrspi/<feature>/spec.md`. If missing, tell the user to run `/qrspi:spec` first and stop.
3. Read `./qrspi/<feature>/research.md` for the system map and constraints.
4. Re-read relevant source files from the system map to confirm current state.
5. Write `./qrspi/<feature>/plan.md` containing:
   - **Steps**: ordered list. Each step has: **Do** (imperative action), **Touch** (files created/modified), **Verify** (how to confirm it worked), **Criteria** (which acceptance criteria it advances).
   - **Dependency Order**: prerequisites between steps. Steps without deps can be parallelized.
   - **Risk Notes**: steps likely to cause merge conflicts, break tests, or require migrations.
6. Present the plan to the user via AskUserQuestion: "Ready to implement? Any steps to reorder, split, or remove?"

## Rules

- Every acceptance criterion from spec.md must map to at least one step. If not, the plan is incomplete.
- Steps must be atomic: one concern per step. "Refactor X and add Y" is two steps.
- Include verification for every step. Untested steps are unfinished steps.
