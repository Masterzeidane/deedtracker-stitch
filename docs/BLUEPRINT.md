# DeedTracker — Execution Blueprint: MVP → $2k+ MRR

**Owner:** founding team · **Target:** $2,000+ MRR (beachhead / ramen-validation milestone) · **Companion doc:** `docs/STATUS.md` (engineering source of truth).

This is a build guide, not a pitch. It assumes a working MVP and answers one question: *what is the shortest honest path from here to $2k MRR without scaling a misaligned product?*

---

## 0. Two decisions that govern everything

### 0.1 This blueprint builds the RE-FOUNDED product, not the gamified-worship prototype
The strategic audit (see conversation history / PRODUCT_VISION) concluded that XP/coins/leaderboards/public-feed applied to *worship* is (a) values-conflicted — public ranking of worship invites **riyā'** (showing off), which the tradition treats as a grave fault; (b) retention-weak (streaks are the weakest hook); (c) undifferentiated from Habitica-with-a-skin. **Spending acquisition budget on that funnel scales a leaky, misaligned bucket.**

We do **not** rebuild from zero. We make the *smallest set of changes* that convert the existing tracker into something emotionally honest and retention-worthy. The assets worth keeping: the **audience**, the **tree metaphor**, the **5-branch taxonomy**, and the working data/auth/security layer (already hardened this session).

### 0.2 The platform reality: you have a WEB app, not an iOS app
The MVP is Next.js (App Router) on Vercel. **Every App Store / Apple Search Ads item in the request presupposes a native app that doesn't exist.** Resolution:

- **Fastest path to $2k MRR = Web PWA + Stripe.** No App Store review, no 30% Apple tax, instant iteration, subscriptions via Stripe Checkout. Islamic-practice users convert fine on web, and web lets you grow via organic social + SEO without gatekeepers. **Recommended for the $2k milestone.**
- **iOS via Capacitor wrapper** (not a React Native rewrite) is the pragmatic bridge *if/when* App Store presence is needed — wraps the existing web app, uses RevenueCat for IAP. Plan this for *after* $2k, not before.
- **Full native rewrite: do not do this now.** It is months of work for a target reachable on web.

**Consequence:** Sections 8 (ASO/ASA) are written but explicitly **deferred** until post-$2k. The $2k plan runs on web.

---

## 1. Product Foundation (the hard answers)

**Does this solve a real daily problem?**
Not as a tracker. "I can't track my deeds" is a symptom; the real problem is the **shame-and-drift loop**: the gap between the Muslim someone intends to be and who they were today → guilt → avoidance → wider gap. That loop is real, large, and unserved by software. The product earns its existence only if it *interrupts that loop*, not if it logs checkboxes.

**Why would someone return every day?**
Today: only a punitive streak. That's a retention death sentence. The fix is to anchor the daily return to an existing rhythm (the salah day, especially around Maghrib/Isha) and to make returning *feel merciful*, not accusatory. The return trigger must be emotional ("come back to Allah, gently"), not utilitarian ("log your data").

**Why would someone pay?**
For the emotional outcome — *relief from spiritual guilt and a felt sense of returning/consistency* — plus depth (history, reflection, Ramadan mode). People do not pay for a checkbox list (Notes is free). They pay for the feeling of being gently held accountable and for progress they can see.

**Better than Muslim Pro / Finch / Habitica / Notes?**
- vs **Notes**: structure + mercy-framed return + reflection a blank page can't give.
- vs **Muslim Pro**: it owns utility (prayer times) but is emotionally cold and ad-driven; it won't reposition to interiority. We win on *emotional design in a space it won't enter*.
- vs **Finch**: emotionally brilliant but secular/universal; it *can't* go authentically Islamic without fracturing its base. We win on *authentic Islamic interiority + Finch-grade warmth*.
- vs **Habitica**: we are not competing — Habitica is generic RPG habits. If we're "Habitica with an Islamic skin," we lose. We must be the mercy/return product, not the points product.

