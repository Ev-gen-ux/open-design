# Portfolio Site — Design Brief for External AI Design Tool

> Prompt written in English per workspace convention: instructions intended for third-party AI
> tools/services are always in English regardless of the working language used elsewhere.
> Paste the section below directly into the design tool (Figma Make, v0, Lovable, or similar).

---

## Prompt to paste

Design and build a single-page personal portfolio site for a senior product designer whose
daily work is complex B2B/fintech systems — banking back-office platforms, remote-banking
(DBO) interfaces, and large component-based design systems. The page's one job: convince a
hiring manager or client, in the first ten seconds, that this person has serious
enterprise-systems craft AND real design taste — then move them toward selected case studies
and contact.

**Concept: "Systems with a pulse."** Borrow the visual language this designer actually works in
every day — spec sheets, blueprint grids, redline annotations, design-token labels — and give it
motion and warmth instead of leaving it dry and clinical. The chrome around the content (grid
lines, measurement tags, coordinate readouts) doubles as the page's decoration; nothing is
decorative that isn't also functional or true.

### Palette (use exactly these, no substitutions)
- `Blueprint` `#0E1B2E` — page background
- `Redline` `#E8432B` — the single accent color; use only for the live annotation/measurement
  layer and interactive states, never as a decorative fill
- `Vellum` `#F2F0EB` — primary text on dark background
- `Slate Mist` `#8A96A6` — secondary text, grid lines, inactive states
- `Graphite` `#1B2A3F` — card and surface elevation on top of the dark background

Single dark mode only — do not add a light theme.

### Typography
- Display face: a confident geometric/grotesk sans (e.g. General Sans, Söhne, or an equivalent
  available in the tool) — bold weight, tight letter-spacing, used for the hero headline and
  section titles.
- Body face: the same family at regular weight — keep the system to essentially one sans family
  plus one utility face, not three unrelated fonts.
- Utility/annotation face: a monospace (e.g. JetBrains Mono, IBM Plex Mono) for every piece of
  "spec chrome" — nav items, tags, captions, coordinate readouts, measurement labels. This
  monospace layer is the signature typographic device — it should read as if the page were
  annotated by a design-review tool.

### Layout and signature interaction
- Hero: the headline sits over a faint blueprint-style grid (thin `Slate Mist` lines). On page
  load, small mono-font tags fade in near key elements the way Figma's inspect panel annotates a
  frame (e.g. a tag near the headline reading its type spec: face / size / weight / tracking).
- Cursor interaction (the signature element): a small crosshair follows the pointer across the
  hero, with a live `x / y` coordinate readout in the mono face next to it — like a measure tool.
  Hovering the headline or a project card triggers a `Redline`-colored dimension-line callout, as
  if inspecting the element in a design tool.
- Case study cards: presented as annotated spec sheets rather than generic tiles — each card
  carries a small tag describing *what kind of problem it solved* (e.g. "compliance flow",
  "design system from zero", "banking back office") rather than a decorative sequence number.
  Do not number the projects 01/02/03 — there is no real ordering to encode, so a numbered
  sequence would be decoration, not information.
- Respect `prefers-reduced-motion`: fall back to a static crosshair-free layout with the
  annotation tags simply visible (not animated in) when the user has reduced motion enabled.
- Fully responsive down to mobile; the crosshair/cursor interaction is desktop-only (hide it on
  touch devices rather than trying to fake it with touch events).

### Content structure (placeholder copy — replace with real specifics before shipping)
1. **Nav** — name / short mono-tag like a file name (e.g. `index — 2026`), link to case studies,
   contact.
2. **Hero** — eyebrow: "Senior Product Designer". Headline: something short and confident about
   building systems people actually enjoy using (write 2–3 real options, don't reuse this brief's
   wording verbatim). Sub-line: one sentence on the specific niche (enterprise fintech / banking
   platforms / design systems at scale).
3. **Selected work** — 3 case study cards, each with: project tag (problem type, not a number),
   one-line description, 1–2 real metrics as spec-style callouts (e.g. "components shipped: 40+",
   "time-to-task: −30%") — use the designer's real numbers once available, do not invent client
   names or specific company data.
4. **About / craft** — short paragraph on how this designer thinks about systems and design
   tokens; keep it in the person's own voice once they provide it.
5. **Contact** — simple, direct: email or a single contact method, no form unless requested.

### What NOT to do
- No warm cream background + serif display + terracotta accent (a common AI-default look).
- No near-black background with a single acid-green or vermilion accent as a generic filler
  (this brief's `Redline` accent is deliberately a specific, subject-grounded red — annotation
  markup, not a random neon pop).
- No broadsheet/newspaper hairline-column layout.
- No numbered 01/02/03 markers on the case studies (see above — there's no real sequence to
  encode).
- No stock "gradient blob" or generic 3D-render hero art.

---

## Reference categories to pull visual inspiration from

Mobbin's screen/section search wasn't reachable in this session (needs a paid Mobbin plan — see
note below), so here are reference **categories and platforms** to browse directly instead of
specific links:

- **Awwwards** — filter by "Developer Sites" / "Portfolio" categories for cursor-driven,
  motion-forward one-pagers.
- **Dribbble** — search "portfolio hero animation" or "design system portfolio" for layout and
  type-pairing ideas.
- **Godly / Lapa Ninja** — curated galleries of award-winning creative one-pagers, good for
  scroll-triggered reveal patterns.
- Real design-tool inspect panels (Figma's own measure/inspect UI) — the most literal reference
  for the crosshair/annotation interaction described above; screenshot your own Figma inspect
  mode as a direct source image if the design tool supports image references.

**Note on Mobbin:** the MCP connector responded "requires a paid plan" for both section and
screen search. If a Mobbin subscription becomes available later, useful queries to re-run are:
"bold dark hero section with large display typography and animated interaction" and "portfolio
case study section with annotation tags and metrics" (both via `search_sections`).

---

## Handoff notes

- This brief was produced by Claude in the `work_environment` workspace, informed by the
  `frontend-design` skill's process (subject-grounded palette/type/layout/signature, self-checked
  against the three common AI-default looks).
- Nothing here has been built into code — this is references + instructions only, per request,
  for handoff to an external AI design tool.
- Real name, real case-study specifics, and real metrics still need to be filled in before this
  goes live; the placeholder copy above is structural guidance, not final content.

## Provenance

Formalized by Open Design from candidate d364e3bc-066e-431f-b5bb-d0f7f3aca927.
