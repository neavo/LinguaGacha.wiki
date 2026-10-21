# Advanced Features

## Application Proxy

- Set the `LG_PROXY` environment variable to give LinguaGacha one proxy. Model requests, AGENT network access, and in-app web pages all go through it
- Without `LG_PROXY`, the app follows the system proxy settings
- Both the GUI and [CLI Mode](CLIModeEN) read `LG_PROXY`. Restart the app after changing it

### Proxy Address Format

| Type | Example |
| :--- | :--- |
| HTTP proxy | `http://127.0.0.1:7890` |
| HTTPS proxy | `https://proxy.example.com:8443` |
| SOCKS5 proxy | `socks5://127.0.0.1:1080` |
| IPv6 address | `http://[::1]:7890` |

- Use exactly one proxy address made of a scheme, a host, and an optional port. A trailing `/` is allowed
- Without a port, `http://`, `https://`, and `socks5://` use `80`, `443`, and `1080`
- Usernames, passwords, paths, and query strings are not supported
- With an invalid address, the GUI shows `LinguaGacha 启动失败` and exits, and the CLI exits with an error

### Behavior

- Loopback addresses such as `localhost`, `127.0.0.0/8`, and `[::1]` always connect directly, so local models are not affected by the proxy
- When the proxy cannot be reached, requests fail instead of silently falling back to a direct connection

### Setup

The app only reads the environment variables it inherits at startup.

#### Windows

Set it for the current user. Apps started from File Explorer or shortcuts pick it up afterwards:

```powershell
[Environment]::SetEnvironmentVariable('LG_PROXY', 'http://127.0.0.1:7890', 'User')
```

Remove the user setting:

```powershell
[Environment]::SetEnvironmentVariable('LG_PROXY', $null, 'User')
```

For a single launch, set it in PowerShell and start the app from the same terminal:

```powershell
$env:LG_PROXY = 'http://127.0.0.1:7890'
& 'C:\Apps\LinguaGacha\app.exe'
```

#### macOS / Linux

Set it for a single launch from a terminal:

```bash
LG_PROXY='http://127.0.0.1:7890' /Applications/LinguaGacha.app/Contents/MacOS/LinguaGacha
LG_PROXY='socks5://127.0.0.1:1080' ./LinguaGacha.AppImage
```
