# 02 — Engine: rule evaluation and conformance runner

Status: ready-for-agent
Blocked by: 01

Spec: `../spec.md` — "Rules", "Engine", "Conformance suite", "Context attributes".

## What

In `packages/core`, the interpreter that evaluates one boolean flag for one environment and one context, plus the runner for `conformance/*.yaml`. Rollout/bucketing is issue 03; here a `rollout` rule may throw "not implemented".

## Design

- Define the **normalized definition** type in `core`: environments, context attribute types, segments, and per flag `type`, variants (implicit `true`/`false` for boolean), `default`, `unit`, `salt`, and per-environment ordered rules. Model rules over variants so non-boolean types can be added later without changing the shape. Rollout rules are stored as variant lists (see spec "Bucketing"). This is the data `schema` (issue 04) produces and `codegen` (issue 05) embeds. `core` never parses YAML.
- `evaluate(definition, env, flagKey, context) → { value, variant, reason, ruleIndex }`.
- `explain(definition, env, flagKey, context)` returns the same result plus a per-rule, per-condition trace (matched or not, and why: e.g. attribute not sent, bucket position vs threshold). Used by `oe eval` (issue 09).
- Reasons: `STATIC` (rule without `when` served), `TARGETING_MATCH` (rule with `when` served), `SPLIT` (rollout decided), `DEFAULT` (no rule matched or no env block), `ERROR`.

## Acceptance criteria

- First matching rule wins; `when` conditions are ANDed; `segment: <name>` expands to the segment's conditions.
- All operators from the spec table, per type: equals, `in`, `notIn`, `startsWith`, `endsWith`, `contains`, `gt`, `gte`, `lt`, `lte`. `date` values are `Date` and compared in UTC.
- A condition on an optional attribute that was not sent does not match.
- No env block or no match → `default` with `DEFAULT`.
- Zero dependencies.
- Conformance runner (a Vitest test in `core`): loads each `conformance/*.yaml` (`flags` fragment + `cases: [{ env, context, expect: { value, reason } }]`). The runner may use a YAML parser as a dev dependency, and may reuse issue 04's normalizer once it exists; until then a small test-only normalizer is fine.
- Conformance files covering every operator, segments, AND, first-match order, missing optional attributes, default fallback.
