# New-Site Launch SOP — Build It Like a Leading Overseas Site on the First Pass

Every new site and every major redesign built with this template follows the four-step standard below. It exists because sites built without a visual benchmark and a native-English review get reworked again and again — and still launch looking like a template instead of a real overseas product.

**Scope and terms** — applies to every new site and every major redesign (any change to the hero, visual identity, or landing-page structure). The **owner** is the person who requested the site; **independent QA** is a reviewer who did not build the page.

**Hard rules**

- No reference card + no confirmed hero mockup = no build dispatched, no deploy.
- Any 0 on the pre-launch hard gate = not ready, do not deploy.
- The rules live in the template, not in someone's head: every lesson goes back into the template and this SOP (Step 4).

## At a glance

| Step                    | What you do                                                   | Deliverable                                     | Gate                                     |
| ----------------------- | ------------------------------------------------------------- | ----------------------------------------------- | ---------------------------------------- |
| 1. Reference first      | Tear down 2–3 leading overseas sites in the same category     | One-page reference card                         | No reference card → no build             |
| 2. Mockup first         | High-fidelity mockup of hero + core tool + result page only   | Desktop 1440×900 and mobile 390×844 screenshots | Owner confirms → full build starts       |
| 3. Pre-launch hard gate | Score every item 0/1 with screenshot evidence; independent QA | Signed hard-gate score sheet                    | Any 0 → no deploy                        |
| 4. Template upkeep      | Fold the lessons into the template and this SOP               | Template change + SOP update                    | Shipped in the same change as the lesson |

Store the three artifacts with the project (for example under `docs/launch/`): `reference-card-YYYY-MM-DD.md`, `mockup-YYYY-MM-DD/` (screenshots + copy sheet), and `launch-gate-YYYY-MM-DD.md`.

---

## Step 1 — Reference first

Before writing any code, tear down **2–3 leading overseas sites in the same category** — the sites that already rank and convert for the same audience. Borrow structure and patterns; never copy their copy, brand, or design pixel-for-pixel.

Fill in a one-page **reference card**:

- **Basics** — project / site, site type (tool / content / brand), primary keyword and target user, owner, date.
- **References** — 2–3 URLs, why each one, hero screenshot paths (desktop + mobile).
- **Hero structure** — layout (split copy/tool, centered, stacked); what is visible without scrolling (headline, input or CTA, hero visual yes/no and what it is); hero word count and hierarchy; how mobile lays it out.
- **Color** — primary (reserved for the main CTA), accent, background/canvas, text/contrast, overall mood → the hex values we adopt.
- **Typography** — heading face, body face, size scale, line height → what we adopt.
- **Images / illustrations / diagrams** — real screenshots, before/after, diagrams, illustrations, icons; how every screen gets at least one image; our asset list and source.
- **Motion** — hero animation, scroll transitions, hover/click micro-interactions, number count-ups, step demos; what we will build (where, duration, easing); the `prefers-reduced-motion` fallback; performance notes.
- **Copy tone** — headline pattern (sentence, length, keyword), voice, native wording notes. Banned: translationese, AI-template tone, emoji, keyword stuffing.
- **Trust elements** — examples / before-after, transparent pricing, FAQ, privacy / terms / refund, real contact email: what the reference does vs. what we do.
- **Three content forms** — where the site delivers text/article, image/illustration/diagram, and motion.
- **Borrow vs. differentiate** — patterns we borrow; our angle and keyword.
- **Conclusion** — date completed; next step is Step 2.

---

## Step 2 — Mockup first

After the reference card and before building the full site, build **only three blocks** as a high-fidelity mockup:

1. **Hero**
2. **Core tool** (the input / operation state)
3. **Result page** (a real sample result)

Capture one screen per viewport, without scrolling:

| Page                           | Desktop 1440×900     | Mobile 390×844      |
| ------------------------------ | -------------------- | ------------------- |
| Hero                           | `desktop-hero.png`   | `mobile-hero.png`   |
| Core tool                      | `desktop-tool.png`   | `mobile-tool.png`   |
| Result                         | `desktop-result.png` | `mobile-result.png` |
| (optional) below the hero fold |                      |                     |

**Hero checklist (visible without scrolling)**

