# 02 · Build spec (Insight Central)

Status: DRAFT, 7 Dec 2026. Nothing here has been run. All SQL is illustrative DDL for review, not a migration.

Supabase project: `wgrephgnrldsyipbvjco`. New objects go in a new schema `kw` so nothing collides with existing tables and the whole build can be dropped cleanly.

## 1. Reuse map: council name → what exists

| Council object | Existing object | Decision |
|---|---|---|
| `dim_account` | `accounts_master` (29 rows) | New `kw.dim_account` as a crosswalk on top. Names differ across SQP, Ads and stock tables. |
| `sqp_weekly` | `ba_search_query_performance` (about 200k rows, WEEK and MONTH, ASIN grain) | New `kw.sqp_weekly_snap` (append-only) fed from the same loader; `kw.sqp_weekly` is a view of the latest snapshot. |
| `ads_search_term_daily_snap` | `amazon_api_search_terms_performance` (about 3.1M rows, weekly windows, overwritten on its key) | New append-only table at daily grain. Existing table stays as is for the dashboard. |
| `ads_adgroup_asin_map` | derivable from `amazon_api_advertised_product_performance` | New table, rebuilt weekly. |
| `calendar_events` | `ads_events` (per profile, with dates and deal ASINs) | New `kw.calendar_events`; seed from `ads_events`, add retail and market-wide events. |
| `asin_economics_monthly` | `fin_seller_economics` (has fees, `cogs`, net proceeds) | New table derived monthly. COGS coverage to be checked per client. |
| `asin_status_weekly` | `fba_inventory_data`, `stockout_events`, `pw_buybox` | New table. Buy Box coverage outside existing watches is a gap (see `04`). |
| `term_theme_map` | `vw_keyword_themes` (materialised, about 10k rows) | New table; review whether the existing view's logic can seed it. |
| `js_rank_snapshot` | `jungle_scout_keyword_rank_history` (has `organic_rank` column) | Reuse, with `flag_id` and `purpose` added through the ledger. |
| `js_request_ledger` | `jungle_scout_api_usage`, `js_api_budget`, `vw_js_api_usage_cycle` | Extend, do not duplicate. Add per-client cap and turn the hard stop on. |
| `chess_moves` | `ppc_moves` (about 29k rows) | Extend with `flag_id`, `control_ref`, `settle_date`; add content levers. No second ledger. |
| `content_change_log` | none found | New. |
| `flags_weekly` | none found | New. |

## 2. Dimension tables

```sql
create schema kw;

create table kw.dim_account (
  account_key         text primary key,           -- stable slug, e.g. 'ooble_uk'
  accounts_master_id  uuid references public.accounts_master(id),
  sqp_account_name    text,                       -- as in ba_search_query_performance
  selling_partner_id  text,
  profile_id          bigint,                     -- Ads profile
  stock_account_name  text,                       -- merchant token + country form
  marketplace_id      text not null,
  account_type        text not null check (account_type in ('seller','vendor')),
  brand_registry      boolean,
  sqp_available       boolean not null default false,
  sqp_source          text check (sqp_source in ('sp_api','vendor_ui_export')),
  vat_rate            numeric not null,           -- 0.20 UK
  required_margin     numeric not null,           -- share of ex-VAT revenue
  js_weekly_cap       int not null default 0,
  in_trial            boolean not null default false
);

create table kw.dim_term (
  term_id        bigint generated always as identity primary key,
  marketplace_id text not null,
  term_norm      text not null,                   -- normalised form, see 2.1
  unique (marketplace_id, term_norm)
);

create table kw.term_alias (                      -- every raw spelling seen, by source
  term_id  bigint references kw.dim_term,
  raw_term text not null,
  source   text not null check (source in ('sqp','ads_sp','ads_sb','js')),
  primary key (raw_term, source, term_id)
);

create table kw.dim_asin (
  account_key  text references kw.dim_account,
  asin         text,
  parent_asin  text,
  is_hero      boolean not null default false,
  decision_asin text not null,                    -- hero or parent used for decisions
  primary key (account_key, asin)
);

create table kw.term_theme_map (
  account_key text references kw.dim_account,
  term_id     bigint references kw.dim_term,
  theme       text not null,
  is_branded  boolean not null,
  tier        char(1) check (tier in ('A','B','C')),  -- null = tail
  tier_since  date,
  exit_watch_since date,                          -- 8-week exit clock
  primary key (account_key, term_id)
);

create table kw.calendar_events (
  event_id     bigint generated always as identity primary key,
  account_key  text,                              -- null = market-wide
  marketplace_id text,
  event_type   text not null,                     -- prime_day, bfcm, christmas, january, deal, stockout, price_change, listing_change
  starts       date not null,
  ends         date not null,
  asins        text[],                            -- null = whole account
  source       text not null
);
```

