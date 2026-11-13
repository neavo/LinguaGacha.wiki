## 🎯 What It Does

Hand **videos** (anime, dynamic comics, movies, streams, etc.) or **audio-only files** (ASMR, voice dramas, audiobooks, etc.) directly to `AGENT`. It handles everything from speech recognition and on-screen text detection to translation and final deliverables.

| Media Type | Recognized Content | Default Deliverables |
| :--- | :--- | :--- |
| **Video / Dynamic Comics** | Spoken dialogue + on-screen text (speech bubbles, narration, signs, SFX, hardsubs) | Translated `.ass` + Bilingual `.ass` |
| **Audio-only (including cover art)** | Spoken dialogue (visual steps are skipped) | Translated `.ass` + Bilingual `.ass` + Burned-in bilingual `1920×1080` spectrum `.mp4` |

> 💡 Any input without a video stream is automatically treated as **audio-only**—even if it has embedded cover art—without relying on the file extension.

### Sample Output

- **Dynamic Comics / Video Bilingual Subtitles**: Placed right beside speech bubbles and original text while automatically avoiding faces and original lettering.

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/video.jpg" alt="Dynamic comic and video bilingual subtitle sample" width="760">

- **Audio Spectrum Bilingual Video**: Branded light canvas with live audio spectrum bars and burned-in bilingual subtitles.

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/audio.jpg" alt="Audio-only spectrum bilingual video sample" width="760">

---

## 🚀 Getting Started

### 1. Create a Project and Drag Files In

1. Complete [[Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN)] setup at least once (`Main model` configured)
2. Go to `AGENT`, click `Create project`: **no need to select files first**—just click `Create project`, confirm `Source language` and `Target language`, and save the `.lg` project file
3. Drag your audio or video files (or folder) into the `AGENT` input box and tell it what to do (e.g., `Recognize and translate`)

> 💡 Local speech recognition supports **ZH / EN / JA / KO** dialogue and **`ALL` auto-detection**

### 2. Environment & Device Setup (Automatic on First Run)

- On the first media run, `AGENT` asks to install local dependencies and download recognition models (resumable if interrupted, and reused automatically across future projects)
- Before recognition starts, the app probes WebGPU availability: GPU acceleration is used when supported, otherwise it falls back to CPU
- **Timing note**: Roughly 1 hour of media takes a few minutes on GPU, and significantly longer on CPU or 4K video

### 3. Embedded Subtitles & Audio Tracks

- **Embedded text subtitles**: If the video already contains text subtitle streams, `AGENT` asks whether to extract them directly instead of running ASR (extraction is usually cleaner)
- **Multiple audio tracks**: `AGENT` lists the tracks and asks which track you want to process

### 4. Re-checking Difficult Segments (Optional Paid Feature)

When local ASR runs into singing, shouting, overlapping voices, or noisy dialogue, `AGENT` lists the exact time ranges and request count and **always asks for your confirmation** before calling a paid media model. Declined ranges can stay as-is or be delivered as unresolved notes.

- To enable video/audio re-checks, open **`Submodels` → `Media model`** in the `AGENT` composer and assign **`gemini`** or **`doubao-seed-lite`**
- Most standard models cannot process raw audio/video segments directly; if you do not need paid re-checks, leave `Media model` on `Follow main model`

### 5. Export Deliverables

Once you are satisfied with the translation, click `Instructions` → `Export translations` (or follow `AGENT`'s export prompt).

- **Translated output folder**: Exports translated `.ass`
- **Bilingual output folder**: Exports bilingual `.ass`, plus the burned-in bilingual `.mp4` for audio-only assets

---

## 📌 Tips & Troubleshooting

- **Double subtitles when playing audio `.mp4`**: Audio-only `.mp4` outputs already have bilingual subtitles burned into the video. If a `.ass` file with the same name sits in the same folder, disable auto-loading external subtitles in your player to prevent overlapping text
- **Auto-loading video subtitles**: Video `.ass` files share the original video's basename; put them next to the video so most players load them automatically
- **Moved or renamed source files**: Re-inspecting, video model re-checks, and rendering audio `.mp4` require access to the original file; if it moved, `AGENT` prompts for the new path and relinks it without re-translating
- **Spot fixes**: If you catch an error while watching/listening, give `AGENT` the timestamp and tell it what to change, then export again