- [ ] H1 with the primary keyword, in native English
- [ ] Input or primary CTA — obvious and clickable
- [ ] Hero visual: required for content/brand sites; optional for tool sites and must not crowd the hero (put a compact before/after strip below the hero fold if you want an image)
- [ ] Mobile 390×844 hero holds too (mobile screenshot attached)
- [ ] No wall of explanation text in the hero

**Three content forms (none may be missing):**

1. Text/article — hero copy plus explanations, guide, or FAQ below.
2. Image/illustration/diagram — hero visual plus body figures, one per screen.
3. Motion — hero animation, transition, or micro-interaction; respects `prefers-reduced-motion`; smooth, not flashy.

**English copy sheet (sent for independent review)**

| Slot                     | English copy | Words |
| ------------------------ | ------------ | ----- |
| H1                       |              |       |
| Subtitle (one line)      |              |       |
| Primary CTA              |              |       |
| Tool label / placeholder |              |       |
| Trust line               |              |       |
| First 3 FAQ questions    |              |       |

Self-check: no translationese, no AI-template tone, no emoji. Independent review (a reviewer who is not the author): pending / pass / changes requested.

**Motion table** — location | effect | duration / easing | `prefers-reduced-motion` fallback | performance notes.

**Palette / fonts / trust** — actual hex values, fonts, and trust elements used.

**Confirmation record** — submitted date, owner feedback, approval date (the full build starts only after approval), changes made after approval.

---

## Step 3 — Pre-launch hard gate (no deploy if any item is 0)

Independent QA (not the person who built the page) scores every item **0 or 1** with screenshot evidence. **Any 0 = not ready, do not deploy.** Fix, then re-score.

### A. Hero (visible without scrolling)

| Item | Requirement                                                                                                                                      | Score | Evidence |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ----- | -------- |
| A1   | Headline visible without scrolling; single H1 on the page, primary keyword included                                                              |       |          |
| A2   | Input field or primary CTA visible without scrolling, easy to find                                                                               |       |          |
| A3   | Hero visual: content/brand sites must have a large image or animation; tool sites optional and must not crowd the hero (tool sites may mark N/A) |       |          |
| A4   | Mobile 390×844 hero holds the same way (mobile screenshot attached)                                                                              |       |          |

### B. Fewer words, more images

| Item | Requirement                                                | Score | Evidence |
| ---- | ---------------------------------------------------------- | ----- | -------- |
| B1   | Every screen has an image or diagram — no walls of text    |       |          |
| B2   | Body copy is tight (pricing and legal pages may be longer) |       |          |

### C. Three content forms present

| Item | Requirement                                                                                           | Score | Evidence |
| ---- | ----------------------------------------------------------------------------------------------------- | ----- | -------- |
| C1   | Text/article: real explanations, guide, FAQ                                                           |       |          |
| C2   | Images: photos, generated images, before/after, illustrations, or diagrams                            |       |          |
| C3   | Motion: at least one real hero animation, scroll transition, or micro-interaction (not a static site) |       |          |
| C4   | Motion respects `prefers-reduced-motion` (falls back to static); smooth, not flashy, smooth on mobile |       |          |

### D. Native English

| Item | Requirement                                          | Score | Evidence |
| ---- | ---------------------------------------------------- | ----- | -------- |
| D1   | No translationese                                    |       |          |
| D2   | No AI-template tone                                  |       |          |
| D3   | No emoji                                             |       |          |
| D4   | Key copy independently reviewed, conclusion recorded |       |          |

### E. Trust elements

| Item | Requirement                           | Score | Evidence |
| ---- | ------------------------------------- | ----- | -------- |
| E1   | Examples / before-after               |       |          |
| E2   | Transparent pricing                   |       |          |
| E3   | FAQ                                   |       |          |
| E4   | Privacy / terms / refund              |       |          |
| E5   | Real contact email that receives mail |       |          |

### F. Process

| Item | Requirement                                                                                                      | Score | Evidence |
| ---- | ---------------------------------------------------------------------------------------------------------------- | ----- | -------- |
| F1   | Reference card delivered (2–3 leading overseas sites + structure, color, type, images, motion, copy tone, trust) |       |          |
| F2   | Hero mockup (desktop + mobile screenshots) approved by the owner before the full build                           |       |          |
| F3   | Desktop + mobile screenshots archived                                                                            |       |          |

### G. SEO / content hygiene

