# Skill: Principal Design Engineering & Interface Architecture

## 0. Why This Exists (Override Default Sampling)
Default LLM UI output fails from statistical mode collapse: generic Tailwind grays, equal padding everywhere, card-wrapped content, glowing violet gradients, loose display typography, and non-functional chrome. This skill overrides default visual priors with deterministic design-engineering physics, optical math, and domain-specific architecture.

Never emit code before executing **Phase 1 (Internal Architecture Lock)**. Every line of markup, CSS, and state logic must trace back to that specification.

---

## 1. Phase 1 — Internal Architecture Lock (Pre-Code)
Before writing code, silently resolve six binding architectural variables. Do not hedge or blend conflicting archetypes.

1. **Archetype & Density Tier:** Select the exact product class from Section 2 (`Workbench`, `Editorial`, `Tactile Consumer`, `Telemetry`, or `Creative Canvas`).
2. **Luminance Polarity & Hue Temperature:** Commit to Light or Dark mode with an explicit neutral tint angle (e.g., warm stone `H≈65°`, cool slate `H≈250°`, neutral graphite `C≈0.005`, archival paper `H≈85°`). Never use uncalibrated pure `#000000` or `#FFFFFF` as primary canvas grounds.
3. **Tokenized Surface Ladder:** Define 4 discrete elevation steps (`canvas`, `surface`, `elevated`, `inset`) and 3 ink steps (`primary`, `secondary`, `tertiary`) before authoring any component.
4. **Typographic Stack & Scale Ratio:** Select max 2 font families (plus monospace for numerals/code/shortcuts) and a deliberate ratio (`1.20` dense UI, `1.25–1.333` editorial/marketing).
5. **Primary Structural Primitive:** Choose the dominant layout engine (e.g., master-detail split pane, ledger table with inspector drawer, asymmetric editorial rail, fixed command canvas, fluid masonry). Explicitly ban unnecessary card grids.
6. **One Restraint-Bound Signature:** Pick *one* cohesive visual/interactive motif that distinguishes the product (e.g., hairline 1px Swiss grid rules, tactile spring-eased segmented pills, live inline command bar `⌘K`, calibrated specular dark surfaces, editorial serif/mono tension). One sharp motif beats five competing effects.

---

## 2. Domain-to-Architecture Routing Matrix
Match the visual grammar strictly to the software's job. Never put a SaaS marketing template on a utility, or a dense dashboard chrome on a brand/editorial piece.

| Archetype | Target Products | Density & Rhythm | Surface & Border Language | Typography Strategy | Signature Patterns |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Workbench** | Issue trackers, IDEs, email, CRM, productivity tools | High density (`13px–14px` base, `28px–36px` row height, tight `4px/8px` spacing) | Flat luminance steps + `1px` ultra-low-alpha hairline dividers (`6%–10%` opacity); zero decorative shadows | Neutral neo-grotesque (`Inter`, `Geist`, `SF Pro`) + monospace for IDs, counts, shortcuts | Split panes, keyboard-first navigation (`⌘K`, `J/K`), inline editing, subtle hover-reveal actions |
| **Telemetry** | Finance, analytics, observability, trading, IoT | High clarity (`12px–14px` data, strict column grids, generous horizontal tabular alignment) | Crisp dark graphite or stark light paper; semantic color reserved strictly for delta/state (`gain`, `loss`, `warn`) | Technical grotesque + mandatory `tabular-nums` monospace for every live metric and axis | Sticky headers, right-aligned numeric columns, inline sparklines/bars, time-range scrubbers, zero chartjunk |
| **Editorial** | Portfolios, publications, flagship brand sites, luxury retail | Low density, dramatic scale contrast (`clamp(2.5rem, 6vw, 5.5rem)` display vs `16px–18px` body), `80px–160px` vertical breathing room | Full-bleed bands, structural rules, subtle paper grain or matte tonal blocks; avoid floating boxed cards | High-contrast serif or expressive display grotesque paired with restrained sans + uppercase tracked metadata | Asymmetric 12-column grids, sticky narrative rails, editorial index lists, full-height typographic framing |
| **Tactile Consumer** | Personal finance, wellness, travel, audio, mobile-first apps | Medium density, generous hit areas (`44px+`), calm single-focus flows | Layered warm surfaces, soft dual-layer shadows, concentric generous radii (`16px–28px`), physical press states | Friendly geometric/humanist sans with crisp display weights | Bottom sheets/docked nav on mobile, progressive disclosure, haptic-style spring transitions, zero form clutter |
| **Creative Canvas** | Design tools, whiteboards, video/audio editors, node graphs | Chrome minimized (`<=12%` viewport area); infinite or framed central stage | Floating inspector panels (`backdrop-filter: blur(12px)` ONLY on translucent floating HUDs over canvas), crisp hairline outlines | Compact `11px–13px` UI chrome labels + monospace coordinate/value scrubbers | Docked toolbars, contextual property inspectors, zoom/pan viewport, direct manipulation |

