# Heliotrope overhaul — pipeline timeline (2026-10-01)
**Scope:** the multi-agent software pipeline only. No AI attribution, no agent UUIDs. Times ET.

## Pipeline shape

- **Repo:** `~/workspace/heliotrope/` · **prod = `main`** (untouched since Sept 29 — no push, no deploy, no merge without Prachi's word) · **integration = `overhaul/struct`** · **feature branches = `overhaul/ia`, `overhaul/today`, `overhaul/body`, `overhaul/records`, `overhaul/diary`, `overhaul/meds`, `overhaul/e2e`**
- **One git worktree per team/area** — parallel agents never share files. Commits authored as Prachi Patel, no AI credit (her portfolio rule).
- **Roles:** Solaris (root) → build coordinator → team leads → fix agents / reviewers; independent auditor with its own team reporting directly to Prachi, not through the build chain.

## Chronology

**09:16–09:26 — Setup and gates defined**
- Prachi files a design judgment (horizontal lines vs cards — judgment call, not a rule).
- Standing orders established at her direction: team leads write checkpoint reports in their own words, passed through verbatim; an independent auditor verifies the agents are real via git evidence; a naming system keeps agent attribution without touching authorship (team tags in commit subjects + an external team ledger, since commits must stay "Prachi Patel").
- Code-quality bar written and made binding at every gate: modularity (one surface = one tab file + one route file, shared logic exactly once), bloat cap (~650 lines/tab without justification, no dead code, no new deps), readability (existing vocabulary, why-not-what comments), no per-tab reinvention of shared patterns, everything checkable in a diff, auditor fails bluntly with file-and-line evidence.
- The one true sequential blocker named honestly: the nav-shell contract (tab IDs, registration function, CSS registers). Body art research unblocked to run alongside it.

**09:44 — Phase A gate (IA / nav shell) passes.** Screenshots reviewed by Solaris's own eyes. Five surfaces + More shell approved.

**~09:45–11:16 — Phase B: five surface teams build in parallel** (Today, Body, Diary, Records, Meds), each in its own worktree/branch.

**Gate failures and fixes (Phase B):**
- Today: failed for duplicated medication-round logic → fixed, re-passed.
- Body: failed for cross-team overwrite, mock breakage, 6.5 MB bloat, hard-coded hex, inaccurate scrub claim → five fixes, re-passed.
- Records: one real hard-coded hex failure → fixed, merged.
- Meds: passed.
- Coordinator caught a migration collision before deployment: Records and Meds both added `meds.provenance` → fixed safely.

**11:16 — All five surfaces merged** into `overhaul/struct` (serialized integration by the coordinator — parallel development, serialized integration). Team 7 (QA) starts: full E2E to 29/29, demo-account scrub, fresh screenshots, board re-reviews, final code audit.

**12:07–12:23 — Parallelism audit.** Prachi doubted the parallelism was real. The independent auditor proved it three ways (agent tree, commit timestamps, ledger): teams spawned ~9:45, four committing within minutes of each other before 10:00 (diary 13:51, today 13:53, body 13:53 UTC…); Body and Records overlapped 14:18–14:25; Meds committed 13:48–15:08 straight through. 7 worktrees, 7 branches with commits, zero empty. Three agents hit runtime-level errors; their diffs were checked — no work dropped. One blemish: Team 1's agent ID was never logged (attribution gap, didn't recur).

**12:34–12:49 — Oversight tooling + guardrails.**
- Agent Tree dashboard built: 34 named nodes, tap for work/commits, green = active, dark = done, amber = crashed-but-survived; 15-minute refresh cron (verified enabled), "updated Xm ago" stamp.
- Guardrail confirmed: no GitHub push, no Cloudflare deploy, no `main` merge without her explicit word — verified against repo and deployment API.
- Deploy-limit research: no monthly cap exists on Cloudflare Workers deployments (official limits table). One-deploy-per-round kept as discipline.

**12:35 — "Don't stop iterating."** Prachi orders convergence on the final product and asks to be told if anything she said is naive. Two small corrections given: agent count isn't the parallelism ceiling (shared files are); GitHub branching doesn't create parallelism (the local repo already has prod/dev/feature shape).

**14:46 — QA final report:** full E2E green (~240 checks), the three audit FAILs fixed, scrub verified clean. Caveat in QA's own report: the dev stack died in the final minutes, so four test-hygiene fixes (committed, syntax-checked) never got a live re-run.

**17:28–17:31 — Verification trouble, honestly reported.**
- Solaris's own re-run produced zero valid results (a proxy was forgotten), then the whole local stack died.
- Root cause found: the runtime reaps background processes detached with `&`; daemons must run in supervised sessions. (Same failure mode as QA's stack death.)
- A dedicated worker launched with a real loop-until-green mandate: infra failure → restart and retry; real test failure → stop and report exactly what broke.
- Prachi: "Something is not behaving in a loop until it's done." Correct — the loop didn't close itself; she had to spot it.
- She requests this chat logged for Stem Cell (this case study), a fail/win postmortem, and later: resilience via an outside check-in (e.g. periodic GitHub Action).

## Branch/worktree map (end of day)

| Branch | Worktree | State |
|---|---|---|
| `main` | `~/workspace/heliotrope/` | prod, untouched since Sept 29 |
| `overhaul/struct` | `~/workspace/heliotrope-wt/overhaul-struct` | integration, all surfaces merged |
| `overhaul/ia` | `…/overhaul-ia` | nav shell, gate passed |
| `overhaul/today` | `…/overhaul-today` | gate passed after fix |
| `overhaul/body` | `…/overhaul-body` | gate passed after 5 fixes |
| `overhaul/records` | `…/overhaul-records` | gate passed after fix |
| `overhaul/diary` | `…/overhaul-diary` | gate passed |
| `overhaul/meds` | `…/overhaul-meds` | gate passed |
| `overhaul/e2e` | `…/overhaul-e2e` | QA complete, final live re-run pending |

## Standing pipeline rules that emerged today

1. Open local before push; iPhone is the final visual judge; one deployment per approved feedback round.
2. No push / deploy / `main` merge without her explicit word.
3. Team leads' checkpoint reports passed through verbatim.
4. Code quality is a merge gate, not advice — checkable in a diff, failed bluntly with evidence.
5. E2E scripts that write to the shared demo account must delete their rows and API-verify cleanliness — never assert clean, check it. (This rule exists because "zero test rows" was claimed twice while residue remained.)
6. E2E suite lives inside the repo under `e2e/`, never outside the worktree.
7. Commits as Prachi Patel, no AI attribution anywhere.
8. Daemons run in supervised sessions — never detached with `&` (learned 17:28, the hard way, twice).
