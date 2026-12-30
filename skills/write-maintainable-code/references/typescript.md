# TypeScript Conventions

Follow the precedence in SKILL.md. Keep project conventions and existing public contracts intact. Avoid unrelated style edits.

## Make the contract easy to read

- Prefer `interface` for plain objects and public object contracts. Use `type` for unions, tuples, intersections, mapped types, and other type composition.
- Declare exported signatures and boundary types explicitly. Infer obvious locals. Avoid aliases that only repeat a one-use local shape.
- Prefer a direct shape or tagged union to a generic that callers must mentally evaluate. Use generics when they preserve a meaningful relationship between inputs and outputs.
- Use `function` declarations for module-level functions and arrow functions for callbacks. Prefer named exports, ESM imports, and explicit extensions when the runtime requires them.
- Avoid unnecessary `void` prefixes. If a promise intentionally runs in the background, make its failure handling explicit. A `void` prefix alone does not handle rejection.

## Validate untrusted input

Accept `unknown` and establish each property before reading it. Optional chaining handles nullish values but cannot establish that an unknown object has a particular key. A type assertion would leave the runtime input unchecked.

```ts
interface User {
  id: string;
  name: string;
}

function parseUser(input: unknown): User {
  if (typeof input !== "object" || input === null || Array.isArray(input)) {
    throw new TypeError("Expected a user object");
  }
  if (!("id" in input) || typeof input.id !== "string") {
    throw new TypeError("Expected a string id");
  }
  if (!("name" in input) || typeof input.name !== "string") {
    throw new TypeError("Expected a string name");
  }

  return { id: input.id, name: input.name };
}
```

This parser accepts decoded JSON objects with two string fields and discards extra fields. Add domain checks only when the contract requires them. For repeated or complex validation, reuse the repository's schema library. Reserve `any` for a deliberate, temporary escape hatch with a clear removal path.
