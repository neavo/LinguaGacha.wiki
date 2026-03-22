# CLI Mode

LinguaGacha can run in CLI mode for automation scripts, batch processing, and headless environments.

The CLI currently supports two task types:

- `translation`: translation task, and the default task type. It is used when `--task` is omitted.
- `analysis`: glossary / term analysis task, enabled explicitly with `--task analysis`.

```mermaid
flowchart TD
    A["--cli"] --> B{"--task"}
    B -->|omitted| C["translation"]
    B -->|analysis| D["analysis"]
    D --> E["Auto mode: NEW / CONTINUE / RESET"]
    E --> F{"Final status"}
    F -->|SUCCESS| G["Auto-import candidate terms"]
    G --> H["Export glossary.json / glossary.xlsx"]
    F -->|STOPPED| I["Exit code 2"]
    F -->|FAILED| J["Exit code 1"]
    H --> K["Exit code 0"]
```

## Task Types

| Task | Description |
| :--- | :--- |
| `translation` | Translation task. Default value. Used for translation item processing. |
| `analysis` | Glossary / term analysis task. Extracts candidate terms and exports the final glossary after a successful run. |

## Arguments

### Shared arguments

| Argument | Description |
| :--- | :--- |
| `--cli` | Enable CLI mode. Required. |
| `--task` | Task type. Valid values are `translation` and `analysis`. Default is `translation`. |
| `--project` | Path to the `.lg` project file. Required. |
| `--create` | Create a new project first, then continue with the CLI workflow. |
| `--input` | Input file or input directory path. Required only when `--create` is used. |
| `--config` | Path to the config file. Optional. If the file exists, it is loaded; otherwise the default config is used. |
| `--source_language` | Source language code. Optional. Overrides the config value. Supports `ALL`. |
| `--target_language` | Target language code. Optional. Overrides the config value. `ALL` is not supported. |
| `--continue` | Explicitly continue the current task. If task progress already exists, the CLI may also continue automatically. |
| `--reset` | Reset the current task and run again. The reset semantics differ between translation and analysis. |
| `--reset_failed` | Reset failed work only, then continue. “Failed work” is defined differently for translation and analysis. |

### Rule and prompt arguments

| Argument | Description |
| :--- | :--- |
| `--glossary` | Import a glossary rule file. Supports `.json` / `.xlsx` only. Effective for this run only. |
| `--pre_replacement` | Import a pre-translation replacement rule file. Supports `.json` / `.xlsx` only. Effective for this run only. |
| `--post_replacement` | Import a post-translation replacement rule file. Supports `.json` / `.xlsx` only. Effective for this run only. |
| `--text_preserve` | Import a text preservation rule file. Supports `.json` / `.xlsx` only. Effective for this run only. |
| `--text_preserve_mode` | Text preservation mode. Valid values are `off`, `smart`, and `custom`. |
| `--translation_custom_prompt` | Import a translation custom prompt text file. Effective for this run only. |
| `--analysis_custom_prompt` | Import an analysis custom prompt text file. Effective for this run only. |
| `--custom_prompt_zh` | Legacy translation prompt argument kept for compatibility. Prefer `--translation_custom_prompt`. |
| `--custom_prompt_en` | Legacy translation prompt argument kept for compatibility. Prefer `--translation_custom_prompt`. |

## Applicability and Behavior Differences

### Argument applicability matrix

| Argument | `translation` | `analysis` | Notes |
| :--- | :---: | :---: | :--- |
| `--task` | ✅ | ✅ | Defaults to `translation` when omitted. |
| `--continue` / `--reset` / `--reset_failed` | ✅ | ✅ | Supported by both tasks, but mode detection differs. |
| `--glossary` | ✅ | ⚠️ Not used by the current analysis prompt path | Analysis does not inject CLI glossary entries into the analysis prompt. |
| `--pre_replacement` | ✅ | ⚠️ Not used by the current analysis prompt path | Currently translation-only in practice. |
| `--post_replacement` | ✅ | ⚠️ Not used by the current analysis prompt path | Currently translation-only in practice. |
| `--text_preserve` | ✅ | ⚠️ Not used by the current analysis prompt path | Currently translation-only in practice. |
| `--text_preserve_mode` | ✅ | ⚠️ Not used by the current analysis prompt path | Currently translation-only in practice. |
| `--translation_custom_prompt` | ✅ | ❌ | Read only by translation tasks. |
| `--analysis_custom_prompt` | ❌ | ✅ | Read only by analysis tasks. |
| `--custom_prompt_zh` | ✅ | ❌ | Legacy translation prompt argument. |
| `--custom_prompt_en` | ✅ | ❌ | Legacy translation prompt argument. |

### Temporary rules and prompt behavior

CLI uses a temporary quality-rule snapshot for the current run, and that behavior differs from project rules in the GUI:

- By default, it does not read the project's saved glossary, replacement rules, text preservation settings, or custom prompts.
- Only the rules and prompts explicitly passed in the current CLI command are used for this run.
- Nothing passed in by CLI is written back into the `.lg` project.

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

Important difference:

- Translation tasks use the CLI glossary, replacement rules, text preservation, and translation prompts.
- Analysis tasks currently read only the analysis template and `--analysis_custom_prompt`. They do not inject `--glossary`, `--pre_replacement`, `--post_replacement`, `--text_preserve`, or `--text_preserve_mode` into the analysis prompt.

