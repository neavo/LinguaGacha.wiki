# CLI 模式

LinguaGacha 支持以 CLI 模式运行，适合自动化脚本、批量处理和无头环境。

当前 CLI 支持两类任务：

- `translation`：翻译任务，默认任务类型。省略 `--task` 时会自动使用它。
- `analysis`：术语分析任务，需要显式传入 `--task analysis`。

```mermaid
flowchart TD
    A["--cli"] --> B{"--task"}
    B -->|省略| C["translation"]
    B -->|analysis| D["analysis"]
    D --> E["自动判定模式: NEW / CONTINUE / RESET"]
    E --> F{"最终状态"}
    F -->|SUCCESS| G["自动导入候选术语"]
    G --> H["导出 glossary.json / glossary.xlsx"]
    F -->|STOPPED| I["退出码 2"]
    F -->|FAILED| J["退出码 1"]
    H --> K["退出码 0"]
```

## Task 类型

| Task | 说明 |
| :--- | :--- |
| `translation` | 翻译任务。默认值。用于翻译条目处理。 |
| `analysis` | 术语分析任务。用于抽取候选术语并在成功后导出最终术语表。 |

## 参数说明

### 通用参数

| 参数 | 说明 |
| :--- | :--- |
| `--cli` | 启用 CLI 模式。必填。 |
| `--task` | 任务类型，可选值为 `translation` / `analysis`。默认值为 `translation`。 |
| `--project` | `.lg` 工程文件路径。必填。 |
| `--create` | 先创建新工程，再继续执行后续 CLI 流程。 |
| `--input` | 输入文件或输入目录路径。仅在使用 `--create` 时必填。 |
| `--config` | 配置文件路径。可选。文件存在时读取该配置，否则回退到默认配置。 |
| `--source_language` | 原文语言代码。可选，会覆盖配置中的原文语言。支持 `ALL`。 |
| `--target_language` | 译文语言代码。可选，会覆盖配置中的译文语言。不支持 `ALL`。 |
| `--continue` | 显式继续当前任务。若未显式指定而工程已有相应进度，也可能自动续跑。 |
| `--reset` | 重置当前任务后重新运行。翻译与分析的重置语义不同，见下文。 |
| `--reset_failed` | 只重置失败项后继续运行。翻译与分析的失败项定义不同，见下文。 |

### 规则与提示词参数

| 参数 | 说明 |
| :--- | :--- |
| `--glossary` | 导入术语表规则文件。仅支持 `.json` / `.xlsx`。仅本次运行有效。 |
| `--pre_replacement` | 导入译前替换规则文件。仅支持 `.json` / `.xlsx`。仅本次运行有效。 |
| `--post_replacement` | 导入译后替换规则文件。仅支持 `.json` / `.xlsx`。仅本次运行有效。 |
| `--text_preserve` | 导入文本保留规则文件。仅支持 `.json` / `.xlsx`。仅本次运行有效。 |
| `--text_preserve_mode` | 文本保留模式，可选值为 `off`、`smart`、`custom`。 |
| `--translation_custom_prompt` | 导入翻译自定义提示词文本文件。仅本次运行有效。 |
| `--analysis_custom_prompt` | 导入分析自定义提示词文本文件。仅本次运行有效。 |
| `--custom_prompt_zh` | 已兼容保留的旧版翻译提示词参数。建议改用 `--translation_custom_prompt`。 |
| `--custom_prompt_en` | 已兼容保留的旧版翻译提示词参数。建议改用 `--translation_custom_prompt`。 |

## 参数适用性与行为差异

### 参数适用性矩阵

