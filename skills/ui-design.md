---
name: ui-design
description: Designs and builds production interface visuals and interaction architecture for web apps. Use when creating or revising screens, components, design tokens, responsive layouts, motion, or accessibility; triggers include 'design this page', 'make it look professional', 'dashboard UI', 'landing page', 'fix this layout', 'dark mode'. Owns archetype selection, token systems, visual physics, and interaction states; delegates functional correctness and backend logic to software-engineering-and-functions-coding.
version: 2.0.0
license: Apache-2.0
compatibility: Agent-agnostic Markdown skill; no runtime dependencies.
metadata:
  domain: ui-design
  tier: god-max-ultra
---

# UI Design — Principal Design Engineering & Interface Architecture

## 0. Prime Directive

Default LLM UI output fails from statistical mode collapse: generic Tailwind grays, equal padding everywhere, card-wrapped content, glowing violet gradients, loose display typography, and non-functional chrome. This skill overrides default visual priors with deterministic design-engineering physics, optical math, and domain-specific architecture.

**Core law:** Never emit code before executing the Phase 1 architecture lock (§2). Every line of markup, CSS, and state logic must trace back to that specification.

## 1. When to Use / Scope & Exclusions

**Use when:** creating or revising a screen, component, layout, token system, theme (light/dark), motion treatment, responsive behavior, or accessibility pass; fixing generic, card-soup, or non-functional interface output; choosing a visual archetype for a product.

**Owns:** archetype and density selection, luminance polarity and hue temperature, tokenized surface/ink ladders, typographic stack and scale, primary structural primitive, interaction completeness (states, keyboard, real logic), responsive reflow, accessibility invariants, and presentation-layer code discipline.

**Exclusions — route to sister:**
- Functional logic, data fetching, API contracts, backend behavior, and whether client state is *correct* (as opposed to correctly presented) → `software-engineering-and-functions-coding`. This skill owns how the interface looks and behaves; that skill owns whether the underlying logic works.

**Expects:** product class and primary user job; existing codebase, token system, and component primitives when modifying a repo; realistic content/data shapes.

**Produces:** locked archetype, token block, implemented or revised interface with complete states, and an audit result (§9).

## 2. Pre-Flight Lock (Pre-Code)

Before writing code, silently resolve six binding architectural variables. Do not hedge or blend conflicting archetypes. If two archetypes compete, the one matching the dominant user job (§4) wins; record the rejected archetype as an exception, not a blend.

1. **Archetype & density tier:** select the exact product class from §4 (`Workbench`, `Editorial`, `Tactile Consumer`, `Telemetry`, `Creative Canvas`).
2. **Luminance polarity & hue temperature:** commit to Light or Dark with an explicit neutral tint angle (e.g., warm stone `H≈65°`, cool slate `H≈250°`, neutral graphite `C≈0.005`, archival paper `H≈85°`). Never use uncalibrated pure `#000000` or `#FFFFFF` as primary canvas grounds.
3. **Tokenized surface ladder:** define 4 discrete elevation steps (`canvas`, `surface`, `elevated`, `inset`) and 3 ink steps (`primary`, `secondary`, `tertiary`) before authoring any component.
4. **Typographic stack & scale ratio:** select max 2 font families (plus monospace for numerals/code/shortcuts) and a deliberate ratio (`1.20` dense UI, `1.25–1.333` editorial/marketing).
5. **Primary structural primitive:** choose the dominant layout engine (e.g., master-detail split pane, ledger table with inspector drawer, asymmetric editorial rail, fixed command canvas, fluid masonry). Explicitly ban unnecessary card grids.
6. **One restraint-bound signature:** pick *one* cohesive visual/interactive motif that distinguishes the product (e.g., hairline 1px Swiss grid rules, tactile spring-eased segmented pills, live inline command bar `⌘K`, calibrated specular dark surfaces, editorial serif/mono tension). One sharp motif beats five competing effects.

**Exception (existing design system):** if the repo already has tokens and primitives, adopt them exactly (§6.8) and lock only the variables the system leaves open. Never run two token systems in one interface.

## 3. Workflow

