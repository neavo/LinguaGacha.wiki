## 🧠 Page Layout

**`Model management`** in the left sidebar pairs **four top usage slots** with **three provider groups below**, configuring all models used across desktop `AGENT`, [CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN), batch translation, audio/video re-checks, and web search. Changes save automatically when an input loses focus or an option changes.

### Three Provider Groups

| Group | Usable Slots | Included Providers & Management |
| :--- | :--- | :--- |
| **`Preset providers`** | `Main model` · `Translation model` · `Media model` | Built-in integrations: `ChatGPT` (account sign-in) and `Antigravity` (local CLI); fixed entries that cannot be added or removed, only **`Reset`** |
| **`My providers`** | `Main model` · `Translation model` · `Media model` | General API key providers and dedicated translation models. Preinstalls `OpenAI`, `Anthropic`, `Google`, and `DeepSeek`; click **`Add`** for major providers, aggregators (`OpenRouter`, `Vercel`), dedicated translation models (`SakuraLLM` / `Hy-MT3` / `Index-Translate`), or **`Custom Provider`**, with **`Duplicate`** and **`Delete`** (at least 1 must remain) |
| **`Search providers`** | `Search model` | Built-in web search platforms: `DeepSeek`, `Exa`, `Tavily`, `Firecrawl`, and `AnySearch`; requires a single-line **`API key`**, with **`Test`**, **`Docs`**, and **`Reset`** |

---

## 🚀 Quick Setup (API Key Providers)

