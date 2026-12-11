## ❓ Can I translate without `AGENT`

For built-in direct-read/direct-write formats, you can run batch translation from the desktop `Workbench` or via CLI without invoking `AGENT`.

### Method 1: Direct Batch Translation in Desktop App

1. Configure and test a model under **`Model management`** in the sidebar
2. Use the startup **`Untitled`** project (or click **`Create project`** next to **`Projects`** in the sidebar), and confirm **`Source language`** and **`Target language`**
3. Open **`Workbench`** → **`Files`** in the project, then click **`Add`** or drag the target files/game directory into the list (the untitled project is automatically saved as a formal `.lg` file on import)
4. Click **`Translation`** in the toolbar, select a translation model from the menu, click **`Start translation`**, and choose **`Translate directly`** in the dialog
5. Once finished, click **`Export translations`** in the toolbar to generate the output

> 💡 To manage terminology, replacement rules, text preservation, custom style, or **`MTool optimizer`**, configure rules under **`Quality`**; afterward, review and edit entries manually under **`Workbench`** → **`Proofreading`**.

### Method 2: CLI Mode

Suitable for batch scripts, automation, and headless environments. Run `cli.exe translate` (`--cli translate` on macOS / Linux) to translate and export directly using the **`Model management`** and **`Function settings`** saved in the desktop app. See [CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN) for full options.

### Scope and Limitations

| Category | Formats | Notes |
| :--- | :--- | :--- |
| **Supported directly** | `.txt`, `.md`, `.epub`, subtitles/lyrics (`.srt`, `.vtt`, `.ass`, `.ssa`, `.lrc`), structured `.json`, native game engines (`Godot` / full `RenPy` game / `Tyrano` / `WOLFRPG` / `RPGMAKER`) | Can be imported, translated, and exported entirely without `AGENT`; see [Supported File Formats](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormatEN) |
| **Requires `AGENT`** | Images/comics, audio/video, `.pdf`, `.xlsx`, `Translator++` (`.trans` / `.tpp`), standalone `.rpy`, `Unity` / `Kirikiri` / `Bakin` / `SRPG Studio` / `LiveMaker` / `Escude` / `RealLive`, and other assets requiring extraction or writeback | `Translate directly` is unavailable when these assets are present, and direct export skips them |

- Direct batch translation performs plain batch translation without automatic glossary extraction, automatic proofreading, or complex layout/script fixes; for higher quality or complex formats, `AGENT` is still recommended

<br>
<br>

---

<br>
<br>

## ❓ Can I keep existing translations after a game or file update

After a game or work updates, choose an update method to keep existing translations and translate only new or changed entries:

| Method | Best for | Behavior |
| :--- | :--- | :--- |
| Use `AGENT` (Recommended) | Single files, full projects, games, comics, audio/video, PDFs, etc. | Inherits translations, reviews changed entries, and keeps old files until you confirm |
| Replace files | Updating a few built-in format files | Replaces files in place inside the existing project |
| **`Translation transfer`** | Full project upgrade for built-in formats | Leaves original projects untouched and saves a new project |

### Use `AGENT` (Recommended)

1. Open the existing project and click **`Instructions`** → **`Update files`** in the `AGENT` input bar
2. Enter the new file paths or drag the new files/folders into the input box, then send
3. Follow `AGENT`'s prompts to decide whether to delete old files and translate new entries

### Update Manually (Without `AGENT`)

Applies only to built-in formats that support direct batch translation (text, subtitles, `.epub`, structured `.json`, and native game engines):

- **Replace files**: Open the existing project, go to **`Workbench`** → **`Files`**, click **`Add`** or drop the new files, choose **`Replace`** and **`Fill`** when prompted, then translate any remaining unmatched entries
- **Transfer across projects**: Create a new project and add the updated files under **`Workbench`** → **`Files`**; open **`Treasure Box`** → **`Translation transfer`** from the sidebar, set the old project as **`Source project`** and the new one as **`Base project`**, pick **`Fill`** or **`Overwrite`**, click **`Generate new project`**, then open the generated project to translate unmatched entries

### Notes

- Only **completed** translations are inherited; any line whose source text changed is treated as new and must be retranslated or updated by `AGENT` using the old translation as reference
- Replacing files overwrites all entries of the corresponding old files, so back up the `.lg` file first; **`Translation transfer`** does not modify either original project
- For images/comics, audio/video, `.pdf`, `.xlsx`, `Translator++`, or non-built-in game engines that require `AGENT` writeback, use **Use `AGENT`** directly

<br>
<br>

---

<br>
<br>

## ❓ Why wasn't a `Translated_Bilingual` folder created after export

The app now creates `{project name}_Translated_Bilingual` **only when bilingual deliverables exist**, instead of leaving behind an empty folder:

- **Produces bilingual outputs**: Standalone reading `.txt` (novels, articles, e-books), `.epub`, subtitles/lyrics (`.srt`, `.vtt`, `.ass`, `.ssa`, `.lrc`), side-by-side comic renders, bilingual `.ass`, and audio-only bilingual `.mp4`
- **Translated-only outputs**: Game projects, non-reading `.txt` files bundled with games (such as `README`, manuals, or changelogs), `.md`, `.json`, `.pdf`, `.xlsx`, and `Translator++` projects

<br>
<br>

---

<br>
<br>

## ❓ Why weren't images, CGs, or voice clips inside a game folder translated

By default, `AGENT` excludes images, UI textures, CGs, voice files, and cutscenes inside game folders or archives from game translation projects to avoid breaking resource packaging or adding unnecessary processing overhead.

If you do want specific in-game images or media translated, **specify the exact file paths or scope** in your conversation with `AGENT`.
