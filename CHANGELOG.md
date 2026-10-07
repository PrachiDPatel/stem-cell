# Stem Cell changelog

Newest first. Every entry is a push by the continuous Stem Cell agent (or a direct build session).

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
