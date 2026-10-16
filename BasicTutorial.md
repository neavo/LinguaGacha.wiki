## 综述
- 本教程预计耗时：十分钟左右，默认您对电脑基本操作比较熟悉
- 基础教程旨在帮助用户最快地跑通 AI 翻译的流程，体验自助汉化的乐趣
- 推荐流程是让 `AGENT` 依次完成 `术语提取`、`全文翻译`、`自动审校`，然后生成译文

```mermaid
flowchart LR
  A(["下载应用"]) --> B("设置模型")
  B --> C("创建工程")
  C --> D("AGENT 提取术语")
  D --> E("AGENT 翻译全文")
  E --> F("AGENT 审校译文")
  F --> G(["生成译文"])
```

## 下载应用
- 从 [[发布页](https://github.com/neavo/LinguaGacha/releases)] 下载最新版本的 `LinguaGacha`
  - Windows：根据 CPU 类型下载 `*_Windows_x64.zip` 或 `*_Windows_arm64.zip`，解压后双击 `app.exe` 启动
  - macOS：下载 `*.dmg` 并拖到应用程序文件夹，首次启动前在终端执行 `sudo xattr -rd com.apple.quarantine /Applications/LinguaGacha.app`
  - Linux：下载 `*.AppImage`，执行 `chmod +x LinguaGacha*.AppImage` 后运行

## 设置模型
- 打开 `模型管理` 页面，选择一个预设模型并填入 `接口密钥`
  - 新手推荐 `DeepSeek`，速度快，效果好，无显卡要求，设置方法见 [[DeepSeek](https://github.com/neavo/LinguaGacha/wiki/DeepSeek)]
  - 其他模型的设置方法见 [[模型管理](https://github.com/neavo/LinguaGacha/wiki/ModelManagement)]
- 点击 `测试` 确认接口可用
- 以上步骤只需要设置一次

## 准备文本
- `字幕`、`电子书`、`Markdown 文档` 一般不需要预处理，直接使用即可
- `RPG Maker` 游戏（XP、VX、VX Ace、MV、MZ）可以直接选择游戏目录，详见 [[RPGMaker 最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker)]
- 其他游戏需要先用对应工具导出文本，例如 [[MTool](https://mtool.app)]、[[SExtractor](https://github.com/satan53x/SExtractor)]、[[Translator++](https://dreamsavior.net/translator-plusplus)]
- 全部支持的格式见 [[文件格式支持](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormat)]

## 创建工程
- 打开 `工程主页`，在 `新建工程` 区域点击或拖入要翻译的文件或文件夹
- 选择工程文件（`.lg`）的保存位置，点击 `创建工程`
  - 保存位置的默认行为可以在 `基础设置` - `工程文件保存位置` 中修改
- 工程创建完成后即不再需要源文件，所有原文、译文与规则都保存在 `.lg` 文件中
- 以后可以在 `工程主页` 的 `打开工程` 区域继续之前的工作

## 设置语言
- 打开 `基础设置` 页面，设置 `原文语言` 与 `译文语言`，默认为从 `日文` 翻译到 `中文`

## 使用 AGENT 翻译
- 打开 `AGENT` 页面，在底部操作栏选择 `AGENT 模型`
- 依次点击界面上的预设指令，或直接用自然语言描述任务：
  - `帮我提取术语`　`👈👈 可选但推荐，对质量很重要`
  - `帮我翻译全文`
  - `帮我审校译文`　`👈👈 可选但推荐，对质量很重要`
- AGENT 在写入工程数据前会请求批准，你可以逐次确认，也可以切换为 `自动批准`
- 更多用法见 [[AGENT](https://github.com/neavo/LinguaGacha/wiki/Agent)]

> 不想使用 AGENT 时，也可以在 `工作台` 页面点击 `翻译` - `开始翻译` 直接批量翻译，此时翻译质量依赖于你手动维护的 [[术语表](https://github.com/neavo/LinguaGacha/wiki/Glossary)] 等规则

## 生成译文
- 点击 `AGENT` 底部操作栏或 `工作台` 上的 `生成译文` 按钮
  - 如果仍有校对警告，应用会提示先使用 AGENT 自动审校，你也可以选择继续生成
- 译文保存在工程文件（`.lg`）所在的目录下：
  - `{工程名}_译文`：译文文件
  - `{工程名}_译文_双语对照`：字幕与电子书的双语对照文件
  - 如果目录已存在，会自动添加时间戳后缀，避免覆盖之前的结果
- 游戏文本需要用提取时的工具重新导入游戏，例如：
  - `MTool`：将译文 `ManualTransFile.json` 复制到游戏目录，在 `MTool` 的 `翻译` 标签页点击 `加载翻译文件`
  - `RPG Maker`：将输出目录中的游戏文件覆盖到游戏目录，详见 [[RPGMaker 最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker)]

## 下一步
- 想要人工检查和修改译文，请看 [[校对](https://github.com/neavo/LinguaGacha/wiki/Proofreading)]
- 想要进一步提升质量，请看 [[术语表](https://github.com/neavo/LinguaGacha/wiki/Glossary)]、[[文本保护](https://github.com/neavo/LinguaGacha/wiki/TextPreserve)]、[[文本替换](https://github.com/neavo/LinguaGacha/wiki/Replacement)]
