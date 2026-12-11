On first launch, `LinguaGacha` already includes **`DeepSeek`** (`deepseek-flash`) selected as the default **`Main model`**. Four steps to start:

1. Go to [platform.deepseek.com](https://platform.deepseek.com), create an API key, and copy it (new accounts need a small top-up)
2. Open **`Model management`** in the left sidebar, then click **`DeepSeek`** → **`Settings`** under **`My providers`**
3. Paste the API key into **`API key`** (auto-saves on blur; leave everything else at default)
4. Under **`Models`**, click **`Edit`** → **`Test model`** on `deepseek-flash` and wait for a passing result

> 💡 **Enable web search too (optional)**: **`Search model`** is **`Not set`** by default. Open **`DeepSeek`** → **`Settings`** under **`Search providers`**, paste the same API key, click **`Test`**, and select **`DeepSeek`** in the top **`Search model`** slot so `AGENT` can search the web when needed.
>
> 💡 To use other providers, add dedicated translation models (`SakuraLLM` / `Hy-MT3` / `Index-Translate`), assign **`Translation model`** / **`Media model`**, or tune advanced settings, see [Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN).
