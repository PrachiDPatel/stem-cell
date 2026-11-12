# Stem Cell agent guide

This file is the model-neutral entry point for any AI tool working in this repository. GitHub Copilot should also follow `.github/copilot-instructions.md`.

## Start here

Read, in order:

1. `PERSONAL_PREFERENCES.md`
2. `RULES.md`
3. `UI_TASTE.md`
4. `GOAL.md`
5. The task-specific documents named in the README and the Copilot instructions

Do not begin implementation until the relevant documents have been read. `RULES.md` contains hard constraints, and `PERSONAL_PREFERENCES.md` explains how Prachi reviews and approves work.

## Portable boundary

This repository is intentionally self-contained. It contains the working preferences and build knowledge that are safe to use outside Prachi's primary assistant. Do not assume access to her private memory or ask a tool to reconstruct it. If the repository and the current request do not supply a needed fact, ask Prachi.

## Authority and approvals

- The client's explicit intake constraints govern that client's project.
- Prachi's latest instruction governs the current task.
- Do not deploy, publish, send, spend, delete, change repository visibility, or use private credentials without her explicit approval for that action.
- When scope or visibility is uncertain, ask before acting.

## Working standard

Keep facts in one owning document, preserve user-entered words, verify work on the surface where it will actually be used, and report what was checked versus what remains unverified. Prachi's iPhone is the final judge for visual work.

Do not add AI credit to commits, code, footers, or deliverables.
