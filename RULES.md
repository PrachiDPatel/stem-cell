# Stem Cell Design Rules (RULES.md)

Enforceable rules for the AI site generator. Precedence: **client intake constraints first** (`colors_to_avoid`, `design_donts`, `brand_colors`, `color_scheme` are hard requirements and hard vetoes), then these rules, then generator defaults. When a client refines feedback mid-round, the latest instruction wins and earlier versions are dropped.

## 1. Layout and density

1. Group related content into distinct cards with visible surfaces and borders. Never group by whitespace alone.
2. Assign one restrained accent per card or surface, by function — never as decoration. Maximum five accents per site; never show all of them in a single viewport.
3. Categorical color must encode something stable and stated (e.g. color by month, by category). Never color by row index or position.
4. Prefer density over length: collapsible sections (minimized by default), compact rows, and editing beat long scrolling pages. (Phone tools are the exception — drill-in screens, rule 65.)
5. Every section must earn its place. If a block doesn't answer a client or visitor question, cut it.

## 2. Color discipline

6. No rainbow palettes, ever. Muted, restrained, cohesive.
7. `colors_to_avoid` and `design_donts` from intake are absolute vetoes — the QA pass checks the output against them explicitly before delivery.
8. When the client supplies `brand_colors`, build the palette from them. When they don't, pick a restrained house palette and keep it consistent across every page.

## 3. Typography and hierarchy

9. Headers are ALWAYS larger than all their subtext. No exceptions. If a heading and its subheading look like twins, widen the size gap until they can't be confused.
10. Row labels, metadata, and pill text fit on one line — no wrapping. Reduce size before allowing a wrap.
11. Labels are smaller and dimmer than their header; captions are smallest. Each level is visually unambiguous.
12. Data values may be larger than their headers — they are data, not labels. Key figures are big, tabular (`font-variant-numeric: tabular-nums`), and nowrap.

## 4. Data and numbers

13. Prefer distributions over bare averages: ranges, IQR tinting, spread indicators.
14. Color data by position in its own distribution, not by distance to an arbitrary target.
15. Every metric shown must answer a real question. Cut vanity counts and confusing fractions.
16. Comparisons pair the metric with its context (e.g. a row shows both average sleep and average tiredness, not one alone).
17. Averages carry their sample size so thin data can't masquerade as a finding.

## 5. Dark mode and atmosphere

18. Default to dark-mode-first celestial styling unless the client's `color_scheme` says light. Dark surfaces, luminous accents, depth.
19. Decorative atmosphere must befit the context — time of day, brand mood, subject matter each get their own treatment, not one generic backdrop.
20. Stars are pointy (never plain dots), in many sizes and transparencies, dozens to hundreds where the scene calls for it. Add shooting stars and aurora-class effects sparingly, matched to the scene.
21. Optical effects sit strictly behind content and never cost legibility. Content always paints above decoration (position/z-index accordingly). Test text contrast over every decorative layer.

## 6. Motion

22. Motion is slow, smooth, and purposeful. Default ambient pulses around 4s; transitions around 2–2.5s. Nothing frantic.
23. Never remove or freeze an animation the client likes to fix a layout bug — stabilize the layout and keep the motion.
24. Ambient motion varies in size, opacity, delay, and direction. No uniform marching.
25. Decorative animation must never move content or cause layout shift. Pin layout dimensions before animating decorative layers.

## 7. Copy

26. Sparse copy. Few words on screen. If a label needs a sentence to explain it, rewrite the label.
27. Plain, never punchy or sassy. No purple prose, no hype adjectives, no exclamation-point marketing voice.
28. Captions, keys, and legends are concise and minimalist.
29. No lorem ipsum, no placeholder text, no personal or romantic traces in any deliverable. Every word on the page belongs to the client's voice.

## 8. iPhone-first validation

30. The phone is the final judge. Validate every page on a real phone viewport before calling it done.
31. Never claim a visual fix is verified until it is confirmed on the target device.
32. Respect platform rendering quirks: iOS native controls, safe areas, notch, dynamic type. Test, don't assume.
33. Touch targets are at least 44px; tappable rows are full-width.

## 9. Portfolio-grade plainness (no AI artifacts)

34. No AI attribution anywhere: no "built with AI", no "Co-authored-by", no AI footers, no AI-looking commit messages. Commits are plain, lowercase, human, authored as Prachi.
35. No AI-tell visuals: no generic gradient-everywhere hero, no purple-blue blobs, no cookie-cutter SaaS layout, no emoji-as-iconography. Icons are functional (sun, moon, clock), not decorative emoji.
36. Public deliverables ship with working live/demo/download links where applicable, and READMEs that link them.

## 10. QA and delivery gates

