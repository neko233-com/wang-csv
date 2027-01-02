# wang-csv

English | [简体中文](README-CN.md)

RFC 4180 CSV parse/stringify with quoted fields, CRLF and UTF-8 BOM handling, and object rows keyed by header.

- `ParseWith`/`StringifyWith`/`ParseObjectsWith`: configurable delimiter (CSV/TSV), `DetectDelimiter`/`ParseAuto`, and `SelectColumns` projection; VM/native 8/8.

## Strict bounded analytics import

`ParseObjectsStrict(text, delimiter, maximumInputBytes, maximumColumns,
maximumRecordCharacters, maximumRecords)` uses the existing Wang `CsvStream`
parser. It returns `StrictObjectTable { Ok, Headers, Rows, Error, Record, Column }`.
All text values remain exact, including leading zeros, decimals and Unicode.
Header names must be nonempty and unique (case-sensitive). Every data row must
have the same width as the header. Errors return no partial rows, and report a
1-based logical record and column where available (`0` for global failures).
The first row is the header and counts toward the record budget.

```wang
var report = Csv.ParseObjectsStrict("player,event\n0007,hit\n", ",", 1024, 8, 128, 64);
if (report.Ok) {
    var columns: List<string> = List.New();
    columns.Push("event"); columns.Push("player");
    var projected = Csv.ProjectStrict(report, columns);
    if (projected.Ok) { Io.Println(projected.Rows.Get(0).Join(" | ")); }
}
```

Limits: 1–1,048,576 input UTF-8 bytes, 1–256 columns, 1–1,048,576 raw Unicode
scalars/record, and 1–8,192 total records including header. `ProjectStrict`
rejects unknown/duplicate projected columns and missing values. It never
silently substitutes an empty string for a missing field. These APIs are a
bounded in-memory object mapping layer, **not a file-streaming parser**; use
builtin `CsvStream.reader` for caller-driven large files. Existing convenience
`ParseObjects` / `SelectColumns` remain permissive and must not be used for
strict schema import. No automatic spreadsheet formula filtering or schema
numeric coercion.

Verified Wang 1.0.9 macOS arm64 VM/native 10/10 each; test includes malicious
malformed quoting, missing/duplicate headers, ragged rows, byte/record budgets,
exact text, and deterministic projection. Uses tiny fixtures; no large dataset
or external service tested.

## Canonical CSV 0.2
Use dependency alias `Csv` and `import Csv;`; distribution identity unchanged, older tags unchanged. `ParseLimited` accepts caller limits within 1 MiB UTF-8, 256 columns, 1 MiB Unicode scalars/record and 8192 records; `ParseWith`/Parse default to those maxima. All delegate to canonical CsvStream, reject malformed quotes/after-quote text, invalid delimiters and no partial rows. Quoted empty single field is distinct from zero records. `StringifyChecked(rows,delimiter,maximumBytes)` returns Ok/Text/Error, bounded max 1 MiB, rejects zero-field rows/invalid delimiter/limits. `StringifyWith`/Stringify return empty on refusal or valid zero records, prefer typed API. Convenience object mapping still fills missing cells, but refuses empty or duplicate headers rather than shadowing keys. Strict schema API remains recommended. No CSV formula safety guarantee.

Actual Mac CWANG=0 strict compiler 19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55: root/test/smoke strict; 12/12 VM and actual smoke. Historical native receipts above are not new native proof.

## Opt-in strict comma/tab detection

`DetectDelimiterStrict(text, maximumInputBytes, maximumColumns,
maximumRecordCharacters, maximumRecords)` returns
`StrictDelimiterDetection { Ok, Delimiter, Error, CommaStatus, TabStatus }`.
It reuses two calls to the existing strict object-import parser, once for comma
and once for tab, under the same caller limits. It selects exactly one candidate
that has a valid nonempty unique header, uniform data-row widths and at least
two columns. Quoted separators, quoted multiline fields, CRLF and BOM are
handled by the existing parser, not by scanning the first physical line.

Both qualifying candidates refuse with `ambiguous_delimiter`; a single-column
input or two resolved structural refusals produce `no_delimiter_match`.
Any unresolved parser error (including either candidate reaching a parser
limit) refuses with `candidate_unresolved`, even if the other candidate would
otherwise qualify. Global invalid bounds/input size are refused before both
parses. A refusal has an empty delimiter; per-candidate status is
`qualified`, `single_column`, or the exact existing parser/schema error (both
empty on global preflight refusal). No rows are returned. For a chosen
delimiter, the caller must still explicitly use the typed strict parser and
check its result.

Detection performs two bounded full parses, O(input) parsing work rather than
an unbounded sniff or streaming decision; strict schema/object mapping adds
its existing bounded overhead. This is not arbitrary delimiter inference,
proof of the author's intent, general format detection, a replacement for an
explicit delimiter in untrusted imports, a file parser, authentication or
security validation. Existing `DetectDelimiter` and `ParseAuto` behavior is
unchanged. No actual or cross-platform receipt is claimed pending focused
qualification.

### Actual focused qualification (2027-01-02)

The exact additive strict-detector source and new fixture passed two strict
ownership checks (2 modules/53 functions/9 structs; 3/56/9), all three selected
Source and all three selected Native cases on managed Linux x64 using the
official stock Wang 1.1.0 compiler, `CWANG=0`. The selected cases are
`StrictDelimiterDetectionQuotedSeparators`,
`StrictDelimiterDetectionRefusesAmbiguityAndInvalidShape`, and
`StrictDelimiterDetectionRefusesBudgetFallback`. Exact source SHA-256:
`71b4d98c0547294ab930facb49d36bd1cf820d78039633b426ec13a70604a2a8`.
The direct isolated source/test closure used the unchanged empty-dependency
manifest; no installed-module test or toolchain-sidecar declaration is implied.
No old test rerun, WBC, other platform, real configuration, full-parser or
intended-dialect proof is claimed.
