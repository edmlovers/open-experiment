# 04 — `flags.yaml` parsing, validation, and `oe lint`

Status: ready-for-agent
Blocked by: 01

Spec: `../spec.md` — "`flags.yaml`" (all subsections, especially "Validation"), "Coding agents".

## What

`packages/schema` parses and validates `flags.yaml` and produces the normalized definition (type owned by `core`, issue 02; coordinate on the shape if 02 is not merged yet). `packages/cli` exposes `oe lint`.

## Acceptance criteria

- Parses as YAML 1.2 (e.g. the `yaml` package's default), keeping node positions.
- Parses every key in the spec example, including the required flag `type`: `environments` (map with `localOverrides`), `codegen.out` (default `src/flags.gen.ts`), `context`, `segments`, `flags` (`description`, `expires`, `default`, `unit`, `salt`, `environments.<env>.rules`).
- Errors carry file, line, column, a stable error code, and a message. Messages list the valid alternatives (e.g. allowed operators) and add "Did you mean" suggestions (edit distance) for attribute, segment, environment, and key names. Lint never rewrites the file.
- Lint **errors**:
  - Unknown environment under a flag; unknown attribute or segment in a `when`.
  - Operator not allowed for the attribute type; literal of the wrong type (including enum values not in `values`, invalid ISO dates, NaN / non-finite numbers).
  - `unit` not an `id` attribute; `unit` omitted while the context has zero or several `id` attributes and the flag has a `rollout` rule.
  - `rollout` outside 0–100; a rule with both or neither of `serve` / `rollout`.
  - `prd` enabling `localOverrides`.
  - Reserved keys `events`, `experiments`, `variants`, `split`, and any `type` other than `boolean` ("not yet supported").
  - A literal whose parsed YAML type does not match the attribute type (e.g. unquoted `007` for an `id`), with a fix hint ("quote it"). Never coerce.
  - Unknown keys anywhere.
- Lint **warnings**: `expires` in the past. Warnings never change the exit code.
- `oe lint` exits 0 with no errors, 1 with errors. `oe lint --json` prints `{ errors: [...], warnings: [...] }` with the fields above.
- `schema.json`: a JSON Schema for the file's structure, generated from or kept in sync with the parser's types (a test asserts every fixture accepted by the parser is accepted by the schema). Shipped in the published `oe` package at `oe/schema.json`.
- Fixture tests for every error and warning.
