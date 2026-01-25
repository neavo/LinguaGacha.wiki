# CLI Mode

LinguaGacha supports running in CLI mode for automation or headless environments.

## Arguments

| Argument | Description |
| :--- | :--- |
| `--cli` | Enable CLI mode (**Required**) |
| `--project` | Path to the `.lg` project file (**Required**) |
| `--create` | Create a new project instead of loading an existing one |
| `--input` | Input source directory or file (**Required** if `--create` is used) |
| `--config` | Path to the configuration file (Optional) |
| `--source_language` | Source language code (e.g., JA, EN) (Optional, overrides config) |
| `--target_language` | Target language code (e.g., ZH, EN) (Optional, overrides config) |
| `--continue` / `--cont` | Continue translation (Default behavior if progress exists) |
| `--reset` | Reset and restart translation from scratch |

## Automatic Mode Detection

The CLI mode automatically determines the translation mode based on the project status:
1. **Fresh Project**: If the project has no progress, it defaults to `NEW` mode.
2. **Existing Progress**: If the project already has translation progress, it defaults to `CONTINUE` mode.
3. **Manual Override**: Use `--reset` to force a restart or `--continue` to explicitly request continuing.

## Usage

### Create a new project and start translation
Create a new LinguaGacha project from a source directory and start translating immediately.
```bash
LinguaGacha.exe --cli --create --input "C:\Games\MyGame\game" --project "C:\Projects\MyGame.lg"
```

### Run translation (Auto-continue)
Run translation on an existing project. It will automatically continue from the last breakpoint if it was not finished.
```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --config "config.json"
```

### Reset and restart
Ignore existing progress and restart the translation task from the beginning.
```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --reset
```

### Override languages
You can override the source and target languages specified in the configuration.
```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --source_language JA --target_language EN
```
