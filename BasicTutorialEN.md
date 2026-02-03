## Overview
- Estimated time for this tutorial: Approximately 15 minutes. Basic computer operation skills are assumed.
- This basic tutorial focuses on helping users quickly implement AI translation workflows and experience the joy of self-translation.
- Detailed explanations about technical principles and advanced optimization methods will be covered in subsequent advanced tutorials.

## Obtain API
- **Recommended for beginners**:
  - [ [DeepSeek API](https://github.com/neavo/LinguaGacha/wiki/DeepSeek) ] (Paid, cost-effective, fast, high-quality, no GPU required)
  - [ [Google Gemini API](https://aistudio.google.com) ] (Paid, cost-effective, fast, relatively-high-quality, no GPU required)

## Extract Text
- Skip this step if translating:
  - **E-books Files**: `.txt` `.epub`
  - **Markdown Files**: `.md`
  - **Subtitles Files**: `.ass` `.srt`
- For game translations:
  - Confirm game compatibility with [[MTool](https://mtool.app)]. Unsupported games require advanced methods.
  - Download [[MTool](https://mtool.app)], launch game via its [[Tutorial](https://mtool.app/tutorial.php)]
  - After game launches:
     - Go to `Translate` Tab
     - `Start New Translation` → Wait for data loading → `Export the original text needs to be translated`
  - Game directory will generate `ManualTransFile.json` containing game text.

## Setup Translator
- Download latest `LinguaGacha` from [[Releases](https://github.com/neavo/LinguaGacha/releases)] and unzip
- Launch `app.exe` → Configure API using credentials from `Obtain API` section → Activate API
- In `Project Settings`:
   - Set source/target languages (Default: Japanese → Chinese)
- In `Basic Settings`:
   - Set `Concurrent Tasks` to `32` `👈👈 Optional`
- These configurations are one-time setup.

## Create Project
- Go to `Start Translation` page → Click `Select File` button → Choose the file or folder containing text to translate
- In the dialog, select where to save the project file (`.lg` file`). It's recommended to save it in an easily accessible location
- Click `Create` button and wait for the project creation to complete

## Start Translation
- After project creation, it will be automatically loaded
- Click `Start` button to begin translation. With DeepSeek, translation usually completes within minutes
- Translation progress is displayed in real-time on the interface
- **Complete for subtitles/ebooks/markdown**

## Export and Load Translations (Games)
- After translation is complete, click `Export` button to write translation results to files
- Exported files are saved in the same directory as the project file (`.lg`), in a folder named `{ProjectName}_Translated`
- If the folder already exists, the system automatically adds a timestamp suffix (e.g., `_20250203_143052`) to avoid overwriting previous exports
- Copy the exported `ManualTransFile.json` to the game directory
- Launch game via MTool → `Translation` tab → `Load Translation File` → Select the JSON
- Translations will load automatically on subsequent game launches