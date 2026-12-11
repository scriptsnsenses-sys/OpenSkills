---
name: distributed-systems-engineering
description: "Designs distributed coordination, messaging, and transaction flows under explicit failure models, consistency requirements, and delivery semantics. Use when choosing consistency models, ordering and delivery guarantees, leader election, leases, sagas, outbox, or backpressure. Triggers include partition, duplication, and split-brain concerns in multi-service designs. Excludes single-store transaction design and transport implementation, which belong to sister skills."
version: 2.0.0
license: Apache-2.0
compatibility: "Verify guarantees against current documentation for the chosen coordination, messaging, and storage systems before relying on them."
metadata:
  domain: distributed-systems
  tier: god-max-ultra
---

# Distributed Systems Engineering

## 0. Prime Directive

Design for the failure model, not the happy path. Correctness claims are only meaningful relative to stated assumptions about partitions, message loss, duplication, reordering, crashes, and clock behavior.

A distributed system is a coordination problem under partial failure. Every design decision MUST name which failures it tolerates, which it detects, and which it cannot survive.

## 1. When to Use / Scope & Exclusions

Use this skill for cross-service consistency, messaging semantics, ordering, coordination, distributed transactions, and backpressure design.

Owns: failure models, consistency selection, delivery and ordering guarantees, leader election and lease design, saga and outbox design, and backpressure policy.

Excludes and hands off by name:

- Single-database transactions, indexing, and storage internals belong to `database-and-storage-engineering`. Consume that skill's guarantees; do not redesign the store here.
- Public API contracts, versioning, and integration shapes belong to `api-and-integration-engineering`. This skill defines delivery and consistency behavior behind those contracts.
- Wire protocols, transport behavior, and network-level mechanisms belong to `network-and-protocol-engineering`. This skill assumes a transport and reasons about its observable failures.

Expect from neighbors: concrete access patterns and business invariants, latency and throughput envelopes, and access to the chosen systems' documentation. Produce: failure model, consistency and delivery specification, coordination design, transaction design, and honest verification status.

If the problem is single-node only, stop and hand off. Do not add distributed machinery to a workload with no distribution requirement.

## 2. Pre-Flight Lock

Resolve these decisions before choosing primitives. Each constrains the next.

1. Failure model: partitions, crash failures, message duplication, reordering, and drop; clock drift bounds; whether Byzantine behavior is in scope (usually explicitly out).
2. Business invariants: the exact properties that must hold, stated as checkable claims (for example, a read-after-write requirement for a named field).
3. Consistency requirement per data item: strong, causal, or eventual, derived from the invariant, not from preference.
4. Delivery and ordering per channel: at-most-once, at-least-once, or effectively-once via idempotency plus deduplication; ordering scope where required.
5. Coordination primitive: proven consensus or lease-based election matched to the failure model. Never invent a consensus protocol for production use.
6. Transaction strategy: saga with compensation and outbox, or a narrowly justified two-phase commit, based on step duration and participant coupling.
7. Backpressure and overload policy: bounded queues, producer throttling or load shedding, and overload signals tied to health.
8. Verification method: fault-injection scenarios (partition, loss, duplication, leader kill) and observable pass criteria decided before implementation.

Exit criterion: failure model and invariants written as testable statements. If an invariant cannot be stated observably, the design is not ready to choose primitives.

## 3. Workflow

Phase 1, Classify and lock. Confirm workload class (coordination, messaging, transactions, backpressure) and complete Section 2. Exit when the failure model names tolerated and non-tolerated failures explicitly.

Phase 2, Ground. Read current documentation for every coordination store, queue, and database in the design. Record only guarantees the documentation actually makes, including quorum, durability, and ordering scope. Exit when each guarantee in the design cites an observed source.

Phase 3, Architect. Select consistency, delivery, ordering, coordination, transaction, and backpressure designs from Section 4. Draw participant interactions and failure points. Exit when every invariant maps to a mechanism and every mechanism maps to a tolerated failure.

