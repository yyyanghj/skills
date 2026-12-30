# Abstract a stable decision

A useful abstraction lets a caller ignore a detail without losing information needed to act correctly. Before extracting code, identify the rule it owns or the boundary it protects. Check that the caller can use its contract without reading its body.

## One policy shared by two callers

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

## Similar code with different owners

A sign-up form trims a display name. A search field trims a query. Both currently call `trim()`. If the search syntax later treats leading whitespace as meaningful, changing one must leave the other alone. Keep those calls independent. A shared `normalizeText` would make each caller responsible for knowing which rules belong to the other.

## A boundary can be useful with one caller

A single caller can justify an adapter when it translates vendor-specific outcomes into a stable contract. A useful adapter lets the caller distinguish absence from an outage without knowing provider error codes. Preserve the cause of unexpected errors. If the adapter forwards arguments and leaks every vendor detail, check what removing it would actually cost.
