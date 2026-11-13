## 🧪 What It Is

`Laboratory` houses three experimental switches designed to improve translation quality and efficiency. All three are **enabled by default** and rarely need adjustment.

| Toggle | Default | Description |
| :--- | :---: | :--- |
| **`Prompt enhancement`** | On | Strengthens instruction following via simulated chain-of-thought reasoning. Disabling saves minimal tokens while noticeably reducing translation quality |
| **`MTool optimizer`** | On | For fragmented `MTool` `.json` text, translates full sentences instead of isolated phrases, cutting translation time and tokens by up to 40% |
| **`Skip duplicate source text`** | On | Translates entries with identical source text once per project and reuses the translation across duplicates |

---

## 📌 Notes

- For how **`MTool optimizer`** handles phrase splitting and how to fix misaligned lines, see [[MTool Optimizer](https://github.com/neavo/LinguaGacha/wiki/MToolOptimizerEN)]
- Turn off **`Skip duplicate source text`** only if identical source lines require context-dependent variations
- Keeping **`Prompt enhancement`** enabled is strongly recommended for consistent quality
