## 🎯 Scope & Core Workflow

This page covers prerequisites and engine-specific notes for **`Godot`** (including **`ACTION GAME MAKER`**, which is built on Godot 4).

For the full five-step workflow (backup → create project → translate with AGENT → export & apply → `Instructions - Change game font` → troubleshooting), see **[[General Game Translation Workflow & Font Guide](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGamesEN)]**.

---

## 🧰 Requirements & Boundaries

- **Supported**: Games exported with `Godot 4` (external or embedded `.pck`), plus `ACTION GAME MAKER` games
- **Not supported**: `Godot 3` and earlier, encrypted `.pck` archives
- **Not automatically extracted**: Code written in `C# / Mono`, GDExtension native binaries, text-format `.tscn` / `.tres` files, custom `JSON` / `CSV` data files, and text baked into images (plain-text custom data can still be handed to `AGENT` via generic extraction)

---

## 📦 Import & Writeback Notes

1. Drag the **game folder or `.exe`** into the `Create project` dialog—**never select `.pck` directly** (valid extracted resource folders without `.exe` also work; resolve ambiguity if multiple carriers exist in one folder)
2. After confirming backup, the app unpacks `.pck` into the game folder so the game reads extracted resources directly
3. `AGENT` automatically loads the `godot` skill. Run `Instructions` → `Export translations`, then copy `{project name}_Translated/{game folder name}/` back over the game folder

---

## ❓ Engine FAQ

**How do I tell if a game uses Godot?**
- Look for a `.pck` file alongside the `.exe`, or send a screenshot of the game folder to `AGENT`

**The game includes multiple languages—which one gets translated?**
- Only the default working language. If the game shows untranslated text after switching languages in-game, switch it back to the default language

**What if translating a label breaks a button or save slot?**
- Godot scripts sometimes compare raw strings directly in code. Send a screenshot of the error or broken behavior to `AGENT` so it can trace and fix the exact entry
