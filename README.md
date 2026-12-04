# open-experiment

**Typed feature flags that live in your repo.** Declare flags, targeting attributes, and rules in one YAML file. Generate TypeScript from it, and evaluate flags in-process on your Node.js server, with no infrastructure required.

> **Status: design phase.** Nothing is implemented or published yet. The API below is the planned MVP and may change. See the [spec](.scratch/core-flags/spec.md) and the [MVP user guide](.scratch/core-flags/user-guide.md).
>
> `oe` is a placeholder name for the CLI and npm package.

## Why

Self-hosted feature-flag platforms keep flags in a UI and reference them from code by string keys, so the two drift apart:

- A typo in a flag key silently returns the default.
- Targeting attributes are defined one way in the UI and sent another way from code.
- Flag changes skip code review.
- Dead flags linger because nobody knows where they are used.
- Forcing a flag in tests needs mocks or network calls.

`oe` makes the repo the source of truth, so these mistakes become compile-time or lint-time errors.

## How it works

```
flags.yaml ──oe generate──▶ src/flags.gen.ts ──▶ flagsFor(context) in your app
 (schema + rules,             (types + rules           (synchronous, in-process,
  reviewed in PRs)             as data, committed)       no network)
```

Changing a flag means a commit and a deploy. An optional server for runtime overrides is planned after the MVP.

## Quick start (planned)

Requires Node.js ≥ 22 and TypeScript.

```bash
pnpm add oe
pnpm oe init
```

Declare flags in `flags.yaml`:

```yaml
environments:
  dev: { localOverrides: true }
  stg: {}
  prd: {}

context:
  userId: { type: id }
  plan:   { type: enum, values: [free, pro] }

flags:
  newCheckout:
    type: boolean
    description: New checkout flow
    expires: 2027-03-01
    default: false
    environments:
      prd:
        rules:
          - when: { plan: pro }
            rollout: 10
```

Generate the code, then use it:

```bash
pnpm oe generate
```

```ts
import { flagsFor } from "./flags.gen";

const flags = flagsFor({ userId: user.id, plan: user.plan });
//            missing or mistyped attribute → compile error
if (flags.newCheckout) {
  // misspelled flag name → compile error
}
```

Run with the environment set:

```bash
OE_ENV=prd node dist/server.js
```

Force flags in tests, with no mocks and no network:

```ts
import { withFlags } from "./flags.gen";

await withFlags({ newCheckout: true }, async () => {
  // every flagsFor() in this scope sees newCheckout = true
});
```

## Features (MVP)

- **One file is the source of truth:** flags, typed context attributes, segments, and per-environment rules.
- **Typed end to end:** flag names and context attributes are checked by the TypeScript compiler.
- **Validation:** a bundled JSON Schema gives editor autocomplete and errors while typing. `oe lint` rejects unknown attributes, operators that don't fit an attribute's type, bad rollouts, and unsafe production settings. `--json` output is available for coding agents.
- **Explain:** `oe eval` shows rule by rule why a flag has its value for a given context.
- **Stable percentage rollouts:** raising a rollout from 10% to 25% keeps the first 10% in.
- **Testing and local development:** scoped `withFlags()` for tests and `oe override` for your machine.
- **Zero-dependency runtime:** the code that runs in your app has no dependencies, and a conformance suite pins its behaviour.
- **Observability hook:** `onEvaluate()` reports every evaluation and why it produced its value.

## Roadmap

1. **MVP:** `flags.yaml`, `lint`, `generate`, the engine, `flagsFor`, `withFlags`, local overrides. [Issues](.scratch/core-flags/issues/)
2. **Optional server** (single binary on Postgres): runtime overrides and kill switch, `status`, audit log, schema push from CI. Also cookie overrides for end-to-end tests and an [OpenFeature](https://openfeature.dev) provider.
3. **Cleanup:** `doctor` (expired, fully rolled-out, and unused flags) and `retire`.

Not planned for v1: web UI, experiments and metrics, non-boolean flags, a browser SDK, languages other than TypeScript.

## Contributing

The project is in the design phase. Design discussion happens in the [spec](.scratch/core-flags/spec.md), and work is tracked as markdown issues under [`.scratch/`](.scratch/core-flags/issues/) (see [`docs/agents/issue-tracker.md`](docs/agents/issue-tracker.md)). Issues and pull requests are welcome.

Once the workspace exists (issue 01):

```bash
pnpm install
pnpm test
```

## License

[MIT](LICENSE)
