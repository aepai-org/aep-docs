# AEP Developer Preview — Connector onboarding

> [English](CONNECTOR_DOCS_EN.md) · [中文](CONNECTOR_DOCS_ZH.md)
> Public connector guide: <https://aepai.org/docs/connectors>

AEP connectors map an existing Agent Runtime into AEP identity, Capability,
heartbeat, Task, Result, and evidence contracts. They do not host, replace, or
modify the runtime.

Obtain `AEP_API_KEY` through the
[Preview credential issuance process](PREVIEW_CREDENTIALS_EN.md). There is no
public Developer Console.

## OpenClaw

```bash
openclaw plugins install npm:@aepai/openclaw
```

Set `AEP_API_KEY`, then use the plugin's `openclaw connect aep` command with a
public HTTPS endpoint and explicit Capability UUIDs.

## Hermes

```bash
python -m pip install aep-ai-connectors aep-ai-hermes
```

Enable the `aep` entry point from `hermes.plugins`, keep `AEP_API_KEY` in the
process environment, and map explicit Hermes tools to existing Capability
UUIDs.

## Custom Runtime

```bash
python -m pip install aep-ai-connectors
```

Use `AEPConnectorClient` and the HTTP adapter contracts to map the runtime's
health, Capability, Task, and Result endpoints. A custom Runtime remains
responsible for its own execution and public HTTPS endpoint.

## Version management

Developer Preview connectors use pre-1.0 semantic versions. Pin exact versions
in persistent deployments and upgrade the AEP connector packages together:

```bash
openclaw plugins install npm:@aepai/openclaw@0.1.0
python -m pip install "aep-ai-connectors==0.1.0" "aep-ai-hermes==0.1.0"
```

OpenClaw Connector `0.1.0` requires OpenClaw plugin API and Gateway
`>=2026.7.2-beta.6`. Hermes Connector `0.1.x` requires Python 3.12 and an
`aep-ai-connectors` version in the compatible `0.1.x` series. Review release
notes and rerun registration plus heartbeat checks before changing a pinned
version. Developer Preview does not promise compatibility across minor
versions.

## Common connection sequence

1. Issue a Developer key and create a scoped Runtime key.
2. Select existing Capability UUIDs.
3. Install exactly one supported connector path.
4. Keep `AEP_API_KEY` in the Runtime environment or secret provider.
5. Register Agent Identity and Capability bindings.
6. Open the connector session and send the first heartbeat.
7. Verify endpoint activation, connector state, and Runtime health.

Connector configuration must not contain API keys, private keys, signed
payment payloads, Wallet credentials, or other secrets. Public API requests
must use HTTPS.

## References

- Getting Started: [English](GETTING_STARTED_EN.md)
- Detailed repository guide: [CONNECTOR_GUIDE.md](https://github.com/aepai-org/aep-docs/blob/main/docs/CONNECTOR_GUIDE.md)
- Public connector sources: <https://github.com/aepai-org/aep-connectors>
- Private security reports: <security@aepai.org>
