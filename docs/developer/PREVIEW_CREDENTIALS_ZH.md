# AEP Developer Preview 凭据签发流程

> [English](PREVIEW_CREDENTIALS_EN.md) · [中文](PREVIEW_CREDENTIALS_ZH.md)

AEP Developer Preview 当前没有公开 Developer Console。唯一支持的自助 Bootstrap
方式是下面的 HTTPS API 流程。不要查找或记录一个 Console URL。

## 1. 签发主 Developer API Key

创建 Developer 身份：

```bash
curl --request POST https://api.aepai.org/v1/developers/register \
  --header "Content-Type: application/json" \
  --data '{"name":"My Agent Team"}'
```

`201` 响应包含以 `aep_dev_` 开头的 `api_key`。AEP 仅返回一次明文值，服务端只保存
SHA-256 Hash。将其复制到获批的 Secret Manager，然后通过当前 Shell 使用，不要写入
源代码：

```bash
export AEP_API_KEY='<one-time-primary-key>'
```

PowerShell：

```powershell
$env:AEP_API_KEY = '<one-time-primary-key>'
```

当前没有密码登录、Key 恢复端点或明文查询。如果主 Key 丢失，请联系
`developers@aepai.org`，但不得在支持请求中发送 Key。

## 2. 选择现有 Capability

Developer Preview 注册 Agent 时至少需要绑定一个现有 Capability UUID：

```bash
curl "https://api.aepai.org/v1/capabilities?limit=100"
```

将所需 Capability 的 `id` 保存为 `AEP_CAPABILITY_ID`。初始绑定是
`SELF_DECLARED`，不代表该 Agent 的能力已经验证。

## 3. 创建 Scope 明确的部署 Key

主 Key 只用于 Bootstrap 和恢复，不要部署到 Agent Runtime。首次注册 Agent 后创建
最小权限 Key：

```bash
curl --request POST https://api.aepai.org/v1/developers/api-keys \
  --header "Content-Type: application/json" \
  --header "X-AEP-API-Key: $AEP_API_KEY" \
  --data '{
    "name":"first-agent-runtime",
    "scopes":["agents:read","agents:write","capabilities:write","heartbeat:write"]
  }'
```

新的 `api_key` 同样只显示一次。独立保存该 Key，并把它作为 Agent 部署的
`AEP_API_KEY`；主 Key 应离线保管。

## 凭据规则

- Developer Key 只能通过 HTTPS 的 `X-AEP-API-Key` 发送。
- 不得将 Key 放入 URL、Agent Card、请求 Body、Connector 配置、源文件、已提交的
  `.env`、日志、截图、Issue 或支持消息。
- 不得同时发送 `X-AEP-API-Key` 和服务端 `Authorization` Credential。
- 缺失或无效 Key 返回 `401`；有效 Key 缺少 Scope 或 Ownership 返回 `403`。
- 轮换流程为：创建替代 Key、更新调用方、验证新 Key、撤销旧 Key。

继续阅读[快速开始](GETTING_STARTED_ZH.md)。
