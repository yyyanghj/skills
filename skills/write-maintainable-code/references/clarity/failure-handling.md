# Make failure part of the contract

Decide what the caller can rely on when an operation fails. A missing result, a known rejection, and an unknown outcome support different decisions. Preserve the distinction through the API.

## Give absence a precise meaning

For this endpoint, 404 means the description is absent. A successful response contains text, including the empty string. A network error, a failed body read, and any other non-success status must remain failures.

```ts
async function loadDescription(url: URL): Promise<string | null> {
  const response = await fetch(url);
  if (response.status === 404) return null;
  if (!response.ok) {
    throw new Error(`Could not load description (HTTP ${response.status})`);
  }

  return response.text();
}
```

Catching every exception and returning `null` would tell callers that a description is missing even when its existence is unknown. Let failures propagate until a caller can decide what to do.

## Treat errors as values when callers need to inspect them

Use the existing error model. For an expected rejection that changes the next action, preserve a machine-readable reason. Use a result union when callers need to handle each outcome explicitly. Keep unexpected faults on the repository's normal error path.

```ts
type Reservation =
  | { ok: true; remaining: number }
  | { ok: false; reason: "insufficient-stock"; available: number };

function calculateReservation(available: number, requested: number): Reservation {
  if (!Number.isSafeInteger(available) || available < 0) {
    throw new RangeError("Invalid stock count");
  }
  if (!Number.isSafeInteger(requested) || requested <= 0) {
    throw new RangeError("Invalid request quantity");
  }

  if (requested > available) {
    return { ok: false, reason: "insufficient-stock", available };
  }
  return { ok: true, remaining: available - requested };
}
```

This calculation makes no writes. A rejected request reports current availability. Invalid counts violate the input contract. Keep the two cases distinct even if the UI eventually displays a message for both.

## Recover where the decision belongs

- Validate known preconditions before irreversible work. Release owned resources on every exit, even when another layer handles recovery.
- Add context where it explains the failed operation. Preserve the original cause, for example with `new Error(message, { cause: error })`. Avoid logging the same failure at every layer.
- After a timeout, a write may already have succeeded. Reconcile the result or use a supported idempotency key before replaying. Limit retries to transient failures, use backoff, and respect cancellation.
