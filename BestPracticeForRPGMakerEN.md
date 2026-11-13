## 🎯 Scope & Core Workflow

This page covers prerequisites and engine-specific notes for **`RPGMAKER`** (`XP`, `VX`, `VX Ace`, `MV`, and `MZ`) games.

For the full five-step workflow (backup → create project → translate with AGENT → export & apply → `Instructions - Change game font` → troubleshooting), see **[[General Game Translation Workflow & Font Guide](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGamesEN)]**.

---

## 🧰 Requirements & Import Rules

- **Supported versions**: `XP`, `VX`, `VX Ace`, `MV`, and `MZ` (including standard encrypted or packed builds)
- **Pick the right input**:
  - `XP / VX / VX Ace`: Drag the game folder containing `Game.ini` and the RGSS archive (never `.rgssad` or `.ini` files alone; resolve duplicate archives if present)
  - `MV / MZ`: Drag the game folder or `.exe`; if multiple EVB-packed `.exe` files exist in the folder, **drag the exact `.exe` you want to translate**

---

## 🔤 Font Changes

- **Built-in font changing (`Instructions` → `Change game font` or `Toolbox`) supports `MV / MZ` only**
- Older `XP / VX / VX Ace` games rely on `Game.ini` / system-installed fonts; send a screenshot to `AGENT` if characters look blurry or turn into boxes

---

## ❓ Engine FAQ

**Still using MTool or Translator++ `.trans` files?**
- Avoid mixing `MTool` injections with native projects. Legacy `.trans` files remain supported for existing work, but dragging the clean game folder for native extraction gives much better sentence context and stability