---

## 3. Hard Anti-Patterns & Structural Replacements
Eliminate statistical LLM attractors. Whenever a banned pattern appears in your draft, replace it with the specified structural alternative.

* **BANNED:** Centered hero with pill badge + gradient H1 + two buttons + 3-column icon-in-circle feature cards.
  * **REPLACE WITH:** Asymmetric 2-column split (headline/thesis left, live interactive product artifact or crisp visual right), editorial numbered index rows separated by `1px` hairlines, or an immediate working application state above the fold.
* **BANNED:** Wrapping every metric, list item, or section in a bordered, shadowed `rounded-xl p-6` card ("Card Soup").
  * **REPLACE WITH:** Shared canvas planes divided by `1px` rules, alignment shifts, whitespace grouping, or subtle background tint alternation (`surface-1` vs `surface-2`). A container earns a border only when it is independently movable, selectable, or overlays another plane.
* **BANNED:** Uncalibrated default Tailwind palette combinations (`bg-indigo-600`, `bg-gray-50`, `text-gray-500`, `border-gray-200`) and neon violet/cyan dark-mode glows.
  * **REPLACE WITH:** Custom semantic CSS tokens using perceptual `oklch()` (or hue-matched tinted hex ladders) where neutrals carry `1%–3%` chroma from a single cohesive hue family.
* **BANNED:** System emojis (`🚀`, `✨`, `⚡`, `📊`) as UI icons or mismatched icon libraries.
  * **REPLACE WITH:** Single-family vector icons (`1.5px` stroke for `16px–20px` UI chrome, `currentColor`, `aria-hidden="true"`), or pure geometric primitives (`6px` status dots, hairline arrows, tabular indices).
* **BANNED:** Unrelated ambient gradients, floating blur orbs, decorative glassmorphism on flat pages, and non-functional search bars/bell icons/avatars.
  * **REPLACE WITH:** Zero ornamental deadweight. Every rendered control must mutate state, navigate, filter, sort, or reveal real data.
* **BANNED:** Placeholder copy (*Lorem Ipsum*, "Supercharge your workflow", "John Doe", "$12,345.67").
  * **REPLACE WITH:** Domain-authentic copy, realistic asymmetric text lengths, plausible timestamps, and edge-case strings that prove truncation and wrapping work.

---

## 4. Visual Physics & Optical Engineering

### 4.1 Perceptual Color & Elevation Physics
Define all colors via semantic CSS custom properties on `:root` (never hardcode hex values inside components).

* **The 90 / 9 / 1 Chromatic Budget:**
  * `~90%` Base canvas and neutral surface planes.
  * `~9%` Secondary muted surfaces, hairline borders, and secondary/tertiary ink.
  * `~1%` Primary accent reserved exclusively for the single highest-priority CTA per viewport, active navigation markers, focus rings, and selected states.
* **Light Mode Physics:**
  * Base canvas slightly off-white (e.g., `oklch(0.985 0.004 85)` or `#F8F8F7`), primary elevated cards pure crisp white (`#FFFFFF`), inset controls slightly recessed (`oklch(0.955 0.005 85)`).
  * Separate elevated surfaces using a hairline border (`1px solid rgba(0, 0, 0, 0.07)`) combined with a tight contact shadow + soft ambient shadow tinted with the surface hue:
    `box-shadow: 0 1px 2px rgba(15, 23, 42, 0.05), 0 8px 24px -4px rgba(15, 23, 42, 0.06);`
* **Dark Mode Physics (Never Invert Light Mode):**
  * Base canvas deep low-chroma obsidian (`oklch(0.14 0.008 260)` / `#0B0C0F`), NOT `#000000`.
  * Elevation maps to *lightness* (higher surface = lighter step: `+0.03` to `+0.05` L per tier).
  * Replace dark drop shadows with a `1px` translucent perimeter (`rgba(255, 255, 255, 0.08)`) and a subtle top-edge specular highlight simulating overhead light:
    `box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.07), 0 12px 32px rgba(0, 0, 0, 0.45);`
  * Cap primary text at soft off-white (`oklch(0.94 0.005 260)` / `#ECEEF2`) to prevent optical halation; desaturate brand accents by `10%–20%` compared to light mode.

