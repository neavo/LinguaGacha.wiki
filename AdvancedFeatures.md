# 高级功能

## 应用代理

- 通过环境变量 `LG_PROXY` 为 LinguaGacha 指定一个代理，模型请求、AGENT 联网和应用内网页都会经过它
- 未设置 `LG_PROXY` 时，应用沿用系统代理设置
- 图形界面和 [命令行模式](CLIMode) 都会读取 `LG_PROXY`，修改后需要重新启动应用

### 代理地址格式

| 写法 | 示例 |
| :--- | :--- |
| HTTP 代理 | `http://127.0.0.1:7890` |
| HTTPS 代理 | `https://proxy.example.com:8443` |
| SOCKS5 代理 | `socks5://127.0.0.1:1080` |
| IPv6 地址 | `http://[::1]:7890` |

- 只能填写一个代理地址，由协议、主机和可选端口组成，结尾可以带 `/`
- 省略端口时，`http://`、`https://`、`socks5://` 分别使用 `80`、`443`、`1080`
- 不支持用户名、密码、路径和查询参数
- 地址格式无效时，图形界面会提示 `LinguaGacha 启动失败` 并退出，命令行模式会报错退出

### 行为说明

- `localhost`、`127.0.0.0/8` 与 `[::1]` 等本机地址始终直连，本地模型不受代理影响
- 代理无法连接时，请求会直接失败，不会自动改为直连

### 设置方法

应用只读取启动时继承到的环境变量。

#### Windows

为当前用户长期设置，之后从资源管理器或快捷方式启动均会生效：

```powershell
[Environment]::SetEnvironmentVariable('LG_PROXY', 'http://127.0.0.1:7890', 'User')
```

取消长期设置：

```powershell
[Environment]::SetEnvironmentVariable('LG_PROXY', $null, 'User')
```

只对单次启动生效时，在 PowerShell 中设置后从同一终端启动：

```powershell
$env:LG_PROXY = 'http://127.0.0.1:7890'
& 'C:\Apps\LinguaGacha\app.exe'
```

#### macOS / Linux

从终端为单次启动设置：

```bash
LG_PROXY='http://127.0.0.1:7890' /Applications/LinguaGacha.app/Contents/MacOS/LinguaGacha
LG_PROXY='socks5://127.0.0.1:1080' ./LinguaGacha.AppImage
```