### `--text_preserve_mode` combinations

| Usage | Actual behavior |
| :--- | :--- |
| Only `--text_preserve` | Treated as `custom`. |
| `--text_preserve_mode custom` + `--text_preserve` | Uses the custom text preservation rule file. |
| `--text_preserve_mode smart` | Uses smart text preservation and does not allow `--text_preserve`. |
| `--text_preserve_mode off` | Disables text preservation and does not allow `--text_preserve`. |

### Translation prompt compatibility priority

If multiple translation prompt arguments are passed together, the effective priority is:

```text
--translation_custom_prompt
  > --custom_prompt_zh
  > --custom_prompt_en
```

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

### Translation task

The CLI chooses the translation mode from the current project state:

1. If the project has no translation progress, it runs as `NEW`.
2. If the project already has translation progress, it runs as `CONTINUE`.
3. If `--reset` is used, it rebuilds translation items first and then runs as `NEW`.
4. If `--reset_failed` is used, it resets failed translation items first and then runs as `CONTINUE`.

### Analysis task

The CLI chooses the analysis mode from the current analysis progress snapshot:

1. If the project has no analysis progress, it runs as `NEW`.
2. If the project already has analysis progress, it runs as `CONTINUE`.
3. If `--reset` is used, it runs as `RESET` to rebuild the analysis corpus.
4. If `--reset_failed` is used, it resets failed analysis checkpoints first and then runs as `CONTINUE`.
5. If `--continue` is used, it explicitly runs as `CONTINUE`.

### Prefilter recalculation

If the CLI overrides source language, target language, or related filtering options, it recalculates project prefilter results before the task starts so the skip states match the current arguments.

- Translation tasks use the translation-side prefilter recalculation path.
- Analysis tasks use the analysis-side prefilter recalculation path, with internal reasons labeled as `cli_analysis` or `cli_analysis_reset`.

## Analysis Results and Output Files

When `--task analysis` finishes successfully, the CLI automatically performs the following finalization steps:

1. Import candidate terms into the formal glossary.
2. Create a `<project_name>_glossary/` directory next to the project file.
3. Export the final glossary to these two files:
   - `glossary.json`
   - `glossary.xlsx`

For example, if the project file is:

```text
C:\Projects\MyGame.lg
```

the default export directory will be:

```text
C:\Projects\MyGame_glossary\
```

and the exported files will be:

```text
C:\Projects\MyGame_glossary\glossary.json
C:\Projects\MyGame_glossary\glossary.xlsx
```

Notes:

- The final glossary is exported only when the analysis task ends with success.
- Stopped or failed analysis runs do not produce the final exported files.
- Cases such as “no analyzable items”, which do not reach the normal DONE finalization path, also exit as failures.

## Exit Codes

| Exit code | Meaning |
| :--- | :--- |
| `0` | Success |
| `1` | Failure |
| `2` | Stopped |

## Examples

### Create a New Project and Start Translation Immediately

```bash
LinguaGacha.exe --cli --create --input "C:\Games\MyGame\game" --project "C:\Projects\MyGame.lg"
```

### Run Translation on an Existing Project

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --config "C:\Config\config.json"
```

### Reset and Restart Translation from Scratch

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --reset
```

### Retry Failed Translation Items Only

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --reset_failed
```

### Override Language Settings for Translation

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --source_language JA --target_language ZH
```

### Disable Source-Language Filtering for Translation

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --source_language ALL --target_language ZH
```

### Import Temporary Glossary and Replacement Rules for Translation

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --glossary "C:\Rules\glossary.xlsx" --pre_replacement "C:\Rules\pre.json" --post_replacement "C:\Rules\post.json"
```

### Use Smart Text Preservation for Translation

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --text_preserve_mode smart
```

### Use Custom Text Preservation for Translation

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --text_preserve "C:\Rules\preserve.json"
```

### Import a Translation Prompt for This Run

```bash
LinguaGacha.exe --cli --project "C:\Projects\MyGame.lg" --translation_custom_prompt "C:\Prompt\translation.txt"
```

### Run Analysis on an Existing Project

```bash
LinguaGacha.exe --cli --task analysis --project "C:\Projects\MyGame.lg"
```

### Create a New Project and Run Analysis Immediately

```bash
LinguaGacha.exe --cli --task analysis --create --input "C:\Games\MyGame\game" --project "C:\Projects\MyGame.lg"
```

### Reset and Restart Analysis from Scratch

```bash
LinguaGacha.exe --cli --task analysis --project "C:\Projects\MyGame.lg" --reset
```

### Retry Failed Analysis Checkpoints Only

```bash
LinguaGacha.exe --cli --task analysis --project "C:\Projects\MyGame.lg" --reset_failed
```

### Import an Analysis Prompt for This Run

```bash
LinguaGacha.exe --cli --task analysis --project "C:\Projects\MyGame.lg" --analysis_custom_prompt "C:\Prompt\analysis.txt"
```

## Notes

- The program exits with an error if `--project` does not exist.
- The program exits with an error if `--create` is used without `--input` or `--project`.
- The program exits with an error if a language code is invalid.
- The program exits with an error if a rule file does not exist, uses an unsupported extension, or cannot be read.
- `--target_language` does not support `ALL`.
- The current analysis task does not inject CLI glossary, replacement rules, or text preservation rules into the analysis prompt.
