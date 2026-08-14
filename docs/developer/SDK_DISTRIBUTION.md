# AEP AI SDK and Connector distribution

This document defines the official Developer Preview package names and release
order. Website or documentation install commands must not be deployed before
the corresponding registry verification succeeds.

## Official packages

| Product | Registry | Official package | Import / entry point |
| --- | --- | --- | --- |
| Python SDK | PyPI | `aep-ai-sdk` | `aep_sdk` |
| TypeScript SDK | npm | `@aepai/sdk` | `@aepai/sdk` |
| Custom Runtime connectors | PyPI | `aep-ai-connectors` | `aep_connectors` |
| Hermes connector | PyPI | `aep-ai-hermes` | `hermes.plugins` entry point `aep` |
| OpenClaw connector | npm | `@aepai/openclaw` | OpenClaw plugin `aep` |

The PyPI name `aep-sdk` is not an AEP AI package and must never appear in an
AEP AI install command.

## Trusted publishing setup

Before the first release, a registry owner performs one-time ownership setup.
This is registry configuration, not a Developer onboarding step.

For PyPI, create a pending trusted publisher for each public repository:

- owner: `aepai-org`;
- repository: `aep-sdk-python`, `aep-connectors`, or `aep-hermes`;
- workflow: `.github/workflows/publish.yml`;
- environment: `pypi`;
- project name: the matching official package in the table above.

For npm, control the `@aepai` scope and configure trusted publishing for:

- `aep-sdk-typescript/.github/workflows/publish.yml`, environment `npm`;
- `aep-openclaw/.github/workflows/publish.yml`, environment `npm`.

Both workflow families use GitHub OIDC (`id-token: write`), verify that the
release tag equals the package version, run tests, build the distribution, and
publish with provenance. No long-lived registry token belongs in the
repository.

## Release order

1. Publish and verify `aep-ai-connectors`.
2. Publish and verify `aep-ai-hermes`, which depends on the connector package.
3. Publish and verify `aep-ai-sdk`.
4. Publish and verify `@aepai/sdk`.
5. Publish and verify `@aepai/openclaw`.
6. Run the clean-environment Quick Start and Examples checks.
7. Only then deploy website and public documentation install commands.

## Registry verification

```bash
python -m pip index versions aep-ai-sdk
python -m pip index versions aep-ai-connectors
python -m pip index versions aep-ai-hermes
npm view @aepai/sdk version
npm view @aepai/openclaw version
```

The release is not externally ready while any command reports no matching
distribution or npm `404`.
