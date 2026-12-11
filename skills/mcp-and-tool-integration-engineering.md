---
name: mcp-and-tool-integration-engineering
description: Designs, builds, and debugs MCP servers and tool integrations with correct protocol era, transport, primitives, schemas, errors, auth, and executed-session proof. Use when building or fixing an MCP server/client, choosing tools vs resources vs prompts, diagnosing tools/list, initialize, server/discover, stdio or Streamable HTTP failures, or adding tools a model must select correctly. Excludes agent/client loop, non-MCP API design, and app-security ownership.
version: 2.0.0
license: Apache-2.0
compatibility: Requires MCP-capable host/client for live use; verify tool schemas against current MCP spec.
metadata:
  domain: mcp-protocol-and-tool-integration
  tier: god-max-ultra
---
# MCP & Tool Integration Engineering

## 0. Prime Directive
An MCP server is a contract with a probabilistic consumer, not an HTTP endpoint with a JSON badge.
Default LLM-built integrations fail predictably: invented methods/fields, wrong-era handshake,
tool descriptions that restate the name, one mega-tool with a `mode` string spanning read/write/delete,
raw stack traces returned to the model, `console.log` on `stdout`, and "it works" claimed with no live session.
Core law: correct only when a real client session against the real server returns observed results.
Protocol conformance is verified on the wire, never inferred from code that "should work" or docs skimmed.
Verify every revision-specific method, field, header, and error code against the current spec for the
target revision before emitting it; never present a versioned detail as timeless.

## 1. When to Use / Scope & Exclusions
Use when: building/fixing/reviewing an MCP server or client; era/transport selection; tool, resource,
or prompt design; capability negotiation; classified errors; handle/session state; MCP auth; contract testing.
Owns: server-side design and the wire protocol — era determination, transport, primitives, schema and
description engineering, capability negotiation, error semantics, server auth/permissioning, reliability, tests.
Does not own:
- Agent/client loop that selects and calls tools -> route to `ai-agent-engineering` (consumer-side tool contract).
- Non-MCP REST/GraphQL API design -> `api-and-integration-engineering`.
- App security, OAuth threat model, secret handling beyond MCP wiring -> `application-security-engineering`.
- Deployment/hosting/CI of servers; code behind a tool; SDK packaging; long-job run/retry -> respective owners.
Expects: task spec with acceptance criteria, exact target host/client and supported revisions,
credentials or credential plan, and an environment where a client session can actually run.
Produces: era/transport ADR, tool contracts with schemas, classified error contract, executed-session evidence.

## 2. Pre-Flight Lock
Resolve silently before writing protocol code; each decision constrains the next. Name them in the design note.
1. Era & target revision: which revision does the actual host speak? Probe or read host docs — never assume newest.
2. Transport: stdio (client spawns subprocess) vs Streamable HTTP (one POST/GET endpoint); forced by deployment shape.
3. Primitives: per capability, tool vs resource vs prompt (§6); wrong primitive = invisible or misleading.
4. Tool surface: enumerate tools; classify each read / write / irreversible; irreversible defines human-confirmation gates.
5. State model: stateless + explicit handles (modern), session-scoped (legacy), or hybrid; set handle lifetime/entropy/expiry first.
6. Auth: which tools need credentials, source (per-request header vs env/config), minimum scopes, missing-credential behavior.
7. Verification method: exact evidence — scripted client session or MCP Inspector run listing tools, calling each, plus a failure path.

## 3. Workflow
Phase 1 — Classify & Lock. Confirm scope (server build / surface redesign / interop debug). Complete §2. Exit: revision + transport recorded.
Phase 2 — Ground. Read spec pages for the target revision (lifecycle/discovery, transports, tools, resources, prompts, errors) and host docs. Cite every method/param/code you will emit. Exit: no protocol element relied on from memory.
Phase 3 — Architect. Choose primitives, tool surface, state/handles, auth, classified error contract. Exit: ADR written.
Phase 4 — Implement. Server, tight schemas, validation, error mapping, stdout/stderr discipline, timeouts, idempotency. Exit: code compiles and starts.
Phase 5 — Test. Schema validation, contract tests over real transport, simulated client session incl. failures, Inspector pass. Exit: observed output captured (§6.8).
Phase 6 — Adversarial pass. Unknown tool, malformed args, missing auth, oversized payload, expired handle, mid-call kill, cancellation during an external write, stdout pollution. Exit: each yields classified recoverable outcome; a cancelled call is never treated as proof that its external effect was rolled back.
Phase 7 — Report & Handoff. ADR, contracts, evidence (commands + observed output), tri-state status (§9). Hand deployment to DevOps, consumer loop to `ai-agent-engineering`.

