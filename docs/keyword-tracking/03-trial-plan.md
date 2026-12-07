# 03 · 14-week trial plan: one UK seller client

Status: DRAFT, 7 Dec 2026. Dates are indicative and assume approval in time for a Monday 14 Dec 2026 start. Nothing starts until Martin approves.

## 1. Selection criteria

| Criterion | Why |
|---|---|
| UK marketplace, seller account | SQP API is seller-only; one VAT rate, one currency |
| Brand Registry with SQP flowing weekly | The method depends on it |
| ≥ 13 non-event weeks of SQP history | Needed for baselines |
| ≥ 10 terms with ≥ 100 brand clicks in 4 weeks, and ≥ 15 more at 30–99 | Otherwise the flag rule has nothing to judge and the trial is underpowered |
| Steady stock on hero ASINs | Stockouts would swamp every other signal |
| COGS known per ASIN | Without it there is no contribution margin and no target CPC |
| One brand, one budget | Sub-brands with separate budgets behave as several accounts |
| Already in the Monday chess run | Flags need a ledger to land in |

## 2. Proposed candidate: Ooble (UK)

Listed as "Ooble Home" in `accounts_master`: seller, active, target ACoS 15.

Evidence, from one aggregate query over the three SQP weeks 8–28 Nov 2026:

| Client (UK) | SQP weeks held | ASINs | Terms ≥ 100 brand clicks | Terms 30–99 | Est. brand purchases |
|---|---|---|---|---|---|
| **Ooble** | 23 | 24 | **17** | **21** | 1,043 |
| BBB Drinks | 24 | 14 | 3 | 8 | 236 |
| AirCraft Home | 14 | 11 | 3 | 11 | 352 |
| Lockabox EU | 11 | 14 | 2 | 10 | 294 |
| Dragonfly | 24 | 12 | 1 | 7 | 500 |

- Ooble is the only UK seller client that clears the Tier A volume bar. Every other client would be underpowered.
- It also has heavy ad traffic: about 219,000 Sponsored Products clicks over the five weeks to 28 Nov.
- BBB Drinks is ruled out on structure (about 15 sub-brands, each with its own budget). AirCraft Home has gaps (14 of 24 weeks).
- The three weeks include Black Friday week, so the counts are higher than a normal month. Ooble's lead is large enough that this does not change the ranking.
- "Demo Brand" appears in the data with the highest counts; it is excluded as not a real client.

**Not yet checked for Ooble, and to confirm before start:**
- Stock steadiness on hero ASINs. The stock tables use a different account name and I did not pull them.
- COGS per ASIN.
- That Ooble is in the Monday chess run.

**Runner-up if Ooble fails a check:** AirCraft Home, accepting an extended trial for power.

## 3. Phases and gates

| Weeks | Dates (indicative) | Phase | Gate to pass |
|---|---|---|---|
| 1–2 | 14–27 Dec 2026 | Foundation | ≥ 90% of SQP brand clicks joined or explained; lineage tests pass |
| 3–6 | 28 Dec 2026 – 24 Jan 2027 | Shadow | Flags generated weekly and compared with Martin's picks; no moves made from flags |
| 7–14 | 25 Jan – 21 Mar 2027 | Live | Flags feed Monday chess |

Christmas week (21–27 Dec), the January sales period and Black Friday week are tagged in the event calendar and excluded from baselines. If approval comes later, the phases slide by whole weeks.

## 4. Weekly runbook

**Foundation (weeks 1–2)**
- Build the account crosswalk for Ooble and confirm the three check items above.
- Stand up snapshot tables and backfill SQP and Ads history for Ooble only.
- Switch Ads search-term pulls for Ooble to daily grain with d2, settled and d30 snapshots.
- Load COGS, VAT rate and required margin; agree hero and decision ASINs with Martin.
- Draft themes and branded flags for the top terms; Martin signs them off.
- Seed the event calendar.
- Download any console-only report history before the legacy pages go read-only (about 18 Jan 2027).
- Run tests 1–7. Gate decision at end of week 2.

**Shadow (weeks 3–6), each week**
- Tue: SQP landing check.
- Wed: refresh, generate flags. Before seeing them, Martin writes down his own picks (up to 10). Then compare: matched, flag-only, pick-only. Time the triage.
- Thu: nothing actioned from flags. Note which would have been content tickets.
- Mon: chess runs as it does today.
- End of week 6: tune the starting thresholds in gates 1–4, 6 and 7; measure restatement and reset the settlement buffer; decide go-live.

**Live (weeks 7–14), each week**
- Tue: SQP landing check; Thursday retry if late.
- Wed: refresh, flags, triage (target 30–45 minutes). Each flag gets a proposed move or a logged no-move.
- Thu: content and listing tickets, one variable per ASIN, written to `content_change_log`.
- Mon: chess executes approved moves with `flag_id`, control and settle date; judges moves whose settle date has passed.
- Week 7: start the one controlled growth or halo test (one approved non-branded theme, h ≤ 0.2–0.3, 8 weeks, control theme, ring-fenced pot). It ends in week 14.
- Monthly (weeks 8 and 12): re-tier, tail sweep, economics refresh, client view.

**Control.** Entities with no move in the window, as chess does today. For contribution, an event-adjusted control: the same client's untouched themes, with event weeks excluded on both sides.

## 5. Scorecard

| # | Criterion | Pass | Measured from |
|---|---|---|---|
| 1 | Flags actionable | ≥ 70% | Live flags that led to a move or a deliberate, reasoned no-move |
| 2 | Flags valid once settled | ≥ 60% | Provisional flags not set to `invalid_on_settle` |
| 3 | Moves judged properly | ≥ 80% | Moves with a reply made on settled data with a control |
| 4 | Triage time | ≤ 45 minutes a week | Timed each Wednesday |
| 5 | Jungle Scout | ≤ 60 requests in the trial | `v_js_budget` |
| 6 | Contribution after ads | No worse than the event-adjusted control | Settled weeks 7–14 |
| 7 | Lineage | All tests pass every week | Tests 1–10 |
| 8 | Growth or halo test | One run to completion with a payback read | Week 14 |
| 9 | Foundation gate | ≥ 90% joined or explained | End of week 2 |

**Fail conditions (stop and review, any one):**
- Foundation gate missed at end of week 2 and not fixed by end of week 3.
- Fewer than 3 flags a week on average through shadow (method has nothing to say).
- Shadow agreement with Martin's picks below 40% with no clear reason on either side.
- Contribution after ads worse than control by more than 10% for three settled weeks running.

**Extend, do not judge, if underpowered:** fewer than 30 judged moves by week 14, or fewer than 8 settled live weeks. Extend in 4-week blocks.

## 6. What the trial does not do

- No change to how other clients are run.
- No automatic bid, budget or content change. Every move is approved by Martin through chess as now.
- No vendor or non-Brand Registry work (phase 7).
