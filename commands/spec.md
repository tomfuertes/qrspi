---
name: spec
description: "QRSPI step 3: Define the behavioral delta. Acceptance criteria. What changes, not how."
disable-model-invocation: true
argument-hint: <feature> [extra constraints]
allowed-tools: Read Write AskUserQuestion
---

# /qrspi:spec — Define the Delta

Feature: $ARGUMENTS

## Steps

1. Parse `$ARGUMENTS`: first token is feature name, remainder is extra constraints.
2. Read `./qrspi/<feature>/research.md`. If missing, tell the user to run `/qrspi:research` first and stop.
3. Read `./qrspi/<feature>/queries.md` for intent and scope boundaries.
4. Write `./qrspi/<feature>/spec.md` containing:
   - **Behavioral Delta**: what changes from the user's perspective. Before/After for each behavior.
   - **Acceptance Criteria**: numbered. Each is observable, scoped to one behavior, and independent of implementation approach.
   - **Boundary Conditions**: edge cases, error states, explicitly out-of-scope behaviors.
   - **Constraints**: from research + extra arguments.
5. Present the spec to the user via AskUserQuestion: "Does this match what you want to build? What is wrong or missing?"
6. Revise based on feedback. The spec is done when the user approves.

## Rules

- What, not how. No implementation details, file paths, or function names.
- Each acceptance criterion must be falsifiable. "It should be fast" is not a criterion. "P95 response < 200ms" is.
