# CLI 模式

LinguaGacha 的 CLI 模式面向自动化脚本、批量处理和无头环境。当前 CLI 使用命令式入口：选择 `translate` 或 `analyze`，传入文件 / 目录、输出目录和语言参数，任务完成后从输出目录读取产物。

```mermaid
flowchart TD
  A["启动 CLI"] --> B{"命令"}
  B -->|"translate"| C["翻译输入文件 / 目录"]
  B -->|"analyze"| D["分析输入文件 / 目录"]
  C --> E["输出翻译产物到 --output-dir"]
  D --> F["输出 glossary.json / glossary.xlsx 到 --output-dir"]
  C --> G["stdout 输出 JSONL 状态"]
  D --> G
  G --> H["命令结束并返回退出码"]
```

## 启动方式

| 平台 | 命令入口 |
| :--- | :--- |
| Windows | `cli.exe` |
| macOS | `LinguaGacha --cli` |
| Linux | `LinguaGacha.AppImage --cli` |

全局参数：

| 参数 | 说明 |
| :--- | :--- |
| `--help` | 显示全局帮助。 |
| `--version` | 显示版本号。 |

命令级帮助：

```bash
cli.exe translate --help
cli.exe analyze --help
```

## 命令总览

| 命令 | 用途 | 产物位置 |
| :--- | :--- | :--- |
| `translate` | 翻译输入文件 / 目录中的文本。 | `--output-dir` |
| `analyze` | 从输入文件 / 目录中抽取术语候选并导出术语表。 | `--output-dir` |

## 通用参数

`translate` 和 `analyze` 都需要这些参数：

| 参数 | 必填 | 说明 |
| :--- | :---: | :--- |
| `--input <路径>` | 是 | 输入文件或目录；可重复传入多次，顺序会被保留。 |
| `--output-dir <目录>` | 是 | 输出目录；不存在时会自动创建。 |
| `--source-language <语言码>` | 是 | 原文语言；允许 `ALL`。 |
| `--target-language <语言码>` | 是 | 译文语言；不允许 `ALL`。 |
| `--prompt <文件>` | 否 | `.txt` 自定义提示词；`translate` 写入翻译提示词，`analyze` 写入分析提示词。 |

`--input` 和资源文件必须真实存在；`--output-dir` 可以不存在。参数名使用短横线写法，例如 `--source-language`，不是旧版的 `--source_language`。

## translate 参数

`translate` 额外支持这些翻译规则文件：

| 参数 | 格式 | 说明 |
| :--- | :--- | :--- |
| `--glossary <文件>` | `.json` / `.xlsx` | 本次翻译使用的术语表。 |
| `--pre-replacement <文件>` | `.json` / `.xlsx` | 本次翻译使用的译前替换规则。 |
| `--post-replacement <文件>` | `.json` / `.xlsx` | 本次翻译使用的译后替换规则。 |
| `--text-preserve <文件>` | `.json` / `.xlsx` | 本次翻译使用的自定义文本保护规则。 |

这些参数只支持 `translate`。如果把 `--glossary`、`--pre-replacement`、`--post-replacement` 或 `--text-preserve` 传给 `analyze`，CLI 会按参数错误退出。

## analyze 参数

`analyze` 当前只支持通用参数和 `--prompt`。分析完成后会把候选术语导出到 `--output-dir`，产物为：

```text
glossary.json
glossary.xlsx
```

## 语言代码

| 代码 | 语言 | 可作原文 | 可作译文 |
| :--- | :--- | :---: | :---: |
| `ALL` | 全部 / 不过滤原文语言 | 是 | 否 |
| `ZH` | 中文 | 是 | 是 |
| `ZH-HANT` | 中文（繁体） | 否 | 是 |
| `EN` | 英文 | 是 | 是 |
| `JA` | 日文 | 是 | 是 |
| `KO` | 韩文 | 是 | 是 |
| `RU` | 俄文 | 是 | 是 |
| `AR` | 阿拉伯文 | 是 | 是 |
| `DE` | 德文 | 是 | 是 |
| `FR` | 法文 | 是 | 是 |
| `PL` | 波兰文 | 是 | 是 |
| `ES` | 西班牙文 | 是 | 是 |
| `IT` | 意大利文 | 是 | 是 |
| `PT` | 葡萄牙文 | 是 | 是 |
| `HU` | 匈牙利文 | 是 | 是 |
| `TR` | 土耳其文 | 是 | 是 |
| `TH` | 泰文 | 是 | 是 |
| `ID` | 印尼文 | 是 | 是 |
| `VI` | 越南文 | 是 | 是 |

语言码大小写不敏感，CLI 会归一化为大写。`--source-language ALL` 表示关闭原文语言过滤；`--target-language ALL` 会报错。

## 规则与提示词行为

