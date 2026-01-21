# CLI Mode

LinguaGacha supports running in CLI mode for automation or headless environments.

## Arguments

| Argument | Description |
| :--- | :--- |
| `--cli` | Enable CLI mode (Required) |
| `--project` | Path to the `.lg` project file (Required) |
| `--create` | Create a new project instead of loading an existing one |
| `--input` | Input source directory or file (Required if `--create` is used) |
| `--config` | Path to the configuration file (Optional) |
| `--source_language` | Source language code (e.g., JA, EN) (Optional, overrides config) |
| `--target_language` | Target language code (e.g., ZH, EN) (Optional, overrides config) |

## Usage

### Create a new project

Create a new LinguaGacha project (`.lg` file) from a source directory or file.

```bash
LinguaGacha.exe --cli --create --input "C:\Games\MyGame\game" --project "C:\Projects\MyGame.lg"
```

### Run translation

Run translation on an existing project.

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --config "config.json"
```

### Override languages

You can override the source and target languages specified in the configuration.

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --source_language JA --target_language EN
```
