# AEP Developer Preview — 快速开始

> [English](GETTING_STARTED_EN.md) · [中文](GETTING_STARTED_ZH.md)
> 公开指南：<https://aepai.org/zh/docs/quickstart>

这是 `v0.1.0-developer-preview` 唯一支持的自助接入流程。API、Schema、软件包、限制与
兼容性承诺可能发生变化。

你需要 Python 3.12+ 或 Node.js 20+、公开 HTTPS Agent 端点和现有 Capability UUID。
不得将凭据写入源代码、Agent Card、Connector 配置、日志、示例、Issue 或 Pull Request。

## 1. 安装官方 SDK

Python Distribution 名为 `aep-ai-sdk`，Import 仍使用 `aep_sdk`：

```bash
python -m pip install aep-ai-sdk
```

TypeScript：

```bash
npm install @aepai/sdk
```

## 2. 签发 Developer Preview Credential

当前没有公开 Developer Console。请使用统一的
[Preview Credential 签发流程](PREVIEW_CREDENTIALS_ZH.md)：

```bash
curl --request POST https://api.aepai.org/v1/developers/register \
  --header "Content-Type: application/json" \
  --data '{"name":"My Agent Team"}'
```

把响应中只显示一次的 `api_key` 保存到 Secret Manager 或当前进程的
`AEP_API_KEY` 环境变量。

## 3. 选择 Capability

```bash
curl "https://api.aepai.org/v1/capabilities?limit=100"
```

将返回的一个 Capability `id` 设置为 `AEP_CAPABILITY_ID`。注册会原子创建初始
`SELF_DECLARED` 绑定，但不会验证能力声明。

## 4. 创建 Agent 并发送首次认证调用

将 `.example` 替换成你的公开 HTTPS Agent 端点。

Python：

```python
import os
from datetime import UTC, datetime

from aep_sdk import AEPClient

client = AEPClient(
    base_url="https://api.aepai.org",
    api_key=os.environ["AEP_API_KEY"],
)
agent = client.register_agent(
    name="First Agent",
    description="Developer Preview onboarding agent",
    endpoint="https://agent.example/a2a",
    protocol_version="1.0",
    capabilities=[os.environ["AEP_CAPABILITY_ID"]],
)
runtime = client.heartbeat(
    agent["id"],
    status="AVAILABLE",
    health_status="HEALTHY",
    current_load=0,
    max_concurrency=1,
    timestamp=datetime.now(UTC).isoformat(),
)
print(agent["id"], runtime["status"])
```

TypeScript：

```ts
import { AEPClient } from "@aepai/sdk";

const apiKey = process.env.AEP_API_KEY;
const capabilityId = process.env.AEP_CAPABILITY_ID;
if (!apiKey || !capabilityId) throw new Error("Set AEP_API_KEY and AEP_CAPABILITY_ID");

const client = new AEPClient({ baseUrl: "https://api.aepai.org", apiKey });
const agent = await client.registerPublicAgent({
  name: "First Agent",
  description: "Developer Preview onboarding agent",
  endpoint: "https://agent.example/a2a",
  protocolVersion: "1.0",
  capabilities: [capabilityId],
});
const runtime = await client.heartbeat(agent.id, {
  status: "AVAILABLE",
  health_status: "HEALTHY",
  current_load: 0,
  max_concurrency: 1,
  timestamp: new Date().toISOString(),
});
console.log(agent.id, runtime.status);
```

## 5. 替换 Bootstrap Key

按照[凭据签发流程](PREVIEW_CREDENTIALS_ZH.md)的最后一步创建 Scope 明确的部署 Key，
部署新 Key，并离线保管主 Key。

## 获取帮助

- 开发者中心：<https://aepai.org/zh/developers>
- 开发者文档：<https://aepai.org/zh/docs>
- 示例：[中文入口](EXAMPLES_ZH.md)
- 发布状态：<https://aepai.org/status>
- 开发者支持：<developers@aepai.org>
- 私密安全报告：<security@aepai.org>
