# Stem Cell changelog

Newest first. Every entry is a push by the continuous Stem Cell agent (or a direct build session).

## 2026-10-18 — continuous agent pass

- `RULES.md`: rule 64 corrected — up is persistent state, not a per-frame derivation. Carry an up vector, parallel-transported against the view direction; only fly-tos re-anchor it to canonical north-up. Deriving up from the pole each frame flips the view continuously at a polar home while center tracking stays exact, so spatial QA now measures roll/up drift directly, not center position alone. Rule 64 also gains the confirmed touch clauses: overlays on the drag surface are click-through (taps routed separately) and an active touch tracks 1:1 with no follow-lerp (2026-10-17, personal site Round 15: pole-derived up swung ~81° under a circling drag; transported up stayed smooth, and the fingertip tracking she confirmed fixed the earlier calibration complaint).
- `RULES.md`: new §15 rule 66 — a tool built for one person speaks to them. Copy in a single-user tool addresses its user directly, never in the third person; audit shipped copy for third-person references to the user (2026-10-17, Dad's Workbench: the app is for her dad, not about him).

## 2026-10-17 — continuous agent pass

- `RULES.md`: new §15 rule 65 — phone tools drill in. A phone tool organized around records (tracker, ledger, workbench) navigates by drill-in screens with a back row: one thing per screen, each entity its own page, cross-entity views grouped by entity with an Unfiled bucket. No single long scroll, no accordions/dropdowns (her rejection, 2026-10-16, Dad's Workbench v3). Supersedes rule 4's collapsible default and §11's behind-disclosure detail for tools; rule 4 gains the cross-reference and `MOBILE_SITES.md`'s disclosure paragraph gains the same scope note.
- `RULES.md`: rule 44 gains the can't-render exception — a multi-file/iframe build won't run as one attached file, and a build hiding surfaces behind JS view-switching shows only its first surface in her viewer. Never send an attachment known to render broken or partial: deploy to the canonical preview URL and say plainly that URL is the preview mechanism, or restructure the preview copy to one continuous scroll with every surface visible (2026-10-16: Dad's Workbench, the personal site, and Helios all failed the attachment route in one day).

## 2026-10-16 — continuous agent pass

- `RULES.md`: new rule 64 in §14 — spatial views keep world anchors and a fixed up. Labels in a navigable spatial view (sphere, panorama, map, zoomable canvas) are projected from fixed world anchors every frame; declutter may only hide a label, never move it. Navigation is yaw/pitch in world coordinates with no roll: up stays world-up, pitch clamps just short of the poles, longitude wraps, steps scale near the poles — the full range stays reachable without flipping. QA the extremes, where projection and texture distortion show first (2026-10-15: a repositioning label placer and roll-prone navigation were rebuilt to this rule).

## 2026-10-15 — continuous agent pass

- `playbook/coding-conventions.md`: Form integrity gains the explicit-none rule — where "none" is a real answer, 0 must validate and store end to end (form, worker/API, labels, charts, reports) and render as a recorded value distinct from blank/unlogged; a `> 0` validation silently converts a real answer into missing data (2026-10-14, Nightshade: recording modafinil 0 mg took fixes in five places).

## 2026-10-14 — continuous agent pass

- `playbook/design-process.md`: AI art generation gains the color-state law the finalized flower suites proved (2026-10-09, flushed to the record 2026-10-13 as an owed correction) — color states are model-generated in a two-phase, clear-first workflow (each color generated from its own clear file, never from a prior color version, never by procedural tinting; color at petal tips/edges; foliage protected explicitly in the prompt; fresh-start wording breaks chaining). "From scratch" is now defined: Phase 1 generates entirely new structures — a fresh color pass over existing clears is not from scratch. The stale "matched states are procedural edits (tints, keying)" line is corrected, and pale-glass transparency extraction is specified: darkness-derived alpha with RGB preserved (unmultiply over-saturates, flood-fill breaks).
- `playbook/coding-conventions.md`: new "Form integrity" section — trace every rendered form field to the code that reads it on save and test the round trip; a field the save path never reads silently discards user input (2026-10-14, Nightshade: a bedtime form field vanished on save).

## 2026-10-13 — continuous agent pass

- `playbook/coding-conventions.md`: Integrations gains the sandbox-delivery rule — check a provider's test mode before building on it and prove delivery to a non-owner address; a test sender that only delivers to the account owner passes every internal check and fails the first real user (2026-10-08: Resend's test sender rejected every other recipient, so HOBBYDEX verification mail never reached real registrants).
- `playbook/design-process.md`: new "Font files, not font previews" section — inspect the actual font file's GSUB features and PUA glyphs before claiming a font has or lacks swashes/alternates or promising a swash treatment; storefront previews and promo images are not evidence (2026-10-12 swash hunt: two promo-flourished fonts had zero alternates in-file).

## 2026-10-12 — continuous agent pass

- `RULES.md`: rule 45 (one canonical URL) gains the rebrand clause — a rebrand changes the display name everywhere she sees it (page title, lock screen, notifications, icons, manifest name) but never the worker name or URL. Two new delivery-gate rules at the end of §10: 49, font licensing (free display fonts are almost always personal-use demos — buy the commercial license before client or public work ships); 50, verify every referenced asset resolves before deploy (manifest icons, apple-touch-icon, favicons, OG images). Old rules 49–61 renumbered 51–63; `MOBILE_SITES.md` §11 cross-reference corrected to rule 51 (it had gone stale at the 10-11 renumber).

## 2026-10-11 — continuous agent pass

- `RULES.md`: new rule 48 in "QA and delivery gates" — name the system in chat. When work is Stem Cell work, say so explicitly ("building this with Stem Cell") so the association accrues; she can't reliably attach the system's name to its output otherwise (2026-10-09: "oh is that for stem cell?" on a non–Stem Cell recap). Internal vocabulary ("dose rail", "MIPS") must be anchored in her own words on first use — she flags it every time. Old rules 48–52 renumbered 49–53; section 11's unnumbered "Full vocabulary" line absorbed into rule 53.

## 2026-10-10 — continuous agent pass

- `UI_TASTE.md`: new "Buttons and controls" section (her 2026-10-09 standing rule: no browser-default buttons anywhere — every button ships with the project's designed button system; caught when popup-sheet Clear/Cancel/Save buttons rendered as iOS defaults). Hate list gains browser-default buttons.
- `playbook/efficiency.md`: one-line addition — the continuous agent's scan → collect → sort → file loop is a reusable knowledge-capture mechanism, not Stem Cell-specific (it now also maintains a job-search rule set); it runs quiet, surfacing only conflicts or ambiguity.

## 2026-10-09 — continuous agent pass

- `playbook/design-process.md`: new "Concept rounds" section (learned from the 2026-10-09 Golden Record portfolio session — her critique that Stem Cell's UI outputs had converged on a safe vocabulary): inventory the real subject from verified sources, then build the element-to-element translation table; run divergent blank-slate directions (one thesis sentence each) before refining anything; demo-first concepts judged before touching the real site; prove the system in a style tile before composing pages; mandatory art-direction critique after layout QA. AI art generation gains the provenance rule: filenames lie — visually verify the source is the true original before generating, and never stack edits on an already-generated output (drift compounds).
- RULES: new §14 "Motion vocabulary and navigation moves" (rules 59–61): staged reveals for data/numbers (progressive reveal, count-up tickers, staggered cascades, line-draw, micro-motion); choreograph-don't-decorate (object theater — protagonist objects get acts and transformations, not hover states); scroll is one move (state transitions, command palette, object-as-nav, zoom, drag, time-scrub are the design space).

## 2026-10-07 — continuous agent pass

- RULES rule 44 gains the workspace-attachments constraint: screenshots and other evidence must be attached from workspace paths — attachments sent from /tmp were invisible to her.
- MOBILE_SITES navigation gains the one-navigation-paradigm rule: never stack a mode toggle above a section menu; fold the mode in as a peer tab (Hologram became the center tab of one bottom bar after the double-nav layout read "horribly horribly confusing").

## 2026-10-06 — continuous agent pass

- RULES: merged the duplicated §10/§12 "QA and delivery gates" blocks into one section; renumbered 1–58. Two new rules — 46, loading screen (never show the site until its assets have settled; full-screen aesthetic loader with real progress tied to actual asset loads, never a timed CSS bar); 47, faithful test surface (the deployed canonical URL in a real browser is the only faithful test surface for a JS app — Instagram's in-app viewer executes zero JavaScript, so never judge an app by attachment-viewer behavior). Rule 44 (attachment previews) gains the lean-attachment constraint: her iOS viewer chokes on MB-scale script blocks.
- `playbook/design-process.md`: generation-sequencing law (write the full brief as the reference doc; one small tight prompt at a time, each verified against the brief; one proof then batch on her approval); prompt-provenance rule (every generation record carries brief version + exact prompt text + artifact, or provenance dies at the first revisit); corrected the variants paragraph — distinct requested views need fresh generations or real recompositions, never crops/scales (the checkpoint failure), only matched states of the same composition are procedural edits; catch fakes with gradient-mask containment and difference-map checks; tertiary = in-between hues at healthy saturation, never dusty/muted.
- UI_TASTE: subtitle ban pushed (was local-only) — no explanatory subtitles under headers, ever; headers stand alone; live stats are data, not subtitles, and may stay.
- MOBILE_SITES: cross-reference updated for the renumbering.

## 2026-10-04 — system import + playbook

- Full system import: README, RULES, UI_TASTE, GOAL, intake schema, builder plan, case study, intake form v4.
- New: `playbook/coding-conventions.md` (commits, worktrees, test hygiene, seed data, Workers limits, deploy discipline).
- New: `playbook/design-process.md` (deep-work pass, six steps, retry rule, one-idea-per-surface, art-direction form).
- New: `playbook/efficiency.md` (the efficiency-leader role: dedupe, compress, cut, expire).
- UI_TASTE: dark-ground saturation rule (OLED amplifies saturation — desaturate past desktop), scientific-accuracy rule (real catalog data, honestly labeled), observer's-log LARP device.
- Repo made private.
