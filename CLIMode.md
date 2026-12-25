## ⌨️ 什么是 CLI 模式

`LinguaGacha` 的命令行模式（CLI）直接运行**无人值守 `AGENT`**，面向自动化脚本、批量流水线和无头环境。

- **全格式通吃**：与桌面端 `AGENT` 共用同一运行时，支持内置直读直写格式以及漫画图片、音视频、`PDF`、`XLSX`、`Translator++`、各类游戏引擎等全部素材。
- **双命令覆盖标准与定制任务**：`translate` 一键跑完标准全流程翻译并导出；`run` 按自定义提示词执行任意 `AGENT` 任务。
- **只读复用桌面配置**：默认只读加载 `userdata/config.json`，沿用已在桌面端配置好的模型、角色设定与自定义指令、技能、代理与默认规则预设，不改写原配置文件。

```mermaid
flowchart TD
  Start(["启动 CLI"]) --> Mode{"选择子命令"}
  Mode -->|"translate"| Trans("标准全流程翻译与导出")
  Mode -->|"run"| Custom("按自定义提示词执行任务")
  Trans --> Stream("stdout 输出 JSONL 事件流")
  Custom --> Stream
  Stream --> Done(["输出 finished 终态并返回退出码"])
```

---

## 🚀 启动入口与命令语法

| 平台 | 命令入口 |
| :--- | :--- |
| Windows | `cli.exe` |
| macOS | `LinguaGacha --cli` |
| Linux | `./LinguaGacha.AppImage --cli` |

全局选项：`-h, --help`（查看帮助，也支持 `cli.exe translate -h`）、`-v, --version`（查看版本号）。

### `translate`：翻译文件或目录

```bash
cli.exe translate -i <path> -t <code> [-o <dir>] [-c <file>]
```

按标准翻译流程依次执行：识别并导入可翻译内容 → 提取术语 → 翻译全文 → 审校译文 → 导出翻译成果，并在结束前额外导出一份独立 JSON 术语表。

| 参数 | 必填 | 说明 |
| :--- | :---: | :--- |
| `-i, --input <路径>` | 是 | 指定**一个**待翻译的文件或目录 |
| `-t, --target-language <语言码>` | 是 | 译文语言代码，不能为 `ALL`（源语言固定为 `ALL`，不过滤混合语言素材） |
| `-o, --output <目录>` | 否 | 输出父目录，不存在时自动创建；默认使用 `--input` 所在的父目录 |
| `-c, --config <文件>` | 否 | 只读配置文件路径；默认读取 `userdata/config.json` |

### `run`：按自定义提示词执行任务

```bash
cli.exe run -p <text> -t <code> [-o <dir>] [-c <file>]
```

直接向无人值守 `AGENT` 发送自定义任务指令，适合指定局部翻译要求、仅提取术语、结构分析或修改游戏字体等场景。

| 参数 | 必填 | 说明 |
| :--- | :---: | :--- |
| `-p, --prompt <文本>` | 是 | 直接传入任务提示词文本（可在提示词内写明目标文件或目录路径） |
| `-t, --target-language <语言码>` | 是 | 译文语言代码，不能为 `ALL` |
| `-o, --output <目录>` | 否 | 输出父目录，不存在时自动创建；默认使用当前工作目录 |
| `-c, --config <文件>` | 否 | 只读配置文件路径；默认读取 `userdata/config.json` |

---

## 📦 交付物与无人值守规则

### 输出产物（位于 `-o, --output` 目录下）

同名目录或文件已存在时会自动追加 `_1`、`_2` 等后缀，不会覆盖既有成果：

| 命令 | 产出内容 | 完成要求 |
| :--- | :--- | :--- |
| `translate` | • 单语交付目录（如 `{名称}_译文`）<br>• 按需生成的双语对照目录（如 `{名称}_译文_双语对照`）<br>• 独立术语表 `{名称}_glossary.json`（空表也会生成） | 必须实际写出至少一个非空输出目录，否则判定失败（退出码 `1`） |
| `run` | • 由提示词决定是否导出文件<br>• 最终文字结论位于 `finished.summary` | 允许纯回复无文件产出；不会自动导出 `*_glossary.json` |

### 无人值守运行约定

- **临时工程自动清理**：每次运行独占临时 `.lg` 工程与工作区，任务结束自动回收，不会自动打开输出文件夹。
- **自动采用推荐决策**：遇到交互提问时自动选择第一项默认推荐方案，多资源包（如 Godot 扩展包）按识别顺序处理，全程无需人工应答。
- **游戏目录务必先备份**：清理临时工程**不会撤销**已对磁盘游戏目录做出的解包或准备改动；`translate` 传入目录或游戏可执行文件时，启动前会先向 `stderr` 输出备份提醒。