**Phase 1 — Lock.** Resolve §2.
Exit: archetype, polarity/hue, ladder, type ratio, primitive, and signature each named.
**Phase 2 — Tokens.** Declare the full token block (§6.1, §6.8) before any component CSS.
Exit: tokens exist; no component hardcodes color, radius, or spacing values.
**Phase 3 — Structure.** Lay out the primary primitive; group with hairlines, alignment, and whitespace before reaching for borders or cards.
Exit: skeleton matches the primitive and no container is decorative.
**Phase 4 — Build states.** Implement populated, filtered-empty, true-empty, loading, and error states (§6.5) with real sorting/filtering/editing logic.
Exit: every control mutates state, navigates, filters, sorts, or reveals real data.
**Phase 5 — Adapt & harden.** Responsive reflow and accessibility invariants (§6.6, §6.7).
Exit: zero horizontal overflow at `360px`; keyboard-operable; reduced-motion fallback present.
**Phase 6 — Audit.** Run §9.
Exit: every check Pass/Fixed, or labeled Unverified with the exact check to run. Any fail → fix before delivery.

## 4. Decision Matrix — Domain-to-Architecture Routing

Match the visual grammar strictly to the software's job. Never put a SaaS marketing template on a utility, or dense dashboard chrome on a brand/editorial piece.

| Archetype | Target products | Density & rhythm | Surface & border language | Typography strategy | Signature patterns |
|---|---|---|---|---|---|
| **Workbench** | Issue trackers, IDEs, email, CRM, productivity tools | High density (`13px–14px` base, `28px–36px` row height, tight `4px/8px` spacing) | Flat luminance steps + `1px` ultra-low-alpha hairline dividers (`6%–10%` opacity); zero decorative shadows | Neutral neo-grotesque (`Inter`, `Geist`, `SF Pro`) + monospace for IDs, counts, shortcuts | Split panes, keyboard-first navigation (`⌘K`, `J/K`), inline editing, subtle hover-reveal actions |
| **Telemetry** | Finance, analytics, observability, trading, IoT | High clarity (`12px–14px` data, strict column grids, generous horizontal tabular alignment) | Crisp dark graphite or stark light paper; semantic color reserved strictly for delta/state (`gain`, `loss`, `warn`) | Technical grotesque + mandatory `tabular-nums` monospace for every live metric and axis | Sticky headers, right-aligned numeric columns, inline sparklines/bars, time-range scrubbers, zero chartjunk |
| **Editorial** | Portfolios, publications, flagship brand sites, luxury retail | Low density, dramatic scale contrast (`clamp(2.5rem, 6vw, 5.5rem)` display vs `16px–18px` body), `80px–160px` vertical breathing room | Full-bleed bands, structural rules, subtle paper grain or matte tonal blocks; avoid floating boxed cards | High-contrast serif or expressive display grotesque paired with restrained sans + uppercase tracked metadata | Asymmetric 12-column grids, sticky narrative rails, editorial index lists, full-height typographic framing |
| **Tactile Consumer** | Personal finance, wellness, travel, audio, mobile-first apps | Medium density, generous hit areas (`44px+`), calm single-focus flows | Layered warm surfaces, soft dual-layer shadows, concentric generous radii (`16px–28px`), physical press states | Friendly geometric/humanist sans with crisp display weights | Bottom sheets/docked nav on mobile, progressive disclosure, haptic-style spring transitions, zero form clutter |
| **Creative Canvas** | Design tools, whiteboards, video/audio editors, node graphs | Chrome minimized (`<=12%` viewport area); infinite or framed central stage | Floating inspector panels (`backdrop-filter: blur(12px)` ONLY on translucent floating HUDs over canvas), crisp hairline outlines | Compact `11px–13px` UI chrome labels + monospace coordinate/value scrubbers | Docked toolbars, contextual property inspectors, zoom/pan viewport, direct manipulation |

**Routing rules:**
- Condition (product job ambiguous) → classify by the dominant user verb (track, monitor, publish, spend, create) → result: one archetype. Exception: marketing page for a Workbench product routes Editorial for the page only; the app itself stays Workbench.
- Condition (existing repo already ships a visual system) → adopt it (§6.8) → result: skill defaults fill only silent gaps. Exception: none for token names; renaming a live token system is a breaking change owned by `software-engineering-and-functions-coding`.
- Condition (two archetypes still tied after the verb test) → pick the one whose failure is cheaper: dense chrome on an editorial piece destroys trust faster than editorial calm in a utility destroys speed. State the tie-break in the lock trace (§10).

