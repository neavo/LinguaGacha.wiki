## 🧠 Page Layout

**`Model management`** in the left sidebar is organized into **four top usage slots** and **three provider groups below**, managing all models used by `AGENT`, batch translation, audio/video re-checks, and web search. Edits save automatically when an input loses focus or a selection changes.

### Three Provider Groups

| Group | Usable As | Included Providers & Management |
| :--- | :--- | :--- |
| **`Preset providers`** | `Main model` · `Translation model` · `Media model` | Built-in specialized integrations: `ChatGPT` (account sign-in) and `Antigravity` (local CLI); fixed entries that cannot be added or deleted, only **`Reset`** |
| **`My providers`** | `Main model` · `Translation model` · `Media model` | General-purpose API key providers and dedicated translation models. Preinstalls `OpenAI`, `Anthropic`, `Google`, and `DeepSeek` on first launch; click **`Add`** to add built-in templates (major providers, aggregators such as `OpenRouter` and `Vercel`, dedicated translation models `SakuraLLM` / `Hy-MT3` / `Index-Translate`, or **`Custom Provider`**), and **`Duplicate`** or **`Delete`** as needed (at least 1 must remain) |
| **`Search providers`** | `Search model` | Built-in web search services: `DeepSeek`, `Exa`, `Tavily`, `Firecrawl`, and `AnySearch`; requires only a single-line **`API key`**, with **`Test`**, **`Docs`**, and **`Reset`** |

---

## 🚀 Quick Setup (API Key Providers)

