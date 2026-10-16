## 前言
- 在阅读进阶教程系列之前，请认真阅读 [[基础教程](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)]，并实际跑通过翻译流程

## 综述
- 使用 [[MTool](https://mtool.app)] 导出文本是最简单的游戏汉化方式
- 但是 [[MTool](https://mtool.app)] 在导出文本时，会把语句切分成若干子句或短语，比如：
```json
{
    "名前も姿ももう知られちゃってる……。\nうう、恥ずかしい……。": "……",
    "名前も姿ももう知られちゃってる……。": "……",
    "うう、恥ずかしい……。": "……",
}
```
- 如果直接翻译这些断头短句，因为主语等语素缺失，往往会得到错误的结果，翻译质量较低
- 本教程将介绍另外一种可以取得更好的翻译质量，并且不需要依赖于 `MTool` 运行游戏的 `内嵌汉化` 方法

## 下载翻译器
- 从 [[发布页]](https://github.com/neavo/LinguaGacha/releases) 下载最新版本的 `LinguaGacha`，并参考 [[基础教程](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)] 中的介绍进行设置

## 判断引擎版本
- 右击 `Game.exe` 或者 `GamePro.exe`，选 `属性`，切换到 `详细信息` 选项卡，观察 `文件版本`
- 引擎版本 >= 3.595 的游戏暂不支持

## 数据解包
- 请注意使用干净的游戏本体，已经被 `MTool` 注入过的游戏本体是不能使用的
- 如果游戏文件夹（含子文件夹）内有 `.wolf` 后缀的文件，则需要先解包数据，如果没有可以跳过此步骤
- 从 [[WOLF 工具集](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)] 下载 `WolfDec.zip` `UberWolf.zip` 并解压到游戏目录
  - 首先，打开 `UberWolf.exe`，将 `.wolf` 文件拖到上方按钮上，如果解包成功，将生成包含很多小文件的同名文件夹
  - 如果失败，则将 `.wolf` 文件拖到 `WolfDec.exe` 的图标上，一般即可解包成功
  - 可一次性选中多个 `.wolf` 一起拖拽和解包
  - 如果两种方法都解包失败，请自行摸索其他方法，本教程暂不详述
- 解包完成后，将这些 `.wolf` 都删除或者移动到其他目录
- 确保游戏文件夹（含子文件夹）内的不包含任何 `.wolf` 文件

## 升级引擎
- 从 [[WOLF 工具集](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)] 下载 `WOLF_RPG_Editor.zip` 并解压到游戏目录
  - 如有同名文件则覆盖，后续使用 `GamePro.exe` 启动游戏
- 打开 `EditorPro.exe`
  - 如果弹出窗口提示需要转换编码（如下图），点击左下按钮
  - 没有弹出窗口则直接关闭编辑器即可
  - 转换完毕后，请将自动生成的备份文件夹 "Backup_Before_Ver3" 等删除或者移走

![01 (1)](https://github.com/user-attachments/assets/fb614ca4-eaac-42ba-89a4-f8f3957555bc)

## 提取文本
- 从 [[Translator++](https://github.com/neavo/LinguaGachaAssets/releases/tag/Translator%2B%2B)] 下载 `Translator++.7z` 并解压到任意目录
- 双击 `Translator++.exe` 运行应用
- 在开始界面中，选择 `创建新的工程` - `Wolf RPG`，选择 `WolfTL`，定位到要翻译的游戏目录，点击 `Create Project`
- 根据游戏内容多少，需要消耗一定时间来读取游戏内容，进度条读完后，点击 `关闭` 按钮
- 按快捷键 `Ctrl + S` 或点击界面左上角的保留按钮，给项目文件取一个名字，在此我们假设你的项目文件叫 `TPP.trans`

## 制作术语表
- 在 `AGENT` 中点击 `帮我提取术语`，或参考 [[术语表](https://github.com/neavo/LinguaGacha/wiki/Glossary)] 中的说明手动制作并导入术语表

## 开始翻译
- 在 `工程主页` 选择 `TPP.trans` 创建工程
- 在 `AGENT` 中依次点击 `帮我翻译全文`、`帮我审校译文`
- `T++` 中打上 `红色 red` `蓝色 blue` 标签的条目，以及翻译器自动识别为无需翻译的条目，默认不会被翻译，其中可能混有玩家可见的文本，嵌入后如果发现未翻译的文本，按下方 `遇到问题` 处理即可
- 完成后点击 `生成译文`，翻译后的 `TPP.trans` 将保存在 `{工程名}_译文` 文件夹中

## 嵌入文本
- 使用 `T++` 打开翻译后的 `TPP.trans`
- 点击左上方工具栏上的 `导出工程` 按钮，选择 `导出到文件夹`，定位到游戏根目录
- 点击 `导出文件` 按钮，等待进度条读完即可

## 修改字体
- 打开 `EditorPro.exe`，`ゲーム設定` - `ゲーム基本設定を開く`，在右上角 `使用フォント` 区域的四个输入栏中都输入 `宋体`，也可以：
  - 从 [[WOLF 工具集](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)] 下载 `LGBaseFont.zip`
  - 然后将 `LGBaseFont.ttf` 解压到游戏根目录，并设置字体为 `LGBaseFont` 来获取更好的显示效果
- 点击确定，会提示游戏信息已保存
- 进入游戏检查是否已完成汉化，是否可以正常运行

## 遇到问题
- 在游戏中发现任何问题，例如未翻译的文本、报错、乱码或方块、文字显示错位，都可以截图交给 AGENT 处理：
  - 将截图拖入 `AGENT` 的输入框，并简单描述问题
  - `这段界面文字没有翻译，截图在这里，帮我找到并翻译它`
  - `游戏报错了，截图在这里，帮我找出可能导致问题的译文`
  - `游戏里的文字显示成了方块，截图在这里，帮我看看怎么处理`
- AGENT 修正后，重新 `生成译文`，并按 `嵌入文本` 的步骤重新导出到游戏目录
- 补充说明：
  - 文字显示成方块或空白，一般是字体不支持中文，请参考上方的 `修改字体`
  - 游戏无法运行时，一般是某些被程序使用的文本被翻译了，将这些条目的译文改回原文即可

## 常见问题
- 如何识别游戏所使用的引擎：
  - 截一张游戏文件夹的截图交给 AGENT：`这是游戏目录，帮我判断是什么引擎，应该看哪个教程`
- 游戏运行是否需要 `LinguaGacha` 或其他翻译工具
  - 不需要，内嵌翻译是直接修改游戏的原始文件的，完成翻译后就不再需要翻译工具了

## 同系列教程
- [高质量翻译 WOLF 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLF)
- [高质量翻译 RenPy 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPy)
- [高质量翻译 RPGMaker 系列引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker)