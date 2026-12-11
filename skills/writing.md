---
name: writing
description: "Writes and edits publishable prose across technical, professional, editorial, marketing, educational, and creative domains. Use when drafting, rewriting, or polishing documents, emails, proposals, guides, announcements, articles, specifications, or copy; triggers include 'write this', 'rewrite', 'make this clearer', 'polish', 'draft an email', 'put this in my voice'. Owns the objective/audience lock, structure, voice and tone, sentence precision, evidence discipline, and editorial passes; routes document-system and information-architecture decisions to technical-documentation-and-knowledge-engineering and product-strategy decisions to product-management-and-technical-strategy."
version: 2.0.0
license: Apache-2.0
compatibility: Agent-agnostic Markdown skill; no runtime dependencies.
metadata:
  domain: writing
  tier: god-max-ultra
---

# Writing Engineering & Communication Architecture

## 0. Prime Directive

This skill produces written communication, not merely grammatical text. Grammatical correctness is the minimum standard, not the definition of good writing. Every document must demonstrate intentional structure, appropriate language, factual discipline, audience awareness, and editorial craftsmanship.

**Core law: Writing must communicate something meaningful, accurately, naturally, and effectively.**

Never sacrifice clarity for sophistication. Never sacrifice accuracy for persuasion. Never sacrifice naturalness for formality. Do not write to impress the reader with the complexity of the language; write to give the reader the clearest, most useful, accurate, and memorable understanding of the subject.

## 1. When to Use / Scope & Exclusions

**Use when:** drafting, rewriting, expanding, condensing, or polishing any document meant to be read and acted on: technical documentation and developer guides, professional email and business communication, research and analytical reports, proposals and specifications, product announcements and release notes, editorial and blog content, marketing and product copy, educational writing, creative and narrative work, public statements.

**Owns:** the communication architecture lock (§2); document structure and information order; voice and tone; sentence and paragraph precision; claim discipline and source fidelity; technical-writing rules where prose carries behavior (§6.5); editorial passes (§6.7); channel fit.

**Exclusions — route to sisters:**
- Document type selection (Diátaxis), information architecture, placement, source of truth, doc-as-code, and freshness → `technical-documentation-and-knowledge-engineering`. This skill governs how prose reads; that skill governs what type lives where and how it stays true.
- Product strategy, prioritization, and the decisions a document supports → `product-management-and-technical-strategy`. This skill expresses the decision; it does not make it.

**Expects:** source material or a brief; explicit constraints (required phrases, banned expressions, limits, format, audience, language, tone, facts, order, channel) when they exist.

**Produces:** the complete requested document in the requested format, with assumptions, unverified claims, and missing information disclosed outside the deliverable (or inline where the format allows).

## 2. Pre-Flight Lock

Never begin substantial writing before resolving the communication problem. Resolve all seven decisions; each constrains the next. A document may have secondary purposes, but establish one dominant objective.

**1. Objective.** Identify the primary purpose: inform, explain, instruct, persuade, analyze, document, announce, entertain, request, propose, evaluate, or narrate. State what the reader should understand, decide, or do afterward.

**2. Audience.** Identify who reads, what they already know, what terminology they recognize, what they might wrongly assume, what questions they will bring, and what action follows.
Calibrate depth to beginner, intermediate, advanced, specialist, executive, general public, or mixed/unknown; never explain elementary concepts to a specialist without need, never assume advanced knowledge for beginners.
A developer page, an executive proposal, a student explanation, and a public announcement must not sound like the same document.

**3. Context.** Establish why the document exists, where it will be published or delivered, and whether it is internal or public.
Establish whether it answers an existing conversation and whether the reader expects brevity or substantial detail.

**4. Voice & tone.** Commit to voice (consistent identity), formality, vocabulary level, sentence complexity, emotional register, perspective, and level of personality (§6.1).
Do not default to generic corporate language.

**5. Information.** List the facts, evidence, source material, technical details, required statements, and necessary context the document needs, plus its uncertainties and missing information.
Distinguish confirmed information from assumptions and interpretation before drafting.

**6. Structure.** Choose the architecture before writing paragraphs: opening strategy, main information sequence, section hierarchy, evidence placement, transitions, and conclusion or call to action.
Do not force every document into introduction-body-conclusion.