## 5. Anti-Patterns → Replacements

Whenever a banned pattern appears in a draft, replace it with the specified structural alternative immediately.

- **BANNED:** Centered hero with pill badge + gradient H1 + two buttons + 3-column icon-in-circle feature cards. **REPLACE:** Asymmetric 2-column split (headline/thesis left, live interactive product artifact or crisp visual right), editorial numbered index rows separated by `1px` hairlines, or an immediate working application state above the fold.
- **BANNED:** Wrapping every metric, list item, or section in a bordered, shadowed `rounded-xl p-6` card ("card soup"). **REPLACE:** Shared canvas planes divided by `1px` rules, alignment shifts, whitespace grouping, or subtle background tint alternation (`surface-1` vs `surface-2`). A container earns a border only when it is independently movable, selectable, or overlays another plane.
- **BANNED:** Uncalibrated default Tailwind palette combinations (`bg-indigo-600`, `bg-gray-50`, `text-gray-500`, `border-gray-200`) and neon violet/cyan dark-mode glows. **REPLACE:** Custom semantic CSS tokens using perceptual `oklch()` (or hue-matched tinted hex ladders) where neutrals carry `1%–3%` chroma from a single cohesive hue family.
- **BANNED:** System emojis (`🚀`, `✨`, `⚡`, `📊`) as UI icons or mismatched icon libraries. **REPLACE:** Single-family vector icons (`1.5px` stroke for `16px–20px` UI chrome, `currentColor`, `aria-hidden="true"`), or pure geometric primitives (`6px` status dots, hairline arrows, tabular indices).
- **BANNED:** Unrelated ambient gradients, floating blur orbs, decorative glassmorphism on flat pages, and non-functional search bars/bell icons/avatars. **REPLACE:** Zero ornamental deadweight. Every rendered control must mutate state, navigate, filter, sort, or reveal real data.
- **BANNED:** Placeholder copy (*Lorem Ipsum*, "Supercharge your workflow", "John Doe", "$12,345.67"). **REPLACE:** Domain-authentic copy, realistic asymmetric text lengths, plausible timestamps, and edge-case strings that prove truncation and wrapping work.

## 6. Hard Rules (Preserved Core)

### 6.1 Perceptual color & elevation physics

Define all colors via semantic CSS custom properties on `:root`; never hardcode hex values inside components.

**The 90 / 9 / 1 chromatic budget:**
- `~90%` base canvas and neutral surface planes.
- `~9%` secondary muted surfaces, hairline borders, and secondary/tertiary ink.
- `~1%` primary accent, reserved exclusively for the single highest-priority CTA per viewport, active navigation markers, focus rings, and selected states.

**Light mode:**
- Base canvas slightly off-white (e.g., `oklch(0.985 0.004 85)` or `#F8F8F7`); primary elevated cards pure crisp white (`#FFFFFF`); inset controls slightly recessed (`oklch(0.955 0.005 85)`).
- Separate elevated surfaces with a hairline border (`1px solid rgba(0, 0, 0, 0.07)`) plus a tight contact shadow + soft ambient shadow tinted with the surface hue:
  `box-shadow: 0 1px 2px rgba(15, 23, 42, 0.05), 0 8px 24px -4px rgba(15, 23, 42, 0.06);`

**Dark mode (never invert light mode):**
- Base canvas deep low-chroma obsidian (`oklch(0.14 0.008 260)` / `#0B0C0F`), NOT `#000000`.
- Elevation maps to *lightness* (higher surface = lighter step: `+0.03` to `+0.05` L per tier).
- Replace dark drop shadows with a `1px` translucent perimeter (`rgba(255, 255, 255, 0.08)`) and a subtle top-edge specular highlight simulating overhead light:
  `box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.07), 0 12px 32px rgba(0, 0, 0, 0.45);`