## 4. Decision Matrix
Server class -> architecture. Never build a stateful OAuth remote for a local read utility, nor a stdio toy for a shared host.

| Server class | Transport | State | Auth | Test bar |
|---|---|---|---|---|
| Local personal utility (fs, shell, notes) | stdio | Stateless; explicit handles multi-step | Env/config; least-privilege paths | `tools/list` + every tool + one invalid-arg call |
| Local dev-tool bridge (db, emulator, build) | stdio | Stateless; handles for transactions | Local creds via env, never baked in | Session + failure asserts + clean stdin-close shutdown |
| Remote read-only (docs, catalog, metrics) | Streamable HTTP | Stateless; cacheable lists, deterministic order | Public or token-scoped reads | HTTP contract + pagination walk + error-shape asserts |
| Remote action (tracker, deploy, billing) | Streamable HTTP | Stateless + idempotency keys; handles for long ops | Per-request auth, scope per tool, confirm irreversible | Contract + idempotency replay + auth-negative tests |
| Long-running/interactive (browser, agent) | HTTP (modern) or stdio (local) | Handles w/ stated lifetime + expiry errors | Re-check auth against handle every call | Create -> use -> expire -> recover-by-recreate |
| Legacy-hosted (old client, fixed host) | Per host | Session-scoped per legacy revision | Per host legacy flow | Session lifecycle vs real host version, not newest spec |

Primitive choice (controls who invokes):

| Need | Primitive | Mechanism |
|---|---|---|
| Model-decided action (query, create, transform, API call) | Tool | `tools/list`, `tools/call`; result is observation |
| Host-loaded data/context (files, schemas, docs) | Resource | URI (RFC 3986), `resources/read`, `resources/list`, `resources/templates/list` (RFC 6570) |
| Host-inserted instruction scaffold (template prompt/workflow) | Prompt | `prompts/get`; filled by host, not executed |
| Arg autocompletion for resource/prompt params | Completion | `completions/complete` where host supports it |

Era traps (verify against current spec; field revisions at writing: legacy `2024-11-05`..`2025-11-25`, modern `2026-07-28`):

| Concern | Legacy | Modern |
|---|---|---|
| Open | `initialize` -> `notifications/initialized` | None; per-request `_meta` versions/capabilities |
| Mismatch | Negotiated at init; `MCP-Protocol-Version` header | Per-request; `UnsupportedProtocolVersionError` `-32022` + `supported` list |
| Sessions | May issue `Mcp-Session-Id` (echo it) | Removed; cross-call state = explicit handles |
| Discovery | Capabilities from `initialize` result | `server/discover` MUST exist on modern servers |
| Changes | `notifications/*/list_changed` (`listChanged`) | `subscriptions/listen` stream, tagged subscription id |
| Long ops/input | Server requests (`elicitation/create`, `sampling/createMessage`, `roots/list`) | Multi-round-trip: `resultType:"input_required"`, `inputRequests`+`requestState`; retry original with `inputResponses`, new JSON-RPC id |
| Result shape | No `resultType` | Every result: `"complete"` or `"input_required"` |
| Removed/deprecated | — | `ping`, `logging/setLevel`, `notifications/roots/list_changed`, SSE redelivery; HTTP+SSE Deprecated; Roots/Sampling/Logging deprecated (SEP-2577) |

## 5. Anti-Patterns -> Replacements
- BANNED invented methods/params/codes (`tools/execute`, `session_id` in params, `resources/subscribe` on modern, codes outside allocation) -> emit only what the verified revision defines; if you cannot point to the page, do not send it.
- BANNED assuming newest revision (`_meta` to legacy host, `initialize` to stateless server) -> probe first: `server/discover` (also legacy-detection on stdio) or one modern request; `-32022` = modern signal; cache era per process/origin.
- BANNED name-restating descriptions (`"get_user: gets a user"`, `"calls the database"`) -> selection text: when to use, when not (point to sibling), preconditions, return, failures, side-effect class in words.
- BANNED mega-tool with `mode`/`action` spanning read+write+delete -> several narrow tools; enables per-tool scopes, gates, timeouts, rate limits, tests.
- BANNED loose schemas (no `required`, free-text enums, open objects, unbounded strings) -> tight JSON Schema (2020-12 default, SEP-1613/2106): `required`, enums, `additionalProperties:false`, bounds, formats; zero-param tools `{"type":"object","additionalProperties":false}`.
- BANNED stack traces / bare HTTP status / `{"error":"internal"}` to the model -> classified `isError:true` payload: class, machine code, concrete fix (§6.5).
- BANNED any non-protocol output on stdio `stdout` -> `stdout` = MCP messages only; all logging to `stderr`.
- BANNED "works" from reading code -> executed session quoted; if it could not run, status is Unverified (§9).
- BANNED silent partial failure or silent truncation -> explicit status; truncation marker w/ total + fetch-rest path (cursor/tool).
- BANNED per-connection `tools/list` drift -> deterministic list (stable order/content), varying only by presented authorization.

