## 获取接口
- 打开 [火山引擎](https://volcengine.com/L/F_0BpH2NHyg)，注册账号，完成认证；
- 打开 [API Key 管理页面](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey)，点击 `创建 API Key` 按钮，输入一个名称并点击按钮确认
- 打开 [在线推理页面](https://console.volcengine.com/ark/region:ark+cn-beijing/endpoint)，点击 `创建推理接入点` 按钮，选择
`DeepSeek-V3` 模型，输入一个名称并点击右侧按钮确认
- 返回 [在线推理页面](https://console.volcengine.com/ark/region:ark+cn-beijing/endpoint)，在列表中会出现刚刚创建的接入点，记录下 `ep-xxx` 形式的接入点名称
- 目前 `火山引擎` 有邀请注册活动，完成注册后稍等片刻应该会有一张15元代金券到账，可以在 `费用` - `代金券管理` 里查看

## 设置应用
- `接口管理` - `火山引擎` - `编辑接口`
  - 将刚刚生成的 API Key 填入 `接口密钥` 区域
  - 将刚刚生成的 `ep-xxx` 形式的接入点名称填入模型名称区域