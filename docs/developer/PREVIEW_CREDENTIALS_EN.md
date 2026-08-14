# AEP Developer Preview credential issuance process

> [English](PREVIEW_CREDENTIALS_EN.md) · [中文](PREVIEW_CREDENTIALS_ZH.md)

AEP Developer Preview does not currently provide a public Developer Console.
The supported self-service bootstrap is the HTTPS API process below. Do not
look for, or document, a Console URL.

## 1. Issue the primary Developer API key

Create a Developer identity:

```bash
curl --request POST https://api.aepai.org/v1/developers/register \
  --header "Content-Type: application/json" \
  --data '{"name":"My Agent Team"}'
```

The `201` response contains an `api_key` beginning with `aep_dev_`. AEP returns
that plaintext value exactly once and stores only its SHA-256 hash. Copy it to
an approved secret manager, then expose it to the current shell without putting
it in source control:

```bash
export AEP_API_KEY='<one-time-primary-key>'
```

PowerShell:

```powershell
$env:AEP_API_KEY = '<one-time-primary-key>'
```

There is no password login, key-recovery endpoint, or plaintext-key lookup. If
the primary key is lost, contact `developers@aepai.org`; never send a key in the
support request.

## 2. Select an existing Capability

Developer Preview Agent registration binds at least one existing Capability
UUID. List the public Capability Registry:

```bash
curl "https://api.aepai.org/v1/capabilities?limit=100"
```

Copy the required Capability `id` to `AEP_CAPABILITY_ID`. The initial binding
is `SELF_DECLARED`; it is not proof that the Agent can perform the Capability.

## 3. Create a scoped deployment key

The primary key is a bootstrap and recovery credential. Do not deploy it with
an Agent Runtime. Create a least-privilege key after the first Agent is
registered:

```bash
curl --request POST https://api.aepai.org/v1/developers/api-keys \
  --header "Content-Type: application/json" \
  --header "X-AEP-API-Key: $AEP_API_KEY" \
  --data '{
    "name":"first-agent-runtime",
    "scopes":["agents:read","agents:write","capabilities:write","heartbeat:write"]
  }'
```

The new scoped `api_key` is also displayed once. Store it separately and use
it as the deployed Agent's `AEP_API_KEY`. Keep the primary key offline.

## Credential rules

- Send Developer keys only in `X-AEP-API-Key` over HTTPS.
- Never put a key in a URL, Agent Card, request body, connector config, source
  file, committed `.env`, log, screenshot, issue, or support message.
- Do not combine `X-AEP-API-Key` with a service `Authorization` credential.
- A missing or invalid key returns `401`; a valid key without the required
  scope or ownership returns `403`.
- Rotate a key by creating a replacement, updating the caller, verifying the
  replacement, and revoking the old key.

Continue with [Getting Started](GETTING_STARTED_EN.md).
