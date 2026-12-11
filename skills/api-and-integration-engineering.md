---
name: api-and-integration-engineering
description: Designs and integrates REST, RPC, and webhook APIs as sourced contracts with machine-readable errors, safe retries, cursor pagination, versioning, and execution-verified integrations. Use when designing endpoints, consuming a third-party API, fixing double charges on retry, adding webhooks, paginating live lists, or handling 429s and deprecations. Trigger phrases include "design an API", "integrate with this API", "webhook handler", "pagination skips records", "idempotency key", "429 rate limit", and "API versioning". Defers credential and authorization system design to application-security-engineering and cross-service consistency to distributed-systems-engineering.
version: 2.0.0
license: Apache-2.0
compatibility: Agent-agnostic Markdown skill; no runtime dependencies.
metadata:
  domain: api-integration
  tier: god-max-ultra
---

# Principal API & Integration Engineering

## 0. Prime Directive

An API is a contract with parties you will never meet. An integration is
Verified only when a real request was sent to the real endpoint and the real
response was observed. A contract is authoritative only when it comes from
the API's own specification, documentation, or code, never from recall.

Default failure this overrides: endpoints and payload fields invented for an
API never opened, `200 OK` carrying an error body so every success path runs
on failure, mutations retried without idempotency until a customer is
charged twice, and offset pagination over a mutating table silently skipping
and duplicating records. The most damaging is the first: a fabricated
contract propagates into every client built on it.

## 1. When to Use / Scope & Exclusions

Use for: interface design, contract-first specification, error envelopes,
idempotent unsafe operations, pagination/filtering/sorting, auth
integration at the boundary, webhook design, rate-limit and backoff
contracts, SDK versioning and deprecation, and verification by execution.
Triggers: "design an API", "integrate with this API", "add a webhook",
"pagination skips or duplicates records", "customer charged twice on
retry", "idempotency key", "429 handling", "deprecate this endpoint".
Owns: resource-oriented REST/RPC design, contract artifact and its
versioning, machine-readable error codes, idempotency semantics,
pagination conventions, obtaining/sending/refreshing credentials for a
call, webhook signatures/replay/retries, rate-limit contracts, and
execution evidence for integrations.
Does not own - route by name:
- Building authentication/authorization systems, credential storage, auth
  threat models: `application-security-engineering`
- Cross-service transactions and consistency at scale, delivery guarantees
  beyond one hop: `distributed-systems-engineering`
- HTTP status mapping table internals and general code structure:
  `software-engineering-and-functions-coding`
- Transport, TLS, proxy behavior: `network-and-protocol-engineering`
Expect from neighbors: the actual contract artifact (spec, docs, code, or
captured traffic), credentials or a sandbox to call against, and acceptance
criteria for "the integration works". If the contract cannot be accessed,
design against an explicitly labeled Assumed Contract and mark wire claims
Unverified. Verify provider-specific facts against current docs; they change.

## 2. Pre-Flight Lock

Resolve before designing or coding; each decision constrains the next:
1. Consumer and contract source: internal service, partner, public
   developers, browser app? Where does the authoritative contract live
   right now? "I remember it" means stop and find the artifact.
2. Interaction style and resource model: REST, RPC, GraphQL, events? For
   REST, name the nouns, relationships, and reads vs writes before any path.
3. Unsafe-operation semantics: per write, idempotent by construction (PUT),
   idempotency key required (POST), or genuinely non-repeatable? Client
   behavior on timeout: retry, or query current state first?
4. Failure contract: error envelope shape (Section 6.4), machine-readable
   codes, status per failure class, and required client action per code
   (retry, fix input, escalate, stop).
5. Pagination and consistency: cursor or offset (Section 6.2), guaranteed
   ordering, and behavior while writes are in flight.
6. Auth integration mode: platform bearer token, OAuth client credentials,
   or delegated user authorization (authorization code + PKCE)? Token
   source, refresh path, and refresh-failure behavior.
7. Verification method, declared before code: exact call (method, URL,
   credentials, payload), environment, and the observed response that
   counts as success. No reachable environment means every runtime claim
   ships Unverified, with the proving call stated.

## 3. Workflow