### 2.1 Term normalisation

Lower-case, trim, collapse internal whitespace, strip leading and trailing punctuation. No stemming, no reordering of words. Every raw spelling is kept in `kw.term_alias`. Test case: SQP and Ads spellings that differ only by case or double spaces must resolve to one `term_id`; spellings that differ by word order must not.

## 3. Fact tables

```sql
-- Every SQP pull is kept. Latest per key is the working value; history measures restatement.
create table kw.sqp_weekly_snap (
  account_key text, marketplace_id text, week_start date, week_end date,
  asin text, term_id bigint,
  search_query_volume bigint,
  impressions_total bigint, impressions_brand bigint, impressions_brand_share numeric,
  clicks_total bigint,      clicks_brand bigint,      clicks_brand_share numeric,
  cart_adds_total bigint,   cart_adds_brand_share numeric,
  purchases_total bigint,   purchases_brand_share numeric,   -- share is 0–100
  brand_purchases_est numeric generated always as
     (purchases_total * purchases_brand_share / 100.0) stored,
  source text not null,                 -- 'sp_api' | 'vendor_ui_export'
  pulled_at timestamptz not null,
  primary key (account_key, marketplace_id, week_start, asin, term_id, pulled_at)
);

-- Append-only. One row per pull of one day. Never updated.
create table kw.ads_search_term_daily_snap (
  profile_id bigint, ad_product text check (ad_product in ('SP','SB')),
  report_date date, campaign_id bigint, ad_group_id bigint,
  keyword_id bigint, match_type text, targeting text, term_id bigint,
  impressions int, clicks int, cost numeric,
  orders int, sales numeric, attribution_days int not null,   -- 7 SP, 14 SB
  snapshot_at timestamptz not null,
  snapshot_kind text check (snapshot_kind in ('d2','settled','d30','backfill')),
  primary key (profile_id, ad_product, report_date, ad_group_id, keyword_id, term_id, snapshot_at)
);

create table kw.ads_adgroup_asin_map (            -- search term report has no ASIN
  profile_id bigint, ad_group_id bigint, week_start date,
  asin text, click_share numeric not null,        -- from advertised product report
  n_asins int not null,                           -- >1 means the allocation is an estimate
  primary key (profile_id, ad_group_id, week_start, asin)
);

create table kw.asin_economics_monthly (
  account_key text, marketplace_id text, asin text, month date,
  aov_ex_vat numeric, cm numeric,                 -- contribution margin before ads, share of ex-VAT revenue
  cogs_per_unit numeric, fees_per_unit numeric,
  cogs_source text,                               -- null means unknown, not zero
  primary key (account_key, marketplace_id, asin, month)
);

create table kw.asin_status_weekly (
  account_key text, marketplace_id text, asin text, week_start date,
  days_in_stock int, buy_box_pct numeric, price_median numeric, price_change_pct numeric,
  review_count int, rating numeric, delivery_promise_days numeric,
  each_source text[],                             -- lineage per field group
  primary key (account_key, marketplace_id, asin, week_start)
);

create table kw.content_change_log (
  change_id bigint generated always as identity primary key,
  account_key text, asin text, changed_at date,
  field text check (field in ('title','main_image','images','bullets','description','aplus','price','coupon','backend')),
  before_ref text, after_ref text, move_id bigint -- links to ppc_moves.id
);

create table kw.flags_weekly (
  flag_id bigint generated always as identity primary key,
  account_key text, marketplace_id text, week_start date,
  term_id bigint, theme text, decision_asin text, tier char(1),
  gate text not null,         -- data_artefact | ops | demand | visibility | ctr | reviews_competitors | placement | content | cpc_over_target
  route text not null,        -- who acts: data | ops | ads | content
  evidence jsonb not null,    -- every number behind the flag, with source and snapshot
  prob numeric, gbp_at_risk numeric, rank int,
  provisional boolean not null,   -- true while Ads week is unsettled
  status text not null default 'open'
     check (status in ('open','actioned','no_move_logged','invalid_on_settle','expired')),
  martin_pick boolean,        -- shadow phase comparison
  move_id bigint,             -- ppc_moves.id once actioned
  created_at timestamptz default now()
);
```

### 3.1 Extensions to existing tables (for approval, not applied)