- Cap primary text at soft off-white (`oklch(0.94 0.005 260)` / `#ECEEF2`) to prevent optical halation; desaturate brand accents by `10%–20%` compared to light mode.

### 6.2 Typographic mechanics

**Optical tracking curve** (tighten tracking as size increases):
- Display (`>= 40px`): `letter-spacing: -0.035em; line-height: 1.04;`
- Section heading (`24px–36px`): `letter-spacing: -0.02em; line-height: 1.15;`
- Subheading / UI title (`16px–20px`): `letter-spacing: -0.01em; line-height: 1.3;`
- Body (`14px–16px`): `letter-spacing: 0; line-height: 1.55; max-width: 66ch;`
- Overline / micro-label (`11px–12px` uppercase): `letter-spacing: 0.07em; font-weight: 500;`

**Mandatory CSS typographic features:** `text-wrap: balance;` on all headings and short callouts. `text-wrap: pretty;` on body paragraphs. `font-variant-numeric: tabular-nums;` on all metrics, tables, timers, currency, badges, and dates. `-webkit-font-smoothing: antialiased;` on dark surfaces to prevent over-bolded text rendering.

**Hierarchy without size bloat:** inside compact components (list rows, table cells), establish 3 distinct levels by combining weight (`500` vs `400`) and ink contrast (`ink-primary` vs `ink-secondary` vs `ink-tertiary`) rather than inflating font sizes.

### 6.3 Spatial proximity & concentric geometry

**Strict proximity inequality:** `gap_internal_label <= padding_component < gap_sibling_items < gap_section_groups`. Never assign identical spacing values (e.g., `16px` everywhere) to inner padding, item gaps, and section margins; equal spacing destroys visual grouping.

**4px baseline rhythm:** all padding, gaps, heights, and offsets lie on the `4px` scale (`4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 96`). Use `2px` only for micro-hairline nudges and tight badge padding.

**Concentric radii law:** for any rounded child nested inside a rounded parent, `radius_outer = radius_inner + padding` (or `radius_inner = max(4px, radius_outer - padding)`).

**Optical alignment compensations:**
- Horizontal button padding `~1.75x–2.25x` vertical padding (e.g., `8px 16px`, `6px 14px`), visually tighter on the side containing an icon (`padding-left: 12px; padding-right: 16px;`).
- Nudge directional/triangular glyphs (like play ▶) `+1px` to `+2px` toward their visual weight center.
- Prevent flexbox/grid blowouts with `min-width: 0` on flex/grid children containing truncated text (`overflow: hidden; text-overflow: ellipsis; white-space: nowrap;`).

### 6.4 Motion physics

- **Curves:** crisp exponential deceleration for entrances/state changes (`cubic-bezier(0.16, 1, 0.3, 1)`), fast symmetric ease-out for micro-hover (`cubic-bezier(0.2, 0, 0, 1)`), subtle physical spring damping only for tactile toggles/popovers. Never `linear` (except continuous spinners) or sluggish elastic bounces.
- **Durations:**
  - Hover / color / border feedback: `100ms–150ms`
  - Button press / toggle / tab indicator slide: `150ms–200ms`
  - Drawers / modals / popovers / accordion disclosure: `220ms–300ms`
  - Choreographed initial stagger: `30ms–45ms` per element, hard-capped at `<= 350ms` total.
- **Compositor-only rule:** animate exclusively `transform`, `opacity`, and `clip-path`. Never transition `width`, `height`, `margin`, `padding`, or `top/left` in interactive loops.
- **Tactile press feedback:** primary/secondary buttons apply subtle physical depression on active press (`transform: scale(0.98)`); never jarring upward hover jumps (`translateY(-4px)` is banned on standard UI controls).

### 6.5 Interaction completeness

What separates a real product from a static mockup is behavioral depth:

