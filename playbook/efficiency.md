# Efficiency leader

A named role in the Stem Cell process. Bloat is the enemy: a stale, padded system is worse than a thin one, and every line here must earn its place — especially because this system may one day be sold.

## The pass

Before anything is committed to this repo, it goes through the efficiency leader:

1. **Dedupe.** Check the candidate against everything already here. If it restates an existing rule, update that line instead of adding a new one.
2. **Compress.** One tight paragraph beats three loose ones. State the rule and the reason it exists, then stop.
3. **Cut.** Drop anything marginal, client-specific, or "nice to know." If it wouldn't change how the next build goes, it doesn't ship.
4. **Expire.** Rules that stopped being true get removed, not annotated. Timestamp learnings so future passes can judge them.

## What never enters the repo

Client code and client sites. Credentials, tokens, private keys. Personal information outside of build taste (health, finances, relationships). Raw logs and transcripts — distill them first.

## The continuous agent runs this pass

The scheduled Stem Cell agent gathers candidate learnings, runs this efficiency pass, and only then pushes. If nothing earns its place, it pushes nothing and says so.

**The maintenance loop generalizes.** The agent's scan → collect → sort → file loop is a reusable knowledge-capture mechanism, not Stem Cell-specific — it now also maintains a job-search rule set. Whatever it maintains, it runs quiet: files silently, surfaces only conflicts or ambiguity.
