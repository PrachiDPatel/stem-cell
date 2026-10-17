# Phone-First Sites — Stem Cell Mobile Vocabulary

Added 2026-10-04 after the Rupal round-1 rejection ("this looks bad") and her
diagnosis-by-question: "why is stem cell making cool sites but not cool apps."
Root cause: the taste system only knew marketing sites (heroes, sections) and
had zero phone/app vocabulary, so app briefs fell back to generic native-app
chrome. This doc is the corrective. It covers **sites that live on phones** —
editorial, single-column, touch-first — and explicitly what NOT to borrow from
native app patterns.

## The core distinction: site, not app

A phone-first site is not a shrunken desktop site and not a fake native app.
It never mimics OS chrome:

- **No bottom tab bars.** Ever. Five-icon tab bars are what every generic app
  looks like — they are the fastest way to look undifferentiated. Site
  wayfinding is a slim sticky text nav, anchor links, or section openers.
- **No iOS-mimicking controls.** No segmented controls that look like Settings,
  no default floating action buttons, no alert-style dialogs for routine edits.
- **Navigation reads like a site.** Text links ("Today · Medicines · Notes"),
  not icon glyphs. Rupal should never need to decode an icon's meaning.

## Composition

**One column, one flow.** The page is a single editorial scroll. Sections open
with display type + art, the way a magazine feature opens a new spread — not
with app screen headers.

**One task per viewport.** Whatever the person came to do is visible without
scrolling: what to take now, what's running low, the next appointment. Detail
lives below; the decision lives at the top.

**Full-bleed rows beat card stacks for lists.** Twenty-two stacked cards is a
wall. Long lists (medicines, doses, notes) are full-bleed rows with hairline
dividers and big tap targets — calmer, denser, easier to scan. Cards are still
for grouping *unlike* things (her standing taste), but they are composed, never
a uniform stack.

**Section openers do the wayfinding.** Each section gets a display-type opener
(a distinctive display serif — never Fraunces, which she called overused on
2026-10-05; source her Awwwards/Fontspace font lists — at 34–44px on phone) with a short plain caption. The
opener is the navigation — she reads down the page and always knows where she
is. This replaces tab labels.

**Progressive disclosure is the density strategy.** Details/summary, collapsed
groups (minimized by default), bottom sheets for editing. "Less scrolling"
still holds — but it is achieved by hiding detail until asked, not by cramming.
(This is the editorial-site strategy. A phone *tool* organized around records
drills in instead — one thing per screen, no long scroll, no accordions:
RULES.md rule 65.)

**When compaction still leaves a page too long, split into more pages.** On the
Rupal build she explicitly asked for the information sorted into more pages
because compaction alone wasn't the answer. Collapse first; if a screen still
feels long after that, paginate with clear navigation — never compress further.

## Touch and type for real hands

- **56px minimum targets** for primary actions (44px is the floor, not the
  goal), full-width tappable rows for lists.
- **19px base type**, nothing meaningful below 16px. Low-vision readers get
  fewer, bigger words — never more small ones.
- **Thumb reach:** the primary action of each section sits where a thumb rests;
  destructive or rare actions go far or behind confirmation.
- **One organizing metaphor per site, stated in the intake.** Round 1 failed
  partly because "garden" was decoration on app chrome. In round 2 the metaphor
  drives structure: the page IS a day in the garden — morning greeting, what to
  tend right now, the shelf, what's running low, notes like a garden journal.

## Art direction on phone

- **Art as composition, not wallpaper.** One strong floral opener per major
  section (generated art, never hand-drawn SVG — her standing ban). Never repeat
  the same image as thumbnails down a list; repetition cheapens it.
- **Decoration never touches content.** Florals sit in openers and margins,
  behind nothing tappable. Contrast over every decorative layer.
- **Color discipline holds:** 3–5 restrained accents, each assigned to a
  function (e.g. rose = action, sage = calm/info, amber = warning). Warning
  color is reserved for warnings — never used decoratively near them.

## Navigation, revised 2026-10-04 (her explicit override)

The original "no bottom tab bars, ever" rule was hers to break: on the Rupal
site she asked for the menu on the bottom, reworked. The distinction that
matters to her eye is generic vs composed:

- **Banned:** full-width OS-mimicking tab bars, icon glyphs that need decoding,
  five-equal-tabs chrome.
- **Allowed:** a composed floating dock — frosted-glass pill, text labels in the
  site's serif, one quiet active indicator (rose dot or underline), 3–4 items
  max, safe-area padding. It should look like part of the page's design, not
  borrowed from the OS.
- RULES.md §11 rule 51 is amended accordingly.
- One navigation paradigm per site: never stack a mode toggle above a section menu — the WORKBENCH|HOLOGRAM top toggle plus a second section menu read "horribly horribly confusing." Fold the mode in as a peer tab (Hologram became the center tab of one bottom bar: Projects | Parts | Hologram | Receipts | Returns; the redundant dashboard and section-card hub were deleted).

## Words

Sparse copy is even more load-bearing on phone: one screen = one idea in
words. Labels are verbs or nouns, never sentences. Anything that needs a
paragraph gets a sheet, not a denser screen.

## What "cool" means here

The marketing sites look cool because the taste docs give them editorial
structure: hierarchy, restraint, one idea per surface. Phone sites get the same
treatment — editorial openers, display type, composed art, ruthless cutting —
applied to touch-first structure. "App-like" is not a compliment; "a beautiful
site that fits in her hand" is the bar.
