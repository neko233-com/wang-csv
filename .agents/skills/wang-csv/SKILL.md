---
name: wang-csv
description: "Parse and generate CSV/TSV with strict bounded object rows for analytics."
---

<!-- wang-library-agent-skill:v1 -->
# wang-csv

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-csv`, manifest version `0.2.0`, entry `src/Csv.wang`.
- Source revision: `36bb8e9c83ca8330c0ac0ac21632c4643c2de1f7` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Csv.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Csv = { git = "https://github.com/neko233-com/wang-csv", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Csv;`. Do not silently update an existing lock.

## Choose the API

`ParseObjectsStrict`, `ProjectStrict`, `ParseAuto`, `StringifyWith`

- For untrusted analytics input select explicit delimiter and size/row/column bounds; check Ok and retain exact string fields.
- Use ProjectStrict for fixed projected columns after validated headers.

### Caller-driven strict streaming projection

Use `Csv.ProjectStrictBatch(batch, headers, columns, firstRecord, endOfInput, maximumPageRecords, maximumProjectedBytes)` for a caller-driven stream of decoded CSV chunks. Own one `CsvStream.reader(delimiter, maxColumns, maxRecordCharacters, maxRecords)`; use its `feed_limited` with an explicit chunk bound and call `finish` at EOF. Start with empty headers and `firstRecord = 1`. The first completed record is the header; retain the returned copied `Headers` and `NextRecord` after each successful page, and keep the decoder, projection options and header stable (no concurrent mutation). An incomplete first chunk can return no header and keep the cursor at 1. Set `endOfInput = true` only for the actual `finish` batch; an empty final stream without a header refuses.

The result is `StrictStreamPage { Ok, Headers, Rows, ProjectedBytes, NextRecord, Error, Record, Column }`. It rejects a failed parser batch even if that batch contains earlier completed records; any refusal returns no partial projected rows or usable cursor. Header and projection names must be nonempty, unique and case-sensitive (maximum 256 each, aggregate UTF-8 name bytes at most 1 MiB for each list); unknown requested columns and mismatched row widths refuse. Output follows requested column order, preserving leading zeros and Unicode exactly. Limits: 1–8192 received logical records per page including a header where present, 0–1,048,576 UTF-8 bytes of selected field payload per page. The checked logical cursor accepts 1–2,147,483,648; the final one-past-int32 record position admits only an empty page. `ProjectedBytes` is selected field text bytes, not CSV encoded length, peak memory, or a bound on the caller's decoder allocation. The caller owns decoding, total stream limits, I/O, stable header/cursor provenance and any import transaction. Previously accepted pages are provisional: commit the import only after a successful final decoder-finish page. Do not treat refusal as decoder rewind, whole-import rollback or exactly-once replay.

Verified additive source revision `b2abc24e0b1ac7d42a64056ade0905f9312fea48` (`src/Csv.wang` SHA256 `0eb649df3ea39660fb87d38f189fb6c33aa73e8cf2f4660ff4a98fd54992c802`), official stock Wang 1.1.0 Linux x64 `CWANG=0`. [Exact selected receipt](https://github.com/neko233-com/wang-lang/actions/runs/53239080199): strict ownership checks 2/49/8 and 3/50/8 modules/functions/structs, `StrictStreamingPageProjection` Source 1/1 and Native 1/1, no WBC run or old-test rerun. The older source revision and proof below are historical; no installed-module, full-product, other-platform or global release qualification is implied. Existing APIs and manifest are unchanged; BlackEngine-Config233 intentionally retains its exact `ca2fb947385c5aa77284bcd0f6bec5053c87b555` CSV dependency pin. Do not repin it implicitly.

## Boundaries

- Strict import rejects duplicate/empty headers, width mismatch and partial rows; no arbitrary numeric type guessing or giant allocation test.

## Local validation

- Start with `CWANG=0 wang check .`; run only the affected existing test group(s): `tests/Csv.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/Csv.test.wang --strict -j 1` and `CWANG=0 wang test tests/Csv.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

Version 0.2: ParseLimited/ParseWith delegate CsvStream, defaults max1MiB UTF-8/256 columns/1MiB Unicode scalar record/8192 records, reject malformed quote and preserve lone quoted empty. StringifyChecked returns typed errors with max1MiB output, rejects zero-width row, no partial output. Legacy Stringify empty ambiguous. Convenience objects reject empty/duplicate headers, strict objects reject width mismatch. Current exact source SHA256 4a6aaa327849af9834424ecb0224fbe7ffb76fcaa3e4fdd1519898e8ffadd294; actual strict19f26890 root/test/smoke and 12/12 primary VM + smoke, earlier source revision historical.

### Opt-in strict comma/tab detection

`Csv.DetectDelimiterStrict(text, maximumInputBytes, maximumColumns,
maximumRecordCharacters, maximumRecords)` returns detached scalar
`StrictDelimiterDetection { Ok, Delimiter, Error, CommaStatus, TabStatus }`.
Use explicit delimiter for untrusted import. This opt-in helper runs two
bounded existing strict object parses, comma and tab, under identical limits.
Exactly one must qualify with >=2 columns; both qualified refuse
`ambiguous_delimiter`; neither resolved qualifier refuses
`no_delimiter_match`; any known or unknown parser budget/unresolved error
refuses `candidate_unresolved` even if the other candidate qualifies.
Global preflight bounds/input failure precedes parsing. Candidate statuses
record `qualified`, `single_column`, or exact existing parser/schema errors;
refusal always has empty delimiter and no rows. This is not proof of intended
dialect, arbitrary delimiter inference, streaming, general format detection,
or authority for authentication/security. Legacy detector and ParseAuto remain
unchanged. For focused validation use only the new
`tests/StrictDelimiterDetection.test.wang` exact named cases with stock
CWANG=0. Current draft has no actual receipt yet.

### Actual focused qualification (2027-01-02)

Exact additive source SHA-256
`71b4d98c0547294ab930facb49d36bd1cf820d78039633b426ec13a70604a2a8`,
official stock Wang 1.1.0 managed Linux x64 `CWANG=0`: strict ownership
2/2, selected Source 3/3 and Native 3/3 in
`tests/StrictDelimiterDetection.test.wang`. Exact named cases:
`StrictDelimiterDetectionQuotedSeparators`,
`StrictDelimiterDetectionRefusesAmbiguityAndInvalidShape`,
`StrictDelimiterDetectionRefusesBudgetFallback`. Direct isolated closure
only; no old-test rerun, installed module, toolchain-sidecar declaration, WBC,
other platform, real configuration, full-parser or intended-dialect proof.