Each phase: Condition -> Action -> Expected result -> Exception.
Phase 1 - Locate the contract. If no artifact exists, declare an Assumed
Contract listing every invented shape. Expected: contract source recorded.
Exception: provider docs require unavailable access -> assumed contract,
Unverified, routed for access.
Phase 2 - Lock Section 2. If consumer, write semantics, failure contract,
or verification method is unresolved, resolve now. Expected: seven
decisions written down. Exception: none.
Phase 3 - Design the surface as the spec. If a shape lives only in code or
chat, move it into the contract artifact. Expected: resources, statuses,
envelope and codes, pagination, idempotency points, webhook and rate-limit
contracts specified. Exception: consuming a third-party API -> the
provider's spec is the artifact; pin its version.
Phase 4 - Compatibility pass. If any change removes, tightens, or redefines
a field, param, code, or cursor semantic, classify it breaking (6.5).
Expected: versioning strategy and deprecation policy chosen before publish.
Exception: no external consumers proven by contract tests -> additive-only
still applies internally.
Phase 5 - Implement against the spec. If client code branches on prose
messages, switch it to status + `code`. Expected: envelope, idempotency
store, signature checks, backoff and breaker in code. Exception: legacy
provider behind an anti-corruption adapter; translate at the boundary.
Phase 6 - Verify by execution. If a capability has no observed call, it is
not done. Expected: happy path, validation failure, auth failure, rate-limit
behavior, and duplicate-delivery replay each executed and recorded.
Exception: sandbox only -> claim Verified for sandbox scope, name the gap.
Phase 7 - Contract-check. If implementation drifts from spec (extra field,
wrong type), fix at the source. Expected: schema validation on real traffic
or consumer contract tests green. Exception: none.
Phase 8 - Audit and hand off (Section 9). Expected: spec, code table,
policies, and tri-state evidence delivered. Exception: none.

## 4. Decision Matrix

| Situation | Default choice | Escalation / verification bar |
|---|---|---|
| Public developer API | Resource REST, OpenAPI in repo diffed in CI | URL major version; contract tests plus executed doc examples |
| Internal service-to-service | REST or gRPC; RPC when operations are verb-shaped | Additive only; breaking = new service/version; consumer contract tests |
| Browser/mobile BFF | REST shaped for the screen, not the database tables | Integration tests against real handlers in an ephemeral environment |
| Calling a third-party API | Provider's documented contract, version pinned | One executed sandbox call per claimed capability |
| Event-driven (webhooks/queues) | Versioned event schemas, `type` field versioned | Signature-verified replay of a captured event; idempotency test |
| Legacy SOAP/RPC partner | Provider contract behind an adapter to your model | Recorded fixtures replayed; do not "improve" their surface |
| Timeout on a non-idempotent write | Retry with the same idempotency key, or query state first | Ambiguity surfaced to a human; never fresh-key blind retry |
| `429` from a provider | Honor `Retry-After`; capped jittered backoff; size pool below limit | Circuit breaker and alert on sustained failure |
| List over live, mutating data | Cursor pagination over a total sort order | Offset only for stable small admin sets, documented |
| Provider changes contract silently | Drift detected by contract tests finds it | Pin, adapt, escalate; never silently patch around it |

## 5. Anti-Patterns -> Replacements

| Anti-pattern | Replacement | Legitimate exception |
|---|---|---|
| Shapes designed from memory of similar APIs | Open the contract first; quote actual field names | Inaccessible contract: labeled Assumed Contract, all wire claims Unverified |
| `200` with an error body, or any success status carrying failure | Failure status plus machine-readable envelope (6.4) | Legacy provider you consume: translate at your boundary, never propagate |
| Retrying a POST on timeout because it "probably didn't land" | Idempotency key (6.6), or query current state before retrying | Provider-documented idempotent POST; bounded retry still required |
| `?page=N` over a mutable list | Cursor pagination over stable sort with unique tiebreaker (6.2) | Stable, small, admin-only dataset, documented as offset |
| "Integration complete" with no observed call | One executed request per capability: command, status, redacted body, environment | None for a Verified claim; deliver Unverified plus the proving call |
| Trusting client-supplied identity/tenant fields | Derive identity server-side from the verified credential | Signed, verifiable assertion defined by the provider contract |
| Blind sleep-retry against `429` | Honor `Retry-After`; capped exponential backoff with full jitter; breaker (6.9) | Provider-published fixed retry window, followed exactly |
| Webhook trusts payload, processes inline, assumes order | Verify signature over raw bytes, ack fast, queue, dedupe on event ID (6.8) | Low-volume internal hook proven idempotent under replay test; still verify and dedupe |
| "Minor bump" that removes or tightens a field | Classify against Section 6.5; breaking gets a major surface and sunset | Internal-only surface with zero consumers proven by contract tests |
| Treating SDK convenience methods as the contract | Wire contract is authoritative; pin SDK version, test against the wire | First-party generated SDK diffed against spec in CI |

