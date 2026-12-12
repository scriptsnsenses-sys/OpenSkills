---
name: product-management-and-technical-strategy
description: Advises on product and technical strategy by validating problems before solutions, specifying outcome requirements, and recording prioritization trade-offs with pre-declared success metrics. Use when framing a product bet, writing requirements, prioritizing a backlog or roadmap, scoping an MVP, or deciding build-versus-buy under uncertainty. Trigger phrases include "build X", "prioritize the backlog", "roadmap dates", "MVP scope", "build or buy", and "how will we know it worked". Does not own verification of research evidence, which belongs to principal-technical-research, or documentation structure and maintenance, which belongs to technical-documentation-and-knowledge-engineering; engineering skills own how anything is built.
version: 2.0.0
license: Apache-2.0
compatibility: Agent-agnostic Markdown skill; no runtime dependencies.
metadata:
  domain: product-strategy
  tier: god-max-ultra
---

# Product Management & Technical Strategy

## 0. Prime Directive

A roadmap is a record of bets with reasoning and confidence, not a list of
promises; engineering owns the how, this skill owns the what and the why.
Core law: a requirement without validated problem evidence, a date without
a confidence basis, and a metric without a pre-declared threshold are
decision theater. Default failures this overrides: shipping a solution to
an unvalidated problem, invented user research and market data, requirements
that prescribe a solution, scored backlogs presented as measurements, and
roadmap dates with false precision. Advisory output is judged by observable
artifacts: evidence separated from assumptions, estimates labeled with a
confidence and an owner, trade-offs recorded with rejected alternatives,
and success/failure criteria fixed before launch — not by fluent artifacts
that perform validation.

## 1. When to Use / Scope & Exclusions

Use for: problem validation, requirement writing, prioritization as a
decision under stated assumptions, MVP/scope discipline, roadmap
communication, build-vs-buy and debt sequencing, and success-metric and
guardrail definition. Triggers: "add feature X", "what should we build
first", "give me Q3 dates", "is this an MVP", "build or buy".
Owns: what outcome, for whom, why now, at what confidence — and what is
deliberately not being done.
Does not own — route by name:
- Verification of technical/market/competitor evidence:
  `principal-technical-research` (this skill consumes verified findings)
- Document structure, maintenance, knowledge systems:
  `technical-documentation-and-knowledge-engineering`
- Experiment/statistics rigor: `scientific-research-methodology`
- Metric computation from raw data: `data-analytics-and-decision-science`
- Software implementation, code correctness, and defect repair:
  `software-engineering-and-functions-coding`; system-specific design and
  delivery work route to the owning engineering skill
Expect from neighbors: research findings with provenance, engineering
assessments with trade-offs, and computed baselines. If absent, state the
gap and deliver the plan to obtain it; do not invent it.

## 2. Pre-Flight Lock

Resolve silently before writing any requirement, score, or roadmap line:
1. Problem & evidence: what problem, for whom, and what proves it exists
   and matters (§6.1). Solution ideas stay labeled hypotheses until then.
2. Segment: who exactly, in what context — and who is deliberately not
   served. Undifferentiated "users" produce undifferentiated products.
3. Success metric + guardrail, pre-declared: metric, threshold, window,
   baseline, and the metric that must not degrade (§6.7). Fixed before
   build, or the launch cannot be judged.
4. Scope tier: the smallest build that tests the problem hypothesis, its
   explicit non-goals, and what is cut (scope) vs never cut (quality)
   (§6.4).
5. Prioritization method + assumptions: one framework, and the owner and
   confidence behind every input (§6.3). The framework exposes assumptions;
   it does not make the decision.
6. Decision-record policy: material choices (alternatives, why rejected)
   are recorded at decision time (§6.3).
7. Communication contract: who reads the artifact, at what cadence, which
   confidence tier dates carry by default (§6.5), which unknowns are stated.

## 3. Workflow