| 参数 | `translation` | `analysis` | 说明 |
| :--- | :---: | :---: | :--- |
| `--task` | ✅ | ✅ | 省略时默认走 `translation`。 |
| `--continue` / `--reset` / `--reset_failed` | ✅ | ✅ | 两类任务都支持，但模式判定逻辑不同。 |
| `--glossary` | ✅ | ⚠️ 当前不参与分析提示词生成 | 分析链路不会把 CLI 术语表拼进分析提示词。 |
| `--pre_replacement` | ✅ | ⚠️ 当前不参与分析提示词生成 | 当前仅影响翻译链路。 |
| `--post_replacement` | ✅ | ⚠️ 当前不参与分析提示词生成 | 当前仅影响翻译链路。 |
| `--text_preserve` | ✅ | ⚠️ 当前不参与分析提示词生成 | 当前仅影响翻译链路。 |
| `--text_preserve_mode` | ✅ | ⚠️ 当前不参与分析提示词生成 | 当前仅影响翻译链路。 |
| `--translation_custom_prompt` | ✅ | ❌ | 仅翻译任务读取。 |
| `--analysis_custom_prompt` | ❌ | ✅ | 仅分析任务读取。 |
| `--custom_prompt_zh` | ✅ | ❌ | 旧版翻译提示词参数。 |
| `--custom_prompt_en` | ✅ | ❌ | 旧版翻译提示词参数。 |

### 临时规则与提示词行为

CLI 使用的是“本次运行专用”的临时质量规则快照，行为和 GUI 工程内规则不同：

- 默认不读取工程里保存的术语表、替换规则、文本保留、自定义提示词。
- 只有本次命令行显式传入的规则和提示词会进入本次运行上下文。
- CLI 传入的内容只在本次运行有效，不会写回 `.lg` 工程。

可以把它理解成这样：

```text
CLI 启动
  |
  +-- 不用工程里原有质量规则
  |
  +-- 只用这次命令行传入的规则 / 提示词
  |
  +-- 本次运行结束后不保存回工程
```

其中需要特别注意：

- 翻译任务会使用 CLI 传入的术语表、替换规则、文本保留和翻译提示词。
- 分析任务当前只会读取分析模板和 `--analysis_custom_prompt`，不会把 `--glossary`、`--pre_replacement`、`--post_replacement`、`--text_preserve`、`--text_preserve_mode` 拼进分析提示词。

### `--text_preserve_mode` 组合规则

| 写法 | 实际行为 |
| :--- | :--- |
| 只传 `--text_preserve` | 等价于 `custom`。 |
| `--text_preserve_mode custom` + `--text_preserve` | 使用自定义文本保留规则文件。 |
| `--text_preserve_mode smart` | 使用智能文本保留，不允许再传 `--text_preserve`。 |
| `--text_preserve_mode off` | 关闭文本保留，不允许再传 `--text_preserve`。 |

### 翻译提示词兼容参数优先级

当你同时传了多个翻译提示词参数时，实际优先级是：

```text
--translation_custom_prompt
  > --custom_prompt_zh
  > --custom_prompt_en
```

## 语言代码

| 代码 | 语言 | 代码 | 语言 |
| :--- | :--- | :--- | :--- |
| `ZH` | 中文 | `EN` | 英文 |
| `JA` | 日文 | `KO` | 韩文 |
| `RU` | 俄文 | `AR` | 阿拉伯文 |
| `DE` | 德文 | `FR` | 法文 |
| `PL` | 波兰文 | `ES` | 西班牙文 |
| `IT` | 意大利文 | `PT` | 葡萄牙文 |
| `HU` | 匈牙利文 | `TR` | 土耳其文 |
| `TH` | 泰文 | `ID` | 印尼文 |
| `VI` | 越南文 |  |  |

### `ALL` 的含义

- `ALL` 只支持 `--source_language`。
- `--source_language ALL` 表示关闭原文语言过滤。
- 关闭后，条目不会再因为“不是目标原文语言”而被标记为跳过。
- `--target_language ALL` 会直接报错并退出。

## 自动模式识别

### 翻译任务

CLI 会按工程当前状态自动选择翻译模式：

1. 工程还没有翻译进度时，默认按 `NEW` 运行。
2. 工程已经有翻译进度时，默认按 `CONTINUE` 运行。
3. 使用 `--reset` 时，会先重建翻译条目，再按 `NEW` 运行。
4. 使用 `--reset_failed` 时，会先重置失败翻译条目，再按 `CONTINUE` 运行。

### 分析任务

CLI 会按分析进度快照自动选择分析模式：