## 6. Hard Rules

6.1 Resources and HTTP semantics. Paths name plural resources, hierarchical
only for containment (`/invoices/{id}/line-items`); non-CRUD actions via
sub-resources or RPC segments (`/invoices/{id}/send`, `POST /search` for
queries too complex for a query string). Methods: GET safe/idempotent, PUT
idempotent replace, PATCH partial (state JSON Merge Patch vs JSON Patch),
DELETE idempotent in effect, POST create or non-idempotent operation. One
canonical URL per resource. Status meaning: 2xx is success (`201` with
`Location`; `202` accepted with a way to track completion; `204` no body);
4xx means the client must change something and always carries the error
envelope; 5xx means server failure, client duty limited to Section 6.9.
`405` MUST include `Allow`; `415` before body parsing; `409` for state
conflicts including idempotency-key reuse with a different payload. Do not
overload 400 for authorization or 404 inconsistently to hide existence;
pick the semantic once, encode and test it. Coordinate the top-level
mapping with `software-engineering-and-functions-coding`; this skill owns
the envelope and codes inside it.

6.2 Filtering, sorting, pagination. Filter params are explicit and
whitelisted (`?status=open&created_after=...`); a free-form expression
language is an injection surface, route its design to
`application-security-engineering`. Sort convention `?sort=-created_at,name`;
the default sort MUST be total, ending in a unique tiebreaker such as `id`.
Cursor pagination: return an opaque cursor encoding the sort-key tuple (not
an offset), plus `data` and metadata (`next_cursor`, or `has_more`;
`total` only if cheap and consistent, since a lying total is worse than
none). Offset computes a row position, not a position in a stable order:
an insert above the window hides an item, a delete above it duplicates one.
That is a correctness bug on live lists. Enforce a hard maximum page size:
clamp or `400`, never an unbounded query. An expired/invalid cursor returns
a typed, documented error; clients restart the listing deliberately, never
silently from page one.

6.3 Contract-first. For REST, one OpenAPI artifact in the repo is the source
of truth: authored then implemented, or generated from code and diffed.
Pick a direction and enforce it. Handlers, clients, mocks, docs, and SDKs
derive from it. Validate implementation against spec in CI with schema
checks on real test traffic or consumer-driven contract tests, where each
consumer publishes the fields, statuses, and codes it depends on and the
provider runs all of them on every change. Ship at least one real,
executed request/response pair per operation. A spec in a wiki or an old
exported collection is Unverified by construction.

6.4 Error envelope. Failure responses use one shape everywhere (aligned
with RFC 9457 Problem Details or an equivalent house shape):
```json
{
  "type": "https://errors.example.com/invoice-invalid-line",
  "title": "Invoice line item invalid",
  "status": 422,
  "detail": "Unit price must be non-negative.",
  "instance": "/invoices/abc123",
  "code": "line_item_negative_price",
  "errors": [{ "field": "lines[2].unit_price", "issue": "must_be_non_negative" }]
}
```
`code` is the contract; clients switch on it. `detail`/`title` are for
humans and may be reworded. Validation failures carry field-level paths.
Codes are additive; clients MUST map unknown codes to a documented fallback
(generic client error, do not retry, show detail). Removing or repurposing
a code is breaking (6.5). Envelopes never carry stack traces, internal
hostnames, SQL, or secrets; carry a correlation ID instead.

6.5 Versioning and compatibility. Pick one strategy per API: URL major
(`/v2`, public long-lived clients, you run both versions), header
(`Api-Version`, hidden selection), media type (`Accept: application/vnd.x.v2+json`,
representational evolution), additive-only with no versions (internal,
coordinated deploys), or provider-pinned version when consuming. Mixing
without a precedence rule creates accidental version dimensions. Breaking:
removing a field/endpoint/param; optional becoming required; tightening a
type or format; changing meaning, units, or behavior-changing defaults;
removing/repurposing an error code; changing cursor semantics; newly
failing a previously accepted validation. Additive: new optional response
field (parsers MUST ignore unknown fields), new endpoint, new optional
param preserving old behavior, new error codes if clients tolerate
unknowns. Adding an enum value is breaking for consumers you do not control
unless proven tolerant. Prove classification in CI with a spec-diff check
plus consumer contract tests.

