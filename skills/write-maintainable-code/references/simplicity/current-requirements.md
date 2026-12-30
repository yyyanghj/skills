# Solve the current problem

Every option adds at least one decision for the caller and more combinations to support. Start with the concrete path the current caller needs. Before adding an extension point, name the behavior that must vary or the guarantee it must enforce.

## Fixed rules

Trim the name, reject an empty result, and limit the trimmed string to 60 UTF-16 code units. Report the first problem. Compare the two snippets independently.

### Before

The reader has to inspect the rule representation, execution order, and stopping condition. No caller supplies a different set of rules.

```ts
interface NameRule {
  accepts(name: string): boolean;
  message: string;
}

const nameRules: NameRule[] = [
  { accepts: (name) => name.length > 0, message: "Name is required" },
  { accepts: (name) => name.length <= 60, message: "Name is too long" },
];

function validateProjectName(input: string): string | null {
  const name = input.trim();
  const failedRule = nameRules.find((rule) => !rule.accepts(name));
  return failedRule?.message ?? null;
}
```

### After

The checks and their priority are visible together. Adding a third fixed check takes one branch.

```ts
function validateProjectName(input: string): string | null {
  const name = input.trim();
  if (name.length === 0) return "Name is required";
  if (name.length > 60) return "Name is too long";
  return null;
}
```

If a validator promises **all** errors, accumulate them in order. An early return would silently change that contract.

A rule list earns its place when the order or selection of rules is itself input, or several consumers need to inspect the same rules.

## When a more expensive design is justified

An API may promise streaming input with bounded memory. Reading the whole input at once would shorten the function and violate that guarantee. Keep the streaming path and check peak memory against the stated limit. If the only reason for adding a second path is a guess about speed, measure the bottleneck first.

Remove a proposed mechanism mentally. What would fail for a current caller? Preserve public entry points and compatibility obligations even when simplifying the implementation behind them.