1. 工程还没有分析进度时，默认按 `NEW` 运行。
2. 工程已经有分析进度时，默认按 `CONTINUE` 运行。
3. 使用 `--reset` 时，会按 `RESET` 运行，重新构建分析语料。
4. 使用 `--reset_failed` 时，会先重置失败的 analysis checkpoint，再按 `CONTINUE` 运行。
5. 使用 `--continue` 时，会显式按 `CONTINUE` 运行。

### 预过滤重算

如果 CLI 覆盖了原文语言、译文语言或相关过滤配置，启动任务前会重新计算工程预过滤结果，让本次运行的跳过状态和当前参数保持一致。

- 翻译任务会使用翻译口径的预过滤重算。
- 分析任务会使用分析口径的预过滤重算，内部原因会标记为 `cli_analysis` 或 `cli_analysis_reset`。

## 分析任务结果与产物

当 `--task analysis` 成功完成时，CLI 会自动执行以下收尾流程：

1. 把候选术语导入正式术语表。
2. 在工程同目录下创建 `<工程名>_glossary/` 目录。
3. 导出最终术语表到以下两个文件：
   - `glossary.json`
   - `glossary.xlsx`

例如，工程文件是：

```text
C:\Projects\MyGame.lg
```

则默认导出目录为：

```text
C:\Projects\MyGame_glossary\
```

导出文件为：

```text
C:\Projects\MyGame_glossary\glossary.json
C:\Projects\MyGame_glossary\glossary.xlsx
```

注意：

- 只有分析任务最终状态为成功时，才会自动导出最终术语表。
- 分析任务停止或失败时，不会产出最终导出文件。
- “无可分析条目”这类不会进入正常 DONE 收尾的场景，也会按失败退出。

## 退出码

| 退出码 | 含义 |
| :--- | :--- |
| `0` | 成功 |
| `1` | 失败 |
| `2` | 停止 |

## 使用示例

### 创建新工程并立即开始翻译

```bash
LinguaGacha.exe --cli --create --input "C:\Games\MyGame\game" --project "C:\Projects\MyGame.lg"
```

### 对现有工程运行翻译

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --config "C:\Config\config.json"
```

### 翻译任务重置后从头重跑

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --reset
```

### 翻译任务只重试失败条目

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --reset_failed
```

### 翻译任务覆盖语言设置

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --source_language JA --target_language ZH
```

### 翻译任务关闭原文语言过滤

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --source_language ALL --target_language ZH
```

### 翻译任务导入临时术语表和替换规则

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --glossary "C:\Rules\glossary.xlsx" --pre_replacement "C:\Rules\pre.json" --post_replacement "C:\Rules\post.json"
```

### 翻译任务使用智能文本保留

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --text_preserve_mode smart
```

### 翻译任务使用自定义文本保留

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --text_preserve "C:\Rules\preserve.json"
```

### 翻译任务导入本次运行的自定义提示词

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --translation_custom_prompt "C:\Prompt\translation.txt"
```

### 对现有工程运行分析

```bash
LinguaGacha.exe --cli --task analysis --project "C:\Projects\MyGame.lg"
```

### 创建新工程并立即运行分析

```bash
LinguaGacha.exe --cli --task analysis --create --input "C:\Games\MyGame\game" --project "C:\Projects\MyGame.lg"
```

### 分析任务重置后从头重跑

```bash
LinguaGacha.exe --cli --task analysis --project "C:\Projects\MyGame.lg" --reset
```

### 分析任务只重试失败 checkpoint

```bash
LinguaGacha.exe --cli --task analysis --project "C:\Projects\MyGame.lg" --reset_failed
```

### 分析任务导入本次运行的自定义提示词

```bash
LinguaGacha.exe --cli --task analysis --project "C:\Projects\MyGame.lg" --analysis_custom_prompt "C:\Prompt\analysis.txt"
```

## 注意事项

- `--project` 不存在时，程序会报错并退出。
- `--create` 时缺少 `--input` 或 `--project`，程序会报错并退出。
- 语言代码无效时，程序会报错并退出。
- 规则文件不存在、扩展名不支持或读取失败时，程序会报错并退出。
- `--target_language` 不支持 `ALL`。
- 当前分析任务不会把 CLI 术语表、替换规则和文本保留规则拼入分析提示词。
