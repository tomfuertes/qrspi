---
name: query
description: "QRSPI step 1: State intent and surface questions before building. Prevents vibe-searching."
disable-model-invocation: true
argument-hint: <feature> [extra context]
allowed-tools: Read Glob Grep Write AskUserQuestion
---

# /qrspi:query — State Intent

Feature: $ARGUMENTS

## Steps

1. Parse `$ARGUMENTS`: first token is feature name, remainder is extra context.
2. Scan the codebase for signals related to the feature (Glob/Grep for relevant files, patterns, existing implementations). Spend no more than 2 minutes exploring.
3. Create `./qrspi/<feature>/` if it does not exist.
4. Write `./qrspi/<feature>/queries.md` containing:
   - **Intent**: one paragraph — what the user wants and why.
   - **Open Questions**: numbered list. Each states what is unknown, why it matters, and where the answer might live.
   - **Scope Boundaries**: what this feature is NOT (anti-goals).
5. Present the queries to the user via AskUserQuestion. Ask them to answer what they can, flag what needs research, and confirm scope boundaries.
6. Update `queries.md` with the user's answers inline.

## Rules

- No solutions. No design. Only questions.
- If the feature is trivial (fewer than 3 questions), say so and suggest skipping to /qrspi:spec.
- Max 15 questions. Prioritize if you have more.
