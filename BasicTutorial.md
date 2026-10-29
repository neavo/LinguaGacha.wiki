## 🎯 你将完成

用 AI 把一份文本完整翻译一遍。第一次配置大约需要十分钟。

```mermaid
flowchart LR
  A(["下载应用"]) --> B("设置模型")
  B --> C("创建工程")
  C --> D("AGENT 翻译")
  D --> E(["生成译文"])
```

## 🧭 先选对教程

| 要翻译的是 | 看这里 |
|:---|:---|
| 字幕、电子书、PDF、Markdown、导出的游戏文本 | 继续往下看 👇 |
| Godot 游戏 | [[高质量翻译 Godot 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodot)] |
| RenPy 游戏 | [[高质量翻译 RenPy 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPy)] |
| Tyrano 游戏 | [[高质量翻译 Tyrano 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyrano)] |
| WOLFRPG 游戏 | [[高质量翻译 WOLFRPG 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPG)] |
| RPGMAKER 游戏 | [[高质量翻译 RPGMAKER 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker)] |

## 🧰 开始前

- 一个 AI 模型的接口密钥，新手推荐 [[DeepSeek](https://github.com/neavo/LinguaGacha/wiki/DeepSeek)]
- 要翻译的文件，支持的格式见 [[文件格式支持](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormat)]

## 🚀 步骤

### 1. 下载并启动应用

在 [[发布页](https://github.com/neavo/LinguaGacha/releases)] 下载对应系统的版本：

| 系统 | 下载 | 启动 |
|:---|:---|:---|
| Windows | `*_Windows_x64.zip` 或 `*_Windows_arm64.zip` | 解压后双击 `app.exe` |
| macOS | `*.dmg` | 拖到 `应用程序` 文件夹后双击 |
| Linux | `*.AppImage` | 执行 `chmod +x LinguaGacha*.AppImage` 后运行 |

> 🍎 macOS 首次启动前，先在终端执行：

```bash
sudo xattr -rd com.apple.quarantine /Applications/LinguaGacha.app
```

### 2. 设置模型

1. 打开 `模型管理`
2. 选择一个预设模型，例如 `DeepSeek`
3. 在 `基础设置` 中填入 `接口密钥`
4. 点击 `测试`

> ✅ 完成后：测试结果显示成功。这一步以后不用再做

### 3. 创建工程

1. 打开 `工程主页`
2. 把要翻译的文件或文件夹拖进 `新建工程`
3. 点击 `创建工程`
4. 在弹出的 `工程语言` 中确认 `原文语言` 和 `译文语言`，默认是日文翻译到中文
5. 选择 `.lg` 工程文件的保存位置

> ✅ 完成后：应用自动打开工程，`工作台` 中列出了文件
>
> 💡 `.lg` 文件保存了原文、译文和所有规则，之后不再需要源文件
>
> 💡 创建后还想改语言或保存位置，见 [[功能设置](https://github.com/neavo/LinguaGacha/wiki/Settings)]

### 4. 让 AGENT 翻译

1. 打开 `AGENT`
2. 在底部操作栏选择 `AGENT 模型`
3. 依次点击三条预设指令：

| 顺序 | 指令 | 作用 |
|:---:|:---|:---|
| ① | `帮我提取术语` | 统一人名、地名的译法，推荐 |
| ② | `帮我翻译全文` | 翻译所有文本 |
| ③ | `帮我审校译文` | 检查并修正错误，推荐 |

> 💡 AGENT 写入数据前会请求批准。嫌麻烦的话，可以在底部操作栏切换为 `自动批准`

### 5. 生成译文

1. 点击 `生成译文`
2. 到 `.lg` 文件所在的文件夹查看结果：

| 文件夹 | 内容 |
|:---|:---|
| `{工程名}_译文` | 译文文件 |
| `{工程名}_译文_双语对照` | 字幕和电子书的双语对照版 |

> ✅ 完成后：打开译文文件，确认内容已经翻译
>
> 💡 导出的游戏文本还需要用原来的导出工具导回游戏

## 🔧 遇到问题

截图丢给 AGENT，并简单描述问题：

```text
这段文字没有翻译，截图在这里，帮我找到并翻译它
```

## 📚 接下来

- 人工检查译文：[[校对](https://github.com/neavo/LinguaGacha/wiki/Proofreading)]
- 了解 AGENT 的更多用法：[[AGENT](https://github.com/neavo/LinguaGacha/wiki/Agent)]
- 不用 AGENT 也能翻译：在 `工作台` 点击 `翻译` - `开始翻译`，质量依赖手动维护的 [[术语表](https://github.com/neavo/LinguaGacha/wiki/Glossary)] 等规则
