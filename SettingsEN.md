## 🧠 What It Is

`Function settings` gathers global options for context windows, request timeouts, and save locations. Changes are saved automatically.

> 💡 API keys, concurrency limits, and token limits live under [[Models](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN)]

---

## ⚙️ Settings Reference

| Setting | Default | Description |
| :--- | :--- | :--- |
| **`Preceding context entries`** | `0` | Extra preceding entries included as context per batch (`0` = disabled) |
| **`Following context entries`** | `0` | Extra following entries included as context per batch (`0` = disabled) |
| **`Request timeout`** | `180` | Max seconds to wait for a model reply before marking a task failed |
| **`Project save location`** | `Choose every time` | Where `.lg` project files are saved when creating a new project |
| **`Translation export location`** | `Next to the project file` | Where **`Export translations`** writes output directories |
| **`Open the output folder after export`** | Off | Automatically opens the output folder after export succeeds |

---

## 📖 Context Entries

Passes neighboring lines alongside the active batch for better continuity:

- Applied to batch translation tasks
- Included context lines consume input tokens
- Ignored when using `SakuraLLM`

---

## 🌐 Source & Target Languages

Languages are stored per project:

- Confirmed in **`Project languages`** when creating a project, and remembered for future projects
- For an existing project, click the language selector in the `AGENT` bottom bar (e.g., `JA->ZH`) when no task is running

---

## 💾 Save Location Options

- **`Project save location`**: `Choose every time` / `Fixed directory` / `Next to source files`
- **`Translation export location`**: `Choose every time` / `Fixed directory` / `Next to the project file`

> 💡 [[CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN)] always reads its `--source-language`, `--target-language`, and `--output-dir` flags instead of these GUI defaults
