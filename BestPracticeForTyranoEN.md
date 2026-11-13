## 🎯 Scope & Core Workflow

This page covers prerequisites and engine-specific notes for **`Tyrano` (`TyranoScript` / `TyranoBuilder`)** games.

For the full five-step workflow (backup → create project → translate with AGENT → export & apply → `Instructions - Change game font` → troubleshooting), see **[[General Game Translation Workflow & Font Guide](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGamesEN)]**.

---

## 🧰 Requirements & Boundaries

- **Supported**: Packaged `.exe` builds with `resources/app.asar`, as well as unpacked web/desktop folders containing `data` and `tyrano`
- **Not supported**: Games with built-in language switch tables (`data/others/lang/`), or `.exe` builds that enforce strict `asar` integrity checks
- **Pending patch notice**: If an update patch is waiting to apply, launch the original game once before creating the project

---

## 📦 Import & Engine-Specific Notes

1. Drag the **game folder or `.exe`** into `Create project` (never `app.asar` or `.ks` directly); packaged builds unpack `resources/app.asar` into `resources/app`
2. **Speaker names stay untouched by default**: `Tyrano` speaker labels are often wired directly to portrait sprites and voice triggers. To translate speaker names safely anyway, tell `AGENT`: `Translate the speaker names and update every reference to them`
3. **Font change scope**: Font updates apply to dialogue boxes, text layers, and choice buttons (not image text or custom Canvas/plugin rendering); changing fonts works both before and after exporting translations

---

## ❓ Engine FAQ

**What cannot be translated automatically?**
- Text inside images, Canvas/plugin-drawn UI, files outside `data`, and runtime-concatenated variables. Send a screenshot to `AGENT` if portraits/voices fail or a script errors after translation
