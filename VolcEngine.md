## 获取接口
- 打开 [火山引擎](https://volcengine.com/L/F_0BpH2NHyg)，注册账号，完成认证；
- 打开 [API Key 管理页面](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey)
  - 点击 `创建 API Key` 按钮，输入一个名称并点击按钮确认
  - 返回 `API Key` 列表后，点击 `小眼睛图标` 取消隐藏，然后复制密钥
- 打开 [在线推理页面](https://console.volcengine.com/ark/region:ark+cn-beijing/endpoint)
  - 点击 `创建推理接入点` 按钮，选择 `DeepSeek-V3` 模型，输入一个名称并点击右侧按钮确认
  - 返回 [在线推理页面](https://console.volcengine.com/ark/region:ark+cn-beijing/endpoint)
  - 在列表中会出现刚刚创建的接入点，记录下 `ep-xxx` 形式的接入点名称

> ![01](https://github.com/user-attachments/assets/2e1073ad-451b-4bd6-b321-364140af7521)
> ![02](https://github.com/user-attachments/assets/6fba421f-add7-4b1e-a632-b3480ced6933)
> ![03](https://github.com/user-attachments/assets/f4a65fe4-790f-4237-9d9e-524706ecf7fe)

- 目前有邀请注册活动，完成注册后稍等片刻应该会有一张15元代金券到账，可以在 `费用` - `代金券管理` 里查看

## 设置应用
- `接口管理` - `火山引擎` - `编辑接口`
  - 将刚刚生成的 `密钥` 填入 `接口密钥` 区域
  - 将刚刚生成的 `ep-xxx` 形式的接入点名称填入模型名称区域