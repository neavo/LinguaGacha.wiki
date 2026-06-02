## 获取接口
- 打开 [火山方舟](https://console.volcengine.com/ark)，注册账号，完成认证并充值；
- 打开 [API Key 管理](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey)，生成一个 API Key；
- 打开 [开通管理](https://console.volcengine.com/ark/region:ark+cn-beijing/openManagement)，找到 `Doubao-Seed-2.0-lite` 模型并激活；

## 设置应用
- `接口管理` - `火山引擎` - `基础设置`，将 API Key 填入
- `接口管理` - `火山引擎` - `基础设置` - `模型标识` - `获取`，选择 `doubao-seed-2-0-lite`
- `接口管理` - `火山引擎` - `任务设置` - `输入 Token 限制`，输入 `1536`
- `接口管理` - `火山引擎` - `任务设置` - `并发任务数限制`，输入 `32`