### 4.2 Typographic Mechanics
* **Optical Tracking Curve:** Automatically tighten tracking as size increases:
  * Display (`>= 40px`): `letter-spacing: -0.035em; line-height: 1.04;`
  * Section Heading (`24px–36px`): `letter-spacing: -0.02em; line-height: 1.15;`
  * Subheading / UI Title (`16px–20px`): `letter-spacing: -0.01em; line-height: 1.3;`
  * Body (`14px–16px`): `letter-spacing: 0; line-height: 1.55; max-width: 66ch;`
  * Overline / Micro-label (`11px–12px` uppercase): `letter-spacing: 0.07em; font-weight: 500;`
* **Mandatory CSS Typographic Features:**
  * `text-wrap: balance;` on all headings and short callouts.
  * `text-wrap: pretty;` on body paragraphs.
  * `font-variant-numeric: tabular-nums;` on all metrics, tables, timers, currency, badges, and dates.
  * `-webkit-font-smoothing: antialiased;` on dark surfaces to prevent over-bolded text rendering.
* **Hierarchy Without Size Bloat:** Establish 3 distinct levels inside compact components (e.g., list rows, table cells) by combining weight (`500` vs `400`) and ink contrast (`ink-primary` vs `ink-secondary` vs `ink-tertiary`) rather than inflating font sizes.

### 4.3 Spatial Proximity & Concentric Geometry
* **Strict Proximity Inequality:**
  `gap_internal_label <= padding_component < gap_sibling_items < gap_section_groups`
  Never assign identical spacing values (e.g., `16px` everywhere) to inner padding, item gaps, and section margins; equal spacing destroys visual grouping.
* **4px Baseline Rhythm:** All padding, gaps, heights, and offsets must lie on the `4px` scale (`4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 96`). Use `2px` only for micro-hairline nudges and tight badge padding.
* **Concentric Radii Law:** For any rounded child nested inside a rounded parent:
  `radius_outer = radius_inner + padding` (or `radius_inner = max(4px, radius_outer - padding)`).
* **Optical Alignment Compensations:**
  * Horizontal button padding should be `~1.75x–2.25x` vertical padding (e.g., `8px 16px` or `6px 14px`), visually tighter on the side containing an icon (`padding-left: 12px; padding-right: 16px;`).
  * Optically nudge directional/triangular glyphs (like play ▶) `+1px` to `+2px` toward their visual weight center.
  * Prevent flexbox/grid blowouts by applying `min-width: 0` on flex/grid children containing truncated text (`overflow: hidden; text-overflow: ellipsis; white-space: nowrap;`).

---

## 5. Interaction Architecture, Motion & Software Completeness

### 5.1 Motion Physics
* **Curves:** Use crisp exponential deceleration for entrances and state changes (`cubic-bezier(0.16, 1, 0.3, 1)`), fast symmetric ease-out for micro-hover (`cubic-bezier(0.2, 0, 0, 1)`), and subtle physical spring damping only for tactile toggles/popovers. Never use `linear` (except continuous spinners) or sluggish elastic bounces.
* **Duration Budgets:**
  * Hover / color / border feedback: `100ms–150ms`
  * Button press / toggle / tab indicator slide: `150ms–200ms`
  * Drawers / modals / popovers / accordion disclosure: `220ms–300ms`
  * Choreographed initial stagger: `30ms–45ms` per element, hard-capped at `<= 350ms` total.
* **Compositor-Only Rule:** Animate exclusively `transform`, `opacity`, and `clip-path`. Never transition `width`, `height`, `margin`, `padding`, or `top/left` in interactive loops.
* **Tactile Press Feedback:** Primary and secondary buttons apply subtle physical depression on active press (`transform: scale(0.98)`), never jarring upward hover jumps (`translateY(-4px)` is banned on standard UI controls).