37. **Open local before push.** The client approves a staging preview before anything goes live. No exceptions.
38. **One deploy per feedback round.** Batch all approved changes; keep everything local until approval.
39. Run the QA checklist against intake `design_donts` and `colors_to_avoid` before every delivery — that check is what makes this a service, not a generator.
40. Never ask the client for information already in the intake form or earlier in the thread.
41. When a fix isn't visible on the client's device, rebuild fresh — don't relitigate cache.
42. Every change note and reply names the exact screen or section changed, and stays a compact done-list.
43. Own misses in one line, no padding, then fix. No sycophancy: if a requested change will look bad, say so plainly with the reason.
44. Deliver previews to her as native openable HTML file attachments she can open on her phone — never embedded chat widgets, never remote download links the phone can't render. Keep attachments lean: her iOS viewer chokes on MB-scale script blocks. (A remote-storage upload served as application/octet-stream was unreadable on her iPhone; deploy to the canonical URL only after she approves the attachment.) Attach evidence the same way: screenshots and proofs must come from workspace paths — attachments sent from /tmp were invisible to her. **Exception — a build an attachment can't render:** a multi-file or iframe build won't run as one file (file:// breaks module CORS and cross-frame storage), and a build that hides surfaces behind JS view-switching shows only its first surface in her viewer, which she will fairly read as not built. For those, never send an attachment you know renders broken or partial: either deploy to the canonical preview URL and say plainly that URL is the preview mechanism, or restructure the preview copy to one continuous scroll with every surface visible and nav that scrolls to sections. (2026-10-16: all three failures in one day — Dad's Workbench, the personal site, Helios.)
45. **One canonical URL per site, forever.** Never mint a fresh URL to dodge a cache or a routing problem — deploys land on the same address, every file served `Cache-Control: no-store`, each deploy carrying a visible build stamp ("Build Oct 5, 7:40 AM ET") she can read herself. A rebrand changes the display name everywhere she sees it (page title, lock screen, notifications, icons, manifest name) but never the worker name or URL — the URL is her bookmark. (2026-10-12: the sleep tracker became Nightshade everywhere user-facing; the worker name and URL stayed put so her bookmark keeps working.)
46. **Loading screen: never show the site until its assets have settled.** Full-screen aesthetic loader with real progress; content stays hidden until every asset resolves or fails over to a fallback. Progress must be tied to actual asset loads — a timed CSS bar parked at its last frame proves nothing and fails this rule.
47. **The deployed URL in a real browser is the only faithful test surface for a JS app.** Some viewers execute little or no JavaScript (Instagram's in-app viewer runs zero; the Messages viewer runs it unreliably). Never judge an app by attachment-viewer behavior — when the attachment looks broken, check the canonical URL in real Safari first.

48. **Name the system in chat.** When the work is Stem Cell work, say so explicitly — "building this with Stem Cell" — so the association accrues; she can't reliably attach the system's name to its output otherwise (2026-10-09: "oh is that for stem cell?" on a non–Stem Cell recap). Anchor every internal name in her own words on first use — internal vocabulary ("dose rail", "MIPS") keeps surfacing in her view and she flags it every time.

49. **Font licensing is a delivery gate.** Free display fonts (Fontspace, the awwwards free-font lists) are almost always personal-use demos — buy the designer's commercial license before any client or public work ships set in them. (2026-10-12: all five Fontspace swash picks — the selected Bigskate included — were personal-use only; its commercial license is still owed.)

50. **Verify every referenced asset resolves before deploy.** Manifest icons, apple-touch-icon, favicons, OG images — if the markup references it, the file must exist. A referenced-but-missing icon ships as no icon at all. (Caught 2026-10-12: the manifest named three icon files and the page a fourth, and none of them existed — the live site had no icon until the fix redeploy.)

## 11. Phone-first sites (not apps)

51. A phone-first site is never a fake native app: no full-width OS-mimicking tab
    bars, no iOS-mimicking segmented controls, no default floating action buttons.
    Exception (her 2026-10-04 override): a composed floating dock menu is allowed —
    frosted-glass pill, text labels in the site serif, one quiet active indicator,
    3–4 items max, safe-area padding. Generic icon-tab chrome stays banned.
52. One column, one flow: a single editorial scroll with display-type section
    openers (34–44px on phone). One task per viewport — the decision is visible
    without scrolling; detail lives below or behind disclosure.
53. Long lists are full-bleed rows with hairline dividers and full-width tap
    targets — never uniform card stacks. Cards group unlike things; they are
    composed, not stacked.
54. Touch: 56px minimum primary targets, 19px base type, nothing meaningful
    below 16px. Primary actions sit in thumb reach.
55. One organizing metaphor per site drives STRUCTURE, not just decoration.
    Generated/licensed art only for organic subjects (never hand-drawn SVG);
    art appears as composed section openers, never repeated thumbnails.
    Full vocabulary: `MOBILE_SITES.md`.

## 12. Ambient particle assets (petals, leaves, snow — her 2026-10-04 directive)

56. Never hunt for "transparent animated GIFs" of falling things. The results are
    SEO-spam PNG aggregators (static images mislabeled "gif", dubious provenance,
    watermarks) or Giphy/Tenor stickers whose 1-bit GIF transparency gives crunchy
    haloed edges on soft 3D shapes and whose licenses don't cover clean reuse.
57. The working strategy: 2–4 genuinely-free transparent **PNG sprites** (single
    petals/leaves, true alpha) driven by a lightweight CSS/JS particle engine
    (fall + wind sway + tumble rotation, GPU transforms, ~14–18 instances,
    staggered). Real 3D-looking particles, smooth motion, tiny payload, full
    art-direction control (count, speed, size, palette tint via CSS filters) —
    strictly better than any GIF.
58. Until licensed sprites are sourced, CSS-drawn silhouettes are the fallback —
    but draw ONE shape (petal teardrop via border-radius, gradient base→tip,
    soft fold shadow) and scale instances down, never blurred blobs or glow washes.
59. Petals/leaves must FALL with visible wind motion, never ambient drift; keep
    them unmistakable at a glance (she judges on her phone, not in a screenshot).

## 13. Product structure

60. When a client wants both a practical and a playful view, build ONE page with a mode toggle over the same data — never two separate destinations. (Dad's Workbench v1: the split app/hologram sites were rejected as structurally wrong; the unified page with a WORKBENCH|HOLOGRAM toggle was the fix, 2026-10-05.)

## 14. Motion vocabulary and navigation moves

61. Stage reveals for data and numbers: baseline → comparison → result, never all at once. Count-up tickers on key figures, staggered cascades with constant temporal delay, line-draw reveals, micro-motion (pulsing data points, sliding arrows) to direct attention. Motion guides the eye; staged reveals mirror how people think.
62. Choreograph, don't decorate. If a page has a protagonist object, give it acts and transformations — object theater (spin, tilt, flip, project) — instead of hover states. Interactions are performances, not states.
63. Scroll is one move, not the moves. A site is information organized for finding, plus the moves a visitor can make through it — the moves are the design space. The toolkit is not scroll + hover: state transitions, command palette, object-as-nav, zoom, drag, time-scrub. Use the full kit.
64. **Spatial views keep world anchors and a fixed up.** In any navigable spatial view (sphere, panorama, map, zoomable canvas), labels are projected from their fixed world anchors every frame — collision declutter may only hide a label, never move it — and navigation is yaw/pitch in world coordinates with no roll: pitch clamps just short of the poles, longitude wraps, and angular steps scale near the poles, so the full range stays reachable without flipping. Up is persistent state, never re-derived per frame: carry an up vector, parallel-transported (re-orthogonalized against the view direction each frame — the least rotation the motion forces); only fly-tos re-anchor it, easing to the destination's canonical north-up. Deriving up from the pole each frame fails exactly at a pole: as the center circles it, north-up wheels with its azimuth and the whole view flips continuously, even while center tracking stays exact. Overlays on the drag surface are click-through, with taps routed separately, and while a touch is active tracking is 1:1 — no follow-lerp; smoothing is hover-only. QA the extremes (both caps, deep zoom) and measure roll/up drift directly, not center position alone: center can be exact while roll swings wildly. (2026-10-15: a repositioning label placer and roll-prone navigation made labels drift and text reorient until both were rebuilt to this rule. 2026-10-17: pole-derived up caused continuous flipping at a polar home and passed center-only QA; the transported up fixed it, and fingertip-exact touch tracking was confirmed on device.)

## 15. Phone tools (apps organized around records)

65. **Phone tools drill in.** In a phone tool — tracker, ledger, workbench, anything organized around records — navigation is drill-in screens with a back row: one thing per screen, each entity gets its own page, and cross-entity views group by entity with an Unfiled bucket for the rest. No single long scroll and no accordions or dropdowns — she rejected both as not user-friendly on a phone. This supersedes rule 4's collapsible-sections default and §11's behind-disclosure detail for tools; editorial sites keep §11's single scroll. (2026-10-16: Dad's Workbench v3 — the IA settled in her words after v2's organization was rejected outright.)
66. **A tool built for one person speaks to them.** Copy in a single-user tool addresses its user directly and never refers to them in the third person — the tool is for them, not about them; copy that narrates its user reads as a description of a gift, not as their own tool. Audit shipped copy for third-person references to the user. (2026-10-17, Dad's Workbench: "Don't say 'he' — it's for my dad.")

