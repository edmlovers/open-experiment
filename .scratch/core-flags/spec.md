# Spec: core feature flags (v1)

Status: draft, agreed in a design session on 2026-12-04. Items under "Assumed defaults" were proposed and not objected to, but never explicitly confirmed.

`oe` is a placeholder name for the CLI and package. Keep it in one constant so it can be renamed after milestone 1.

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

Success after six months: the author runs it in production, and a few outside teams use it.

## Users

Developers define and operate flags. There is no non-technical user in v1.

## Model

**The repo is the source of truth. The server only holds overrides on top of it.**

```
effective value = server override (if any), otherwise the config in the repo
```

- `flags.yaml` in the repo holds the schema and the rules for every environment.
- `oe generate` turns it into static TypeScript that evaluates flags in-process.
- Without a server, that is the whole system: changing a flag is a commit and a deploy.
- With a server, `oe push` sends the YAML up so the server knows the schema, and operators can override a flag at runtime without deploying. The override is temporary state; `oe state pull` writes it back to `flags.yaml` so the repo records the final decision.

The YAML never lives on the server as the primary copy, and nothing is pulled from the server at build time. Builds are reproducible from the commit alone.

## `flags.yaml`

```yaml
environments: [dev, stg, prd]

context:
  userId: { type: id }
  plan:   { type: enum, values: [free, pro] }
  email:  { type: string, optional: true }

segments:
  internal: { email: { endsWith: "@company.com" } }

flags:
  newCheckout:
    description: New checkout flow
    expires: 2027-03-01
    default: false
    environments:
      stg:
        rules:
          - serve: true
      prd:
        rules:
          - when: { segment: internal }
            serve: true
          - when: { plan: pro }
            rollout: 10
```

### Environments

- A user-declared list. `oe init` writes `dev`, `stg`, `prd`.
- `oe lint` rejects an environment name under a flag that is not in the list.
- A flag with no block for an environment returns its `default` there.
- `dev` is an ordinary environment, not a special case.
- The app reads its environment from `OE_ENV`. A missing or undeclared value is an error at startup, never a silent fallback to defaults.
- Preview and other ephemeral deployments reuse a declared environment (for example `OE_ENV=stg`). The server does not create environments dynamically.

### Flags

- Boolean only in v1. `default` is the value the code treats as safe.
- `expires` feeds `oe doctor`.
- The keys `events` and `experiments` are reserved; `oe lint` reports them as not yet supported.

### Rules

- An ordered list per flag per environment. The first matching rule decides the value.
- `when`: conditions joined by AND. For OR, write two rules. No nested groups.
- A rule ends in `serve: true|false` or `rollout: <0–100>` (the percentage that gets `true`).
- No rule matches: the flag returns `default`.
- A condition on an optional attribute that was not sent does not match.
- `segment: <name>` refers to a named condition set declared under `segments`.

Operators depend on the attribute type; a mismatch is a lint error.

| Attribute type | Operators |
|---|---|
| `enum`, `id` | equals, `in`, `notIn` |
| `string` | equals, `in`, `notIn`, `startsWith`, `endsWith`, `contains` |
| `number`, `date` | equals, `gt`, `gte`, `lt`, `lte` |
| `boolean` | equals |

### Bucketing

- A unit's position is `hash(flag key + per-flag salt + unit value)` mapped to 0–9999.
- Raising a rollout from 10 to 25 keeps the original 10 percent in.
- A per-flag salt keeps the same users from always landing in the early group.
- The stored format and the hash are written for a weighted list of variants, with boolean as the two-variant case, so enum flags and experiments can be added later without reshuffling users.

## Generated code and SDK

```bash
oe generate          # flags.yaml -> src/flags.gen.ts; --watch for development
```

```ts
import { flagsFor } from "./flags.gen";

const flags = flagsFor({ userId, plan });   // wrong or missing attribute: compile error
if (flags.newCheckout) { ... }
```

- The generated file is static code containing the rules for every environment; the app selects one at startup. One build runs everywhere.
- The generated file is committed. CI fails if it does not match `flags.yaml`.
- Evaluation runs on the server side (Node and edge runtimes) with no network call on the request path. Values are passed to the client as props; there is no browser SDK that loads rules.
- With a server configured, the SDK additionally receives overrides (streaming, falling back to polling) and applies them over the generated rules. If the server is unreachable, the app runs on the generated rules plus the last overrides it received.

### Testing and local development

- `withFlags({ newCheckout: true }, fn)` forces values in unit tests, with no network.
- `oe override <flag>=<value>` forces a value on one developer's machine.
- A signed cookie forces values in end-to-end tests and previews.