For any provider under **`My providers`** (1-minute quick start: [DeepSeek](https://github.com/neavo/LinguaGacha/wiki/DeepSeekEN)):

1. Select a preinstalled provider under **`My providers`**, or click **`Add`** to pick a template (choose **`Custom Provider`** for relays or local compatible servers)
2. Click the provider → **`Settings`** and paste your **`API key`**; verify **`API protocol`** and **`API URL`** if using a custom endpoint
3. Keep the default entry under **`Models`**, or click **`Add`** to add models via **`Select from list`** or **`Manual input`**
4. Click **`Edit`** → **`Test model`** on the model row to verify connectivity
5. Select the model in a top usage slot (or from the `AGENT` composer bar)

---

## 🔌 Special & Dedicated Providers

### `ChatGPT` (Account Sign-In)

Uses your ChatGPT subscription directly without an API URL or key:

1. Under **`Preset providers`**, click **`ChatGPT`** → **`Click to sign in`**
2. Click **`Open sign-in page`** to authorize in your browser, or **`Copy link`** to open elsewhere
3. Once signed in, open **`Settings`** to manage models, or **`Sign out`** to clear credentials and reset `ChatGPT`

### `Antigravity` (Local CLI)

Connects via your local `Antigravity CLI` (ACP) with no API URL or key, and **natively supports audio/video multimodal input**:

1. When unconfigured, click **`Antigravity`** → **`Click to configure`** under **`Preset providers`**, install `Antigravity CLI`, and sign in
2. Restart `LinguaGacha`, then open **`Settings`** to manage models (supports **`Select from list`**)
3. Switching any slot into `Antigravity` triggers a risk confirmation dialog with a **3-second countdown**; **strongly avoid setting it as a high-concurrency batch `Translation model`**
4. Connection, concurrency, and request parameters are managed automatically by the local CLI

### Dedicated Translation Models (`SakuraLLM` 2.0 / `Hy-MT3` / `Index-Translate`)

Available via **`My providers`** → **`Add`** as fast, low-cost, or local **`Translation model`** options (click the provider → **`Docs`** for official setup guides):

| Template | Default API URL | Default Model ID | Use Case |
| :--- | :--- | :--- | :--- |
| **`SakuraLLM`** | `http://127.0.0.1:8080` | `no_model_required` | Local SakuraLLM 2.0 server |
| **`Hy-MT3`** | `http://127.0.0.1:8000/v1` | `no_model_required` | Local Hy-MT3 server |
| **`Index-Translate`** | `https://index-translate.bilibili.com/v1` | `Index-Translate-35B-A3B` | Bilibili Index-Translate API (enter real API key) |

- **Keys & defaults**: Keep placeholder `no_key_required` for local unauthenticated servers (**`API key`** cannot be empty); ships pre-tuned with `384` chunk size, `1024` output limit, no context neighbors, and no thinking parameters
- **Pairing tip**: Assign as **`Translation model`** alongside a general-purpose **`Main model`**—do not use as **`Main model`**

### `Search providers` (Web Search)

- Click a platform under **`Search providers`** → **`Settings`**, enter a single-line **`API key`**, and click **`Test`** (or **`Docs`** for signup links)
- Select the tested provider in the **`Search model`** slot (or `AGENT` **`Submodels`**); unconfigured providers cannot be selected, and invalidated keys revert to **`Not set`**

---

## ⚙️ Provider & Per-Model Settings

### Provider Settings (Shared Across All Models Under the Provider)

| Setting | Description |
| :--- | :--- |
| **`Display name`** | App-facing label; read-only for **`Preset providers`** |
| **`API protocol`** | Switchable on multi-protocol providers; updates **`API URL`** automatically if still set to the previous protocol's default |
| **`API URL`** | Base endpoint URL with a live **`Request URL <URL>`** preview below to verify `/v1` or path suffixes |
| **`API key`** | Single-line key without line breaks (not required for `ChatGPT` or `Antigravity`) |

### Per-Model Settings (Click `Edit` on a Model Row)

Each model row summarizes `Thinking level · Speed level · Concurrent limit · RPM` and active usage badges:

| Section | Setting | Description |
| :--- | :--- | :--- |
| **Common** | **`Model identifier`** | Remote model ID sent to the provider (unique per provider) |
| | **`Thinking level`** | **`Keep default`** omits thinking fields; explicit levels (`Off` / `Low` / `Medium` / `High` / `Extra High` / `MAX`) follow model capabilities |
| | **`Speed level`** | `openai-responses` only (`Standard` / `Fast` / `UltraFast` / `Keep default`); billing depends on provider |
| | **`Test model`** / **`Delete model`** | Runs a live translation check reporting latency and token breakdown; at least 1 model must remain |
| **`Concurrency limits`** | **`Concurrent task limit`** / **`Requests per minute limit (RPM)`** | Caps parallel batch requests and per-minute rate (`0` = automatic)<br>• On **`Main model`**, **`Concurrent task limit`** also caps parallel **`Subagents`** per project (up to 4) |
| **`Advanced settings`** | **`Batch translation chunk size`** | Target source tokens per batch chunk (`768` default, `384` dedicated models, `0` = single item) |
| | **`Batch request output limit`** | Caps single-request output tokens to prevent runaway loops (`0` = automatic, `1024` dedicated models; **`My providers`** only) |
| | **`Model context window`** / **`Model maximum output length`** | Controls `AGENT` context budget and auto-compaction (`0` = automatic; leave at `0` unless required) |
| | **`top_p`** / **`temperature`** / **`Custom request headers`** / **`Custom request body`** | Disabled by default; optional overrides (`ChatGPT` blocks auth header overrides; disabled on `Antigravity`) |

---

## 🔀 Four Usage Slots & Daily Controls

| Slot | Role & Recommendation | Default |
| :--- | :--- | :--- |
| **`Main model`** | Planning, tool calls, review, chat, and parallel **`Subagents`**<br>• **`GPT` / `Gemini` series** or other strong vision models are recommended for comics/images, `PDF`s, or screenshot troubleshooting | Required (defaults to `DeepSeek` `deepseek-flash`, thinking `High`) |
| **`Translation model`** | Bulk `AGENT` text translation, concurrent comic & `PDF` visual recognition + pre-translation, and direct `Workbench` translation<br>• Ideal for fast, low-cost, or dedicated translation models (dedicated text-only models automatically fall back to **`Main model`** for comic and `PDF` recognition) | **`Follow main model`** |
| **`Media model`** | Optional re-checks on difficult audio/video clips; **`Google Gemini` series** (or `Antigravity`) recommended | **`Follow main model`** |
| **`Search model`** | On-demand web search for `AGENT` (exposed only when a valid provider is selected) | **`Not set`** |

- **Selecting, dragging & sorting**: Pick `Provider → Model → Thinking level` from the top slots or `AGENT` composer bar, or drag a provider chip straight onto a top slot; both providers and model lists support drag reordering.
- **Per-project main model once chat starts**: Empty projects follow the global **`Main model`**; once the first message is sent, that project remembers its own main model and thinking level independently (setting **`Main model`** thinking to **`Off`** prompts for confirmation).
- **Reset & safe fallback**: Click `×` on **`Translation model` / `Media model`** to restore **`Follow main model`**, or on **`Search model`** to reset to **`Not set`**; deleting or resetting an active model falls back safely.
