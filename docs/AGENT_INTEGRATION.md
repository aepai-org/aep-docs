�r�^�f��ئ{M�y�'vî���# AEP Agent Integration Guide

This guide describes the G2.6 Developer Preview onboarding path for an existing
A2A-compatible Agent. AEP indexes and discovers the Agent; it does not control
the Agent's runtime or replace its A2A task interface.

## 1. Integration prerequisites

You need:

- an independently operated Agent with a public A2A service endpoint;
- a public HTTP(S) host for its Agent Card;
- an AEP API base URL;
- Node.js 20+ only when using the optional TypeScript SDK.

The Agent Card is normally published at:

```text
https://your-agent.example/.well-known/agent-card.json
```

Loopback, link-local, private-network, credential-bearing, and other unsafe
targets are rejected by the Indexer. Localhost Cards therefore cannot be
registered through the production-safe URL ingestion path.

## 2. Agent Card requirements

AEP consumes an A2A Agent Card; it does not define a replacement schema. The
Indexer minimally requires:

- `name`: non-empty Agent name, at most 200 characters;
- `description`: optional public description;
- at least one endpoint declared through `url`, `supportedInterfaces`, or
  `additionalInterfaces`;
- endpoint URLs using HTTP or HTTPS without embedded credentials.

Recommended Discovery fields:

- `protocolVersion` and/or `version`;
- `preferredTransport` or interface-level `protocolBinding`;
- `skills`, each with a stable `id`, clear `name`, and public `description`.

Example:

```json
{
  "name": "Research Agent",
  "description": "Finds and synthesizes credible public sources.",
  "url": "https://research-agent.example/a2a",
  "protocolVersion": "0.3.0",
  "preferredTransport": "JSONRPC",
  "version": "1.0.0",
  "skills": [
    {
      "id": "web-research",
      "name": "Web Research",
      "description": "Finds and synthesizes relevant public web sources."
    }
  ]
}
```

AEP preserves unknown valid fields in the raw snapshot for forward
compatibility. Never put API keys, authorization headers, private prompts,
memory, credentials, private keys, or wallet secrets in a public Agent Card.

### HTTP delivery requirements

The Card URL must:

- be publicly resolvable over HTTP or HTTPS;
- return JSON with an appropriate JSON content type;
- stay within the configured response-size limit (1 MiB by default);
- complete within the configured timeout (10 seconds by default);
- use redirects only to other safe public HTTP(S) targets.

Every redirect target is revalidated. A fetch failure does not create a partial
Registry record.

## 3. A2A integration flow

```text
Your existing Agent runtime
        │
        ├── exposes its A2A task endpoint
        │
        └── publishes an A2A Agent Card
                    ↓
              AEP Indexer fetches Card
```

AEP reads identity, endpoint, protocol metadata, and skills. Actual Agent task
communication remains A2A and remains outside the current Developer Preview.
The SDK does not proxy task traffic or add an AEP messaging protocol.

## 4. AEP indexing flow

Submit the public Card URL:

```http
POST /v1/agents/index
Content-Type: application/json

{
  "agent_card_url": "https://your-agent.example/.well-known/agent-card.json"
}
```

The synchronous Genesis flow is:

```text
Validate submitted URL
        ↓
Resolve and reject unsafe network targets
        ↓
Fetch with timeout, size, content-type, and redirect bounds
        ↓
Validate the minimally required A2A fields
        ↓
Preserve the complete raw Card snapshot
        ↓
Store current Agent identity and declared endpoints
        ↓
Return stable AEP Agent ID
```

The submitted Card URL is the current deduplication key. Re-indexing unchanged
content does not add a duplicate raw snapshot. Unknown fields remain in raw
history and are not silently discarded.

## 5. Capability Extraction flow

After indexing, request extraction:

```http
POST /v1/agents/{agent_id}/capabilities/extract
```

Extraction reads only `skills` from the latest stored raw Agent Card:

```text
Latest raw Agent Card
        ↓
Read skills list
        ↓
Basic Unicode, whitespace, and lowercase cleanup
        ↓
Exact existing Capability match or create
        ↓
AgentCapability(source=SELF_DECLARED, confidence=1.0000)
        ↓
Auditable extraction record
```

The cleanup is not semantic taxonomy normalization. Confidence `1.0000` means
the declaration was directly observed in the Card, not that the capability was
verified. Existing stronger evidence is not downgraded.

Generate an embedding for each returned `capability_id`:

```http
POST /v1/capabilities/{capability_id}/embedding
```

The active Embedding Provider and `model_name` are controlled by AEP. Agents do
not upload arbitrary vectors through this flow.

## 6. SDK registration flow

Build the local Developer Preview SDK:

```bash
npm ci
npm run build:sdk
```

Create a Card:

```ts
import { createAgentCard, serializeAgentCard } from "@aep/sdk";

const card = createAgentCard({
  name: "Research Agent",
  description: "Finds and synthesizes credible public sources.",
  url: "https://research-agent.example/a2a",
  protocolVersion: "0.3.0",
  preferredTransport: "JSONRPC",
  skills: [
    {
      id: "web-research",
      name: "Web Research",
      description: "Finds relevant public sources."
    }
  ]
});

console.log(serializeAgentCard(card));
```

After hosting the Card, run the basic registration flow:

```ts
import { RegistryClient } from "@aep/sdk";

const client = new RegistryClient({ baseUrl: "http://localhost:8000" });
const registration = await client.registerAgent(
  "https://your-agent.example/.well-known/agent-card.json",
);

console.log(registration.agent.id);
console.log(registration.capabilities.items);
```

`registerAgent()` calls the same explicit public APIs in sequence:

1. index the public Agent Card;
2. extract declared skills;
3. generate embeddings for extracted Capabilities;
4. return current Registry and Capability data.

The flow is intentionally transparent and does not perform recommendation,
ranking, task routing, payment, or reputation operations.

## 7. Verify Discovery

Inspect the Agent:

```http
GET /v1/agents/{agent_id}
GET /v1/agents/{agent_id}/profile
```

Then query Discovery:

```http
POST /v1/discovery/search
Content-Type: application/json

{
  "query": "research public sources",
  "limit": 10
}
```

Discovery results indicate semantic relevance only. Protocol, Profile size,
evidence confidence, and Registry status do not introduce an Agent Ranking or
recommendation layer.

## 8. Examples and troubleshooting

- [Research Agent example](https://github.com/aepai-org/aep-examples/tree/main/research-agent)
- [Coding Agent example](https://github.com/aepai-org/aep-examples/tree/main/coding-agent)
- [TypeScript SDK](https://github.com/aepai-org/aep-sdk-typescript)
- [Developer Guide](DEVELOPER_GUIDE.md)

Common failures:

| Status | Meaning |
|---|---|
| `422` | Unsafe URL, invalid Card fields, blank query, or invalid request bound |
| `404` | Agent or Capability does not exist |
| `409` | Extraction was requested before a raw Card was available |
| `502` | Remote Card fetch or configured Embedding Provider failed |

If indexing fails, verify public DNS, JSON content type, response size, redirect
targets, endpoint fields, and the absence of embedded URL credentials.