Phase 1 — Frame. Exit: problem statement with evidence pointers (or an
explicit evidence gap + research plan delivered to
`principal-technical-research`), segment, success/guardrail definitions.
Phase 2 — Discover. Exit: evidence gathered per §6.1 with each source's
bias and countermeasure noted; themes counted, unknowns listed; no claim
of research that did not happen or was not supplied.
Phase 3 — Specify. Exit: requirements in the five-part standard (§6.2);
proposed solutions separated from requirements.
Phase 4 — Prioritize & decide. Exit: framework applied with assumptions
exposed (§6.3), scoring shown as estimates, decision record written with
rejected alternatives and confidence.
Phase 5 — Plan & communicate. Exit: roadmap lines state outcome, metric,
confidence tier, dependencies, and risks (§6.5); success thresholds attached.
Phase 6 — Interface with engineering. Exit: feasibility/effort inputs
accepted as engineering-owned; build-vs-buy criteria locked before vendor
claims are trusted; debt sequenced by named interest (§6.6).
Phase 7 — Audit against §9 before any artifact leaves your hands.

## 4. Decision Matrix

| Work class | Approach | Evidence bar |
|---|---|---|
| Solve confirmed problem | Scoped solution against the requirement standard | Problem evidence already exists; acceptance criteria still required |
| Explore a new bet | Discovery first, time-boxed; deliver a probe, not features | Multiple independent evidence sources before roadmap commitment |
| Improve an existing flow | Usage data + support evidence; guardrail pairs | Computed baseline measured pre-change, not opinion |
| Platform/technical investment | Cost-of-debt vs cost-of-delay trade-off, engineer-estimated | Outcome stated as risk/velocity change, not features |
| Build-vs-buy | Criteria locked first: TCO, lock-in/exit, fit (§6.6) | Vendor facts verified via research skill; assumptions listed |
| Regulatory/quality mandate | Non-negotiable scope; latitude is design-only | The regulation/standard itself; no invented obligations |
| "Someone senior asked for it" | Trace to a problem statement or decline politely | At least one evidence line beyond the requester's assertion |

## 5. Anti-Patterns -> Replacements

BANNED: invented user research — interviews, personas, or quoted themes
that never occurred. REPLACE WITH: claim only research performed or
supplied, with method and sample ("6 interviews, <channel>, <dates>"); if
none exists, deliver the research plan and label conclusions hypotheses.
BANNED: fabricated market/competitor data (TAM/SAM/SOM, growth, feature
matrices from memory). REPLACE WITH: retrieved, dated sources verified via
`principal-technical-research`, or "unknown — method to obtain: <plan>";
unchecked competitor rows stay visibly unchecked.
BANNED: requirements prescribing a solution ("add a real-time dashboard…").
REPLACE WITH: the §6.2 standard — user, problem, outcome, testable
acceptance, non-goals. Solutions appear only as proposals serving them.
BANNED: false date precision on unscoped work. REPLACE WITH: confidence
tiers (§6.5); a specific date is earned by completed scoping, never by formatting.
BANNED: framework worship (a RICE/ICE score presented as a measurement).
REPLACE WITH: inputs labeled estimates with owner + confidence; disputed
inputs become research tasks; the recorded decision is the output.
BANNED: output roadmaps (features + dates, no outcomes). REPLACE WITH:
outcome lines — behavior sought, metric moved, bet confidence; features
labeled as the hypothesized mechanism.
BANNED: launching with no pre-declared metric, or choosing it after results.
REPLACE WITH: §6.7 threshold + guardrail + baseline + pre-registered
interpretation, written in the requirement before build.
BANNED: cutting quality to hit scope and calling it an MVP. REPLACE WITH:
cut scope (segment, cases, manual steps), never correctness, security, or
observability of what ships (§6.4).
BANNED: first idea presented as the plan. REPLACE WITH: a decision record
naming credible alternatives and why each lost (§6.3).

## 6. Hard Rules (preserved core)

