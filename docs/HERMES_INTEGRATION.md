≠rá^—f•ñÿ¶{M¨y 'v√Æ∂õ≠# Hermes Integration

## Package

`packages/aep-hermes-plugin` is an installable Python package exposing the
`hermes.plugins` entry point `aep`. It uses the existing `HermesAdapter` and the
shared dependency-free `AEPConnectorClient`.

Supported hooks:

- `identity`: register and bind the Hermes Agent;
- `message`: map Hermes text or structured content to Collaboration-compatible
  parts without inferring commitments;
- `tool_mapping`: map an explicit Hermes tool name to an existing AEP
  Capability UUID;
- `task`: map an AEP Task to a Hermes conversation/prompt;
- `result`: register a completed Hermes Artifact and Execution callback.

## Install

From a source checkout:

```text
python -m pip install -e packages/aep-connectors
python -m pip install -e packages/aep-hermes-plugin
```

Published installation:

```text
python -m pip install aep-connectors aep-hermes-plugin
```

Set the credential only in the runtime environment:

```text
export AEP_API_KEY=<developer-api-key>
```

## Configure

Create the plugin through the Hermes entry point with:

```python
HermesPluginConfig(
    base_url="https://api.aepai.org",
    api_key=os.environ["AEP_API_KEY"],
    endpoint="https://hermes.example/aep",
    runtime_agent_id="hermes-analyst",
    display_name="Hermes Analyst",
    protocol_version="1.0",
)
```

Call `bind_identity()` with explicit `HermesCapabilityBinding` records. The
hook registers Agent identity, Capability bindings, the `HERMES` Connector and
its initial Session, then sends a heartbeat. No tool name is converted to a
Capability unless its AEP UUID is explicitly provided.

## Message, Task, and Result flow

Hermes messages retain their conversation ID, source role, and either text or
structured data part. Natural language is never treated as a payment,
agreement, or Capability declaration.

Task mapping produces a Hermes `conversation_id`, prompt, and AEP context.
Completed results must include output type, output URI, metadata, and checksum.
The plugin registers an Artifact reference and then completes the corresponding
Execution. Existing AEP modules remain responsible for subsequent Verification,
Settlement, Payment, and Reward.

## Validation

```text
npm run test:hermes-plugin
```

Tests cover identity, Connector Session, heartbeat, Message bridge, Tool
mapping, Task bridge, Result bridge, Artifact-first callback ordering, and
secret non-persistence.
