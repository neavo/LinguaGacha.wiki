## 前言
- 在阅读进阶教程系列之前，请认真阅读 [[基础教程](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)]，并实际跑通过翻译流程

## 综述
- 在[[基础教程](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)]中，我们介绍了使用 [[MTool](https://mtool.app/?lang=chs)] 进行傻瓜式游戏汉化的流程
- 但是 `MTool` 在导出文本时，会把语句切分成若干子句或短语，比如：
```json
{
    "名前も姿ももう知られちゃってる……。\nうう、恥ずかしい……。": "……",
    "名前も姿ももう知られちゃってる……。": "……",
    "うう、恥ずかしい……。": "……",
}
```
- 如果直接翻译这些断头短句，因为主语等语素缺失，往往会得到错误的结果，翻译质量较低
- 本教程将介绍另外一种可以取得更好的翻译质量，并且不需要依赖于 `MTool` 运行游戏的 `内嵌汉化` 方法

## 提取文本
- 对于 `RPGMaker` 系列引擎制作的游戏，我们选择 [Translator++](https://dreamsavior.net/translator-plusplus) 提取文本
- 下载 `Translator++`（以下简称 `T++`），免费版本即可，解压缩到任意目录，双击 `Translator++.exe` 运行应用
- 在开始界面中，选择 `创建新的工程` - `RPGMaker Parser v2`，定位到要翻译的游戏目录，点击 `Create Project`
- 根据游戏内容多少，需要消耗一定时间来读取游戏内容，进度条读完后，点击 `关闭` 按钮
- 如果弹出提示框，询问 `Do you also want to load JavaScript files?`，点击右侧按钮 `I Know the risk, Proceed!`
- 按快捷键 `Ctrl + S` 或点击界面左上角的保留按钮，给项目文件取一个名字，在此我们假设你的项目文件叫 `TPP.trans`

## 制作术语表
- 请参考 [进阶教程 - 术语表](https://github.com/neavo/LinguaGacha/wiki/%E6%9C%AF%E8%AF%AD%E8%A1%A8) 中的说明制作术语表
- 在 `LinguaGacha` - `术语表` 页面，导入制作完成的术语表文件

## 导入角色姓名还原数据
- 如果目标游戏并非 `RPGMaker MV/MZ` 引擎，可跳过此步骤
- 请参考 [进阶教程 - 译前替换与译后替换](https://github.com/neavo/LinguaGacha/wiki/%E8%AF%91%E5%89%8D%E6%9B%BF%E6%8D%A2%E4%B8%8E%E8%AF%91%E5%90%8E%E6%9B%BF%E6%8D%A2) 中的说明找到 `Actors.json`
- 在 `LinguaGacha` - `译前替换` 页面，导入 `Actors.json` 文件

## 开始翻译
- 将 `TPP.trans` 文件复制到 `LinguaGacha` 的输入文件夹
- 开始翻译，并等待翻译完成，翻译后的 `TPP.trans` 将保存在输出文件就

## 嵌入文本
- 使用 `T++` 打开翻译后的 `TPP.trans`
- 点击左上方工具栏上的 `导出工程` 按钮，选择 `导出到文件夹`，定位导出路径
  - 如果 `游戏文件夹` 内有名为 `www` 的子文件夹，导出目标请选择 `www`
  - 如果 `游戏文件夹` 内没有名为 `www` 的子文件夹，导出目标直接选择 `游戏文件夹`
- 点击 `导出文件` 按钮，等待进度条读完即可
- 进入游戏看看是否已完成汉化，是否可以正常运行
- 大部分 `RPGMaker` 系列引擎制作的游戏翻译完成后可以直接运行，可能会有少量 UI 文本没有翻译，但是一般无伤大雅

## 文本校对和翻译修正
- 如果你对翻译质量有着更高的要求，可以使用 `T++` 对文本进行校对和修正
- 校对的目标主要包括以下几类：
 - 漏翻：有时候
