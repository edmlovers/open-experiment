# 03 — Bucketing and rollout

Status: ready-for-agent
Blocked by: 02

Spec: `../spec.md` — "Bucketing", "Flags" (`unit`, `salt`), "Rules".

## What

Implement `rollout` rules in `packages/core`.

## Acceptance criteria

- Pure-TypeScript MurmurHash3 x86 32-bit, seed 0, over UTF-8 bytes. Pinned by published reference test vectors.
- Position = `murmur3("<flag key>:<salt>:<unit value>") % 10000`. `salt` defaults to the flag key.
- Rollout is evaluated as a weighted variant list: `rollout: p` → `[true: p×100, false: 10000 − p×100]`; the unit gets the first variant whose cumulative weight exceeds its position. Reason `SPLIT`.
- `unit` names the bucketing attribute; if its value was not sent, the rollout rule does not match and evaluation continues.
- Conformance cases:
  - Fixed expected buckets for a handful of (flag, salt, unit) triples, so another language can reproduce them.
  - Ramp 10 → 25: every unit `true` at 10 is still `true` at 25 (property test over many ids, plus a few pinned cases).
  - Two flags with different keys put a given set of users in different groups.
  - Changing `salt` reshuffles; keeping `salt` across a flag rename keeps buckets.
  - Distribution sanity: over 100k random ids, `rollout: 10` gives 10% ± 0.5%.
  - Missing unit value falls through to the next rule.
