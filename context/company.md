# Odrabiamy — company & market context

Sources: designer's input in past sessions (treated as truth) + public web research Oct 2026 (marked ⚠ = unverified / from search snippets). Facts checked against odrabiamy.pl / regulamin on 2026-10-11 are marked ✓. When the designer says otherwise, update this file.

## Company
- **Odrabiamy.pl**, operated by **MAKALU MEDIA sp. z o.o. sp. k.**, Kraków (Zabłocie 43A; designer-confirmed 2026-10-12 as the address for footers, not Bonarka 8). Founded as Dajspisac.pl (~2013), rebranded 2015 when paid access started.
- Leadership (public LinkedIn ⚠): Paweł Kruszelnicki (CEO, co-founder), Łukasz Wedel (COO), Piotr Pilch (education & customer service). Product Owner Lead: Aleksandra Obiezierska. Team ~51–200.
- Public financials (KRS ⚠): revenue ~29 mln zł (2023, 2024) → ~22 mln zł (2025), loss in the latest year. Growth/retention of paying users is the business priority.
- **Current priority (designer, 2026-10-11): conversion** (free → Premium). Judge ideas by their conversion effect first.
- **Stakeholders:** ideas go to the CEO. The focus is on strong ideas, not polished presentations.
- **Brand:** no full brand book or tone-of-voice guide exists (only „Księga znaku” v1.1 for the logo, see `design-system.md` › Logo); `copy-pl` is the de facto tone. Odrabiak mascot illustrations live in Figma files (link pending); the visual direction is **3D**.
- "Grupa Odrabiamy" = the main product + satellite sites (brand label, not a separate legal entity ⚠).

