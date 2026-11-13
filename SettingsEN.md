## 🧠 What This Page Covers

Global behavior, experimental toggles, and prompt customization across three configuration pages: **`Function settings`**, **`Laboratory`**, and **`Custom prompts`**. Changes save automatically or upon clicking save.

> 💡 API keys, concurrency limits, and token limits live under [[Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN)]

---

## ⚙️ 1. Function Settings

| Setting | Default | Description |
| :--- | :--- | :--- |
| **`Preceding context entries`** | `0` | Extra preceding entries passed with each batch task (`0` = disabled) |
| **`Following context entries`** | `0` | Extra following entries passed with each batch task (`0` = disabled) |
| **`Request timeout`** | `180` | Max seconds to wait for a model reply before marking a task failed |
| **`Project save location`** | `Choose every time` | Where `.lg` project files are saved on creation |
| **`Translation export location`** | `Next to the project file` | Where **`Export translations`** writes output folders |
| **`Open the output folder after export`** | Off | Automatically opens the export directory after a successful export |

### Context Entries & Project Languages

- **Context entries**: Applied to batch translation tasks; included lines consume input tokens (ignored for `SakuraLLM`)
- **Project languages**: Stored per project. Chosen on creation and adjustable later via the language button in the `AGENT` bottom bar (e.g., `JA->ZH`) when no task is running

### Save Location Options

- **`Project save location`**: `Choose every time` / `Fixed directory` / `Next to source files`
- **`Translation export location`**: `Choose every time` / `Fixed directory` / `Next to the project file`

> 💡 [[CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN)] always uses its `--source-language`, `--target-language`, and `--output-dir` flags instead of these GUI defaults

---

## 🧪 2. Laboratory

| Toggle | Default | Effect |
| :--- | :---: | :--- |
| **`Prompt enhancement`** | On | Simulates chain-of-thought reasoning to strengthen instruction following; turning it off saves minimal tokens while noticeably lowering quality |
| **`MTool optimizer`** | On | Translates full sentences instead of fragmented `MTool` phrases, cutting time and tokens by up to 40%; see [[MTool Optimizer](https://github.com/neavo/LinguaGacha/wiki/MToolOptimizerEN)] |
| **`Skip duplicate source text`** | On | Translates identical source lines once per project and reuses the translation across duplicates |

---

## ✍️ 3. Custom Prompts

Append persistent worldbuilding notes, writing style rules, and formatting preferences alongside built-in translation instructions:

- **`Fixed prefix`**: Prepended before the built-in instruction section
- **`Fixed suffix`**: Appended at the end of the prompt (ideal for strict formatting, pronouns, or forbidden-phrasing rules)

> ⚠️ Put proper nouns and character names in [[Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN)]; reserve `Custom prompts` for overall tone, style, and narrative context
