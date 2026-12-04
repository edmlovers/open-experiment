# 09 — `oe eval`

Status: ready-for-agent
Blocked by: 02, 03, 04

Spec: `../spec.md` — "Explaining an evaluation", "Engine".

## What

A CLI command that evaluates one flag for one environment and context straight from `flags.yaml` and explains the result rule by rule.

## Acceptance criteria

- `oe eval <flag> --env <env> --context '<json>'`. Also accepts `--context-file <path>`.
- Reads and lints `flags.yaml` (no generate needed); lint errors abort with the usual output.
- Validates the context against the declared attributes: unknown attribute, missing required attribute, wrong type, or unknown enum value is an error. `date` values are ISO 8601 strings in the JSON.
- Uses `explain()` from `core` (issue 02). Human output: the result line (`value`, `reason`, matching rule) followed by one line per rule and condition showing ✓/✗ and why, including the bucket position for rollouts. Rules after the deciding rule are not shown.
- `--json` prints `{ flag, env, value, variant, reason, ruleIndex, trace }`.
- Ignores local overrides and `withFlags`: it explains the repo's rules only.
- Exit codes: 0 on success, 1 on any error.
