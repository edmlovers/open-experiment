# 07 — Local overrides: `oe override` and the SDK side

Status: ready-for-agent
Blocked by: 05

Spec: `../spec.md` — "Testing and local development", "Environments".

## Acceptance criteria

- `oe override <flag>=<true|false>` writes `.oe/overrides.json` at the project root; `oe override --clear <flag>` removes the entry. Unknown flag or non-boolean value is an error. With no arguments it lists current overrides.
- The runtime reads `.oe/overrides.json` **once at startup**, only if the current environment has `localOverrides: true`. In any other environment the file is ignored, even if present.
- No file watching.
- Overrides for flags not in the definition are ignored with a single warning.
- Precedence: `withFlags` > local override > rules. Reason for a local override: `STATIC`.
- Tests: override honoured in `dev`, ignored in `prd` with the file present, malformed JSON fails at startup with a clear message.
