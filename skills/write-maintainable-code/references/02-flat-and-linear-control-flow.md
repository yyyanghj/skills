# Flat and Linear Control Flow

A reader has to remember each open condition until its branch ends. Close cases that cannot continue, then show the main operation once. Keep nesting when it expresses a real scope, such as the lifetime of a resource.

## Flatten preconditions without changing behavior

Check edit permission before checking whether a document is locked. A caller without permission must get the same error regardless of lock state.

### Before

```ts
interface DocumentAccess {
  canEdit: boolean;
  isLocked: boolean;
}

function saveDocument(access: DocumentAccess, persist: () => void): void {
  if (access.canEdit) {
    if (!access.isLocked) {
      persist();
    } else {
      throw new Error("Document is locked");
    }
  } else {
    throw new Error("Edit permission required");
  }
}
```

### After

```ts
interface DocumentAccess {
  canEdit: boolean;
  isLocked: boolean;
}

function saveDocument(access: DocumentAccess, persist: () => void): void {
  if (!access.canEdit) throw new Error("Edit permission required");
  if (access.isLocked) throw new Error("Document is locked");

  persist();
}
```

Check the case where both guards apply. Reversing them would disclose lock state. Keep persistence errors visible to the caller and ensure the write occurs exactly once on the successful path.

## Name the decision hidden in an expression

Domestic shipping costs 500 cents, waived for members or orders of at least 5,000 cents. International shipping always costs 2,500 cents.

### Before

```ts
interface Order {
  isInternational: boolean;
  isMember: boolean;
  subtotalCents: number;
}

function shippingFeeCents(order: Order): number {
  return order.isInternational
    ? 2500
    : order.isMember || order.subtotalCents >= 5000
      ? 0
      : 500;
}
```

### After

```ts
interface Order {
  isInternational: boolean;
  isMember: boolean;
  subtotalCents: number;
}

function shippingFeeCents(order: Order): number {
  if (order.isInternational) return 2500;

  const qualifiesForFreeShipping = order.isMember || order.subtotalCents >= 5000;
  return qualifiesForFreeShipping ? 0 : 500;
}
```

Both versions use the same three rates. The final conditional now expresses a single choice. Keep the name local while the policy is used only here. Check domestic orders on both sides of the threshold and an international member order.

## Keep the order of work visible

- Read the entry point as a sequence of decisions and effects. Inline one-use helpers that only fetch a property or forward an argument. Keep helpers that own a policy or a meaningful operation.
- Use a direct loop when a chain of collection operations hides branching, repeated work, or accumulation. A single filter or map often says exactly what the code does.
- Keep dependent operations in order. For concurrent work, show where tasks start, where results join, and what happens if one fails. Preserve concurrency, cancellation, and cleanup when flattening a flow.
