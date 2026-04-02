---
name: research
description: "QRSPI step 2: Gather facts from the codebase. File signatures, constraints. No solutions."
disable-model-invocation: true
argument-hint: <feature> [extra context]
allowed-tools: Read Glob Grep Bash(git *) Bash(wc *) Bash(ls *) Write
---

# /qrspi:research — Gather Facts

Feature: $ARGUMENTS

## Steps

1. Parse `$ARGUMENTS`: first token is feature name, remainder is extra context.
2. Read `./qrspi/<feature>/queries.md`. If missing, tell the user to run `/qrspi:query` first and stop.
3. Every unanswered question is a research target. For each:
   - Read relevant files. Capture function signatures, type definitions, config shapes.
   - Note file paths, line numbers, and exact identifiers — not summaries.
   - Check `git log` for recent changes in relevant areas.
4. Write `./qrspi/<feature>/research.md` containing:
   - **Findings**: for each query — the question, what the codebase reveals (with `file:line` refs), and confidence (high/medium/low).
   - **System Map**: key files, modules, and interfaces the feature will touch, each with its role and current state.
   - **Constraints Discovered**: hard limits found in code — API contracts, schema shapes, test fixtures, performance budgets, deps.
   - **Still Unknown**: questions the codebase cannot answer.
5. If "Still Unknown" is non-empty, surface those to the user before moving on.

## Rules

- No design proposals. No "we should." Only "here is what exists."
- Cite `file:line` for every claim. Uncited claims are opinions, not research.