For any provider under **`My providers`** (for a 1-minute walkthrough, see [DeepSeek](https://github.com/neavo/LinguaGacha/wiki/DeepSeekEN)):

1. Pick a preinstalled provider under **`My providers`**, or click **`Add`** to choose a built-in template (choose **`Custom Provider`** for relays or local compatible endpoints)
2. Click the provider → **`Settings`** and enter your **`API key`**; if using a relay or custom endpoint, verify **`API protocol`** and **`API URL`** as well
3. Keep the default entry under **`Models`**, or click **`Add`** to add models via **`Select from list`** or **`Manual input`**
4. Click **`Edit`** → **`Test model`** on a model row to confirm connectivity
5. Assign the model in a top usage slot (or from the `AGENT` composer bar)

---

## 🔌 Special & Dedicated Providers

### `ChatGPT` (Account Sign-In)

Uses your ChatGPT account directly without an API URL or API key:

1. Under **`Preset providers`**, click **`ChatGPT`** → **`Click to sign in`**
2. Click **`Open sign-in page`** to authorize in your browser, or **`Copy link`** to open it in another browser
3. Once signed in, open **`Settings`** to manage models, or click **`Sign out`** (signing out clears credentials and resets the `ChatGPT` provider)

### `Antigravity` (Local CLI)

Connects to the local `Antigravity CLI` (via ACP) with no API URL or API key required, and **natively supports audio/video multimodal input**:

1. If no local connection is detected, click **`Antigravity`** → **`Click to configure`** under **`Preset providers`**, install `Antigravity CLI`, and sign in
2. Restart `LinguaGacha` to activate the provider, then open **`Settings`** to manage models (supports **`Select from list`**)
3. Whenever you switch any usage slot from another provider (or an empty/follow state) into `Antigravity`, a risk confirmation dialog appears with a **3-second confirm countdown**; **avoid assigning it as the high-concurrency batch `Translation model`**, and enable it only when appropriate
4. Connection, concurrency, and advanced settings are managed automatically by the local CLI; you only need to manage the model list

### Dedicated Translation Models (`SakuraLLM` 2.0 / `Hy-MT3` / `Index-Translate`)

Available via **`Add`** under **`My providers`**, designed as fast, low-cost, or local **`Translation model`** options; click a provider chip to open its menu and click **`Docs`** for its project page or documentation:

| Template | Default API URL | Default Model ID | Use Case |
| :--- | :--- | :--- | :--- |
| **`SakuraLLM`** | `http://127.0.0.1:8080` | `no_model_required` | Local SakuraLLM 2.0 server |
| **`Hy-MT3`** | `http://127.0.0.1:8000/v1` | `no_model_required` | Local Hy-MT3 server |
| **`Index-Translate`** | `https://index-translate.bilibili.com/v1` | `Index-Translate-35B-A3B` | Bilibili Index-Translate endpoint (with API key) |

- **API key & port**: For local unauthenticated servers, keep the default placeholder `no_key_required` and adjust only the local URL/port (**`API key`** cannot be left blank); for authenticated endpoints such as `Index-Translate`, replace it with your real API key
- **Pre-tuned defaults**: Ships with dedicated translation defaults (`384` chunk size, `1024` batch output limit), and runs batch translation without surrounding context lines or thinking levels
- **Recommended pairing**: Use as **`Translation model`** alongside a general-purpose **`Main model`**, rather than as the `AGENT` **`Main model`**

### `Search providers` (Web Search)

- Click any entry under **`Search providers`** to open **`Settings`** or **`Docs`** from its dropdown menu; enter a single-line **`API key`** and click **`Test`** to verify connectivity
- Once a valid key is configured, select the provider in the top **`Search model`** slot (or in `AGENT` **`Submodels`**); **providers without a valid key cannot be selected, and invalid configurations automatically fall back to `Not set`**

---

## ⚙️ Provider & Model Settings

Each provider holds one shared connection configuration and one or more models (at least 1 must remain; **`Model identifier`** must be unique within a provider).

### Provider Settings (Shared Across Models)

| Setting | Description |
| :--- | :--- |
| **`Display name`** | Label used inside the app; read-only for **`Preset providers`** |
| **`API protocol`** | Request format; switchable when the provider supports multiple protocols. If **`API URL`** still matches the previous protocol's default, switching protocols updates the URL automatically |
| **`API URL`** | Base endpoint URL; a live **`Request URL <URL>`** preview appears below it so you can verify whether `/v1` or similar suffixes are right |
| **`API key`** | Single-line API key (non-empty, no line breaks; not used by `ChatGPT` or `Antigravity`) |

### Models & Per-Model Actions

Each model row displays a `Thinking level · Speed level · Concurrent limit · RPM` summary alongside any assigned usage badges. Click **`Edit`** for the following actions:

#### Common Actions

| Action | Description |
| :--- | :--- |
| **`Model identifier`** | Edit the remote model ID sent to the provider |
| **`Thinking level`** | **`Keep default`** omits the thinking parameter and follows the platform default; explicit levels (`Off` / `Low` / `Medium` / `High` / `Extra High` / `MAX`) appear based on model capability. Sets the model's global default |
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
| **`Batch translation chunk size`** | Target source text length per batch translation task, in tokens (default `768`; `384` for dedicated translation models; `0` = one item per request) |
| **`Batch request output limit`** | Caps single-request output to stop runaway degeneration from blocking batch queues, in tokens (`0` = automatic; `1024` for dedicated translation models; editable under **`My providers`** only) |
| **`Model context window`** / **`Model maximum output length`** | Intrinsic model capacities used for `AGENT` context budgeting and auto-compaction, in tokens (`0` = automatic); keep `0` unless needed, as invalid values can cause request errors |
| **`top_p`** / **`temperature`** | Disabled by default; avoid enabling unless specifically tuning, as bad values can break output or cause errors (editable under **`My providers`** only) |
| **`Custom request headers`** / **`Custom request body`** | Optional JSON object overrides; `ChatGPT` blocks overriding authentication headers, and `Antigravity` cannot edit these fields |

---

## 🔀 Usage Assignment & Organization

### Four Usage Slots

| Slot | Role & Recommendation | Default |
| :--- | :--- | :--- |
| **`Main model`** | Handles planning, tool calls, review, and chat; use a strong vision model for images, comics, PDFs, or screenshot troubleshooting | Required (defaults to `deepseek-flash` under `DeepSeek`, thinking `High`) |
| **`Translation model`** | Runs batch translation (invoked by the main model when appropriate, and also used by direct Workbench translation and CLI); ideal for fast, low-cost, or dedicated translation models | **`Follow main model`** |
| **`Media model`** | Handles optional re-checks for audio and video (invoked by the main model when appropriate); most models lack audio/video input—we recommend the **`Google Gemini` series** (or `Antigravity` with media input support) | **`Follow main model`** |
| **`Search model`** | Runs web searches (invoked by the main model when appropriate); web search is exposed to `AGENT` only when a provider with a valid key is selected | **`Not set`** |

### Assigning, Per-Project Binding & Sorting

- **Selecting & dragging**: Both the top usage slots and the `AGENT` composer bar (main model button / **`Submodels`** dialog) use a three-level `Provider → Model → Thinking level` menu. On **`Model management`**, you can also drag a provider chip straight onto a top slot (single-model providers bind immediately; multi-model providers open their model list).
- **Per-project main model once a conversation starts**: Projects with no chat history follow the global **`Main model`**. Once a project has messages, it stores its own main model and thinking level independently—changing them in that project's `AGENT` composer affects **only that project**, without altering the global default or other projects.
- **Restoring defaults**: Click `×` on **`Translation model`** / **`Media model`** (or pick **`Follow main model`**) to restore follow mode; click `×` on **`Search model`** to reset it to **`Not set`**.
- **Drag to reorder**: Providers can be reordered within each group, and models can be reordered inside **`Models`**; all model pickers follow the same order.
- **Safe fallback on delete/reset**: Deleting or resetting an active model falls back **`Main model`** to an available model, resets affected followable sub-slots to **`Follow main model`**, and resets an affected **`Search model`** to **`Not set`**.

> 💡 Setting **`Main model`** thinking to **`Off`** significantly reduces `AGENT` task intelligence and prompts for confirmation. For workflow details, see the [AGENT Guide](https://github.com/neavo/LinguaGacha/wiki/AgentEN).
