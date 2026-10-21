## 🌐 应用代理

### 这是什么

LinguaGacha 默认跟随系统代理。如果只想让 LinguaGacha 使用某个代理，又不想改动系统设置，可以用环境变量 `LG_PROXY` 单独指定。

| 情况 | 网络怎么走 |
|:---|:---|
| 没有设置 `LG_PROXY` | 跟随系统代理 |
| 设置了 `LG_PROXY` | 模型请求、AGENT 联网、应用内网页都走这个代理 |
| 访问本机地址，例如本地模型 | 始终直连，不受代理影响 |

> 💡 图形界面和 [[命令行模式](https://github.com/neavo/LinguaGacha/wiki/CLIMode)] 都会读取 `LG_PROXY`

### 怎么设置

**Windows**

1. 打开 `PowerShell`
2. 运行下面的命令，把地址换成你的代理地址：

```powershell
[Environment]::SetEnvironmentVariable('LG_PROXY', 'http://127.0.0.1:7890', 'User')
```

3. 完全退出 LinguaGacha，再重新打开

> ✅ 完成后：以后从桌面、开始菜单或资源管理器打开 LinguaGacha，都会使用这个代理

不想再使用时，运行下面的命令，然后重新打开应用：

```powershell
[Environment]::SetEnvironmentVariable('LG_PROXY', $null, 'User')
```

只想临时用一次，可以在 `PowerShell` 中设置后，从同一个窗口启动应用：

```powershell
$env:LG_PROXY = 'http://127.0.0.1:7890'
& 'C:\Apps\LinguaGacha\app.exe'
```

> 💡 把 `C:\Apps\LinguaGacha` 换成你解压应用的目录

**macOS / Linux**

在终端中启动应用时，在命令前加上 `LG_PROXY`：

```bash
LG_PROXY='http://127.0.0.1:7890' /Applications/LinguaGacha.app/Contents/MacOS/LinguaGacha
```

```bash
LG_PROXY='socks5://127.0.0.1:1080' ./LinguaGacha.AppImage
```

### 代理地址怎么写

| 代理类型 | 示例 |
|:---|:---|
| HTTP | `http://127.0.0.1:7890` |
| SOCKS5 | `socks5://127.0.0.1:1080` |
| HTTPS | `https://proxy.example.com:8443` |

> 💡 使用本机的代理软件时，在它的设置里找到 `HTTP 端口` 或 `SOCKS 端口`，按上面的格式填写即可

- 只填一个代理，格式是 `协议://地址:端口`，不要带其他内容
- 不写端口时，`http` `https` `socks5` 分别使用 `80` `443` `1080`
- IPv6 地址要加方括号，例如 `http://[::1]:7890`
- 不支持需要用户名和密码的代理

### 📌 你需要知道的

- 修改或取消设置后，要完全退出并重新打开应用才会生效
- 代理连不上时，请求会直接失败，不会自动改成直连。遇到网络错误时，先确认代理软件正在运行
- 地址写错时，应用会提示 `LinguaGacha 启动失败` 并说明原因，命令行模式会报错退出。改正地址或取消设置后重新打开即可