---

## 🌐 目标语言代码（`-t, --target-language`）

| 代码 | 语言 | 代码 | 语言 | 代码 | 语言 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ZH` | 中文（简体） | `KO` | 韩文 | `ES` | 西班牙文 |
| `ZH-HANT` | 中文（繁体） | `RU` | 俄文 | `IT` | 意大利文 |
| `EN` | 英文 | `AR` | 阿拉伯文 | `PT` | 葡萄牙文 |
| `JA` | 日文 | `DE` | 德文 | `HU` | 匈牙利文 |
| `FR` | 法文 | `PL` | 波兰文 | `TR` | 土耳其文 |
| `TH` | 泰文 | `ID` | 印尼文 | `VI` | 越南文 |

---

## 📡 `stdout` JSONL 事件与退出码

任务受理前的错误与游戏备份提醒输出到 `stderr`；受理后，`stdout` 每行实时输出一个 JSON 事件（均含 `type`、`command`、`timestamp`）：

| `type` | 作用与关键字段 |
| :--- | :--- |
| `started` | 任务已启动，含 `input`（`translate`）或 `prompt`（`run`）、`output_dir`、`target_language` |
| `progress` | 实时进度，按 `kind` 区分：<br>• `phase`：阶段变化（`phase`）<br>• `batch`：批量请求/翻译进度（`batch_kind`、`run_id`、`status`、`stats: { total, completed, failed, pending, percent }`）<br>• `script_output`：脚本最新输出行（`entry_id`、`line`）<br>• `compaction`：上下文压缩状态（`entry_id`、`status`） |
| `tool` | 工具调用开始（`status: "running"`，含 `input`）与结束（含 `output`、`duration_ms`） |
| `assistant` | 每段已完成的助手可见回复正文（`text`，不含思考过程） |
| `finished` | 任务终态（仅输出一次），含 `status`（`"done"` / `"error"`）、`outputs`（实际落盘的输出目录数组）、`glossary`（仅 `translate` 成功时）、`usage`、`summary` 及失败时的 `error` |

```jsonl
{"type":"started","input":"D:\\Manga\\Vol01","output_dir":"D:\\Output","target_language":"ZH","command":"translate","timestamp":"2026-12-24T10:00:00.000Z"}
{"type":"progress","kind":"phase","phase":"识别并扫描漫画页面","command":"translate","timestamp":"2026-12-24T10:00:02.000Z"}
{"type":"progress","kind":"batch","batch_kind":"request","run_id":"req_1","status":"running","stats":{"total":20,"completed":10,"failed":0,"pending":10,"percent":50},"command":"translate","timestamp":"2026-12-24T10:00:15.000Z"}
{"type":"finished","status":"done","outputs":["D:\\Output\\Vol01_译文","D:\\Output\\Vol01_译文_双语对照"],"glossary":"D:\\Output\\Vol01_glossary.json","summary":"已完成全部 20 页漫画翻译并导出。","command":"translate","timestamp":"2026-12-24T10:01:20.000Z"}
```

> 💡 **自动化判据**：请同时校验进程退出码为 `0` 且收到 `status: "done"` 的 `finished` 事件；若中途失败或中断，`finished.outputs` 仍会保留已成功落盘的目录以便回收。

### 退出码

| 退出码 | 含义 | 常见场景 |
| :---: | :--- | :--- |
| `0` | 成功 | 任务正常完成，或成功输出 `--help` / `--version` |
| `1` | 运行期错误 | 输入路径不存在、输出路径非目录、模型或任务失败、`translate` 无实际产物、进程被中断 |
| `2` | 参数用法错误 | 未知子命令或参数、缺少必填项、`--target-language` 非法或设为 `ALL` |

---

## 🧪 常用示例

```bash
# Windows：翻译整套漫画文件夹，默认输出到输入所在父目录
cli.exe translate -i "D:\Manga\Vol01" -t ZH

# Windows：翻译游戏目录并指定输出位置与自定义只读配置（操作前请先备份游戏目录）
cli.exe translate -i "D:\Games\MyGame" -t ZH -o "D:\Output" -c "D:\Configs\config.json"

# Windows：用 run 执行自定义提示词任务
cli.exe run -p "提取 D:\Novels\book.epub 的角色与专有名词术语表，整理成 Markdown 表格汇报，不导出译文" -t ZH

# macOS / Linux
LinguaGacha --cli translate -i ./media/episode01.mp4 -t ZH -o ./deliverables
./LinguaGacha.AppImage --cli run -p "将 ./MyGame 修改为应用内置字体" -t ZH
```