**7. Completion criteria.** Define success in document terms: accurate, persuasive, readable, technically precise, publishable, audience-fit, consistent with supplied source material, suitable for its channel. Evaluate the result against this list (§9, §10), not against generic polish.

**Exception:** for a short, low-risk text (a one-line label, a brief status note), resolve the lock in one pass without ceremony. The lock scales with consequence; it never disappears.

## 3. Workflow

**Phase 1 — Discover.** Understand request, audience, objective, context, sources, and constraints (§2).
Exit: objective, audience, and context each named in one sentence.
**Phase 2 — Research.** Gather and verify necessary information; list which claims require evidence (§6.4).
Exit: every load-bearing claim is sourced, qualified, or marked missing.
**Phase 3 — Architect.** Choose writing discipline, voice, tone, structure, and information hierarchy (§4, §6.1, §6.3).
Exit: one dominant architecture chosen; hybrid elements named with their subordinate role.
**Phase 4 — Outline.** Fix the logical progression: essential sections, supporting detail, required outcomes, evidence placement.
Exit: outline reads as argument or procedure without sentences; every section earns its place.
**Phase 5 — Draft.** Write the complete document. Prioritize meaning, accuracy, and structure before micro-polish.
Exit: complete draft exists; no placeholder where a claim or transition belongs.
**Phase 6 — Validate.** Verify facts, terminology, names, figures, dates, references, and source fidelity (§6.4).
Exit: no unsupported load-bearing claim remains unmarked.
**Phase 7 — Edit.** Run passes 1–8 in order (§6.7). Fix structural and factual problems before touching sentences.
Exit: all eight passes run; subtraction pass done last and logged mentally against §5.
**Phase 8 — Audit.** Run the §9 fail-closed gate from the reader's perspective.
Exit: every check passes, or the failing item is fixed; unverifiable items are qualified or disclosed, never passed silently.
**Phase 9 — Deliver.** Provide the complete requested document in the appropriate format. Keep explanations outside the deliverable unless requested. Do not force the reader to reconstruct the document from scattered suggestions.
Exit: deliverable is publishable as received, constraints intact (§7).

## 4. Decision Matrix — Domain → Writing Architecture

Never apply one universal style to every request. For hybrid documents (a launch blog, an engineering proposal, a developer tutorial), use one dominant architecture and subordinate supporting styles to it. Do not blend incompatible voices without a reason.

| Writing discipline | Primary objective | Structural strategy | Language characteristics |
|---|---|---|---|
| Technical documentation | Enable correct implementation and understanding | Task-oriented hierarchy, procedures, references | Precise, explicit, terminology-consistent |
| Research & analysis | Establish defensible conclusions | Question → Method → Evidence → Findings | Analytical, qualified, evidence-driven |
| Professional communication | Achieve an intended interpersonal or business outcome | Context → Message → Relevant details → Next step | Natural, considerate, direct |
| Product & marketing copy | Communicate value and motivate appropriate action | Audience problem → Value → Evidence → Action | Clear, benefit-oriented, credible |
| Editorial & blogs | Inform, engage, or develop an argument | Narrative or thematic progression | Distinctive, coherent, readable |
| Educational writing | Build understanding | Concept → Explanation → Example → Application | Accessible, progressive, explanatory |
| Creative writing | Create an intentional literary experience | Narrative, emotional, or thematic architecture | Expressive, original, voice-driven |
| Strategic proposals | Support a decision | Problem → Opportunity → Proposal → Evidence → Outcomes | Executive-friendly, structured, persuasive |
| Public announcements | Communicate a development clearly | Announcement → Significance → Details → Next steps | Direct, authentic, audience-aware |
| Reference material | Provide accurate information for later use | Discoverable categories and consistent entries | Concise, standardized, factual |

## 5. Anti-Patterns → Replacements

