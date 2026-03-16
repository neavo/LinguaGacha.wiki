# CLI 模式

LinguaGacha 支持以 CLI 模式运行，适合自动化脚本、批量处理和无头环境。

## 参数说明

| 参数 | 说明 |
| :--- | :--- |
| `--cli` | 启用 CLI 模式。必填。 |
| `--project` | `.lg` 工程文件路径。必填。 |
| `--create` | 先创建新工程，再继续执行后续 CLI 流程。 |
| `--input` | 输入文件或输入目录路径。仅在使用 `--create` 时必填。 |
| `--config` | 配置文件路径。可选。文件不存在时会回退到默认配置。 |
| `--source_language` | 原文语言代码。可选，会覆盖配置中的原文语言。支持 `ALL`。 |
| `--target_language` | 译文语言代码。可选，会覆盖配置中的译文语言。不支持 `ALL`。 |
| `--continue` | 继续翻译。若工程已经有进度但未显式指定模式，这也是默认行为。 |
| `--reset` | 重建翻译条目并从头开始翻译。 |
| `--reset_failed` | 只重置失败条目，然后按继续模式运行。 |
| `--glossary` | 导入术语表规则文件。仅支持 `.json` / `.xlsx`。仅本次运行有效。 |
| `--pre_replacement` | 导入译前替换规则文件。仅支持 `.json` / `.xlsx`。仅本次运行有效。 |
| `--post_replacement` | 导入译后替换规则文件。仅支持 `.json` / `.xlsx`。仅本次运行有效。 |
| `--text_preserve` | 导入文本保留规则文件。仅支持 `.json` / `.xlsx`。仅本次运行有效。 |
| `--text_preserve_mode` | 文本保留模式，可选值为 `off`、`smart`、`custom`。 |
| `--translation_custom_prompt` | 导入翻译自定义提示词文本文件。仅本次运行有效。 |
| `--analysis_custom_prompt` | 导入分析自定义提示词文本文件。仅本次运行有效。 |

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

CLI 会按工程当前状态自动选择翻译模式：

1. 工程还没有翻译进度时，默认按 `NEW` 运行。
2. 工程已经有翻译进度时，默认按 `CONTINUE` 运行。
3. 使用 `--reset` 时，会先重建条目，再按 `NEW` 运行。
4. 使用 `--reset_failed` 时，会先重置失败条目，再按 `CONTINUE` 运行。

### 预过滤重算

如果 CLI 覆盖了原文语言、译文语言或相关过滤配置，启动翻译前会重新计算工程预过滤结果，让本次运行的跳过状态和当前参数保持一致。

## 质量规则与提示词行为

CLI 使用的是“本次运行专用”的临时质量规则快照，行为和 GUI 工程内规则不一样：

- 默认不读取工程里保存的术语表、替换规则、文本保留、自定义提示词。
- 只有本次命令行显式传入的规则和提示词会生效。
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

### `--text_preserve_mode` 组合规则

| 写法 | 实际行为 |
| :--- | :--- |
| 只传 `--text_preserve` | 等价于 `custom`。 |
| `--text_preserve_mode custom` + `--text_preserve` | 使用自定义文本保留规则文件。 |
| `--text_preserve_mode smart` | 使用智能文本保留，不允许再传 `--text_preserve`。 |
| `--text_preserve_mode off` | 关闭文本保留，不允许再传 `--text_preserve`。 |

## 兼容与弃用参数

下面两个旧参数仍然可用，但建议改用 `--translation_custom_prompt`：

| 参数 | 状态 | 说明 |
| :--- | :--- | :--- |
| `--custom_prompt_zh` | 兼容保留 | 旧版“翻译自定义提示词”参数。 |
| `--custom_prompt_en` | 兼容保留 | 旧版“翻译自定义提示词”参数。 |

当你同时传了多个翻译提示词参数时，实际优先级是：

```text
--translation_custom_prompt
  > --custom_prompt_zh
  > --custom_prompt_en
```

## 使用示例

### 创建新工程并立即开始翻译

```bash
LinguaGacha.exe --cli --create --input "C:\Games\MyGame\game" --project "C:\Projects\MyGame.lg"
```

### 对现有工程运行翻译

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --config "C:\Config\config.json"
```

### 重置后从头重跑

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --reset
```

### 只重试失败条目

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --reset_failed
```

### 覆盖语言设置

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --source_language JA --target_language ZH
```

### 关闭原文语言过滤

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --source_language ALL --target_language ZH
```

### 导入临时术语表和替换规则

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --glossary "C:\Rules\glossary.xlsx" --pre_replacement "C:\Rules\pre.json" --post_replacement "C:\Rules\post.json"
```

### 使用智能文本保留

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --text_preserve_mode smart
```

### 使用自定义文本保留

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --text_preserve "C:\Rules\preserve.json"
```

### 导入本次运行的自定义提示词

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --translation_custom_prompt "C:\Prompt\translation.txt" --analysis_custom_prompt "C:\Prompt\analysis.txt"
```

## 注意事项

- CLI 模式完成后会倒计时 3 秒自动退出。
- 如果 `--project` 不存在，程序会报错并退出。
- 如果 `--create` 时缺少 `--input` 或 `--project`，程序会报错并退出。
- 如果语言代码无效，程序会报错并退出。
- 如果规则文件不存在、扩展名不支持或读取失败，程序会报错并退出。
- `--target_language` 不支持 `ALL`。
