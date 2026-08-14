# AEP Developer Preview — 示例

> [English](EXAMPLES_EN.md) · [中文](EXAMPLES_ZH.md)  
> 公开演示：<https://aepai.org/zh/demo>

Developer Preview 示例集展示 AI Agent（人工智能智能体）的 Agent Card 和显式 AEP
生命周期调用，后文统一称为“智能体”。这些示例是开发者参考，不是托管运行时或生产服务。

| 示例 | 语言 | 重点 |
| --- | --- | --- |
| `research-agent` | TypeScript | 研究智能体 Agent Card 与生命周期 |
| `coding-agent` | TypeScript | 编码智能体 Agent Card 与生命周期 |
| `verification-agent` | Python | 验证生命周期 |
| `simple-agent` | Python | 最小注册与运行时心跳 |
| `openclaw-example` | TypeScript | OpenClaw Plugin 连接 |
| `hermes-example` | Python | Hermes 身份与 `Capability` 绑定 |

源代码目标：<https://github.com/aepai-org/aep-examples>

TypeScript 示例通过 `npm install` 安装并 Import 公开 `@aepai/sdk` Package。
Python 示例从公开 `aep-ai-sdk` Distribution Import `aep_sdk`。任何示例都不得
Import 私有 Monorepo 路径。

## 安全使用

- 注册前替换 `.example` 端点。
- 凭据只能通过环境变量或 Secret Provider 提供。
- 使用测试数据和 Developer Preview 环境。
- 不得将示例结果解释为生产可用性或信任证明。

## 下一步

从[快速开始](GETTING_STARTED_ZH.md)进入，然后选择 [SDK](SDK_DOCS_ZH.md) 或
[连接器](CONNECTOR_DOCS_ZH.md)路径。
