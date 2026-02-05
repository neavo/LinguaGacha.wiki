# CLI 模式 (命令行模式)

LinguaGacha 支持在 CLI 模式下运行，适用于自动化脚本、批量处理或无头服务器环境。

## 参数说明

| 参数 | 说明 |
| :--- | :--- |
| `--cli` | 启用 CLI 模式（**必选**） |
| `--project` | `.lg` 工程文件路径（**必选**） |
| `--create` | 创建新工程而不是加载现有工程 |
| `--input` | 输入源目录或文件路径（当使用 `--create` 时**必选**） |
| `--config` | 配置文件路径（可选） |
| `--source_language` | 源语言代码（可选，将覆盖配置） |
| `--target_language` | 目标语言代码（可选，将覆盖配置） |
| `--continue` / `--cont` | 继续翻译（当工程已有进度时为默认行为） |
| `--reset` | 重置并从头开始翻译 |
| `--reset_failed` | 重置失败的条目并继续翻译 |
| `--glossary` | 导入术语表文件路径（.json/.xlsx），仅本次运行有效 |
| `--pre_replacement` | 导入预替换规则文件路径，仅本次运行有效 |
| `--post_replacement` | 导入后置替换规则文件路径，仅本次运行有效 |
| `--text_preserve` | 导入文本保留规则文件路径，仅本次运行有效 |
| `--text_preserve_mode` | 文本保留模式 (`off`, `smart`, `custom`) |
| `--custom_prompt_zh` | 导入中文自定义提示词文件路径 (.txt)，仅本次运行有效 |
| `--custom_prompt_en` | 导入英文自定义提示词文件路径 (.txt)，仅本次运行有效 |

### 支持的语言代码

| 代码 | 语言 | 代码 | 语言 |
|------|------|------|------|
| `ZH` | 中文 | `EN` | 英文 |
| `JA` | 日文 | `KO` | 韩文 |
| `RU` | 俄文 | `AR` | 阿拉伯文 |
| `DE` | 德文 | `FR` | 法文 |
| `PL` | 波兰文 | `ES` | 西班牙文 |
| `IT` | 意大利文 | `PT` | 葡萄牙文 |
| `HU` | 匈牙利文 | `TR` | 土耳其文 |
| `TH` | 泰文 | `ID` | 印尼文 |
| `VI` | 越南文 | | |

## 自动模式识别

CLI 模式会自动根据工程状态决定翻译行为：

1. **全新工程**：如果工程没有任何进度，默认以 `NEW` (全新翻译) 模式运行。
2. **已有进度**：如果工程已存在翻译进度，默认以 `CONTINUE` (继续翻译) 模式运行。
3. **手动覆盖**：您可以使用 `--reset` 强制重新开始，或使用 `--continue` 显式要求继续。
4. **失败重试**：使用 `--reset_failed` 将优先重置状态为 Failed 的条目，然后以 CONTINUE 模式运行。

## 质量控制规则

在 CLI 模式下通过参数（如 `--glossary`, `--pre_replacement` 等）导入的质量控制规则具有以下特性：
1. **临时性**：这些规则仅对当前 CLI 运行有效，**不会**写入工程的数据库中。
2. **覆盖性**：一旦指定了外部规则，CLI 将**禁用**工程内原有的同类规则，仅使用参数提供的规则文件。

## 使用示例

### 创建新工程并开始翻译

从源目录创建一个新的 LinguaGacha 工程并立即开始翻译。

```bash
LinguaGacha.exe --cli --create --input "C:\Games\MyGame\game" --project "C:\Projects\MyGame.lg"
```

### 运行翻译（自动继续）

对现有工程运行翻译任务。如果上次未完成，会自动从断点继续。

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --config "config.json"
```

### 重置并重新翻译

忽略现有进度，从头开始翻译任务。

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --reset
```

### 覆盖语言设置

您可以覆盖配置文件中指定的源语言和目标语言。

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --source_language JA --target_language ZH
```

## 注意事项

- CLI 模式下，翻译完成后会自动倒计时 3 秒后退出
- 如果指定的语言代码无效，程序会报错并退出
- 使用 `--config` 指定的配置文件如果不存在，将使用默认配置