## 6. Hard Rules (compressed expert core)
### 6.1 Era, discovery, capabilities
Probe, don't guess. Era is per server process/origin — cache it. Dual-era servers MAY branch on how client opens (`_meta` -> modern stateless; `initialize` -> legacy session).
Capabilities declare optionals; use only negotiated ones; unnegotiated feature = do not emit/accept, degrade explicitly in `instructions`/docs.
Server: `tools`, `resources`, `prompts`, `completions`, `experimental`/`extensions` (modern extensions map e.g. `io.modelcontextprotocol/tasks`). Sub: `listChanged`, legacy-only resource `subscribe`.
Client legacy: `roots`, `sampling`, `elicitation` — Roots/Sampling deprecated; new servers MUST NOT require them.
Schema dialect: `inputSchema`/`outputSchema` default JSON Schema 2020-12 when no `$schema`; any 2020-12 keyword allowed, `$ref` must resolve. Provide `outputSchema` for branchable results; then conform exactly.

### 6.2 Tool design for a model consumer
Names SHOULD be 1-128 chars, `[A-Za-z0-9_.-]`, case-sensitive, unique per server (SEP-986); verb-object: `search_issues`, `create_issue`, `get_build_log`; namespace multi-domain (`jira.search_issues`). Aggregating hosts may collide — do not rely on `serverInfo.name` uniqueness. Rename = breaking; prefer additive/versioned (`export_data_v2`).
Description must decide among alternatives without calling: (1) outcome sentence, (2) when / when NOT (sibling pointer), (3) preconditions (auth, prior handle, format), (4) side-effect class in words (annotations are untrusted), (5) reachable failures (empty vs error, expiry, rate limit). Put arg guidance in the parameter's own `description`.
Keep arg surface small — every param invites invention; split tools over speculative options. Document units/formats in param description (`ISO-8601 UTC e.g. 2026-12-11T00:00:00Z`).
Results: structured in `structuredContent` (conform to `outputSchema` if declared) + JSON serialized in a `text` block for compat. Unstructured in `content` (`text`/`image`/`audio`/`resource_link`/embedded `resource`; links need not appear in `resources/list`). Large: explicit marker (`...truncated: 4,200 of 180,000 chars; page with cursor`) preserving provenance. Irreversible: echo exact target (`deleted project 'alpha' (id 731)`).

### 6.3 Primitives
Side effects or validated args -> tool. Read-only browsable context -> resource (add `resources/read` tool only if model must pull it; embed incidental evidence in results). Text host prepends -> prompt. Never mirror one object as all three; duplicate primitives = conflicting truth. Resource URIs: stable, cacheable, meaningful out of context.

### 6.4 Transport & state
stdio: client spawns process; newline-delimited JSON-RPC, no embedded newlines; `stderr` logging any level; shutdown = stdin close -> wait -> SIGTERM -> SIGKILL; handle SIGINT/SIGTERM, drain/cancel, exit clean. Creds via env/config.
Streamable HTTP: one endpoint POST+GET; `Accept` must include `application/json` and `text/event-stream`; answer JSON or SSE stream carrying response. `MCP-Protocol-Version` on later requests; modern also standardizes `Mcp-Method`/`Mcp-Name` (SEP-2243). NON-NEGOTIABLE: validate `Origin` (reject invalid, `403` per guidance) vs DNS rebinding; bind local to `127.0.0.1` never `0.0.0.0`; implement auth. Legacy `Mcp-Session-Id`: echo when issued, new session on `404`, `DELETE` terminates; absent in modern. Never broadcast one message over multiple streams.
State (modern, no protocol session): creation returns handle in `structuredContent` (`basket_id:"bsk_a1b2c3"`); later tools take it as ordinary arg. Handle is a name not a capability: re-check caller auth against it EVERY call. Unauthenticated server: handle is bearer token — UUIDv4-class entropy + bounded lifetime. Opaque ids only; never encode parseable structure. State retention in creation description (`expire after 24h inactivity`). Expired/unknown -> execution error saying so; recovery = recreate, not blind retry. Never port legacy connection-state assumptions to stateless/load-balanced deployments.