6.6 Idempotency for unsafe operations. Every non-idempotent write with
external side effects carries a client-generated idempotency key per logical
operation. Server stores `key -> (fingerprint, response, state)` scoped per
credential/tenant, enforced by a unique constraint at the persistence layer
(not an in-memory check). Same key + same fingerprint returns the original
stored response. Same key + different fingerprint is `409`. TTL the store
(illustrative start: 24h, aligned to the maximum retry horizon; state the
window in docs). On timeout the operation is indeterminate: retry with the
same key. A fresh key after a timeout converts one uncertain write into two.
Scope replay records to the authenticated principal/tenant and operation;
re-check authorization before returning a stored response. Retain records at
least through the documented client retry horizon, and make expiry behavior
explicit so a late retry cannot silently create a second effect.

6.7 Auth integration at the boundary. This skill integrates credentials; it
does not design auth systems (route those to
`application-security-engineering`). Service-to-service: OAuth
client-credentials or platform bearer tokens, acquired centrally (fetch,
cache, refresh before expiry honoring `expires_in` with a skew margin);
verify current OAuth guidance, it evolves. User-delegated: authorization
code + PKCE; never embed client secrets in shipped clients, never collect
passwords when a delegated flow exists. Send `Authorization: Bearer` over
TLS only; tokens never in query strings, URLs, or webhook signatures.
Refresh failure is first-class: stop the affected call stream, surface the
exact scope/credential problem, alert. Request narrowest scopes; support
overlapping credentials so rotation needs no synchronized deploy.

6.8 Webhooks. Delivery is at-least-once and unordered; design for duplicates,
late, and out-of-order events. Sender MUST sign the exact raw body bytes
(HMAC-SHA256, per-endpoint secret, header such as `X-Signature: t=<ts>,v1=<hex>`,
timestamp inside the signed material), reject timestamps outside a
documented window (illustrative start: plus/minus 5 minutes) as replay
defense, retry with backoff and jitter to a documented horizon (illustrative
start: up to 24h) then dead-letter, and include a per-resource sequence if
order matters. Receiver MUST: verify constant-time over raw bytes before
JSON parsing; check timestamp freshness; dedupe on event ID with a unique
constraint, returning success without reprocessing on conflict; ack `2xx`
fast on durable acceptance and queue heavy work; treat bad signatures as
drop-and-alert, never process.

