# Stem Cell

Prachi's freelance website build system. AI generates static small-business sites from a customer intake form — composed inside a constrained block library, never raw HTML. Static keeps builds fast and hosting cheap, so she can take on a high volume of freelance work quickly.

## Using this repo (any model)

1. Read `RULES.md` — hard constraints. Non-negotiable.
2. Read `UI_TASTE.md` — the taste spec. This is the difference between a generic site and one she'd approve.
3. Read `GOAL.md` — the plan and operating model.
4. Read `intake/intake-form-schema.md` — the customer intake contract.
5. Read `plan/app-builder-plan.md` — the pipeline architecture.
6. Read `MOBILE_SITES.md` — the phone-first vocabulary for sites that live on phones.
7. Open `preview/intake-form-04.html` — the approved intake form (v4).
8. Read `case-study/` — a real build postmortem: what the pipeline got right and where it failed.
9. Read `playbook/` — coding conventions, the design process, and the efficiency-leader role. These are load-bearing; follow them exactly.

When she says "use stem cell", this means pull these repo files AND her saved memory/history together — files alone build something generic.

## How this repo stays current

A scheduled Stem Cell agent runs regularly: it gathers new learnings from recent builds, runs the efficiency-leader pass (dedupe, compress, cut), and pushes only what earns its place. If nothing earns it, nothing ships. `CHANGELOG.md` is the scrapeable record of every update — newest first.

## Working rules

- Preview-only until she approves. Never push client work to production or send it to a client without her explicit word.
- $0 spend without permission; proactively report any spend.
- Her iPhone is the final visual judge — never call a UI fix verified until she confirms it on her device.
- Commits: plain lowercase, comma-separated, descriptive. Authored as her. No AI credit anywhere, ever.
- What you learn about her taste goes back into `UI_TASTE.md`; new hard constraints go in `RULES.md`. The system improves every build.

## What's not here

Client builds live in their own repos. Her personal history, relationships, and everything outside of build taste live with her primary assistant — this repo carries the portable system, not the person.