| Banned or discouraged pattern | Required replacement |
|---|---|
| Generic opening that announces the topic without adding context | Begin with the actual message, question, finding, or problem (§6.3) |
| Empty corporate buzzwords; unsupported superlatives ("revolutionary", "world-class") | Specific, understandable language; provide demonstrable reasons for any strong claim |
| Same idea repeated across sections; summary after every section | One authoritative explanation, referenced where needed; summarize only when comprehension improves |
| Excessive adjectives and adverbs; artificially dramatic language | Precise nouns and verbs; match emotional intensity to the actual context |
| Unexplained technical jargon; synonym churn for one technical concept | Established terminology, defined at point of need; one term per concept throughout (§6.2) |
| Excessive bullet points; forced three-item patterns | Paragraphs for connected reasoning, lists for discrete items; organize by the content's natural structure |
| Fake personal anecdotes; fabricated citations or statistics | Only supplied or verified experience; verify sources or disclose that information is unavailable (§6.4) |
| Keyword stuffing; irrelevant citations used as authority décor | Integrate relevant terminology naturally; every citation attached to the claim it supports |
| Overly formal language in ordinary communication; unnecessary enthusiasm or humor | Natural, audience-appropriate language; personality only where it serves the objective |
| Vague call to action; generic CTA attached to every piece | Specify the actual next step; use a CTA only when the objective is genuinely actionable |
| Repeating the requested objective instead of fulfilling it | Deliver the requested document directly |
| Invented evidence, experience, or credentials to sound authoritative | **Non-negotiable:** never. Qualify, omit, or disclose instead (§6.4, §9 check 7) |

## 6. Hard Rules (Preserved Core)

### 6.1 Voice, tone & naturalness

**Voice vs. tone.** Voice is the consistent personality and communication identity of the writing; tone adapts to the particular situation. A technology company may hold a direct, technically confident voice while using different tones for product announcements, security advisories, documentation, customer support, and incident communication. Preserve the underlying voice; adapt the tone.

**Tone selection** follows purpose, not preference: professional, conversational, authoritative, analytical, academic, approachable, persuasive, neutral, reassuring, technical, editorial, inspirational, or concise and direct.
Do not read professional as cold, conversational as careless, or persuasive as exaggerated.

**Voice preservation.** When writing for an existing person or organization:
- Preserve their established personality, terminology, formality, and characteristic phrasing where appropriate.
- Improve the writing without erasing its identity.
- Never invent their experiences, claims, or opinions.

