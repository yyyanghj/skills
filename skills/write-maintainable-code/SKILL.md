---
name: write-maintainable-code
description: Design, write, refactor, and review code for simplicity and clarity. Use when planning a change, choosing an API or abstraction, implementing behavior, or assessing maintainability.
---

# Write Maintainable Code

Identify the requested behavior and read the applicable repository instructions. Trace the existing path from caller to result. For new code, inspect the integration point and nearby conventions. For a review, report findings without editing unless asked.

Use both goals below. Read the guides that match the decisions in this task. Apply the examples in the language and idioms of the project.

## Simplicity

Reduce the number of rules a maintainer has to learn and the interactions they must account for. For each proposed mechanism, ask what would break if you left it out.

| Decision | Apply this principle |
| --- | --- |
| Whether to add a feature, option, or layer | [Solve the current problem](references/simplicity/current-requirements.md). Introduce flexibility only when a caller or constraint needs it. |
| How features should interact | [Keep independent choices orthogonal](references/simplicity/orthogonality.md). Changing one choice should leave unrelated behavior intact. |
| Whether to share code or introduce an interface | [Abstract a stable decision](references/simplicity/abstraction.md). Name the knowledge callers can safely forget. |
| How to represent data, transitions, or resource ownership | [Model valid states](references/simplicity/state-modeling.md). Remove combinations consumers would otherwise have to rule out. |

## Clarity

Let a reader trace the path from input to effect without reconstructing missing decisions. A few extra lines can make a rule easier to see without adding a new concept.

| Decision | Apply this principle |
| --- | --- |
| How to arrange branches, callbacks, or asynchronous steps | [Keep the main flow visible](references/clarity/control-flow.md). Show the order of work and the conditions that stop it in one place. |
| How to express a calculation or condition | [Name the intent](references/clarity/naming.md). Let readers recognize the decision and its units. |
| Which behavior a caller needs to see | [Make behavior explicit](references/clarity/explicitness.md). Expose dependencies, effects, and selection rules. |
| Where to put state and helpers | [Keep reasoning local](references/clarity/local-reasoning.md). Keep the facts needed to verify one decision together. |
| What to do when an operation fails | [Make failure part of the contract](references/clarity/failure-handling.md). Preserve what the caller needs to decide what to do next. |

## Apply and verify

Prioritize correctness and current requirements. Preserve existing public contracts and repository conventions, then follow language conventions before applying these defaults. For TypeScript, read [TypeScript conventions](references/typescript.md). Default to kebab-case for file names only when no convention applies.

Trace a representative success path and a relevant boundary or failure case. For refactors, compare results, ordering, side effects, and errors. Run focused checks when available. Identify intentional behavior changes and anything left unverified.

Keep feedback proportional to the change. Tie review findings to a concrete risk or a decision the reader has to reconstruct. Suggest the smallest useful fix and avoid unrelated style edits.
