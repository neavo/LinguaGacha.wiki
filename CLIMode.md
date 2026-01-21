# CLI 模式 (命令行模式)

LinguaGacha 支持在 CLI 模式下运行，适用于自动化或无头环境。

## 参数说明

| 参数 | 说明 |
| :--- | :--- |
| `--cli` | 启用 CLI 模式（**必选**） |
| `--project` | `.lg` 工程文件路径（**必选**） |
| `--create` | 创建新工程而不是加载现有工程 |
| `--input` | 输入源目录或文件路径（当使用 `--create` 时**必选**） |
| `--config` | 配置文件路径（可选） |
| `--source_language` | 源语言代码（例如：JA, EN）（可选，将覆盖配置） |
| `--target_language` | 目标语言代码（例如：ZH, EN）（可选，将覆盖配置） |

## 使用示例

### 创建新工程

从源目录或文件创建一个新的 LinguaGacha 工程 (`.lg` 文件)。

```bash
LinguaGacha.exe --cli --create --input "C:\Games\MyGame\game" --project "C:\Projects\MyGame.lg"
```

### 运行翻译

对现有工程运行翻译任务。

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --config "config.json"
```

### 覆盖语言设置

您可以覆盖配置文件中指定的源语言和目标语言。

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --source_language JA --target_language EN
```