| Item | Requirement                                                                                                | Score | Evidence |
| ---- | ---------------------------------------------------------------------------------------------------------- | ----- | -------- |
| G1   | One H1 per page; title 50–60 characters; meta description 150–160 characters                               |       |          |
| G2   | Primary keyword density 3–5%, no stuffing                                                                  |       |          |
| G3   | Existing pages with traffic keep their title, description, and H1                                          |       |          |
| G4   | New pages are internally linked, in the sitemap (and `llms.txt` where applicable); no accidental `noindex` |       |          |
| G5   | No AI purple gradients, no generic three-column template look, no gimmicky features                        |       |          |

**Result** — items scored / passed / total; blocking items (0s + one-line problem); fix list (who, what, recheck date); verdict: pass / fail — fix and recheck / conditional pass (list conditions); QA signature and date.

---

## Step 4 — Template upkeep

- **Rules live in the template and this SOP**, not in a chat thread. When a round of rework teaches something new, fold it back into the template (blocks, components, tokens, copy deck, skills) and update this SOP in the same change.
- **The hard rule is permanent**: no reference card + no confirmed hero mockup = no build dispatched; any 0 on the hard gate = no deploy.
- Keep the default primitives current: hero scaffold, `figure` / before-after / step-diagram components, CSS-only motion with a reduced-motion fallback, and the English copy examples below.
- A change that adds or edits a hard-gate item must update this file and the matching template code together.

---

## Default practices

Use these as the starting point for every new site. The reference card and mockup pack can override colors, fonts, and layout — never the hard gates.

### Hero structure

- **One H1 per page**, then **one-line subtitle**, then the **primary CTA or input** — in that order, with nothing more in the hero.
- **Tool-type sites**: H1 + input/CTA visible without scrolling. The hero visual is optional and must never crowd the hero; if you want an image, put a compact before/after strip directly below the hero fold.
- **Content/brand-type sites**: the hero visual (real screenshot, photo, illustration, or short animation) is required and visible without scrolling.
- **Mobile 390×844**: the same H1 + input/CTA must be visible without scrolling; a tall image must not push the CTA below the fold.
- Move explanations, feature lists, and secondary links below the hero.

### Default image and diagram components

- **Hero visual** — optional for tool sites, required for content/brand sites.
- **Body `figure`** — every screen/section carries at least one image, illustration, or diagram: a real screenshot, generated image, or simple SVG/CSS diagram wrapped in `<figure>` with `<figcaption>`.
- **Before/after** — two-up (or slider) with one-line captions; the best pattern for tool sites and for the "examples" trust item.
- **Step diagram** — 3–4 numbered steps with icons or small illustrations.
- Alt text on every meaningful image; explicit `width`/`height`; `loading="lazy"` below the fold; `fetchpriority="high"` only on the LCP image. Every image must explain, prove, or guide — decoration alone does not satisfy "one image per screen".

### Motion defaults

- **CSS-only by default**: `transition` and `@keyframes` on `transform` and `opacity`. No animation library unless the mockup really needs one; never hijack scrolling.
- **Timing**: micro-interactions 150–250ms `ease-out`; hero entrance 400–700ms `ease-out`, once; scroll reveals a subtle fade with ≤16px translate, once (IntersectionObserver or CSS scroll-driven animations).
- **Never**: infinite loops, flashing, heavy parallax, bouncing, layout shifts, or any animation that delays reading or interaction. If it stutters on a 390px phone or distracts from the headline, remove it.
- **Always ship the static fallback**:

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

### Native-English copy

| Don't write (AI template / translationese / emoji)                               | Write instead (plain, specific, native)                                         |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Unlock the power of AI to supercharge your workflow! 🚀                          | Turn a rough idea into a launch-ready landing page in about two minutes.        |
| Elevate your content with seamless, cutting-edge tools.                          | Write, add images, and publish your post in one editor.                         |
| Our powerful platform helps you to easily achieve better results.                | Upload a photo. Get a clean, studio-style shot back in about 20 seconds.        |
| Welcome to our website! We are committed to providing you with the best service. | Free to try. No account needed for your first three images.                     |
| CTA: "Get Started Now!" / "Submit" / "Click here"                                | CTA: "Try it free" / "Generate my image" / "See pricing"                        |
| More and more users choose us to have a good experience.                         | Used by 4,200 designers this month. (only if true; otherwise cut the claim)     |
| Q: What is XYZ? A: XYZ is a powerful AI tool which can help you...               | Q: Do I need an account? A: No. Download your first result without signing up.  |
| Please kindly contact us if you have any questions.                              | Questions? Email support@example.com — we usually reply within one working day. |