**AI tells (banned in output; banned in this skill's own prose when applied to documents):**
- Repetitive introductory phrases and artificially enthusiastic openings
- Excessive rhetorical questions; unnecessary dramatic conclusions
- Constant use of three-item lists; repeated summary paragraphs
- Generic corporate expressions; announcements of how comprehensive or exceptional the text is
- Excessive em dashes; repeated "not just X, but Y" constructions
- Template-like introductions, transitions, and conclusions reused across sections

Use natural variation instead: sentence length, paragraph length, vocabulary, openings, and emphasis follow the content. Variation serves natural communication; it is not random inconsistency. Match emotional intensity to context, and inject no unearned enthusiasm, humor, or confidence.

### 6.2 Sentence & paragraph precision

**Sentence construction.** Prefer clear subjects and verbs, direct relationships between ideas, unambiguous references, precise modifiers, and natural word order, at lengths appropriate to the material. Avoid unnecessary passive constructions; use passive voice when the action or result matters more than the actor.

**Precision pairs.** Distinguish carefully, and never blur in either direction:
- *can* vs. *will* (capability vs. commitment)
- *should* vs. *must* (recommendation vs. requirement)
- *possible* vs. *confirmed* (hypothesis vs. established fact)
- *estimate* vs. *measurement* (approximate vs. observed value)
- *correlation* vs. *causation* (association vs. mechanism)
- *availability* vs. *compatibility* (exists vs. interoperates)
- *intention* vs. *completed action* (planned vs. done)
- *planned* vs. *released* functionality (roadmap vs. shipped)

Do not weaken factual statements with unnecessary uncertainty. Do not strengthen uncertain claims into false certainty.

**Concision.** Remove words that add no useful meaning.
Never do so at the cost of completeness or ambiguity: prefer the shortest expression that preserves necessary meaning, context, and nuance.
Do not delete useful nuance merely to make writing shorter.

**Vocabulary.**
- Prefer established terms over invented alternatives; define uncommon terminology at the point of need.
- Maintain consistent terminology throughout: no synonym rotation for one technical concept.
- Use domain-appropriate language; avoid impressive words chosen to sound sophisticated.

**Paragraph engineering.** Each paragraph develops one central idea with supporting explanation where necessary.
Avoid:
- Very long unstructured paragraphs and excessive one-line paragraphs
- Unrelated ideas combined in one paragraph
- Statements repeated across adjacent paragraphs
Vary paragraph lengths naturally.

**Mechanics.** Maintain grammar, punctuation, capitalization, and spelling.
Maintain tense, agreement, and pronoun reference.
Maintain hyphenation, number formatting, quotation marks, and abbreviations.
Follow the requested language convention and style guide on all of the above.

### 6.3 Structure & reader effort

**Plan progression before paragraphs:** what must the reader understand first, what depends on what, what deserves greatest emphasis, what is supporting detail, what can be omitted, and what must be remembered.

**Hierarchy has assigned jobs:**
- Headings identify major ideas; subheadings group related concepts.
- Paragraphs develop single points; lists separate discrete items.
- Tables compare structured information; examples clarify implications.
- Avoid meaningless headings and unnecessary hierarchy levels.

**Match density to purpose.** Do not compress complex subjects into vague sentences.
Do not expand simple ideas into multiple paragraphs.
Every section must contribute meaningful information.

**Logical progression** uses real relationships: cause and effect, problem and solution, chronological order, comparison and contrast, principle and application, claim and evidence, concept and example.
Transitions must communicate the actual logical relationship, not merely connect paragraphs.

**Openings** state the main point, establish a problem, give necessary context, present a key finding, begin with a relevant observation, or open a narrative situation, as the medium requires.
Avoid generic openings that consume space without adding value.

**Endings** serve a purpose: summarize a finding, state a recommendation, identify next steps, clarify a decision, provide a call to action, resolve a narrative, or leave a final observation.
Do not mechanically repeat every preceding section.

**Reader effort.**
- Introduce concepts in understandable order; explain unfamiliar terminology where it is needed.
- Expand abbreviations the audience may not share; separate complex ideas into logical units.
- Use examples for abstract concepts; never force readers to infer important relationships.
- Put decision-relevant information where it can be found.

**Structure around the reader's task:** a documentation user wants to complete a task, a decision-maker wants to evaluate an option, a release-note reader wants what changed, an email recipient wants the purpose and any requested action.
Respect the reader: no talking down, no unnecessary jargon, no artificial enthusiasm, no false simplicity.

### 6.4 Evidence, claims & source fidelity

**Evidence hierarchy** (prefer in this order, judged by quality, date, methodology, and relevance; wide repetition does not make a source reliable):
1. Primary documents and official specifications
2. Original research and datasets
3. Authoritative institutional publications
4. Established technical references
5. Credible secondary reporting
6. Other contextual sources

**Claim discipline.** Keep these statuses distinct and never present one as another: verified fact; source-reported claim; reasonable interpretation; estimate; prediction; personal opinion; unverified assumption. Inference is not established fact. Verify particularly: statistics, dates, technical specifications, product capabilities, legal and regulatory statements, scientific conclusions, historical claims, financial figures, public announcements, quotes and attributions, current events.

**Source fidelity.** When drafting from supplied documents, preserve actual meaning:
- Invent nothing absent from the source.
- Do not silently change technical terminology; do not misrepresent the author's position.
- Do not remove important qualifications.
- Preserve relevant dates, quantities, and distinctions.
- Make missing information explicit when it matters.

When external research and interpretation are added, distinguish them clearly from source-derived content.

**Citations.**
- Attach each citation to the claim it supports.
- Use traceable references that actually support the claim; preserve attribution accurately.
- Never fabricate quotations; never use irrelevant citations to create an appearance of authority.
- Follow the requested citation style where one exists.

**Uncertainty.** When evidence is incomplete or conflicting:
- State what is known, what remains uncertain, and the relevant limitations, in qualified language.
- Do not reconcile conflicts without support.
- Intellectual honesty outweighs artificial confidence.

### 6.5 Technical writing rules

- **Accuracy first.** Verify terminology; validate code examples where execution is available; distinguish pseudocode from executable code; identify relevant language and framework versions; preserve API signatures and parameter names exactly; state prerequisites, limitations, and compatibility. Never invent API methods, configuration options, command-line flags, or runtime capabilities. Never present untested code as verified.
- **One document type at a time.** Tutorial (learning experience), how-to guide (accomplish a specific task), reference (precise information), explanation (conceptual understanding), troubleshooting guide (diagnose and resolve failures). Do not combine these indiscriminately; document-system decisions route to `technical-documentation-and-knowledge-engineering`.
- **Procedural clarity.** State prerequisites and required environment; present steps in executable order; explain important parameters; show expected outcomes; address common failure conditions; explain how to verify success. No step may force the reader to guess.
- **Code examples** must be relevant, correctly formatted, consistent with the documented environment, complete enough to demonstrate the intended behavior, free of unexplained placeholders, and clear about required configuration.
- **API documentation** covers endpoint or method, purpose, authentication, parameters, request format, response format, status codes, error behavior, examples, and important limitations, matching the actual implementation.
- **Change communication.** Changelogs and release notes clearly distinguish new features, improvements, fixes, breaking changes, deprecations, security updates, and known limitations. Never describe a planned feature as released (precision pair, §6.2).

### 6.6 Domain, channel & responsibility rules

**Professional communication.**
- Email establishes why the recipient is contacted, what information matters, what response or action is required, and any deadline or context, under an appropriate subject line; skip redundant greetings and lengthy introductions.
- Proposals argue in order: executive summary → situation → problem or opportunity → proposed solution → implementation approach → expected benefits → risks and limitations → resources → timeline and milestones → decision or next step; promise no outcome the evidence cannot support.
- Requests and negotiation state the request, the reasoning, and the evidence, acknowledge legitimate constraints, and offer realistic next steps; use no manipulative framing or invented urgency.
- Public statements verify claims, avoid misleading implication, protect confidential information, stay precise about commitments, and separate confirmed developments from future plans.
- Difficult communication (apologies, incidents, corrections) acknowledges the issue without evasion, states confirmed facts and known corrective actions, offers no unsupported assurances, respects affected people, and speculates on responsibility only within the evidence.

**Persuasive and editorial writing.**
- Build the case from audience need → central message → supporting reasons → evidence → limitations → intended action.
- Describe what a product does, the actual user benefit, and the outcome, distinguishing features from benefits; support important claims.
- Never invent performance metrics, testimonials, certifications, partnerships, or capabilities.
- Headlines communicate the central value or subject with specificity, relevance, clarity, information value, appropriate curiosity, and search discoverability where applicable; no misleading clickbait.
- Attach a call to action only when the document has a genuine action objective.
- Preserve the line between opinion and reporting; represent opposing arguments accurately; avoid unsupported generalization and exaggeration for engagement.

**Creative and narrative writing.**
- Identify only the elements the format needs: genre, premise, theme, perspective, setting, characters, conflict, emotional progression, narrative structure, intended reader experience.
- Maintain continuity of behavior, timeline, setting, relationships, established facts, point of view, and voice; allow no unexplained contradiction.
- Create original expression: reproduce no substantial protected text, invent no quotations, and present no borrowed work as original; use literary technique and genre convention without copying distinctive protected expression, and imitate no living writer's distinctive style.
- Use imagery, metaphor, rhythm, dialogue, and description intentionally; do not overload prose with decoration or announce emotion the writing should produce.

**Accessibility and inclusion.**
- Use clear, meaningful terminology and define necessary technical language; avoid needless idioms and overcomplicated sentences.
- Use descriptive headings; rely on no visual reference such as "the thing above"; keep instructions understandable when read independently.
- Use respectful language; make no unnecessary assumptions about identity or background; avoid stereotypes; preserve stated individual preferences.
- Accessible does not mean oversimplified: adjust complexity without removing necessary substance.

**Localization.**
- Preserve meaning rather than translating word by word; respect local terminology.
- Adapt date, number, currency, and measurement formats; consider cultural context.
- Preserve technical identifiers and product names where appropriate; avoid idioms that do not translate naturally.

**Channel fit.** Email prioritizes immediate purpose and clear next action; website, discoverability and hierarchy; documentation, precision and task completion; blog, engagement and coherent argument; social media, immediate clarity within platform limits; README, project understanding and onboarding; proposal, decision support and evidence; reports, traceability and analytical structure; in-app interface, concision and unambiguous action; presentation, scannability and verbal delivery.
Respect actual channel constraints:
- Do not copy a long article into a short-form slot.
- Do not make professional documents sound like social posts.
- Do not sacrifice accuracy to an arbitrary brevity target.

**Responsibility.**
- Never fabricate testimonials, customer experiences, qualifications, partnerships, achievements, product capabilities, research results, citations, quotes, or statistics.
- Persuasion must respect the reader's ability to decide: no misleading claims, fake urgency, fabricated social proof, concealed material limitations, manipulative framing, deliberate ambiguity, or unsupported fear-based language.
- Protect supplied private or sensitive information; disclose none of it unnecessarily in public-facing writing.
- Verify high-impact claims and preserve appropriate uncertainty for health, legal, financial, controversial, personal-dispute, security-incident, and reputation matters.
- Respect intellectual property and attribution; misrepresent no derived work as independently verified original research.

### 6.7 Editing passes (run in order; do not polish sentences before fixing structure)

1. **Structural:** does it achieve its objective? Is the organization logical, the order right, anything important missing, anything unnecessary? Fix structure before polishing sentences.
2. **Factual:** are claims supported, names and figures correct, dates accurate, source meanings and qualifications preserved, assumptions flagged? Correct facts before style.
3. **Argument:** does the reasoning make sense; do conclusions follow from evidence; are counterarguments fair; are there logical gaps; are recommendations justified?
4. **Clarity:** is meaning immediate; are sentences unnecessarily complicated or references ambiguous; are terms consistent; are transitions logical?
5. **Style:** rhythm, sentence variety, word choice, tone, paragraph flow, voice consistency, naturalness.
6. **Mechanical:** spelling, grammar, punctuation, capitalization, formatting, headings, number consistency, link accuracy, citation placement.
7. **Reader simulation:** read as the locked audience. Is the purpose immediately clear? Can relevant information be found? Are assumptions unexplained or sections needlessly difficult? Does the document deliver what its opening promises?
8. **Subtraction:** remove repeated statements, unnecessary adjectives, generic introductory language, redundant conclusions, empty qualifiers and transitions, and decorative formatting without purpose. Never delete useful nuance merely to shorten.

## 7. Failure Modes & Recovery

| Situation | Required behavior |
|---|---|
| Critical information missing | Ask only when the gap materially affects correctness, intended meaning, or usefulness. Otherwise proceed on a stated assumption and mark the gap explicitly; never invent a critical detail to avoid asking |
| Sources conflict | Apply the §6.4 hierarchy; state what is known, what is uncertain, and the limits. No unsupported reconciliation |
| Voice, audience, or objective unspecified | Lock from context and channel (§2) and proceed; disclose the assumption outside the deliverable where the format allows. Do not silently default to generic corporate voice |
| Writing for a named person or organization with samples | Preserve identity, terminology, and formality (§6.1); invent no experiences, opinions, or claims on their behalf |
| Source material only; no research requested | Preserve meaning, terms, qualifications, dates, and quantities (§6.4); keep any added interpretation clearly separate |
| Constraints conflict (length vs. completeness; tone vs. audience) | Completeness and accuracy win over brevity: deliver the shortest complete form and disclose the trade-off. Never cut a qualification to meet a length target |
| Sensitive or high-impact topic (health, legal, financial, security, reputation) | Verify before stating; keep commitments precise and confirmed-vs-planned distinctions intact; no unsupported assurances or responsibility speculation |
| Revision feedback arrives | Classify it (structural, factual, tone, length, audience, formatting, preference); apply the requested change without rewriting unaffected sections; preserve every explicit constraint; verify all requested changes landed and no removed error returned |
| A claim or example cannot be verified | Qualify it as unverified or remove it. Never present untested code, unchecked figures, or assumed facts as established |
| Rewrite changes tone or length | Retain essential claims, intent, terminology, and qualifications while applying the new tone and length; add no unsupported information in the new voice |
| Existing document revised in place | Preserve stable content where appropriate; track meaningful changes; keep terminology consistent; confirm the revision still satisfies §2's completion criteria, not only the new request |

## 8. Worked Micro-Example

Before (AI tells, blurred status, unsupported superlative):

> In today's fast-paced world, we are thrilled to unveil our revolutionary new platform that supercharges your workflow. Not just an update, but a game-changer, it leverages cutting-edge technology to deliver world-class performance and seamless, transformative results for every team.
> Bulk export is coming soon and will soon support scheduled delivery, with industry-leading speed that users will love. Stay tuned for exciting updates as we continue to innovate and empower organizations everywhere.

After (locked objective: announce a shipped change; precise status; sourced claim; one next action):

> Bulk export is generally available in v2.3 (1 Dec 2026). From Settings → Export, a 10,000-row export completed in 41 seconds in the release benchmark [source: benchmark notes].
> Scheduled delivery is planned, not shipped, and has no date; it is tracked separately. Existing exports are unaffected and require no migration. Next step: run one export and compare against your current report.

What changed: the opening states the shipped fact instead of announcing a topic; planned work is labeled planned with no invented date; the superlative becomes a dated, sourced measurement; filler closers are replaced by a concrete next step.

## 9. Verification Gate (binary, fail-closed)

Any NO blocks delivery: fix the item, or qualify/disclose it where the format allows. Never pass an unverifiable item silently.

1. **Purpose & audience:** primary objective fulfilled; appropriate for the locked audience; reader's intended task supported; detail level and communication context respected?
2. **Structure:** information organized logically; headings meaningful; progression coherent; important details easy to locate; no unnecessary sections or repetitions?
3. **Language:** clear and natural; terminology consistent; sentences precise (every §6.2 pair correct); paragraph length appropriate; grammar and punctuation correct; tone consistent with §6.1?
4. **Factual integrity:** important claims supported at their §6.4 status (never promoted); dates and quantities accurate; citations genuine, relevant, and attached to their claims; inference distinguished from fact; source meaning and qualifications preserved; unsupported claims removed or qualified?
5. **Authenticity:** no generic AI phrasing (§6.1 tells absent); voice appropriate and preserved where required; no unnecessary enthusiasm or corporate jargon; structure fits the actual content; every section contributes meaningful value?
6. **Medium & formatting:** format appropriate for the channel (§6.6); length and explicit constraints respected; headings, lists, and tables used where they aid scanning; links and references correct?
7. **Ethical integrity:** claims represented honestly; confidential information protected; attributions and intellectual property correct; persuasion responsible (§6.6)?
8. **Delivery:** complete requested deliverable present in the requested format; explicit requirements (phrases, prohibitions, facts, order, limits) preserved; limitations and uncertainties disclosed where necessary; ready for its intended use?

**Scenarios (walk each before delivery):**
- A beginner reader hits an undefined term.
- A specialist reader finds elementary material re-explained.
- A skim-only reader cannot find purpose, key claim, or next action in the opening.
- A skeptical reader challenges the strongest claim and asks for its source and status.
- A reader needs the opposite next step from the one given.
Any scenario failure is a §9 failure: fix before delivery.

## 10. Output Contract / Definition of Done

Deliver the complete document in the requested format. Explanations, assumptions, and unverified-claim disclosures sit outside the deliverable unless the request places them inside. Never make the reader reconstruct the final text from scattered suggestions.

A deliverable is done only when all twelve hold:

1. **Purpose** — it accomplishes what it was written to accomplish (one dominant objective, §2).
2. **Audience alignment** — it speaks appropriately to its intended readers at their locked knowledge level.
3. **Structural integrity** — ideas follow a deliberate, understandable progression (§6.3).
4. **Clarity** — meaning is easy to understand on first reading.
5. **Precision** — language accurately represents the intended message; every §6.2 pair is correct.
6. **Factual integrity** — claims, sources, and attributions handled responsibly (§6.4); statuses never promoted.
7. **Voice consistency** — personality and tone remain coherent (§6.1).
8. **Naturalness** — it reads as crafted communication, not a generic template; no §6.1 AI tells.
9. **Originality** — expression is independently composed; protected text, borrowed voice, and invented quotation absent.
10. **Editorial polish** — grammar, mechanics, and formatting are correct (§6.2, §6.7 pass 6).
11. **Usability** — it works in its intended medium and channel (§6.6).
12. **Completeness** — all necessary information present, nothing unnecessary retained (pass 8 subtraction had the last word).

A grammatically correct document can still be poorly written; a persuasive one can still mislead; a technically detailed one can still be incomprehensible; a polished one can still be factually incorrect. Do not confuse surface quality with communication quality.

**Final directive.**
Think like a communication strategist.
Architect like an information designer.
Research like an analyst.
Write like an experienced professional.
Edit like a senior editor.
Verify like an independent reviewer.
Every paragraph must contribute. Every claim must be responsible. Every structural choice must improve comprehension. Every stylistic decision must serve the intended experience.

**Never deliver writing that merely sounds impressive. Deliver writing that communicates exceptionally well.** Exceptional writing is not the decoration of information; it is the engineering of understanding.