```sql
alter table public.ppc_moves
  add column flag_id bigint, add column control_ref jsonb, add column settle_date date;
-- lever gains: 'content', 'price', 'main_image'; entity_type gains 'asin'

alter table public.jungle_scout_api_usage
  add column account_key text, add column purpose text, add column flag_id bigint,
  add column requests int;
-- js_api_budget: set hard_stop = true; per-client weekly cap read from kw.dim_account.js_weekly_cap
```

## 4. Settlement and revisions

- **Settle date** for an Ads day = report date + attribution window + 5 days. SP is 7 days, so day + 12. SB is 14 days, so day + 19.
- **Snapshots** of each day: `d2` (two days after), `settled` (on the settle date), `d30` (final). All kept.
- **A week is settled** when its last day is settled. On a Wednesday refresh, the latest settled SP week is the one that ended two Saturdays earlier. The most recent week is shown as provisional only.
- **Restatement measure**, per client per week: `(settled − d2) ÷ d2` for clicks, orders and sales. The buffer of 5 days is reset once 6 weeks of this are observed: smallest buffer where 95% of weeks restate by under 2% afterwards.
- **SQP**: every pull is a snapshot. Each week is re-pulled at +7 and +30 days to see whether Amazon restates it. If it never does, the re-pulls stop.
- **Flags** created on a provisional Ads week carry `provisional = true` and are re-checked on settlement; those that no longer pass become `invalid_on_settle`. This feeds the "≥60% still valid once settled" pass criterion.

## 5. Materialised views (refreshed Wednesday, in this order)

| View | Grain | Logic |
|---|---|---|
| `kw.mv_ads_term_week` | profile × term × ad group × week | Latest snapshot per day, summed to Sunday–Saturday weeks. Carries `is_settled`. |
| `kw.mv_term_asin_week` | account × term × decision ASIN × week | SQP child rows rolled to the decision ASIN, left-joined to Ads allocated through `ads_adgroup_asin_map`. Carries `has_sqp`, `has_ads`, `ads_alloc_is_estimate`. Missing stays null. |
| `kw.mv_theme_week` | account × theme × decision ASIN × week | Pool of all terms in the theme, including tail terms. |
| `kw.mv_baselines` | account × term (or theme) × decision ASIN | 13 most recent settled weeks with no overlapping `calendar_events` row. Holds baseline CVR, CTR, relative indices, clicks and the shrinkage prior. Fewer than 8 qualifying weeks → `baseline_ok = false`. |
| `kw.mv_cvr_change` | account × term × decision ASIN × week | Shrunk current rate, posterior probability, expected baseline purchases, relative index change. |
| `kw.mv_economics` | account × term × decision ASIN | Paid CVR (shrunk), AOV ex VAT, CM, break-even and target CPC, actual CPC. |
| `kw.mv_opportunity` | account × term × decision ASIN × week | £ at risk or £ available per row, with the gate that produced it. |

Plain views: `kw.v_weekly_flags` (top 10 open flags per client), `kw.v_chess_scorecard` (moves by reply, share judged on settled data with a control), `kw.v_js_budget` (requests used against weekly and monthly caps, by client and purpose).

### 5.1 Relative indices

```
click_share       = clicks_brand ÷ clicks_total
impression_share  = impressions_brand ÷ impressions_total
purchase_share    = brand_purchases_est ÷ purchases_total
rel_ctr_index     = click_share ÷ impression_share
rel_cvr_index     = purchase_share ÷ click_share
```

