```markdown
## Overview
- Estimated time for this tutorial: Approximately 15 minutes. Basic computer operation skills are assumed.
- This basic tutorial focuses on helping users quickly implement AI translation workflows and experience the joy of self-translation.
- Detailed explanations about technical principles and advanced optimization methods will be covered in subsequent advanced tutorials.

## Obtain API
- **Recommended for beginners**: Use the `DeepSeek V3` API provided by `Volcano Engine`
  - Features: Fast speed, high quality, no content censorship. New users receive a 15 CNY voucher upon registration, sufficient to complete this tutorial.
  - Registration guide: [[Interface Settings - Volcano Engine](https://github.com/neavo/LinguaGacha/wiki/VolcEngine)]

## Extract Text
- Skip this step if translating:
  - **Subtitles**: `.ass`/`.srt` files
  - **E-books**: `.txt`/`.epub` files 
  - **Markdown**: `.md` files
- For game translations:
  1. Confirm game compatibility with [[MTool](https://mtool.app)]. Unsupported games require advanced methods.
  2. Download [[MTool](https://mtool.app)], launch game via its [[Tutorial](https://mtool.app/tutorial.php)]
  3. After game launches:  
     - Go to `Translation` tab → `Start New Translation` → Wait for data loading → Click `Export Untranslated Text`
  4. Game directory will generate `ManualTransFile.json` containing game text.

## Setup Translator
1. Download latest `LinguaGacha` from [[Releases](https://github.com/neavo/LinguaGacha/releases)] and unzip
2. Launch `app.exe` → Configure API using credentials from `Obtain API` section → Activate API
3. In `Project Settings`:
   - Set source/target languages (Default: Japanese → Chinese)
4. In `Basic Settings`:
   - Set `Concurrent Tasks` to `32` `👈👈 Optional`
5. These configurations are one-time setup.

## Start Translation
1. Copy text files to `input` folder in app directory
2. Go to `Start Translation` page → Click `Start`
3. Translated files will appear in `output` folder within minutes (Volcano Engine's speed)
4. **Complete for subtitles/ebooks/markdown**

## Load Translations (Games)
1. Copy translated `ManualTransFile.json` to game directory
2. Launch game via MTool → `Translation` tab → `Load Translation File` → Select the JSON
3. Translations will load automatically on subsequent game launches