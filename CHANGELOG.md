# Stem Cell changelog

Newest first. Every entry is a push by the continuous Stem Cell agent (or a direct build session).

## 2026-12-17 — continuous agent pass

- `playbook/coding-conventions.md`: the idempotent queued-send rule gains stdin token transport — tokens go to helper processes over stdin, never as command-line arguments, where process listings expose them (2026-12-16 mailer fix).

## 2026-12-15 — continuous agent pass

- `playbook/coding-conventions.md`: the idempotent queued-send rule gains token-conditional sent-marks — a mark applies only while the record's token still matches the one sent, so a token rotated between send and mark stays a new send instead of being marked done.

## 2026-12-14 — continuous agent pass

- `playbook/coding-conventions.md`: Integrations gains the idempotent queued-send rule — fetch all pending queues first, record successful sends in a durable private ledger keyed by token hashes, and defer only database sent-marks if that write fails, so recovery reconciles instead of resending; rate-limit, recovery, and partial-failure cases are tested in simulation (2026-12-13 mailer defect).

## 2026-11-26 — continuous agent pass

- `RULES.md`: rule 47 amended — a reused browser profile is not a clean test surface: its cache/localStorage can present an old build or stored content absent from the current build as if live, so any content or defect found in a browser inspection is confirmed in the fetched live bytes before it is reported (2026-11-26 family apps check: phantom 555-010x doctors flagged and withdrawn).

## 2026-11-24 — continuous agent pass

- `RULES.md`: new §24 rule 81 — lock the display voice first, build the pairing around the pick: fonts are presented as a pool of individual display candidates set live in the client's own name and product words, never as finished pairing stacks and never by name alone; the display voice stays display-only (never under ~28px, never for prices, specs, or body), with legibility held by the supporting pairing (2026-11-23, Siam Soul: four pre-built stacks rejected wholesale, a single pool-board pick locked immediately).

## 2026-11-22 — continuous agent pass

- `RULES.md`: new §23 rule 80 — no primary colors: never ship a bold primary (pure red/blue/yellow, platform defaults like Apple's #ff3b30 included) as a UI color; every color is complex and derived, shifted until it belongs to the project's palette (2026-11-22, Heliotrope calendar: the bold red was rejected — "Remember I hate primary colors" — and a deep garnet crimson approved in its place).

## 2026-11-13 — continuous agent pass

- Recorded the 2026-11-12 visibility change that had no file record: this repo was made public that afternoon on Prachi's explicit direction (verified live: `private: false`, signed-out load), so she can find and use it from her work laptop with Copilot. No commit accompanied the flip at the time.
- `RULES.md`: rule 78 amended — this system repo's public status is her explicit per-repo exception; it does not generalize to client repos (private, always) or family repos (public only on an explicit per-project call).

## 2026-11-12 — portable tool entry points

- Added `.github/copilot-instructions.md` so GitHub Copilot loads the Stem Cell reading order, authority rules, approval boundaries, and design gates automatically.
- Added `AGENTS.md` as the model-neutral entry point for other AI tools.
- Added `PERSONAL_PREFERENCES.md`, a public-safe portable memory covering Prachi's professional collaboration, review, design, data-protection, and quality preferences. It explicitly excludes health, family, relationship, financial, credential, location, employer-internal, and client-private information.
- Updated `README.md` to route every model through the new entry points and preferences page, name the repository as the portable system of record, and point readers to intake form v6 instead of v4.

## 2026-11-11 — continuous agent pass

- The staged chain recorded below from 2026-11-04 through 2026-11-10 (rules 67–77, GOAL.md, intake form v6) landed on 2026-11-11 as commit 618d730c after the GitHub token was renewed; post-push blob SHAs re-fetched and matched local byte-for-byte. The "staged, not yet pushed" headers on those entries describe their state on their own dates.
- `RULES.md`: new §22 rule 78 — repo visibility is decided per project type, never assumed: freelance/client repos are private, always; family repos may be public only on her explicit call for that project; uncertain visibility or scope means ask (2026-11-11, GitHub repo sweep).
- `RULES.md`: new §22 rule 79 — commit at real work points in work-sized chunks; no commit spam, no mass dumps to inflate the contribution graph (2026-11-11, her rule).

## 2026-11-10 — continuous agent pass (staged, not yet pushed — GitHub credential still rejected)

- `RULES.md`: new §21 rule 77 — deploy only what the change intends: diff build output against live before a full-rebuild deploy; if local output has drifted app-wide, deploy surgically on the live generation's shell, restore local output to production plus the intended change, verify only the intended keys/content were touched, and park the drift for a deliberate decision (2026-11-09, Heliotrope Nightshade report page: ~600 B/page of unshipped glass CSS kept out of production; 4 keys written, 112 pages untouched).

## 2026-11-07 — continuous agent pass (staged, not yet pushed — GitHub credential still rejected)

- `RULES.md`: new §20 rule 74 — calibrate register to the end user, not the client: name the end user and target register in the style guide before locking a direction; "fresh" fails at two poles (dark-tech gloomy, rounded-candy kiddish); motifs survive a register change, renderings don't. (Written into the local Stem Cell files by the 2026-11-06 Dad Depot build session on her order but missing from this chain; carried in by this pass.)
- `RULES.md`: new §20 rule 75 — consolidation is zero-loss and zero-redundancy, conflicts flagged never silently resolved, audits prove it; credentials redacted in deploy-bound merges and a redacted copy never overwrites its source; sync conflicts overwrite neither side and deletions are reported, never mirrored (2026-11-06, Heliotrope consolidations + Drive sync).
- `RULES.md`: new §20 rule 76 — a reusable or multi-user build ships free of its seed owner: audit manifest, seeds, defaults, dead code, and reachable prototype pages for first-owner leakage before delivery (2026-11-06, HOBBYDEX audit).
- `RULES.md`: rule 46 refined — the loader gate is the protagonist surface's assets, not the whole site's: loader paints inline from first bytes, first-surface art gates release, hard ≤4s cap releases to fallbacks (2026-11-06, Medicine Garden loading fix, deployed).

## 2026-11-06 — continuous agent pass (staged, not yet pushed — GitHub credential still rejected)

- `RULES.md`: new §19 rule 72 — never lose her words: every writing surface (intakes, art-direction forms, planners) autosaves every input, restores on reopen, shows a saved indicator, and is persistence-tested before delivery; attachment-viewer localStorage is per-open ephemeral, so attached forms deliver by compile → paste back, never by a persistence promise. Supersedes the art-direction form's old "nothing saves" pattern.
- `RULES.md`: new §19 rule 73 — discrete elements ship as true transparent cut-outs, alpha verified; baked backdrops and rectangular picture blocks fail.
- `RULES.md`: rule 44 refined — script-inserted images are the class her phone viewer drops (static markup/CSS images load, even in lean files); every version she is shown ships under a fresh filename, and choices must be verified perceptibly different at phone scale (100% crops for sub-visible differences).

## 2026-11-05 — continuous agent pass (staged, not yet pushed — GitHub credential still rejected)

- `RULES.md`: rule 71 refined — the pre-deploy local execution check must also exercise the protagonist surface's primary controls (tap/click them and assert the intended panel, sheet, or state change opens), not just assert zero page errors and a clean render. A surface can render error-free while its hit regions are misrouted to the container behind it (2026-11-04, PillBox v7: the big-screen mesh carried its lid's kind tag, so every info tap toggled the lid instead of opening the detail sheet — found only by an automated tap sweep).

