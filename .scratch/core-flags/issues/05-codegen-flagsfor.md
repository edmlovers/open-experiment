# 05 — `oe generate` and `flagsFor()`

Status: ready-for-agent
Blocked by: 02, 04

Spec: `../spec.md` — "Generated code and SDK", "Codegen", "Environments", "Engine".

## What

`packages/codegen` turns the normalized definition into `flags.gen.ts`; `packages/cli` exposes `oe generate` and `oe generate --check`.

## Acceptance criteria

- The generated file contains types plus the definition as data, imports the interpreter from `oe/runtime`, and does not compile rules into `if` statements.
- `flagsFor(context)`:
  - The context type is generated from `context`: required vs optional, enum unions, `Date` for `date`, `string` for `id`. Wrong or missing attributes and unknown enum values are compile errors.
  - Returns an object with one `boolean` property per flag; an unknown flag name is a compile error.
  - Synchronous, no network.
- Environment selection from `OE_ENV` on first use of the generated module: a missing or undeclared value throws a clear error (never falls back to defaults).
- Output path from `codegen.out`. Output is deterministic (stable ordering, no timestamps) and passes `tsc --strict`.
- `oe generate` runs lint first and refuses to write on lint errors.
- `oe generate --check` writes nothing and exits 1 if the file on disk differs from what would be generated.
- Type-level tests (e.g. `expectTypeOf` / `@ts-expect-error`) for the compile-error guarantees.
