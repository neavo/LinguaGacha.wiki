## 🎯 Scope & Core Workflow

This page covers prerequisites and engine-specific notes for **`RenPy`** games.

For the full five-step workflow (backup → create project → translate with AGENT → export & apply → `Instructions - Change game font` → troubleshooting), see **[[General Game Translation Workflow & Font Guide](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGamesEN)]**.

---

## 🧰 Requirements & Boundaries

- **Folder structure**: Usually contains `game`, `renpy`, and `lib` folders; `.rpa` archives are supported
- **Not supported**: Protected extensions such as `.rpe` and `.rpi`
- **No compiled scripts warning**: Launch the unmodified game once so `.rpyc` files exist, then create the project again

> ⚠️ Loose `.rpy` file selection is deprecated—always import the **game folder or `.exe`**

---

## 📦 Import & Font Notes

1. Drag the **game folder, `game` folder, or `.exe`** into `Create project`; do not select `.rpa` or `.rpy` files directly
2. `AGENT` automatically loads the `renpy` skill. Run `Instructions` → `Export translations` and copy `{project name}_Translated/{game folder name}/` back over the game folder
3. **Change the font**: Original `RenPy` fonts rarely cover target CJK/localized glyphs and will render boxes (`□□□`) or broken line wraps. Run `Instructions` → `Change game font` in `AGENT` (or use `Toolbox` → `Change game font`)

---

## ❓ Engine FAQ

**The game includes multiple languages—which one gets translated?**
- Only the base source language is translated. If you switched to another language inside the game menu, switch back to the default language

**Why is a specific UI screen still untranslated?**
- Dynamic string concatenation or custom screens can hide fragments from standard slots. Send a screenshot to `AGENT` to locate and translate those strings, then export and overwrite again
