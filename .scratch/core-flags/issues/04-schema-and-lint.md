# 04 — `flags.yaml` parsing, validation, and `oe lint`

Status: ready-for-agent
Blocked by: 01

Spec: `../spec.md` — "`flags.yaml`" (all subsections), "Coding agents".

## What

`packages/schema` parses and validates `flags.yaml` and produces the normalized definition (type owned by `core`, issue 02; coordinate on the shape if 02 is not merged yet). `packages/cli` exposes `oe lint`.

## Acceptance criteria

- Parses every key in the spec example: `environments` (map with `localOverrides`), `codegen.out` (default `src/flags.gen.ts`), `context`, `segments`, `flags` (`description`, `expires`, `default`, `unit`, `salt`, `environments.<env>.rules`).
- Errors carry file, line, column, a stable error code, and a message.
- Lint **errors**:
  - Unknown environment under a flag; unknown attribute or segment in a `when`.
  - Operator not allowed for the attribute type; literal of the wrong type (including enum values not in `values`, invalid ISO dates, NaN / non-finite numbers).
  - `unit` not an `id` attribute; `unit` omitted while the context has zero or several `id` attributes and the flag has a `rollout` rule.
  - `rollout` outside 0–100; a rule with both or neither of `serve` / `rollout`.
  - `prd` enabling `localOverrides`.
  - Reserved keys `events` / `experiments` ("not yet supported").
  - Unknown keys anywhere.
- Lint **warnings**: `expires` in the past. Warnings never change the exit code.
- `oe lint` exits 0 with no errors, 1 with errors. `oe lint --json` prints `{ errors: [...], warnings: [...] }` with the fields above.
- Fixture tests for every error and warning.
