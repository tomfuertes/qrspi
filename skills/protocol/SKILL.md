---
name: protocol
description: >
  QRSPI protocol: Query, Research, Spec, Plan, Implement.
  Background knowledge for structured feature development.
  Auto-loads when working with ./qrspi/ artifacts or QRSPI skills.
user-invocable: false
---

# QRSPI Protocol

Five-step feature development. Each step produces an artifact in `./qrspi/<feature>/`. Each artifact is the next step's input. The human reviews and advances.

| Step | Artifact | Produces | Rule |
|------|----------|----------|------|
| `/qrspi:query <feature>` | `queries.md` | Questions that must be answered | No solutions. Only questions. |
| `/qrspi:research <feature>` | `research.md` | Facts, signatures, constraints | No opinions. Only observations. |
| `/qrspi:spec <feature>` | `spec.md` | Behavioral delta + acceptance criteria | What, not how. |
| `/qrspi:plan <feature>` | `plan.md` | Ordered atomic implementation steps | How, not what. Each step checkable. |
| `/qrspi:implement <feature>` | (code changes) | Executed plan | Follow the plan. Deviate only with reason. |

## Conventions

- `./qrspi/<feature>/` is a working directory, not documentation. Delete after merge.
- Code is the source of truth. Specs are disposable scaffolding.
- Extra arguments after the feature name are additional constraints: `/qrspi:spec auth "must keep v1 compat"`
- The human decides when to advance. Each checkpoint is a review opportunity.
- If a prerequisite artifact is missing, tell the user which step to run first.
