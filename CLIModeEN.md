# CLI Mode

LinguaGacha supports running in CLI mode for automation scripts, batch processing, or headless server environments.

## Arguments

| Argument | Description |
| :--- | :--- |
| `--cli` | Enable CLI mode (**Required**) |
| `--project` | Path to the `.lg` project file (**Required**) |
| `--create` | Create a new project instead of loading an existing one |
| `--input` | Input source directory or file (**Required** if `--create` is used) |
| `--config` | Path to the configuration file (Optional) |
| `--source_language` | Source language code (Optional, overrides config) |
| `--target_language` | Target language code (Optional, overrides config) |
| `--continue` / `--cont` | Continue translation (Default behavior if progress exists) |
| `--reset` | Reset and restart translation from scratch |
| `--reset_failed` | Reset failed entries and continue translation |
| `--glossary` | Path to glossary file (.json/.xlsx), effective for this run only |
| `--pre_replacement` | Path to pre-translation replacement rules file, effective for this run only |
| `--post_replacement` | Path to post-translation replacement rules file, effective for this run only |
| `--text_preserve` | Path to text preservation rules file, effective for this run only |
| `--text_preserve_mode` | Text preservation mode (`off`, `smart`, `custom`) |
| `--custom_prompt_zh` | Path to custom Chinese prompt file (.txt), effective for this run only |
| `--custom_prompt_en` | Path to custom English prompt file (.txt), effective for this run only |

### Supported Language Codes

| Code | Language | Code | Language |
|------|----------|------|----------|
| `ZH` | Chinese | `EN` | English |
| `JA` | Japanese | `KO` | Korean |
| `RU` | Russian | `AR` | Arabic |
| `DE` | German | `FR` | French |
| `PL` | Polish | `ES` | Spanish |
| `IT` | Italian | `PT` | Portuguese |
| `HU` | Hungarian | `TR` | Turkish |
| `TH` | Thai | `ID` | Indonesian |
| `VI` | Vietnamese | | |

## Automatic Mode Detection

The CLI mode automatically determines the translation behavior based on the project status:

1. **Fresh Project**: If the project has no progress, it defaults to `NEW` mode.
2. **Existing Progress**: If the project already has translation progress, it defaults to `CONTINUE` mode.
3. **Manual Override**: Use `--reset` to force a restart or `--continue` to explicitly request continuing.
4. **Retry Failed**: Use `--reset_failed` to prioritize resetting entries with 'Failed' status, then run in CONTINUE mode.

## Quality Control Rules

Quality control rules imported via CLI arguments (e.g., `--glossary`, `--pre_replacement`) have the following characteristics:
1. **Temporary**: These rules are effective **only** for the current CLI run and will **not** be saved to the project database.
2. **Override**: Once external rules are specified, CLI will **disable** the project's built-in rules of the same type and use only the provided rule files.

## Usage Examples

### Create a New Project and Start Translation

Create a new LinguaGacha project from a source directory and start translating immediately.

```bash
LinguaGacha.exe --cli --create --input "C:\Games\MyGame\game" --project "C:\Projects\MyGame.lg"
```

### Run Translation (Auto-Continue)

Run translation on an existing project. It will automatically continue from the last breakpoint if it was not finished.

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --config "config.json"
```

### Reset and Restart

Ignore existing progress and restart the translation task from the beginning.

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --reset
```

### Override Language Settings

You can override the source and target languages specified in the configuration.

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --source_language JA --target_language ZH
```

## Notes

- In CLI mode, the application will automatically exit after a 3-second countdown when translation is complete
- If the specified language code is invalid, the program will report an error and exit
- If the configuration file specified by `--config` does not exist, the default configuration will be used
