# Stem Cell

Goal ID: goal_6194b3e53f25
Goal slug: stem-cell

## Description
A freelance system where Prachi builds multi-page small business websites from a customer intake form. She submits the intake form to her program, AI generates the static site, and her workflows bridge the gap between raw AI output and a final deliverable. Static sites keep builds fast and hosting cheap, so she can take on a high volume of freelance work quickly.

## Facts learned in intake (2026-09-24)
- Product: multi-page small business websites (her choice; highest freelance value, most AI handholding needed).
- Output stack: static sites — fastest builds, cheapest to host.
- Her words: "take customer intake -> form a website using AI"; "do a bunch of freelance work really quickly by coming up with a stable system"; "all I do is submit their user form to my program."
- Her thesis: the AI-needs-handholding gap is temporary, so the business is filling it now while it lasts.

## Current shape of the plan (merged with the app-builder direction, 2026-09-29)
- Umbrella stays: intake → site pipeline, static output, practically free, high-volume freelance.
- Core durable asset: a **component/UI block library + theme system** ("ui tools") — nav, hero variants, services/menu cards, pricing, gallery, testimonials, hours+map, contact form, booking CTA, footer; theme presets incl. the Heliotrope aesthetic. One system serves both modes below.
- Key upgrade over the original thesis: the AI generates **into** the component system (composes blocks + copy) instead of raw HTML. Constrained output structurally shrinks the handholding gap the whole business rests on — less QA per site, higher volume. Her QA pass remains the premium-tier quality guarantee.
- Two modes, one system:
  - **Mode A — done-for-you freelance (build first):** she submits the intake → AI composes → her QA pass → deploy. Premium pricing; this is the original Stem Cell thesis, upgraded.
  - **Mode B — self-serve builder (later):** public page, customer arranges blocks themselves, deploy, Apple Shortcut → home screen. Lower price or free; prestige/portfolio play.
