# 01 · Updated plan: search-term operating model

Status: DRAFT for Martin's review, 7 Dec 2026. Dry run only. Nothing in this folder has been executed: no tables created, no jobs run, no bids, budgets or Amazon pushes.

Source: Model Council findings of 7 Dec 2026 (two rounds; ChatGPT, fresh Claude chat and Model Council settled; Gemini round 1 only).

## 1. What stands from the original proposal

- The search term × product is the unit of diagnosis.
- Output is exception-only: 5 to 10 ranked flags per client per week.
- Flags feed the Monday chess run; nothing is acted on outside the ledger.

## 2. What changed

| # | Original | Now |
|---|---|---|
| 1 | Search term × product | Store at term × child ASIN × marketplace × week. Decide at term × hero or parent ASIN. Execute ads on the term through a search term → keyword/target map. Sparse terms pool into themes. |
| 2 | Buy all traffic below break-even | Bid to target CPC. Break-even is the ceiling only. |
| 3 | CVR × order value × margin | Target CPC = shrunk paid CVR × AOV ex VAT × (CM − required margin). Break-even CPC = the same with CM alone. CVR is always the attribution-matched Ads CVR, never SQP. Vendors use wholesale AOV and margin. |
| 4 | Halo left open | h = 0 by default and always 0 on branded terms. Halo only on approved non-branded themes from a ring-fenced pot, h ≤ 0.2–0.3, 8 weeks, with a control and a payback review. Booked as investment. |
| 5 | Own trailing 8-week CTR and CVR | 13 settled non-event weeks, relative CVR index (purchase share ÷ click share), relative CTR index (click share ÷ impression share), and an event calendar. |
| 6 | "100+ clicks to judge" | Beta-binomial shrinkage to theme × product with click bands (<30 pool; 30–99; ≥100). No Fisher test. CUSUM on Tier A only, after shadow. |
| 7 | Four-row diagnosis table | Gates in parallel, routed in order: data artefact → ops → demand → visibility → CTR → reviews and competitors → placement → content. |
| 8 | 80% watchlist | Tier A (80% set plus ≥100 clicks in 4 weeks), Tier B growth, Tier C brand defence. Monthly re-tier, 8-week exit. Tail through themes with a monthly negate and harvest sweep. |
| 9 | "Brand sales" | `brand_purchases_est`, an estimated count, never revenue. Source lineage on every fact, missing never coerced to zero, join-cardinality tests. |
| 10 | No Jungle Scout needed | Rationed: weekly Keywords-by-ASIN for hero ASINs, Share of Voice only on flags (≤20 a week), monthly discovery, every call in a ledger, hard cap in code, trial client ≤60 requests. |
| 11 | Seller accounts only | SQP API is seller-only. Trace any vendor SQP rows, check each vendor account's Vendor Central, export where present, fallback recipe otherwise. Non-Brand Registry clients run on Ads plus Jungle Scout. |
| 12 | "Settled data" undefined | Attribution window + 5 days as the pilot value, reset from observed restatement, final re-pull at about 30 days. |
| 13 | Content outside chess | Content moves in the same ledger, one lever per unit at a time. |
| 14 | Low SQP impression share → bid up | SQP share is total visibility. Bid up only once a paid gap is shown. |
| 15 | ACoS-led | Contribution after ads is the main KPI. TACoS is a guardrail. ACoS at term level only. |

## 3. The decision rule

```
break_even_cpc = paid_cvr_shrunk × aov_ex_vat × cm
target_cpc     = paid_cvr_shrunk × aov_ex_vat × (cm − required_margin) × (1 + h)
```

- `paid_cvr_shrunk`: Ads orders ÷ Ads clicks over the baseline window, shrunk to the theme × product rate.
- `cm`: contribution margin before ads, as a share of ex-VAT revenue.
- `h`: 0 unless the theme is in an approved halo test.
- A bid is never raised above `target_cpc`, and never held above `break_even_cpc`.

## 4. Weekly cadence

| Day | Work |
|---|---|
| Tue | SQP lands. Row-count and missing-ASIN checks. |
| Wed | Refresh views, generate flags, triage (30–45 minutes per client). Thursday retry if SQP is late. |
| Thu | Content and listing tickets, one variable per ASIN. |
| Mon | Chess: execute, log `flag_id`, control and settle date; judge settled moves. |
| Monthly | Re-tier, themes, tail sweep, client view, economics refresh. |

## 5. Stop doing

- Dashboard walk-throughs without a decision.
- ACoS as the headline.
- Judging terms with fewer than 30 clicks.
- Treating SQP purchases as revenue.
- Unlogged Jungle Scout pulls.
- Several changes at once.
- Content work triggered by one CVR dip.
- Mid-week ad hoc bid changes (in the PDF's list).

## 6. What I found in Insight Central that changes the build

These come from read-only checks on 7 Dec 2026. Detail is in `02-build-spec.md`.

1. **A chess ledger already exists.** `ppc_moves` has about 29,000 rows with levers, before/after values, review dates, replies and outcomes. The spec extends it; it does not create a second `chess_moves` table.
2. **A Jungle Scout ledger and cap already exist.** `jungle_scout_api_usage`, `js_api_budget` and `vw_js_api_usage_cycle`. The cap is 1,000 a month with `hard_stop = false`, so today it warns but does not block.
3. **Ad search terms are stored as weekly windows, pulled once.** For the candidate client the rows are 7-day windows pulled on the Monday about two days after the week ends, and not pulled again. That is before 7-day attribution has settled, and there is no restatement history.
4. **Sponsored Brands search terms stopped on 28 Feb 2026.** Nothing has landed since.
5. **SQP covers a small part of ad traffic.** For the candidate client, SQP shows about 8,000 brand clicks over three weeks across 24 ASINs, against roughly 219,000 Sponsored Products clicks over five weeks. SQP's ASIN view is capped per ASIN, so most ad search terms will never have an SQP row.
6. **Account names differ between tables.** SQP uses one name, `accounts_master` another, and stock tables use merchant token plus country. A crosswalk is needed before anything joins.
7. **The ingestion code is not in this repository.** The chess functions and the SQP and search-term loaders are not in `insight-central`; this repo holds the dashboard and some daily syncs.

## 7. Open decision: client view

Both options are drafted in `02-build-spec.md` section 11. Clients never see raw flags or ACoS headlines under either.

- **Option 1:** monthly one-pager.
- **Option 2:** weekly Friday memo plus a monthly call.
