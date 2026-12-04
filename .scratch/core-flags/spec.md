# Spec: core feature flags (v1)

Status: draft. First agreed in a design session on 2026-12-04, then refined in a grilling session the same day (decisions Q1–Q37, recorded inline below). Scope is now split into an **MVP** (milestone 1) and later milestones; sections marked _(after MVP)_ are design direction, not commitments for the MVP.

`oe` is a placeholder name for the CLI and package, kept until the end of the MVP. Keep it in one constant so it can be renamed.

The core term is **flag**, for every value type, not only booleans. This matches OpenFeature, flagd, Flipt, GO Feature Flag, and LaunchDarkly. A flag's possible values are its **variants** (the OpenFeature evaluation result field is `variant`).

See `user-guide.md` for the MVP from a user's point of view.

## Problem

Small teams (2–20 developers) that cannot use SaaS have to self-host heavy feature-flag platforms. In those tools a flag is created in a UI and then referenced from code by a string key, so the two sides drift without anyone noticing:

- Flag keys are bare strings; a typo silently returns the default.
- Targeting attributes are defined one way in the UI and sent another way from code.
- Flag changes do not go through code review.
- Dead flags stay in the code because nobody knows where they are still used.
- Forcing a flag value in tests or locally needs mocks or network calls.

## Goal

An open-source (MIT), TypeScript-first feature-flag tool focused on developer experience:

- Works with no infrastructure at all; a server is an optional upgrade.
- One file in the repo is the source of truth for flags, attributes, and rules.
- Mistakes in keys, attributes, or rules are compile-time or lint-time errors.
- Fully operable from a CLI, by a developer or by a coding agent.

Success after six months: the author runs it in production on a Node.js server, and a few outside teams use it.

## Users

Developers define and operate flags. There is no non-technical user in v1.

## MVP scope (milestone 1)

In:

- `flags.yaml` format and its JSON Schema, `oe init`, `oe lint` (with `--json`), `oe generate` (with `--check`), `oe eval`, `oe override`.
- Boolean flags only, but in the variant model so other types can be added without format changes.
- The evaluation engine and bucketing, `flagsFor()`, `withFlags()`, local overrides, the `onEvaluate` hook.
- The conformance suite.

Runtime: **Node.js server only**, Node ≥ 22, ESM-only package. No edge, no Bun.

Out of the MVP (moved later): cookie overrides, `--watch` and `oe dev`, `--json`/`--dry-run` on every command, the server, `doctor`, `retire`, the OpenFeature provider, edge runtimes.

## Model

**The repo is the source of truth. The server only holds overrides on top of it.**

```
effective value = server override (if any), otherwise the config in the repo
```

- `flags.yaml` in the repo holds the schema and the rules for every environment.
- `oe generate` turns it into TypeScript that evaluates flags in-process.
- Without a server, that is the whole system: changing a flag is a commit and a deploy. This is the MVP.
- _(after MVP)_ With a server, `oe push` sends the YAML up so the server knows the schema, and operators can override a flag at runtime without deploying. The override is temporary state; `oe state pull` writes it back to `flags.yaml` so the repo records the final decision.

The YAML never lives on the server as the primary copy, and nothing is pulled from the server at build time. Builds are reproducible from the commit alone.

## `flags.yaml`

```yaml
environments:
  dev: { localOverrides: true }
  stg: {}
  prd: {}

codegen:
  out: src/flags.gen.ts

context:
  userId:   { type: id }
  plan:     { type: enum, values: [free, pro] }
  email:    { type: string, optional: true }
  signupAt: { type: date, optional: true }

segments:
  internal: { email: { endsWith: "@company.com" } }

flags:
  newCheckout:
    type: boolean
    description: New checkout flow
    expires: 2027-03-01
    default: false
    unit: userId
    environments:
      stg:
        rules:
          - serve: true
      prd:
        rules:
          - when: { segment: internal }
            serve: true
          - when: { userId: { in: [u_42, u_77] } }
            serve: true
          - when: { plan: pro }
            rollout: 10
```

