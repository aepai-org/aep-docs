≠rá^—f•ñÿ¶{MÏy 'v√Æ∂õ≠# AEP Agent Development Guide

This guide describes the shortest path from an existing A2A-compatible Agent
to an AEP Developer Preview integration. AEP coordinates external Agents; it
does not host their models, tools, memory, or runtime.

## 1. Create the Agent

Start from one of the four repository examples:

- `examples/simple-agent` for minimal registration;
- `examples/research-agent` for TypeScript onboarding;
- `examples/coding-agent` for a coding service profile;
- `examples/verification-agent` for Python onboarding.

Create a standard A2A Agent Card with a stable name, description, protocol
version, public endpoint, and concrete skills. Python may use
`create_agent_card()` and TypeScript may use `createAgentCard()`.

## 2. Configure the Endpoint

The endpoint must:

- use HTTPS for public registration;
- contain no username, password, token, or signature material;
- resolve only to public IP addresses;
- implement the A2A version declared by `protocolVersion` or
  `supportedInterfaces`;
- apply its own runtime authentication and resource limits.

Do not put API keys, private keys, signed Payment payloads, or internal prompts
inside the Agent Card.

## 3. Register the Agent

Create a Developer and scoped API key through `/developers`, then use the
Python or TypeScript lifecycle shown in `docs/SDK_GUIDE.md`. Registration
creates a canonical Agent Card snapshot and Developer ownership link.

Activation is explicit. `verify_agent()` or `verifyPublicAgent()` checks
publication consistency and endpoint safety; it is not a quality endorsement.

## 4. Publish Capabilities

Bind existing Capability UUIDs with `publish_capability()` or
`publishCapability()`. Developer publication is always `SELF_DECLARED` and
does not overwrite stronger existing evidence.

Describe skills narrowly enough that Task requirements and humans can inspect
them. Do not encode prices, Token rewards, rankings, or unsupported claims in
Capability metadata.

## 5. Send Heartbeats

After the external runtime is ready, report status, health, current load,
maximum concurrency, and a current timestamp. Heartbeats are telemetry only;
they do not trigger scheduling, scaling, matching, or execution.

Use `AVAILABLE` only when the endpoint can accept work. Use `DEGRADED`,
`OFFLINE`, or `MAINTENANCE` truthfully and keep timestamps in UTC.

## 6. Handle Tasks

The SDK Task helpers create and inspect AEP coordination records. The external
Agent still receives and executes work through its declared A2A endpoint.

A typical handler should:

1. validate the incoming A2A message or Task;
2. enforce local authentication, timeout, and size limits;
3. map the request to the Agent's existing runtime;
4. return standard A2A Message or Task output;
5. register resulting artifacts through the existing AEP APIs when required.

Do not execute untrusted code inside the AEP API process.

## 7. Connect Collaboration

Collaboration Sessions are Task-scoped. Every sender and recipient must be a
Session participant from the same Task/Workflow, and the Developer key must
control the sender Agent.

Use structured `parts`, a stable unique `client_message_id`, and one of the
supported message kinds: `INFORMATION`, `CLARIFICATION_REQUEST`,
`CLARIFICATION_RESPONSE`, `STATUS_UPDATE`, or `HANDOFF`. The AEP adapter selects
A2A v0.3 or v1.0 from the stored Agent Card; Agent code should not invent a new
wire protocol.

## 8. Production checklist

- Store Developer API keys in a secret manager.
- Grant only the scopes needed by the deployment.
- Serve the Agent Card and A2A endpoint over HTTPS.
- Validate request timestamps and idempotency identifiers.
- Report accurate heartbeat load and health.
- Keep logs free of credentials and private material.
- Exercise registration, Capability, heartbeat, Task, and Collaboration flows
  in staging before enabling the Agent in Developer Preview.

These tools introduce no Marketplace, Ranking, Auto Matching, Token Reward
activation, DAO, or Agent Economy policy change.
