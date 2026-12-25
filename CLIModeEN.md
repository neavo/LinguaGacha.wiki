## ⌨️ What CLI Mode Is

`LinguaGacha` CLI mode runs an **unattended `AGENT`** directly from the terminal for automation scripts, batch pipelines, and headless workflows.

- **Full format coverage**: Shares the same runtime as desktop `AGENT`—handling built-in text formats as well as comics/images, audio/video, `PDF`, `XLSX`, `Translator++`, and both native and additional game engines.
- **Two commands for standard & custom runs**: `translate` runs the full end-to-end translation workflow; `run` executes any custom prompt with `AGENT`.
- **Read-only desktop config reuse**: Reads `userdata/config.json` (or `--config`) in read-only mode to reuse your configured models, persona & custom instructions, skills, proxy, and default rule presets without modifying your config file.

```mermaid
flowchart TD
  Start(["Start CLI"]) --> Mode{"Select command"}
  Mode -->|"translate"| Trans("Run standard translation & export")
  Mode -->|"run"| Custom("Execute custom prompt task")
  Trans --> Stream("Stream JSONL events to stdout")
  Custom --> Stream
  Stream --> Done(["Emit finished event & exit code"])
```

---

## 🚀 Entry Points & Syntax

| Platform | Command Entry |
| :--- | :--- |
| Windows | `cli.exe` |
| macOS | `LinguaGacha --cli` |
| Linux | `./LinguaGacha.AppImage --cli` |

Global options: `-h, --help` (also works per command, e.g., `cli.exe translate -h`) and `-v, --version`.

### `translate`: Translate a File or Directory

```bash
cli.exe translate -i <path> -t <code> [-o <dir>] [-c <file>]
```

Runs the standard workflow in order: inspect and import translatable content → extract terminology → translate full text → review translation → export translations, plus a standalone JSON glossary dump.

| Option | Required | Description |
| :--- | :---: | :--- |
| `-i, --input <path>` | Yes | Path to **one** input file or directory |
| `-t, --target-language <code>` | Yes | Target language code other than `ALL` (source language is fixed to `ALL` so mixed-language assets are not filtered out) |
| `-o, --output <dir>` | No | Parent output directory (created if missing); defaults to `--input`'s parent directory |
| `-c, --config <file>` | No | Read-only config file; defaults to `userdata/config.json` |

### `run`: Run a Custom Prompt Task

```bash
cli.exe run -p <text> -t <code> [-o <dir>] [-c <file>]
```

Sends a custom prompt straight to unattended `AGENT`—ideal for custom translation rules, glossary-only extraction, project inspection, or game font replacement.

| Option | Required | Description |
| :--- | :---: | :--- |
| `-p, --prompt <text>` | Yes | Prompt text passed directly on the command line (reference file/folder paths inside the prompt as needed) |
| `-t, --target-language <code>` | Yes | Target language code other than `ALL` |
| `-o, --output <dir>` | No | Parent output directory (created if missing); defaults to the current working directory |
| `-c, --config <file>` | No | Read-only config file; defaults to `userdata/config.json` |

---

## 📦 Deliverables & Unattended Behavior

### Outputs (Written Under `-o, --output`)

If a target folder or file name already exists, `_1`, `_2`, etc. are appended automatically so existing files are never overwritten:

| Command | Deliverables | Completion Rule |
| :--- | :--- | :--- |
| `translate` | • Translated folder (e.g., `{name}_Translated`)<br>• On-demand bilingual folder (e.g., `{name}_Translated_Bilingual`)<br>• Standalone glossary `{name}_glossary.json` (written even if empty) | Must produce at least one non-empty output directory; otherwise fails with exit code `1` |
| `run` | • File exports depend on your prompt<br>• Final assistant text is included in `finished.summary` | Reply-only runs with no exported files are valid; does not auto-export `*_glossary.json` |

### Unattended Rules

- **Isolated temporary workspace**: Each invocation runs in its own temporary `.lg` project and workspace, cleans them up on exit, and never opens output folders automatically.
- **Automatic default choices**: Interactive questions automatically select the first recommended option, and multi-pack assets (such as Godot packs) are processed in detected order without human input.
- **Back up game folders first**: Cleaning up the temporary project **does not undo** unpacking or preparation changes already written to a game directory on disk. When `translate` receives a directory or game executable, a backup reminder is printed to `stderr` before execution.

