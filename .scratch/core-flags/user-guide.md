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

The first line of `flags.yaml` points your editor at the bundled JSON Schema, so with the YAML extension (VS Code) or in JetBrains you get autocomplete and structural errors while typing:

```yaml
# yaml-language-server: $schema=./node_modules/oe/schema.json
```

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
    type: boolean                 # only boolean in the MVP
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

Values are parsed as YAML 1.2. Quote ids and strings that look like numbers (`"007"`); lint tells you when you forget.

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

## 7. Check what a rule does

```bash
$ pnpm oe eval newCheckout --env prd --context '{"userId":"u_1","plan":"pro"}'
newCheckout = true   (reason: SPLIT, rule #3)
  rule #1 segment internal        ✗ email not sent
  rule #2 userId in [u_42, u_77]  ✗
  rule #3 plan = pro              ✓ bucket 731 < 1000 → true
```

Use it when a valid rule does not behave the way you expected. Add `--json` for scripts.

## 8. Test

```ts
import { withFlags } from "./flags.gen";

test("new checkout", async () => {
  await withFlags({ newCheckout: true }, async () => {
    // every flagsFor() in this scope returns newCheckout = true
  });
});
```

No mocks, no network. Parallel tests do not leak into each other.

## 9. Override on your machine

```bash
pnpm oe override newCheckout=true
pnpm oe override --clear newCheckout
```

Writes `.oe/overrides.json` (gitignored). The app reads it once at startup, so restart the app after a change. If you run the app with `node --watch` or `tsx watch`, make it watch `.oe/` too. Overrides apply only in environments with `localOverrides: true`.

## 10. Check in CI

```bash
pnpm oe lint                  # add --json for agents and scripts
pnpm oe generate --check      # fails if flags.gen.ts is out of date
pnpm tsc --noEmit
```

Lint errors look like compiler output, with suggestions:

```
flags.yaml:24:19  error  Unknown attribute "palan". Did you mean "plan"?  [unknown-attribute]
flags.yaml:31:22  error  Operator "gt" is not valid for enum "plan". Use: equals, in, notIn  [operator-type]
```

Lint catches:

- Undeclared attributes or environments.
- An operator that does not fit the attribute type (for example `gt` on an `enum`).
- A `unit` that is not an `id` attribute.
- A literal of the wrong type, such as an unquoted `007` for an `id`.
- The reserved keys `events` and `experiments`.
- `prd` enabling `localOverrides`.

Expired flags (past `expires`) only produce a **warning**; they never fail CI.

## 11. Observe evaluations

```ts
import { onEvaluate } from "./flags.gen";

onEvaluate(({ flag, value, variant, reason, ruleIndex, env }) => {
  logger.debug({ flag, value, reason }); // STATIC | TARGETING_MATCH | SPLIT | DEFAULT | ERROR
});
```

## Not in the MVP

Server and runtime overrides, cookie overrides, `--watch` / `oe dev`, `oe flag add`, non-boolean flags, `doctor`, `retire`, the OpenFeature provider, edge runtimes and Bun, experiments, web UI.