CLI 只使用本次命令显式传入的规则和提示词文件。没有传入时，就使用应用默认行为。

```text
CLI 启动
  |
  +-- 校验输入路径和资源文件
  |
  +-- 运行 translate 或 analyze
  |
  +-- 导出产物到 --output-dir
```

注意：

- 资源只在本次 CLI 运行中生效。
- CLI 不会自动打开输出目录。
- 命令总是以全量任务运行；当前命令行接口不提供继续、重置或只重试失败项的参数。

## stdout JSONL 状态

执行 job 时，stdout 只输出一行一个 JSON 的状态事件，方便脚本解析。事件类型固定为：

| 事件 | 说明 |
| :--- | :--- |
| `started` | 命令已开始。 |
| `progress` | 任务进度更新。 |
| `finished` | 命令结束；成功或失败都会输出。 |

示例：

```jsonl
{"type":"started","command":"translate","timestamp":"2026-05-19T10:00:00.000Z"}
{"type":"progress","command":"translate","status":"running","timestamp":"2026-05-19T10:00:01.000Z","stats":{"total":120,"skipped":0,"failed":0,"completed":40,"pending":80,"percent":33.33333333333333}}
{"type":"finished","command":"translate","status":"done","timestamp":"2026-05-19T10:00:10.000Z"}
```

`progress.stats` 字段：

| 字段 | 说明 |
| :--- | :--- |
| `total` | 总任务量。 |
| `skipped` | 跳过数量。 |
| `failed` | 失败数量。 |
| `completed` | 已完成数量。 |
| `pending` | 待处理数量。 |
| `percent` | 完成百分比，数字类型，不带百分号。 |

失败时 `finished` 会带 `error.message`：

```jsonl
{"type":"finished","command":"analyze","status":"error","timestamp":"2026-05-19T10:00:10.000Z","error":{"message":"Analysis task failed"}}
```

## stderr 与退出码

| 退出码 | 含义 |
| :--- | :--- |
| `0` | 成功，或成功显示帮助 / 版本。 |
| `1` | 运行期错误，例如输入文件不存在、任务失败或导出失败。 |
| `2` | 参数错误，例如未知命令、缺少必填参数、扩展名不支持或把翻译专属参数传给 `analyze`。 |

stderr 用于输出参数错误、帮助回显和运行期错误。执行任务时，stdout 保持为可解析的 JSONL 状态输出。

## 使用示例

### 翻译目录

```bash
cli.exe translate --input "C:\Games\MyGame\game" --output-dir "C:\Output\MyGame" --source-language JA --target-language ZH
```

### 翻译多个输入

```bash
cli.exe translate --input "C:\Games\MyGame\script1.txt" --input "C:\Games\MyGame\script2.txt" --output-dir "C:\Output\MyGame" --source-language JA --target-language ZH
```

### 翻译并使用外部规则

```bash
cli.exe translate --input "C:\Games\MyGame\game" --output-dir "C:\Output\MyGame" --source-language JA --target-language ZH --prompt "C:\Rules\translation-prompt.txt" --glossary "C:\Rules\glossary.xlsx" --pre-replacement "C:\Rules\pre.json" --post-replacement "C:\Rules\post.json" --text-preserve "C:\Rules\preserve.xlsx"
```

### 分析术语

```bash
cli.exe analyze --input "C:\Games\MyGame\game" --output-dir "C:\Output\Glossary" --source-language JA --target-language ZH
```

### 分析术语并使用自定义提示词

```bash
cli.exe analyze --input "C:\Games\MyGame\game" --output-dir "C:\Output\Glossary" --source-language ALL --target-language ZH --prompt "C:\Rules\analysis-prompt.txt"
```

### macOS 示例

```bash
LinguaGacha --cli translate --input ./game --output-dir ./out --source-language JA --target-language ZH
```

### Linux 示例

```bash
LinguaGacha.AppImage --cli analyze --input ./game --output-dir ./glossary --source-language JA --target-language ZH
```

## 常见错误

| 情况 | 结果 |
| :--- | :--- |
| 没有传命令 | 显示全局帮助，退出码为 `0`。 |
| 命令名不是 `translate` / `analyze` | 参数错误，退出码为 `2`。 |
| 缺少 `--input` / `--output-dir` / `--source-language` / `--target-language` | 参数错误，退出码为 `2`。 |
| `--prompt` 不是 `.txt` | 参数错误，退出码为 `2`。 |
| 规则文件不是 `.json` / `.xlsx` | 参数错误，退出码为 `2`。 |
| `analyze` 使用翻译专属规则参数 | 参数错误，退出码为 `2`。 |
| 输入路径或资源文件不存在 | 运行期错误，退出码为 `1`。 |
| 任务执行失败 | 运行期错误，退出码为 `1`。 |
