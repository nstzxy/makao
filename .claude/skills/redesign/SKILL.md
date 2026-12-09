---
name: redesign
description: End-to-end redesign of one Odrabiamy product or satellite (fiszki, arkusze, ustna, kartypracy, konkursy, blog, odrabiamy.pl section, app flow) — from business goal and data, through strategy, information architecture and SEO, to Figma concepts, prototype, test and handoff. Phases with approval gates; chains benchmark, audit, figma-variants, copy-pl, prototype, pitch. Use for "redesign", "przeprojektuj", "nowa wersja produktu", "zaprojektuj od nowa", "relaunch", "redesign satelity", "plan redesignu".
---

# Redesign — strategy before pixels

Goal: a redesign that (1) moves a named business metric, (2) is easier and more pleasant for the user than today and than competitors, (3) has an architecture that scales and that Google understands, and (4) could only be Odrabiamy. Don't skip phases; each one ends with a **gate**: show the result in short, get the designer's OK, then continue. If the designer says "skip", note the risk in the Doc.

All work lives in **one Doc artifact** „Redesign <produkt> — <miesiąc rok>”, created in phase 0 with a pending block per phase and filled as you go. Figma work goes to a new page/section of the product's file (never edit originals). No repo files.

## 0. Brief (ask ≤ 3 questions; skip what `context/` answers)
- Product + surfaces (web mobile/desktop, app), **why now** (traffic drop, low conversion, old stack, Reforma26…), **scope** (refresh of key pages · full redesign · new IA), **dev capacity / deadline**, audience (Uczeń vs Rodzic).
- Write the **brief in 5 lines**: problem · business goal · user goal · constraints · what "done" means.
- Check `context/audits/` and past Docs: reuse a benchmark < 60 days old instead of redoing it.
- **Gate 0**: designer confirms the brief.

## 1. Discovery — facts, not opinions
Run `benchmark` (it covers data baseline, task list, competitors, UX audit of our product). Add what a redesign needs on top:
- **SEO baseline** (built-in browser, logged out, mobile first): for the top 10 landing pages from GA4/PostHog check title, meta description, H1, canonical, robots/noindex, structured data (JSON-LD), internal links in/out, indexable text vs content behind login/JS, URL pattern, duplicates via query params (e.g. `/?przedmiot=` vs `/matematyka`), sitemap.xml + robots.txt, Core Web Vitals (PostHog web vitals or PageSpeed Insights). **Search Console** (queries, impressions, CTR, indexed pages) is the best source: if the designer has no access, list it under „Do sprawdzenia”, don't guess volumes.
- **Keyword → intent map**: from Search Console / GA4 landing pages, Google PL autocomplete, „Podobne pytania”, and what ranks top 3 for our main phrases. Note intent (learn now · download · check answer · prepare for exam) per cluster. No invented search volumes; mark estimates ⚠.
- **Content inventory**: page types, how many of each, which earn traffic, which earn conversions, which do neither.
- **Voice of user**: app-store reviews, support themes, 3–5 session replays on the top landing (see `research`).
- Output: 8–12 findings, each with evidence and source. **Gate 1**.

## 2. Strategy — the part that makes it not generic
- **Goal tree**: business goal (e.g. free → Premium) → product metric (North Star, e.g. `premium_checkout_started` per 1 000 organic sessions) → 2–3 user behaviours that drive it (activation, return visit, hitting real value before a wall). Plus **guardrails**: organic traffic, indexed pages, Core Web Vitals, refund/complaint rate. Baseline + target + how measured (event name, property).
- **Jobs**: the 3–5 jobs from benchmark, ranked by traffic × conversion value.
- **Our unfair advantage**: what only we have (curriculum-exact, teacher-written content, CKE tasks, one Premium across satellites, Odrabiak grounded in textbooks…). The redesign must be built around it, not around generic features.
- **3–5 design principles** for this product, each with a trade-off: „X, nawet jeśli Y” (e.g. „Najpierw zadanie, potem rejestracja — nawet jeśli zbieramy mniej kont”). A principle that nobody would disagree with is not a principle.
- **Signature moment**: one interaction a user would describe to a friend, and only we can do (e.g. from Google straight into a real CKE task with a worked solution in one tap).
- **Positioning line** for the product (PL, `copy-pl`), and what we deliberately **won't** do.
- Optional: `pitch` if the direction needs CEO buy-in before design. **Gate 2** (no pixels before this).

