# Simplicity First

Count the decisions a reader has to understand. One generic function with several interacting modes can cost more to maintain than two direct functions. Keep the implementation small enough to explain in terms of today's requirements.

## Fixed rules

Trim the name, reject an empty result, and limit the trimmed string to 60 UTF-16 code units. Report the first problem. Compare the two snippets independently.

### Before

The caller has to inspect the rule representation, execution order, and stopping condition. No caller supplies a different set of rules.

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

## When an abstraction reduces work

Ask what would break if only one caller changed. If two operations must agree, give the decision one definition. Similar lines that happen to match today can remain separate.

A preview and a cleanup job must select exactly the same expired sessions. Give both the same snapshot and cutoff. Keep the clock, storage, and deletion outside the selection rule.

```ts
interface Session {
  id: string;
  expiresAtMs: number;
  isPinned: boolean;
}

function selectExpiredSessions(
  sessions: readonly Session[],
  nowMs: number,
): Session[] {
  return sessions.filter(
    (session) => !session.isPinned && session.expiresAtMs <= nowMs,
  );
}
```

Callers no longer need to know whether pinned sessions expire or what happens at the exact cutoff. A wrapper that merely forwards the same arguments to this function would add a name without removing another decision.

## Check the proposed design

- Remove a proposed option or layer mentally. Which current caller or guarantee fails?
- Keep a single-use boundary if it enforces a policy or shields callers from an unstable dependency. Pass only the capabilities the caller needs.
- Reject speculative extension points and configuration with no consumer. Preserve existing public entry points even if an internal path can be simplified.