**Biggest weaknesses (today):**
1. Worship leaderboard + public feed = riyā' risk and comparison anxiety (actively harmful to the core user).
2. Harsh streak reset (full reset on one miss) = manufactures the exact shame that drives churn.
3. XP/coins on worship = extrinsic reward crowding out intrinsic motivation (overjustification).
4. No daily anchor; no emotional reason to return.
5. Static tree (the one unique asset is inert).
6. Web-only with no monetization wired.

**Remove immediately:**
- Public/worship **leaderboard** as a default (make it opt-in or cut for launch).
- The **community feed that broadcasts worship** ("X completed a deed") — riyā' engine. (Likes/feed were wired this session; gate or remove for the re-founding.)
- **Harsh streak reset.** Replace with the mercy model (§6).
- XP/coins as the *primary* worship currency framing (de-emphasize; see §1-simplify).

**Simplify:**
- Collapse the dashboard from a stats-arcade into **one clear daily focus**: today's intention + today's few practices + the tree.
- De-emphasize numbers (XP/coins) in favor of *consistency and return*. Keep them as quiet secondary texture if at all.
- Foreground 2–3 practices a day, not an overwhelming catalog.

**The defining feature — "The Return":**
A **mercy-based re-engagement system** that makes coming back after a lapse feel *good*. Where every other app shows a broken-streak red X, DeedTracker shows: *"Welcome back. Returning is beloved to Allah. Let's take one small step today."* Paired with a **private weekly reflection** ("Your week with Allah" — gentle, numbers-light, no sharing). This emotional beat — honoring the return instead of punishing the lapse — is the thing **no competitor delivers**, is authentically Islamic (tawbah), and is inherently shareable (see §8 organic). Everything else (deeds, branches, tree) is supporting cast to this.

---

## 2. The re-founding changes (surgical, on the existing MVP)

Priority order. These are the product changes that make growth worth doing.

1. **Mercy streak model.** Replace full-reset with: streak "freezes"/grace days, a monthly allowance of forgiven misses, and a "return" state instead of "broken." Returning after any gap triggers The Return screen, never a shaming one. (DB: add `streak_freezes_remaining`, `last_return_at`; soften `complete_deed` streak logic.)
2. **Kill the riyā' surfaces.** Leaderboard → off/opt-in and never worship-ranked publicly; feed → remove worship broadcasts (or convert to a *private* personal timeline). Keep the social *option* only as private accountability circles later (Phase 2+), never a public worship scoreboard.
3. **Daily anchor.** One daily focus tied to the salah rhythm (default reminder near Maghrib/Isha). Not "log everything" — "one intention, a few practices, a moment of reflection."
4. **Reactive tree.** Make the tree visibly respond to consistency (grows with return, gently wilts with long absence but *recovers warmly* — never punitively). This is the emotional visualization and the shareable hero asset.
5. **De-number worship.** Reframe XP/coins as quiet "growth," not a leaderboard currency. Intention (niyyah) and consistency become the visible values.
6. **Weekly reflection ("Your week with Allah").** Private, gentle, generated from their own data — the retention + monetization centerpiece.

**Explicit non-goals (do not build):** AI that dispenses fatwa or generates religious rulings/hadith; any "AI companion" that users attach to in place of Allah; confession/absolution mechanics (alien to Islam). Any reflective prompts must be fixed, scholar-reviewed copy — never model-generated religious authority.

---

## 3. Design — the premium bar

Benchmark: Apple (restraint), Linear (speed + precision), Headspace/Finch (warmth), Duolingo (delightful micro-interactions). The app must feel *calm and premium*, not "developer-made."

**Navigation:** one primary daily view; everything else ≤1 tap away. Kill breadth; every screen answers *"what should I do next?"* with a single obvious action.

**Hierarchy & spacing:** generous whitespace, one focal action per screen, 8pt spacing system, max ~2 type weights per screen. Remove competing CTAs.

**Typography:** one display face (already Sora) + one readable body; strict scale (e.g., 32/24/18/15/13). No more than 3 sizes per screen.

