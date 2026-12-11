## ⚡ What It Is

When `MTool` exports `.json` text, it often exports both a full multi-line sentence and its split sub-lines together:

```json
{
    "名前も姿ももう知られちゃってる……。\nうう、恥ずかしい……。": "……",
    "名前も姿ももう知られちゃってる……。": "……",
    "うう、恥ずかしい……。": "……"
}
```

- Isolated sub-lines lack context and mistranslate easily
- Translating the same text twice wastes time and tokens

**`MTool optimizer`** translates only the full sentence, then maps the translated text back onto the split sub-lines during export.

| Aspect | OFF | ON (Default) |
| :--- | :--- | :--- |
| Quality | Sub-lines mistranslate easily | Translated with full sentence context |
| Time & Tokens | Baseline | Up to 40% less time and tokens |

---

## 🔛 How to Toggle

**`MTool optimizer`** is a per-project setting and is **`ON` by default**:

1. Open the project and open **`Quality`** in the workspace (docked on the right on wide windows, or in the top dropdown on narrow windows)
2. Click **`MTool optimizer`** below the divider at the bottom of the menu (shows `ON` / `OFF`)
3. Toggle it in the confirmation dialog—affected entries in the project are recalculated immediately

> 💡 Applies only to `MTool` KV-JSON files; all other formats are unaffected.

---

## 📌 Notes

**Uneven split across sub-lines**

Because word order changes after translation, the translated text may land entirely on the first sub-line:

```json
{
    "名前も姿ももう知られちゃってる……。": "My name and face are already known... Ugh, so embarrassing...",
    "うう、恥ずかしい……。": "　"
}
```

- Games usually display these consecutive lines together, so this normally looks fine
- If text actually misaligns in-game, send a screenshot to `AGENT`: `The text here is misaligned—here is a screenshot, please fix it`

> ⚠️ If you run into leftover source text or broken splits, turn **`MTool optimizer`** off under **`Quality`** and retranslate the affected lines.
