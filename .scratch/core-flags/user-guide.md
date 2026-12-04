# `oe` user guide (MVP draft)

Typed feature flags declared in one YAML file in your repo, evaluated in-process on your Node.js server. No server, no network calls.

Draft for the MVP described in `spec.md`. `oe` is a placeholder name.

## 1. Install

Requires Node ≥ 22 and TypeScript.

```bash
pnpm add oe
pnpm oe init
```

`oe init` creates `flags.yaml` (environments `dev`, `stg`, `prd`) and `src/flags.gen.ts`, and adds `.oe/` to `.gitignore`.

## 2. Declare flags in `flags.yaml`

```yaml
environments:
  dev: { localOverrides: true }   # only dev accepts local overrides
  stg: {}
  prd: {}                         # enabling localOverrides here is a lint error

codegen:
  out: src/flags.gen.ts

context:                          # attributes your app passes when evaluating
  userId:   { type: id }
  plan:     { type: enum, values: [free, pro] }
  email:    { type: string, optional: true }
  signupAt: { type: date, optional: true }

segments:
  internal: { email: { endsWith: "@company.com" } }

flags:
  newCheckout:
    description: New checkout flow
    expires: 2027-03-01
    default: false                # the safe value
    unit: userId                  # attribute a rollout buckets by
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
            rollout: 10           # 10% of pro users get true
```

- Rules are checked top to bottom; the first match decides.
- Conditions inside one `when` are ANDed. For OR, write two rules.
- If no rule matches, or the environment has no block, the flag returns `default`.

## 3. Generate

```bash
pnpm oe generate
```

Rerun it after every edit to `flags.yaml`. Commit both `flags.yaml` and `src/flags.gen.ts`.

## 4. Use flags in code

```ts
import { flagsFor } from "./flags.gen";

app.get("/checkout", (req, res) => {
  const flags = flagsFor({ userId: req.user.id, plan: req.user.plan });
  //            ^ missing userId, or plan: "gold" → compile error
  if (flags.newCheckout) return renderNewCheckout(res);
  //        ^ misspelled flag name → compile error
  return renderOldCheckout(res);
});
```

Synchronous, no Promise, no network. If the browser needs a value, send it in the response or as props.

## 5. Choose the environment

```bash
OE_ENV=prd node dist/server.js
```

A missing or undeclared `OE_ENV` fails at startup; it never silently falls back to defaults. One build runs in every environment. Preview deployments reuse a declared one (`OE_ENV=stg`).

## 6. Ramp a rollout

Change `rollout: 10` to `rollout: 25`, generate, deploy. Users already in the first 10 percent stay in. Each flag buckets users differently, so the same users are not always first.

## 7. Test

```ts
import { withFlags } from "./flags.gen";

test("new checkout", async () => {
  await withFlags({ newCheckout: true }, async () => {
    // every flagsFor() in this scope returns newCheckout = true
  });
});
```

No mocks, no network. Parallel tests do not leak into each other.

## 8. Override on your machine

```bash
pnpm oe override newCheckout=true
pnpm oe override --clear newCheckout
```

Writes `.oe/overrides.json` (gitignored). The app reads it once at startup, so restart the app after a change. If you run the app with `node --watch` or `tsx watch`, make it watch `.oe/` too. Overrides apply only in environments with `localOverrides: true`.

## 9. Check in CI

```bash
pnpm oe lint                  # add --json for agents and scripts
pnpm oe generate --check      # fails if flags.gen.ts is out of date
pnpm tsc --noEmit
```

Lint catches:

- Undeclared attributes or environments.
- An operator that does not fit the attribute type (for example `gt` on an `enum`).
- A `unit` that is not an `id` attribute.
- The reserved keys `events` and `experiments`.
- `prd` enabling `localOverrides`.

Expired flags (past `expires`) only produce a **warning**; they never fail CI.

## 10. Observe evaluations

```ts
import { onEvaluate } from "./flags.gen";

onEvaluate(({ flag, value, reason, ruleIndex, env }) => {
  logger.debug({ flag, value, reason }); // STATIC | TARGETING_MATCH | SPLIT | DEFAULT | ERROR
});
```

## Not in the MVP

Server and runtime overrides, cookie overrides, `--watch` / `oe dev`, `doctor`, `retire`, the OpenFeature provider, edge runtimes and Bun, enum and JSON flags, experiments, web UI.
