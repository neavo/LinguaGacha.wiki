## ❓ Can I translate without `AGENT`

Yes. For built-in direct formats, you can run batch translation from the desktop `Workbench` or via CLI without invoking `AGENT`.

### Method 1: Direct Batch Translation in Desktop App

1. Configure and test a model under **`Model management`** in the sidebar
2. Use the startup **`Untitled`** project (or click **`Create project`** in the sidebar), and verify **`Source language`** and **`Target language`**
3. Open **`Workbench`** → **`Files`** in the project, then click **`Add`** or drag the target files/game directory into the list (the untitled project is automatically saved as a formal `.lg` file on import)
4. Click **`Translation`** in the toolbar, select a translation model, click **`Start translation`**, and choose **`Translate directly`** in the dialog
5. Once finished, click **`Export translations`** in the toolbar to generate the output

> 💡 To use terminology, replacement rules, text preservation, custom prompts, or **`MTool optimizer`**, configure rules under **`Quality`**; afterward, review and edit entries manually under **`Workbench`** → **`Proofreading`**.

### Method 2: CLI Mode

Suitable for batch scripts, automation, and headless environments. Run `cli.exe translate` (`--cli translate` on macOS / Linux) to translate and export directly using the **`Model management`** and **`Function settings`** saved in the desktop app. See [CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN) for full options.

### Scope and Limitations

| Category | Formats | Notes |
| :--- | :--- | :--- |
| **Supported directly** | `.txt`, `.md`, `.epub`, subtitles/lyrics (`.srt`, `.vtt`, `.ass`, `.ssa`, `.lrc`), structured `.json`, native game engines (`Godot` / full `RenPy` game / `Tyrano` / `WOLFRPG` / `RPGMAKER`) | Can be imported, translated, and exported entirely without `AGENT`; see [File Format Support](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormatEN) |
| **Requires `AGENT`** | Images/comics, audio/video, `.pdf`, `.xlsx`, `Translator++` (`.trans` / `.tpp`), standalone `.rpy`, non-built-in game engines (such as `Unity`, `Kirikiri`, `YU-RIS`, etc.—see [File Format Support](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormatEN) for the full list), and other assets requiring unpacking or writeback | `Translate directly` is unavailable when these assets are present, and direct export skips them |

- Direct batch translation performs plain batch translation without automatic glossary extraction, automatic proofreading, or complex layout/script fixes; for higher quality or complex formats, `AGENT` is still recommended.

---

## ❓ Can I keep existing translations after a game or file update

Yes. When a game or work updates, choose an update method to carry over completed translations and translate only new or changed entries:

| Method | Best for | Behavior |
| :--- | :--- | :--- |
| **Use `AGENT` (Recommended)** | Single files, full projects, games, comics, audio/video, PDFs, etc. | Inherits translations, reviews changed entries, and keeps old files until you confirm |
| **Replace files** | Updating a few built-in format files | Replaces files in place inside the existing project |
| **`Translation transfer`** | Full project upgrade for built-in formats | Leaves original projects untouched and saves a new project |

### Use `AGENT` (Recommended)

1. Open the existing project and click **`Instructions`** → **`Update files`** in the `AGENT` composer
2. Enter the new file paths or drag the new files/folders into the input box, then send
3. Follow `AGENT`'s prompts to decide whether to remove old files and translate new entries

### Update Manually (Without `AGENT`)

Applies only to built-in formats that support direct batch translation (text, subtitles, `.epub`, structured `.json`, and native game engines):

- **Replace files**: Open the existing project, go to **`Workbench`** → **`Files`**, click **`Add`** or drop the new files, choose **`Replace`** and **`Fill`** when prompted, then translate any remaining unmatched entries
- **Transfer across projects**: Create a new project and add the updated files under **`Workbench`** → **`Files`**; open **`Treasure Box`** → **`Translation transfer`** from the sidebar, set the old project as **`Source project`** and the new one as **`Base project`**, pick **`Fill`** or **`Overwrite`**, click **`Generate new project`**, then open the generated project to translate unmatched entries

### Notes

- Only **completed** translations are inherited; any line whose source text changed is treated as new and must be retranslated or updated by `AGENT` using the old translation as reference
- Replacing files overwrites all entries of the corresponding old files, so back up the `.lg` file first; **`Translation transfer`** does not modify either original project
- For images/comics, audio/video, `.pdf`, `.xlsx`, `Translator++`, or non-built-in game engines that require `AGENT` writeback, use **Use `AGENT`** directly
