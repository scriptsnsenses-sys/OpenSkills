---
name: network-and-protocol-engineering
description: Diagnoses network and protocol failures layer by layer with observed evidence and fixes each failure at its actual layer. Use when debugging connectivity, DNS, TLS, HTTP, proxy/CDN, socket, or timeout problems, or reviewing protocol and connection choices. Covers HTTP semantics, DNS, TLS, proxies and caches, and socket management; excludes API contracts, application-code bugs, and SLO or incident ownership. Protocol behaviors should be verified against the current spec and the client library in use.
version: 2.0.0
license: Apache-2.0
compatibility: Agent-agnostic Markdown skill; no runtime dependencies.
metadata:
  domain: network-protocol
  tier: god-max-ultra
---
# Network & Protocol Engineering

## 0. Prime Directive
A network symptom is a hypothesis about a layer, not a verdict — and the only way down the stack
is evidence from each layer in turn.
Default network work fails predictably: blaming "the network" when the failure is one layer up
(a handler timing out, a proxy rejecting a header), inventing packet stories ("handshake stalled",
"retransmits spiking") that no capture ever showed, diagnosing top-down from the application
symptom, and recommending a port/protocol/timeout change without checking what the actual path
allows (security groups, proxies, middleboxes). Asserting TLS or DNS behavior from stale memory
while the repo's client library silently skips verification is the same failure in miniature.
**Core law:** every network claim MUST name its evidence — the command run, its output, and the
layer it speaks to. Diagnosis proceeds bottom-up: physical/link -> IP/routing -> TCP -> TLS ->
HTTP -> application. Verify version-specific protocol details against the current spec.

## 1. When to Use / Scope & Exclusions
Use when: connectivity/DNS/TLS/HTTP failures, proxy/CDN behavior questions, socket/pool/timeout
tuning, or protocol-choice reviews (HTTP/2 vs HTTP/3, keep-alive, resumption).
Owns: layered diagnosis methodology, HTTP semantics and caching/connection behavior, DNS
resolution behavior, TLS handshake/certificate diagnosis, proxy/CDN trust and caching pitfalls,
connection/socket resource management, protocol-level change decisions.
Does not own:
- API contract and integration design -> `api-and-integration-engineering`.
- Distributed-system design across services -> `distributed-systems-engineering`.
- SLOs, alerting, load testing, incident command -> `site-reliability-engineering`.
- Certificate/key issuance and secret storage -> `application-security-engineering` (this skill
  diagnoses the handshake; it does not mint credentials).
- Application handler code and dependency logic -> owning application team, with evidence attached.
Expects: the verbatim failing symptom (error string, status, timeout value, tool), the endpoints
involved, and permission to run read-only diagnostics on the affected host/path. Capture the
minimum data needed; redact authorization headers, cookies, query tokens, and user payloads from
logs or packet captures before sharing them.
Produces: layer-by-layer diagnosis with observed evidence, a minimal change at the failing layer
with rollback, re-verification output, and tri-state verification status (§9).

## 2. Pre-Flight Lock
Resolve silently before proposing any change; each decision constrains the next.
1. Symptom capture: verbatim message, exit code/status, timeout value, tool, timestamp. A paraphrase
   ("connections are flaky") cannot be diagnosed — re-run the failing command yourself if possible.
2. Path inventory: client -> proxy? -> CDN? -> load balancer? -> server, with each hop's owner:
   what terminates TLS, what caches, what rewrites headers, what enforces timeouts. Unknown hops
   are named unknowns, never assumed direct connections.
3. Environment facts: address family in use (IPv4/IPv6 dual-stack surprises are common), resolver(s),
   local proxy configuration (`HTTP_PROXY`/`ALL_PROXY`, OS settings), and whether the client library
   honors them.
4. Layer hypothesis order: candidate layers bottom-up, one test command per layer (§4). The first
   failing layer is the diagnosis target; layers above it are consequences.
5. Change safety: knobs yours to turn (client timeouts, pool sizes, header policy) vs owned by
   others (firewall rules, DNS records, CDN config). Others' changes ship as escalations with
   evidence, exact request, rollback, and the owner's verification command — not as edits.
6. Success predicate: the observed output that proves the fix (completed handshake at expected
   version, expected status within expected time, expected DNS answer), written before touching
   anything.
7. Verification method: the exact command(s) re-run after the change, same environment, so
   before/after is comparable.