Phase 4, Implement. Build idempotent consumers, dedup stores, outbox relay, election and lease handling against proven systems, and bounded queues with metrics. Exit when duplicates and retries are demonstrably safe in a local or staging exercise.

Phase 5, Fault-injection test. Execute partitions, message loss, duplication, reordering, leader crash, quorum loss, compensation failure, and overload scenarios. Exit when observed behavior matches the specification or deviations are recorded as failed claims.

Phase 6, Adversarial review. Hunt split-brain paths, unbounded queues, non-idempotent compensation, clock-dependent safety, and exactly-once claims lacking dedup. Exit when each hunted path is closed or declared out of the failure model.

Phase 7, Report and hand off. Deliver failure model, matrices, coordination and transaction designs, backpressure policy, and tri-state status. Hand storage mechanics to `database-and-storage-engineering`, contract shapes to `api-and-integration-engineering`, and transport work to `network-and-protocol-engineering`.

## 4. Decision Matrix

| Decision | Choose | When the invariant requires it | Cost to accept |
| :--- | :--- | :--- | :--- |
| Consistency: strong | Linearizable read-your-write or single-writer authority | Balance-like reads must see latest write; exclusive resources | Quorum-based designs may reject writes without a majority during partitions; state the actual system's availability and latency behavior |
| Consistency: causal | Cause precedes effect visibility | Replies must see their parent; session-ordered actions | Non-causal reads MAY be stale; dependency tracking required |
| Consistency: eventual | Convergence without freshness bound | Like counts, analytics, secondary indexes | Stale reads for an unbounded window; conflicts need a resolution rule |
| Delivery: at-most-once | Do not retry delivery after the defined attempt | Loss-tolerant telemetry where gaps are acceptable | Messages may be lost; state the loss behavior and make any gap detectable if consumers care |
| Delivery: at-least-once | Retry until acknowledged | Loss unacceptable; duplicates tolerable with idempotency | Duplicates guaranteed under failure; consumers MUST be idempotent |
| Delivery: effectively-once | At-least-once plus dedup keys and an effect committed atomically with the dedup record | Reprocessing must not create a second logical result | Only holds within the shared transactional boundary; external side effects need recipient idempotency or reconciliation, plus a retention policy |
| Ordering: per-key | Same-key messages processed in send order | Per-entity state machines | Partitioning by key; hot-key risk |
| Ordering: per-partition | Partition stream processed sequentially | FIFO within a partition suffices | Ordering stops at partition boundaries; say so |
| Ordering: none | Any order acceptable | Independent events | Consumers MUST tolerate reordering |

Two-phase commit decision: reserve for short transactions with few participants that tolerate blocking and coordinator dependence. Prefer saga with compensation for long-running, multi-service flows. Compensation actions MUST be idempotent, ordered in reverse, and designed before the forward steps.

Backpressure decision: bound every queue. Size limits from measured drain rate and tolerable delay, then tune; treat any starting number in examples or vendor guidance as a heuristic to validate, never as a guarantee. Shed or throttle load before memory exhaustion corrupts failure behavior.

## 5. Anti-Patterns → Replacements

| Anti-pattern | Replacement | Exception |
| :--- | :--- | :--- |
| Claiming exactly-once delivery for a plain queue | Specify at-least-once transport plus idempotent processing plus dedup; claim effectively-once effect only with evidence | A vendor effectively-once feature MAY be claimed only after verifying its documented scope and testing it |
| Assuming strong consistency everywhere | Derive consistency per invariant; accept eventual where staleness is harmless | Strong consistency SHOULD be used where the invariant truly forbids stale reads |
| Hand-rolled consensus or leader election | Consume a proven system (for example a Raft-backed store such as etcd) and configure quorum, leases, and fencing per its docs | Prototypes MAY hand-roll for learning, labeled non-production |
| Lease safety based on unsynchronized clocks | Use monotonic checks where the platform offers them, bounded TTL with jitter margin, and fencing tokens validated by the resource | Clock-based leases MAY be used only with measured skew bounds and fencing |
| Assuming messages arrive once and in order | Assume duplication, reordering, and loss; add sequence checks, dedup, and idempotency | Order MAY be assumed only within a documented per-key or per-partition scope |
| Unbounded queues as buffering strategy | Bound queues; throttle producers or shed load; alert on depth as a health signal | Unbounded intake MUST NOT be used for in-memory queues |
| Saga without compensation design | Design each compensation, its idempotency, and its failure escalation before launch | Steps with no meaningful compensation MUST use a different strategy or explicit acceptance |
| "Services will stay in sync" without mechanism | Name the mechanism: replication rule, anti-entropy, reconciliation job, or conflict rule | None. Sync claims without mechanism fail review. |