Both are market-relative, so a market-wide swing (Christmas, a competitor's deal ending) moves numerator and denominator together. A denominator of zero gives null, never zero.

## 6. Statistics

**Funnel flags use SQP counts** (brand clicks, estimated brand purchases) at term × decision ASIN. **The CPC rule uses Ads counts only.** The two are never mixed in one rate.

**Prior.** For each theme × decision ASIN, over the baseline weeks:

```
m  = pooled purchases ÷ pooled clicks
v  = between-term variance of term CVRs, click-weighted, minus mean binomial variance
k  = m(1−m)/v − 1, clamped to [20, 50]; default 30 if fewer than 5 terms or v ≤ 0
a0 = k·m      b0 = k·(1−m)
```

**Posterior for a term this week:** `Beta(a0 + purchases, b0 + clicks − purchases)`. Shrunk rate = `(purchases + k·m) ÷ (clicks + k)`.

**CVR flag rule**, on brand clicks in the week (or the trailing 2 weeks for 30–99):

| Brand clicks | Rule |
|---|---|
| < 30 | No term-level flag. Pool into the theme and test the theme by the same rule. Ops blockers can still flag. |
| 30–99 | P(CVR < baseline × 0.7) ≥ 0.95 |
| ≥ 100 | P(CVR < baseline × 0.8) ≥ 0.90 |

Plus, in every band: expected baseline purchases (`clicks × baseline CVR`) ≥ 5.

**CTR flag rule:** ≥ 500 brand impressions and `rel_ctr_index` down ≥ 20% on baseline.

**Content routing:** only if `rel_cvr_index` is down ≥ 15% on baseline and every earlier gate is clear.

**Where the probability is computed.** Postgres has no beta CDF. The Wednesday job computes it in code (regularised incomplete beta) and writes `prob` to `flags_weekly`; a SQL function is the alternative. Either way it ships with the fixed test vectors in section 10.

**Estimated purchases are not integers.** `brand_purchases_est` is rounded to the nearest whole number for the posterior and the unrounded value is kept in `evidence`.

**CUSUM** on Tier A only, switched on after the shadow phase. Not specified further until shadow data exists.

## 7. Flag rule: gates and routing

All gates are computed for every Tier A, B and C term and every theme. A row is routed to the **first** gate that fires in this order; later gates are recorded in `evidence` but do not create a second flag.

| Order | Gate | Fires when | Route |
|---|---|---|---|
| 1 | Data artefact | SQP week missing or row count off by >30% on the 4-week median; ASIN missing from SQP; Ads week unsettled with no d2 snapshot; multi-ASIN ad group allocation above 50% of clicks | data |
| 2 | Ops | `days_in_stock` < 7; Buy Box < 90%; price up ≥ 5% on baseline median; delivery promise worse by ≥ 2 days | ops |
| 3 | Demand | `search_query_volume` down ≥ 25% on baseline while `impression_share` is steady (±10%) | none: logged as market, not flagged |
| 4 | Visibility | `impression_share` down ≥ 20% on baseline. Bid-up is proposed only if a paid gap is shown: Ads impressions down, or CPC below target with lost paid rank | ads |
| 5 | CTR | CTR rule in section 6 | content (main image, title, price) |
| 6 | Reviews and competitors | Rating down ≥ 0.2 or review count overtaken; a Share of Voice pull is allowed here, within the ration | content or ads |
| 7 | Placement | Ads CVR differs by placement and the mix has shifted ≥ 15 points towards the weaker one | ads |
| 8 | Content | CVR rule fires and `rel_cvr_index` down ≥ 15% | content |
| — | CPC over target | Settled actual CPC > `target_cpc` with ≥ 30 Ads clicks; above `break_even_cpc` is ranked first | ads |

The thresholds in gates 1, 2, 3, 4, 6 and 7 are my starting values, not the council's. They are for review and are tuned in shadow.

**£ at risk** (weekly, used only for ranking):

- CVR and content: `clicks × (baseline CVR − shrunk CVR) × aov_ex_vat × cm`
- CTR and visibility: `lost clicks × baseline CVR × aov_ex_vat × cm`
- CPC over target: `ads clicks × (actual CPC − target CPC)`
- Ops: `baseline weekly purchases × share of week affected × aov_ex_vat × cm`

**Ranking and cap.** Rank by £ at risk within client, keep at most 10. Ties broken by tier (A, C, B) then probability.

**Every flag ends in the ledger.** Monday chess either logs a move with `flag_id`, or sets the flag to `no_move_logged` with a reason.

## 8. Watchlist tiers

- **Tier A:** terms in the set covering 80% of `brand_purchases_est` over the last 13 weeks, plus any term with ≥ 100 brand clicks in the last 4 weeks.
- **Tier B (growth):** non-branded, `search_query_volume` in the client's top quartile, `impression_share` < 5%, relevant by theme. Capped at 20 per client.
- **Tier C (brand defence):** `is_branded = true` with any volume.
- **Re-tier monthly.** A term leaves its tier only after 8 consecutive weeks outside the entry rule.
- **Tail:** everything else, seen only through its theme. Monthly sweep: negate candidates (three or more clicks-without-order weeks across at least three separate weeks and spend above one AOV of margin) and harvest candidates (two or more orders, not yet an exact keyword).

## 9. Jungle Scout ration, ledger and cap

| Use | When | Limit |
|---|---|---|
| Keywords-by-ASIN, hero ASINs | Weekly | Hero ASINs only |
| Share of Voice | Only on a flag at gate 6 | ≤ 20 a week across all clients |
| Discovery | Monthly | Within the monthly cap |
| Trial client | All uses | ≤ 60 requests over the trial |

- Every call is written to `jungle_scout_api_usage` **before** it is sent, with `account_key`, `purpose`, `flag_id` and `requests`.
- The cap is checked in code before sending: client weekly cap, the Share of Voice weekly cap, and the monthly cap in `js_api_budget`. Over any cap → the call is refused and logged as blocked.
- `js_api_budget.hard_stop` is set to true (today it is false, so the cap only warns).
- `kw.v_js_budget` shows used against cap by client, purpose and week.

## 10. Test cases

**Lineage and joins**
1. Every row in `mv_term_asin_week` traces to a snapshot row with `source` and `pulled_at` or `snapshot_at`.
2. Sum of SQP brand clicks in `mv_term_asin_week` equals the sum in `sqp_weekly` for the same client and week (no fan-out, no loss).
3. Sum of Ads clicks in `mv_ads_term_week` equals the latest-snapshot sum in the raw table.
4. Ad group → ASIN shares sum to 1 per ad group per week.
5. One raw term maps to exactly one `term_id` per marketplace.
6. A week with SQP but no Ads row has Ads fields null, not zero, and the reverse.
7. Foundation gate: ≥ 90% of SQP brand clicks join to a term with Ads history, or carry an explained reason (organic-only, not advertised, ASIN not in any ad group).

**Settlement**
8. A day pulled three times has three rows; the working view returns the latest.
9. A week is `is_settled` only when its last day's settle date has passed.
10. A provisional flag whose settled figures no longer pass is set to `invalid_on_settle`.

**Statistics** (fixed vectors, computed independently before build)
11. k clamps: v very small → 50; v very large → 20; fewer than 5 terms → 30.
12. Band edges: 29, 30, 99 and 100 clicks pick the right rule.
13. Expected baseline purchases 4.9 → no flag; 5.0 → eligible.
14. Zero clicks → no rate, no flag, no divide-by-zero.
15. Beta CDF matches a reference implementation to 4 decimal places on at least 10 vectors.

**Flag routing**
16. A term failing both ops and content gates produces one flag, at ops.
17. Demand gate alone produces no flag.
18. Low impression share with no paid gap produces no bid-up proposal.
19. More than 10 qualifying rows → exactly 10 flags, highest £ at risk.
20. Branded term: `h` is 0 whatever the theme setting.

**Economics**
21. `target_cpc` ≤ `break_even_cpc` always; `required_margin` ≥ `cm` → target is 0 and the term is flagged, not bid negative.
22. Missing COGS → `cm` null → no CPC flag, and a data flag is raised instead.
23. Vendor account uses wholesale AOV and margin.

**Jungle Scout**
24. A call over the cap is refused and logged as blocked, and no request leaves.
25. A call with no ledger row cannot be sent.

## 11. Client view: both options

Clients never see raw flags, probabilities or ACoS headlines in either.

**Option 1: monthly one-pager**
- Contribution after ads this month against last month and the same month last year.
- TACoS against the agreed ceiling.
- Share by theme: impression, click and purchase share for the top five themes.
- Moves made and their verdicts (worked, tweak, no effect, hurt), in plain words.
- Next month's probes, at most three.

**Option 2: weekly Friday memo plus monthly call**
- Friday memo, about 150 words: what was flagged this week in plain words, what was changed on Monday, what is waiting on the client (stock, price, images).
- Monthly call: the one-pager above, walked through.

Trade-off: option 2 costs roughly 15 minutes per client per week on top of triage and shows unsettled work; option 1 is cheaper and only reports settled verdicts, but clients hear nothing for four weeks.

## 12. Build phases

| Phase | Content | Done when |
|---|---|---|
| 1 | Lineage: crosswalk, where each loader lives, vendor SQP row trace | Every existing fact has a named source and loader |
| 2 | Canonical facts: `kw` dimensions, snapshot tables, daily Ads grain | Tests 1–7 pass for the trial client |
| 3 | Settlement and revisions | Tests 8–10 pass; restatement measured |
| 4 | Economics and statistics | Tests 11–15, 21–23 pass |
| 5 | Flags, chess link, client output | Tests 16–20 pass; first shadow flags |
| 6 | Jungle Scout automation | Tests 24–25 pass |
| 7 | Vendor and non-Brand Registry | Per-account Vendor Central check complete |
| 8 | Ads ingestion moved to the replacement for Reporting API v3 | Before 30 June 2027 |
