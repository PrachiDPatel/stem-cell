# Stem Cell

Prachi's freelance website build system. AI generates static small-business sites from a customer intake form — composed inside a constrained block library, never raw HTML. Static keeps builds fast and hosting cheap, so she can take on a high volume of freelance work quickly.

## Using this repo (any model)

**AI tools start here:** GitHub Copilot reads `.github/copilot-instructions.md` automatically. Other agents should read `AGENTS.md` first. Both files route the tool through the full system.

1. Read `PERSONAL_PREFERENCES.md` for the portable, public-safe record of how Prachi works and reviews.
2. Read `RULES.md` for the hard constraints. They are non-negotiable.
3. Read `UI_TASTE.md` for the taste spec. This is the difference between a generic site and one she would approve.
4. Read `GOAL.md` for the plan and operating model.
5. Read `intake/intake-form-schema.md` for the customer intake contract.
6. Read `plan/app-builder-plan.md` for the pipeline architecture.
7. Read `MOBILE_SITES.md` for the phone-first vocabulary for sites that live on phones.
8. Open `preview/intake-form-06.html` for the current intake form (v6).
9. Read `case-study/` for a real build postmortem: what the pipeline got right and where it failed.
10. Read `playbook/` for coding conventions, the design process, and the efficiency-leader role. These are load-bearing; follow them exactly.

When she says "use stem cell", use this repository as the portable system of record. `PERSONAL_PREFERENCES.md` supplies the working context that is safe to share across tools. Do not assume access to her private memory or ask for private information that the work does not require. If the repository and the current request do not settle an important fact, ask her.

## How this repo stays current

A scheduled Stem Cell agent runs regularly: it gathers new learnings from recent builds, runs the efficiency-leader pass (dedupe, compress, cut), and pushes only what earns its place. If nothing earns it, nothing ships. `CHANGELOG.md` is the scrapeable record of every update — newest first.

## Working rules

- Preview-only until she approves. Never push client work to production or send it to a client without her explicit word.
- $0 spend without permission; proactively report any spend.
- Her iPhone is the final visual judge — never call a UI fix verified until she confirms it on her device.
- Commits: plain lowercase, comma-separated, descriptive. Authored as her. No AI credit anywhere, ever.
- What you learn about her taste goes back into `UI_TASTE.md`; new hard constraints go in `RULES.md`. The system improves every build.

## What's not here

Client builds live in their own repos. This repository carries the portable system and the limited working preferences in `PERSONAL_PREFERENCES.md`. It does not carry her personal history, relationships, health, finances, credentials, or other private context.