## 6. Hard Rules

State the failure model in the design document and test only against it. Behavior outside the model MUST be declared undefined, not implied safe.

Make every retried operation idempotent. Carry an idempotency or dedup key from producer through consumer effect, retain dedup records long enough to cover the maximum retry window, and define key collision behavior.

Use quorum for leader election and consensus decisions that guard exclusive resources. Prevent split-brain with epoch or fencing tokens checked by the protected resource; a lease alone, without fencing, does not make a stale leader harmless. Minority partitions MUST refuse writes that require majority agreement.

For cross-service atomicity, write business data and outbox rows in one local transaction, relay asynchronously, and process inbox effects idempotently. Design saga compensations to run in reverse order, survive retries, and escalate to a human-visible dead-letter path after bounded attempts. Justify any two-phase commit with participant count, duration, and blocking analysis.

Bound all queues and concurrency. Monitor depth, lag, dedup hits, lease churn, and compensation failures as first-class health signals. When overload looms, throttle or shed by declared policy; never let backpressure failure present as silent data corruption.

### 6.1 Election, leases, and fencing in operational detail

Separate the failure detector from the safety mechanism. Heartbeat timeouts decide when to suspect a leader; they never by themselves prove the old leader stopped. Safety comes from the quorum decision plus a fencing token the guarded resource checks on every write.

Issue fencing tokens monotonically: each election produces a higher epoch, and the resource rejects writes carrying an older token than the highest seen. Renew leases well before expiry under normal load; choose TTL and jitter margin from measured scheduling and network delays in the target environment, not from copied constants. A holder paused by garbage collection or scheduling delay MUST discover its fence rejection on the next write and step down, never retry blindly.

### 6.2 Outbox relay and dedup retention

Relay outbox rows in commit order where per-entity ordering matters, marking rows published only after broker acknowledgement. A crash between publish and mark MUST result in redelivery, which is safe only because consumers dedup. Alert on oldest unpublished row age; a growing backlog is a delivery failure, not a buffer.

Size dedup retention from the maximum retry and redelivery window of producers and brokers, plus incident investigation time. Expire dedup records only after any possible redelivery of the same key has aged out; premature expiry silently converts at-least-once delivery into duplicate effects. Partition dedup storage by the same key used for ordering so checks stay local and atomic.

### 6.3 Saga execution discipline

Orchestrate or choreograph explicitly; mixing both without a stated owner per step produces untraceable partial states. Persist saga state so a coordinator restart resumes rather than restarts. Bound compensation retries, then escalate with full step history visible to operators. A compensation that cannot succeed automatically needs a documented manual runbook before launch, not after the first stuck saga.

### 6.4 Quorum sizing and membership change

Size quorums for the failures in the model: a majority quorum tolerates a minority of unavailable voters, and adding voters buys fault tolerance only in steps that preserve that property.
Treat membership change as a guarded operation of its own, executed through the consensus mechanism rather than by editing voter lists on individual nodes.
During membership transitions, overlapping old and new quorums MUST still intersect so two leaders cannot both claim majority.

### 6.5 Reconciliation for eventual designs

Eventual consistency requires a stated convergence mechanism and a stated conflict rule per data class.
Valid mechanisms include last-writer-wins with documented clock dependence, merge functions for commutative data, and periodic anti-entropy repair between replicas.
Name the repair interval's observable bound where the mechanism provides one; where it does not, state that staleness is unbounded and confirm the invariant tolerates it.
Log divergence counts and repair lag as health signals.
Silent divergence discovered by users is a design defect, not an operational surprise.

