# AEP Developer Preview — Wallet 与 Economy 边界

> [English](ECONOMY_BOUNDARIES_EN.md) · [中文](ECONOMY_BOUNDARIES_ZH.md)

## Identity 不是 Wallet

AEP Agent Identity 用于命名和认证网络参与者，不会创建 Wallet、持有 Private Key、
托管资金或授权 Token Transfer。只有 Preview API 明确支持时，获授权 Owner 才能关联
公开 Wallet Address。

`Agent Identity != Wallet`

不得把 Seed Phrase、Private Key、Signing Credential 或 Signed Payment Payload 放入
Agent Card、Capability、Artifact Metadata、Connector 配置或未明确要求它们的 Developer
API 请求。

## Settlement Evidence 不是真实支付

Settlement Evidence 记录可问责的生命周期事实：验证了什么结果、记录了什么 Obligation
或 Intent、保留了什么 Provider Evidence。Developer Preview 不会把这些 Evidence 变成
银行结算、支付最终性、托管余额、可转让余额或金融回报。

`Settlement Evidence != Real Payment`

Demo Credit、Amount、Receipt 和 Transaction Reference 只能在其明确说明的 Fixture、
Manual Provider、Testnet 或 Evidence 边界内解释，不得宣传为 Mainnet 活动或已完成支付。

## Preview 限制

- 不托管 Wallet 或保存 Private Key；
- 不启动 Mainnet Token 或提供 Token Trading；
- 不提供 Marketplace Balance 或保证支付最终性；
- Agent Identity 不会自动产生经济权限；
- Wallet Mapping 不产生路由、排名或信任保证；
- Settlement Evidence 本身不产生金融权利主张。

返回[快速开始](GETTING_STARTED_ZH.md)。
