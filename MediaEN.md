## 🎯 What It Does

Hand **videos** (anime, dynamic comics, movies, streams, etc.) or **audio-only files** (ASMR, voice dramas, audiobooks, etc.) directly to `AGENT`. It runs speech recognition, on-screen text detection, translation, review, subtitle rendering, and audio visualization end to end.

| Media Type | Recognized Content | Default Deliverables |
| :--- | :--- | :--- |
| **Video / Dynamic Comics** | Spoken dialogue + on-screen text (speech bubbles, narration, signs, SFX, hardsubs) | Translated `.ass` + Bilingual `.ass` |
| **Audio-only (incl. cover art)** | Spoken dialogue (visual steps skipped automatically) | Translated `.ass` + Bilingual `.ass` + Burned-in bilingual `1920×1080` spectrum `.mp4` |

> 💡 Any input without a video stream is automatically treated as **audio-only**—even with embedded cover art—regardless of file extension.
>
> 💡 **Voice clips and cutscenes inside a game folder** are skipped by default in game projects; specify exact target files in chat if you want them translated.

### Sample Output

- **Dynamic Comics / Video Bilingual Subtitles**: Placed beside speech bubbles and original lettering while automatically avoiding original text regions

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/video.jpg" alt="Dynamic comic and video bilingual subtitle sample" width="760">

- **Audio Spectrum Bilingual Video**: Light canvas with live spectrum bars and burned-in bilingual subtitles (translation on top, source below; shown once when identical after normalization)

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/audio.jpg" alt="Audio-only spectrum bilingual video sample" width="760">

---

## 🚀 Getting Started

### 1. Create a Project & Drag Media In

1. Complete [Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN) setup at least once (**`Main model`** configured)
2. In the startup **`Untitled`** project (or after clicking **`Create project`** in the sidebar and selecting languages), drag your audio or video files (or folder) directly into the `AGENT` input box
3. Verify **`Source language`** and **`Target language`** at the bottom of the composer, then press Enter to auto-save the `.lg` project and launch the workflow

> 💡 **12-Language Local Speech Recognition**: Supports **Chinese (`zh`), English (`en`), Japanese (`ja`), Korean (`ko`), Arabic (`ar`), German (`de`), French (`fr`), Polish (`pl`), Spanish (`es`), Italian (`it`), Portuguese (`pt`), Vietnamese (`vi`)**, defaulting to **auto-detection (`auto`)** (independent of the project's `Source language` pre-filter; you can specify the spoken language in chat).

### 2. Environment & Hardware Setup (Automatic, No CUDA Required)

- On the first media run, `AGENT` prepares local dependencies and downloads roughly **`460 MB`** of speech and text recognition models (text models are shared with image tasks; resumable and reused across future projects)
- **No CUDA required, automatic device selection**:
  - **Speech recognition & timing alignment**: Runs efficiently on multi-core CPU—no dedicated GPU needed
  - **Video on-screen text detection**: Uses WebGPU to prefer a discrete GPU or macOS hardware GPU and uses CPU otherwise, running **sequentially after speech recognition is saved** (stops early if speech recognition fails; resuming reuses completed branches) and automatically falls back to CPU if GPU inference fails (you can also ask `AGENT` to force CPU when troubleshooting)

### 3. Embedded Subtitles, Audio Tracks & Clean Dialogue

- **Embedded text subtitles**: If the video already has text subtitle streams, `AGENT` asks whether to extract and translate them directly (usually faster and cleaner than speech recognition)
- **Multiple audio tracks**: `AGENT` lists available tracks and asks which one to process
- **Better short-utterance recognition & clean subtitles**: Local speech recognition merges speech across brief pauses to improve short-line accuracy. During verification, `AGENT` leaves unverified audio blank rather than writing placeholders like `[?]` or `[inaudible]` into final subtitles, and lists those timestamps in the summary

### 4. Re-Checking Difficult Segments (Optional)

When local speech recognition encounters singing, shouting, overlapping voices, or heavy noise, `AGENT` lists the exact time ranges and estimated requests and **always asks for confirmation** before calling a media model. Declined ranges stay blank while the rest of the workflow continues.

- **Model choice**: Local recognition and translation work without configuring a dedicated media model. To enable re-checks, assign the **`Google Gemini` series** (or local CLI **`Antigravity`**, which supports audio/video input) under **`Media model`** in [Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN) or `AGENT` **`Submodels`**. Most standard text models do not accept audio/video input—leave **`Media model`** on **`Follow main model`** if you do not need re-checks
- **Automatic timing alignment**: Re-checked dialogue is automatically aligned against actual speech timing to reduce timestamp drift
- **Automatic audio fallback for videos**: If a model channel rejects video input during a video re-check, `AGENT` automatically retries the same confirmed segments with audio only, with no second prompt needed

### 5. Export Deliverables & Subtitle Styling

The pre-filled draft exports automatically after review. To export again after edits, click **`Instructions`** → **`Export translations`**:

- **`{project name}_Translated`**: Translated `.ass`
- **`{project name}_Translated_Bilingual`**: Bilingual `.ass`, plus the burned-in bilingual `.mp4` for audio-only assets
- **Automatic subtitle style normalization**: Default `.ass` rendering strips trailing full-width periods `。` at line ends (preserving mid-line periods, `？`, `！`, and `…`), converts curly quotes `“”` to corner brackets `「」` on lines containing CJK text, and displays a single line in bilingual mode when source and translation match after normalization

---

## 📌 Tips & Troubleshooting

- **Double subtitles when playing audio `.mp4`**: Audio `.mp4` files already have bilingual subtitles burned in. If a matching `.ass` file sits in the same folder, turn off auto-loading external subtitles in your player
- **Auto-loading video subtitles**: Video `.ass` files share the source video's basename; place them next to the video so players load them automatically
- **Moved or renamed source files**: Re-checks and audio `.mp4` rendering read the original media; if it moved, give `AGENT` the new path to relink without re-translating
- **Spot fixes**: If you catch an error while watching or listening, give `AGENT` the timestamp and requested change, then export again
