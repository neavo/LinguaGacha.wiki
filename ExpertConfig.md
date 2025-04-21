## 前言
- 在阅读进阶教程系列之前，请认真阅读 [[基础教程](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)]，并实际跑通过翻译流程

## 使用说明
- 在第一次启动应用后，将生成 `resource\expert_config.json` 文件
- 使用任意文本编辑器打开它，修改其中的参数值，重启应用后即可生效
- 专家设置一般用于应用的开发调试，请谨慎修改，删除配置文件即可以还原为默认设置

## 参数说明
- `rpm_threshold`
  - 每分钟请求数阈值
  - 每分钟可以向 API 发起的请求的最大数量
  - 主要用于配合某些限速 API 使用，比如 [Google Gemini 免费接口](https://github.com/neavo/LinguaGacha/wiki/GoogleGeminiFree)
  - 默认值为 `0`，设置范围为 `非负整数`，`0` = 禁用

- `preceding_lines_threshold`
  - 参考上文行数阈值
  - 每个翻译任务最多可携带的参考上文的行数
  - 默认值为 `3`，设置范围为 `非负整数`

- `preceding_disable_on_local`
  - 本地接口禁用参考上文
  - 本地模型性能较差，参考上文功能大部分时候会产生负面效果，所以默认禁用
  - 默认值为 `true`，设置范围为 `true` `false`

- `deduplication_in_bilingual`
  - 双语输出文件中重复行去重
  - 在双语输出文件中，如有重复行是否去重
  - 默认值为 `true`，设置范围为 `true` `false`

- `result_checker_retry_count_threshold`
  - 结果检查 - 重试次数达到阈值
  - 是否在结果检查报告里面输出 `重试次数达到阈值` 的条目的列表
    - 在进行翻译结果检查时，如果重试达一定次数依然未通过检查，就会取最后一次的结果
    - 通过这个检查报告，就可以逐一确认最后的取值是否实际上是正确的
  - 默认值为 `false`，设置范围为 `true` `false`