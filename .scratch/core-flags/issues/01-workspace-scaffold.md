# 01 — pnpm workspace scaffold

Status: ready-for-agent
Blocked by: none

Spec: `../spec.md` — "Repository layout", "MVP scope".

## What

Create the pnpm workspace with the package layout from the spec, wired end to end with placeholder code, so later issues only add behaviour.

## Acceptance criteria

- `pnpm-workspace.yaml` with `packages/*` and `examples/*`.
- Packages `core`, `schema`, `codegen`, `cli` (all `private: true`) and `oe` (the only publishable one), depending on each other via `workspace:*`.
- The CLI name `oe` lives in one constant in `packages/cli` so it can be renamed.
- `packages/oe` builds with tsdown into:
  - `bin: oe` → CLI (prints help; commands added later).
  - `oe/runtime` export → contains only `packages/core`. A test or build check asserts no YAML library or CLI code is in the runtime bundle.
- ESM only, `"engines": { "node": ">=22" }`, TypeScript strict.
- Vitest runs across the workspace with one root command (`pnpm test`); also `pnpm build`, `pnpm typecheck`, `pnpm lint` if a linter is added.
- Empty `conformance/` directory and `examples/node-app/` stub (a minimal Node HTTP server, filled in by issue 08).
- `core` has zero runtime dependencies.

## Out of scope

Any flag behaviour. Publishing to npm.
