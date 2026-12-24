# TypeScript for API and UI contracts

TypeScript checks JavaScript types before runtime. Use strict mode and let types express which states and operations are legal. A type assertion such as `raw as Visit` gives the compiler a claim about a value. Runtime validation is still needed for JSON from HTTP, sockets, forms, or models.

| Concept | Practice |
| --- | --- |
| Structural typing | A value can be compatible because its fields match the expected shape. |
| Narrowing | Use a real guard on an `unknown` value before reading fields. |
| Discriminated unions | Give each UI state a literal tag and require the fields available in that branch. |
| Generics | Give a reusable helper type parameters when its input and output shape retain a meaningful relationship. |
| Optional and nullable fields | Deliberately model omitted data, explicit `null`, and known values at API boundaries. |

[TypeScript handbook on narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)

```ts
type ReviewScreen =
  | { kind: "loading" }
  | { kind: "ready"; visitId: string; version: number }
  | { kind: "conflict"; latestVersion: number }
  | { kind: "error"; message: string };

function status(screen: ReviewScreen): string {
  switch (screen.kind) {
    case "loading":
      return "Loading visit";
    case "ready":
      return "Ready for review";
    case "conflict":
      return "This visit changed. Refresh before deciding.";
    case "error":
      return screen.message;
    default: {
      const unhandled: never = screen;
      return unhandled;
    }
  }
}
```

## Exercise

Add a `submitting` variant and make the compiler point out the missing case. Write an input parser for a WebSocket event by starting from `unknown` and checking the event type, fields, status enum, and numeric version. Add a test that sends a truncated event and then an event with an unexpected state.
