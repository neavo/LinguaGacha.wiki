# CLI Mode

- LinguaGacha CLI mode targets automation scripts, batch jobs, and headless pipelines
- Provides the `translate` command: pass inputs, an output folder, and a target language (source language is optional), then read deliverables from `--output-dir`
- Uses the active model, concurrency, and timeout settings already configured in the GUI (`Models` and `Function settings`)

```mermaid
flowchart TD
  A(["Start CLI"]) --> B("translate inputs / directories")
  B --> C("Write deliverables to --output-dir")
  B --> D("Stream JSONL status to stdout")
  C --> E(["Exit with status code"])
  D --> E
```

---

## Entry Points

| Platform | Command |
| :--- | :--- |
| Windows | `cli.exe` |
| macOS | `LinguaGacha --cli` |
| Linux | `LinguaGacha.AppImage --cli` |

Global flags: `--help` and `--version`. Command help: `cli.exe translate --help`.

---

## `translate` Options

| Option | Required | Description |
| :--- | :---: | :--- |
| `--input <path>` | Yes | Input file or directory (repeatable; order is preserved) |
| `--output-dir <dir>` | Yes | Output directory (created if missing) |
| `--source-language <code>` | No | Optional source-language pre-filter; defaults to `ALL` (filter disabled) |
| `--target-language <code>` | Yes | Target language (`ALL` not allowed) |
| `--prompt <file>` | No | `.txt` custom prompt file |
| `--glossary <file>` | No | `.json` / `.xlsx` glossary file |
| `--pre-replacement <file>` | No | `.json` / `.xlsx` pre-translation replacements |
| `--post-replacement <file>` | No | `.json` / `.xlsx` post-translation replacements |
| `--text-preserve <file>` | No | `.json` / `.xlsx` custom text preserve rules |

---

## Output Directory Layout

```text
<--output-dir>
  ├── <translated files>
  └── bilingual
      └── <bilingual files>
```

- Translated files go directly under `--output-dir`, preserving relative paths
- `--output-dir/bilingual` is **created only when needed** for formats that emit bilingual outputs (e.g., `.txt`, `.epub`, subtitles, and lyrics); games, `.md`, and `.json` do not create an empty folder

---

## Language Codes

| Code | Language | Source | Target | Code | Language | Source | Target |
| :--- | :--- | :---: | :---: | :--- | :--- | :---: | :---: |
| `ALL` | All / no source filter | Yes | No | `DE` | German | Yes | Yes |
| `ZH` | Chinese (Simplified) | Yes | Yes | `FR` | French | Yes | Yes |
| `ZH-HANT` | Chinese (Traditional) | No | Yes | `PL` | Polish | Yes | Yes |
| `EN` | English | Yes | Yes | `ES` | Spanish | Yes | Yes |
| `JA` | Japanese | Yes | Yes | `IT` | Italian | Yes | Yes |
| `KO` | Korean | Yes | Yes | `PT` | Portuguese | Yes | Yes |
| `RU` | Russian | Yes | Yes | `HU` | Hungarian | Yes | Yes |
| `AR` | Arabic | Yes | Yes | `TR` | Turkish | Yes | Yes |
| `TH` | Thai | Yes | Yes | `ID` | Indonesian | Yes | Yes |
| `VI` | Vietnamese | Yes | Yes | — | — | — | — |

---

## Rules & AGENT-Only Files

- **Isolated rules**: CLI uses only the rule and prompt files passed explicitly via flags; GUI default presets are not applied, and temporary projects are cleaned up after completion
- **AGENT-only assets (e.g., `.pdf`, `.xlsx`, `Translator++` `.trans`/`.tpp`, standalone `.rpy`, images/comics, audio/video, or generic workspace assets)**: CLI excludes these files and lists them in `finished.excluded_files`. **If no exportable built-in files remain in the input, CLI exits with an error** (`status: "error"` and exit code `1`)
- CLI never opens the output folder automatically and does not expose resume/retry-failed flags

---

## stdout JSONL Events

Each line on `stdout` is a single JSON object:

| Event | Meaning |
| :--- | :--- |
| `started` | Command started |
| `progress` | Task progress (`stats`: `total`, `skipped`, `failed`, `completed`, `pending`, `percent`) |
| `finished` | Command ended (success or error); may include `excluded_files` and `source_operation` |

```jsonl
{"type":"started","command":"translate","timestamp":"2026-05-19T10:00:00.000Z"}
{"type":"progress","command":"translate","status":"running","timestamp":"2026-05-19T10:00:01.000Z","stats":{"total":120,"skipped":0,"failed":0,"completed":40,"pending":80,"percent":33.33333333333333}}
{"type":"finished","command":"translate","status":"done","timestamp":"2026-05-19T10:00:10.000Z"}
```

On failure, `finished` includes `error.message` (plus `excluded_files` when blocked by AGENT-only files):

```jsonl
{"type":"finished","command":"translate","status":"error","timestamp":"2026-05-19T10:00:10.000Z","error":{"message":"Translation task failed"}}
```

---

## stderr & Exit Codes

| Code | Meaning | Typical Cases |
| :---: | :--- | :--- |
| `0` | Success | Translation & export finished, or `--help` / `--version` printed |
| `1` | Runtime error | Missing input file, no exportable files, task failure, or export failure |
| `2` | Usage error | Missing/unknown command or option, invalid `--prompt` or rule extension |

---

## Examples

```bash
# Windows: folder or game (omitting --source-language defaults to ALL, disabling pre-filtering)
cli.exe translate --input "C:\Games\MyGame\game" --output-dir "C:\Output\MyGame" --target-language ZH

# With source-language pre-filter, multiple inputs, and external rules
cli.exe translate --input "C:\Games\MyGame\script1.txt" --input "C:\Games\MyGame\script2.txt" --output-dir "C:\Output\MyGame" --source-language JA --target-language ZH --prompt "C:\Rules\translation-prompt.txt" --glossary "C:\Rules\glossary.xlsx" --pre-replacement "C:\Rules\pre.json" --post-replacement "C:\Rules\post.json" --text-preserve "C:\Rules\preserve.xlsx"

# macOS / Linux
LinguaGacha --cli translate --input ./game --output-dir ./out --target-language ZH
LinguaGacha.AppImage --cli translate --input ./game --output-dir ./out --target-language ZH
```
