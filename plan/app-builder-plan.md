# App Builder — Plan v1
*2026-09-29 · MERGED INTO STEM CELL (2026-09-29): this doc is now Stem Cell's technical build plan. Mode A (done-for-you freelance, her own use) builds first; Mode B (public self-serve builder) later, for prestige if freelance underperforms. See `GOAL.md` for the merged direction.*

## What it is
A self-serve website builder on a GitHub Page. A small-business customer opens the page, fills out a form, arranges pre-built UI blocks with a live preview, hits **Deploy**, and gets a live site — plus an Apple Shortcut that puts the site on their iPhone home screen like an app.

## The flow (customer's view)
1. Land on the builder page.
2. Fill out the business form (name, tagline, logo, colors, services, hours, contact).
3. Pick, arrange, and tweak UI blocks — live preview updates as they type.
4. Hit **Deploy** → site goes live at `<business>.sites.<yourdomain>`.
5. Get an iCloud Shortcut link + a 2-step card: install shortcut → Add to Home Screen. It's on their home screen like an app.

## Architecture (recommended)
- **Builder frontend:** 100% static, client-side JS. Form state → component renderer → live `<iframe>` preview → export as self-contained static HTML (inline CSS, no build step, no server rendering).
- **Deploy backend:** a Cloudflare Worker (same pattern as the sleep tracker). A `POST /deploy` endpoint holding a GitHub App token in Worker secrets:
  - Commits the generated files **plus the intake JSON** into a private repo under Prachi's account — one private monorepo (`client-sites/<slug>/`) keeps it to a single repo, and the stored intake JSON makes every site re-editable later.
  - Serves the site live from Cloudflare (R2 / static assets) at `<slug>.sites.<domain>`.
- **Why not GitHub Pages for the customer sites:** Pages from private repos needs a paid GitHub plan; Cloudflare's free tier serves static sites free, and it's already her stack.
- **Alternative (not recommended for MVP):** customer-owned repos via GitHub OAuth — real friction for non-technical shop owners. Revisit only if a customer demands repo ownership.

### One wrinkle: "private repo" + "GitHub Page"
GitHub Pages on the free plan only publishes from **public** repos — a private repo can't host the builder page without GitHub Pro ($4/mo). Two clean outs:
- **(a)** Builder repo public (templates visible), or
- **(b)** Host the builder on **Cloudflare Pages** instead — free, works fine with a private GitHub repo, still "practically for free."
Recommendation: (b). Customer still just sees a normal URL; nothing about the experience changes.

## The home-screen piece (Apple Shortcut)
- Every deployed site ships PWA-ready: web manifest, `apple-touch-icon` generated from their logo, `apple-mobile-web-app-capable`, status-bar style, theme-color — so iOS "Add to Home Screen" from Safari already gives a standalone, chromeless app feel.
- The Shortcut is a single shared "Open my site" shortcut: on first run it asks for the site URL once, saves it, and thereafter just opens it. Customer gets an iCloud link after deploy → installs → in Shortcuts: ••• → Add to Home Screen → name + icon. Two taps.
- Honest limitation: iOS never lets a shortcut add *itself* to the home screen — the final tap is always the user's. Covered with a dead-simple instruction card (screenshots) shown right after deploy.
- Skipped: unsigned `.mobileconfig` web clips — iOS throws scary "unverified profile" warnings; worse than the Shortcut route.

## The UI tools (component library)
Pre-built, themed blocks the customer toggles and reorders:
nav header · hero (3 variants) · services/menu cards · pricing table · photo gallery · testimonials · hours + map embed · contact form (posts to the Worker → emails the customer) · booking-link CTA · footer.
Theme presets including the Heliotrope sun-through-leaves aesthetic, plus custom palette picker, logo upload, font pairings. The Stem Cell design-quality rule applies to every template: research the element, design from references with eyes open, side-by-side self-check before shipping.

## Intake form (fields)
Business name, tagline, logo upload, palette preset/custom, block picker + order, services/items list, hours, address, phone, email, socials, booking URL. (Custom domains: later phase.)

## Cost
$0 incremental — GitHub free, Cloudflare free tier (Worker + R2 + Pages all within free limits at this scale), no database for MVP (intake JSON lives in the repo).

## Build phases
- **Phase 1 — Builder MVP:** form + live preview + "Download ZIP" export. No deploy, no accounts. Proves the component library.
- **Phase 2 — One-click deploy:** Worker `/deploy` endpoint, private monorepo storage, live subdomain per site.
- **Phase 3 — Home-screen + edits:** Shortcut packaging + instruction card, "edit my site" flow (intake JSON reloads into the builder, re-deploy overwrites).

## Open decisions
1. Deploy model: sites under her account + Cloudflare (recommended) vs customer-owned GitHub repos.
2. Builder hosting: Cloudflare Pages from private repo (recommended) vs public GitHub repo vs GitHub Pro.
3. URL strategy: `<slug>.sites.<domain>` vs `…/sites/<slug>` vs customer custom domains (phase 3).
4. Pricing/packaging: how this folds into Stem Cell freelance — per-site fee? subscription for edits/hosting?
5. Support boundary: who fixes it when a customer breaks their own site.
