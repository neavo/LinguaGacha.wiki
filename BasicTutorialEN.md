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

Choose either entry flow:

- **Drag straight into the `AGENT` input box (Recommended, especially for images/comics, audio/video, and PDFs)**: On the `AGENT` page with no project open, drop your files or folder into the input box → confirm **`Source language` / `Target language`** and `.lg` save location → the project is created with a ready-to-run workflow draft
- **Use the `Create project` dialog**: Click **`Create project`** in `AGENT`, drag in your files or game folder (or leave empty for an empty project), confirm languages, and save

> 💡 Check [[File Format Support](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormatEN)] if you are unsure about a format
>
> 💡 Working on **images / comics**? See [[Images & Comics Best Practices](https://github.com/neavo/LinguaGacha/wiki/ImageEN)]. Working on **audio (ASMR) / video / dynamic comics**? See [[Audio & Video Best Practices](https://github.com/neavo/LinguaGacha/wiki/MediaEN)]. For native game engines, check the matching engine guide (`Godot`, `RenPy`, `Tyrano`, `WOLFRPG`, or `RPGMAKER`) under **Best Practices** on the Wiki home page

---

## 🤖 3. Translate with AGENT

Once created, you land directly in `AGENT`:

1. The input box is pre-filled with the standard workflow draft (**Extract terminology → Translate the full text → Review the translation → Export translations**); press Enter to start, or customize the request
2. When `AGENT` pauses for confirmation (rule writes, file updates, paid media checks) or finishes a run while the window is in the background, the app alerts you automatically
3. You can queue follow-up messages while `AGENT` is running, or click **`Send now`** on a queued message to interrupt the current turn and steer immediately

> 💡 Learn about approval modes, `@` shortcuts, context compaction, submodels, and project knowledge in the [[AGENT Guide](https://github.com/neavo/LinguaGacha/wiki/AgentEN)]

---

## 📤 4. Export Translations

The pre-filled workflow exports automatically once review finishes. To export again after later edits:

1. Click **`Instructions`** → **`Export translations`** in the `AGENT` composer
2. Or simply tell `AGENT`: `Help me export translations`

By default, exports are written beside your `.lg` project file (configurable in [[Function Settings](https://github.com/neavo/LinguaGacha/wiki/SettingsEN)]):

- `{project name}_Translated`: Ready-to-use translated files (documents, translated images, `.ass` subtitles, game writebacks, etc.)
- `{project name}_Translated_Bilingual`: Side-by-side bilingual files (such as side-by-side comic images, bilingual `.ass`, and burned-in audio `.mp4` videos)

---

## 🔎 5. Review & Next Steps

- Check warnings or polish individual lines on [[Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)], or let `AGENT` fix warnings automatically before re-exporting
- Lock in character and world terms via [[Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN)]
- Keep existing translations across novel/game updates via [[FAQ](https://github.com/neavo/LinguaGacha/wiki/FAQEN)]
