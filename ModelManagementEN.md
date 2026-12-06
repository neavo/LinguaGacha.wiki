## 🧠 Page Layout

**`Model management`** in the left sidebar is organized into **top usage slots** and **three provider groups below**, managing all models used by `AGENT`, batch translation, and web search. Edits save automatically when an input loses focus or a selection changes.

### Provider Groups

| Group | Role | Included Providers & Management |
| :--- | :--- | :--- |
| **`Preset providers`** | Built-in specialized integrations | `ChatGPT` (account sign-in), `Antigravity` (local CLI), and `SakuraLLM` (local model); fixed entries that cannot be added or deleted, only **`Reset`** |
| **`My providers`** | General-purpose API key providers | Preinstalls `OpenAI`, `Anthropic`, `Google`, and `DeepSeek` on first launch; click **`Add`** to create entries from built-in templates (major providers, aggregators, or **`Custom Provider`**), and **`Duplicate`** or **`Delete`** as needed (at least 1 must remain) |
| **`Search providers`** | Built-in web search services | `DeepSeek` (default), `Exa`, `Tavily`, `Firecrawl`, and `AnySearch`; requires only a single-line **`API key`**, with **`Test`** and **`Reset`** |

---

## 🚀 Quick Setup (API Key Providers)

For any provider under **`My providers`** (for a 1-minute walkthrough, see [DeepSeek](https://github.com/neavo/LinguaGacha/wiki/DeepSeekEN)):

1. Pick a preinstalled provider under **`My providers`**, or click **`Add`** to choose a built-in template (choose **`Custom Provider`** for relays or local compatible endpoints)
2. Click the provider → **`Settings`** and enter your **`API key`**; if using a relay or custom endpoint, verify **`API protocol`** and **`API URL`** as well
3. Keep the default entry under **`Models`**, or click **`Add`** to add models via **`Select from list`** or **`Manual input`**
4. Click **`Edit`** → **`Test model`** on a model row to confirm connectivity
5. Assign the model in a top usage slot (or from the `AGENT` page)

---

## 🔌 Special Providers

### `ChatGPT` (Account Sign-In)

Uses your ChatGPT account directly without an API URL or API key:

1. Click **`ChatGPT`** → **`Click to sign in`**
2. Click **`Open sign-in page`** to authorize in your browser, or **`Copy link`** to open it in another browser
3. Once signed in, open **`Settings`** to manage models, or click **`Sign out`** (signing out clears credentials and resets the `ChatGPT` provider)

### `Antigravity` (Local CLI)

Connects to the local `Antigravity CLI` with no API URL or API key required:

1. If no local connection is detected, click **`Antigravity`** → **`Click to configure`**, install `Antigravity CLI`, and sign in
2. Restart `LinguaGacha` to activate the provider, then open **`Settings`** to manage models (supports **`Select from list`**)
3. Concurrency limits, output limits, context capacity, sampling parameters, and custom request overrides are managed by the local CLI and cannot be edited manually

### `SakuraLLM` (Local Translation Model)

A dedicated preset for local Sakura servers: defaults to `http://127.0.0.1:8080`, requires no API key, and ships with small-context defaults (`384` chunk size, `768` output limit). Open **`Settings`** to adjust the local address if needed, then test.

### `Search providers` (Web Search)

Click any entry under **`Search providers`** → **`Settings`**, enter its single-line **`API key`**, and click **`Test`** (a link to **`Official documentation`** is included). Then select it in the top **`Search model`** slot.

---

## ⚙️ Provider & Model Settings

Each provider holds one shared connection configuration and one or more models (at least 1 must remain; `Model identifier` must be unique within a provider).

### Provider Settings (Shared Across Models)

| Setting | Description |
| :--- | :--- |
| **`Display name`** | Label used inside the app; read-only for **`Preset providers`** |
| **`API protocol`** | Request format; switchable when the provider supports multiple protocols. If **`API URL`** still matches the previous protocol’s default, switching protocols updates the URL automatically |
| **`API URL`** | Base endpoint URL; a live **`Request URL <URL>`** preview appears below it so you can verify whether `/v1` or similar suffixes are right |
| **`API key`** | Single-line API key (non-empty, no line breaks; not used by `ChatGPT` or `Antigravity`) |

### Models & Per-Model Actions

Each model row displays a `Thinking level · Speed level · Concurrent limit · RPM` summary alongside any assigned usage badges. Click **`Edit`** for the following actions:

#### Common Actions

| Action | Description |
| :--- | :--- |
| **`Model identifier`** | Edit the remote model ID sent to the provider |
| **`Thinking level`** | **`Keep default`** omits the thinking parameter and follows the platform default; explicit levels (`Off` / `Low` / `Medium` / `High` / `Extra High` / `MAX`) appear based on model capability. This setting is global to the model and syncs across all selectors |
| **`Speed level`** | Supported only on `openai-responses` (`Standard` / `Fast` / `UltraFast` / `Keep default`); actual effect and extra billing depend on the provider |
| **`Test model`** | Sends a live translation test and reports status, latency, and input/reasoning/output token usage |
| **`Delete model`** | Removes the model entry (at least 1 must remain per provider) |

#### `Concurrency limits`

| Setting | Description |
| :--- | :--- |
| **`Concurrent task limit`** | Maximum parallel requests for batch tasks (`0` = automatic) |
| **`Requests per minute limit (RPM)`** | Maximum requests allowed per minute (`0` = automatic) |

#### `Advanced settings`

| Setting | Description |
| :--- | :--- |
| **`Batch translation chunk size`** | Target source text length per batch translation task, in tokens (default `768`; `0` = one item per request) |
| **`Batch request output limit`** | Caps single-request output to stop runaway degeneration from blocking batch queues, in tokens (`0` = automatic; API key providers only) |
| **`Model context window`** / **`Model maximum output length`** | Intrinsic model capacities used for `AGENT` context budgeting and auto-compaction, in tokens (`0` = automatic); keep `0` unless needed, as invalid values can cause request errors |
| **`top_p`** / **`temperature`** | Disabled by default; avoid enabling unless specifically tuning, as bad values can break output or cause errors (API key providers only) |
| **`Custom request headers`** / **`Custom request body`** | Optional JSON object overrides; `ChatGPT` blocks overriding reserved auth headers, and `Antigravity` cannot edit these fields |

---

## 🔀 Usage Assignment & Organization

### Four Usage Slots

| Slot | Role & Recommendation | Default |
| :--- | :--- | :--- |
| **`Main model`** | Handles planning, tool calls, review, and chat; use a strong vision model for images, comics, or screenshot troubleshooting | Required (defaults to `deepseek-flash` under `DeepSeek`) |
| **`Translation model`** | Runs batch translation (invoked by the main model when appropriate, and also used by direct Workbench translation); ideal for a fast or low-cost model | **`Follow main model`** |
| **`Media model`** | Handles audio and video recognition (invoked by the main model when appropriate); most models lack media input—try `gemini` or `doubao-seed-lite` | **`Follow main model`** |
| **`Search model`** | Runs web searches (invoked by the main model when appropriate) | Independent, defaults to **`DeepSeek`** |

### Assigning, Sorting & Fallbacks

- **Selecting a model**: Both the top usage slots and the `AGENT` composer bar (main model selector / **`Submodels`** dialog) use a three-level `Provider → Model → Thinking level` menu. On **`Model management`**, you can also drag a provider chip straight onto a top slot (single-model providers bind immediately; multi-model providers open their model list).
- **Restoring follow mode**: Once **`Translation model`** or **`Media model`** is overridden, click the `×` button on the slot or pick **`Follow main model`** to reset it.
- **Drag to reorder**: Providers can be reordered within each group, and models can be reordered inside **`Models`**; all model pickers follow the same order.
- **Safe fallback on delete/reset**: Deleting or resetting an active model automatically falls back **`Main model`** to an available model and resets affected followable sub-slots to **`Follow main model`**.

> 💡 Setting **`Main model`** thinking to **`Off`** significantly reduces `AGENT` task intelligence and prompts for confirmation. For workflow details, see [AGENT Guide](https://github.com/neavo/LinguaGacha/wiki/AgentEN).
