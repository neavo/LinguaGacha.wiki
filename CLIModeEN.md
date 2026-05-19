# CLI Mode

LinguaGacha CLI mode is designed for automation scripts, batch processing, and headless environments. The current CLI uses command-style entry points: choose `translate` or `analyze`, pass input files or folders, an output directory, and language options, then read the generated files from the output directory.

```mermaid
flowchart TD
  A["Start CLI"] --> B{"Command"}
  B -->|"translate"| C["Translate input files / folders"]
  B -->|"analyze"| D["Analyze input files / folders"]
  C --> E["Write translation output to --output-dir"]
  D --> F["Write glossary.json / glossary.xlsx to --output-dir"]
  C --> G["Write JSONL status events to stdout"]
  D --> G
  G --> H["Finish and return an exit code"]
```

## Launching

| Platform | Entry point |
| :--- | :--- |
| Windows | `cli.exe` |
| macOS | `LinguaGacha --cli` |
| Linux | `LinguaGacha.AppImage --cli` |

Global options:

| Option | Description |
| :--- | :--- |
| `--help` | Show global help. |
| `--version` | Show the version. |

Command help:

```bash
cli.exe translate --help
cli.exe analyze --help
```

## Commands

| Command | Purpose | Output location |
| :--- | :--- | :--- |
| `translate` | Translate text from the input files or folders. | `--output-dir` |
| `analyze` | Extract candidate terms from the input files or folders and export a glossary. | `--output-dir` |

## Shared Options

Both `translate` and `analyze` require these options:

| Option | Required | Description |
| :--- | :---: | :--- |
| `--input <path>` | Yes | Input file or folder. Can be repeated; the provided order is preserved. |
| `--output-dir <dir>` | Yes | Output directory. It is created automatically if it does not exist. |
| `--source-language <code>` | Yes | Source language. Allows `ALL`. |
| `--target-language <code>` | Yes | Translation language. Does not allow `ALL`. |
| `--prompt <file>` | No | `.txt` custom prompt. `translate` uses it as the translation prompt; `analyze` uses it as the analysis prompt. |

`--input` and resource files must already exist. `--output-dir` may be created by the CLI. Option names use hyphens, such as `--source-language`, not the old underscore form `--source_language`.

## translate Options

`translate` also supports these translation rule files:

| Option | Format | Description |
| :--- | :--- | :--- |
| `--glossary <file>` | `.json` / `.xlsx` | Glossary used by this translation run. |
| `--pre-replacement <file>` | `.json` / `.xlsx` | Pre-translation replacement rules used by this run. |
| `--post-replacement <file>` | `.json` / `.xlsx` | Post-translation replacement rules used by this run. |
| `--text-preserve <file>` | `.json` / `.xlsx` | Custom text-preservation rules used by this run. |

These options are supported only by `translate`. Passing `--glossary`, `--pre-replacement`, `--post-replacement`, or `--text-preserve` to `analyze` is a usage error.

## analyze Options

`analyze` currently supports only the shared options and `--prompt`. After analysis finishes, it exports candidate terms to `--output-dir`:

```text
glossary.json
glossary.xlsx
```

## Language Codes

| Code | Language | Source | Translation |
| :--- | :--- | :---: | :---: |
| `ALL` | All / disable source-language filtering | Yes | No |
| `ZH` | Chinese | Yes | Yes |
| `ZH-HANT` | Traditional Chinese | No | Yes |
| `EN` | English | Yes | Yes |
| `JA` | Japanese | Yes | Yes |
| `KO` | Korean | Yes | Yes |
| `RU` | Russian | Yes | Yes |
| `AR` | Arabic | Yes | Yes |
| `DE` | German | Yes | Yes |
| `FR` | French | Yes | Yes |
| `PL` | Polish | Yes | Yes |
| `ES` | Spanish | Yes | Yes |
| `IT` | Italian | Yes | Yes |
| `PT` | Portuguese | Yes | Yes |
| `HU` | Hungarian | Yes | Yes |
| `TR` | Turkish | Yes | Yes |
| `TH` | Thai | Yes | Yes |
| `ID` | Indonesian | Yes | Yes |
| `VI` | Vietnamese | Yes | Yes |

Language codes are case-insensitive and are normalized to uppercase. `--source-language ALL` disables source-language filtering. `--target-language ALL` is rejected.

## Rule and Prompt Behavior