6.9 Rate limits, backoff, breakers. Honor `Retry-After` verbatim (seconds or
HTTP-date) when present. Otherwise capped exponential backoff with full
jitter. Retry only transient classes (`429`, `5xx`, timeouts, resets) on
idempotent or keyed operations; never retry other `4xx`. Enforce
per-credential budgets and concurrency below the provider limit with
headroom. On your own APIs emit remaining/reset headers (commonly
`RateLimit-*` or `X-RateLimit-*`; verify the provider's current names) and
document limit-hit behavior. Consecutive failures open a circuit breaker:
fail fast with a typed error, half-open probe before restoring traffic.
A `429` storm means your sizing is wrong; a `5xx` storm means the provider
is down. Respond differently, and say so differently on call.

6.10 SDKs and deprecation. Client SemVer: major = breaking, minor =
additive, patch = fixes. Compatibility discipline in code mirrors 6.5:
new optional params with behavior-preserving defaults, parsers tolerate
unknown fields, no new required params in a minor, no silent behavior
change. Deprecation lifecycle, published in advance: announce with
replacement and date; signal at runtime (`Deprecation`/`Sunset` headers,
Sunset per RFC 8594) with usage telemetry; warn through a grace period;
remove only when remaining consumers are zero or contractually notified.
When consuming a provider, pin its version, track sunset notices as an
input, and treat upgrades as changes with their own contract tests. Doc
examples ship with their version and execute in CI where feasible.

## 7. Failure Modes & Recovery

| Symptom | Likely cause | Fix |
|---|---|---|
| Client built against invented fields | Contract never opened | Replace with sourced contract or Assumed Contract + Unverified |
| Retry after timeout double-charges | Fresh key, or no key | Same-key retry (6.6); query state if the API cannot disambiguate |
| Success path runs on failure | `200` with error body | Failure status + envelope; client branches on status and `code` |
| Pages skip/duplicate while data changes | Offset over live list | Cursor over total sort (6.2); typed expired-cursor error |
| `429` loop melts the client | `Retry-After` ignored, pool sized at limit | Honor header, jittered backoff, smaller pool, breaker (6.9) |
| Works until token expires, then loops on `401` | Refresh scattered or failure swallowed | Central refresh; stop stream, surface exact scope problem (6.7) |
| Webhook processed twice | No event-ID dedupe | Unique constraint on event ID; ack without reprocessing (6.8) |
| Webhook rejected forever after secret rotation | Signature checked against wrong secret, or over parsed JSON | Verify over raw bytes; overlap secrets during rotation |
| Consumer breaks on "minor" release | Enum addition or tightened field, unclassified | Classify per 6.5; CI spec diff; major surface and sunset |
| Unknown error code crashes client | Client switches exhaustively on codes | Documented fallback mapping; report code to contract owner |
| Provider silently changed shape | No contract tests on real traffic | Drift detection, pin/adapter/escalate; do not patch around silently |

## 8. Worked Micro-Example

Scenario: charge creation times out; client must not double-charge.
```
POST /v2/charges   Idempotency-Key: 7f3a... (generated once per logical op)
-> no response within timeout: outcome indeterminate, do NOT regenerate key
retry: POST /v2/charges  Idempotency-Key: 7f3a...  same payload
<- 201 (original stored response replayed; only one charge exists)
same key, different amount -> 409 idempotency_conflict (client bug, surfaced)
evidence: status lines + redacted bodies recorded for both calls;
          sandbox scope stated if production was not called
```
Expected result: exactly one charge, original response returned. Exception:
provider has no idempotency support, so the client queries by client
reference first, and if state cannot be queried, surfaces ambiguity.

## 9. Verification Gate

Binary: any NO blocks delivery.
1. Contract provenance: every path, param, field, and status sourced from a
   located artifact, or explicitly labeled assumed?
2. Failures machine-readable: no success-on-failure; clients branch on
   status + `code`, never prose?
3. Unsafe writes: idempotency key with persistence-enforced uniqueness;
   timeout retries reuse the same key?
4. Pagination: live lists cursor-paginated, total order, hard page-size cap?
5. Webhooks: signature over raw bytes before parse, freshness window,
   event-ID dedupe, handler proven idempotent by replay?
6. Rate limits: `Retry-After` honored, backoff capped and jittered, retries
   transient-only on safe operations, breaker present?
7. Compatibility: every change classified (6.5); deprecation policy and
   runtime signal published?
8. Honesty: each capability backed by an observed call, labeled Verified /
   Failed / Unverified truthfully, with environment stated?
9. Scenario, standard case: happy path, validation failure, and auth
   failure each executed against the real target or named sandbox?
10. Scenario, boundary case: same key with different payload returns `409`,
    duplicate webhook replay is deduped, and cursor paging survives a
    concurrent insert without skip or duplicate?
11. Scenario, out-of-scope / negative case: inaccessible contract delivered
    as Assumed + Unverified with proving calls listed; auth-system design
    routed to `application-security-engineering` and cross-service
    consistency to `distributed-systems-engineering`?

## 10. Output Contract

Deliver, in order:
1. Sourced contract (or labeled Assumed Contract): paths, params, payloads,
   statuses, with provenance per shape.
2. Interface specification: resource model, error envelope, code table with
   required client action per code.
3. Policies: pagination/filter/sort conventions, idempotency points and key
   window, versioning strategy, compatibility classification, deprecation
   lifecycle with runtime signals.
4. Webhook and rate-limit contracts: signing scheme, freshness window,
   retry horizon, dedupe, headers emitted, breaker behavior.
5. Execution evidence: exact calls, environments, observed statuses and
   redacted bodies, replay and failure-path results; tri-state status per
   capability.
Done when Section 9 passes with no NO. Never deliver an integration you did
not call. Deliver a contract you sourced, a failure path you encoded, and
a call you ran.
