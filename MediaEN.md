## 🎯 What It Does

Hand **videos** (anime, dynamic comics, movies, streams, etc.) or **audio-only files** (ASMR, voice dramas, audiobooks, etc.) directly to `AGENT`. It runs speech recognition, on-screen text detection, translation, and final rendering in one workflow.

| Media Type | Recognized Content | Default Deliverables |
| :--- | :--- | :--- |
| **Video / Dynamic Comics** | Spoken dialogue + on-screen text (speech bubbles, narration, signs, SFX, hardsubs) | Translated `.ass` + Bilingual `.ass` |
| **Audio-only (incl. cover art)** | Spoken dialogue (visual steps skipped automatically) | Translated `.ass` + Bilingual `.ass` + Burned-in bilingual `1920×1080` spectrum `.mp4` |

> 💡 Any input without a video stream is automatically treated as **audio-only**—even with embedded cover art—regardless of file extension.
>
> 💡 **Voice clips and cutscenes inside a game folder** are skipped by default in game projects; specify exact files in chat if you want them translated.

### Sample Output

- **Dynamic Comics / Video Bilingual Subtitles**: Placed beside speech bubbles and original text while automatically avoiding original lettering

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/video.jpg" alt="Dynamic comic and video bilingual subtitle sample" width="760">

- **Audio Spectrum Bilingual Video**: Clean light canvas with live spectrum bars and burned-in bilingual subtitles (translation on top, source below; shown once when identical)

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/audio.jpg" alt="Audio-only spectrum bilingual video sample" width="760">

---

## 🚀 Getting Started

### 1. Drag Media In to Start a Project

1. Complete [Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN) setup at least once (**`Main model`** configured)
2. In the startup **`Untitled`** project (or after clicking **`Create project`** in the sidebar), drag your audio or video files (or folder) straight into the `AGENT` input box
3. Verify **`Source language`** and **`Target language`** at the bottom of the composer, then press Enter to auto-save the `.lg` project and launch the workflow

> 💡 **12-Language Local Speech Recognition**: Supports **Chinese (`ZH`), English (`EN`), Japanese (`JA`), Korean (`KO`), Arabic (`AR`), German (`DE`), French (`FR`), Polish (`PL`), Spanish (`ES`), Italian (`IT`), Portuguese (`PT`), Vietnamese (`VI`)**, plus **`ALL` auto-detection**.

### 2. Environment & Device Setup (Automatic, No CUDA Required)

- On the first media run, `AGENT` prepares local dependencies and downloads roughly **`500 MB`** of speech and text recognition models (text models are shared with image tasks; resumable and reused across future projects)
- **Hardware requirements**:
  - **No CUDA needed**: Works without NVIDIA-only drivers
  - **Audio-only**: Runs efficiently on multi-core CPU—no dedicated GPU required
  - **Video**: Dialogue recognition runs on multi-core CPU while on-screen text detection uses GPU acceleration when available (falling back to CPU otherwise), running in parallel

### 3. Embedded Subtitles & Audio Tracks

- **Embedded text subtitles**: If the video already contains text subtitle streams, `AGENT` asks whether to extract and translate them directly (usually cleaner and faster than speech recognition)
- **Multiple audio tracks**: `AGENT` lists available tracks and asks which one to process

### 4. Re-Checking Difficult Segments (Optional)

When local speech recognition runs into singing, shouting, overlapping voices, or heavy noise, `AGENT` lists the exact time ranges and estimated requests and **always asks for confirmation** before calling a media model. Declined ranges can stay as-is while the rest of the workflow continues.

- **Model choice**: Local recognition and translation work without configuring a dedicated media model. To enable re-checks, assign the **`Google Gemini` series** (or local CLI **`Antigravity`**, which supports audio/video input) under **`Media model`** in [Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN) or `AGENT` **`Submodels`**. Most standard text models do not support audio/video input—leave **`Media model`** on **`Follow main model`** if you do not need re-checks
- **Automatic timing alignment**: Re-checked dialogue is automatically aligned against actual speech timing, reducing timestamp drift from multimodal model output
- **Automatic audio fallback for videos**: If a model channel rejects video input during a video re-check, `AGENT` automatically retries the same confirmed segments using audio only, with no second prompt needed

### 5. Export Deliverables

The pre-filled draft exports automatically after review. To export again after edits, click **`Instructions`** → **`Export translations`**:

- **`{project name}_Translated`**: Translated `.ass`
- **`{project name}_Translated_Bilingual`**: Bilingual `.ass`, plus the burned-in bilingual `.mp4` for audio-only assets

---

## 📌 Tips & Troubleshooting

- **Double subtitles when playing audio `.mp4`**: Audio `.mp4` files already have bilingual subtitles burned in. If a matching `.ass` file sits in the same folder, turn off auto-loading external subtitles in your player
- **Auto-loading video subtitles**: Video `.ass` files share the source video's basename; place them next to the video so players load them automatically
- **Moved or renamed source files**: Re-checks and audio `.mp4` rendering read the original media; if it moved, give `AGENT` the new path to relink without re-translating
- **Spot fixes**: If you catch an error while watching or listening, give `AGENT` the timestamp and requested change, then export again
