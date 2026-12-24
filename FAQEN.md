## ❓ Can I translate without `AGENT`

Yes. For built-in direct formats, you can run **`Translate directly`** from **`Workbench`** in the desktop app without invoking `AGENT`.

> 💡 If you are looking for headless or scripted batch automation, [CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN) runs an **unattended `AGENT`** directly—handling both built-in direct formats and all `AGENT`-handled formats.

### Direct Batch Translation in Desktop `Workbench`

1. Configure and test a model under **`Model management`** in the left sidebar
2. Open the startup **`Untitled`** project (or click **`Create project`** in the sidebar) and verify **`Source language`** and **`Target language`**
3. Go to **`Workbench`** → **`Files`**, then click **`Add`** or drag your files / game folder into the table (importing promotes an untitled project to a `.lg` file automatically)
4. Click **`Translation`** in the toolbar, pick your translation model, click **`Start translation`**, and choose **`Translate directly`**
5. Once finished, click **`Export translations`** in the toolbar

- Configure terminology, replacements, text preservation, custom prompts, or **`MTool optimizer`** under **`Quality`**, and inspect lines under **`Workbench`** → **`Proofreading`**.
- Direct batch translation does not extract terminology automatically, run automated review, or repair layout/script issues—use `AGENT` whenever higher quality or complex formats are involved.

### Format & Entry Point Matrix

| Category | Formats | Available Entry Points |
| :--- | :--- | :--- |
| **Built-in direct formats** | `.txt`, `.md`, `.epub`, subtitles & lyrics (`.srt`, `.vtt`, `.ass`, `.ssa`, `.lrc`), structured `.json`, native game engines (`Godot` / full `RenPy` game / `Tyrano` / `WOLFRPG` / `RPGMAKER`) | Desktop `AGENT` · [CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN) · **Direct `Workbench` translation** |
| **`AGENT`-handled formats** | Images & comics, audio & video, `.pdf`, `.xlsx`, `Translator++` (`.trans` / `.tpp`), standalone `.rpy`, additional game engines (`Unity`, `Kirikiri`, `YU-RIS`, etc.—see [File Format Support](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormatEN)), and custom archives | Desktop `AGENT` · [CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN) (`Translate directly` is disabled and direct Workbench export skips them) |

---

## ❓ Can I keep existing translations after a game or file update

Yes. When a work or game releases a new version, carry over completed translations and translate only new or modified lines using one of these methods:

| Method | Scope | Behavior |
| :--- | :--- | :--- |
| **Use `AGENT` (Recommended)** | Single files, full projects, all games, comics, audio/video, `PDF`s, etc. | Inherits completed lines, checks changed entries, and keeps old files until confirmed |
| **Replace files** | Updating a few built-in direct files | Replaces matching files in place inside the current project |
| **`Translation transfer`** | Full project upgrade for built-in direct formats | Leaves both original projects untouched and writes a merged `.lg` project |

### Use `AGENT` (Recommended)

1. Open the original project and click **`Instructions`** → **`Update files`** in the `AGENT` composer
2. Enter the updated path or drag the new files / folder into the composer and send
3. Confirm old-file cleanup and translation of newly added lines when prompted

### Manual Update (Without `AGENT`, Built-In Direct Formats Only)

- **Replace files**: Open the original project → **`Workbench`** → **`Files`**, click **`Add`** or drop the updated files, pick **`Replace`** and **`Fill`**, then translate remaining unmatched entries (back up your `.lg` file first, as old entries for replaced files are overwritten)
- **Transfer across projects**: Create a new project and add the updated files under **`Workbench`** → **`Files`**; open **`Treasure Box`** → **`Translation transfer`** in the sidebar, set the old `.lg` as **`Source project`** and the new `.lg` as **`Base project`**, choose **`Fill`** or **`Overwrite`**, click **`Generate new project`**, and open the generated project to translate new lines

### Notes

- Only **completed** translations are inherited; lines whose source text changed are treated as new and need retranslation or `AGENT` revision against the previous wording
- Comics/images, audio/video, `.pdf`, `.xlsx`, `Translator++`, and additional game engines require `AGENT` writeback—always update them via **`Update files`** in `AGENT`