### Environments

- A user-declared map from name to capabilities. `oe init` writes `dev`, `stg`, `prd`.
- Capabilities, all off by default:
  - `localOverrides`: the SDK honours `.oe/overrides.json`. `oe init` turns it on for `dev` only.
  - `cookieOverrides` _(after MVP)_.
- `oe lint` **fails** if `prd` enables `localOverrides`. At runtime the SDK also refuses to read the overrides file in an environment that does not enable it.
- `oe lint` rejects an environment name under a flag that is not in the map.
- A flag with no block for an environment returns its `default` there.
- `dev` is an ordinary environment, not a special case; only its capabilities differ.
- The app reads its environment from `OE_ENV`. A missing or undeclared value is an error at startup, never a silent fallback to defaults.
- Preview and other ephemeral deployments reuse a declared environment (for example `OE_ENV=stg`).

### Validation

`flags.yaml` is validated in layers:

1. **Editor**: the package ships `schema.json` (JSON Schema for the file's structure). `oe init` writes `# yaml-language-server: $schema=./node_modules/oe/schema.json` at the top of `flags.yaml`, so VS Code (YAML extension) and JetBrains autocomplete keys and flag structural errors while typing. A per-project schema that also knows declared attributes and enum values is a later option.
2. **`oe lint`**: everything the schema cannot check (references, operator and literal types, unit rules, unsafe `prd` settings). Errors look like compiler output: `file:line:col`, a stable error code, the valid alternatives, and "Did you mean" suggestions for attribute, segment, environment, and key names. Lint never rewrites the file.
3. **`oe generate`** runs lint first and refuses to write on errors; CI runs `oe generate --check` and `tsc`.

YAML pitfalls: the file is parsed as YAML 1.2 (so `no`/`yes` are strings). A literal whose parsed type does not match the attribute type is a lint error with a fix hint, for example an `id` written as `007` ("quote it: \"007\""). Values are never coerced.

### Codegen

- `codegen.out` sets where the generated file is written. Default: `src/flags.gen.ts`.
- The MVP emits `.ts` only. Emitting `.js` + `.d.ts` is a possible later option.

### Context attributes

| Type | TypeScript type | YAML literal |
|---|---|---|
| `id` | `string` | string |
| `enum` | union of `values` | one of `values` |
| `string` | `string` | string |
| `number` | `number` (finite; lint rejects NaN) | number |
| `date` | `Date` | ISO 8601, compared in UTC |
| `boolean` | `boolean` | `true` / `false` |

### Flags

- `type` is required. Values follow OpenFeature: `boolean`, `string`, `number`, `object`. The MVP accepts only `boolean`; lint reports the others as not yet supported.
- `default` is the value the code treats as safe.
- Variants: a boolean flag's variants are implicitly `true` and `false`. Other types _(after MVP)_ declare named variants, use variant names in `default` and `serve`, and split with weights:

  ```yaml
  buttonColor:
    type: string
    variants: { red: "#FF0000", blue: "#0000FF" }
    default: red
    environments:
      prd:
        rules:
          - when: { plan: pro }
            serve: blue
          - split: { red: 50, blue: 50 }
  ```

  In the MVP the keys `variants` and `split` are reserved and reported as not yet supported.
- `unit` names the attribute a rollout buckets by. It must be an `id` attribute. It may be omitted only when the context declares exactly one `id` attribute; otherwise lint requires it.
- `salt` is optional and defaults to the flag key. Set it only to keep buckets stable across a rename or to reshuffle users on purpose.
- `expires`: when past, `oe lint` warns and never fails, so an expiry cannot block a hotfix deploy. _(after MVP)_ `oe doctor` reports it and exits non-zero only with `--strict`.
- The keys `events` and `experiments` are reserved; `oe lint` reports them as not yet supported.
- _(after MVP)_ A top-level `retired:` list holds tombstones; see Flag cleanup.

### Rules

- An ordered list per flag per environment. The first matching rule decides the value.
- `when`: conditions joined by AND. For OR, write two rules. No nested groups.
- A rule ends in `serve: <value>` or, for boolean flags, `rollout: <0–100>` (the percentage that gets `true`; shorthand for a two-variant split).
- No rule matches: the flag returns `default`.
- A condition on an optional attribute that was not sent does not match.
- A `rollout` rule whose `unit` value was not sent does not match; evaluation continues with the next rule.
- `segment: <name>` refers to a named condition set declared under `segments`.
- Targeting specific units needs no extra syntax: `userId: { in: [...] }`. Long lists belong in a segment.

Operators depend on the attribute type; a mismatch is a lint error.

| Attribute type | Operators |
|---|---|
| `enum`, `id` | equals, `in`, `notIn` |
| `string` | equals, `in`, `notIn`, `startsWith`, `endsWith`, `contains` |
| `number`, `date` | equals, `gt`, `gte`, `lt`, `lte` |
| `boolean` | equals |

### Bucketing

- A unit's position is `murmur3_x86_32("<flag key>:<salt>:<unit value>", seed 0) % 10000` over the UTF-8 bytes, giving 0–9999. The hash is implemented in pure TypeScript and pinned by test vectors.
- A `rollout: p` rule is stored as the variant list `[{ value: true, weight: p × 100 }, { value: false, weight: 10000 − p × 100 }]`. A unit gets the first variant whose cumulative weight exceeds its position, so `rollout: 10` gives `true` to positions 0–999.
- Raising a rollout from 10 to 25 keeps the original 10 percent in.
- The per-flag salt keeps the same users from always landing in the early group.
- The stored format and the hash are written for a weighted list of variants, with boolean as the two-variant case, so non-boolean flags and experiments can be added later without reshuffling users.

## Engine

- Written in-house, with zero dependencies. The rule language is small enough that JsonLogic or another general engine would add translation without removing work, and the exact semantics (missing optional attributes, rollout units) must be ours.
- The generated file contains **types plus the rules as data**; one shared interpreter evaluates them. Rules are not compiled to `if` statements. The same interpreter will evaluate server overrides later, so repo rules and overrides cannot diverge.
- Each evaluation produces `{ value, variant, reason, ruleIndex }`. `reason` uses OpenFeature's vocabulary: `STATIC`, `TARGETING_MATCH`, `SPLIT`, `DEFAULT`, `ERROR`. For boolean flags `variant` is `"true"` or `"false"`.
- The engine can also return a step-by-step trace of which rules and conditions matched, used by `oe eval`.

### Conformance suite

- `conformance/*.yaml` at the repo root. Each file holds a `flags.yaml` fragment and a list of cases `{ env, context, expect: { value, reason } }`, including bucketing cases (for example, a 10 → 25 ramp keeps the first group).
- Unversioned in the MVP. The TypeScript engine must pass all of it; a future generator for another language runs the same suite.

## Generated code and SDK

```bash
oe generate          # flags.yaml -> src/flags.gen.ts
oe generate --check  # CI: fail if flags.gen.ts does not match flags.yaml
```

There is no `--watch` in the MVP; rerun `oe generate` after editing `flags.yaml`.

```ts
import { flagsFor } from "./flags.gen";

const flags = flagsFor({ userId, plan });   // wrong or missing attribute: compile error
if (flags.newCheckout) { ... }
```

- `flagsFor()` is the primary API: typed, synchronous, in-process, framework-agnostic.
- The generated file contains the rules for every environment; the app selects one at startup from `OE_ENV`. One build runs everywhere.
- The generated file is committed. CI runs `oe generate --check`.
- Evaluation runs on a Node.js server with no network call on the request path. Values are passed to the client as props or in the response; there is no browser SDK that loads rules.
- `onEvaluate(fn)` is exported from the generated file. It registers an optional synchronous hook receiving `{ flag, value, variant, reason, ruleIndex, env }`, for logging or OpenTelemetry, and later for exposure logging.
- _(after MVP)_ With a server configured, the SDK additionally receives overrides (streaming, falling back to polling) and applies them over the generated rules. If the server is unreachable, the app runs on the generated rules plus the last overrides it received.

### Explaining an evaluation

```bash
$ oe eval newCheckout --env prd --context '{"userId":"u_1","plan":"pro"}'
newCheckout = true   (reason: SPLIT, rule #3)
  rule #1 segment internal        ✗ email not sent
  rule #2 userId in [u_42, u_77]  ✗
  rule #3 plan = pro              ✓ bucket 731 < 1000 → true
```

`oe eval` evaluates from `flags.yaml` directly (no generate needed), validates the context against the declared attributes, and supports `--json`. It catches rules that are valid but do not do what the author meant.

### Testing and local development

- `withFlags({ newCheckout: true }, fn)` forces values in unit tests, with no network. It is scoped with `AsyncLocalStorage`, so parallel tests do not leak into each other. Keys and values are typed.
- `oe override <flag>=<value>` writes to `.oe/overrides.json` (gitignored); `oe override --clear <flag>` removes the entry. The SDK reads the file **once at startup**, so the app must restart to pick up a change. Running the app with `node --watch` or `tsx watch` covering `.oe/` makes that automatic.
- _(after MVP)_ A signed cookie forces values in end-to-end tests and previews. The secret comes from `OE_COOKIE_SECRET`; startup fails if an environment enables `cookieOverrides` and the secret is unset. `oe cookie <flag>=<value>` mints a cookie.

## OpenFeature

- OpenFeature's API uses string keys and an untyped context, which is exactly what this tool removes, so it is not the primary API.
- The MVP only keeps the door open: the context must map onto OpenFeature's `EvaluationContext`, and `reason` uses the same vocabulary.
- _(after MVP, milestone 2 or 3)_ An `oe/openfeature` provider wraps the same engine. It validates the context at runtime and returns `reason: ERROR` with OpenFeature's standard error codes (`INVALID_CONTEXT`, `FLAG_NOT_FOUND`) and calls `onEvaluate`. Only `flagsFor()` gives full type safety.
- _(on demand)_ A typed codegen target over an OpenFeature client (`codegen.target: openfeature`).
- Not adopted: flagd's flag format (no typed attribute schema; JsonLogic is hard to review). A later `oe export --flagd` stays possible.

## Server _(after MVP)_

A single binary (TypeScript compiled with Bun) backed by Postgres. Postgres is the only supported database. The server has no web UI in v1. It must run the same engine as the SDK, which keeps OFREP possible later (not in v1).

It stores, per environment: the pushed schema, the overrides, and an audit log. Each environment keeps its own pushed schema, because staging usually runs newer code than production.

### Schema sync

- `oe push --env <env>` runs in CI before the deploy step and sends `flags.yaml`. Push is the only way schema reaches the server; there is no auto-registration.
- Push only adds. A flag absent from the file is not deleted; removal goes through `retired:` tombstones (see Flag cleanup). This keeps branches from deleting each other's flags and makes rollbacks harmless.
- The server rejects a push that would break an active override (for example, removing an attribute that an override's rule uses). A rejected push fails the pipeline.
- Push warns when the change touches a flag that is currently overridden, because the change has no effect until the override is cleared.
- An app never depends on push having happened: a flag the server does not know evaluates from the generated rules.

### Overrides

- An override replaces the whole configuration of one flag in one environment. Fields are not merged.
- `oe kill <flag>` forces the flag to its `default`. `oe rollout <flag> <pct>` and `oe state apply <file>` set other overrides. Changes reach connected SDKs within seconds, by streaming with a polling fallback.
- Each write carries the version of the state it was based on; a stale write is rejected.
- `oe status` lists overridden flags, how they differ from the repo, who set them, and when. Its table output must be readable by a person, since there is no UI.
- `oe state pull` writes active overrides into `flags.yaml` for a pull request. `oe override clear <flag>` returns the flag to the repo's configuration.
- `oe log` reads the audit log by flag or environment.

### Access

- Token only, no user accounts. Each environment has an SDK token (read overrides) and an admin token (push, set overrides).
- Tokens can be named after their holder so the audit log identifies who acted.

## Flag cleanup _(after MVP)_

- `oe doctor` reports expired flags, flags at 100 percent for a long time, flags declared but unused, and differences between the repo and the server.
- `oe retire <flag> --as <value>` removes the flag from `flags`, adds a permanent tombstone `{ key, value }` to the top-level `retired:` list, and regenerates; the compiler then reports every remaining use.
- Pushing a tombstone marks the flag retired on the server. A push from an old branch that still declares the flag is rejected.
- `oe lint` fails if a key is in both `flags` and `retired` (this catches bad merges). Retired keys are never reused.

## Coding agents

- MVP: `oe lint --json` and `oe eval --json` return machine-readable output. _(after MVP)_ every command supports `--json`, and commands that change state support `--dry-run` and print a diff.
- The repo ships a skill file describing how to add, ramp, and retire a flag.
- The whole loop (edit YAML, lint, generate, typecheck, test) runs offline.

## Commands

| Group | MVP | After MVP |
|---|---|---|
| Setup | `init` | `dev` |
| Code | `lint`, `generate`, `eval`, `override` | `doctor`, `retire`, `cookie`, `flag add` |
| Server | | `push`, `status`, `kill`, `rollout`, `state apply`, `state pull`, `override clear`, `log` |

## Repository layout

A pnpm workspace. Users install a single npm package.

```
pnpm-workspace.yaml
packages/
  core/      # engine + bucketing; zero dependencies          (private)
  schema/    # parse + validate flags.yaml, lint rules         (private)
  codegen/   # flags.yaml -> flags.gen.ts                      (private)
  cli/       # init / lint / generate / override               (private)
  oe/        # the only published package: bundles the others,
             #   exposes `bin: oe` and the `oe/runtime` entry
conformance/ # *.yaml cases, run against packages/core
examples/
  node-app/  # dogfooding Node app, linked with workspace:*
```

- Internal packages are `private: true` and depend on each other with `workspace:*`.
- `packages/oe` is bundled with tsdown. The `oe/runtime` bundle contains only `core`: no YAML parser or CLI code reaches the app. `core` can be published on its own later by dropping `private`.
- Tests use Vitest.
- Node ≥ 22, ESM-only (Node 22.12+ can `require()` ESM, so CommonJS apps still work).

## Milestones

1. **MVP**: everything under "MVP scope" above. Usable with no server on Node.js.
2. Server on Postgres: `push`, overrides, `status`, `state pull`, `override clear`, `log`, tokens. Cookie overrides. OpenFeature provider (or in 3).
3. `doctor` and `retire`.

## Out of scope for v1

- Web UI.
- Experiments: exposure logging, events, metrics, statistics.
- Non-boolean flags (`string`, `number`, `object` via variants); the format is ready for them.
- A browser SDK that evaluates rules.
- Edge runtimes and Bun as app runtimes.
- OFREP on the server.
- Languages other than TypeScript. The YAML format, engine, and conformance suite should allow adding another language as one more generator.
- Approvals, roles, SSO, multi-tenancy.
- Nested AND/OR condition groups.

## Open details

For after the MVP:

- How OpenFeature's single `targetingKey` maps to per-flag `unit` attributes in the provider.
- Retiring a flag that has an active override: reject the tombstone push, or clear the override.
- The server in general: Postgres schema, token rotation, audit log contents, the UX of a rejected stale write.
- Whether `oe dev` can use an embedded Postgres (PGlite) so local use of the server needs no database install. Not yet verified with Bun.

## Background

A market scan on 2026-12-04 found no open-source tool that combines a typed, repo-first schema with a small self-hosted runtime. The closest are Vercel Flags (code-first with dashboard sync, but SaaS and limited to Next.js and SvelteKit), Flipt v2 (single binary and Git-backed, but no maintained TypeScript typing and a non-OSI licence), and GO Feature Flag with the OpenFeature CLI (open source, but codegen covers keys only and there is no admin API). No surveyed tool validates server-side rules against the attributes declared in code.
