# CLI 模式

- LinguaGacha 的 CLI 模式面向自动化脚本、批量处理和无头环境
- 提供 `translate` 命令：传入输入路径、输出目录和目标语言参数（源语言可选），任务完成后从 `--output-dir` 读取译文
- 模型配置、并发与超时设置沿用桌面端当前已保存的 `模型管理` 与 `功能设置`

```mermaid
flowchart TD
  A(["启动 CLI"]) --> B("translate 翻译输入文件 / 目录")
  B --> C("写入译文到 --output-dir")
  B --> D("stdout 实时输出 JSONL 状态")
  C --> E(["命令结束并返回退出码"])
  D --> E
```

---

## 启动方式

| 平台 | 命令入口 |
| :--- | :--- |
| Windows | `cli.exe` |
| macOS | `LinguaGacha --cli` |
| Linux | `LinguaGacha.AppImage --cli` |

全局参数：`--help`（显示帮助）、`--version`（显示版本号）；命令级帮助可运行 `cli.exe translate --help`。

---

## `translate` 参数

| 参数 | 必填 | 说明 |
| :--- | :---: | :--- |
| `--input <路径>` | 是 | 输入文件或目录，可重复传入多次并保留顺序 |
| `--output-dir <目录>` | 是 | 输出目录，不存在时会自动创建 |
| `--source-language <语言码>` | 否 | 原文语言预过滤，默认 `ALL`（关闭源语言预过滤） |
| `--target-language <语言码>` | 是 | 译文语言，不支持 `ALL` |
| `--prompt <文件>` | 否 | `.txt` 自定义提示词 |
| `--glossary <文件>` | 否 | `.json` / `.xlsx` 术语表 |
| `--pre-replacement <文件>` | 否 | `.json` / `.xlsx` 译前替换规则 |
| `--post-replacement <文件>` | 否 | `.json` / `.xlsx` 译后替换规则 |
| `--text-preserve <文件>` | 否 | `.json` / `.xlsx` 自定义文本保护规则 |

---

## 输出目录结构

```text
<--output-dir>
  ├── <译文文件>
  └── bilingual
      └── <双语对照文件>
```

- 单语译文直接写入 `--output-dir`，保留输入文件的相对路径
- `--output-dir/bilingual` **按需创建**，仅当输入包含可输出双语的文件（如 `.txt`、`.epub`、字幕与歌词）时才写入双语对照文件；游戏工程、`.md`、`.json` 等不会生成空目录

---

## 语言代码

| 代码 | 语言 | 可作原文 | 可作译文 | 代码 | 语言 | 可作原文 | 可作译文 |
| :--- | :--- | :---: | :---: | :--- | :--- | :---: | :---: |
| `ALL` | 全部 / 不过滤原文 | 是 | 否 | `DE` | 德文 | 是 | 是 |
| `ZH` | 中文 | 是 | 是 | `FR` | 法文 | 是 | 是 |
| `ZH-HANT` | 中文（繁体） | 否 | 是 | `PL` | 波兰文 | 是 | 是 |
| `EN` | 英文 | 是 | 是 | `ES` | 西班牙文 | 是 | 是 |
| `JA` | 日文 | 是 | 是 | `IT` | 意大利文 | 是 | 是 |
| `KO` | 韩文 | 是 | 是 | `PT` | 葡萄牙文 | 是 | 是 |
| `RU` | 俄文 | 是 | 是 | `HU` | 匈牙利文 | 是 | 是 |
| `AR` | 阿拉伯文 | 是 | 是 | `TR` | 土耳其文 | 是 | 是 |
| `TH` | 泰文 | 是 | 是 | `ID` | 印尼文 | 是 | 是 |
| `VI` | 越南文 | 是 | 是 | — | — | — | — |

---

## 规则提示词与仅限 AGENT 的文件

- **规则隔离**：CLI 仅读取本次命令显式传入的规则与提示词文件，不会自动挂载桌面端的默认预设，任务结束后清理临时工程
- **不支持自动执行的文件（如 `.pdf`、`.xlsx`、`Translator++` `.trans`/`.tpp`、独立 `.rpy`、图片/漫画、音视频与通用工作区资产）**：这些类型必须交由图形界面内的 `AGENT` 处理。CLI 会排除它们并列在 `finished.excluded_files` 中；**若全部输入都没有可直接翻译/导出的内置格式文件，命令会报错结束**（发射 `status: "error"` 并以退出码 `1` 退出）
- CLI 不会自动打开输出文件夹，也不提供断点续传或单条重试参数

---

## stdout JSONL 状态事件

执行任务时，`stdout` 每行输出一个 JSON 事件：

| 事件 | 说明 |
| :--- | :--- |
| `started` | 命令已开始 |
| `progress` | 任务进度更新（含 `stats`: `total` / `skipped` / `failed` / `completed` / `pending` / `percent`） |
| `finished` | 命令结束，成功或失败都会输出；可选带 `excluded_files` 与 `source_operation` 字段 |

```jsonl
{"type":"started","command":"translate","timestamp":"2026-05-19T10:00:00.000Z"}
{"type":"progress","command":"translate","status":"running","timestamp":"2026-05-19T10:00:01.000Z","stats":{"total":120,"skipped":0,"failed":0,"completed":40,"pending":80,"percent":33.33333333333333}}
{"type":"finished","command":"translate","status":"done","timestamp":"2026-05-19T10:00:10.000Z"}
```

失败时 `finished` 会附带 `error.message`（如遇到仅有需由 AGENT 处理的资产时同时附带 `excluded_files`）：

```jsonl
{"type":"finished","command":"translate","status":"error","timestamp":"2026-05-19T10:00:10.000Z","error":{"message":"Translation task failed"}}
```

---

## stderr 与退出码

| 退出码 | 含义 | 常见场景 |
| :---: | :--- | :--- |
| `0` | 成功 | 翻译并导出成功，或成功输出 `--help` / `--version` |
| `1` | 运行期错误 | 输入路径不存在、无有效可导出文件、任务失败或导出失败 |
| `2` | 参数错误 | 没有匹配 `translate`、未知参数、缺少必填参数、规则或提示词扩展名不合法 |

---

## 使用示例

```bash
# Windows：翻译游戏或文件夹（省略 --source-language 默认全部，关闭源语言预过滤）
cli.exe translate --input "C:\Games\MyGame\game" --output-dir "C:\Output\MyGame" --target-language ZH

# 指定源语言预过滤、多个输入并挂载外部规则
cli.exe translate --input "C:\Games\MyGame\script1.txt" --input "C:\Games\MyGame\script2.txt" --output-dir "C:\Output\MyGame" --source-language JA --target-language ZH --prompt "C:\Rules\translation-prompt.txt" --glossary "C:\Rules\glossary.xlsx" --pre-replacement "C:\Rules\pre.json" --post-replacement "C:\Rules\post.json" --text-preserve "C:\Rules\preserve.xlsx"

# macOS / Linux
LinguaGacha --cli translate --input ./game --output-dir ./out --target-language ZH
LinguaGacha.AppImage --cli translate --input ./game --output-dir ./out --target-language ZH
```