## Server (optional)

A single binary (TypeScript compiled with Bun) backed by Postgres. Postgres is the only supported database. The server has no web UI in v1.

It stores, per environment: the pushed schema, the overrides, and an audit log.

### Schema sync

- `oe push --env <env>` runs in CI before the deploy step and sends `flags.yaml`.
- Push only adds. A flag absent from the file is not deleted; removal goes through `oe retire` in two steps (retire, then removal on a later push). This keeps branches from deleting each other's flags and makes rollbacks harmless.
- The server rejects a push that would break an active override (for example, removing an attribute that an override's rule uses). A rejected push fails the pipeline.
- Push warns when the change touches a flag that is currently overridden, because the change has no effect until the override is cleared.
- An app never depends on push having happened: a flag the server does not know evaluates from the generated rules.

### Overrides

- An override replaces the whole configuration of one flag in one environment. Fields are not merged.
- `oe kill <flag>` forces the flag to its `default`. `oe rollout <flag> <pct>` and `oe state apply <file>` set other overrides. Changes reach connected SDKs within seconds.
- Each write carries the version of the state it was based on; a stale write is rejected.
- `oe status` lists overridden flags, how they differ from the repo, who set them, and when. Its table output must be readable by a person, since there is no UI.
- `oe state pull` writes active overrides into `flags.yaml` for a pull request. `oe override clear <flag>` returns the flag to the repo's configuration.
- `oe log` reads the audit log by flag or environment.

### Access

- Token only, no user accounts. Each environment has an SDK token (read overrides) and an admin token (push, set overrides).
- Tokens can be named after their holder so the audit log identifies who acted.

## Flag cleanup

- `oe doctor` reports expired flags, flags at 100 percent for a long time, flags declared but unused, and differences between the repo and the server.
- `oe retire <flag> --as <value>` removes the flag from `flags.yaml` and regenerates; the compiler then reports every remaining use.

## Coding agents

- Every command supports `--json` and returns machine-readable errors.
- Commands that change state support `--dry-run` and print a diff.
- The repo ships a skill file describing how to add, ramp, and retire a flag.
- The whole loop (edit YAML, lint, generate, typecheck, test) runs offline.

## Commands

| Group | Commands |
|---|---|
| Setup | `init`, `dev` |
| Code | `lint`, `generate`, `doctor`, `retire`, `override` |
| Server | `push`, `status`, `kill`, `rollout`, `state apply`, `state pull`, `override clear`, `log` |

## Milestones

1. `flags.yaml` format, `lint`, `generate`, the evaluation core, the SDK, `withFlags`, local and cookie overrides. Usable with no server.
2. Server on Postgres: `push`, overrides, `status`, `state pull`, `override clear`, `log`, tokens.
3. `doctor` and `retire`.

## Out of scope for v1

- Web UI.
- Experiments: exposure logging, events, metrics, statistics.
- Enum and JSON flags.
- A browser SDK that evaluates rules.
- Languages other than TypeScript. The YAML format and generator should allow adding another language as one more generator.
- Approvals, roles, SSO, multi-tenancy.
- Nested AND/OR condition groups.

## Assumed defaults

Proposed during the session and not objected to, but not explicitly confirmed:

- One monorepo with internal packages; users install a single npm package.
- In `oe dev`, the SDK may register the schema automatically; `stg` and `prd` accept schema only through `oe push`.
- Each environment keeps its own pushed schema, because staging usually runs newer code than production.
- Overrides arrive by streaming with a polling fallback.

## Open details for milestone 1

- Which attribute a `rollout` buckets by when the context has more than one `id` attribute (a per-flag `unit` key is the likely answer).
- Whether `flags.yaml` supports forcing a value for specific unit ids, or whether that is left to an app-computed boolean attribute.
- Where the generated file is written by default and how that is configured.
- Whether `oe dev` can use an embedded Postgres (PGlite) so local use of the server needs no database install. Not yet verified with Bun.

## Background

A market scan on 2026-12-04 found no open-source tool that combines a typed, repo-first schema with a small self-hosted runtime. The closest are Vercel Flags (code-first with dashboard sync, but SaaS and limited to Next.js and SvelteKit), Flipt v2 (single binary and Git-backed, but no maintained TypeScript typing and a non-OSI licence), and GO Feature Flag with the OpenFeature CLI (open source, but codegen covers keys only and there is no admin API). No surveyed tool validates server-side rules against the attributes declared in code.
