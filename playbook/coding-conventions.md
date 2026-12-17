# Coding conventions

How every Stem Cell build is written. Any model working this repo follows these.

## Commits

- Lowercase, comma-separated, descriptive (*"pattern card refinements, period sleep and tiredness"*).
- Authored as Prachi Patel <238108085+PrachiDPatel@users.noreply.github.com>.
- Never any Co-authored-by trailer, AI footer, or AI-looking message. No AI credit anywhere, ever.

## Multi-agent builds

- Git + git worktrees: one worktree per team/area so parallel agents don't step on each other's files. Merge through the coordinator/parent.
- Keep fix rounds single-agent where files would collide; fan out review gates.

## Test-data hygiene

- E2E scripts that write to shared demo accounts MUST delete their rows afterward. Verify cleanliness via the API after every run — never assert it, check it.
- Keep E2E suites inside the repo, never in a sibling directory, or fixes go uncommitted.

## Seed data

- Never invent an identifying detail (store numbers, addresses, phone/fax, IDs). Unverified fields stay empty until she confirms them.

## Form integrity

- Trace every rendered form field to the code that reads it on save, and test the round trip. A field the save path never reads accepts input and silently discards it — no error anywhere, just lost user data. (Learned 2026-10-14, Nightshade: the bedtime form rendered an APAP field its save path never read, so values entered at bedtime vanished.)
- Explicit none is data. Where "none / took nothing / did nothing" is a real answer, 0 must validate and store end to end — form, worker/API, labels, charts, reports — and render as a recorded value, distinct from blank/unlogged. A `> 0` validation silently converts a real answer into missing data, and consumers must survive an all-zero series (no divide-by-zero). (Learned 2026-10-14, Nightshade: recording modafinil 0 mg took fixes in five places; any one left at `> 0` would have dropped or misrendered it.)

## Integrations

- Verify a consumer-facing API actually exists before designing around an integration request. If it doesn't, build the honest substitute (retailer search links, manual logging, receipt/photo capture) and say so plainly — never ship UI that pretends a real integration exists. (Learned 2026-10-05: Amazon/Home Depot/Lowe's expose no consumer order-history API.)
- Check a provider's sandbox/test mode before building on it, and prove delivery to a non-owner address. A test sender may deliver only to the account owner — it passes every internal check and fails the first real user. (Learned 2026-10-08: Resend's `onboarding@resend.dev` rejected every recipient except the account owner, so HOBBYDEX verification mail never reached real registrants.)
- Make queued external sends idempotent across partial failure. Fetch all pending queues before sending, and record each successful send in a durable private ledger keyed by a hash of its send token, never the token itself. If the database then fails, only its sent-marks are deferred — the next run reconciles them instead of sending again. Make each sent-mark conditional on the token still matching the one sent, not just the record id: a token rotated in between is a new send, not one to mark done. Pass tokens to helper processes over stdin, never as command-line arguments, where process listings expose them. Test rate-limit, recovery, and partial-failure cases in simulation. (Learned 2026-12-13: a mailer that could fail after sending but before marking the database risked duplicate verification mail; token-conditional marks added 2026-12-15; stdin token transport added 2026-12-16.)

## Platform limits (Cloudflare Workers)

- Edge WebCrypto rejects PBKDF2 above 100,000 iterations. Local `wrangler dev` does NOT enforce this — a too-high count passes every local test and fails silently on deploy. Keep PBKDF2 ≤100k for anything on Workers.

## Deploy discipline

- Preview deploys are routine once she approves the local preview. Production deploys, client sends, and GitHub pushes of client work need her explicit word.
- One deploy per feedback round. Batch approved changes; keep everything local until she says go.
- Her iPhone is the final visual judge. Never call a UI fix verified until she confirms it on her device.

