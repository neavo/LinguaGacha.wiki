## ⚡ Quick Setup (Chat & Translation)

On first launch, `LinguaGacha` preinstalls **`DeepSeek`** under **`My providers`** (default model `deepseek-flash`) and selects it as the default **`Main model`**. Add your API key to get started:

1. Create and copy an API key at [platform.deepseek.com](https://platform.deepseek.com) (new accounts need a small credit top-up first)
2. Open **`Model management`** from the left sidebar, then click **`DeepSeek`** → **`Settings`** under **`My providers`**
3. Paste your key into **`API key`** (changes save automatically on blur; keep the preset `API protocol` and `API URL`)
4. Under **`Models`**, click **`Edit`** → **`Test model`** next to `deepseek-flash` and confirm the test succeeds
5. Verify that the top **`Main model`** slot is set to `deepseek-flash` (or reselect it there or from the `AGENT` composer bar)

---

## 🔎 Optional: Enable DeepSeek Web Search

To let `AGENT` search the web for proper nouns, lore, or cultural references, reuse the same DeepSeek API key:

1. Under **`Search providers`** in **`Model management`**, click **`DeepSeek`** → **`Settings`**
2. Paste the same API key into **`API key`** and click **`Test`** to verify connectivity
3. The top **`Search model`** slot already defaults to **`DeepSeek`**

---

## 💡 Notes

- **Switch to another model on the same account**: Under **`Models`** in **`DeepSeek`** settings, click **`Add`**, then use **`Select from list`** or **`Manual input`** to add a model and pick it in a usage slot or `AGENT` model menu.
- **Images, comics, and audio/video**: Text-only models cannot inspect images or recognize audio/video. Pair them with a vision or multimodal model when working on comics, screenshot troubleshooting, or media—see [Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN).
- **Splitting roles and tuning limits**: To assign dedicated **`Translation model`** / **`Media model`** slots, tune concurrency and RPM, or configure other providers and local servers, see [Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN).