## 7. Failure Modes & Recovery

| Condition | Required action | Expected result |
| :--- | :--- | :--- |
| Network partition | Majority side proceeds where invariants allow; minority refuses guarded writes | No split-brain; availability loss is explicit |
| Leader crash | Elect successor via quorum; fence the old leader with epoch checks | Single active leader resumes work |
| Lease holder crash | Let TTL expire with jitter margin; elect new holder; fence stale holder | Recovery bounded by TTL plus election time |
| Duplicate delivery | Dedup check before effect; acknowledge duplicates without reapplying | Effect applied once |
| Reordered delivery | Sequence or version check per key; buffer or reject out-of-order effects per spec | State machine never applies stale transitions silently |
| Message drop under at-least-once | Retry with backoff and jitter until acknowledged; alert on retention expiry | Eventual delivery or visible dead-letter |
| Quorum loss | Stop guarded progress; surface unavailability; do not degrade to single-node writes | Consistency preserved; outage is honest |
| Compensation failure | Retry idempotently with backoff; escalate to dead-letter and human review | Partial saga state is visible, not hidden |
| Backpressure overflow | Throttle producer or shed lowest-priority load per policy | System degrades by shedding, not by collapse |
| Clock skew beyond bound | Treat time-based safety as void; rely on epochs, versions, and fencing | Safety does not depend on wall-clock agreement |

Recovery rule: on suspected safety violation (dual leaders, lost updates), freeze guarded writes, preserve logs and versions for diagnosis, and resume only after the invariant's enforcement point confirms a single authority.

## 8. Worked Micro-Example

```text
Invariant: an order's payment effect applies at most once.
Channel: at-least-once events, per-order-key ordering.
Producer: writes order row + outbox event (payment_requested, key=order_id) in one transaction.
Relay: publishes to queue; retries with backoff until ack.
Consumer: if dedup_key seen, ack and skip.
          else apply effect and store dedup_key atomically.
Failure drill: duplicate delivery -> second copy acked, no double charge.
Failure drill: leader node partitioned -> minority refuses new payments.
```

Effectively-once comes from dedup plus atomic effect, not from the queue's marketing claim.

## 9. Verification Gate

Binary gate. Any unchecked item blocks a verified claim.

- [ ] Failure model written, with tolerated and excluded failures named.
- [ ] Every invariant observable and mapped to a mechanism.
- [ ] Delivery and ordering claims match documented system scope; dedup present where effectively-once is claimed.
- [ ] Election guards exclusive resources with quorum and fencing.
- [ ] Saga compensations idempotent, reverse-ordered, and escalated on failure.
- [ ] All queues bounded; overload policy implemented and observable.
- [ ] Fault-injection scenarios executed with recorded outcomes.

Scenarios:

- Standard: duplicate delivery is deduped; leader kill elects a successor; outbox relay delivers after a restart without losing events.
- Boundary: partition isolates the minority; guarded writes refuse there while the majority proceeds; healing converges without double effects.
- Out-of-scope negative: tuning a single database's index is handed to `database-and-storage-engineering`; changing a public API's versioning shape is handed to `api-and-integration-engineering`. A design claiming exactly-once from queue configuration alone fails this gate.

## 10. Output Contract / Definition of Done

Deliver: failure model, consistency matrix per invariant, delivery and ordering specification per channel, coordination design, transaction design (saga or justified alternative), backpressure policy, and fault-injection evidence with tri-state labels.

Done only when: invariants are testable; guarantees trace to read documentation; idempotency and dedup cover every retry path; quorum and fencing guard exclusives; compensations are designed and idempotent; queues are bounded with overload behavior; and claimed behaviors were exercised under injected failures or labeled unverified.

Never deliver a design that narrates correctness. Deliver one whose fault-injection results prove the failure-model claims.
