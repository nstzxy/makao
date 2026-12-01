---
name: benchmark
description: Competitor benchmarking + UX audit of one Odrabiamy product or satellite (fiszki, arkusze, ustna, kartypracy, konkursy, odrabiamy.pl, apps) in one repeatable process — usage data baseline, the same user tasks walked through on competitors and on our product, gap matrix, ranked opportunities. Use for "benchmark", "competitor research + UX audit", "how do we compare", "porównaj z konkurencją", "benchmark satelity", "zbadaj konkurencję i zrób audyt".
---

# Benchmark — competitors + our product, on the same tasks

Goal: show the designer where the product loses to competitors on the tasks users actually come for, and what to change first. Builds on the `research` skill (sources, evidence rules) and the `audit` skill (first principles, Apple-grade lens). Every claim has a source and a date; unverified = ⚠.

## 0. Frame (ask ≤ 3 questions, skip what `context/` answers)
- **Product** and surface (web / app / satellite), **goal** (conversion, retention/engagement, acquisition), **audience** (Uczeń vs Rodzic; satellites are mostly students), **competitor scope** (global + PL, PL only, or a given list), **depth** (quick scan ≈ 5 competitors / deep dive ≈ 8).
- Write in 3 lines: the decision this feeds · the main metric · what result would change the decision.

## 1. Baseline: why is traffic moving and where do users drop
- **Satellites → PostHog** (project `275019`, start from the `<satellite>-production` dashboard and `Ściany premium`). **odrabiamy.pl / apps → GA4** (see `research`).
- Pull, each with date range and comparison period (UTC in PostHog; mind seasonality):
  - traffic trend and **what drives it** (referrers / UTM / landing paths → which sets, subjects, SEO keywords);
  - **activation**: landing → first meaningful action (e.g. start studying a set) → second session;
  - **retention**: return within 1 / 7 days, sessions per user;
  - **conversion**: `premium_wall_shown`, `limit_reached`, `login_cta_click`, `premium_checkout_started`, `premium_activated`, `satellite_exit`;
  - **friction**: dead/rage clicks, web vitals, 3–5 session replays on the top landing page (mobile first).
- Output: 5–8 numbers + 2–3 hypotheses. If an event is missing or looks broken, say so; don't fill gaps with guesses.

## 2. Define the task list (same for every product)
- 5–8 **jobs** the user hires the product for, from the baseline (top landing pages) and the product's promise. Example for fiszki:
  1. Find a set for my topic from Google · 2. Start studying without friction · 3. Create my own set (photo / PDF / text) · 4. Check myself before the sprawdzian (quiz, test) · 5. Come back tomorrow (reminders, spaced repetition, streak, plan) · 6. Understand what's free vs paid.
- For each task, set 2–3 **criteria** scored 1–5 (e.g. time-to-value in steps, clarity, motivation to return, honesty of the paywall).

## 3. Competitor set
- Build the list from evidence, not memory: Google PL for the keywords that bring our traffic (step 1), app-store search, known players in `context/company.md`. Tag each **direct** (same job, PL), **indirect** (global same job), **aspirational** (best-in-class pattern, other domain).
- Note for each: URL, market, model (free / freemium / subscription, price as seen + date), audience. Confirm existence and features on their own live pages; search snippets are ⚠ until seen.

## 4. Walk the tasks on competitors
- Use what's reachable **without creating accounts**: public pages, logged-out flows, pricing, help centres, app-store listings and screenshots, official changelogs. Creating any account needs the designer's explicit OK; never type passwords, buy or start trials.
- Per competitor × task: steps taken, time-to-value, pattern used, free vs paid, 1 screenshot or the source link, score per criterion. Mobile (375) first, then desktop.
- Fan out: public-page reading can go to parallel subagents (one per competitor, same task list and criteria in the brief). The live browser walk-through stays in the main thread.
- Copyright: describe patterns, don't copy their content or recreate their UI 1:1.

## 5. Walk the same tasks on our product (UX audit)
- Free account = Claude in Chrome, Premium = built-in browser (per `CLAUDE.md`); logged-out too, since SEO traffic lands logged out. Mobile first.
- Same task list, same criteria, same scoring. Use the `audit` lens (first principles, one primary action, honest paywall, WCAG 2.2 AA, states). Link the PostHog replay or event that proves each friction point.

## 6. Synthesis
- **Benchmark matrix**: tasks × products, scores + one-line note; our row last. Ranking is relative, not absolute truth.
- **Gaps**: tasks where we're below the median, with the evidence from step 1 that it matters (traffic, drop-off).
- **Patterns worth adopting**: pattern · who does it · why it works · would it work for PL students 7–19 and our freemium (no web subscriptions, honest paywall) · risk.
- **Our advantages** to protect (e.g. curriculum-exact content, one Premium across satellites).
- **Opportunities** table: # · opportunity · task · user win · business win (link to the goal from step 0) · metric to watch (PostHog event) · impact H/M/L · effort H/M/L · "bez developmentu" / "wymaga developmentu". Top 3 quick wins + top 3 bigger bets.
- **⚖️ Devil's advocate**: why competitors' patterns may not transfer (scale, audience age, paid acquisition), sampling limits, seasonality, survivor bias.

## 7. Output
- Chat: TL;DR (3 lines) + top 3 opportunities.
- **Doc artifact** with: Cel i pytanie · Metoda (sources, dates, sample sizes, what wasn't checked) · Dane bazowe · Lista zadań i kryteria · Konkurenci · Macierz · Audyt naszego produktu · Wzorce · Szanse · Devil's advocate · Do sprawdzenia.
- Offer next: `figma-variants` for the top 1–3 opportunities, `pitch` if one needs the CEO.
- Propose updates to `context/company.md` (competitors, verified prices with dates) and record the run in `context/audits/` only if the designer agrees.
