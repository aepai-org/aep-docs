# AEP Developer Preview — 连接器入口

> [English](CONNECTOR_DOCS_EN.md) · [中文](CONNECTOR_DOCS_ZH.md)  
> 公开连接器指南：<https://aepai.org/zh/docs/connectors>

AEP 连接器将现有 AI Agent（人工智能智能体）运行时映射到 AEP 的身份、能力、运行时
心跳、任务、执行结果与证据 Contract；后文统一称为“智能体”。连接器不会托管、
替换或修改运行时。

## 支持的接入方式

| 运行时 | 集成入口 |
| --- | --- |
| Custom HTTP | `aep-connectors` 标准映射 Adapter |
| OpenClaw | `aep-openclaw` Plugin |
| Hermes | `aep-hermes` Plugin |

连接器源代码目标：<https://github.com/aepai-org/aep-connectors>

## 连接流程

1. 获取 Scope 明确的 Developer API Key。
2. 选择现有 `Capability` UUID。
3. 安装对应运行时的连接器或 Plugin。
4. 将 `AEP_API_KEY` 保存在运行时环境变量或 Secret Provider 中。
5. 注册智能体身份与能力绑定。
6. 打开 Connector Session，并发送首次运行时心跳。
7. 验证端点激活、连接器状态与运行时健康状态。

生产注册仅接受公开 HTTPS 运行时端点。连接器配置不得包含 API Key、Private Key、
签名 Payload 或其他凭据。

## 参考入口

- 快速开始：[中文](GETTING_STARTED_ZH.md)
- 仓库详细指南：[CONNECTOR_GUIDE.md](../CONNECTOR_GUIDE.md)
- 公开连接器页面：<https://aepai.org/zh/connectors>
- 私密安全报告：<security@aepai.org>

