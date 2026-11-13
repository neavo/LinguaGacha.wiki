## 🎯 What You Will Learn

Complete an end-to-end translation in five steps: configure a model → create a project → add files → translate with `AGENT` → export translations.

---

## 🛠️ 1. Configure a Model

1. Launch `LinguaGacha` and open **`Models`** from the left sidebar
2. Pick a provider preset (see [[DeepSeek Quick Setup](https://github.com/neavo/LinguaGacha/wiki/DeepSeekEN)] or [[Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN)])
3. Enter your API key and click **`Test`** to verify connectivity

> 💡 You can split main control, batch translation, and media recognition across different models anytime via **`Submodels`** at the top of the `AGENT` composer

---

## 📦 2. Create a Project and Add Files

1. Go to **`AGENT`** and click **`Create project`**
2. Set the project name plus **`Source language`** and **`Target language`**
3. Choose either import flow:
   - **Import during creation**: Drag files or a game folder into the dialog, then click **`Create project`**
   - **Empty project first (recommended for audio/video, PDF, or mixed files)**: Click **`Create project`** without selecting files, then drag files directly into the **`AGENT`** input box

> 💡 Check [[File Format Support](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormatEN)] if you are unsure about a format
>
> 💡 Working on **audio (ASMR) / video / dynamic comics**? See [[Audio & Video Best Practices](https://github.com/neavo/LinguaGacha/wiki/MediaEN)]. For native game engines, check the matching engine guide (`Godot`, `RenPy`, `Tyrano`, `WOLFRPG`, or `RPGMAKER`) under **Best Practices** on the Wiki home page

---

## 🤖 3. Translate with AGENT

Once created, you land directly in `AGENT`:

1. Send a request (such as `Extract terminology and translate the full text` or `Recognize and translate this audio`), or run the pre-filled prompt
2. Approve confirmations when `AGENT` asks before modifying files, writing rules, or running paid media checks
3. Interject at any time with style, tone, or terminology feedback

> 💡 Learn about `@` shortcuts, context compaction, submodels, and project knowledge in the [[AGENT Guide](https://github.com/neavo/LinguaGacha/wiki/AgentEN)]

---

## 📤 4. Export Translations

When translation finishes:

1. Click **`Instructions`** → **`Export translations`** in the `AGENT` composer
2. Or simply tell `AGENT`: `Help me export translations`

By default, exports are written beside your `.lg` project file (configurable in [[Function Settings](https://github.com/neavo/LinguaGacha/wiki/SettingsEN)]):

- `{project name}_Translated`: Ready-to-use translated files (documents, `.ass` subtitles, game writebacks, etc.)
- `{project name}_Translated_Bilingual`: Side-by-side bilingual files (such as bilingual `.ass` and burned-in audio `.mp4` videos)

---

## 🔎 5. Review & Next Steps

- Check warnings or polish individual lines on [[Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)], or let `AGENT` fix warnings automatically before re-exporting
- Lock in character and world terms via [[Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN)]
- Keep existing translations across novel/game updates via [[FAQ](https://github.com/neavo/LinguaGacha/wiki/FAQEN)]