**Motion:** purposeful only — the tree growing, a gentle "return" transition, a reflection reveal. 200–300ms eases. No gratuitous confetti on worship (tone mismatch). Respect `prefers-reduced-motion`.

**Empty states:** never blank or shaming. First-run tree = a seed with an invitation. After a lapse = The Return, warm.

**Accessibility:** WCAG AA contrast (audit the dark palette — several greys on near-black fail AA), full dynamic-type support, 44px tap targets, VoiceOver labels, reduced-motion. This is also an *Islamic ethic* (ihsan) argument, not just compliance.

**Consistency:** one component library, tokens for color/space/radius, a single button system (primary/secondary/ghost). Audit for the current one-off inline styles and consolidate.

**Friction removal:** no dead ends; every error is recoverable; forms minimal; onboarding → first value in <60s (§4).

---

## 4. Onboarding — redesign for 80–90% completion + first win in minutes

Principles: motivation before information; one question per screen; value *before* account creation where possible; first meaningful success fast and un-paywalled.

**Flow (6 screens, each one decision):**
1. **Emotional hook (no form):** "Feeling distant from your deen? You're not alone — and returning is always open." Sets the mercy tone, names the pain.
2. **One intention:** "What do you most want to return to?" (pick 1–3: prayer, Qur'an, dhikr, character, charity). This personalizes and creates ownership. Maps to branches.
3. **The promise:** show the tree seed + "This grows as you return — gently, no punishment for slipping." Set the anti-shame expectation explicitly.
4. **First win (pre-account):** complete *one* tiny practice right now (e.g., mark/perform a single dhikr or a 1-line intention). The tree visibly responds. **This is the activation moment — never gate it.**
5. **Reminder setup:** one gentle daily nudge, time defaulted near Maghrib; frame as "a gentle knock, never nagging."
6. **Account (last):** create account to *save* the progress they just made (loss aversion drives completion). Social/email.

**Targets:** onboarding start→finish ≥80%; first-practice completion ≥85% of finishers; first session includes ≥1 completed practice. Instrument every step (§5) to find the drop.

---

## 5. Analytics — stack + event plan (do this FIRST, before onboarding/paywall work)

**Recommended stack (web-first):**
- **PostHog** — product analytics, funnels, retention cohorts, session replay, feature flags, A/B. Generous free tier, self-serve, EU hosting option (privacy-sensitive audience). *Primary.*
- **Stripe** — subscription billing + its own revenue reporting. (RevenueCat only becomes necessary when you add iOS/Capacitor IAP — defer it.)
- Skip Mixpanel/Amplitude (PostHog covers it) and Firebase (native-oriented) until there's a native app.

**Instrument before building features**, so every later change is measured. Event plan (name · key props):

| Event | Props |
|---|---|
| `app_opened` | source, is_returning, days_since_last_open |
| `signup_started` / `signup_completed` | method |
| `onboarding_step_viewed` | step_index, step_name |
| `onboarding_completed` | duration_s, intentions[] |
| `first_practice_completed` | practice_type, pre_account (bool) |
| `practice_completed` | type, branch, time_of_day |
| `day2_returned` (derived) | — |
| `streak_started` / `streak_continued` | length |
| `lapse_occurred` / `return_completed` | gap_days ← **the defining-feature funnel** |
| `weekly_reflection_viewed` / `_completed` | week_index |
| `reminder_sent` / `reminder_opened` | type (daily/friday/ramadan) |
| `paywall_viewed` | trigger, placement |
| `trial_started` / `trial_converted` | plan |
| `purchase_completed` | plan, price, annual(bool) |
| `subscription_cancelled` / `churned` | reason, tenure_days |

**Core funnels to watch from day one:** install→onboarding-complete→first-practice→day-2→day-7→paywall-view→trial→paid. The **lapse→return** funnel is the one that proves the defining feature works.

---

## 6. Retention — mercy systems, not addiction

Design rule: the goal is *long-term worship*, not time-in-app. No dark patterns, no loss-framed manipulation, no artificial urgency on worship.

- **Mercy streak + streak recovery** (§2.1): grace days, forgiven misses, warm return. The anti-shame core.
- **Intelligent reminders:** one gentle daily nudge at a user-chosen time (default near Maghrib); escalate *down*, not up, after misses ("still here whenever you're ready"), never guilt-trip. Cap frequency hard.
- **Friday (Jumu'ah) moment:** a special, warm weekly touch (a dua, a reflection) — culturally resonant, high open-rate, non-manipulative.
- **Ramadan mode:** seasonal transformation (suhoor/iftar anchors, taraweeh, Qur'an goal, Laylat al-Qadr). This is the **single biggest retention + acquisition event of the year** for Muslim apps — plan the calendar around it.
- **Weekly reflection** ("Your week with Allah"): private, gentle, numbers-light summary + one intention for next week. Retention + the premium hook.
- **Milestone celebrations:** honor *consistency and return*, not leaderboard rank — e.g., "40 days of returning to Fajr." Tie to the tree growing.
- **Adaptive goals:** if someone keeps missing, the app *lowers* the bar ("start with one"), reflecting "the most beloved deeds are the most consistent, even if small." The opposite of escalating demands.
- **Personalized recommendations:** fixed, scholar-reviewed suggestions mapped to their chosen intentions — not model-generated.

---

## 7. Monetization — sustainable subscriptions

**Tiers:**
- **Free (generous):** daily practice, the tree, mercy streak/return, basic reminders, 1 weekly reflection. The core emotional loop is free — this drives word-of-mouth and is ethically right (don't paywall someone's relationship with Allah).
- **Premium (~$6.99/mo or $39.99/yr):** full reflection history + insights, Ramadan mode, all practices/custom practices, deeper weekly reflection, advanced reminders, themes. Anchor on **annual** (better LTV, matches an annual spiritual rhythm).
- **Family plan (later, ~$79.99/yr):** post-$2k; strong for this audience (households), but needs multi-user — defer.
- **Lifetime (~$99, limited-time launch only):** use sparingly as early cash + founder goodwill; it caps LTV, so cap availability.

**Pricing rationale:** $6.99 sits below Muslim Pro premium and in Finch/Headspace territory; annual at $39.99 is an easy "less than a coffee a month" story. Test $4.99 vs $6.99 via PostHog once volume allows.

**Free trial:** 7-day free trial on the annual plan (trial→annual converts best).

**Paywall timing — the rule you named: never interrupt the first meaningful success.**
- **Never** at onboarding or before/at first practice.
- **Best moment:** at the *first weekly reflection* or the *first "Return"* moment — i.e., after the user has felt the product's unique value for ~a week. Soft-gate the *deeper* reflection/history there.
- Secondary placements: Ramadan-mode unlock, reflection-history depth, custom practices.
- Always a visible, non-dark-pattern "maybe later." One paywall view event per trigger (§5).

---

## 8. Growth

### 8.1 ASO — **DEFERRED until you ship native/Capacitor (post-$2k).** 
When you do: title = "DeedTracker: Islamic Habits" (brand + top keyword); subtitle leads with the emotional benefit ("Return to your deen, gently"); keyword field: islamic, muslim, prayer, salah, quran, dhikr, habit, ramadan, deen, iman, tasbih; screenshots lead with the *emotional promise and the tree*, not feature lists; preview video shows The Return moment; localize Arabic, Urdu, Indonesian, Malay, Turkish, French early (huge non-English Muslim markets); reviews: prompt only after a *positive* moment (a completed weekly reflection), never after a lapse.

### 8.2 Paid acquisition (Apple Search Ads) — **DEFERRED and largely UNNECESSARY for $2k MRR.**
Honest call: at $2k MRR, paid acquisition is premature — you lack the conversion data to bid profitably and the target is reachable organically. When you later turn it on (post-$2k, native app live): start with **branded** keywords (cheap, defensive), then **competitor** keywords (muslim pro, pillars, finch, habitica), then a small **discovery** campaign. Budget $20–30/day to learn, scale only on a proven payback <6 months and trial→paid >25%. Do not scale on installs — scale on *trial-started CAC vs. annual LTV*.

### 8.3 Organic — **THE $2k engine.** Lead here.
The Muslim creator ecosystem on TikTok/IG/YouTube Shorts is enormous and under-monetized, and your defining feature (*mercy after lapsing*) is inherently emotional and shareable.
- **TikTok / IG Reels / YT Shorts:** short, emotional, text-over-ambient-nasheed format. Core viral angle: **"the app that doesn't shame you when you slip."** Formats: the Return moment on screen; "POV: you missed Fajr for 2 weeks and your app said *this*"; tree-growth time-lapses; Ramadan countdowns; relatable "spiritual guilt" hooks that resolve into mercy. Adapt trends by matching *format and audio*, never copying another creator's script.
- **Reddit:** r/islam, r/Muslim, r/MuslimLounge — *do not spam.* Show up as a builder asking for feedback; the mercy-framing resonates and the mod cultures reward authenticity.
- **X:** build-in-public + short reflections; partner with Muslim productivity/deen accounts.
- **Creator seeding:** micro-influencer Muslim lifestyle/deen accounts (10k–100k) — gift lifetime access for honest content. Far cheaper CAC than ASA at this stage.
- **Ramadan is the Super Bowl:** concentrate a launch/push on the ~6 weeks before and during Ramadan. Plan the content calendar backward from it.

---

## 9. Product metrics

**North Star Metric:** **Weekly Returning Souls** — users who complete ≥1 meaningful practice on **≥3 distinct days in the last 7**. It captures real habit + value (not vanity installs, not addiction-time), and ties directly to both retention and the mission.

**KPI targets (web beachhead; deliberately realistic, not vanity):**

| Metric | Target |
|---|---|
| Onboarding completion | 80–90% |
| First-practice completion (of finishers) | ≥85% |
| Day-1 retention | ≥40% |
| Day-7 retention | ≥20% |
| Day-30 retention | ≥10–12% (strong for faith/habit) |
| Lapse→Return completion | ≥35% (defining-feature health) |
| Free→trial start | 6–10% of WAU |
| Trial→paid | ≥25% |
| Overall active→paid conversion | 3–5% |
| Monthly churn | <8% |
| Avg "return consistency" (days/wk active) | ≥3 |
| LTV (annual mix) | ≥$30 |
| CAC (organic-led) | <$5 (blended) |

$2k MRR falls out of: ~200–300 subscribers, from ~4,000–7,000 engaged users at 3–5% conversion — achievable with organic + Ramadan, no paid spend required.

---

## 10. Phased roadmap

Effort in dev-days (solo/small team). Impact = effect on the $2k path.

### Phase 1 — Fix UX blockers to retention *(impact: critical · ~8–12d)*
- Mercy streak model + **The Return** screen *(this is the product; do it first)*.
- Remove riyā' surfaces (leaderboard default-off, worship feed off/private).
- Collapse dashboard to one daily focus; de-number worship.
- Reactive tree v1.
- Accessibility/contrast pass.

### Phase 2 — Analytics *(impact: high · ~3–4d)*
- PostHog install + full event plan (§5) + core funnels + session replay. **Before** onboarding/paywall changes so everything after is measured.

### Phase 3 — Onboarding *(impact: critical · ~5–7d)*
- New 6-screen flow (§4), pre-account first win, loss-aversion account step. Instrument each step; A/B the hook.

### Phase 4 — Subscriptions *(impact: critical · ~5–7d)*
- Stripe Checkout + customer portal; Free/Premium gating; 7-day trial on annual; paywall at the first-reflection/return moment (§7). (RevenueCat only if/when iOS.)

### Phase 5 — Retention systems *(impact: high · ~6–9d)*
- Weekly reflection ("Your week with Allah"), Friday moment, gentle reminders (web push + email), adaptive goals, milestone celebrations. **Ramadan mode** scheduled to land ≥3 weeks pre-Ramadan.

### Phase 6 — Launch prep *(impact: high · ~4–6d)*
- PWA polish (installable, offline-tolerant), SEO landing pages (the honest, mercy-framed landing — already de-faked this session), legal/privacy, review-prompt-after-positive-moment, content pipeline ready. *(Native/Capacitor + App Store is a separate, later track — not required for $2k.)*

### Phase 7 — Paid ads *(impact: low for $2k · DEFER)*
- Only after organic proves trial→paid ≥25% and a native app exists. Then §8.2.

### Phase 8 — Scale profitable channels *(impact: med · ongoing)*
- Double down on whichever organic format drives the cheapest trial-start CAC; seed creators; build the Ramadan engine annually. Scale only on LTV:CAC ≥3 and payback <6mo.

**Critical path to $2k:** Phases 1→2→3→4→5, with the organic content engine (§8.3) running in parallel from Phase 1, aimed at a Ramadan push.

---

## 11. Code review — current state

Much of the "fake feature" cleanup is **already done this session** (don't re-flag): privacy toggles, energy system, notification toggles + badge, fictional pricing page removed; landing stats/testimonials removed; CTAs routed to auth; delete-account shipped; password-update guard added; RLS/column-grants/SEC-61 verified.

**Remaining / new work implied by the re-founding:**
- **Riyā' surfaces still live:** worship **leaderboard**, **community feed + likes** (`post_likes`, `getFeed`, feed broadcasts). Gate/remove per §2.2 — this is now a *product-correctness* issue, not just cleanup.
- **XP/coins framing** still foregrounded (`complete_deed`, dashboard, navbar pills). De-emphasize per §2.5 (keep columns; change presentation).
- **Harsh streak logic** in `complete_deed` (full reset) — replace with mercy model (§2.1); add `streak_freezes_remaining`, `last_return_at`.
- **Static tree** — make reactive (§2.4).
- **No analytics** — none wired (Phase 2).
- **No billing** — none wired (Phase 4).
- **Web-only** — no native/PWA-installable polish yet (Phase 6).
- **Inert plumbing retained:** `preferences` column + `updatePreferences`, energy columns + `restore_energy()`, challenge RPCs — all intentionally dormant; wire or drop as features land. No action needed now.
- **Accessibility:** dark-palette contrast needs an AA audit (§3).
- **Dead/duplicated UI:** consolidate inline styles into a token system + single button component during Phase 1.

No known security or performance regressions outstanding from this session's work; re-run `get_advisors` after the Phase 1 schema changes.

---

## 12. The $2k model + the single biggest risk

**The model (one honest scenario):** 5,000 engaged users (organic + one Ramadan push) × 4% paid = 200 subs. 200 × ~$10 blended monthly-equivalent ≈ **$2k MRR.** No paid acquisition required. The levers that move it most: onboarding completion (gets users in), Day-7 retention + the Return funnel (keeps them to the paywall), and trial→paid (converts). Nail those three before spending a dollar on ads.

**The single biggest risk:** that the team rebuilds growth machinery (ASA, native, family plans, elaborate gamification) *before* proving the one thing everything depends on — **that the mercy/return loop actually produces daily return in strangers.** Everything in this blueprint is downstream of that. So the first real milestone isn't $2k MRR; it's a cohort of ~50 real users where Day-7 retention clears 20% and the lapse→return funnel clears 35%. If that holds, $2k is an execution problem. If it doesn't, no amount of ASO or paid spend will save it — and we revisit the strategic alternatives (knowledge/learning, family, giving) from the earlier audit.

---

*Build order in one line: fix the emotional architecture (Return + mercy + de-riyā') → measure it → fix onboarding → wire payments → layer retention → grow organically into Ramadan. Paid ads and the App Store come after $2k, not before.*
