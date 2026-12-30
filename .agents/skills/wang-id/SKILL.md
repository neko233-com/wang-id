---
name: wang-id
description: "Generate Snowflake identifiers and Base62 text in deterministic Wang services."
---

<!-- wang-library-agent-skill:v1 -->
# wang-id

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-id`, manifest version `0.2.0`, entry `src/IdCodec.wang`.
- Source revision: `23e22fff47f365d920f3814f486e3206b019edf6` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/IdCodec.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `IdCodec = { git = "https://github.com/neko233-com/wang-id", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import IdCodec;`. Do not silently update an existing lock.

## Choose the API

`New`, `NextAt`, `Next`, `Parse`, `ToBase62`, `FromBase62`

- Assign each worker a unique ID and use injected millisecond timestamps for rollback/sequence tests. Decode identifiers explicitly to inspect components.

## Boundaries

- No distributed worker allocation or global persistence; caller owns clock and uniqueness policy.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Id.test.wang`.
- Example from repo root: `wang test tests/Id.test.wang --strict -j 1` and `wang test tests/Id.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

0.2 canonical `IdCodec`: epoch 1704067200000; valid worker 0..1023, invalid New.Ok=false; NextAt/Next return -1 on invalid worker, initial pre-epoch clock, exhausted 41-bit timestamp or invalid state, without mutation. Existing valid rollback clamps to last logical time and sequence rollover advances one logical millisecond, never sleeps. One owner per globally unique worker; do not mutate generator fields or restart without caller-owned persisted clock/worker policy. Parse.Ok=false for negative IDs. ToBase62 handles full signed64; TryFromBase62 is exact canonical (no whitespace, leading zero or -0), FromBase62 legacy convenience returns zero on invalid. Mac primary f8303 CWANG=0 strict7/7; no distributed, cryptographic or new native guarantee.
