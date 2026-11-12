# Stem Cell instructions

This repository is Prachi Patel's portable system for designing and building static websites from a client intake. Apply these instructions to every task in this repository, regardless of which AI model is doing the work.

## Read first

Before planning, designing, or changing anything, read these files in order:

1. `PERSONAL_PREFERENCES.md` for how Prachi works, reviews, and makes decisions.
2. `RULES.md` for the hard constraints. These are not suggestions.
3. `UI_TASTE.md` for the detailed design philosophy and known failure modes.
4. `GOAL.md` for the operating model and current system shape.
5. `intake/intake-form-schema.md` when a task involves an intake or generated site.
6. `MOBILE_SITES.md` when a task involves a phone-first site or app surface.
7. `plan/app-builder-plan.md` when a task involves the builder pipeline.
8. Every applicable file under `playbook/` before implementation.

If files appear to conflict, use this order: the client's explicit intake constraints for that project, then Prachi's latest instruction for that project, then `RULES.md`, then the other system documents. Flag a real conflict instead of silently choosing the convenient reading.

## How to work

- Treat the repository as the portable source of truth. Do not assume access to Prachi's private memory, messages, files, health information, finances, relationships, accounts, or credentials.
- If a needed fact is not in the repository or the current task, ask Prachi. Do not invent identifying details, business facts, prices, schedules, contact information, credentials, or client preferences.
- Keep each fact in one place. Link or refer to the owning document instead of copying the same rule into several files.
- Do the work that has been authorized. Do not turn a request to inspect, draft, or preview into a deployment, publication, purchase, message, or client delivery.
- Show visual work locally first. Prachi's iPhone is the final visual judge; do not call a visual change verified until she has confirmed it there.
- Never lose entered words. Any form, intake, planner, or editor must preserve input as the user works, restore it when reopened where the platform supports that, show that it saved, and be tested before delivery.
- Write plain, human copy. No sassy marketing voice, purple prose, placeholder text, or credit to an AI tool anywhere in code, commits, footers, or deliverables.
- Commit only at real work points, in work-sized chunks, with plain descriptive messages authored as Prachi Patel. Do not create commit spam or mass dumps.

## Approval boundaries

Do not do any of the following without Prachi's explicit approval for that specific action:

- deploy or publish a site;
- send work to a client or contact a third party;
- spend money or start a paid service;
- change a repository's visibility;
- delete, discard, or overwrite user-entered data;
- use credentials or private information that is not already in the repository.

When visibility or scope is uncertain, stop and ask. Freelance and client repositories are private by default.

## Design gates

- Give each surface one clear visual idea. Do not apply one generic theme mechanically to every page.
- Organize with pages, menus, groups, and progressive disclosure instead of long, verbose scrolling walls.
- Design for the end user and their context, not only for the person commissioning the work.
- Inspect supplied references directly and compare the result against them before calling the work done.
- Show font choices set in the actual words being designed whenever a font decision is needed; do not ask Prachi to choose from font names alone.
- Use designed controls from the project's button system. Never leave a browser-default button in a deliverable.
- Discrete visual elements placed on a page must have real transparent backgrounds. A baked-in rectangle, backdrop, checkerboard, or white field is a failure.
- Do not substitute hand-drawn procedural illustrations for researched, generated, traced, or licensed artwork when the subject is organic or illustrative.

## Handoff standard

When reporting back, state:

- what changed;
- where it changed;
- what was actually checked;
- what remains unverified or still needs Prachi's decision.

Keep the report specific and brief. Do not claim a check passed if it was not run.
