# Domain contracts and test vectors

All times UTC instants unless explicitly localized. Inject a clock. Persist schema, strategy, parameter hash, instrument version, risk policy and data provenance with each decision.

## Market snapshot · FR02

Instrument key = provider + venue + instrument type + symbol + expiry where applicable. Include underlying, base/quote/settlement currency, linear or inverse payout, multiplier, price tick, volume step, minimum quantity and value, fee schedule, funding rules, session and FX source. No generic crypto defaults on commodities. Reject unsupported payout functions.

Quote stores sourceAt, receivedAt, bid, ask, last, source quality and delay. Scan stores startedAt, finishedAt, coverage and per-symbol errors. Never substitute completion time for source time. Unknown source age or out-of-policy delay disallows an entry prompt. Reject future bars, malformed ranges and unexplained gaps. Validate expected gaps against the venue session calendar.

|Signal|Parent|Proposed entry lifetime after bar close|
|---|---|---|
|5m|15m|15 min|
|15m|1h|45 min|
|30m|1h|90 min|
|1h|4h|3 h|
|4h|1D|12 h|
|1D|context only|no entry|

The 30m parent and three-bar lifetime are proposed defaults. Test each row in scan, cache, strategy, journal and notification code. Fetch 1D for every symbol with 4h analysis. Require closeAt <= evaluation time. Expiry is exclusive. Never extend an expired idea because data arrived late.

## Lifecycle · FR03

Identity includes venue instrument key, timeframe, signal close, direction, strategy version and normalized setup hash. Deduplicate transport retries by source event ID. Preserve an append-only event trail.

|Current|Condition|Next and side effect|
|---|---|---|
|Watching|partial evidence|Waiting with reason|
|Waiting|confirmed on closed bars and passes all gates|Ready with immutable plan|
|Ready|fresh executable reference price inside band|Entry zone, one opt-in alert|
|Ready or Entry zone|price runs beyond allowed chase boundary|Missed, suppress alerts|
|Pre-entry|structural invalidation or expiry|Invalidated or Expired, terminal|
|Any pre-entry|stale, unavailable or vetoed|Suppress entry and alert, retain evidence, re-evaluate on recovery|
|Independent manual record|user supplies fill|Active, even if linked idea expires|
|Active|partial exit then zero remaining|Closed, reconcile journal|

At equal timestamps first validate data, structural invalidation and expiry, then price triggers. Ambiguous intrabar sequences are flagged and conservatively evaluated in research. A stale snapshot never changes an actual fill. Outbox key = setup ID + transition + channel. Verify eligibility again at send and open. Persist platform acceptance separately from delivery. Retry transient errors with bounded backoff only before expiry.

## Risk · FR04

For a linear contract let E be the adverse entry edge (upper for long, lower for short), S the protective stop, M the multiplier and F settlement-to-account FX. Validate side, tick and finite positive quantities. Convert all terms to account currency.

- Budget = minimum of user equity × risk fraction and remaining portfolio, market, daily and weekly allowances. Reject missing inputs, breached caps or nonpositive budget.
- Unit loss = abs(E − S) × M × F + modeled entry and stop costs. Round size down to lot step. Include fixed fees separately. Recompute final cash flows after rounding and reduce quantity until all caps hold.
- Net target R = (direction × (T − E) × M × F − entry and target costs) / unit loss for constant per-unit costs. For nonlinear fees or partial exits use the complete cash-flow ledger. Never label the configured target multiple as realized R.
- Display notional, margin, estimated stop loss and gap stress separately. Verify margin tiers, liquidation buffer and venue limits before showing minimum feasible leverage. Unsupported leverage means unavailable. Never imply the stop guarantees a maximum loss.

|Fixture|Expected result|
|---|---|
|Equity 1000, 0.5%, E 100, S 98, M=F=1, total cost 0.20 per unit, step 0.01|Budget 5, quantity 2.27, loss 4.994, notional 227, illustrative 2x margin 113.50|
|Same with short S 102, T 96|Same size, net R = 3.8 / 2.2|
|E 100, S 99, T 102.214, constant cost 0.23|Net R = 1.984 / 1.23 ≈ 1.613, below 1.8|
|Budget 5, distance 2, M 10, F 1, whole contracts|Zero eligible contracts, never round to one|
|Missing FX, unavailable fee, stale exposure or inverse contract without tested adapter|No personalized size, specific reason|

Simulation profiles only, pending validation. Columns are per-trade %, open %, day %, week %, loss streak and minimum net R.

|Profile|Trade|Open|Day|Week|Streak|R|
|---|---:|---:|---:|---:|---:|---:|
|Conservative|0.25|0.75|1|2.5|2|2|
|Balanced|0.5|1.5|1.5|4|3|1.8|
|Higher risk|1|3|3|6|3|1.5|

Persist reset zone, realized net loss and remaining risk to stops. Stress common-factor moves and limit correlated clusters. When correlations are unknown, assume full co-movement within related exposures. Reconcile open risk before suggesting a new size.