- **Real client state:** wire up real sorting, instant search/filtering, tab switching, view toggles, item creation/deletion, inline editing, and undoable destructive actions.
- **Contextual controls:** keep primary rows clean; reveal secondary row actions on `:hover` / `:focus-within` (always accessible on touch via explicit overflow button).
- **Keyboard ergonomics:** `Escape` dismisses popovers/modals, `Enter` commits inline edits, arrow keys drive segmented controls/menus, and `⌘K` / `/` focuses search or command bars in Workbench/Telemetry apps.
- **Complete state machine** for every data-driven region:
  1. **Populated:** crisp alignment across varying data lengths.
  2. **Filtered empty:** clear explanation of zero matches + one-click *Reset filters* action.
  3. **True empty:** concise framing + single primary creation CTA.
  4. **Loading / pending:** geometry-matched skeleton or inline button spinner with zero layout shift (CLS = 0).
  5. **Error / validation:** inline field-level guidance stating exact cause and fix; calm recovery controls.

### 6.6 Responsive metamorphosis

- **Structural reflow, not zooming:** below `768px`, transform desktop chrome into native mobile patterns: sidebars become slide-over drawers or compact bottom bars; multi-column comparison tables become stacked key-value strips or cleanly horizontally scrollable pinned-first-column tables; hover-only actions become explicit touch controls.
- **Fluid primitives:** prefer `clamp()` typography, `minmax(min(100%, 280px), 1fr)` grids, and `@container` queries over brittle hardcoded pixel widths.
- **Touch integrity:** guarantee `0px` unintended horizontal overflow at `360px` viewport width. Every interactive mobile target has a `>= 44×44px` hit area (use invisible pseudo-element hit expansion when keeping compact visual icons).

### 6.7 Accessibility invariants

- **Native semantics only:** `<button type="button">` for actions, `<a href>` for navigation, `<label for>` bound to every input, `<main>`, `<nav>`, `<header>`, `<section aria-labelledby>`, native `<dialog>` or properly trapped modal focus. Never attach `onClick` to a bare `<div>` or `<span>`.
- **Contrast & focus:** enforce WCAG AA minimum (`4.5:1` body text, `3:1` large text, icons, and input boundaries). Style unmistakable `:focus-visible` outlines (`2px solid var(--accent)`, `outline-offset: 2px`) without breaking mouse click aesthetics.
- **Non-chromatic semantics:** never convey error, status, or delta via color alone; pair with explicit sign (`+4.2%`, `-1.8%`), icon, or label.
- **Motion safety:** wrap all non-essential transitions and animations in `@media (prefers-reduced-motion: reduce)` fallbacks that disable movement while preserving instant opacity/state clarity.

### 6.8 Production code discipline

- **Token-first stylesheet:** declare the complete token system (`--bg-*`, `--ink-*`, `--border-*`, `--accent-*`, `--radius-*`, `--space-*`, `--shadow-*`, `--ease-*`) at the top of styles or theme config before writing component rules.
- **Zero layout thrash & lean DOM:** avoid nested wrapper `<div>` pyramids. Reserve explicit aspect ratios (`aspect-ratio`) for media/charts so layouts never jump on load.
- **Codebase respect:** when modifying an existing repo, inspect and adopt its exact styling system, token conventions, component primitives, and state patterns. Never break existing logic or introduce redundant dependencies.

## 7. Failure Modes & Recovery

| Situation | Required behavior |
|---|---|
| Archetype ambiguous or two archetypes blended | Choose by dominant user job (§4); name the rejected archetype. A blend reads as no archetype at the §9 gate |
| Existing design system conflicts with skill defaults | Adopt the repo system (§6.8); apply §6 physics only where the system is silent. Never mix two token systems |
| A container seems to need a card border | Apply the §5 test (movable, selectable, or overlaying). Fail → hairline grouping, alignment shift, or tint alternation instead |
| Dark mode built by inverting light mode | Rebuild from §6.1 dark physics: lightness-stepped elevation, perimeter highlight, capped text luminance, desaturated accents |
| Real data lengths break rows/cells | Use asymmetric realistic strings (§5); apply `tabular-nums`, truncation with `min-width: 0` (§6.3); verify long, short, and empty values all hold |
| Hover-only actions unreachable on touch | Add explicit overflow button (§6.5); meet the `>= 44×44px` hit area (§6.6) |
| Animation janks or shifts layout | Reduce to compositor-only properties (§6.4); geometry-matched skeletons for loading (§6.5); reserve aspect ratios (§6.8) |
| Brand accent overwhelms the canvas | Enforce the 90/9/1 budget (§6.1): accent only on the single top CTA, active markers, focus, selected states |
| Cannot inspect viewport, contrast, or keyboard behavior (no browser access) | Label those §9 checks **Unverified** and list the exact checks to run; never claim a pass that was not observed |
| Search/command bar rendered but unwired | Wire it to real filtering or `⌘K` focus (§6.5), or delete it. Decorative chrome fails §9 check 5 |
| Icon set mixed or stroke-inconsistent | Collapse to one family at `1.5px` stroke for `16px–20px` chrome, `currentColor`, `aria-hidden="true"` (§5); status by geometric primitives, not emoji |
| Existing repo has no documented tokens | Extract the de facto system from existing styles into the §6.8 token block before adding components; do not silently invent a parallel palette |

