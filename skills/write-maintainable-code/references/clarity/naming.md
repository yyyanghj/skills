# Name the intent

Name values with domain nouns, operations with precise verbs, and predicates as questions. Readers should be able to distinguish related concepts without tracing their definitions. Use familiar syntax so the domain rule receives the attention.

## Give a condition its domain name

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

## Make differences visible

An amount called `total` leaves the currency unit and calculation stage open to interpretation. `subtotalCents` distinguishes it from a total after discounts. Carry units consistently across the boundary. Omit words already clear from the surrounding scope.

Keep an obvious one-step condition inline. A name like `isValid` for a test of membership alone hides the specific fact that the reader needs. Avoid a naming-only rewrite when the existing name is already precise.
