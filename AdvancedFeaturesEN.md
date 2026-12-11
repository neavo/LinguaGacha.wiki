## 🌐 App Proxy (`LG_PROXY`)

`LinguaGacha` follows the system proxy by default. To route only `LinguaGacha` through a dedicated proxy without changing system settings, set the `LG_PROXY` environment variable:

| Condition | Network Behavior |
| :--- | :--- |
| `LG_PROXY` not set | Follows the system proxy |
| `LG_PROXY` set | Routes model requests, `AGENT` network access, app updates, and downloads through this proxy |
| Localhost addresses (e.g. local models) | Always connects directly, bypassing the proxy |

> 💡 Both the desktop app and [CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN) read `LG_PROXY`.

### How to Set It

**Windows (Persistent)**

Run in `PowerShell` (replace with your proxy address), then fully quit and relaunch the app:

```powershell
[Environment]::SetEnvironmentVariable('LG_PROXY', 'http://127.0.0.1:7890', 'User')
```

Remove it and relaunch:

```powershell
[Environment]::SetEnvironmentVariable('LG_PROXY', $null, 'User')
```

One-time launch only:

```powershell
$env:LG_PROXY = 'http://127.0.0.1:7890'
& 'C:\Apps\LinguaGacha\app.exe'
```

**macOS / Linux**

Prefix the launch command with `LG_PROXY`:

```bash
LG_PROXY='http://127.0.0.1:7890' /Applications/LinguaGacha.app/Contents/MacOS/LinguaGacha
LG_PROXY='socks5://127.0.0.1:1080' ./LinguaGacha.AppImage
```

### Supported Formats & Notes

| Proxy Type | Example | Default Port If Omitted |
| :--- | :--- | :---: |
| HTTP | `http://127.0.0.1:7890` | `80` |
| HTTPS | `https://proxy.example.com:8443` | `443` |
| SOCKS5 | `socks5://127.0.0.1:1080` | `1080` |

- Specify a single proxy (`scheme://host:port`); wrap IPv6 addresses in brackets (e.g. `http://[::1]:7890`); authenticated proxies (`user:pass@`) are not supported
- You must **fully quit and restart** the app for changes to take effect
- If the proxy is unreachable, requests fail rather than falling back to a direct connection; malformed proxy strings cause startup to report an error

---

## 📥 Minimize to Tray & Background Alerts

- **Windows & macOS** enable a persistent system tray icon by default: clicking the close button opens a confirmation dialog where you can choose **`Minimize`** (keep background projects running in the tray) or **`Quit`**
- Right-click the tray icon to open or quit; on Windows, click the tray icon or balloon notification to restore the window
- Whenever any open project (including background projects) pauses for confirmation, finishes, or errors while the window is unfocused or hidden, the app sends desktop alerts and an attention sound

---

## 🧰 Treasure Box (Standalone Tools)

**`Treasure Box`** in the left sidebar provides two standalone utilities that work without opening a project:

| Tool | Purpose & Usage |
| :--- | :--- |
| **`Translation transfer`** | Useful when a game or book updates: copies completed translations from an older `.lg` (**`Source project`**) into a newer `.lg` (**`Base project`**). Choose **`Fill`** (keep existing translations in the base project on conflicts) or **`Overwrite`** (prefer the source project), then click **`Generate new project`**—neither original `.lg` file is modified |
| **`Change game font`** | Replaces in-game fonts to fix missing glyphs or squares for **`Godot` · `RenPy` · `Tyrano` · `WOLFRPG` · `RPGMAKER MV/MZ`**; drop the game folder (or `.exe`) and a `.ttf` font file to apply (back up the game directory first) |

---

## 🔄 Windows Auto-Update & Preserved Data

- On startup, the app checks for updates, picks a faster download source automatically, and supports resumable downloads with integrity verification
- If you dismiss an update prompt, reopen it anytime from **`Download new version …!`** at the bottom of the left sidebar
- Clicking **`Restart and update`** replaces the app binaries in place while preserving **`userdata/`** (settings, presets, and workspace dependencies) and **`log/`** across versions
- On macOS, Linux, or read-only install directories, the update action opens the GitHub Release page for manual download
