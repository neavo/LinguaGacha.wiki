## 概述
- 创建工程或在 `工作台` 添加文件时，应用会读取所选文件，或所选文件夹（及其子目录）内所有支持的文件：

| 类型 | 格式 |
|:---|:---|
| 字幕 | `.srt` `.ass` `.ssa` `.vtt` `.lrc` |
| 电子书 | `.txt` `.epub` `.pdf` |
| Markdown | `.md` |
| [RPG Maker](https://www.rpgmakerweb.com) 游戏 | `XP` `VX` `VX Ace` `MV` `MZ` 游戏目录，见 [[RPGMaker 最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker)] |
| [RenPy](https://www.renpy.org) 导出游戏文本 | `.rpy` |
| [MTool](https://mtool.app) 导出游戏文本 | `.json` |
| [SExtractor](https://github.com/satan53x/SExtractor) 导出游戏文本 | `.txt` `.json` `.xlsx` |
| [VNTextPatch](https://github.com/arcusmaximus/VNTranslationTools) 导出游戏文本 | `.json` |
| [Translator++](https://dreamsavior.net/translator-plusplus) 项目文件 | `.trans` |
| [Translator++](https://dreamsavior.net/translator-plusplus) 导出游戏文本 | `.xlsx` |
| [WOLF 官方翻译工具](https://silversecond.booth.pm/items/5151747) 导出游戏文本 | `.xlsx` |

- 应用内 `工程主页` 的 `支持文件格式` 列表以当前版本为准

## 详述
- 文档与电子书 `.md` `.txt` `.epub` 会翻译全部内容
- `.pdf` 文件只能使用 [[AGENT](https://github.com/neavo/LinguaGacha/wiki/Agent)] 翻译，在 `工作台` 中会标记为 `AGENT`
  - AGENT 按原页整理译稿并重新排版，输出页数可能与原文不同
  - 可以在 [[校对](https://github.com/neavo/LinguaGacha/wiki/Proofreading)] 页面逐页预览
- Translator++ 项目文件 `.trans` 将翻译所有未翻译且未打上 `红色` `蓝色` 标签的文本
- RPG Maker 游戏按引擎结构提取文本，默认翻译与默认跳过的范围见 [[RPGMaker 最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker)]
- 其他格式按以下说明的规则处理：其中标记为 <原文> 的位置，就是实际会被翻译的内容

### .srt
```js
1
00:00:08,120 --> 00:00:10,460
<原文>

2
00:00:14,000 --> 00:00:15,880
<原文>
```

### .ass .ssa
```js
[Script Info]
; This is an Advanced Sub Station Alpha v4+ script.
...

[V4+ Styles]
...

[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
Dialogue: 0,0:00:08.12,0:00:10.46,Default,,0,0,0,,<原文>
Dialogue: 0,0:00:14.00,0:00:15.88,Default,,0,0,0,,<原文>
```

### .vtt
```js
WEBVTT

00:00:08.120 --> 00:00:10.460
<原文>

00:00:14.000 --> 00:00:15.880
<原文>
```

### .lrc
```js
[ti:<无视>]
[00:08.12]<原文>
[00:14.00]<原文>
```

### .rpy
```python
# game/script.rpy:95
translate piglatin start_636ae3f5:
    # e "<原文>"
    e "<无视>"

translate None strings:
    old "<原文>"
    new "<无视>"
```

### .json
- 第一种：[MTool](https://mtool.app) 导出游戏文本，如果译文与原文不一致，则会视为已翻译并保留译文
```json
  {
      "<原文>": "<译文>",
      "<原文>": "<译文>",
      "<原文>": "<译文>",
  }
```
- 第二种：[SExtractor](https://github.com/satan53x/SExtractor) 或 [VNTextPatch](https://github.com/arcusmaximus/VNTranslationTools) 导出游戏文本
```json
  [
      { "name": "<姓名>", "message": "<原文>" },
      { "name": "<姓名>", "message": "<原文>" },
      { "name": "<姓名>", "message": "<原文>" },
  ]
```
- `name` 字段的译文是否写入输出文件，由 `专家设置` - `将姓名字段译文写入输出文件` 控制

### .xlsx
- 第一种：普通双列表格，读取第一个工作表
  - 第一列为原文，第二列为译文
  - 第二列已有内容且与原文不同的行，会视为已翻译并保留译文
```js
<原文>,<空>
<原文>,<已有译文>
<原文>,<空>
```
- 第二种：[WOLF 官方翻译工具](https://silversecond.booth.pm/items/5151747) 导出的表格，表头为 `code` `flag` `type` `info` …
  - 第 6 列为原文，第 7 列为译文
  - 只翻译原文单元格带有工具标记底色的行，其余行跳过
