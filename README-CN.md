# wang-csv

[English](README.md) | 简体中文

符合 RFC 4180 的 CSV 解析/序列化，支持带引号字段、CRLF 和 UTF-8 BOM 处理，以及按表头生成对象行。

- `ParseWith` / `StringifyWith` / `ParseObjectsWith`：可配置分隔符（CSV/TSV）、`DetectDelimiter` / `ParseAuto`，以及 `SelectColumns` 列投影；VM/native 8/8。

## 严格有界分析数据导入

`ParseObjectsStrict(text, delimiter, maximumInputBytes, maximumColumns,
maximumRecordCharacters, maximumRecords)` 复用 Wang 内置 `CsvStream` 解析器，返回
`StrictObjectTable { Ok, Headers, Rows, Error, Record, Column }`。首行为表头且计入行数预算；拒绝空/重复（区分大小写）表头、不等宽行及非法引号。失败不交付部分行，诊断行/列从 1 起（全局错误为 0）。字符串前导零、十进制文本、Unicode 原样保留。

限制：1–1,048,576 输入 UTF-8 字节，1–256 列，1–1,048,576 每行原始 Unicode 标量，1–8,192 总记录（含表头）。`ProjectStrict` 依据指定列顺序生成结果，拒绝未知、重复列和缺失值，不自动补空。属于有界内存对象映射，处理大文件需由调用方使用内置 `CsvStream.reader` 分块，不是整个文件流式导入。原有便利映射 API `ParseObjects` / `SelectColumns` 保持宽松语义，严谨导入应采用新 API；不自动数值转换和电子表格公式过滤。

Wang 1.0.9（macOS arm64）：VM/Native 各 10/10，覆盖严格表头、行宽、有界输入、非法引号、Unicode、精确字段及投影顺序。仅小样本，无真实大文件或外部服务。

## 规范 CSV 0.2
依赖及 import 使用 Csv，发行包身份不变。ParseLimited/ParseWith 委托内置 CsvStream，输入上限 1MiB UTF-8、256列、每记录1MiB Unicode 标量、8192记录；拒绝非法引号、闭合引号后文本及无效分隔符，不交付部分表。单个带引号空字段与无记录不同。StringifyChecked 返回 Ok/Text/Error，输出限1MiB，拒绝零字段行与非法分隔符；旧字符串方法失败或无记录均返回空，建议使用结构化 API。便利对象映射仍补缺失字段，但拒绝空/重复表头；严格导入用 ParseObjectsStrict。无电子表格公式安全承诺。实际 CWANG=0 19f26890 严格 root/test/smoke 与 12/12 VM、smoke 通过；没有新增原生证明。
