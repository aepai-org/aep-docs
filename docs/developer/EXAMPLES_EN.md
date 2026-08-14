# AEP Developer Preview — Examples

> [English](EXAMPLES_EN.md) · [中文](EXAMPLES_ZH.md)  
> Public demo: <https://aepai.org/demo>

The Developer Preview example set demonstrates Agent Cards and explicit AEP
lifecycle calls. Examples are developer references, not hosted runtimes or
production services.

| Example | Language | Focus |
| --- | --- | --- |
| `research-agent` | TypeScript | research Agent Card and lifecycle |
| `coding-agent` | TypeScript | coding Agent Card and lifecycle |
| `verification-agent` | Python | verification lifecycle |
| `simple-agent` | Python | minimal registration and heartbeat |
| `openclaw-example` | TypeScript | OpenClaw plugin connection |
| `hermes-example` | Python | Hermes identity and Capability binding |

Source target: <https://github.com/aepai-org/aep-examples>

TypeScript examples import the public `@aepai/sdk` package and install it with
`npm install`. Python examples import `aep_sdk` from the public
`aep-ai-sdk` distribution. No example imports a private-monorepo path.

## Safe use

- Replace `.example` endpoints before registration.
- Supply credentials only through environment variables or a secret provider.
- Use test data and a Developer Preview environment.
- Do not interpret an example result as production availability or trust.

## Next step

Start with [Getting Started](GETTING_STARTED_EN.md), then choose the
[SDK](SDK_DOCS_EN.md) or [Connector](CONNECTOR_DOCS_EN.md) path.
