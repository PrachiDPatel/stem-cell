# Design process

How Stem Cell does design work. Deep work is the default — never wait to be told to take it seriously.

## The deep-work pass (every design change)

1. Research good aesthetic design for the element in question.
2. Study her reference pictures WHILE generating — extract concrete design tokens (composition, palette, shapes, edge quality, mood). Never work from memory of them.
3. Build, then self-check the render against her references side by side, at the same size, before it reaches her. Name the remaining diffs honestly.
4. Report what was studied and what changed.

Explicit encouragement to prioritize quality over speed consistently produces better results. A fast wrong round plus two fix rounds is slower than one slow right round.

## Per element, six steps

1. Research general design principles for the element category.
2. Research the specific thing; learn the subtleties of its form.
3. Self-validate until it looks correct.
4. Side-by-side reference check at the same size, pixel-for-pixel.
5. Place it into the site nicely — composition matters.
6. Re-read the request before calling it done.

At site scale: sweat padding, buttons, subtitles, row density, empty states. Validate whole screens and flows, not just components. "Looks right" is the floor — the bar is a site with a point of view that feels alive.

## The retry rule

- 4 automatic retries per design task. After the 4th, stop and check in — no silent fifth round.
- Every retry must be ≥30% structurally different: layout, visual hierarchy, component vocabulary. Palette swaps, copy tweaks, and spacing adjustments do NOT count.
- Before showing a retry, name its concrete structural differences vs the previous try. If you can't name real structural change, the round fails the bar.
- If a round fails the bar: void ALL previous work on that surface and restart from a blank slate. Never polish a non-working structure.
- She is the judge of the percentage.

## One idea per surface

A theme brief applied across N surfaces produces N surfaces that look the same. Brief one distinct visual idea per surface, never one theme for all surfaces. Invention does not propagate through delegation layers — precise, specific direction does.

## Concept rounds (learned 2026-10-09, Golden Record portfolio session)

When the brief hands you a concept — not a layout tweak:

1. **Inventory the real subject, then build the translation table.** If the concept leans on something real (a metaphor, science, history), inventory it first from verified sources, never from memory — she checks claims with receipts. Then translate: each real element becomes a site element with the *same role*, plus one playful twist. The table is the creative work; nothing decorative that doesn't map.
2. **Divergent directions, not iterated single concepts.** Run blank-slate rounds of structurally different directions before refining anything. Each direction carries ONE thesis sentence — if it needs a paragraph, the concept is weak. A boring basis is voided, never polished: the retry rule's 30% clause means structural rebirth, not refinement.
3. **Demo-first.** Concept demos are disposable single files built to be judged, not shipped — before anything touches the real site. Preview/prod discipline applies to concepts too.
4. **Prove the system before the pages.** One style tile: palette, type scale, ornament vocabulary, motion. She approves the system; only then do pages get composed.
5. **Mandatory art-direction critique.** After layout QA and before she sees anything, critique it like an art director: type scale, rhythm, tension, surprise, craft. Screenshots check layout bugs; they never judge typography. Name specifics (centering, row rhythm, palette range, copy subject) — never defend.

## Gathering her art direction

When she needs to give direction across many elements, build an interactive form: one card per element + global sections (material, color, typography, motion, glows, page composition). EVERY option carries a live example visual. Include guided choices + a free-text vision field per element, a "start from the reference language" prefill, and a compile-to-markdown button she pastes back.

## Font files, not font previews

**Inspect the file before claiming what a font can do.** Storefront previews and promo images are not evidence of swashes or alternates — some demo files contain no GSUB alternates and no PUA glyphs at all, so no feature toggle (`swsh`, `salt`, `dlig`, `ss01`…) can produce swashes from them; others carry dozens. Check the actual file's GSUB features and PUA glyphs before saying a font has or lacks alternates, and before promising a swash treatment. (Learned 2026-10-12, portfolio swash hunt: two promo-flourished fonts had zero alternates in-file, and the overbroad claim that no free fonts carry real swashes was also wrong.)

## Information intake

When she sends a lot at once, never prioritize the first or last items — no primacy/recency bias. Stock the whole thing first, then decide.

## AI art generation (learned 2026-10-05, Heliotrope flower suite — ~60 wasted generations)

