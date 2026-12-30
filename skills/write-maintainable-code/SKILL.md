---
name: write-maintainable-code
description: Design, write, refactor, and review code for simplicity and clarity. Use when planning a change, choosing an API or abstraction, implementing behavior, or assessing maintainability.
---

# Write Maintainable Code

Start with the requested behavior. Read the applicable repository instructions and trace the affected path from caller to result. For new code, inspect the integration point and nearby conventions. For a review, report findings without editing unless asked.

## Priority

Resolve conflicts in this order:

1. Correctness and current requirements.
2. Existing public contracts and repository conventions.
3. Language and community conventions.
4. Defaults in this skill.

Use the repository's file naming convention, then the language convention, then kebab-case.

## Apply these two principles to every change

### 1. Simplicity

Reduce the number of decisions a maintainer has to understand. Every new option, layer, or extension point adds rules, including how it interacts with the existing ones.

- Start with the most direct implementation that satisfies the current callers and constraints. Keep fixed rules in ordinary code until callers actually need to vary them.
- For each added mechanism, identify the requirement it serves. Try removing it. Keep it if removal loses a guarantee, duplicates a policy, or makes a real change harder.
- Before trading a direct solution for an optimization, identify the bottleneck or performance requirement. Check the result against it.

### 2. Clarity

Make it possible to follow the main path in one reading. A shorter expression can make every reader reconstruct decisions the author already made.

- Name values in domain terms, operations with precise verbs, and booleans as questions. Use consistent names and units for the same concept.
- Handle disqualifying conditions early. Keep the remaining steps in execution order and show where asynchronous work starts and completes. Preserve check order and cleanup on every exit.
- Prefer familiar constructs. Expand dense expressions into named decisions when that exposes intent. Keep a cohesive function intact if extracting helpers would scatter one line of reasoning.

When the two pull in different directions, compare what the reader must remember in each version. A few extra lines can clarify a rule without introducing a new concept.

## Use the other principles where they affect the change

| Principle | Decision |
| --- | --- |
| 3. Explicitness | Which facts affect the caller's choice? Expose dependencies, mutations, I/O, defaults, and registration at the point of use or in the contract. |
| 4. Orthogonality | Which choices should vary independently? Separate policy from mechanism, compose independent capabilities, and check that changing one leaves the others intact. |
| 5. Abstraction | What can callers safely stop knowing? Share a stable rule or isolate a volatile dependency. Allow similar code to evolve separately when it has different reasons to change. |
| 6. Local Reasoning | What else must a reader open to verify this code? Keep related decisions, state, and effects close. Remove pass-through layers that protect no boundary. |
| 7. State Modeling | Which combinations and transitions are valid? Encode those constraints in the data and give each mutable resource a clear owner. |
| 8. Failure | What can a caller still rely on after failure? Distinguish absence, failure, and uncertain outcomes. Preserve causes and handle errors where recovery decisions belong. |

## References

Read the relevant guidance when making the corresponding decision. Keep language-specific defaults scoped to that language.

| Decision | Reference |
| --- | --- |
| Adding a mechanism, option, shared rule, or layer | [Simplicity First](references/01-simplicity-first.md) |
| Organizing conditions, loops, callbacks, or execution order | [Flat and Linear Control Flow](references/02-flat-and-linear-control-flow.md) |
| Separating calculations, state, dependencies, or effects | [Simple and Predictable Functions](references/03-simple-and-predictable-functions.md) |
| Modeling state, classes, ownership, and lifetimes | [Data, Objects, Functions, and Classes](references/04-data-objects-functions-and-classes.md) |
| Handling external operations, absent results, errors, or retries | [Error Handling](references/05-error-handling.md) |
| Selecting behavior, registering handlers, or using dynamic features | [Explicit Dynamic Behavior](references/06-explicit-dynamic-behavior.md) |
| Writing or reviewing TypeScript | [TypeScript Conventions](references/07-typescript-conventions.md) |

## Verify the change

Trace a representative success path and a relevant boundary or failure case. For refactors, compare observable results, ordering, side effects, and errors. Call out any intentional behavior change. Run focused checks when available and state what remains unverified.

For reviews, connect each finding to a specific risk or unnecessary decision and suggest the smallest useful fix. Skip stylistic churn and unrelated cleanup. Use the principles to make decisions without reciting a checklist in the response.
