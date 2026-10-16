# CLI 模式

- LinguaGacha 的 CLI 模式面向自动化脚本、批量处理和无头环境
- CLI 提供 `translate` 命令：传入文件 / 目录、输出目录和语言参数，任务完成后从输出目录读取译文
- 模型、并发等设置沿用应用中的当前配置，请先在应用的 `模型管理` 中完成设置

```mermaid
flowchart TD
  A(["启动 CLI"]) --> B("translate 翻译输入文件 / 目录")
  B --> C("输出译文到 --output-dir")
  B --> D("stdout 输出 JSONL 状态")
  C --> E(["命令结束并返回退出码"])
  D --> E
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
| `--help` | 显示全局帮助 |
| `--version` | 显示版本号 |

命令级帮助：

```bash
cli.exe translate --help
```

## translate 参数

| 参数 | 必填 | 说明 |
| :--- | :---: | :--- |
| `--input <路径>` | 是 | 输入文件或目录，可重复传入多次，顺序会被保留 |
| `--output-dir <目录>` | 是 | 输出目录，不存在时会自动创建 |
| `--source-language <语言码>` | 是 | 原文语言，允许 `ALL` |
| `--target-language <语言码>` | 是 | 译文语言，不允许 `ALL` |
| `--prompt <文件>` | 否 | `.txt` 自定义提示词 |
| `--glossary <文件>` | 否 | `.json` / `.xlsx` 术语表 |
| `--pre-replacement <文件>` | 否 | `.json` / `.xlsx` 译前替换规则 |
| `--post-replacement <文件>` | 否 | `.json` / `.xlsx` 译后替换规则 |
| `--text-preserve <文件>` | 否 | `.json` / `.xlsx` 自定义文本保护规则 |

## 输出目录

```text
<--output-dir>
  ├── <译文文件>
  └── bilingual
      └── <双语对照文件>
```

- 译文文件直接写入 `--output-dir`，保留输入文件的相对路径
- 字幕与电子书的双语对照文件写入 `--output-dir/bilingual`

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

## 规则与提示词行为

- CLI 只使用本次命令显式传入的规则和提示词文件，应用中设置的默认预设不会生效
- 资源只在本次 CLI 运行中生效，任务结束后自动清理临时工程
- CLI 不会自动打开输出目录
- 命令总是以全量任务运行，不提供继续、重置或只重试失败项的参数

## PDF 文件

- PDF 只能使用 AGENT 翻译，CLI 会跳过输入中的 PDF 文件
- 被跳过的文件会列在 `finished` 事件的 `excluded_files` 中
- 输入全部为 PDF 时，不会发起模型请求，也不会生成译文

## stdout JSONL 状态

执行任务时，stdout 只输出一行一个 JSON 的状态事件，方便脚本解析。事件类型固定为：

| 事件 | 说明 |
| :--- | :--- |
| `started` | 命令已开始 |
| `progress` | 任务进度更新 |
| `finished` | 命令结束，成功或失败都会输出 |

示例：

```jsonl
{"type":"started","command":"translate","timestamp":"2026-05-19T10:00:00.000Z"}
{"type":"progress","command":"translate","status":"running","timestamp":"2026-05-19T10:00:01.000Z","stats":{"total":120,"skipped":0,"failed":0,"completed":40,"pending":80,"percent":33.33333333333333}}
{"type":"finished","command":"translate","status":"done","timestamp":"2026-05-19T10:00:10.000Z"}
```

`progress.stats` 字段：

| 字段 | 说明 |
| :--- | :--- |
| `total` | 总任务量 |
| `skipped` | 跳过数量 |
| `failed` | 失败数量 |
| `completed` | 已完成数量 |
| `pending` | 待处理数量 |
| `percent` | 完成百分比，数字类型，不带百分号 |

失败时 `finished` 会带 `error.message`：

```jsonl
{"type":"finished","command":"translate","status":"error","timestamp":"2026-05-19T10:00:10.000Z","error":{"message":"Translation task failed"}}
```

## stderr 与退出码

| 退出码 | 含义 |
| :--- | :--- |
| `0` | 成功，或成功显示帮助 / 版本 |
| `1` | 运行期错误，例如输入文件不存在、任务失败或译文生成失败 |
| `2` | 参数错误，例如未知命令、未知参数、缺少必填参数或扩展名不支持 |

- stderr 用于输出启动提示、参数错误和运行期错误，执行任务时 stdout 保持为可解析的 JSONL 状态输出
- 启动初始化失败时，任务可能尚未开始，此时请检查退出码和 stderr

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

### macOS 示例

```bash
LinguaGacha --cli translate --input ./game --output-dir ./out --source-language JA --target-language ZH
```

### Linux 示例

```bash
LinguaGacha.AppImage --cli translate --input ./game --output-dir ./out --source-language JA --target-language ZH
```

## 常见错误

| 情况 | 结果 |
| :--- | :--- |
| 没有传命令 | 显示全局帮助，退出码为 `0` |
| 命令名不是 `translate` | 参数错误，退出码为 `2` |
| 传入未知参数 | 参数错误，退出码为 `2` |
| 缺少 `--input` / `--output-dir` / `--source-language` / `--target-language` | 参数错误，退出码为 `2` |
| `--prompt` 不是 `.txt` | 参数错误，退出码为 `2` |
| 规则文件不是 `.json` / `.xlsx` | 参数错误，退出码为 `2` |
| 输入路径或资源文件不存在 | 运行期错误，退出码为 `1` |
| 任务执行失败 | 运行期错误，退出码为 `1` |
