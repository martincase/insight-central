# Handover to Project Passport Master

From the cloud session "Amazon keyword sales tracking strategy", 7 Dec 2026. Martin asked for everything to be passed to the Project Passport Master thread; he sees this work as part of Project Passport.

**Standing constraint from Martin (7 Dec): dry run only.** Do not create tables, run jobs, change bids or budgets, push anything to Amazon or submit anything. He reviews drafts and approves go-live himself.

## 1. Where the drafts are

Repo `martincase/insight-central`, branch `claude/friendly-meitner-ajynnl`, folder `docs/keyword-tracking/` (pushed, no PR). Fetch with `git fetch origin claude/friendly-meitner-ajynnl`.

- `01-updated-plan.md`: the operating model after Model Council review
- `02-build-spec.md`: schemas, views, flag rule, settlement, Jungle Scout ledger and cap, 25 test cases, both client-view options
- `03-trial-plan.md`: 14-week trial on one UK seller client, runbook, scorecard
- `04-assumptions-and-checks.md`: what was verified, assumptions, build-time checks, decisions needed

The council PDF is `Model_Council_Keyword_Sales_Tracking_07Dec2026.pdf` (Martin has it).

## 2. The idea

Martin, 6 Dec: go back to basics and manage every account by search term. If a term's conversion drops, look at the offer and content; if it converts, it is about traffic and what that traffic costs. Output is 5 to 10 ranked flags per client per week that feed Monday chess, not a dashboard to read.

## 3. Model Council verdict

Two rounds; ChatGPT, fresh Claude and Model Council settled; Gemini round 1 only. The spine is right. Settled changes:

- **Unit:** store term × child ASIN × marketplace × week; decide at term × hero/parent ASIN; execute on the term via a search term → keyword map; pool sparse terms into themes.
- **Bid to target, not break-even.** Target CPC = shrunk paid CVR × AOV ex VAT × (CM − required margin). Break-even (CM alone) is the ceiling. CVR is attribution-matched Ads CVR, never SQP CVR. Vendors use wholesale AOV and margin.
- **Halo:** h = 0 by default, always 0 on branded. Only on approved non-branded themes, ring-fenced pot, h up to 0.2–0.3, 8 weeks, with a control; booked as investment.
- **Baseline:** 13 settled non-event weeks, relative CVR index (purchase share ÷ click share), relative CTR index (click share ÷ impression share), event calendar.
- **Statistics:** beta-binomial shrinkage to theme × product, k by method of moments clamped 20–50, default 30.
  - Brand clicks < 30: pool into theme.
  - 30–99: P(CVR < baseline × 0.7) ≥ 0.95.
  - ≥ 100: P(CVR < baseline × 0.8) ≥ 0.90.
  - Expected baseline purchases ≥ 5.
  - CTR layer: ≥ 500 impressions and −20%.
  - Content route only if relative CVR index is down ≥ 15%.
  - No Fisher. CUSUM on Tier A only, after shadow.
  - Rank by £ at risk, max 10 flags per client.
- **Diagnosis order:** data artefact → ops (stock, Buy Box, price, delivery) → demand → visibility → CTR → reviews/competitors → placement → content. SQP impression share is total visibility; bid up only on a shown paid gap.
- **Watchlist:** Tier A = 80% set plus terms with ≥ 100 clicks in 4 weeks; Tier B growth; Tier C brand defence; monthly re-tier, 8-week exit; tail via themes with a monthly negate/harvest sweep.
- **Settlement:** attribution window + 5 days as pilot, reset from observed restatement, final re-pull at about 30 days.
- **Jungle Scout rationed:** weekly Keywords-by-ASIN for hero ASINs, Share of Voice only on flags (≤ 20 a week), monthly discovery, every call logged, hard cap in code, trial client ≤ 60 requests.
- **Cadence:** Tue SQP lands and checks; Wed refresh, flags, triage (30–45 min per client); Thu content tickets; Mon chess with flag_id, control, settle date; monthly re-tier. Content moves go in the chess ledger, one lever per unit.
- **KPI:** contribution after ads. TACoS guardrail. ACoS term-level only.
- **Trial:** 14 weeks, one UK seller client (2 foundation, 4 shadow, 8 live). Pass: ≥ 70% flags actionable, ≥ 60% valid once settled, ≥ 80% moves judged on settled data with a control, triage ≤ 45 min, Jungle Scout within ration, contribution after ads no worse than event-adjusted control, lineage passes, one controlled growth/halo test.
- **Open for Martin:** client view (monthly one-pager vs weekly Friday memo plus monthly call).