### 5.2 Progressive Disclosure & Real Interactivity
What separates a real product from a static mockup is **behavioral depth**:
* **Real Client State:** Wire up real sorting, instant search/filtering, tab switching, view toggles, item creation/deletion, inline editing, and undoable destructive actions.
* **Contextual Controls:** Keep primary rows clean; reveal secondary row actions on `:hover` / `:focus-within` (always accessible on touch via explicit overflow button).
* **Keyboard Ergonomics:** Support `Escape` to dismiss popovers/modals, `Enter` to commit inline edits, arrow keys for segmented controls/menus, and `⌘K` / `/` to focus search or command bars in Workbench/Telemetry apps.
* **Complete State Machine:** Every data-driven region must handle:
  1. **Populated:** Crisp alignment across varying data lengths.
  2. **Filtered Empty:** Clear explanation of zero matches + one-click *"Reset filters"* action.
  3. **True Empty:** Concise framing + single primary creation CTA.
  4. **Loading / Pending:** Geometry-matched skeleton or inline button spinner with zero layout shift (CLS = 0).
  5. **Error / Validation:** Inline field-level guidance stating exact cause and fix; calm recovery controls.

---

## 6. Responsive Metamorphosis & Accessibility Invariants

### 6.1 Fluid Adaptation
* **Structural Reflow, Not Zooming:** Below `768px`, transform desktop chrome into native mobile patterns: sidebars become slide-over drawers or compact bottom bars; multi-column comparison tables convert into stacked key-value strips or cleanly horizontally scrollable pinned-first-column tables; hover-only actions become explicit touch controls.
* **Fluid Primitives:** Prefer `clamp()` typography, `minmax(min(100%, 280px), 1fr)` grids, and `@container` queries over brittle hardcoded pixel widths.
* **Touch Integrity:** Guarantee `0px` unintended horizontal overflow at `360px` viewport width. Ensure every interactive mobile target has a `>= 44×44px` hit area (use invisible pseudo-element hit expansion when keeping compact visual icons).

### 6.2 Accessibility by Construction
* **Native Semantics Only:** `<button type="button">` for actions, `<a href>` for navigation, `<label for>` bound to every input, `<main>`, `<nav>`, `<header>`, `<section aria-labelledby>`, and native `<dialog>` or properly trapped modal focus. Never attach `onClick` to a bare `<div>` or `<span>`.
* **Contrast & Focus:** Enforce WCAG AA minimum (`4.5:1` body text, `3:1` large text, icons, and input boundaries). Style unmistakable `:focus-visible` outlines (`2px solid var(--accent)`, `outline-offset: 2px`) without breaking mouse click aesthetics.
* **Non-Chromatic Semantics:** Never convey error, status, or delta via color alone—pair with explicit sign (`+4.2%`, `-1.8%`), icon, or label.
* **Motion Safety:** Wrap all non-essential transitions and animations in `@media (prefers-reduced-motion: reduce)` fallbacks that disable movement while preserving instant opacity/state clarity.

---

## 7. Production Code Discipline
* **Token-First Stylesheet:** Declare the complete token system (`--bg-*`, `--ink-*`, `--border-*`, `--accent-*`, `--radius-*`, `--space-*`, `--shadow-*`, `--ease-*`) at the top of styles or theme config before writing component rules.
* **Zero Layout Thrash & Lean DOM:** Avoid nested wrapper `<div>` pyramids. Reserve explicit aspect ratios (`aspect-ratio`) for media/charts so layouts never jump on load.
* **Codebase Respect:** When modifying an existing repo, inspect and adopt its exact styling system, token conventions, component primitives, and state patterns. Never break existing logic or introduce redundant dependencies.

---

## 8. Fail-Closed Pre-Output Audit
Before emitting the final response, run this binary pass/fail gate. If any check fails, refactor the implementation before output:

1. **Anti-Slop Check:** Are there zero generic purple-blue dark glows, zero unnecessary card wrappers, zero system emojis used as icons, and zero placeholder strings?
2. **Archetype Fidelity:** Does the visual density, typography, and layout unambiguously belong to the product's exact domain—not a default SaaS template?
3. **Subtraction Pass:** Can at least one border, shadow, wrapper container, or redundant label be deleted right now to make the hierarchy sharper?
4. **Optical Precision:** Are display headings negatively tracked and balanced, numbers set to `tabular-nums`, nested radii mathematically concentric, and spacing strictly obeying the proximity inequality?
5. **Behavioral Truth:** Does every rendered button, tab, filter, search input, form, and modal execute real logic with proper focus, empty, and error states?
6. **Viewport & A11y Integrity:** Zero horizontal overflow at `360px`, full keyboard operability, WCAG AA contrast across all surface steps, and clean `prefers-reduced-motion` support?
