# Keep reasoning local

To verify one decision, a reader should need the local code and the contracts it calls. Keep values that must agree near the code that updates them. Give independent policies their own boundaries so callers can rely on the result without reading their implementation.

## Keep related updates together

An order summary counts units and gross revenue for paid lines only. A reviewer needs to verify that both totals include exactly the same lines. Two independent traversals would require comparing their filters.

```ts
interface OrderLine {
  isPaid: boolean;
  quantity: number;
  unitPriceCents: number;
}

interface Summary {
  units: number;
  revenueCents: number;
}

function summarizePaidLines(lines: readonly OrderLine[]): Summary {
  const summary: Summary = { units: 0, revenueCents: 0 };

  for (const line of lines) {
    if (!line.isPaid) continue;

    summary.units += line.quantity;
    summary.revenueCents += line.quantity * line.unitPriceCents;
  }

  return summary;
}
```

The accumulator belongs to one invocation. The single guard explains both totals, and no other caller can observe an intermediate result. A direct filter or map remains a good fit for a single transformation.

## Keep a meaningful boundary

A checkout must reject an incomplete shipping address. The checkout code needs to know the outcome. The details of address validation can change independently.

```ts
interface Address {
  street: string;
  city: string;
  country: string;
}

function isAddressComplete(address: Address): boolean {
  return [address.street, address.city, address.country].every(
    (field) => field.trim().length > 0,
  );
}

function submitOrder(address: Address, placeOrder: () => void): void {
  if (!isAddressComplete(address)) throw new Error("Incomplete address");
  placeOrder();
}
```

Completeness here means all three fields have content. Deliverability would require a separate check. The predicate gives that policy a name even with one caller. Extracting a helper for each individual property would make the same check harder to inspect.

When choosing a boundary, try reading the caller without opening the helper. Keep the helper if its contract answers the caller's question. Inline it if understanding the next line still requires reconstructing its body.
