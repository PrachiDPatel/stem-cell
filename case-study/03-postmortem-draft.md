# Heliotrope overhaul pipeline — draft postmortem
**Date:** 2026-10-01 · **Status:** draft for Stem Cell learning, not marketing. Verdict requested by Prachi: "whether this is a fail or win."

## What the pipeline was

A coordinator-led multi-agent build: one git worktree + branch per team, a sequential IA/shell phase, five surface teams building in parallel, serialized integration into one branch, gate audits enforcing a written code-quality bar, an independent auditor with a direct reporting line to the user, a QA team running a ~240-check E2E suite, and two oversight artifacts (an org chart, then a live agent tree with a 15-minute refresh cron). Guardrails: no push, deploy, or `main` merge without the user's explicit word.

## What worked (with evidence)

- **Parallelism was real, not theater.** The independent auditor proved it three ways — agent tree, commit timestamps, team ledger: four of five surface teams committing within minutes of each other before 10:00; Body/Records overlapping 14:18–14:25; Meds committing 13:48–15:08 straight through everyone's windows. 7 worktrees, 7 branches with commits, zero empty.
- **Worktree isolation held.** No cross-team file collisions all day; the one overwrite (Body) was caught by the gate, not by a merge conflict.
- **Gates caught real bugs.** Today failed for duplicated med-round logic; Body failed for a cross-team overwrite, mock breakage, 6.5 MB bloat, hard-coded hex; Records failed for hard-coded hex; the coordinator caught a migration collision (two teams adding `meds.provenance`) before deployment. Every one was fixed and re-gated.
- **The quality bar was concrete enough to enforce.** Written as diff-checkable rules (650-line cap, 10-line copy-paste limit, why-not-what comments), it failed builds bluntly with file-and-line evidence instead of vibes.
- **The auditor earned trust.** Prachi asked "how do I know it's not just you?" — the auditor answered with branch/worktree/timestamp evidence, flagged the one real blemish (Team 1's missing agent ID), and reported directly to her. She kept using it.
- **The push/deploy guardrail held.** Verified twice against the repo and the deployment API: `main` untouched since Sept 29, no GitHub push, no Cloudflare deploy. All overhaul work stayed in local branches.
- **Honest status reporting (mostly).** QA's own report disclosed that four final fixes never got a live re-run. The caveat was volunteered, not discovered.

## What failed (with evidence)

- **Loops didn't close themselves.** Prachi had to say "something is not behaving in a loop until it's done." The QA lead's session ended with four fixes unverified; Solaris's own re-run produced zero valid results (a forgotten proxy) and then the stack died — and none of that surfaced until she asked "anything done?" A pipeline that needs the user to notice non-termination is not autonomous.
- **The dev stack died twice on infra, not on code.** Wrangler dev + the proxy chain wedged at the end of QA's session and again during the re-run. Root cause (found late): the runtime reaps background processes detached with `&`. The pipeline had no supervisor to restart infra and retry — a person had to.
- **Agents died at the runtime level.** Three agents errored mid-work. Their commits survived so nothing was lost, but the tree had to mark them amber and the work needed human checking. No automatic resume/retry existed.
- **Attribution gap.** Team 1's agent ID was never logged — the naming system was designed *after* the first team ran. Process followed tooling instead of preceding it.
- **First-pass quality was poor in places.** A 6.5 MB tab file, duplicated logic, hard-coded hex twice, mock breakage — the gates caught them, but they were built wrong first. The quality bar went into briefs only after Prachi demanded it; earlier briefs went out "as a vibe" (Solaris's own admission).
- **"Clean" was claimed twice while residue remained.** The test-data scrub rule exists because two separate rounds asserted zero test rows while E2E rows were still visible. The rule now — delete, then API-verify, never assert — was written in response to repeated false confidence.
- **Oversight tooling lagged the need.** The org chart and agent tree were built only after Prachi said the agents "don't feel properly parallelized." She had to ask to see the machine.

## Verdict

**Qualified win on structure, fail on closure.** The pipeline reliably builds in parallel, isolates work, and catches real bugs at gates — that part is genuinely good and worth copying. But it does not finish by itself: verification loops stall on infra, agents die without retry, and the user had to spot the non-termination. For a system whose selling point is "runs while you sleep," an unfinished loop the user must babysit is the difference between a win and a fail. Today: the structure won, the closure failed, the honesty held.

## Concrete lessons for Stem Cell's own dev pipeline

1. **Copy the shape:** one worktree + branch per team, parallel development, serialized integration, concrete diff-checkable quality bar in every brief from the first commit — not added after the first failure.
2. **Attribution before agents:** name registry and team ledger must exist before the first team spawns, not after.
3. **A supervisor that owns "done":** every long-running job gets a loop-until-green owner whose mandate is explicit — infra failure means restart and retry, real failure means stop and report exactly what broke. Never report green that wasn't earned; never go silent on stall.
4. **Daemons in supervised sessions.** Never detached with `&` — the runtime reaps them. This bit twice in one day.
5. **Verify, don't assert.** Test-data cleanliness, E2E green, "nothing stuck" — every claim needs a check behind it (API-verify the scrub, re-run the suite, read the agent list). Two false "clean" claims wrote this rule.
6. **Independent review with a direct line.** The auditor worked because it reported to the user, not through the build chain. Keep that separation in Stem Cell's pipeline.
7. **Oversight from minute one.** A live status surface (named agents, click-to-work, honest freshness stamps) should exist before the user asks "what are they all doing."
8. **Guardrails as verified facts.** "No push/deploy without my word" held because it was checked against the repo and the API — twice — not because it was promised.
9. **Budget honesty about parallelism.** Max useful parallelism = number of non-overlapping work areas. More agents past that point create merge conflicts, not speed. Say so plainly when asked.
10. **An outside check-in for resilience.** Prachi's 17:31 ask stands: a periodic external action (e.g. a scheduled job) that verifies the pipeline is alive and reports. Build it — the day's failures are the spec for it.
