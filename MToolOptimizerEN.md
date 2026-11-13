## ⚡ What It Is

When `MTool` exports text, it also splits a full sentence into short phrases and exports them too:

```json
{
    "名前も姿ももう知られちゃってる……。\nうう、恥ずかしい……。": "……",
    "名前も姿ももう知られちゃってる……。": "……",
    "うう、恥ずかしい……。": "……",
}
```

- Short phrases have no subject or other context, so they are easy to translate wrong
- The same content is translated twice, which costs time and tokens

The MTool Optimizer translates only the full sentences, then fills the short phrases with the sentence translation.

| | Off | On |
|:---|:---|:---|
| Quality | Short phrases are often wrong | Translated as full sentences |
| Time and tokens | Normal | Up to 40% less |

## 🔛 Turn It On

1. Open `Laboratory`
2. Turn on `MTool Optimizer`. It is on by default

> 💡 Other `Laboratory` toggles (`Prompt enhancement`, `Skip duplicate source text`) are covered in [[Function Settings & Laboratory](https://github.com/neavo/LinguaGacha/wiki/SettingsEN)]

> 💡 It applies only to `.json` files exported by `MTool`. Other formats are not affected
>
> 💡 When you open a project and its setting is different, the app updates the project to the current setting automatically

## 📌 What You Need to Know

**Short phrases can get uneven translations**

The word sequence changes in translation. When short phrases are filled, the full translation can go into the first phrase:

```json
{
    "名前も姿ももう知られちゃってる……。": "名字和样子都被知道了……呜呜，好羞耻……",
    "うう、恥ずかしい……。": "　",
}
```

- In the game, these two phrases usually show together, so it looks correct
- If the text really shows wrong, give AGENT a screenshot: `The text here is misaligned, here is the screenshot, correct it`

> ⚠️ When it is on, some source text can remain or sentences can be incoherent. If the result is not correct, turn it off and translate again
