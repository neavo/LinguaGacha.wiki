# CLI Mode

LinguaGacha can run in CLI mode for automation scripts, batch processing, and headless environments.

## Arguments

| Argument | Description |
| :--- | :--- |
| `--cli` | Enable CLI mode. Required. |
| `--project` | Path to the `.lg` project file. Required. |
| `--create` | Create a new project first, then continue with the CLI workflow. |
| `--input` | Input file or input directory path. Required only when `--create` is used. |
| `--config` | Path to the config file. Optional. If the file does not exist, the default config is used. |
| `--source_language` | Source language code. Optional. Overrides the config value. Supports `ALL`. |
| `--target_language` | Target language code. Optional. Overrides the config value. `ALL` is not supported. |
| `--continue` | Continue translation. This is also the default behavior when the project already has progress. |
| `--reset` | Rebuild translation items and restart from the beginning. |
| `--reset_failed` | Reset failed items only, then continue translation. |
| `--glossary` | Import a glossary rule file. Supports `.json` / `.xlsx` only. Effective for this run only. |
| `--pre_replacement` | Import a pre-translation replacement rule file. Supports `.json` / `.xlsx` only. Effective for this run only. |
| `--post_replacement` | Import a post-translation replacement rule file. Supports `.json` / `.xlsx` only. Effective for this run only. |
| `--text_preserve` | Import a text preservation rule file. Supports `.json` / `.xlsx` only. Effective for this run only. |
| `--text_preserve_mode` | Text preservation mode. Valid values are `off`, `smart`, and `custom`. |
| `--translation_custom_prompt` | Import a translation custom prompt text file. Effective for this run only. |
| `--analysis_custom_prompt` | Import an analysis custom prompt text file. Effective for this run only. |

## Language Codes

| Code | Language | Code | Language |
| :--- | :--- | :--- | :--- |
| `ZH` | Chinese | `EN` | English |
| `JA` | Japanese | `KO` | Korean |
| `RU` | Russian | `AR` | Arabic |
| `DE` | German | `FR` | French |
| `PL` | Polish | `ES` | Spanish |
| `IT` | Italian | `PT` | Portuguese |
| `HU` | Hungarian | `TR` | Turkish |
| `TH` | Thai | `ID` | Indonesian |
| `VI` | Vietnamese |  |  |

### What `ALL` Means

- `ALL` is supported only by `--source_language`.
- `--source_language ALL` disables source-language filtering.
- After that, items will not be skipped just because they do not match a specific source language.
- `--target_language ALL` causes an error and the program exits.

## Automatic Mode Detection

The CLI chooses the translation mode from the current project state:

1. If the project has no translation progress, it runs as `NEW`.
2. If the project already has translation progress, it runs as `CONTINUE`.
3. If `--reset` is used, it rebuilds items first and then runs as `NEW`.
4. If `--reset_failed` is used, it resets failed items first and then runs as `CONTINUE`.

### Prefilter Recalculation

If the CLI overrides source language, target language, or related filtering options, it recalculates project prefilter results before translation starts so the skip states match the current arguments.

## Quality Rules and Prompt Behavior

CLI uses a temporary quality-rule snapshot for the current run, which behaves differently from project rules in the GUI:

- By default, it does not read the project's saved glossary, replacement rules, text preservation settings, or custom prompts.
- Only the rules and prompts explicitly passed in this CLI command are used.
- Nothing provided by CLI is written back into the `.lg` project.

You can think of it like this:

```text
CLI starts
  |
  +-- ignore project quality rules
  |
  +-- use only rules / prompts passed this time
  |
  +-- do not save them back to the project
```

### `--text_preserve_mode` Combinations

| Usage | Actual behavior |
| :--- | :--- |
| Only `--text_preserve` | Treated as `custom`. |
| `--text_preserve_mode custom` + `--text_preserve` | Uses the custom text preservation rule file. |
| `--text_preserve_mode smart` | Uses smart text preservation and does not allow `--text_preserve`. |
| `--text_preserve_mode off` | Disables text preservation and does not allow `--text_preserve`. |

## Compatibility and Deprecated Arguments

The following old arguments still work, but `--translation_custom_prompt` is the recommended replacement:

| Argument | Status | Description |
| :--- | :--- | :--- |
| `--custom_prompt_zh` | Kept for compatibility | Legacy translation custom prompt argument. |
| `--custom_prompt_en` | Kept for compatibility | Legacy translation custom prompt argument. |

If multiple translation prompt arguments are passed together, the actual priority is:

```text
--translation_custom_prompt
  > --custom_prompt_zh
  > --custom_prompt_en
```

## Examples

### Create a New Project and Start Translation Immediately

```bash
LinguaGacha.exe --cli --create --input "C:\Games\MyGame\game" --project "C:\Projects\MyGame.lg"
```

### Run Translation on an Existing Project

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --config "C:\Config\config.json"
```

### Reset and Restart from Scratch

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --reset
```

### Retry Failed Items Only

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --reset_failed
```

### Override Language Settings

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --source_language JA --target_language ZH
```

### Disable Source-Language Filtering

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --source_language ALL --target_language ZH
```

### Import Temporary Glossary and Replacement Rules

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --glossary "C:\Rules\glossary.xlsx" --pre_replacement "C:\Rules\pre.json" --post_replacement "C:\Rules\post.json"
```

### Use Smart Text Preservation

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --text_preserve_mode smart
```

### Use Custom Text Preservation

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --text_preserve "C:\Rules\preserve.json"
```

### Import Custom Prompts for This Run

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --translation_custom_prompt "C:\Prompt\translation.txt" --analysis_custom_prompt "C:\Prompt\analysis.txt"
```

## Notes

- In CLI mode, the app exits automatically after a 3-second countdown when work is done.
- If `--project` does not exist, the program exits with an error.
- If `--create` is used without `--input` or `--project`, the program exits with an error.
- If a language code is invalid, the program exits with an error.
- If a rule file does not exist, has an unsupported extension, or cannot be read, the program exits with an error.
- `--target_language` does not support `ALL`.
