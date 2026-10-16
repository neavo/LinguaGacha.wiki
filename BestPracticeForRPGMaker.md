## 前言
- 在阅读进阶教程系列之前，请认真阅读 [[基础教程](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)]，并实际跑通过翻译流程

## 综述
- `LinguaGacha` 原生支持 `RPG Maker XP`、`VX`、`VX Ace`、`MV`、`MZ` 引擎游戏，无需借助 `MTool` 或 `Translator++` 提取文本
- 翻译完成后直接生成游戏文件，覆盖回游戏目录即可得到 `内嵌汉化`，运行游戏时不再需要任何翻译工具
- 配合 `AGENT` 内置的 `rpgmaker` 技能，可以处理控制符、姓名框、选项分支、插件参数等游戏特有的文本

```mermaid
flowchart LR
  A(["准备干净的游戏"]) --> B("选择游戏目录创建工程")
  B --> C("AGENT 提取术语")
  C --> D("AGENT 翻译与审校")
  D --> E("生成译文")
  E --> F(["覆盖到游戏目录"])
```

## 准备游戏
- 请使用干净的游戏本体，已经被 `MTool` 注入过或已经汉化过的游戏不能使用
- 建议先将游戏目录完整复制一份，在副本上操作
- 支持以下形式的游戏，无需手动解包：
  - `MV`、`MZ`：散装 `data` 目录（含 `www/data`），或用 `Enigma Virtual Box` 封装的 `Game.exe`
  - `XP`、`VX`、`VX Ace`：散装 `Data` 目录，或 `.rgssad` `.rgss2a` `.rgss3a` 封装数据

## 创建工程
- 在 `工程主页` - `新建工程` 中选择游戏目录，也可以选择游戏的 `Game.exe`
  - 同一目录内有多个封装入口时，请选择要翻译的那个 `.exe`
- 创建工程时，应用会：
  - 在游戏目录内创建 `backup_lg` 文件夹，保存游戏的原始文件
  - 按需解包封装数据，使游戏可以使用翻译后的数据运行
- 请保留 `backup_lg` 文件夹，它是后续再次导入的原文基准
  - 已经导入过的游戏目录如果新增了原稿文件，请在新的游戏目录中重新建立工程

## 制作术语表
- 在 `AGENT` 中点击 `帮我提取术语`，AGENT 会从角色、地图、物品等数据中提取专有名词
- 也可以参考 [[术语表](https://github.com/neavo/LinguaGacha/wiki/Glossary)] 中的说明手动制作或导入术语表
- 提取完成后建议对角色名称、性别等信息进行复核

## 开始翻译
- 在 `AGENT` 中点击 `帮我翻译全文`，然后点击 `帮我审校译文`
- AGENT 会自动加载 `rpgmaker` 技能，按游戏引擎的规则处理文本：
  - 默认翻译：对话、滚动文字、选项、数据库中的名称与说明、系统用语、地图显示名等
  - 默认跳过：数据库备注 `note`、事件注释、插件参数、脚本中的字符串
- 默认跳过的条目中可能也有玩家可见的文本，例如插件绘制的 UI 文字
  - 可以让 AGENT 检查这些条目：`帮我检查插件参数里有没有需要翻译的界面文本`
  - 也可以在 [[校对](https://github.com/neavo/LinguaGacha/wiki/Proofreading)] 页面筛选 `规则跳过` 状态的条目手动处理
  - 放行这类文本前请确认它不被程序用于比较或查找，否则可能导致游戏异常

## 生成并嵌入译文
- 点击 `生成译文`，译文会保存在 `{工程名}_译文/{游戏目录名}/` 文件夹中
- 将该文件夹内的全部内容复制到游戏目录，覆盖同名文件
- 进入游戏检查是否已完成汉化，是否可以正常运行

## 字体问题
- 部分游戏的默认字体不包含中文字符，翻译后会显示为方块或空白
- 将显示异常的截图拖入 `AGENT` 的输入框，让 AGENT 说明替换字体的方法，具体方法因引擎和插件而异
- 可以使用 [[LGBaseFont](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)] 作为替换字体

## 常见问题
- 如何识别游戏所使用的引擎：
  - 可以参考视频 [[几种游戏引擎的识别（一）](https://www.bilibili.com/video/BV1gx42127SX)]
- 游戏运行是否需要 `LinguaGacha` 或其他翻译工具
  - 不需要，内嵌翻译是直接修改游戏的数据文件的，完成翻译后就不再需要翻译工具了
- 嵌入译文后，游戏不能正常运行了
  - 一般是由于某些被程序使用的文本被翻译导致的，例如条件分支中比较的角色名、插件读取的参数
  - 将报错或异常画面的截图拖入 `AGENT` 的输入框：`游戏报错了，截图在这里，帮我找出导致问题的译文`
  - AGENT 会根据 `rpgmaker` 技能检查名称依赖、条件分支比较、插件参数等程序会使用的文本，并给出修正方案
  - 需要恢复原版时，使用 `backup_lg` 中的文件覆盖游戏目录即可
- 我还在使用 `Translator++` 的旧流程
  - `LinguaGacha` 仍然支持 `Translator++` 项目文件 `.trans`，但对于 `RPG Maker` 游戏推荐使用原生导入

## 同系列教程
- [高质量翻译 WOLF 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLF)
- [高质量翻译 RenPy 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPy)
- [高质量翻译 RPGMaker 系列引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker)