## 8. Worked Micro-Example

Before (generic SaaS template, card soup, dead controls):
```
<section class="bg-gray-50 text-center">
  <span class="pill">✨ New</span>
  <h1 class="bg-indigo-600">Supercharge your workflow</h1>
  <button>Start free</button><button>Watch demo</button>
  <div class="grid grid-cols-3">[3x rounded-xl p-6 icon cards]</div>
  <input placeholder="Search..."> [no handler]  <bell/> [no handler]
</section>
```

After (Editorial lock: paper polarity, hairline index, working state):
```
<section style="background:oklch(0.985 0.004 85)">
  <h1 style="letter-spacing:-0.035em;text-wrap:balance">Invoices, settled weekly</h1>
  <ol class="index"> rows separated by 1px solid rgba(0,0,0,0.07), tabular-nums dates </ol>
  <button>Open live ledger</button> [accent token, one CTA; press scale(0.98)]
  Search filters the index; empty result -> "No matches. Reset filters"
</section>
```

Split: feature claims leave the hero for numbered evidence rows; the bell/search chrome is deleted until it mutates real state.

## 9. Verification Gate (binary)

Run this fail-closed audit before emitting any implementation. Any NO → refactor first; a check that could not be performed is **Unverified**, not a pass.

1. **Anti-slop:** zero generic purple-blue dark glows, zero unnecessary card wrappers, zero system emojis used as icons, zero placeholder strings?
2. **Archetype fidelity:** density, typography, and layout unambiguously belong to the locked product domain (§4), not a default SaaS template?
3. **Subtraction pass:** can at least one border, shadow, wrapper container, or redundant label be deleted right now to sharpen hierarchy?
4. **Optical precision:** display headings negatively tracked and balanced; numbers `tabular-nums`; nested radii mathematically concentric; spacing strictly obeying the proximity inequality (§6.2, §6.3)?
5. **Behavioral truth:** every button, tab, filter, search input, form, and modal executes real logic with populated, empty, loading, and error states (§6.5)?
6. **Viewport & a11y integrity:** zero horizontal overflow at `360px`; full keyboard operability; WCAG AA contrast across every surface step; clean `prefers-reduced-motion` support (§6.6, §6.7)?
7. **Token discipline:** no hardcoded hex/spacing/radius inside components; single hue family carries neutrals at `1%–3%` chroma; accent within the 90/9/1 budget (§6.1)?
8. **Motion discipline:** compositor-only properties; durations and curves within §6.4 budgets; no upward hover jumps on standard controls?

**Scenarios (walk each, live where a browser exists, otherwise mark Unverified):**
- Populated list with asymmetric lengths; filtered-empty → Reset filters; true-empty → creation CTA.
- Keyboard-only pass including `Escape`/`Enter`; `360px` viewport.
- Light and dark polarity; reduced-motion on.

## 10. Output Contract / Definition of Done

Deliver:
- (a) the interface implementation (markup, styles, client logic) in the repo's existing system;
- (b) the §2 lock trace (archetype, polarity/hue, ladder, type ratio, primitive, signature) in one short block;
- (c) the token block declared before components;
- (d) the five §6.5 states implemented or explicitly scoped out;
- (e) the §9 result per check (Pass / Fixed / Unverified with the exact check to run).

Definition of done: **Locked, Tokenized, Archetype-True, State-Complete, Responsive, Accessible, Audited.** A beautiful static mockup with dead controls, card soup, or a blended archetype fails every item after the first.
