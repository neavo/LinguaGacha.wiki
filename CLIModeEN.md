# CLI Mode

- LinguaGacha CLI mode is designed for automation scripts, batch processing, and headless environments
- The CLI has the `translate` command: pass input files / folders, an output directory, and language options, then read the translation from the output directory
- Model, concurrency, and other settings come from the current app configuration. Set up the model in `Model Management` in the app first

```mermaid
flowchart TD
  A(["Start the CLI"]) --> B("translate input files / folders")
  B --> C("Write the translation to --output-dir")
  B --> D("Write JSONL status to stdout")
  C --> E(["Command ends with an exit code"])
  D --> E
```

## Entry Points

| Platform | Command |
| :--- | :--- |
| Windows | `cli.exe` |
| macOS | `LinguaGacha --cli` |
| Linux | `LinguaGacha.AppImage --cli` |

Global options:

| Option | Description |
| :--- | :--- |
| `--help` | Show global help |
| `--version` | Show the version number |

Command help:

```bash
cli.exe translate --help
```

## translate Options

| Option | Required | Description |
| :--- | :---: | :--- |
| `--input <path>` | Yes | Input file or folder. You can repeat it, and the sequence is kept |
| `--output-dir <folder>` | Yes | Output folder. It is created if it does not exist |
| `--source-language <code>` | Yes | Source language. `ALL` is allowed |
| `--target-language <code>` | Yes | Target language. `ALL` is not allowed |
| `--prompt <file>` | No | `.txt` custom prompt |
| `--glossary <file>` | No | `.json` / `.xlsx` glossary |
| `--pre-replacement <file>` | No | `.json` / `.xlsx` pre-translation replacement rules |
| `--post-replacement <file>` | No | `.json` / `.xlsx` post-translation replacement rules |
| `--text-preserve <file>` | No | `.json` / `.xlsx` custom text preserve rules |

## Output Folder

```text
<--output-dir>
  ├── <translated files>
  └── bilingual
      └── <bilingual files>
```

- Translated files are written directly to `--output-dir`, with the relative paths of the input files
- Bilingual files for subtitles and e-books are written to `--output-dir/bilingual`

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

## Rule and Prompt Behavior

- The CLI uses only the rule and prompt files that the current command passes. Default presets set in the app are not used
- Resources apply only to the current CLI run. The temporary project is removed when the task ends
- The CLI does not open the output folder automatically
- The command always runs a full task. There are no options to continue, reset, or retry only failed items

## PDF Files

- PDF files can be translated only with AGENT, so the CLI skips PDF files in the input
- Skipped files are listed in `excluded_files` of the `finished` event
- If all inputs are PDF files, no model request is sent and no translation is generated

## stdout JSONL Status

While a task runs, stdout writes one JSON status event per line, so that scripts can parse it. The event types are:

| Event | Description |
| :--- | :--- |
| `started` | The command started |
| `progress` | Task progress changed |
| `finished` | The command ended. It is written for both success and failure |

Example:

```jsonl
{"type":"started","command":"translate","timestamp":"2026-05-19T10:00:00.000Z"}
{"type":"progress","command":"translate","status":"running","timestamp":"2026-05-19T10:00:01.000Z","stats":{"total":120,"skipped":0,"failed":0,"completed":40,"pending":80,"percent":33.33333333333333}}
{"type":"finished","command":"translate","status":"done","timestamp":"2026-05-19T10:00:10.000Z"}
```

`progress.stats` fields:

| Field | Description |
| :--- | :--- |
| `total` | Total task amount |
| `skipped` | Skipped amount |
| `failed` | Failed amount |
| `completed` | Completed amount |
| `pending` | Pending amount |
| `percent` | Completion percentage as a number, without a percent sign |

On failure, `finished` contains `error.message`:

```jsonl
{"type":"finished","command":"translate","status":"error","timestamp":"2026-05-19T10:00:10.000Z","error":{"message":"Translation task failed"}}
```

## stderr and Exit Codes

| Exit code | Meaning |
| :--- | :--- |
| `0` | Success, or help / version shown successfully |
| `1` | Runtime error, for example an input file does not exist, the task failed, or translation generation failed |
| `2` | Usage error, for example an unknown command, an unknown option, a missing required option, or an unsupported extension |

- stderr shows startup messages, usage errors, and runtime errors. While a task runs, stdout contains only parsable JSONL status
- If startup initialization fails, the task possibly did not start. Check the exit code and stderr

## Examples

### Translate a Folder

```bash
cli.exe translate --input "C:\Games\MyGame\game" --output-dir "C:\Output\MyGame" --source-language JA --target-language ZH
```

### Translate More Than One Input

```bash
cli.exe translate --input "C:\Games\MyGame\script1.txt" --input "C:\Games\MyGame\script2.txt" --output-dir "C:\Output\MyGame" --source-language JA --target-language ZH
```

### Translate with External Rules

```bash
cli.exe translate --input "C:\Games\MyGame\game" --output-dir "C:\Output\MyGame" --source-language JA --target-language ZH --prompt "C:\Rules\translation-prompt.txt" --glossary "C:\Rules\glossary.xlsx" --pre-replacement "C:\Rules\pre.json" --post-replacement "C:\Rules\post.json" --text-preserve "C:\Rules\preserve.xlsx"
```

### macOS Example

```bash
LinguaGacha --cli translate --input ./game --output-dir ./out --source-language JA --target-language ZH
```

### Linux Example

```bash
LinguaGacha.AppImage --cli translate --input ./game --output-dir ./out --source-language JA --target-language ZH
```

## Common Errors

| Case | Result |
| :--- | :--- |
| No command | Shows global help, exit code `0` |
| Command is not `translate` | Usage error, exit code `2` |
| Unknown option | Usage error, exit code `2` |
| Missing `--input` / `--output-dir` / `--source-language` / `--target-language` | Usage error, exit code `2` |
| `--prompt` is not `.txt` | Usage error, exit code `2` |
| Rule file is not `.json` / `.xlsx` | Usage error, exit code `2` |
| Input path or resource file does not exist | Runtime error, exit code `1` |
| Task execution failed | Runtime error, exit code `1` |
