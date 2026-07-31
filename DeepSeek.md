## 获取接口
- 打开 [DeepSeek 开放平台](https://platform.deepseek.com)，注册账号，完成认证并充值；
- 打开 [API Keys 页面](https://platform.deepseek.com/api_keys)，生成一个 API Key；

## 设置应用
- `接口管理` - `DeepSeek` - `基础设置`，将生成的 Key 填入
- `接口管理` - `DeepSeek` - `基础设置` - `模型标识` - `获取`，选择 `deepseek-v4-flash`
- `接口管理` - `DeepSeek` - `任务设置` - `输入 Token 限制`，输入 `1536`
- `接口管理` - `DeepSeek` - `任务设置` - `并发任务数限制`，输入 `32`
- `接口管理` - `DeepSeek` - `高级设置` - `上下文窗口`，输入 `512000`