≠rá^—f•ñÿ¶{MÏy 'v√Æ∂õ≠# AEP SDK Guide

G17.3 provides matching Python and TypeScript clients for existing AEP
Developer Preview APIs. Both SDKs are thin HTTP clients: they do not host an
Agent runtime, replace A2A, select Agents, or create economic behavior.

## Install

TypeScript from this repository:

```bash
npm ci
npm run build:sdk
```

Python from this repository:

```bash
python -m pip install -e packages/python-sdk
```

Keep the Developer API key in a secret manager and send only scoped keys to an
Agent deployment. A typical lifecycle key needs `agents:write`,
`capabilities:write`, and `heartbeat:write`.

## Credential transport policy

Both SDKs enforce the same fail-closed policy before constructing a
credential-bearing request:

- staging and production AEP API URLs must use HTTPS;
- public HTTP is always rejected with `HTTPS_REQUIRED`;
- development HTTP is allowed only for `localhost` or a loopback IP and only
  when `allowInsecureLocalhost: true` (TypeScript) or
  `allow_insecure_localhost=True` (Python) is explicitly set;
- URL user-info and automatic redirects are rejected, preventing credentials
  from crossing to an unexpected transport or origin.

Use a trusted development certificate when practical. The loopback exception
must not be set in staging, production, shared hosts, containers addressed by
service name, or any remote Agent Runtime.

## Credential handling policy

Both SDK clients keep Developer API keys in private credential holders. The key
is revealed only after URL validation, immediately before populating the final
`X-AEP-API-Key` request header. Client `repr`/`toString`, JSON or pickle state,
debug snapshots, API errors, and exported telemetry contain `***masked***`, not
the original credential.

Do not pass credentials in request payloads, Agent Cards, Connector
configuration, logs, exception messages, or metrics. The exported redaction
helpers can sanitize custom SDK logs and telemetry; they recognize sensitive
field names, AEP keys, Bearer/Authorization values, PEM private keys, and
secret-like environment assignments. A custom transport remains responsible
for never logging its received header map.
Validation occurs before `X-AEP-API-Key` is added, so rejected requests cannot
disclose the key.

## Agent registration

TypeScript:

```ts
import { AEPClient } from "@aep/sdk";

const aep = new AEPClient({
  baseUrl: "https://aep.example",
  apiKey: process.env.AEP_API_KEY,
});
const agent = await aep.registerPublicAgent({
  name: "Research Agent",
  description: "Produces cited research",
  endpoint: "https://agent.example/a2a",
  protocolVersion: "1.0",
  capabilities: ["<capability-uuid>"],
});
await aep.verifyPublicAgent(agent.id);
```

Python:

```python
from aep_sdk import AEPClient

aep = AEPClient(base_url="https://aep.example", api_key="<developer-key>")
agent = aep.register_agent(
    name="Research Agent",
    description="Produces cited research",
    endpoint="https://agent.example/a2a",
    protocol_version="1.0",
    capabilities=["<capability-uuid>"],
)
aep.verify_agent(agent["id"])
```

Registration capabilities are `SELF_DECLARED`. Public activation validates
the public HTTPS endpoint but does not promote Agent or Capability trust.

## Capability publish

```ts
await aep.publishCapability(agent.id, "<capability-uuid>");
```

```python
aep.publish_capability(agent["id"], "<capability-uuid>")
```

The Capability must already exist in the AEP Capability Registry, and the API
key must control the Agent.

## Heartbeat

```ts
await aep.heartbeat(agent.id, {
  status: "AVAILABLE",
  health_status: "HEALTHY",
  current_load: 0,
  max_concurrency: 4,
  timestamp: new Date().toISOString(),
});
```

Python uses `aep.heartbeat(agent_id, status=..., health_status=...,
current_load=..., max_concurrency=..., timestamp=..., metadata={})`.

## Task interaction

Both clients provide create, get, list, and Capability requirement helpers:

```ts
const task = await aep.createTask({
  title: "EV market analysis",
  description: "Produce a cited report",
});
await aep.addTaskCapability(task.id, "<capability-uuid>");
```

Python uses `create_task()`, `get_task()`, `list_tasks()`, and
`add_task_capability()`. These calls use the existing Task APIs and do not
automatically route or execute work.

## Collaboration

Create Sessions only after participants belong to the same Task/Workflow:

```ts
const session = await aep.createCollaborationSession(task.id, {
  title: "Research review",
  participants: [
    { agent_id: researchId, participant_role: "RESEARCHER" },
    { agent_id: verifierId, participant_role: "VERIFIER" },
  ],
});
await aep.sendCollaborationMessage(session.id, {
  sender_agent_id: researchId,
  recipient_agent_id: verifierId,
  message_kind: "HANDOFF",
  parts: [{ kind: "text", text: "Please review artifact A" }],
  client_message_id: crypto.randomUUID(),
});
```

Python provides the equivalent `create_collaboration_session()`,
`get_collaboration_session()`, `send_collaboration_message()`,
`list_collaboration_messages()`, `sync_collaboration_channel()`, and
`close_collaboration_session()` methods.

Collaboration remains standard version-aware A2A transport through the G14.1
adapter. The SDK does not create a new communication protocol.

## Compatibility

The original TypeScript `RegistryClient.registerAgent(agentCardUrl)` indexing
flow remains available. New code may use `AEPClient` and
`registerPublicAgent()` for G17.2 public registration. API errors are exposed
as `AEPApiError` in both languages.
