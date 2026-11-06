## 📂 支持哪些文件

创建工程或在 `工作台` 添加文件时，可以选择单个文件，也可以选择整个文件夹（含子文件夹）。

### ✅ 支持的格式

| 类型 | 格式 | 说明 |
|:---|:---|:---|
| 字幕 | `.srt` `.ass` `.ssa` `.vtt` `.lrc` | - |
| 电子书 | `.txt` `.pdf` `.epub` | - |
| Markdown | `.md` | - |
| `KV-JSON` 游戏文本 | `.json` | 来源 [[MTool](https://mtool.app)] [[SExtractor](https://github.com/satan53x/SExtractor)] |
| `Message-JSON` 游戏文本 | `.json` | 来源 [[SExtractor](https://github.com/satan53x/SExtractor)] [[VNTextPatch](https://github.com/arcusmaximus/VNTranslationTools)] |
| `Godot 4` 游戏文件 | `.exe` 或 游戏目录 | 教程 [[高质量翻译 Godot 游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodot)] |
| `RenPy` 游戏文本 | `.rpy` | 教程 [[高质量翻译 RenPy 游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPy)] |
| `Tyrano` 游戏文件 | `.exe` 或 游戏目录 | 教程 [[高质量翻译 Tyrano 游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyrano)] |
| `WOLFRPG 3` 游戏文件 | `.exe` 或 游戏目录 | 教程 [[高质量翻译 WOLFRPG 游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPG)] |
| `RPGMAKER MV/MZ` 游戏文件 | `.exe` 或 游戏目录 | 教程 [[高质量翻译 RPGMAKER 游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker)] |
| `RPGMAKER XP/VX/VXAce` 游戏文件 | `.exe` 或 游戏目录 | 教程 [[高质量翻译 RPGMAKER 游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker)] |
| `.xlsx` 游戏文本 | `.xlsx` | 来源 [SExtractor](https://github.com/satan53x/SExtractor) [Translator++](https://dreamsavior.net/translator-plusplus) [WOLF 官方翻译工具](https://silversecond.booth.pm/items/5151747)　`👈 即将停止支持` |
| `.trans` 项目文件 | `.trans` | 来源 [Translator++](https://dreamsavior.net/translator-plusplus)　`👈 即将停止支持` |

### 🧩 其它格式

不在上表中的游戏、字幕和电子书也支持，例如 `Unity` `Kirikiri` `Bakin` `RealLive` `Escude` 引擎的游戏。

- 把文件、文件夹或游戏拖给 `AGENT`，它会自己写程序提取和写回文本
- 写回验证成功后，AGENT 会把经验整理成技能，下次遇到同类格式直接复用
- 这类工程需要由 AGENT 生成译文，对它说 `帮我生成全部译文`

## 📌 你需要知道的

**已有的译文会保留**
- `KV-JSON`、普通 `.xlsx` 中，已经有译文且与原文不同的条目，会被当作已翻译

**有些内容默认不翻译**
- `.trans`：`T++` 中打了 `红色` `蓝色` 标签的条目
- `WOLF 官方翻译工具` 的表格：工具没有标记为待翻译的行
- `RPGMAKER` 游戏：备注、注释、插件参数、脚本等，详见对应教程
- `Godot` 游戏：代码中用于比较或查找的文本、未选中语言的语言表等，详见对应教程

**PDF 只能用 AGENT**
- 在 `工作台` 点击 `开始翻译` 时，应用会提示交给 AGENT 处理
- AGENT 会按原页重新排版，输出的页数可能和原文不同
- 可以在 [[校对](https://github.com/neavo/LinguaGacha/wiki/Proofreading)] 页面逐页预览

**姓名字段**
- `Message-JSON` 中的 `name` 字段也会翻译
- 生成译文时，有姓名译文的条目写入译名，姓名译文为空时保留原名
- 部分 GalGame 的姓名与立绘、配音绑定，译名会导致报错。此时在 [[校对](https://github.com/neavo/LinguaGacha/wiki/Proofreading)] 页面清空对应条目的姓名译文，或者让 AGENT 清空

## 📄 格式示例

`<原文>` 标出的位置就是会被翻译的内容。

<details>
<summary>字幕：.srt / .ass / .ssa / .vtt / .lrc</summary>

```js
// .srt
1
00:00:08,120 --> 00:00:10,460
<原文>
```

```js
// .ass .ssa
Dialogue: 0,0:00:08.12,0:00:10.46,Default,,0,0,0,,<原文>
```

```js
// .vtt
WEBVTT

00:00:08.120 --> 00:00:10.460
<原文>
```

```js
// .lrc
[ti:<无视>]
[00:08.12]<原文>
```

</details>

<details>
<summary>RenPy：.rpy</summary>

```python
translate piglatin start_636ae3f5:
    # e "<原文>"
    e "<无视>"

translate None strings:
    old "<原文>"
    new "<无视>"
```

</details>

<details>
<summary>JSON：KV-JSON / Message-JSON</summary>

```json
// KV-JSON：MTool / SExtractor
{
    "<原文>": "<译文>",
    "<原文>": "<译文>"
}
```

```json
// Message-JSON：SExtractor / VNTextPatch
[
    { "name": "<姓名>", "message": "<原文>" },
    { "name": "<姓名>", "message": "<原文>" }
]
```

</details>

<details>
<summary>表格：.xlsx</summary>

```js
// 第一列原文，第二列译文
<原文>,<空>
<原文>,<已有译文>
```

</details>