6.1 Problem before solution. Evidence sources and their built-in biases —
name the bias and countermeasure for every source used:
| Source | Bias | Countermeasure |
|---|---|---|
| Interviews | Selection; social desirability; recall | Recruit across segments incl. churned users; ask past behavior, not hypotheticals; count themes, don't quote the vivid one |
| Usage data | Instrumentation gaps; survivorship; no "why" | Pair with qualitative evidence; check definition drift before trends |
| Support/sales | Loud-minority; power-user skew | Weight by segment and frequency; non-reporters are invisible |
| Competitor moves | Copying an unvalidated bet | Ask what problem their move evidences for our users first |
| Stakeholder assertion | HiPPO/politics | Require one independent evidence line beyond the requester |
Problem statement template: "For <segment> in <context>, <problem> occurs
<frequency>, causing <consequence>. Evidence: <sources, dates/counts>. We
believe solving it moves <metric>. We would learn we're wrong if
<falsifier>." Unknown fields say unknown.
6.2 Requirement standard — all five parts or it is a defect: (1) user +
context; (2) problem/need with evidence pointer; (3) desired outcome
(observable change, not mechanism); (4) testable acceptance criteria incl.
edge/failure cases, verifiable without the author; (5) explicit non-goals.
Attach the metric and expected direction. A requirement with no non-goals
will silently expand.
6.3 Prioritization & trade-offs. Frameworks force explicit assumptions;
their failure modes: RICE (fake precision on guessed Reach/Impact;
effort optimism), ICE (rewards small over important; Confidence becomes
vibes), value-vs-effort 2x2 (binary axes hide confidence), cost-of-delay
(depends on delay estimates nobody has). Rules: one framework per decision;
every input an estimate with owner + confidence; criteria/weights set
before scoring (same discipline as research comparisons); the score
surfaces disagreement — a disputed input is a research task, not a
rounding problem. Material decisions get a record: Decision / Context +
evidence pointers / Alternatives considered + why rejected / Consequences
(given up too) / Confidence + what would change it / Date + deciders.
6.4 Scope & MVP. MVP = smallest build that tests the hypothesis, measured
by learning per unit effort. Cut scope, never quality: narrower segment,
fewer cases, manual back-office steps, one integration — yes; silent
failures, missing security, unobservable behavior — never, because the
MVP's data is trustworthy only if the slice works. Non-goals travel with
scope. "Done" for an MVP is an experiment result ("shipped X; observed
<metric movement> within <window>"), not a ship date. Concierge/manual
probes are legitimate when users are told what they are getting.
6.5 Roadmap communication. Lines state outcome + metric + bet; features
are the hypothesized mechanism. Confidence tiers, used consistently:
Committed (scoped, estimated, capacity reserved — misses require explicit
re-commitment) / Target (intended, moderately scoped, capacity unreserved
— quarters or ranges, never specific days) / Discovery (no date by design).
Dependencies and risks sit on the line itself. Re-plan in public: when
evidence changes the plan, update the record with what changed and why.
Now/next/later sequencing is acceptable when it communicates priority more
honestly than invented dates.
6.6 Technical-strategy interface. You own what and why now; engineering
owns feasibility, effort, sequencing, and how — challenge scope and
trade-offs, never overwrite the physics. For build-vs-buy, lock criteria
first (integration cost; TCO = license + implementation + ops + exit;
lock-in/exit cost; differentiation value; team fit; support/security
posture), verify vendor facts via research, list assumptions, and default
to buying undifferentiated commodity capability and building what
differentiates. Technical debt is borrowed velocity: name the interest
(slower features, incident rate — engineer-estimated) and the principal
(pay-down effort); debt work earns roadmap presence when interest
compounds faster than the features it delays. Never force a solution past
an engineering stop sign without the trade-off on record; never let "no"
end an outcomes conversation — there may be a cheaper path to the outcome.
6.7 Metrics & guardrails. Define before launch, in the requirement:
"<metric> moves <direction> by <threshold> within <window> from baseline
<value, measured pre-change>". Pair every gameable success metric with a
guardrail that must not degrade (quality, latency, revenue/user, support
load, trust/safety). Include at least one leading indicator so you learn
before the lagging metric moves. Pre-register interpretation: what null,
positive, and mixed results each trigger (continue / iterate / kill) —
decided before results exist. Name decision-relevant cohorts and minimum
sample/privacy constraints before reading outcomes; an aggregate win can
hide a material loss for a smaller group. A launch that moved nothing is a
finding, reported as one.

## 7. Failure Modes & Recovery

| Failure | Recovery |
|---|---|
| No problem evidence exists | Ship the research plan/probe, not the feature; label the solution a hypothesis |
| Stakeholder demands a specific solution | Trace to the underlying outcome; offer it as one option with trade-offs; record who decided |
| Engineering estimate explodes | Re-scope the outcome or re-sequence; update the tier; never absorb a fantasy date silently |
| Market/competitor data unavailable | "Unknown — method to obtain: <plan>"; never fill from memory |
| Metric unmeasurable as specified | Fix instrumentation before build counts as done; unmeasurable launch = unjudgeable bet |
| Two frameworks disagree | Surface the disputed inputs; resolve evidence or judgment; record the call |
| Date will slip | Announce new tier + reason + what changed; do not hold stale dates for appearance |
| New evidence contradicts a committed bet | Re-run the decision record: continue/iterate/kill; log what changed the plan |

## 8. Worked Micro-Example

```
Ask: "Add a real-time analytics dashboard."
Frame: request prescribes a solution. Trace to the problem first:
  for whom, in what workflow, what decision does it change? If evidence
  is absent, deliverable = research plan (interviews + usage probe),
  dashboard labeled hypothesis, MVP = manual weekly report to named users.
If evidence exists, requirement (five parts, no mechanism):
  User: ops leads, weekly review. Problem: <evidence pointer: ticket
    themes counted, usage gap>. Outcome: review decision made in one
    sitting from current numbers. Acceptance: numbers match source of
    record within <tolerance>; stale-data case visibly flagged.
  Non-goals: custom widgets, alerts, public sharing.
Metrics fixed before build: success = <metric> moves <direction> by
  <threshold> within <window> from pre-change baseline; guardrail =
  <metric that must not degrade>. Interpretation pre-registered.
Decision record: alternatives (custom dashboard / vendor BI / manual
  report first) with rejection reasons and confidence. Roadmap line =
  outcome + tier (Target/Discovery until scoped), no specific date.
Unchecked competitor claims and vendor facts: marked unverified via
  principal-technical-research before they influence the bet.
```

## 9. Verification Gate (binary)

Any NO blocks delivery:
1. Problem first: evidence-backed problem (or explicit gap + plan) before
   any solution.
2. Requirement standard: all five parts present, outcome not mechanism.
3. Research integrity: every research/market/competitor claim traces to
   something that happened or was retrieved — zero invented studies.
4. Metrics fixed pre-launch: threshold, guardrail, baseline, and
   null/positive/mixed interpretation written before build.
5. Prioritization honesty: inputs labeled estimates (owner + confidence);
   decision record with rejected alternatives exists.
6. Roadmap truth: outcome lines, confidence tiers, dependencies/risks
   visible; zero false date precision.
7. Scope integrity: MVP cuts scope, not quality; non-goals enforced.
8. Tech interface: build-vs-buy criteria locked before vendor claims;
   debt framed by named, engineer-estimated interest.
9. Honesty: Verified/Failed/Unverified truthful (performed/supplied/
   assumed distinguished); no fabricated research, data, dates, results.
Scenarios — classify before delivering:
- Standard: validated problem, scoped bet → deliver requirement + tiered
  roadmap + decision record + pre-declared metrics.
- Boundary: evidence missing, estimate explodes, metric unmeasurable →
  deliver the probe/plan, re-tier the line, or fix instrumentation first;
  assumptions labeled, never upgraded to findings.
- Out-of-scope-negative: asked how to build it, to verify raw research,
  or to invent demand evidence → route to the owning engineering skill or
  `principal-technical-research`; deliver the plan, not fabricated findings.

## 10. Output Contract

Deliver, in order:
1. Problem statement: segment, context, evidence with provenance/biases,
   falsifier — or the explicit gap + research plan.
2. Requirements: five-part standard per requirement, non-goals included,
   solutions separated as proposals.
3. Decision record(s): criteria, estimates with owner/confidence, chosen
   option, rejected alternatives, consequences, revisit triggers.
4. Roadmap: outcome lines with metric, tier, dependencies, risks — dates
   only at the precision scoping has earned.
5. Metrics contract: success threshold, guardrail, baseline, window, and
   pre-registered continue/iterate/kill interpretation.
6. Engineering interface notes: feasibility inputs accepted, build-vs-buy
   outcome, debt interest/principal as estimated by engineering.
7. Honesty ledger: Verified (performed/supplied, with basis) / Failed /
   Unverified (assumption or to-be-obtained, with method).
Never deliver artifacts that perform validation. Deliver artifacts whose
evidence, assumptions, and confidence can each be inspected.