- Deploy design (from the app-builder plan): Cloudflare Worker `POST /deploy` with GitHub App token in secrets → commits site + intake JSON to private monorepo `client-sites/<slug>/` (stored intake JSON = every site re-editable) → served live from Cloudflare at `<slug>.sites.<domain>`. $0 incremental. Builder page itself on Cloudflare Pages — private repos can't host GitHub Pages on the free plan.
- Home-screen piece: every site ships PWA-ready (manifest, apple-touch-icon generated from logo, standalone meta tags); one shared "Open my site" Apple Shortcut via iCloud link; instruction card covers the final user tap (iOS never lets a shortcut add itself to the home screen).
- Sequencing (her call 2026-09-29): build it for herself first as the freelance tool, private repo. Advertise the builder on her GitHub for prestige only if freelancing doesn't make enough money. Public-facing only when polished — portfolio bar applies (no AI credit, plain human copy).
- Technical plan: `files/app-builder-plan.md` (now Stem Cell's build plan; Mode A builds first).
- Intake form v3 built 2026-09-29: `preview/intake-form-03.html` — full visual redesign after "looks AI-generated" feedback. Researched AI-slop markers first (purple gradients, Inter-everywhere, ✦ sparkles, centered heroes, numbered 01/02/03 cards, pill buttons, one accent doing everything, template copy). New committed identity: "specimen record" lab-notebook concept — Didot serif display headlines, mono lab-record labels, hairline rules instead of cards, flat botanical green + marigold palette, custom cell-division SVG mark, left-aligned editorial layout, ink-black rectangular buttons, voice-y copy ("Every site starts as a single cell.", "Grow the site file →"). Same 10-step flow, integrations, schema v2 JSON. Verified full Playwright walkthrough: no JS errors. v2 kept at `preview/intake-form-02.html` for history.
- Intake form v3 rejected by Prachi: still reads AI-generated. Honest diagnosis: v3 landed in the beige+serif+mono gravity well (itself a known AI tell); the uniform stacked-form template was the deeper problem.
- 2026-09-30: built 3 direction mockups (`preview/directions.html`, dirA/B/C.png): A·Night greenhouse (dark), B·Seed packet (zine), C·Ledger (ruthless plain). Prachi picked A and asked to deepen the botanical/stem-cell theme — real botany: plant stem cells live in meristems, which are totipotent (one meristem → root, stem, leaf, or bloom; one seed → any flower).
- Intake form v4 (`preview/intake-form-04.html`, 2026-09-30): Night greenhouse, botanical growth-stage framing. Welcome "One seed. Any flower." + meristem field note; 01 the seed (business), 02 the roots (contact), 03 the graft (integrations — grafting joins new growth to established stock), 04 the bloom (branding), 05 the branches (sections), 06 the fruit (services), 07 the seasons (hours), 08 the pollen (copy), 09 the pressing (photos+notes, herbarium pressing), 10 herbarium sheet (review). Vine progress bar that sprouts leaves per completed step; sprout SVG mark; deep green-black + marigold + leaf green; Didot roman (no italic accents). Full Playwright walkthrough 2026-09-30: zero JS errors, WhatsApp prefill OK, schema v2 intact, review Edit jump-backs OK. Prachi approved v4 2026-09-30 ("yes thats great") — now trying it herself on her phone.
- v5 (`preview/intake-form-05.html`, 2026-09-30): fleshed out per her notes — 12 steps (split bloom/opening, new 11 "sun & water" step with must-haves vs nice-to-haves, "collected by" moved to review as herbarium label); 17 themes + 8 fonts + mood selector (calm/bold/playful/luxe); subtitles clarified (kickers keep the poetry, questions plain: "What are they already paying for?", "When is it open?", "What should the site say?"); ripening vine progress (green→marigold), sprouting leaf animations, step transitions, button/input/selection glows, drifting pollen on welcome, `prefers-reduced-motion` respected. Schema v2 additive: `branding.mood`, `needs:{requirements,wants}`. Full Playwright walkthrough: zero JS errors, all 11 review rows render, edit jump-backs OK. Awaiting her verdict on v5.
- v6 (`preview/intake-form-06.html`, 2026-10-10): her ask — welcome now forks on "What are we growing?" (Business / Personal cards). Personal gets its own 11-step flow: the seedling (name/tagline/city), roots (email/IG/X/LinkedIn), light graft (contact form, email list, IG feed), bloom, opening, personal branches (about/gallery/projects/writing/timeline/favorites/links/contact), the harvest (showcase items), pollen (bio + kind words), pressing, sun & water, herbarium sheet. No hours step. JSON gains `site_type`; personal emits `person`/`showcase`/`kind_words` instead of `business`/`services`/`hours`. Business flow unchanged (12 steps). Both flows verified end to end, zero JS errors.

## Design-quality rule (Prachi's standing instruction, 2026-09-28)
When the AI generation step handles any visual/design request:
1. Research good aesthetic design for that specific element — don't design from vibes alone.
2. Study the client's reference images with eyes open (actually view them) while generating — extract concrete design tokens: composition, palette hexes, shapes, edge quality, mood.
3. Build, then self-check the render against the references side by side before showing anyone.
4. Report what was studied and what changed, honestly noting remaining diffs.
Her observation: direct encouragement to take time and prioritize quality over speed ("research and spawn subagents, prioritize quality not speed") consistently produces better design output than rushed iterations. Treat every design task as deep work by default — never wait to be told to take it seriously.

## Art-direction form pattern (proven on Heliotrope 2026-10-02 — reuse for client work)
- When a client (or Prachi) needs to give art direction across many UI elements, build an interactive form artifact: one card per element + global sections (material, color, typography, motion, glows, animations, page composition). EVERY option carries a live example visual (font pills set in their own font, treatments as live swatches, animations actually animated) — "example visual is the best way to connect our interpretation." Guided choices + free-text vision field per element, abstract prompts where taste lives ("when is rainbow too much?"), a "start from the reference language" prefill, editable color pickers with live preview, and a compile-to-markdown button the client pastes back. Nothing saves; state lives in the page.
- Research first: how pro design systems enumerate components (Apple HIG / Material taxonomies), mark each item NEEDS EYE vs CAN INHERIT, and explicitly call out the typically-forgotten (empty states, disabled states, skeletons, tabular numerals, date/time pickers, destructive confirms, reduced motion, share/export styling).
- Reference artifact: Heliotrope Art Direction Form (built 2026-10-02).
- Font-hunt sources for client work: https://www.awwwards.com/awwwards/collections/free-fonts/ and https://www.fontspace.com/ (fontspace = personal-use demos; flag licensing if a client project goes commercial).


## NEVER LOSE HER WORDS — high priority (Prachi, 2026-11-06, 'Never do that again')
- Any surface she writes, taps, or picks in — forms, intakes, art direction, planners — MUST autosave every input as she goes (localStorage at minimum), restore on reopen, and show a visible saved indicator. Verify persistence by test (type -> reload -> confirm restored) BEFORE delivering.
- A writing surface whose contents can vanish when a view closes is a critical defect, not a simplification. Her words are the scarcest input in the whole system; losing them once (Vivarium form, 2026-11-06) is the standing example.
- This applies to Muse's own builds AND to the Stem Cell pipeline (client intake forms included): an intake that can drop a client's words fails the same way.
