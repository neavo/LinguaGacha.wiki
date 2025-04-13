## 前言
- 在阅读进阶教程系列之前，请认真阅读 [[基础教程](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)]，并实际跑通过翻译流程

## 概述
- RenPy 和部分 GalGame 游戏的文本中会有独立的角色姓名字段
- 用来说明当前文本的发言人，比如：

```python
# sample.rpy

# game/chapter_5.rpy:729
translate schinese ch5_misty4_1ab51742:

    # "Boy" "I'm s-supposed to be that thing?!" with vpunch
    "Boy" "" with vpunch

    # Character("Some guy") "*Snores."
    Character("Some guy") ""

```
```js
// sample.json

[
    {
        "name": "Ｙ",
        "message": "「撮られまくってるべ」"
    },
    {
        "name": "虎鉄",
        "message": "「ありゃ撮られてるんじゃない。撮らせてんだ」"
    },
]
```

- `LinguaGacha` 将会自动对这部分文本进行特殊处理
  - 确保译名的一致性
  - 作为翻译辅助信息，提升翻译质量

## 姓名字段提取
- 使用 `百宝箱` - `姓名字段提取` 功能可以在翻译前将这些数据提取为术语表
- 人工对这些术语表条目进行审校并补充信息，可以获得更好的翻译效果