## Products
- **Odrabiamy.pl (web) + app "Odrabiamy – pomoc w nauce"** (iOS / Android):
  - Rozwiązania krok po kroku written by teachers, mapped to specific Polish textbooks and pages (3 000+ books). This is the moat.
  - **Kursy wideo**: 100+ courses (sprawdziany, E8, matura); **all of them are included in Premium** (designer, 2026-10-12). **Courses are sold only through Premium, never one by one** (designer, 2026-12-09). The course API (`/api/v3/learnest/proxy/courses/{id}` › `offer`) still returns a per-course offer of 299 zł / 12 months (web) on e.g. Matura matematyka podstawowa; it is stale and must not surface in UI ⚠ ask engineering to remove it.
  - Course API facts (2026-12-09, logged out): 106 courses (`?page[limit]=200`, default page = 10). A single course returns chapters (title, duration in seconds), lessons (name „1.1. …”, `access` standard/premium), authors (name, bio, avatarUrl), `benefits`, `courseInfo`. Matura matematyka podstawowa: 167 lessons, 24 chapters, ≈33 h, 1 free lesson („23.1. Wstęp do zadań dowodowych”). Intensywna Powtórka Maturalna exists for matematyka, polski, angielski (podstawowy), geografia and fizyka (rozszerzona).
  - Live offer page claims support in **20+ subjects** and that Premium works on computer, phone and tablet, on the web and in the app ✓ (odrabiamy.pl/oferta/dostep-premium, 2026-10-12).
  - Free notes, tests and worksheets.
  - **Odrabiak** AI assistant and **Odrabiak Pro** (grounded in textbook content; explains, grades the student's solution, quizzes; accepts photos). Odrabiak Pro is also available inside courses (confirmed by the designer, 2026-12-14).
  - Textbook barcode scanner in the app.
- **Satellites** (drive traffic → main site → Premium; one login and one Premium cover all):
  - ustna.odrabiamy.pl: symulator matury ustnej
  - arkusze.odrabiamy.pl: Arkusze CKE; the top traffic satellite
  - fiszki.odrabiamy.pl: fiszki do nauki ✓. Also textbook task solutions as short films (checked 2026-12-30, logged out): a light board that writes the solution in sync with a voice track, not a recorded video; the answer and the written steps are on the same page. The first film plays without login, the next one asks for a free account. Some textbooks also have topic lessons (6-9 min, same light-board player, e.g. „Lekcja 2 z 5 · 8 min” in set 4137): a guest sees the beginning, the whole lesson after signing in. Not every book has them: MATeMAtyka 4 has none (checked 2026-12-31).
  - kartypracy.odrabiamy.pl: karty pracy ✓
  - konkursy.odrabiamy.pl: konkursy i stypendia
  - blog.odrabiamy.pl (no wiki link in the footer as of 2026-10-11)
- Partnerships:
  - Bezpieczny.pl / Generali Finance ✓: buying school NNW insurance gives a Premium trial + discount on annual access. Promo rules effective 7 May 2026: 14-day trial, annual access −20% or −30% (by policy variant). Source: [bezpieczny.pl regulamin](https://bezpieczny.pl/dokument/regulamin-odrabiamy-pl).
- No B2B / teacher product known.

## Audience & accounts (designer-confirmed)
- Students 7–19 (szkoła podstawowa 1–8, liceum, technikum) use the product. **Parents pay.**
- **There is no parent account, no parent "mode", no parental controls.** Premium is bought while logged into the child's account (or the parent creates an account and hands the login to the child). In the apps, the child can ask and the parent approves via Google Play / App Store "ask to buy".
- The "Jestem rodzicem / Jestem uczniem" switch on landings only changes the messaging (and routes students to their landing). Prices and package contents are identical.
- Parents often just want to see what the platform is; most don't know there are student/parent distinctions.
- Web login methods: e-mail + hasło, Apple, Google (designer, 2026-10-13).
- **Security rule: no screen may reveal whether an e-mail has an account** (checkout, rejestracja, reset hasła, logowanie). Show the same message for every e-mail and continue by e-mail, so nobody can test which addresses are in the database (account enumeration). The current checkout says "zaloguj się" when the e-mail exists, which breaks this rule (designer, 2026-10-13).
- Buying Premium without logging in (designer's mockup, 2026-10-13): the buyer can be a parent or a student, so the copy must work for both.
- **Accounts from an e-mail at checkout (designer, 2026-11-03):** the buyer never creates an account. If the entered e-mail has no account, Odrabiamy creates one and e-mails a **temporary password** plus the news that the account has Premium. The first login with the temporary password forces the user to set their own password right away (designer, 2026-12-08). Same for gifts. Premium (also a gift) starts right after the payment is confirmed, usually the same minute. Support almost never gets "I bought it on the wrong account".
- **Logged-in checkout = buying for yourself (designer, 2026-11-03).** Gift ("Premium w prezencie") is an optional block under the main form, opened with one click. No switch at the top, no extra decisions on the main path. The block opens with a Secondary button „Podaruj Premium” (Hug on desktop), not an expandable row (designer, 2026-11-03).

## Pricing & payments (designer-confirmed)
- Premium: **Miesiąc 49 zł · 3 miesiące 99 zł · Rok 249 zł** (249 / 12 = **20,75 zł / mies.**). Designer (2026-11-12): „od 20,75 zł / mies.” is allowed and true for the annual plan; always pair it with the amount actually paid (249 zł za rok, one-time) and send the click to checkout with **Rok** preselected. Older screens say „ok. 21 zł / mies.”, which is also fine. Order on page: **Rok | 3 miesiące | Miesiąc** (designer-confirmed 2026-10-13; on a vertical list Rok is on top).
- **Web = one-time payment, no auto-renewal, no stored card data.** ✓ Regulamin: access switches off when the period ends; renewing needs a new payment. Web methods: PayU przelew (online or tradycyjny, up to 3 business days), BLIK, karta, Google Pay, Apple Pay, SMS+ (Mobiltek, 48 zł one-time). On offer pages, name the methods as **BLIK · PayU · karta (Visa)**; never Przelewy24 (designer, 2026-10-12).
- Subscriptions exist **only in the mobile apps** ✓ (App Store / Google Play; periods 1 mies., 3 mies., rok; store rules: billed amount must be most prominent).
- 14 dni na odstąpienie od umowy ✓. If the buyer agreed to start immediately (required to start Premium), the refund is proportional to the unused period ✓ (regulamin).
- Premium switches on once the payment is confirmed, usually within about a minute (designer, 2026-10-12).
- Invoices (faktury) are issued on request via kontakt@odrabiamy.pl; few people ask, so leave them out of the main FAQ (designer, 2026-10-12).
- Account = one person; max one mobile device + one computer per day, or a temporary block ✓ (regulamin).
- Usage limits in regulamin ✓: max 240 tasks viewed/day and 15 questions/day in the AI tab (worded as general limits; the designer says Premium has no limits).

## Free vs Premium (designer-confirmed 2026-10-11)
| | Free | Premium |
|---|---|---|
| Rozwiązania w podręcznikach | selected exercises only | all exercises in all books |
| Kursy wideo i lekcje | selected free courses marked „Darmowy” on /kursy (e.g. „Opracowanie pytań jawnych 2027”, „Jak używać AI do nauki?”) ✓ 2026-10-21; Oferta says „Wybrane lekcje wideo” | all |
| AI on the book page | — | yes |
| Odrabiak (AI) | basic, cheaper LLM, daily limits | stronger LLM, no limits |
| Satellites (checked 2026-10-11) | ustna: 20/50 niejawne + 20/50 EN sets, 1 of 5 common errors · arkusze: all CKE tasks, no zadania autorskie · fiszki: ~same as Premium · kartypracy: poziom Odkrywca only · konkursy, blog: no login, no difference | ustna: all sets + transkrypcja PRO · arkusze: zadania autorskie, Odrabiak PRO plan, per-task stats · fiszki: Odrabiak PRO · kartypracy: Mistrz, Ekspert, Wersja A/B |
- **Do pobrania (/notatki) access (designer, 2026-12-07):** downloading needs a login. A logged-in Basic (free) user must also tick the e-mail marketing consent in the modal „Odblokuj notatki!” (one checkbox, „Zamknij” / „Zatwierdź”) before the notes unlock. Karty pracy have no rozwiązania (no answer keys).
- Never: dark patterns, decoys, strikethrough fake prices, fake urgency. Savings must be honest and say what they compare to.

## Competitors
Brainly (biggest, Kraków-born, community + AI), Photomath (maths, photo), Gauth (ByteDance AI), ChatGPT / Gemini, zadania.info, matematykaszkolna.pl, private tutoring.
PL scan 2026-10-21 (logged-out, built-in browser) ⚠ check before quoting: Squla shows its price in the hero ("Już od 17,50 zł /miesiąc", annual ≈ 210 zł, auto-renews, 30-day money-back on annual); Knowunity Pro auto-renews; eTrapez sells "Płacisz raz — bez abonamentu" (all courses 299 zł); Skul (Interia) offers free textbook solutions with the page title "Odrabiamy za darmo zadania z podręczników"; Pi-stacja and ZPE are free. Tutoring: 71,83 zł/h on average across 22 subjects, school subjects polski / matematyka / angielski 66–70 zł, maths 66,59 zł (e-korepetycje.net report 2026, read 2026-12-22; the average includes higher maths, programming and music), 53–75 zł per lesson (kb.pl, 07.01.2026). This is below the Oferta claim "80–120 zł/h", so source it or align ⚠. Gaps nobody claims: no auto-renewal, a cost comparison with tutoring, textbook → exam → AI in one place.
Positioning: textbook- and curriculum-exact, teacher-written, plus grounded AI. It aims to be a learning platform that replaces tutoring, not just homework answers.

## Market & regulation
- **Homework limits** (since 2024): grades 1–3 no written homework; grades 4–8 optional, not graded; secondary schools unaffected. This is a headwind for "homework help" positioning, so lean into learning, exams and understanding.
- **Reforma26 "Kompas Jutra"**: new curriculum and textbooks from Sep 2026 (grades 1 and 4) and Sep 2027 (first year of liceum/technikum); old and new run in parallel until ~2031/32. Expect content-coverage and textbook-selection UX work.
- **Exams**: egzamin ósmoklasisty (E8, May), matura (from early May; oral PL + language).
- **Seasonality**: September start, January–February winter breaks by voivodeship, April–May exam peak, summer trough.
- **UOKiK**: actively fines dark patterns (hard cancellation, silent trial→paid) — up to 10% of turnover.
- **GDPR**: digital consent age in PL = 16, so under-16s need parental consent for consent-based processing. Relevant to any parent/child account ideas.
- **Accessibility**: target WCAG 2.2 AA (EAA in force since June 2025).

## Data & research
- **Analytics: GA4**, account `66621836`, two properties:
  - **Web (odrabiamy.pl)**: property `260847366`, [home](https://analytics.google.com/analytics/web/#/a66621836p260847366/reports/intelligenthome)
  - **Mobile apps (iOS + Android)**: property `442870372`, [home](https://analytics.google.com/analytics/web/#/a66621836p442870372/reports/intelligenthome). Observed 2026-10-11: ~44k active users/7 days, iOS 54% / Android 46% of key events; screen names are partly technical (`RNSScreen`, `UIViewController`), so screen-level reports need care.
  - For the whole picture (e.g. web vs app split), read **both** properties for the same date range. Read it in the built-in browser (read-only). Pull numbers from there; never invent them.
  - Observed 2026-10-11: the property is **web only** (platform WEB 100%). Products are tracked per payment method (`odrabiamy-premium_1_month_payu`, `_3_month_payu`, `_12_month_payu`, `_1_month_dcb`, `_30_day_dcb`). On the home card these showed 0 bought items while Purchases showed ~1.5k, so item-level e-commerce tracking may be broken or misnamed ⚠. Custom insights need edit rights (the designer is read-only).
  - Observed 2026-10-21, homepage `/` (web, 23 Sep–20 Oct vs 26 Aug–22 Sep; also 22 Jul–19 Oct): 12.7% of landing sessions (#2 after `/moje`); ~38k of 89k are `/?klasa=`/`/?przedmiot=` filter URLs. Sources: Google organic 52%, direct 27%; Meta ads 24% of 90-day sessions at ~0.03% purchase rate. Next page: ~56% login flow, `/ksiazki` 7.2%, `/oferta/dostep-premium` 0.7%. Sessions landing on `/` = 37% of all `purchase` events (3.9% purchase rate vs 0.79% site-wide), so `/` is mainly a gateway for returning users who buy after login and content use. Mobile 54% / desktop 47%. Caveats: GA4 can't tell parent from student, `purchase` may include courses, consent-modelled data ⚠.
  - Observed 2026-12-07, **/notatki tracking**: the page loads GTM `GTM-KKMZR7` + GA4 tag `G-6VTZHZJ451` (not PostHog). Consent Mode defaults to denied for analytics and ads until the cookie banner is accepted. The dataLayer has note-specific events: `pageview` with `page: "note"` and `clicked` with `target: "single_note"`, `note_id`, `title`, `type`, `source`. Whether GTM forwards them to GA4 is unverified ⚠. That day the standard GA4 detail reports (Pages and screens, Landing page) showed 0 for the whole property, unfiltered, for 7/28/90 days, while Realtime (≈1 000 users / 30 min) and some overview cards worked, so it was a reporting problem, not missing tracking. Retry later or ask whoever administers GA4. PostHog has no events from odrabiamy.pl at all (main site not instrumented); the only /notatki signal is 131 autocapture clicks / 77 people from arkusze.odrabiamy.pl in 90 days.
  - Observed 2026-10-20, events report, 22 Jul–19 Oct 2026 (includes summer holidays): web `purchase` **16 118** events / 15 184 users; apps `in_app_purchase` **1 841** / 1 839 users (plus `checkout_retry_premium_purchase` 7 245, meaning unclear ⚠). So purchases are roughly 9:1 web vs app **by tracked count**. Revenue shows 0 zł in both properties (not tracked), web `purchase` may include courses ⚠, and `in_app_purchase` may not count subscription renewals ⚠.

- **Analytics: PostHog** (EU cloud, connected to Claude 2026-12-01 as the PostHog connector; the designer is a `member`). One project visible: **Satellites** (id `275019`, [dashboards](https://eu.posthog.com/project/275019/dashboard), timezone UTC), so it covers the **satellites, not odrabiamy.pl or the apps** (as far as the designer's access shows ⚠).
  - Dashboards (2026-12-01): per satellite `arkusze-production`, `fiszki-production`, `kartypracy-production`, `konkursy-production`, `ustna-production` (built by Krystian Turek, engineering), and `Ściany premium` (premium walls: reach, conversion, click sources, logged in vs anonymous; built by Paweł, leadership).
  - Conversion events: `premium_wall_shown`, `mini_exam_paywall_shown`, `limit_reached`, `premium_checkout_started`, `premium_activated`, `premium_book_click`, `promo_popup_shown`/`promo_click`, `login_cta_click`, `lead_submit`, `satellite_exit`. Also session replay, heatmaps, dead/rage clicks, web vitals and `$ai_generation` (Odrabiak). Test accounts are excluded by cohort `240964`.
  - Use it for satellite funnels and behaviour; use GA4 for odrabiamy.pl and the apps. Read freely; never create or change insights, dashboards, flags or experiments without the designer's go-ahead.

## Offer page content (designer, 2026-10-12)
- Claims on Oferta 2026 („Najczęściej wybierany”, 4 mln, „Co 4. uczeń”, 1,4 mln, 4,7/5, 80–120 zł/h, 200–400 zł, „20 minut”, czat) are approved by the designer as they are; don't flag them again.
- Parent testimonials are **placeholders**; real photos and reviews are pending. Mark them as placeholders in Figma until then.

## Homepage content (designer, 2026-10-21)
- Don't show how many teachers we have (no „70 nauczycieli” or any count).
- Not current for the homepage: Tablica (300 tys. wpisów), blog article count, „1,4 mln zadań”.
- The live homepage (checked 2026-10-21) still says „Ponad 50 doświadczeń i 500 wideolekcji” and lists AI as Premium only. /kursy has ~105 courses (11 pages).

## Known gaps (ask the designer before assuming)
Real metrics (MAU, paying users, conversion rate, web vs app split; get them from GA4) · who leads design/engineering · Odrabiak illustration Figma link · app tech stack · satellite owners and roadmaps (free/Premium audit: `context/audits/2026-10-11-satelity-free-vs-premium.md`) · other research assets (NPS, support themes, past research) · A/B testing practice.