## 4. How it ties to Passport

Passport is already the "see" and "group" layers the council plan asks for:

| Council object | Passport object |
|---|---|
| Term × product × market × week fact | `passport_term_week` |
| Theme map | `passport_terms` (english, family, concept) |
| Decision-product map | `passport_products` |
| Search term → keyword map | `passport_keywords` |
| Ad group → product map | built inside `passport_refresh` (80% of spend rule) |

Passport is better than the draft spec in three places:

- **Exact brand purchases and cart adds** from the raw SQP payload (`asinPurchaseCount`), so the council's `brand_purchases_est` workaround is not needed.
- **Brand median click price against market price** per term, which feeds the price check.
- **Cross-country concepts.** A concept that converts in one market with no share in another is a free growth candidate (Tier B), and thin markets can borrow a baseline from the same concept elsewhere.

What Passport lacks and the plan adds:

- Snapshots and settled data. `passport_refresh` deletes and rebuilds, and reads ad search terms from weekly pulls taken before attribution settles.
- Margin, AOV and target CPC.
- Baselines and shrinkage.
- Tiers and a branded flag.
- Weekly flags.
- Event calendar; stock, Buy Box and price status.
- The link into `ppc_moves`.

Suggested shape: one project called Passport with four layers: See (existing), Group (existing plus tiers), Judge (new), Act (chess). New tables as `passport_*` extensions, not the separate `kw` schema in the draft spec.

## 5. Findings from read-only checks on Insight Central (7 Dec)

- `ppc_moves` already is the chess ledger (about 29k rows). Extend it with `flag_id`, `control_ref`, `settle_date` and content levers; do not create `chess_moves`.
- `jungle_scout_api_usage`, `js_api_budget` and `vw_js_api_usage_cycle` already exist. Cap is 1,000 a month with `hard_stop = false`, so it warns but does not block.
- `amazon_api_search_terms_performance`: for Ooble the rows are 7-day windows pulled once on the Monday after the week ends and never re-pulled. No restatement history.
- `amazon_api_sb_search_terms_performance`: last row dated 28 Feb 2026.
- SQP covers a small part of ad traffic: Ooble about 8,000 SQP brand clicks in three weeks against about 219,000 SP clicks in five.
- Account names differ between SQP, `accounts_master` and stock tables; a crosswalk is needed.
- `ba_search_query_performance` is unique on partner, marketplace, period, grain, ASIN, query, so a re-pull overwrites.

## 6. Trial candidate

Ooble UK ("Ooble Home" in `accounts_master`, seller, target ACoS 15). Over the three SQP weeks 8–28 Nov it had 17 terms with ≥ 100 brand clicks and 21 at 30–99; the next best UK sellers had 3 (BBB Drinks, AirCraft Home). Those weeks include Black Friday.

- Not yet checked: stock steadiness, COGS, whether Ooble is in the Monday chess run.
- Ooble is not a Passport brand yet. Suggestion: add it as a third brand and keep the trial single-market, with Lockabox across 14 markets as phase two (Lockabox UK alone had 2 terms ≥ 100 clicks).

## 7. Decisions waiting on Martin

1. Client view option.
2. Trial client.
3. Start date (drafts assume Mon 14 Dec: shadow 28 Dec–24 Jan, live 25 Jan–21 Mar).
4. Required margin for the trial client.
5. Extend `ppc_moves` and the Jungle Scout tables instead of new ones.
6. Turn the Jungle Scout hard stop on.
7. Whether to rework the four drafts as Project Passport extensions.

## 8. Build-time checks not yet verified

- Vendor SQP in each Vendor Central UI.
- Whether unified reporting's 24-month history includes search terms (SP kept 65 days, SB 60).
- Replacement for Reporting API v3 (deprecated 30 June 2027; legacy console pages read-only about 18 Jan 2027, closed 31 Jan 2027).
- `organic_rank` in a live Jungle Scout Keywords-by-ASIN response, and requests per page.
- An Australia rank tool.
- SQP ASIN-view cap of 100 queries.
- VAT basis of Ads sales.
- Binary-per-click.
- Whether Amazon restates SQP weeks.
- A Buy Box and delivery-promise feed for seller ASINs.

Several gate thresholds in `02-build-spec.md` (ops, demand, visibility, reviews, placement, Tier B rule, negate/harvest rule) are starting values from this session, not council positions.
