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