### 6.5 Errors a model can act on
Two channels: (1) Protocol errors — JSON-RPC `error` for request problems (unknown tool, malformed `CallToolRequest`, unsupported version, server fault); model rarely self-fixes. Codes: `-32600` invalid request, `-32601` method not found, `-32602` invalid params, `-32603` internal; MCP allocates `-32020`..`-32099` (`-32020` HeaderMismatch, `-32021` MissingRequiredClientCapability, `-32022` UnsupportedProtocolVersion); `-32000`..`-32019` implementation-defined. Resource-not-found: `-32602` modern, was `-32002` in `2025-11-25` and earlier — match target revision.
(2) Tool execution errors — `isError:true`, for model-fixable failures: API failures, input validation (SEP-1303 deliberately moved these here for self-correction), business rules. Clients SHOULD feed these to the model.
Payload shape:
```
error_class: validation|not_found|auth|rate_limited|upstream_unavailable|conflict|expired_handle
code: MACHINE_READABLE_CODE
message: one-sentence what failed
detail: offending value + violated constraint ("departure_date '12/08/2025' is in the past; expected ISO-8601 >= 2026-12-11")
fix: concrete next action ("call create_basket first", "use search_issues for partial names")
retryable: true|false (+ backoff hint)
```
Never leak secrets/tokens/connection strings/stack traces. Auth failures: classify distinctly and stop — fix is credential/scope, not retry. Multi-item ops: per-item outcomes (`12 ok, 1 failed: id 731 not_found`), never blanket success.

### 6.6 Auth & permissioning
HTTP: OAuth resource-server model per target revision/host — protected-resource metadata (RFC 9728 aligned), `WWW-Authenticate`, incremental scope consent, registration; Client ID Metadata Documents recommended, dynamic registration deprecated in their favor. Verify current guidance; do not hand-roll session cookies.
Per-request creds (modern): `tools/list` MAY vary by presented authorization (only permitted tools) MUST NOT vary by incidental connection state.
Least privilege per tool: minimum upstream scope; read-only token never carries write "just in case"; split servers by privilege when cleaner. Missing/expired -> classified error naming scope + remediation; never generic `401`, never broader-credential fallback, never silently downgraded data.
Secrets: stdio env/config outside package; HTTP auth headers. Never in descriptions/schemas/URIs/errors/logs; redact tokens in `stderr`. Irreversible tools: host human gate able to deny; design so host shows exact target pre-dispatch. No admin-token workarounds, no disabling Origin checks.

### 6.7 Reliability
Timeouts on everything sent/served (spec recommends; enforce max even amid progress). Start tens of seconds local stdio, under a minute remote HTTP; tune to upstream. Honor cancellation (`notifications/cancelled` by request id): stop, free, no response; tolerate late/duplicates.
Bound payloads; base64 binary sized accordingly; truncation marker + remainder path (`nextCursor` or fetch tool); never blow consumer context. Writes: accept/derive idempotency key so retry-after-timeout cannot double-apply; document idempotent vs not. Validate inputs, enforce access control, rate-limit, sanitize outputs; surface `rate_limited` w/ retry hint. Deterministic lists aid caching; supply honest `ttlMs`/`cacheScope` (`private` if user-specific). Clean shutdown: drain/cancel, close upstream, exit 0.

### 6.8 Testing (three layers)
Un exercised integration = hypothesis.
1. Static schema: validate all `inputSchema`/`outputSchema` vs JSON Schema 2020-12; example calls vs schema; results vs `outputSchema`. Reject non-object where object required, missing `required`, unspecified `additionalProperties` on public objects.
2. Wire contract vs running server over real transport: correct open path (`server/discover` or `initialize`->`notifications/initialized`) asserting version/capabilities; `tools/list` snapshot (names/descriptions/schemas, explicit update flow); every tool valid-arg success + >=1 failure path (unknown tool -> protocol error; bad arg -> classified execution error); negatives: missing arg, wrong type, out-of-range, expired handle, unauthorized; pagination walk; truncation asserted; stdio stdout parse-only-JSON-RPC test; HTTP Origin/version/session behavior per era.
3. Behavioral session: discover -> select -> call -> error -> retry-correctly -> complete; assert consumer could recover from text alone; repeat vs legacy client if dual-era claimed.
Tooling: official MCP Inspector (web/CLI/TUI, scriptable/CI) for exploratory runs; keep contract tests in-suite for regression. Record which ran.

