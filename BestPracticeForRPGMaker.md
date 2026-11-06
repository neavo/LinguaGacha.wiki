## 🎯 你将完成

把 `RPGMAKER` 游戏翻译成中文，并直接嵌入游戏。完成后游戏可以独立运行，不需要任何翻译工具。

```mermaid
flowchart LR
  A(["复制一份游戏"]) --> B("创建工程")
  B --> C("AGENT 翻译")
  C --> D("生成译文")
  D --> E(["覆盖回游戏"])
```

## 🧰 开始前

- 已经跑通过一次 [[基础教程](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)]
- 一份干净的游戏：没有被 `MTool` 注入过，也没有被汉化过
- 支持 `XP` `VX` `VX Ace` `MV` `MZ`，加密或封装过的游戏也可以直接使用

> ⚠️ 建议先把游戏目录完整复制一份，在副本上操作

## 🚀 步骤

### 1. 创建工程

1. 打开 `AGENT`，点击 `创建工程`
2. 把游戏目录或 `.exe` 拖进弹窗
3. 点击 `创建工程`，确认 `工程语言`，选择 `.lg` 工程文件的保存位置

应用会自动读取 `XP`、`VX`、`VX Ace` 游戏目录中的 `Game.ini` 和 RGSS 归档，请勿直接选择配置或归档文件。有效的数据目录无需包含 `.exe`。

> ⚠️ 创建工程前，应用会提示先备份游戏目录，确认后才会修改游戏文件
>
> 💡 `MV`、`MZ` 游戏目录中存在多个 EVB 封装的游戏程序时，请选择要翻译的那个 `.exe`。`XP`、`VX`、`VX Ace` 的多归档冲突仍需先确认正确的游戏目录

### 2. 让 AGENT 翻译

创建完成后会自动进入 `AGENT`，输入框里已经填好以下步骤，按下回车即可：

| 顺序 | 步骤 | 作用 |
|:---:|:---|:---|
| ① | `提取术语` | 统一角色、地名、物品的译名 |
| ② | `翻译全文` | 翻译游戏文本 |
| ③ | `审校译文` | 检查错误与代码问题 |

> 💡 AGENT 会自动加载 `rpgmaker` 技能，按游戏引擎的规则处理文本，不用额外设置
>
> 💡 提取术语后，建议看一眼角色的名字和性别是否正确

### 3. 生成并嵌入译文

1. 点击 `生成译文`
2. 打开 `{工程名}_译文/{游戏目录名}/` 文件夹
3. 把里面的全部内容复制到游戏目录，覆盖同名文件
4. 启动游戏

> ✅ 完成后：游戏显示中文，并且可以正常运行

## 🔤 额外步骤：修改字体

> 💡 只支持 `MV` `MZ` 游戏

1. 准备字体：翻译成中文时，下载 [[LGBaseFont_20261029.zip](https://github.com/neavo/LinguaGachaAssets/releases/download/LGBaseFont/LGBaseFont_20261029.zip)] 并解压出 `LGBaseFont.ttf`，其他语言使用自己准备的 `.ttf` 字体
2. 打开 `百宝箱` - `修改游戏字体`
3. 拖入游戏目录或 `.exe`，再拖入字体文件，点击 `开始修改`
4. 启动游戏

> ✅ 完成后：游戏使用新字体显示译文
>
> 💡 `LGBaseFont` 是中文字体，只包含英文和中日韩字符。翻译成其他语言时，请自行寻找支持目标语言的 `.ttf` 字体

## 🔧 遇到问题

游戏里看到的任何问题，都截图丢给 AGENT：

| 问题 | 可以这样说 |
|:---|:---|
| 有文字没翻译 | `这段界面文字没有翻译，截图在这里，帮我找到并翻译它` |
| 游戏报错 | `游戏报错了，截图在这里，帮我找出导致问题的译文` |
| 文字变成方块 | `游戏里的文字显示成了方块，截图在这里，帮我看看怎么处理` |

AGENT 修好以后，重复步骤 3。修改过字体的话，再做一次额外步骤。

> 💡 文字变成方块，一般是游戏字体不支持目标语言，`MV` `MZ` 游戏做一下额外步骤就好
>
> 💡 想恢复原版游戏，用开始前备份的游戏目录覆盖即可

## ❓ 常见问题

**怎么判断游戏是不是 RPGMAKER？**
- 把游戏目录拖进 `创建工程` 弹窗，能识别的就是
- 也可以截一张游戏文件夹的截图问 AGENT：`这是游戏目录，帮我判断是什么引擎，应该看哪个教程`

**翻译后的游戏还需要 LinguaGacha 吗？**
- 不需要，译文已经写进游戏文件了

**我还在用 Translator++ 的旧流程，还能用吗？**
- 能用，`LinguaGacha` 仍然支持 `.trans` 文件，但 `RPGMAKER` 游戏更推荐上面的原生流程

## 📚 同系列教程

- [高质量翻译 Godot 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodot)
- [高质量翻译 RenPy 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPy)
- [高质量翻译 Tyrano 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyrano)
- [高质量翻译 WOLFRPG 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPG)
- [高质量翻译 RPGMAKER 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker)