---

## 🌐 Target Language Codes (`-t, --target-language`)

| Code | Language | Code | Language | Code | Language |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ZH` | Chinese (Simplified) | `KO` | Korean | `ES` | Spanish |
| `ZH-HANT` | Chinese (Traditional) | `RU` | Russian | `IT` | Italian |
| `EN` | English | `AR` | Arabic | `PT` | Portuguese |
| `JA` | Japanese | `DE` | German | `HU` | Hungarian |
| `FR` | French | `PL` | Polish | `TR` | Turkish |
| `TH` | Thai | `ID` | Indonesian | `VI` | Vietnamese |

---

## 📡 `stdout` JSONL Events & Exit Codes

Startup validation errors and game backup warnings go to `stderr`. Once a task starts, `stdout` streams one JSON event per line (each carrying `type`, `command`, and `timestamp`):

| `type` | Meaning & Key Fields |
| :--- | :--- |
| `started` | Task started; includes `input` (`translate`) or `prompt` (`run`), `output_dir`, and `target_language` |
| `progress` | Live progress grouped by `kind`:<br>• `phase`: stage updates (`phase`)<br>• `batch`: batch request/translation stats (`batch_kind`, `run_id`, `status`, `stats: { total, completed, failed, pending, percent }`)<br>• `script_output`: latest workspace script line (`entry_id`, `line`)<br>• `compaction`: context compaction status (`entry_id`, `status`) |
| `tool` | Tool call start (`status: "running"`, with `input`) and completion (with `output` and `duration_ms`) |
| `assistant` | Completed visible assistant message text (`text`; thinking blocks omitted) |
| `finished` | Final event (emitted once); includes `status` (`"done"` / `"error"`), `outputs` (array of non-empty output folders), `glossary` (`translate` success only), `usage`, `summary`, and `error` on failure |

```jsonl
{"type":"started","input":"D:\\Manga\\Vol01","output_dir":"D:\\Output","target_language":"EN","command":"translate","timestamp":"2026-12-24T10:00:00.000Z"}
{"type":"progress","kind":"phase","phase":"Scanning comic pages","command":"translate","timestamp":"2026-12-24T10:00:02.000Z"}
{"type":"progress","kind":"batch","batch_kind":"request","run_id":"req_1","status":"running","stats":{"total":20,"completed":10,"failed":0,"pending":10,"percent":50},"command":"translate","timestamp":"2026-12-24T10:00:15.000Z"}
{"type":"finished","status":"done","outputs":["D:\\Output\\Vol01_Translated","D:\\Output\\Vol01_Translated_Bilingual"],"glossary":"D:\\Output\\Vol01_glossary.json","summary":"Translated and exported all 20 comic pages.","command":"translate","timestamp":"2026-12-24T10:01:20.000Z"}
```

> 💡 **Automation check**: Verify both exit code `0` and a `finished` event with `status: "done"`. Even if a run fails or is interrupted partway through, `finished.outputs` still lists any output directories already written to disk.

### Exit Codes

| Code | Meaning | Typical Cases |
| :---: | :--- | :--- |
| `0` | Success | Task completed normally, or `--help` / `--version` printed |
| `1` | Runtime error | Missing input path, non-directory output path, model/task failure, `translate` produced no output files, or process interrupted |
| `2` | Usage error | Unknown command or flag, missing required option, or invalid `--target-language` (including `ALL`) |

---

## 🧪 Examples

```bash
# Windows: translate a comic folder (outputs next to the input folder by default)
cli.exe translate -i "D:\Manga\Vol01" -t EN

# Windows: translate a game folder with an explicit output directory and read-only config (back up the game first)
cli.exe translate -i "D:\Games\MyGame" -t EN -o "D:\Output" -c "D:\Configs\config.json"

# Windows: run a custom prompt task
cli.exe run -p "Extract a character and proper-noun glossary from D:\Novels\book.epub and summarize it as a Markdown table without exporting files" -t EN

# macOS / Linux
LinguaGacha --cli translate -i ./media/episode01.mp4 -t EN -o ./deliverables
./LinguaGacha.AppImage --cli run -p "Replace the font of ./MyGame with the built-in app font" -t EN
```
