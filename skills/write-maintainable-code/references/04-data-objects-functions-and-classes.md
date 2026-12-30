# Data, Objects, Functions, and Classes

Model which states can exist before choosing how to organize methods. Each impossible combination allowed by the model forces every consumer to defend against it.

## Represent mutually exclusive states directly

For a single request, only success carries a value and only failure carries an error. Independent flags and optional fields let a request be both pending and complete. A tagged union describes exactly what each reader can rely on.

```ts
type RequestState =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "ready"; count: number }
  | { status: "failed"; error: Error };

function describeRequest(state: RequestState): string {
  switch (state.status) {
    case "idle":
      return "No request yet";
    case "loading":
      return "Loading";
    case "ready":
      return String(state.count);
    case "failed":
      return state.error.message;
  }
}
```

Zero is a valid result. The tag determines whether a count exists. If the UI must retain a previous result during refresh, model that state explicitly. The union constrains individual values. The code accepting responses must still prevent a stale response from replacing a newer result.

## Keep lifecycle rules with the resource owner

Default to plain data, factory functions when needed, and standalone operations that take the primary value first. Group related types and operations in a module. Avoid classes used as namespaces and inheritance hierarchies for shared behavior.

Use a class only when an instance must own state, identity, resources, or a lifecycle across calls. Here several event listeners share a lifetime. One signal is enough to remove them all, even if the caller no longer holds their individual references.

```ts
class SubscriptionGroup {
  private readonly controller = new AbortController();

  subscribe(target: EventTarget, event: string, listener: EventListener): void {
    const { signal } = this.controller;
    if (signal.aborted) throw new Error("Subscription group is closed");
    target.addEventListener(event, listener, { signal });
  }

  close(): void {
    this.controller.abort();
  }
}
```

Keep setup explicit. Pass dependencies directly and avoid I/O hidden in constructors or decorators. Prefer composition and narrow contracts to parent hooks or abstract base classes.