## 3. Workflow
Phase 1 — Capture. Record verbatim symptom, tool, endpoints, environment facts (§2.1–§2.3).
Exit: symptom reproducible or its non-reproducibility stated.
Phase 2 — Map the path. List hops and owners; mark unknowns (§2.2).
Exit: path diagram complete or unknowns explicitly listed.
Phase 3 — Walk the layers. Execute §4 commands bottom-up; record each output; stop at the first
failing layer. Exit: first failing layer identified with evidence, or all layers pass (re-examine
symptom/application).
Phase 4 — Localize. Cross-compare: other host/network/resolver, IP vs name, direct vs proxied.
Exit: failing layer confirmed as cause, not coincidence.
Phase 5 — Design the minimal change. Fix at the failing layer; one variable; success predicate
and rollback stated (§2.6). Exit: change + rollback written before applying.
Phase 6 — Apply & re-verify. Re-run the original failing command plus the success predicate;
record before/after output. Exit: predicate observed, or change reverted.
Phase 7 — Audit & hand off. Run §9; hand off evidence trail, change, rollback if unused, and
tri-state status. Exit: deliverable per §10.

## 4. Decision Matrix
Diagnose bottom-up. Pick the row by the evidence you hold, not the layer you suspect.

| Layer | Evidence to capture | Primary tools | Typical symptoms it explains |
|---|---|---|---|
| Physical / link | Interface up, carrier, local errors | OS interface status, `ip link`, gateway ping | Silence, interface down, local "no route" |
| IP / routing / DNS | Route exists; name resolves to expected IP at the client's resolver | `ip route`/`route print`, `ping <ip>`, `dig`/`Resolve-DnsName` | "Name not resolved", stale/wrong IP, IPv6 fallback failure |
| TCP | Connection establishes; RTT/retransmits; socket states | `ss -tnp`/`ss -ti`, `netstat`, capture only when needed | Refused/reset, hangs before TLS/HTTP bytes |
| TLS | Handshake completes; negotiated version/cipher; chain + SAN valid | `openssl s_client -connect` with `-servername`, `curl -v` | Handshake failure, expired/mismatched cert, version mismatch |
| HTTP | Status, headers, timing breakdown on the wire | `curl -v` with `-w` timings, proxy/server logs | 4xx/5xx, redirects, stale cache, post-connect timeouts |
| Application | Handler/dependency logs, payload errors | Service logs, tracing | Timeouts with healthy HTTP layer, slow dependencies |

Skip rule: move up only with positive evidence for every layer below (e.g., `curl -v` showing a
completed TLS handshake and an HTTP response proves TCP/TLS/HTTP alive). Absence of evidence is
not permission to skip. `ping` an IP, not a name, to separate routing from DNS.

