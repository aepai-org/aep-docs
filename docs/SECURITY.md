≠rá^—f•ñÿ¶{MÏy 'v√Æ∂õ≠# AEP Client Security

## Credential Transport Policy

AEP Developer API keys are bearer credentials. The TypeScript SDK, Python SDK,
Connector Framework, OpenClaw plugin, and Hermes plugin enforce one transport
policy before they create a network request:

1. HTTPS is accepted.
2. Public HTTP is rejected with `HTTPS_REQUIRED`.
3. HTTP development access is accepted only for `localhost`, `127.0.0.0/8`, or
   `::1`, and only after the caller explicitly enables the localhost exception.
4. URLs containing user-info are rejected.
5. Credential-bearing clients do not follow redirects automatically.

The localhost option is intentionally narrow. It does not accept private LAN
addresses, container service names, wildcard DNS, or public endpoints. Use TLS
for staging, production, shared development, and remote runtimes. Keep the flag
disabled by default and never derive it from an untrusted request.

Validation happens before `X-AEP-API-Key` is populated or a transport callback
is invoked. Therefore an unsafe URL cannot receive the credential, including
through a mocked or custom transport.

This policy addresses Pre-Launch Technical Audit finding H-01. It does not
change API authorization scopes, Agent Economy behavior, payment, settlement,
Token flows, or backend endpoint-validation policy.

## Credential Handling Policy

Credential material is accepted only at a client constructor, a local Secret
Provider boundary, or the one-time API-key creation response. SDK and Connector
clients store it in private/internal holders and expose it only to the final
validated transport header injection. OpenClaw connection input objects do not
contain an API-key field. Hermes configuration uses a private slotted holder;
its `repr`, dataclass copy, pickle state, and plugin snapshot contain only
`***masked***`.

The common redactor recursively masks sensitive field names and recognizes AEP
API-key prefixes, Bearer/Basic credentials, Authorization headers, PEM private
keys, secret-like environment assignments, and exact configured secret values.
It is applied to structured and text logs, exception tracebacks, API error
responses, audit metadata before persistence, telemetry/debug structures, and
SDK/Connector error details. Diagnostic status, operation, URL, and non-secret
context remain available.

Credentials must never be placed in Connector configuration, runtime envelopes,
telemetry, exception text, or serializable application state. Custom transports
may receive a credential only in the validated request header and must apply the
same redaction rule to their own logging. Masking is defense in depth; it is not
a substitute for scoped keys, rotation, revocation, or a Secret Provider.

## External Endpoint SSRF Policy

Agent Card fetches, A2A calls, x402 Facilitator calls, and HTTP Connector
Endpoint registration share one fail-closed policy. Before an outbound socket
is opened, AEP parses the URL, rejects user-info and forbidden schemes, resolves
DNS once, and validates every returned address. A mixed public/private DNS
answer is rejected; AEP never selects only the public member of an unsafe set.

The policy rejects localhost names, loopback, private, link-local, reserved or
otherwise non-global addresses, and known instance-metadata names and
addresses. The validated public IP is placed directly in the connection URL.
The original hostname remains in `Host` and TLS SNI, so certificate validation
retains the intended HTTPS identity without a second DNS lookup. Guarded
clients ignore environment proxy settings and close each pinned connection to
prevent a shared-IP connection from being reused under another hostname.

Agent Card redirects are resolved against the original logical URL, then fully
resolved, validated, and pinned again. HTTPS-to-HTTP downgrade and redirects to
private destinations are rejected before a second request. A2A and x402 keep
their stricter existing behavior and reject all redirects. x402 and public
Connector Endpoints remain HTTPS-only; the legacy Agent Card and A2A initial
HTTP compatibility path remains available only for public destinations.

HTTP Connector registration and Setup validate and persist the original public
HTTPS URL but do not open a Runtime connection. Any future Connector transport
must use the same guarded, destination-pinned request path; direct unguarded
outbound clients are not permitted.

This policy closes Pre-Launch Technical Audit finding H-02 without changing
Payment, Settlement, Token, Connector mapping, or Agent Economy behavior.

## Distributed Rate Limit and Trusted Proxy Policy

Every `/v1/*` request is admitted through a Redis-backed fixed-window limiter.
One Lua script atomically creates the counter with a TTL, increments it only
while it is below the configured limit, and returns the remaining window. This
makes the allowance consistent across API replicas and bounds Redis storage by
the active window. Redis is authoritative: exhaustion returns `429` with
`Retry-After`; a timeout or Redis failure returns `503` and never falls back to
process memory.

The global boundary never selects a bucket from caller text. A presented
Developer API key is first verified against active persisted identity; only
the server-resolved API-key record ID (or legacy verified Developer ID) may
select a credential bucket. An invalid or revoked key returns `401` before any
Redis key is created, so rotating forged key strings cannot acquire fresh
allowances. Anonymous routes fall back to the trusted client IP. Raw API keys
never enter Redis. Authenticated Heartbeat service writes use a separate
Agent-ID namespace after API-key authentication, scope, existence, and
ownership checks. Other service-specific limits may use authenticated
Developer IDs through the same identity contract; unverified identity headers
are never trusted.

Registered FastAPI route templates form the route dimension and are hashed to
a fixed-size key suffix. For example,
`/v1/agents/123/runtime` becomes `/v1/agents/{agent_id}/runtime`; all unmatched
`/v1` paths share `/v1/{unmatched}`. User-supplied path segments therefore
cannot create an unbounded key space.

Forwarding headers are accepted only when the immediate socket peer belongs to
`AEP_TRUSTED_PROXY_CIDRS`. A non-trusted peer that supplies `Forwarded`,
`X-Forwarded-*`, or `X-Real-IP` receives `400`. Trusted chains are walked from
right to left to select the first non-trusted address, after which forwarding
headers are removed. Universal CIDRs are rejected. Production Uvicorn disables
its own proxy-header processing; Nginx overwrites `X-Forwarded-For` with
`$remote_addr` and uses a fixed private network address allowlisted as `/32`.

This policy closes Pre-Launch Technical Audit finding H-03. It is application
abuse protection, not a WAF, DDoS scrubbing service, or business-policy change.

## Agent Eligibility Policy

Network participation fails closed unless current database evidence proves an
active Developer owner/profile, active and `VERIFIED` Agent, eligible required
Capabilities, a credential-free public HTTPS A2A/JSON-RPC Endpoint with a
declared protocol version and matching owner/Connector lineage, and a
fresh `HEALTHY` Runtime below its concurrency limit. Public Registration must
be `ACTIVE` when present. Connector-backed Agents require a `REGISTERED` or
`ACTIVE` Connector with an `OPEN` Session; native Agents need no Connector.

Discovery and Candidate projections silently omit ineligible Agents. Protected
writes return a conflict-style eligibility error before mutation. The Router
and API boundary perform a pre-check, the owning Service repeats it, and
durable Workers repeat it again immediately before A2A or x402 effects. Stable
reason codes identify missing identity, owner, verification, Capability,
Endpoint, Runtime, capacity, Registration, or Connector evidence without
exposing credentials.

This policy closes Pre-Launch Technical Audit finding H-04. It adds no Token or
economic capability and does not modify Payment amounts, Settlement terms,
receipt validation, or authorization scopes.
