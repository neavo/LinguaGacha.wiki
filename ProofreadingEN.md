## 🔎 What It Is

**`Proofreading`** lives under **`Workbench`** in the project workspace (with a live translation progress pill next to the menu item). It lists every text item in a table for targeted inspection and manual edits.

> 💡 For large-scale fixes or clearing warnings in bulk, ask `AGENT` instead (`Help me review and correct the translation`). Use `Proofreading` for spot checks and fine-grained edits.

---

## ⚠️ Automatic Checks

After translation, the app checks every line automatically and flags potential issues:

| Warning | Meaning |
| :--- | :--- |
| **`Foreign Character Residue`** | Source-language characters remain in the translation |
| **`Text Preserve Failed`** | Protected control codes or placeholders were altered; see [Text Preserve](https://github.com/neavo/LinguaGacha/wiki/TextPreserveEN) |
| **`Glossary Not Applied`** | A matching glossary term was not used; see [Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN) |
| **`High Similarity`** | The translation looks too close to the source and may be untranslated |
| **`Punctuation Structure Mismatch`** | Punctuation structure does not match the source |
| **`Line Count Mismatch`** | Line count differs from the source |

- If warnings remain when you run **`Export translations`**, the app recommends letting `AGENT` review them first.

---

## 🧭 Filter & Search

| Tool | Use |
| :--- | :--- |
| **`Files`** | Use the file tree to limit the view to selected files |
| **`Filter`** | Filter by translation status, warning type, or specific **`Unapplied glossary terms`** |
| Search & Replace bar | Choose scope (All / Source / Translation), toggle **`Regex`**, and run **`Replace`** or **`Replace all`** |

Translation statuses are organized into three groups:

| Group | Included Statuses |
| :--- | :--- |
| **`Translated`** | Completed items (filterable by `No warnings` or specific warnings) |
| **`Not Complete`** | Untranslated items |
| **`Not Required`** | `Excluded`, `Rule Skipped`, `Non-target language` |

---

## ✏️ Edit & Batch Actions

Right-click items (multi-select and drag-select supported) or press `Enter` to open the editor dialog:

| Action | Purpose |
| :--- | :--- |
| **`Edit`** | Edit translation and speaker name, with live glossary highlighting, jumpable **`Context`** view, and read-only **`Raw Data`** |
| **`Retranslate`** | Retranslate selected items using the active translation model |
| **`Clear translation`** | Choose **`Clear and keep status`** or **`Clear and reset status`** |
| **`Set translation status`** | Manually switch items to `Untranslated`, `Translated`, or `Excluded` (for example, to re-include `Rule Skipped` items) |
