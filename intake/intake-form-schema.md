# Stem Cell — Client Intake Form Schema (v0 draft)

Blueprint for the intake form clients fill out. Each section is one page of the form.
Every field has a `key` — these keys are the data contract your program consumes,
so the form and the generator stay in sync.

---

## Page 1 — Business basics

| key | field | type | notes |
|---|---|---|---|
| `business_name` | Business name | text, required | |
| `tagline` | One-line description | text, optional | "What you do, in one line" |
| `industry` | Industry | select + other, required | drives template choice |
| `description` | About the business | long text, required | "2–3 sentences, raw is fine — AI polishes it" |
| `target_customer` | Who are your customers? | long text, required | shapes tone of all copy |
| `phone` | Phone | tel, required-ish | |
| `email` | Email | email, required | |
| `address` | Address | text, optional | |
| `hours` | Hours | structured, optional | days + open/close |
| `social_links` | Social links | repeating URL, optional | |
| `logo` | Logo file | upload, optional | |
| `has_logo` | (derived) | bool | if no logo → program generates a wordmark |

## Page 2 — Pages & content

| key | field | type | notes |
|---|---|---|---|
| `pages` | Which pages do you need? | multi-select, required | Home, About, Services, Gallery, Testimonials, Pricing, FAQ, Contact, Booking, Blog |
| `page_content_<page>` | Content for each selected page | long text per page | raw dump encouraged; AI structures it |
| `services` | Services / offerings | repeating (name + raw description) | |
| `testimonials` | Testimonials | repeating (quote + name), optional | include "write placeholders for me" checkbox |
| `primary_cta` | What should visitors DO? | select, required | call / book / contact form / buy / visit in person |
| `cta_details` | CTA details | text | e.g. booking link, phone to call |
| `pricing_info` | Pricing to display | long text, optional | "list prices or 'call for quote'" |

## Page 3 — Logistics

| key | field | type | notes |
|---|---|---|---|
| `domain_status` | Do you own a domain? | select, required | own one / need one / help me buy |
| `domain_name` | Domain | text, conditional | |
| `timeline` | When do you need this? | select | ASAP / ~2 weeks / flexible |
| `budget_range` | Budget range | select | scopes how much custom work goes in |
| `photo_assets` | Photos | upload, optional | "upload what you have, or we'll source imagery" |
| `imagery_source` | Imagery preference | select | use my photos / stock / AI-generated / mix |

## Page 4 — Aesthetics (detailed)

This is the page that makes or breaks the "no handholding" goal. Vague taste
questions produce vague sites — every question here forces a concrete answer.

| key | field | type | notes |
|---|---|---|---|
| `mood` | Pick 3–5 words for the vibe | multi-select, required | modern, minimal, warm, luxurious, playful, bold, rustic, elegant, friendly, edgy, professional, cozy, trustworthy, fun |
| `color_scheme` | Light, dark, or no preference? | select, required | |
| `brand_colors` | Brand colors | hex inputs, optional | "paste hex codes if you have them" |
| `colors_to_avoid` | Colors to never use | text, optional | as important as favorites |
| `typography_feel` | Typeface vibe | select | clean sans-serif / elegant serif / bold display / friendly rounded / no preference |
| `reference_sites` | 3 sites you love | repeating (URL + "what specifically do you like?"), required min 1 | the single highest-signal field — kills vague feedback |
| `imagery_style` | Imagery style | select | real photography / illustration / abstract / mixed |
| `layout_density` | How much on screen? | select | airy & spacious / balanced / content-rich |
| `motion` | Animation | select | none / subtle / playful |
| `design_donts` | Design pet peeves | long text | "anything you hate — colors, styles, trends to avoid" |
| `dream_site` | Describe your ideal site | long text, optional | one paragraph, in their own words |

## Page 5 — Review & submit

- Auto-generated summary of everything above for the client to confirm.
- Checkbox: "I'm OK with AI-assisted copywriting and imagery" (sets expectations, avoids revision fights).
- Preferred contact for follow-up questions.

---

## Design decisions (why it's shaped this way)

1. **Aesthetics comes after content, not before.** By page 4 the client has already
   described their business concretely, so taste questions get grounded answers
   instead of abstract ones.
2. **Reference sites are the highest-signal field.** One URL with "I like the big
   photos and the calm colors" is worth more than twenty adjective checkboxes.
3. **`colors_to_avoid` and `design_donts` matter as much as likes.** Negative
   constraints are what stop the AI from producing something the client hates.
4. **Raw content is explicitly encouraged.** Every long-text field tells the client
   messy is fine — the program's job is structuring and polishing, not judging.
5. **Keys are the contract.** When you build the generator, it reads these exact
   keys — no translation layer between form and pipeline.
