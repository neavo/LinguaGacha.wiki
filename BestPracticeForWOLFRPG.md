## 🎯 你将完成

把 `WOLFRPG` 引擎游戏翻译成中文，并直接嵌入游戏。完成后游戏可以独立运行，不需要任何翻译工具。

```mermaid
flowchart LR
  A(["准备游戏"]) --> B("创建工程")
  B --> C("AGENT 翻译")
  C --> D("生成译文")
  D --> E(["覆盖回游戏"])
```

## 🧰 开始前

- 已经跑通过一次 [[基础教程](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)]
- 一份干净的游戏：没有被 `MTool` 注入过，也没有被汉化过
- 从 [[WOLFRPG 工具集](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF_RPG)] 下载 `UberWolf_0.6.4.zip` 和 `WOLF_RPG_Editor3_Pro_3.732_ZH.zip`，后者也可以换成 `_EN` 版

> ⚠️ 建议先把游戏目录完整复制一份，在副本上操作

## 🚀 步骤

> 🔍 先判断要不要升级
>
> 右击 `Game.exe`，选 `属性` - `详细信息`，看 `文件版本`：
> - 以 3 开头：跳过步骤 1 和步骤 2，直接从 `3. 创建工程` 开始
> - 不以 3 开头：依次完成步骤 1 和步骤 2

### 1. 解包数据

> 💡 游戏目录里已经有 `Data` 文件夹的话，跳过这一步

1. 解压 `UberWolf_0.6.4.zip`，打开 `UberWolf.exe`
2. 把 `Game.exe` 拖到上方的按钮上
3. 点击 `处理/解包`，等日志显示 `完成`
4. 把 `Data.wolf` 等所有 `.wolf` 文件删除或移到别处，避免游戏重复加载

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/BestPracticeForWOLFRPG_01.jpg" alt="解包数据" width="600">

> ✅ 完成后：游戏目录里有 `Data` 文件夹，不再有 `.wolf` 文件

### 2. 升级引擎

> 💡 只在上方判断为需要升级时执行这一步

1. 把 `WOLF_RPG_Editor3_Pro` 解压到游戏目录，覆盖同名文件
2. 双击 `EditorPro.exe`，点击 `执行【转换(数据转换)】`
3. 弹出确认框时选 `否`
4. 转换完成后关闭编辑器，把 `Backup_Before_Ver3` 和 `Data\Backup_Before_Ver3` 删除或移到别处

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/BestPracticeForWOLFRPG_02.jpg" alt="升级引擎" width="600">

> ✅ 完成后：之后都用 `GamePro.exe` 启动游戏

### 3. 创建工程

1. 打开 `AGENT`，点击 `创建工程`
2. 把游戏目录拖进弹窗
3. 点击 `创建工程`，确认 `工程语言`，选择 `.lg` 工程文件的保存位置

> ⚠️ 创建工程前，应用会提示先备份游戏目录，确认后才会修改游戏文件

### 4. 让 AGENT 翻译

创建完成后会自动进入 `AGENT`，输入框里已经填好以下步骤，按下回车即可：

| 顺序 | 步骤 | 作用 |
|:---:|:---|:---|
| ① | `提取术语` | 统一角色、地名、物品的译名 |
| ② | `翻译全文` | 翻译游戏文本 |
| ③ | `审校译文` | 检查错误与代码问题 |

> 💡 AGENT 会自动加载 `wolfrpg` 技能，按游戏引擎的规则处理文本，不用额外设置
>
> 💡 提取术语后，建议看一眼角色的名字和性别是否正确

### 5. 生成并嵌入译文

1. 点击 `生成译文`
2. 打开 `{工程名}_译文/{游戏目录名}/` 文件夹
3. 把里面的全部内容复制到游戏目录，覆盖同名文件
4. 启动游戏

> ✅ 完成后：游戏显示中文，并且可以正常运行

## 🔤 额外步骤：修改字体

1. 准备字体：翻译成中文时，下载 [[LGBaseFont_20261029.zip](https://github.com/neavo/LinguaGachaAssets/releases/download/LGBaseFont/LGBaseFont_20261029.zip)] 并解压出 `LGBaseFont.ttf`，其他语言使用自己准备的 `.ttf` 字体
2. 打开 `百宝箱` - `修改游戏字体`
3. 拖入游戏目录和字体文件，点击 `开始修改`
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

AGENT 修好以后，重复步骤 5。修改过字体的话，再做一次额外步骤。

> 💡 文字变成方块，一般是还没修改字体，做一下额外步骤就好
>
> 💡 想恢复原版游戏，用开始前备份的游戏目录覆盖即可

## ❓ 常见问题

**怎么判断游戏是不是 WOLFRPG？**
- 把游戏目录拖进 `创建工程` 弹窗，能识别的就是
- 也可以截一张游戏文件夹的截图问 AGENT：`这是游戏目录，帮我判断是什么引擎，应该看哪个教程`

**翻译后的游戏还需要 LinguaGacha 吗？**
- 不需要，译文已经写进游戏文件了

**我还在用 Translator++ 的旧流程，还能用吗？**
- 能用，`LinguaGacha` 仍然支持 `.trans` 文件，但 `WOLFRPG` 游戏更推荐上面的原生流程

## 📚 同系列教程

- [高质量翻译 Godot 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodot)
- [高质量翻译 RenPy 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPy)
- [高质量翻译 Tyrano 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyrano)
- [高质量翻译 WOLFRPG 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPG)
- [高质量翻译 RPGMAKER 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker)
