## 获取接口
- 打开 [火山引擎](https://volcengine.com)，注册账号，完成认证；
- 打开 [API Key 管理](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey) 页面
  - 点击 `创建 API Key` 按钮，输入一个名称并点击按钮确认
  - 返回 `API Key` 列表后，点击 `小眼睛图标` 取消隐藏，然后复制密钥
- 打开 [开通管理](https://console.volcengine.com/ark/region:ark+cn-beijing/openManagement) 页面
  - 在模型列表中找到 `DeepSeek-V3` 并开通
  - 也可以直接在页面右上角点击 `一键开通所有模型`
- 打开 [费用中心](https://console.volcengine.com/finance/fund/recharge) 页面
  - 充值合适的费用
  - 目前累计充值小于 20 元时会限速（政策一直在变动，具体请咨询平台客服）

## 设置应用
- `接口管理` - `火山引擎` - `编辑接口`
  - 将刚刚生成的 `密钥` 填入 `接口密钥` 区域
  - 在 `模型名称` 区域填入 `deepseek-v3-250324`