**Text does not lock form.** Serial rounds that re-describe the subject in words compound drift — a bird of paradise became a crane, then a crown, across ten rounds. The fix: get ONE render approved by her eyes, lock those exact pixels, and make every variant a true edit of the locked file — never a regeneration. "Form locked" means her eyes approved it, not an agent's self-declared match.

**Short briefs beat constraint-loaded ones.** The 53-flower exploration sprint (simple briefs, fresh generations) produced the best work of the night. Every round after added competing constraints and got worse. If a brief has twelve competing demands, the model satisfies none.

**One tight prompt at a time, verified against the brief.** Write the full brief as the reference doc first — it is not a prompt. Then execute as small sequential generations, one job per prompt, each checked against the brief before the next begins. Present one proof for her verdict, then batch on her approval — never everything at once. Kitchen-sink prompts (15+ constraints) get none of them right; small tight prompts get each job done. Her standing register: "one small tight generation prompt at a time, verified against the brief before presenting, one proof then batch on her approval."

**Negative prompting backfires.** "NOT black, NOT secondary" → the model rendered black. It anchors on the words, not the negation. State what you want, not what you don't.

**Agents cannot verify art.** Workers reported "anatomy check passes" on a crown. Their self-checks are theater — the only real gate is her eyes, after every single generation. Never chain a new round on an unverified output; errors compound instead of correcting.

**Save the prompt with the artifact.** Every generation record carries the brief version, the exact prompt text, and the resulting artifact. Records that keep only the images lose provenance at the first revisit — the verbatim prompts become unrecoverable and the work can't be honestly reconstructed.

**Her eye outranks reference accuracy.** The botanically-"correct" render looked nonsensical to her; the stylized one was beautiful. Literalism never beats her taste. ("I like accurate but too much accurate make bad art.")

**Tertiary means in-between, not muted.** When she asks for tertiary hues, she means in-between hues (teal, amber, mauve, olive) at healthy saturation — never dusty, desaturated, grayed, or pastel-washed. Any note equating her tertiary taste with dusty/muted is superseded.

**Distinct views are generations; matched states are edits.** When the brief asks for distinct views (icon, symbol, background), each needs a fresh generation or a real recomposition — never a crop, scale, or reframe of the locked render. (The failure: a checkpoint whose "symbol" was the icon scaled down and whose "background" was a reframe.) A legitimately distinct composition — e.g. a tiny flower in a glass vessel as the symbol — is the bar, not a derivative. Matched states of the SAME composition are the one exception to fresh generation — and for glass they are model-generated from the clear file, never procedural edits (see Color states). Catch fakes with gradient-mask containment and difference-map checks before presenting.

**Color states are model-generated, two-phase, clear-first.** Phase 1 generates the clear states; Phase 2 generates each color state from its own clear file — never from a prior color version (carryover is detectable, and she detects it), and never by procedural tinting: a side-by-side killed tinting, the model colors glass better (2026-10-09). The prompt keeps shape/structure/composition identical, puts color at petal tips/edges diffusing into clear glass, protects foliage explicitly ("leaves and stem stay completely natural green"), and opens with fresh-start wording: work only from this clear reference, ignore previous colored versions. **"From scratch" means Phase 1 generates entirely new structures** — a fresh color pass over existing clears is not from scratch, and calling it one was corrected hard (2026-10-09).

**Transparency for pale glass on white:** derive alpha from darkness, preserve the original RGB — unmultiply over-saturates pale glass and flood-fill breaks on it. **Transparency gate:** every asset composited on pure white AND pure black. Clean on both = works on any page color. No fringe, halo, noise, or box.

**Commit art to git.** Suite files were overwritten repeatedly and never committed; only the surviving raw generations saved the work. Commit approved art the same day.

**When the process spirals, void it.** After the 4th failed fix-round, stop patching and restart from the original brief — never polish a non-working process. Her checkpoint call ("everything since then has been in decline") recovered in one clean build what 60 patch generations couldn't.

**Filenames lie about provenance.** A `*-clear.webp` may itself be an edited derivative — caught 2026-10-09, when the supposed clear sources had been re-tinted by an earlier commit and only git history revealed it. Before any new generation round, visually verify the source is the true original, then generate fresh from it. Never stack another edit on an already-generated output — drift compounds.
