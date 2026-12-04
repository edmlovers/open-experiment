# 06 — `withFlags()` and `onEvaluate()`

Status: ready-for-agent
Blocked by: 05

Spec: `../spec.md` — "Testing and local development", "Generated code and SDK".

## Acceptance criteria

- `withFlags(values, fn)` exported from the generated file:
  - `values` is typed: only known flag keys, boolean values.
  - Scoped with `AsyncLocalStorage`; supports sync and async `fn`, returns `fn`'s result; nested calls merge with the inner one winning.
  - Two concurrent `withFlags` scopes (e.g. `Promise.all`) do not see each other's values.
  - Forced values take precedence over local overrides and rules; reason `STATIC`.
- `onEvaluate(fn)` exported from the generated file:
  - Registers one synchronous hook receiving `{ flag, value, reason, ruleIndex, env }`; calling it again replaces the hook; returns an unregister function.
  - Called once per flag read on the object returned by `flagsFor` (evaluate lazily per property, or eagerly and report each; pick one and document it).
  - An exception thrown by the hook is caught and does not change the flag value.