**Rules**

- Short sentences, active voice, concrete nouns and numbers. Write the way a busy native speaker explains it to a friend.
- Sentence case for headings and buttons. No ALL CAPS, no exclamation stacks.
- No emoji in product UI, marketing copy, titles, meta descriptions, or alt text.
- Banned AI-template words: unlock, unleash, elevate, empower, seamless, cutting-edge, revolutionary, game-changer, supercharge, next-level, state-of-the-art, reimagine, "in today's fast-paced world", "take it to the next level", "whether you're a ... or a ...".
- Banned translationese: "help you to achieve", "have a good experience", "more and more", "as we all know", "welcome to our website", "please kindly".
- Every claim must be true and specific. State price, currency, billing period, and refund window plainly.
- CTA labels say what happens next ("Generate my image", "See pricing") — never "Submit" or "Click here".
- Read the copy aloud. A second person/agent (not the author) reviews the H1, subtitle, CTA, trust line, and first three FAQs; record the result in the mockup pack.

---

## In this repository

| Concern                   | Where it lives                                                                                                                                                                                                                                                                                                                                     |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Hero and landing sections | `src/blocks/` — `hero.tsx`, `features.tsx`, `pricing.tsx`, `faq.tsx`, `cta.tsx`, `header.tsx`, `footer.tsx`. Blocks are disposable demo content: rewrite them for the real site.                                                                                                                                                                   |
| Durable primitives        | `src/components/` — `site-header.tsx`, `site-footer.tsx`, `pricing-table.tsx`, `mdx-components.tsx`, plus shadcn UI in `src/components/ui/` (never hand-edit; add with `npx shadcn add`).                                                                                                                                                          |
| Home page                 | `src/routes/index.tsx` — pure composition of blocks.                                                                                                                                                                                                                                                                                               |
| Theme tokens and fonts    | `src/styles/globals.css` (`:root` and `.dark`, oklch variables) and the `@fontsource` imports in `src/routes/__root.tsx`. The stock cream / serif / terracotta look is a placeholder — use the `design-theme` skill.                                                                                                                               |
| Copy                      | `messages/en.json` — flat dot-keyed, English-only, read with `m['landing.hero.headline']()`. There are no other locale catalogs.                                                                                                                                                                                                                   |
| Images and diagrams       | `public/imgs/generated/` — add images with the `generate-image` skill; inline SVG or React components for diagrams.                                                                                                                                                                                                                                |
| Trust and legal pages     | MDX in `src/content/pages/<slug>.en.mdx` plus a thin route in `src/routes/(pages)/<slug>.tsx`. `privacy-policy.en.mdx` and `terms-of-service.en.mdx` exist — add a refund policy with the `new-static-page` skill. FAQ uses `src/blocks/faq.tsx` (shadcn Accordion); pricing uses `src/blocks/pricing.tsx` and `src/components/pricing-table.tsx`. |
| Verification              | `pnpm build`, `pnpm format:check`, `pnpm test:copy`, `pnpm test:english`.                                                                                                                                                                                                                                                                          |
| Skills                    | `quick-start`, `clone-website`, `design-theme`, `generate-image`, `new-static-page`, `launch-audit` (run `all` before deploy), `deploy-cloudflare`.                                                                                                                                                                                                |

**How it plugs into the workflow**

1. Run Step 1 before invoking `/quick-start` or `/clone-website`: fill the reference card from the same 2–3 leading overseas sites the build will be measured against.
2. Restrict the first build to the Step 2 mockup — hero, core tool, result page — and capture the six screenshots. Get the owner's confirmation before building the rest of the site (extra blocks, dashboards, blog).
3. Before deploying, complete the Step 3 score sheet with screenshots, then run the `launch-audit` skill (`all`) and `pnpm build`. Any 0 on the score sheet blocks deploy even if the build is green.
4. When a build exposes a missing default, add the durable primitive to `src/components/` (or the block to `src/blocks/` if it reads i18n) and update this SOP in the same change.

See [AGENTS.md](../AGENTS.md) for the engineering rules, [README.md](../README.md) for commands and skills, and [UPGRADING.md](../UPGRADING.md) for template upgrades.