## 3. Architecture — IA + SEO structure
- **Page types (templates)**: list each with its job, primary action, where Premium appears (honest paywall, show value first), and its SEO role (hub · detail · utility, noindex).
- **Sitemap current → proposed** (diagram: FigJam via `figma:figma-generate-diagram`, or Mermaid in the Doc). Hubs by subject / class / exam that match search intent; max 3 clicks to any content page; breadcrumbs.
- **URL scheme**: readable, Polish, stable, one canonical per content (query params only for filters, canonical to the clean URL). **Redirect map** (301) for every URL that changes; never drop a page that earns traffic without a redirect.
- **Internal linking**: hub ↔ detail ↔ related; satellite ↔ main site ↔ other satellites (group footer + product sub-footer, see `design-system.md`); keyword-rich link text, not „kliknij tutaj”.
- **Keyword → page mapping**: one primary intent per page, no two pages fighting for the same phrase (cannibalisation).
- **Navigation & conversion path**: where a logged-out visitor from Google lands → first value → reason to log in → reason to buy. Mark every wall and its trigger.
- **Content model**: fields per template (e.g. zestaw: tytuł, przedmiot, klasa, liczba kart, autor, data) — it feeds both UI and structured data.
- **States**: empty, loading, error, logged out, free, Premium, limit reached, offline (app).
- **Gate 3**.

## 4. Concepts — diverge before polishing
- 2–3 **genuinely different directions** (different structure, not different colours), e.g. *content-first* (Google landing is the product) · *tool-first* (start studying in one tap) · *path-first* (plan to the exam). Each: the bet, which principle it maximises, risk, dev cost.
- Build key screens only (top landing template + core task + paywall moment), mobile 360 first, in Figma with `figma-variants` rules (DS WEB 2.0, 🆕 for new components, real content).
- **Anti-generic check** on each concept, fix before showing:
  - *Swap test*: put a competitor's logo on it. Still works? It's generic.
  - Every section uses real content (real set names, real CKE tasks, real numbers from `context/`), no „Ucz się mądrzej” filler, no 3-icon feature rows, no invented testimonials.
  - The signature moment is visible in the first screen.
  - One primary action per screen.
- Score concepts against principles + goal tree; recommend one (or a hybrid). **Gate 4**.

## 5. Design — the chosen direction, complete
- All templates from phase 3, breakpoints 1366 → 360 (`figma-variants` › Responsive), all states, DS tokens; new components marked 🆕 with a reason.
- Copy via `copy-pl` (Uczeń vs Rodzic stated per screen).
- **On-page SEO spec per template**: title pattern (≤ 60 znaków), meta description pattern, single H1, heading order, indexable text above the fold, alt texts, structured data type (e.g. `LearningResource`, `Quiz`, `BreadcrumbList`, `FAQPage` only for real FAQ; paywalled content marked with `isAccessibleForFree`), canonical rule.
- Quality bar: `audit` lens on every screen, `design:accessibility-review` (WCAG 2.2 AA, touch ≥ 44 px), performance budget (no heavy hero media above the fold, LCP element named per template).
- **Gate 5**.

## 6. Validate — before dev, not after
- `prototype` of the core flow (Google landing → value → wall → checkout start).
- **5 users** per audience (`design:user-research`): same tasks as in benchmark, so scores are comparable with the old product and competitors. Preference ("which do you like") is not validation.
- Re-run the anti-generic and devil's advocate checks with what you learned. Iterate once. **Gate 6**.

## 7. Ship plan
- `pitch` for the CEO: problem, evidence, chosen direction, expected impact (ranges, with assumptions), cost, ask.
- Handoff (`design:design-handoff`): specs per template + **SEO requirements** (SSR/indexable HTML, canonical, sitemap, redirects, structured data, CWV budget) + **analytics spec** (events and properties to add or keep; never break the events in the goal tree) — label all as „wymaga developmentu”.
- **Rollout**: by template or A/B (PostHog for satellites, GA4 for odrabiamy.pl), never big-bang on SEO pages; watch guardrails daily for 2 weeks (organic sessions, indexed pages, rankings of top 10 pages) with a rollback trigger.
- **Review dates**: 2 and 6 weeks after launch, compare against the baseline from phase 1.

## Output each turn
- Chat: TL;DR (3 lines), where we are (phase N/7), what needs the designer's decision. Long content goes in the Doc, not chat.
- Always: business win + user win per recommendation, „bez developmentu” / „wymaga developmentu”, sources with dates, ⚠ for unverified.
- **⚖️ Devil's advocate** at every gate: the strongest reason this phase's conclusion is wrong (seasonality, small sample, SEO loss, a 13-year-old on a slow phone, a parent who only wants the price).
- At the end, propose updates to `context/` (verified facts) and a short run note in `context/audits/`, only with the designer's OK.
