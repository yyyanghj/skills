# Explicit Dynamic Behavior

A maintainer should be able to find which behavior runs, how it was selected, and when it takes effect. Keep registration in a visible setup path. Imports, decorators, and constructors that silently register work make execution depend on initialization order.

## Closed choices with different inputs

Keep each variant's input next to the branch that uses it. Narrow the tag and let the compiler check the remaining cases.

```ts
type TextChange =
  | { kind: "append"; text: string }
  | { kind: "replace"; text: string }
  | { kind: "clear" };

function applyChange(current: string, change: TextChange): string {
  switch (change.kind) {
    case "append":
      return current + change.text;
    case "replace":
      return change.text;
    case "clear":
      return "";
    default:
      change satisfies never;
      throw new Error("Unsupported text change");
  }
}
```

Add a variant without a branch. The `never` check should fail at compile time. A default throw alone would only catch the omission at runtime. Validate external data before dispatch. The type check cannot validate a payload at runtime.

## Uniform operations

Prefer a direct branch when cases differ in control flow, effects, or error handling. A fixed table can also make selection explicit when every entry has the same contract and the entire mapping fits in one place.

```ts
type Direction = "ascending" | "descending";

const compareNumbers = {
  ascending: (a, b) => a - b,
  descending: (a, b) => b - a,
} satisfies Record<Direction, (a: number, b: number) => number>;

function sortNumbers(values: readonly number[], direction: Direction): number[] {
  return [...values].sort(compareNumbers[direction]);
}
```

Here the keys are closed and the comparators operate on finite numbers. A new direction requires a new entry. Both examples use TypeScript 4.9 or later for `satisfies`. Avoid indexing a handler table with an unchecked string or spreading registration across modules.

## Open extension points

Use a registry only when implementations really are supplied independently. Register them explicitly, define what happens for duplicate and unknown keys, and keep the order observable. Reject unsupported inputs before invoking an effect. Prefer ordinary calls over reflection, prototype mutation, and runtime method synthesis when they express the same behavior.
