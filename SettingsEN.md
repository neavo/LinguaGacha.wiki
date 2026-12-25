## 🧠 What It Is

**`Function settings`** in the left sidebar collects global preferences for batch translation context, request timeouts, save locations, and batch translation instruction enhancement. All changes save automatically.

> 💡 For API keys, concurrency, and token limits, see [Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN). For proxy, tray behavior, and auto-updates, see [Advanced Features](https://github.com/neavo/LinguaGacha/wiki/AdvancedFeaturesEN).

---

## ⚙️ Seven Global Settings

| Setting | Default | Description |
| :--- | :--- | :--- |
| **`Preceding context entries`** | `0` | Number of preceding source entries attached to each batch translation task (`0` = disabled) |
| **`Following context entries`** | `0` | Number of following source entries attached to each batch translation task (`0` = disabled) |
| **`Request timeout`** | `180` | Maximum seconds to wait for a model reply before failing the request |
| **`Project save location`** | `Choose every time` | Default save rule when promoting an `Untitled` project to a `.lg` file |
| **`Translation export location`** | `Next to the project file` | Default output folder rule when running **`Export translations`** |
| **`Open the output folder after export`** | `OFF` | Automatically opens the output folder after a successful export |
| **`Batch translation instruction enhancement`** | `ON` | Simulates chain-of-thought to boost instruction following and quality while saving tokens. Enabled by default. |

---

## 📖 Preceding & Following Context Entries

When enabled, neighboring source lines are included as context for batch translation:

- Applies to batch translation tasks and increases input token usage
- Has no effect on dedicated translation models (`SakuraLLM`, `Hy-MT3`, `Index-Translate`)

---

## 💾 Save Location Options

- **`Project save location`**: **`Choose every time`** / **`Fixed directory`** / **`Next to source files`**
- **`Translation export location`**: **`Choose every time`** / **`Fixed directory`** / **`Next to the project file`**

> 💡 In [CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN), languages and output paths come from command-line flags and ignore these GUI defaults.

---

## 🧭 Where to Find Other Common Settings

| Setting | Location |
| :--- | :--- |
| **Project `Source language` & `Target language`** | Stored per project; change from the language button in the `AGENT` composer bar (e.g., `ALL->ZH`)<br>• `Source language` defaults to `ALL` as an optional import pre-filter; locked while a task is running |
| **Global `AGENT` persona & custom instructions** | **`personality`** and **`instruction`** at the top of **`Skills`** in the left sidebar (applied globally across projects); see the [AGENT Guide](https://github.com/neavo/LinguaGacha/wiki/AgentEN) |
| **App interface language** (`中文`, `日本語`, `한국어`, `English`, `Deutsch`, `Português`, `Tiếng Việt`) | Language menu at the bottom of the left sidebar |
| **Theme, font & font size** (Follow system / Light / Dark, `LGBase` / System font, three font sizes) | **`Appearance`** menu at the bottom of the left sidebar |
| **`MTool optimizer`** | Bottom of the **`Quality`** menu inside a project workspace; see [MTool Optimizer](https://github.com/neavo/LinguaGacha/wiki/MToolOptimizerEN) |
