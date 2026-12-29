---
name: wang-csv
description: "Parse and generate CSV/TSV with strict bounded object rows for analytics."
---

<!-- wang-library-agent-skill:v1 -->
# wang-csv

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-csv`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `36bb8e9c83ca8330c0ac0ac21632c4643c2de1f7` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `csv = { git = "https://github.com/neko233-com/wang-csv", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import csv;`. Do not silently update an existing lock.

## Choose the API

`ParseObjectsStrict`, `ProjectStrict`, `ParseAuto`, `StringifyWith`

- For untrusted analytics input select explicit delimiter and size/row/column bounds; check Ok and retain exact string fields.
- Use ProjectStrict for fixed projected columns after validated headers.

## Boundaries

- Strict import rejects duplicate/empty headers, width mismatch and partial rows; no arbitrary numeric type guessing or giant allocation test.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Csv.test.wang`.
- Example from repo root: `wang test tests/Csv.test.wang --strict -j 1` and `wang test tests/Csv.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