## 2026-11-04 — continuous agent pass (staged, not yet pushed — GitHub credential still rejected)

- `RULES.md`: new §18 rule 71 — a multi-file/module build gets a local execution check before it deploys. Byte-equality proves nothing about whether code runs; load it locally in a browser context that executes its modules, assert zero page errors and that the protagonist surface renders, then deploy (2026-11-04, PillBox: a one-token typo in a deployed module build killed all 3D on her phone — she caught it, not QA).
- `RULES.md`: rule 44 gains the embedded-image clause — compress images before embedding in a preview attachment (small WebP, sized to display); heavy data URIs are silently dropped by the chat viewer even when the file is fine (2026-11-03, Medicine Garden: two ~170 KB images in a 672 KB file dropped; slimming to 17 KB / 72 KB WebP fixed it).

## 2026-10-31 — continuous agent pass (staged, not yet pushed — GitHub credential still rejected)

- `RULES.md`: new §17 rule 70 — seeded values are their own save path. Seed/sample records write through a different path than user-entered data and can collapse a real value to 0 on save/reload while form saves pass; verify seeded values survive a reload (2026-10-30, HOBBYDEX: legendary 300h card and SOURDOUGH 3h sample both collapsed to 0 in one day).
- `RULES.md`: rule 69 gains the reset-only corollary — where a build keeps its own accounts, passwords are hash-only and recovery is a reset link/code, never a returned password, masked or otherwise (2026-10-30, HOBBYDEX).

## 2026-10-25 — continuous agent pass

- `RULES.md`: rule 68 refined before its first push — the hard-block/warning line is create-vs-edit, not just conflict-vs-implausible. Creating a new record that overlaps an existing one hard-blocks (existing record named, open-it-for-editing offered); editing an existing record into overlap warns only, and a record never counts against itself; a create that is both implausible and conflicting blocks (2026-10-24, Nightshade overlap build, verified in preview).

## 2026-10-24 — continuous agent pass

- `RULES.md`: new §15 rule 68 — validation warns, it doesn't trap. An implausible-but-enterable value in a phone tool gets a warning, not a hard block, because the user may need to save first and edit back into place; hard blocks are reserved for true conflicts such as an overlapping save (2026-10-24, Nightshade: a >20h sleep entry was fully blocked and she could not enter it to edit it back).
- `RULES.md`: new §16 rule 69 — outsource trust on commerce builds. Hosted checkout only (no card data touches the site; PCI SAQ-A), platform-run customer accounts, processor-side fraud screening, and verify a platform's payment gateway operates in the client's country before recommending it (2026-10-23, Siam Soul: Shopify Payments is unavailable to Thailand-based businesses).

## 2026-10-20 — continuous agent pass

- `RULES.md`: new §15 rule 67 — a tool for organizing must let its user organize. Content on every surface is add/edit/delete-able by the user in the app; a read-only display of her own information fails even when the design is approved. Derived views rebuild from the organized state, and the state exports/imports (2026-10-19, Heliotrope fresh rebuild: V1 approved as "already way warmer," still the miss — she uses it for organization; V2 added Organize mode to every page).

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
