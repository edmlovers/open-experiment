# 08 — `oe init` and the example Node app

Status: ready-for-agent
Blocked by: 05, 06, 07, 09

Spec: `../spec.md` — "Commands"; `../user-guide.md` (the whole guide).

## What

`oe init`, then prove the MVP end to end by following the user guide in `examples/node-app`.

## Acceptance criteria

- `oe init` creates `flags.yaml` starting with `# yaml-language-server: $schema=./node_modules/oe/schema.json` (environments `dev: { localOverrides: true }`, `stg`, `prd`; one example flag), runs generate, and adds `.oe/` to `.gitignore`. It refuses to overwrite an existing `flags.yaml`.
- `examples/node-app`: a plain Node HTTP server using `flagsFor`, with a Vitest test using `withFlags`, linked to `oe` via `workspace:*`.
- An end-to-end test drives the built CLI through user-guide steps 1–10 in a temp directory: init, edit flags, lint (good and bad), `oe eval`, generate, `--check` failing after an edit, override in `dev`, override ignored in `prd`, startup failure without `OE_ENV`.
- Fix `user-guide.md` wherever the real behaviour differs from it.
