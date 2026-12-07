# 04 · Assumptions and build-time checks

Status: DRAFT, 7 Dec 2026.

## 1. What I verified today (read-only)

| Fact | Finding |
|---|---|
| SQP in Insight Central | About 200k rows, WEEK and MONTH, ASIN grain only. Latest real-client week ends 28 Nov 2026. |
| SQP key | Unique on partner, marketplace, period, grain, ASIN, query. A re-pull overwrites; no history is kept. |
| SP search terms | About 3.1M rows from 28 Dec 2025. For Ooble: 7-day windows, pulled once on the Monday after, not re-pulled. |
| SB search terms | Last row dated 28 Feb 2026. |
| Chess ledger | `ppc_moves`, about 29k rows; levers are bid, placement, budget, negative, harvest, strategy. No content lever yet. |
| Jungle Scout ledger | `jungle_scout_api_usage` and `js_api_budget` exist; cap 1,000 a month, cycle day 8, `hard_stop = false`. |
| Rank history table | `jungle_scout_keyword_rank_history` has an `organic_rank` column. I did not check whether it is populated. |
| Economics | `fin_seller_economics` has fees, a `cogs` column and net proceeds per ASIN. COGS coverage not checked. |
| Events | `ads_events` holds per-profile events with dates and deal ASINs. |
| Ooble | Seller, active, target ACoS 15, 23 SQP weeks, 24 ASINs. |

## 2. Assumptions in the drafts

1. **Loaders live outside this repo.** The SQP loader, the search-term loader and the chess functions are not in `insight-central`. I assume they are in the PPC dispatcher on Martin's machine and can be changed there.
2. **SP attribution is 7 days and SB is 14**, matching the `orders_7d` and `purchases_14d` columns already stored.
3. **Weeks are Sunday to Saturday** for both SQP and Ads, as the stored data shows.
4. **`purchases_brand_share` is a percentage (0–100)**, per the comment in the August 2026 migration.
5. **Ads sales include VAT in the UK**, so AOV ex VAT = AOV ÷ 1.2. Unconfirmed; see check 5.
6. **One click produces at most one order** for the binomial model. Unconfirmed; see check 5.
7. **Contribution margin is before ads** and as a share of ex-VAT revenue, built from `fin_seller_economics` plus client COGS.
8. **`required_margin` is set per client by Martin.** No default is assumed.
9. **Gate thresholds I added** (data artefact, ops, demand, visibility, reviews, placement, the Tier B rule, the negate and harvest rules) are starting values for shadow tuning, not council positions.
10. **Chess rules stay as they are.** Chess treats under 10 clicks as not enough data when judging a move; the 30-click floor here governs whether a flag is raised. They apply at different points and do not conflict.
11. **The Wednesday settled Ads week is two Saturdays back** under the window + 5 days rule. Flags on the latest week are provisional.
12. **Ooble's stock, COGS and chess enrolment are adequate.** Not checked.

## 3. Risks the findings raise

- **SQP covers a small share of ad traffic.** Ooble: about 8,000 SQP brand clicks in three weeks against about 219,000 SP clicks in five. The 90% foundation gate runs from SQP to Ads and should pass; the reverse coverage will be low. Most ad search terms will be managed through themes and the CPC rule, with SQP funnel diagnosis only on the head terms. This matches the council's design but is worth seeing in numbers during foundation.
- **Only 24 Ooble ASINs have SQP.** Whether that is the whole catalogue or a pull limit is unknown.
- **No restatement history exists.** The settlement buffer cannot be calibrated until snapshots have run for about 6 weeks.
- **Black Friday weeks sit inside the candidate evidence.** Tier A counts in a normal month will be lower.
- **SB search terms are nine months stale.** Sponsored Brands terms are outside the trial unless the loader is restarted.

## 4. Build-time checks I cannot verify from here

| # | Check | Why it matters | Who or how |
|---|---|---|---|
| 1 | Vendor SQP in each vendor account's Vendor Central UI | Decides export route or fallback per vendor | Martin, per account |
| 1b | Lineage of any vendor SQP rows already stored | The API is seller-only, so any such rows need a source | Query in phase 1; I did not find vendor accounts in SQP today but did not test exhaustively |
| 2 | Does unified reporting's 24-month history include search terms | If not, Insight Central is the only archive (SP kept 65 days, SB 60) | Amazon Ads documentation and a live test |
| 3 | Replacement for Reporting API v3 (deprecated 30 June 2027) | Phase 8 target | Amazon Ads documentation |
| 3b | Legacy console report pages read-only about 18 Jan 2027, closed 31 Jan 2027 | Console-only history must be downloaded first | Martin, in trial weeks 1–2 |
| 4 | `organic_rank` present in a live Jungle Scout Keywords-by-ASIN response | Rank snapshots depend on it | One logged test call, after approval |
| 4b | Requests charged per page | Sets the real size of the 60-request ration | Same test call |
| 4c | Australia rank tool | Jungle Scout API does not cover Australia | Martin's choice |
| 5a | SQP ASIN-view cap of 100 queries | Bounds SQP coverage per ASIN | SP-API documentation and row counts per ASIN |
| 5b | VAT basis of Ads sales | AOV ex VAT and every target CPC | Compare Ads sales with order data for a sample week |
| 5c | Binary-per-click | Validity of the binomial model | Check for terms with orders > clicks |
| 5d | SQP 24-hour attribution still current | Why SQP CVR is never used for bids | SP-API documentation |
| 6 | Where the SQP and Ads loaders and chess functions live | Phase 1 cannot start without it | Martin |
| 7 | Whether Amazon restates SQP weeks | Decides if SQP re-pulls continue | Snapshots during foundation |
| 8 | Buy Box and delivery-promise feed for seller ASINs | Ops gate needs it; existing Buy Box tables look client-specific | Phase 1 |
| 9 | `vw_keyword_themes` logic | Whether it can seed `term_theme_map` | Phase 1 |

## 5. Decisions needed from Martin

1. Client view: option 1 or option 2 (`02-build-spec.md`, section 11).
2. Trial client: Ooble, subject to the three confirmations.
3. Start date.
4. `required_margin` for the trial client.
5. Approval to extend `ppc_moves` and the Jungle Scout tables instead of creating new ones.
6. Approval to turn the Jungle Scout hard stop on.