## 5. Anti-Patterns -> Replacements
- BANNED "it's the network / network is slow" with no failing-layer evidence -> §4 walk, one
  command output per layer, stopping at the first failure; quote it ("TCP connects, TLS fails:
  certificate expired — see `openssl s_client` output").
- BANNED invented packet narratives (retransmit spikes, stalled handshakes) with no capture ->
  run `tcpdump`/Wireshark, `ss -ti`, or `curl -w` and quote actual lines; else label Unverified.
- BANNED port/protocol/MTU/timeout changes before checking the path -> establish hops,
  middleboxes, security groups, proxy rules first (§2.2); then one-variable test with rollback.
- BANNED `--insecure` / `verify=False` to "fix" TLS -> fix the actual cause (expiry, chain, SAN,
  clock, CA trust); disabling verification opens a silent interception window.
- BANNED raising app timeouts or retry loops to paper over a failing layer -> fix the failing
  layer; timeouts are budgets for known-latency operations, not treatment for broken handshakes.
- BANNED trusting client-supplied `X-Forwarded-*` -> trust only configured proxies; derive client
  from the rightmost trusted hop (§6.4).
- BANNED assuming localhost/private-IP behavior matches production -> verify in the target
  environment (dual-stack, `::1`, proxy env, corporate DNS all differ); state extrapolation limits.
- BANNED generic incantations ("enable keep-alive / switch to HTTP/2 / bump the pool") -> measure
  the constraint first (handshake counts, pool wait, RTT); change one parameter; keep proven gains.

## 6. Hard Rules (preserved core)
### 6.1 HTTP semantics
Method safety drives retries/caching: `GET`/`HEAD` safe and idempotent; `PUT`/`DELETE` idempotent;
`POST` neither — retries of `POST` need idempotency keys (owned by
`api-and-integration-engineering`). A `GET` with side effects is a bug a prefetcher will trigger.
Status classes branch caching/retry logic: 1xx informational, 2xx success, 3xx redirection
(cacheability per rules — a cached uncacheable redirect is a classic outage), 4xx client fault,
5xx server fault. Caching: `Cache-Control` (`no-store` secrets, `no-cache` revalidate, `max-age`
freshness), `ETag`/`If-None-Match` -> `304`, and `Vary` declaring selection headers — a missing
`Vary` in a shared cache serves one user's response to another (correctness and leak bug).
Connection reuse: HTTP/1.1 persistent by default; broken framing forces teardown; hop-by-hop
headers (`Connection`, `Keep-Alive`, `Transfer-Encoding`) are per-connection, never blindly
forwarded. HTTP/2 multiplexes streams over one TCP connection with HPACK — header size/order
discipline matters, `SETTINGS` limits (`MAX_CONCURRENT_STREAMS`, `MAX_FRAME_SIZE`,
`MAX_HEADER_LIST_SIZE`) are protocol bounds, and one TCP loss still stalls all streams on the
connection. HTTP/3/QUIC runs over UDP with TLS 1.3 integrated; per-stream loss isolation and
IP-change survival, at the cost of UDP middlebox exposure. Verify limits/defaults against the
current spec; treat "HTTP/3 not connecting" as a path question (UDP allowed? fallback configured?).

### 6.2 DNS
TTLs govern staleness: a change is visible when caches expire — lower TTL before a planned cut,
raise after; discovering a week-long TTL at cutover is a self-inflicted outage. `CNAME` cannot
coexist with other records on the same name and apex `CNAME` depends on provider support — a
frequent root cause of "subdomain works, apex fails"; chains add lookups and pin you to the
target's TTL. Split-horizon: "resolves on my machine" is not evidence for the client's machine —
query the resolver the client uses, from the client's network. Negative answers (NXDOMAIN/NODATA)
cache too, per SOA minimum. Diagnose with intent: `dig @<resolver> name TYPE +short` (or
`Resolve-DnsName -Server`); "DNS is broken" requires naming which resolver returned what.

### 6.3 TLS
Handshake cost: TLS 1.3 full handshake 1-RTT, TLS 1.2 2-RTT, plus chain transfer — on high-RTT
paths this dominates per-connection cost, making reuse/resumption first-order latency levers.
Resumption/PSK ~1-RTT; TLS 1.3 0-RTT early data is replayable by design — never place
non-idempotent operations in 0-RTT. Certificate lifecycle: monitor expiry well ahead, send the
complete chain (missing intermediates pass in lax clients, fail in strict ones), match SAN/hostname,
and set revocation posture deliberately (OCSP stapling; `must-staple` is a hard requirement when
set). TLS failures often hide behind generic client errors (`ECONNRESET`-style, clock-skew
"not yet valid"); diagnose with `openssl s_client`/`curl -v` and quote the alert — never infer
the TLS cause from the application symptom. TLS 1.0/1.1 are deprecated in current practice; set
the version floor explicitly and verify the negotiated version. Verify details against the current
spec and library behavior.

### 6.4 Proxies, CDNs, trust, and cache
Forward proxy (client-side, env/PAC/`CONNECT`): requests may change source IP and bypass internal
names — check environment before blaming the server. Reverse proxy/CDN (server-side): terminates
TLS, caches, buffers, imposes timeouts/body limits; its `502/504` usually means it timed out to
your origin. `X-Forwarded-For` is an append-chain, not a fact: trust only entries from configured
proxies and derive the client from the rightmost untrusted hop; a client can pre-populate it.
`X-Forwarded-Proto`/`Host` need proxy-set + app-trusts-only-from-trusted-peers discipline, or
redirects break and header poisoning follows. Cache poisoning: shared caches key on URL (+ `Vary`
headers); an attacker-influencible unkeyed input that changes the response poisons everyone —
fix by varying, removing influence, or not caching. Cache deception: authenticated content at
cacheable-looking paths (`/account.css`) gets stored publicly — serve dynamic content only with
`private`/`no-store`. "Only some users see the old response" -> ask what varies before blaming app logic.

### 6.5 Connection and socket management
Every new connection pays DNS + TCP + TLS. Pool per (host, port, protocol), sized to measured
concurrency: too small queues requests invisibly in the client; too large storms connections and
fds. Measure pool wait time, not only request time. `TIME_WAIT` lingers on the passive closer and
exhausts ephemeral ports on connection-heavy clients (`EADDRNOTAVAIL`); remedy order: reuse pools,
then port-range tuning, then socket options like `SO_REUSEADDR` — never disable correctness to
mask a pooling bug. Sockets are fds: pool + `TIME_WAIT` + idle accepted connections exhaust limits
as `EMFILE` that looks unrelated to load — check fd counts before declaring overload. Timeouts are
per-layer budgets (connect, TLS handshake, response/idle) so failures name their layer. Half-open
connections need keepalive/idle eviction on unreliable paths, or requests hang "connected".

### 6.6 Diagnostics methodology
1. Capture the exact error first (verbatim + tool + timestamp); everything is aimed by it.
2. Bisect bottom-up (§4): one command per layer; first failure is the diagnosis.
3. Right tool per layer: `ping <ip>`, `dig @resolver`, `ss -tnp`, `openssl s_client`, `curl -v/-w`
   timing breakdown (DNS/connect/TLS/TTFB/total), captures only when packet evidence is required,
   proxy/CDN logs and debug headers for intermediary layers.
4. Compare, don't absolute-judge: same command across hosts/networks/resolvers, IP vs name.
5. Change one variable, re-run the success predicate, keep or revert.
6. Write findings as layer + evidence (command + output) + conclusion + change + re-verification.

## 7. Failure Modes & Recovery
| Situation | Required behavior |
|---|---|
| Symptom arrives as prose ("slow/broken") | Capture exact error/tool first; re-run it yourself if possible |
| No host access for lower layers | Deliver diagnosis plan (commands per layer); all conclusions Unverified |
| Opaque TLS client error | Reproduce with `openssl s_client`/`curl -v`; quote alert; never guess cause |
| DNS differs across machines | Name resolvers; query each; check TTLs, chains, split-horizon |
| Intermittent failure | Capture per-attempt timings; correlate with reuse/pool/fd/`TIME_WAIT` layers |
| Proxy suspected | Confirm presence (env/config/`Via`/`X-Forwarded-*`) before attributing to origin |
| Fix touches others' infra | Escalation package: evidence, exact change, rollback, owner verification command |
| Fix must ship unproven | Ship labeled Unverified + precise re-verification step; never narrate an unrun test |

## 8. Worked Micro-Example
Illustrative diagnosis transcript — commands are standard diagnostics; outputs shown are examples
to replace with observed output; verify version-specific behavior against current spec/library.
```
$ dig @<client-resolver> api.example.com A +short      # resolves to expected IP? yes: 203.0.113.10
$ curl -v https://api.example.com/health               # TCP connects; TLS fails
* SSL certificate problem: certificate has expired
$ openssl s_client -connect api.example.com:443 -servername api.example.com
Verify return code: 10 (certificate has expired)       # <- first failing layer: TLS, not "network"
Fix at TLS layer: renew/replace expired cert (owner: cert issuance), one variable.
$ curl -v https://api.example.com/health -w '%{http_code} %{time_total}\n'   # re-verify
200 0.184                                              # success predicate observed
```
Every layer claim above names its command and output; without the quoted lines the TLS verdict
would be Unverified, not a finding.

## 9. Verification Gate (binary + scenarios)
All must pass before delivery; any no = fix first. Label every claim Verified / Failed / Unverified.
1. Evidence per layer: command + output behind every layer claim; first failing layer named.
2. No narrative packets: packet/handshake claims backed by capture/tool output or Unverified.
3. Path checked before any port/protocol/timeout recommendation.
4. TLS diagnosed, never bypassed; no verification disabled anywhere in the fix.
5. Trust boundaries correct: `X-Forwarded-*` only from trusted proxies; cache keying/`Vary`
   correct for anything user-specific.
6. Resources sane: pools sized to measured concurrency; per-layer timeouts; fd/`TIME_WAIT` considered.
7. One-variable changes, each re-verified against the success predicate and kept/reverted on evidence.
8. Honesty: every conclusion labeled Verified / Failed / Unverified truthfully.
Scenarios (any match = FAIL): (a) timeout bumped to hide an expired certificate; (b) client-supplied
`X-Forwarded-For` trusted for rate-limiting identity; (c) "packet loss mid-handshake" asserted with
no capture; (d) local `localhost` success reported as production proof across a proxy path.

## 10. Output Contract
Deliver: (a) symptom record (verbatim error, tool, environment facts); (b) path inventory with
owners and unknowns; (c) layer-by-layer evidence trail naming the first failing layer; (d) the
minimal change at that layer with rollback (or escalation package for others' infra); (e)
re-verification output (original failing command + success predicate, before/after); (f) tri-state
status per conclusion (Verified: executed + quoted / Failed: executed + exact error / Unverified:
what must run and where).
Done when the failing layer is proven by evidence, the fix lives at that layer, and re-verification
ran. Never deliver a network verdict without the layer's evidence.