The CLI uses only the rule and prompt files explicitly passed in the current command. When no resource file is passed, the application uses its default behavior.

```text
CLI starts
  |
  +-- validate input paths and resource files
  |
  +-- run translate or analyze
  |
  +-- export output to --output-dir
```

Notes:

- Resources apply only to the current CLI run.
- The CLI does not open the output folder automatically.
- Commands always run a full task. The current command-line interface does not expose continue, reset, or retry-failed options.

## stdout JSONL Status

When a job is running, stdout contains only one compact JSON object per line, which is intended for scripts. Event types are fixed:

| Event | Description |
| :--- | :--- |
| `started` | The command has started. |
| `progress` | Task progress changed. |
| `finished` | The command finished. Both success and failure use this event. |

Example:

```jsonl
{"type":"started","command":"translate","timestamp":"2026-05-19T10:00:00.000Z"}
{"type":"progress","command":"translate","status":"running","timestamp":"2026-05-19T10:00:01.000Z","stats":{"total":120,"skipped":0,"failed":0,"completed":40,"pending":80,"percent":33.33333333333333}}
{"type":"finished","command":"translate","status":"done","timestamp":"2026-05-19T10:00:10.000Z"}
```

`progress.stats` fields:

| Field | Description |
| :--- | :--- |
| `total` | Total work items. |
| `skipped` | Skipped items. |
| `failed` | Failed items. |
| `completed` | Completed items. |
| `pending` | Remaining items. |
| `percent` | Completion percentage as a number, without a percent sign. |

On failure, `finished` includes `error.message`:

```jsonl
{"type":"finished","command":"analyze","status":"error","timestamp":"2026-05-19T10:00:10.000Z","error":{"message":"Analysis task failed"}}
```

## stderr and Exit Codes

| Exit code | Meaning |
| :--- | :--- |
| `0` | Success, or help / version displayed successfully. |
| `1` | Runtime error, such as missing input files, task failure, or export failure. |
| `2` | Usage error, such as an unknown command, missing required option, unsupported extension, or a translation-only option passed to `analyze`. |

stderr is used for usage errors, help echoes on usage errors, and runtime errors. During jobs, stdout remains parseable JSONL status output.

## Examples

### Translate a Folder

```bash
cli.exe translate --input "C:\Games\MyGame\game" --output-dir "C:\Output\MyGame" --source-language JA --target-language ZH
```

### Translate Multiple Inputs

```bash
cli.exe translate --input "C:\Games\MyGame\script1.txt" --input "C:\Games\MyGame\script2.txt" --output-dir "C:\Output\MyGame" --source-language JA --target-language ZH
```

### Translate with External Rules

```bash
cli.exe translate --input "C:\Games\MyGame\game" --output-dir "C:\Output\MyGame" --source-language JA --target-language ZH --prompt "C:\Rules\translation-prompt.txt" --glossary "C:\Rules\glossary.xlsx" --pre-replacement "C:\Rules\pre.json" --post-replacement "C:\Rules\post.json" --text-preserve "C:\Rules\preserve.xlsx"
```

### Analyze Terms

```bash
cli.exe analyze --input "C:\Games\MyGame\game" --output-dir "C:\Output\Glossary" --source-language JA --target-language ZH
```

### Analyze Terms with a Custom Prompt

```bash
cli.exe analyze --input "C:\Games\MyGame\game" --output-dir "C:\Output\Glossary" --source-language ALL --target-language ZH --prompt "C:\Rules\analysis-prompt.txt"
```

### macOS Example

```bash
LinguaGacha --cli translate --input ./game --output-dir ./out --source-language JA --target-language ZH
```

### Linux Example

```bash
LinguaGacha.AppImage --cli analyze --input ./game --output-dir ./glossary --source-language JA --target-language ZH
```

## Common Errors

| Case | Result |
| :--- | :--- |
| No command is passed | Global help is shown; exit code `0`. |
| Command is not `translate` or `analyze` | Usage error; exit code `2`. |
| Missing `--input`, `--output-dir`, `--source-language`, or `--target-language` | Usage error; exit code `2`. |
| `--prompt` is not a `.txt` file | Usage error; exit code `2`. |
| Rule file is not `.json` or `.xlsx` | Usage error; exit code `2`. |
| `analyze` receives translation-only rule options | Usage error; exit code `2`. |
| Input path or resource file does not exist | Runtime error; exit code `1`. |
| Task execution fails | Runtime error; exit code `1`. |
