## 🧠 What It Is

Configure the AI providers and models used for translation and `AGENT`.

| Category | When to Choose It |
| :--- | :--- |
| **`Preset Models`** | Ready-to-use presets: `DeepSeek`, `OpenAI`, `Anthropic`, `Google`, `ChatGPT`, `SakuraLLM`, `智谱`, `阿里云`, `月之暗面`, `火山引擎` |
| **`Custom OpenAI Model`** | OpenAI Chat Completions-compatible endpoints (local servers, relays, etc.) |
| **`Custom OpenAI Responses Model`** | OpenAI Responses API-compatible endpoints |
| **`Custom Anthropic Model`** | Anthropic Claude API-compatible endpoints |
| **`Custom Google Model`** | Google Gemini API-compatible endpoints |

---

## 🚀 Quick Setup

1. Pick a preset model (see [[DeepSeek Quick Setup](https://github.com/neavo/LinguaGacha/wiki/DeepSeekEN)] for an example)
2. Enter your **`API Key`** under **`Basic Settings`**
3. Keep the preset model ID or click **`Fetch`** under **`Model ID`** to choose another model
4. Click **`Test`** to verify connectivity

### Account-Login Presets

Some presets (such as `ChatGPT`) authenticate with an account instead of an API key:

1. Click **`Click to Sign In`**
2. Complete login in your browser (or use **`Copy Link`** to open it in another browser)

---

## ⚙️ Settings Reference

### Basic Settings

| Setting | Description |
| :--- | :--- |
| `Model Name` | Display label inside the app |
| `API URL` | Base URL (check whether your provider expects a trailing `/v1`) |
| `API Key` | Supports multiple keys, one per line, rotated automatically |
| `Model ID` | Upstream model identifier; click `Fetch` to query available models |
| `Thinking Level` | Reasoning depth (`Follow Default` omits the parameter) |
| `Speed Tier` | Fast-tier flag supported by some providers (may incur extra cost) |

### Task Settings

| Setting | Description |
| :--- | :--- |
| `Input Token Limit` | Max input tokens per batch translation task |
| `Output Token Limit` | Max output tokens per batch translation task (`0` = automatic) |
| `RPM Limit` | Max requests per minute (`0` = automatic) |
| `Concurrent Task Limit` | Max parallel translation requests (`0` = automatic) |

### Advanced Settings

| Setting | Description |
| :--- | :--- |
| `Context Window` | Applies to `AGENT` only (`0` = automatic) |
| `Max Output Length` | Applies to `AGENT` only (`0` = automatic) |
| `top_p` / `temperature` | Leave at defaults unless tuning specifically; bad values can break formatting |
| `Custom Headers` / `Custom Body` | JSON overrides for advanced request customization |

---

## 🗂️ Managing Entries

| Action | Description |
| :--- | :--- |
| `Duplicate` | Clone a model entry to test variations side by side |
| `Reset Model` | Restore preset defaults |
| `Delete Model` | Each category keeps at least one entry |

---

## 🔀 Assigning Models in `AGENT`

At the top of the `AGENT` composer:

1. Choose your **`Main model`** from the primary selector
2. Open **`Submodels`** to assign dedicated models per role (defaults to **`Follow main model`**):
   - **`Main model`**: Planning, tool calls, review, and chat (for images/comics or screenshot troubleshooting, choose a strong vision model such as **`Gemini`**)
   - **`Translation model`**: Batch translation workload
   - **`Media model`**: Paid re-checks for hard audio/video segments (**`gemini`** or **`doubao-seed-lite`** recommended)

See [[AGENT Guide](https://github.com/neavo/LinguaGacha/wiki/AgentEN)] for details.
