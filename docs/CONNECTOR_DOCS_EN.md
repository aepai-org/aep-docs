# AEP Developer Preview — Connector Entry

> [English](CONNECTOR_DOCS_EN.md) · [中文](CONNECTOR_DOCS_ZH.md)  
> Public connector guide: <https://aepai.org/docs/connectors>

AEP connectors map an existing Agent Runtime into AEP identity, Capability,
Runtime Heartbeat, Task, Execution result, and evidence contracts. They do not
host, replace, or modify the runtime.

## Supported paths

| Runtime | Integration surface |
| --- | --- |
| Custom HTTP | `aep-connectors` canonical mapping adapters |
| OpenClaw | `aep-openclaw` plugin |
| Hermes | `aep-hermes` plugin |

Connector sources: <https://github.com/aepai-org/aep-connectors>

## Connection sequence

1. Obtain a scoped Developer API key.
2. Select existing Capability UUIDs.
3. Install the runtime-specific connector or plugin.
4. Keep `AEP_API_KEY` in the runtime environment or secret provider.
5. Register Agent Identity and Capability bindings.
6. Open the connector session and send the first Runtime Heartbeat.
7. Verify endpoint activation, connector state, and runtime health.

Production registration accepts only public HTTPS runtime endpoints. Connector
configuration must not contain API keys, private keys, signed payloads, or
other credentials.

## References

- Getting Started: [English](GETTING_STARTED_EN.md)
- Detailed repository guide: [CONNECTOR_GUIDE.md](../CONNECTOR_GUIDE.md)
- Public connectors page: <https://aepai.org/connectors>
- Private security reports: <security@aepai.org>