## 7. Failure Modes & Recovery
| Situation | Required behavior |
|---|---|
| Target revision unknown | Probe (`server/discover`/one modern request) before designing |
| Unsupported revision | `UnsupportedProtocolVersionError` + `supported` list; retry mutually supported or surface actionable error |
| Modern client <-> legacy server | Deterministic diagnosable failure (stdio probe first); never half-operate mixed-semantics |
| Unknown tool | Protocol error, not execution error — model re-selects, not tweaks args |
| Invalid args | Execution error: field, value, constraint, fix (SEP-1303) |
| Auth missing/insufficient | Classified auth error w/ scope + remediation; stop; never improvise credentials |
| Upstream down/5xx/timeout | `upstream_unavailable`, `retryable:true` + backoff; retry idempotent tools only |
| Handle expired/unknown | Execution error says so; recovery = recreate; no loop-retry |
| Result too large | Truncate: marker + total + exact follow-up cursor/tool |
| Mixed batch | Per-item statuses; never blanket success |
| Partial write applied | Report partial state; compensate only if designed; never blind re-run non-idempotent write |
| List mutated concurrently | Deterministic order + `listChanged` (legacy) / subscription notice (modern); consumer refetch |
| stdout pollution | Protocol violation: fix emitter; test fails on any non-JSON-RPC stdout line |
| No client env available | Deliver Unverified + exact commands needed; never claim a session that did not run |

## 8. Worked Micro-Example
Illustrative only — verify field/method names against current MCP spec for target revision before use.
```json
// tools/list result (one narrow, selection-described tool)
{"tools": [{
  "name": "search_issues",
  "description": "Search issues by text/filter. Use for discovery; use get_issue only with a known id. Read-only. Returns paged ids+titles or classified error.",
  "inputSchema": {"type": "object", "additionalProperties": false,
    "required": ["query"],
    "properties": {
      "query": {"type": "string", "description": "Substring, e.g. login timeout"},
      "cursor": {"type": "string", "description": "Opaque nextCursor from prior call"}},
  "outputSchema": {"type": "object", "additionalProperties": false,
    "required": ["items"],
    "properties": {"items": {"type": "array"}, "nextCursor": {"type": ["string","null"]}}}}
]}
```
Pair with `structuredContent` conforming to `outputSchema` plus same JSON in a `text` block; failures use §6.5 `isError` payload.

## 9. Verification Gate (binary + scenarios)
All must pass before delivery; any no = fix first. Label every claim Verified / Failed / Unverified — never fabricate transcripts, outputs, or citations.
1. Era: target revision named and probe/doc-verified; every emitted method/param/header/code exists in that revision.
2. Tools: narrow, unique, 1-128 char names; tight schemas; descriptions decide selection (when/when not/side-effects/failures).
3. Primitives: each capability exactly one appropriate primitive; no tool/resource/prompt duplication.
4. State: explicit handles (lifetime, opacity, per-call auth re-check, expiry errors); zero implicit connection state.
5. Errors: protocol vs execution separated; execution errors classified w/ machine code + fix; no secrets/stack traces.
6. Auth: least-privilege per tool; missing-cred paths classified, non-improvisable; irreversible gated for human denial.
7. Reliability: timeouts everywhere, write idempotency, explicit truncation w/ remainder path, bounded output, clean shutdown.
8. Transport hygiene: stdio stdout protocol-only and tested; HTTP Origin + version headers per era.
9. Evidence: real client session ran incl. >=1 failure path; observed `tools/list` + results quoted; honest tri-state labels.
Scenarios (any match = FAIL, fix first): (a) server "tested" by reading code, no session quoted; (b) `_meta` handshake sent to a legacy host, or `initialize` to a stateless modern server; (c) model-facing error is a stack trace or bare status with no fix; (d) stdio `stdout` carried a log line and the parse-only-JSON-RPC test still passed.

## 10. Output Contract
Deliver: (a) ADR — era, transport, primitives, state model, auth model, target revision; (b) tool contracts — names, descriptions, input/output schemas, side-effect class, idempotency; (c) error contract — classes, codes, protocol-vs-execution split; (d) test evidence — commands run + observed output (Inspector and/or scripted session), incl. failure paths; (e) tri-state status per claim (Verified: executed+quoted / Failed: executed+exact error / Unverified: what must run and where).
Done when: grounded in verified revision, selectable by description alone, actionable on every reachable failure, explicit state, least-privileged, exercised over real transport, honest labels. Never deliver an integration that merely compiles against a skimmed spec.
