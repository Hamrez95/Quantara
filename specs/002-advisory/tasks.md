# Work breakdown · [#582](https://github.com/Hamrez95/Quantara/issues/582)

GitHub Issues hold live state. This file is the offline acceptance baseline. P0 protects decisions and user data, P1 completes validation and delivery, P2 is optional. For release, #610 may be explicitly deferred with owner agreement and proof the feature is absent or disabled. Follow dependencies before priority. All legacy execution requests are retired.

|ID|Priority|Deliverable|Depends on|
|---|---|---|---|
|Q2-01 [#583](https://github.com/Hamrez95/Quantara/issues/583)|P0|Reproduce the baseline and restore trustworthy CI|—|
|Q2-02 [#584](https://github.com/Hamrez95/Quantara/issues/584)|P0|Remove order capabilities from every advisory surface|[#583](https://github.com/Hamrez95/Quantara/issues/583)|
|Q2-03 [#585](https://github.com/Hamrez95/Quantara/issues/585)|P0|Migrate existing installs without losing history or hiding exposure|[#584](https://github.com/Hamrez95/Quantara/issues/584)|
|Q2-04 [#586](https://github.com/Hamrez95/Quantara/issues/586)|P0|Unify timeframes and higher-timeframe coverage|[#583](https://github.com/Hamrez95/Quantara/issues/583)|
|Q2-05 [#587](https://github.com/Hamrez95/Quantara/issues/587)|P0|Isolate feed errors and enforce per-symbol freshness|[#586](https://github.com/Hamrez95/Quantara/issues/586)|
|Q2-06 [#588](https://github.com/Hamrez95/Quantara/issues/588)|P0|Share one opportunity lifecycle across every view|[#587](https://github.com/Hamrez95/Quantara/issues/587)|
|Q2-07 [#589](https://github.com/Hamrez95/Quantara/issues/589)|P1|Make notifications reliable and actionable|[#588](https://github.com/Hamrez95/Quantara/issues/588)|
|Q2-08 [#590](https://github.com/Hamrez95/Quantara/issues/590)|P0|Define provider and instrument contracts for three markets|[#587](https://github.com/Hamrez95/Quantara/issues/587)|
|Q2-09 [#591](https://github.com/Hamrez95/Quantara/issues/591)|P0|Add verified gold and oil data adapters|[#590](https://github.com/Hamrez95/Quantara/issues/590)|
|Q2-10 [#592](https://github.com/Hamrez95/Quantara/issues/592)|P0|Normalize crypto feeds and liquidity filters|[#590](https://github.com/Hamrez95/Quantara/issues/590)|
|Q2-11 [#593](https://github.com/Hamrez95/Quantara/issues/593)|P0|Correct net reward, contract sizing and margin calculations|[#590](https://github.com/Hamrez95/Quantara/issues/590)|
|Q2-12 [#594](https://github.com/Hamrez95/Quantara/issues/594)|P0|Collect risk preferences and explain capital usage|[#593](https://github.com/Hamrez95/Quantara/issues/593), [#585](https://github.com/Hamrez95/Quantara/issues/585)|
|Q2-13 [#595](https://github.com/Hamrez95/Quantara/issues/595)|P0|Enforce portfolio and drawdown limits|[#594](https://github.com/Hamrez95/Quantara/issues/594), [#588](https://github.com/Hamrez95/Quantara/issues/588)|
|Q2-14 [#596](https://github.com/Hamrez95/Quantara/issues/596)|P0|Establish visual system and accessible navigation|[#583](https://github.com/Hamrez95/Quantara/issues/583)|
|Q2-15 [#597](https://github.com/Hamrez95/Quantara/issues/597)|P0|Replace the crowded home screen with decisions|[#596](https://github.com/Hamrez95/Quantara/issues/596), [#588](https://github.com/Hamrez95/Quantara/issues/588), [#595](https://github.com/Hamrez95/Quantara/issues/595)|
|Q2-16 [#598](https://github.com/Hamrez95/Quantara/issues/598)|P0|Build unified markets and watchlist|[#596](https://github.com/Hamrez95/Quantara/issues/596), [#591](https://github.com/Hamrez95/Quantara/issues/591), [#592](https://github.com/Hamrez95/Quantara/issues/592)|
|Q2-17 [#599](https://github.com/Hamrez95/Quantara/issues/599)|P0|Rebuild the opportunity inbox and analysis chart|[#596](https://github.com/Hamrez95/Quantara/issues/596), [#588](https://github.com/Hamrez95/Quantara/issues/588), [#593](https://github.com/Hamrez95/Quantara/issues/593)|
|Q2-18 [#600](https://github.com/Hamrez95/Quantara/issues/600)|P0|Separate manual P&L from hypothetical outcomes|[#599](https://github.com/Hamrez95/Quantara/issues/599), [#594](https://github.com/Hamrez95/Quantara/issues/594)|
|Q2-19 [#601](https://github.com/Hamrez95/Quantara/issues/601)|P1|Integrate economic calendar and event blackout policy|[#590](https://github.com/Hamrez95/Quantara/issues/590), [#587](https://github.com/Hamrez95/Quantara/issues/587)|
|Q2-20 [#602](https://github.com/Hamrez95/Quantara/issues/602)|P1|Implement regime selection and transparent ranking|[#601](https://github.com/Hamrez95/Quantara/issues/601), [#588](https://github.com/Hamrez95/Quantara/issues/588), [#593](https://github.com/Hamrez95/Quantara/issues/593)|
|Q2-21 [#603](https://github.com/Hamrez95/Quantara/issues/603)|P1|Research gold pullback, sweep and retest variants|[#602](https://github.com/Hamrez95/Quantara/issues/602), [#591](https://github.com/Hamrez95/Quantara/issues/591)|
|Q2-22 [#604](https://github.com/Hamrez95/Quantara/issues/604)|P1|Research oil volatility, continuation and range variants|[#602](https://github.com/Hamrez95/Quantara/issues/602), [#591](https://github.com/Hamrez95/Quantara/issues/591)|
|Q2-23 [#605](https://github.com/Hamrez95/Quantara/issues/605)|P1|Research crypto momentum and reversal variants|[#602](https://github.com/Hamrez95/Quantara/issues/602), [#592](https://github.com/Hamrez95/Quantara/issues/592)|
|Q2-24 [#606](https://github.com/Hamrez95/Quantara/issues/606)|P1|Build reproducible cost-aware market replay|[#593](https://github.com/Hamrez95/Quantara/issues/593), [#588](https://github.com/Hamrez95/Quantara/issues/588)|
|Q2-25 [#607](https://github.com/Hamrez95/Quantara/issues/607)|P1|Validate candidates and publish paper evidence|[#603](https://github.com/Hamrez95/Quantara/issues/603), [#604](https://github.com/Hamrez95/Quantara/issues/604), [#605](https://github.com/Hamrez95/Quantara/issues/605), [#606](https://github.com/Hamrez95/Quantara/issues/606), [#595](https://github.com/Hamrez95/Quantara/issues/595)|
|Q2-26 [#608](https://github.com/Hamrez95/Quantara/issues/608)|P1|Reduce scan latency, network traffic and battery use|[#587](https://github.com/Hamrez95/Quantara/issues/587), [#590](https://github.com/Hamrez95/Quantara/issues/590)|
|Q2-27 [#609](https://github.com/Hamrez95/Quantara/issues/609)|P1|Add privacy-safe diagnostics and resilience tests|[#608](https://github.com/Hamrez95/Quantara/issues/608), [#589](https://github.com/Hamrez95/Quantara/issues/589), [#600](https://github.com/Hamrez95/Quantara/issues/600)|
|Q2-28 [#610](https://github.com/Hamrez95/Quantara/issues/610)|P2|Add an optional read-only Persian AI analyst|[#600](https://github.com/Hamrez95/Quantara/issues/600), [#602](https://github.com/Hamrez95/Quantara/issues/602)|
|Q2-29 [#611](https://github.com/Hamrez95/Quantara/issues/611)|P1|Certify Android and PWA advisory release|[#584](https://github.com/Hamrez95/Quantara/issues/584), [#585](https://github.com/Hamrez95/Quantara/issues/585), [#597](https://github.com/Hamrez95/Quantara/issues/597), [#598](https://github.com/Hamrez95/Quantara/issues/598), [#599](https://github.com/Hamrez95/Quantara/issues/599), [#600](https://github.com/Hamrez95/Quantara/issues/600), [#607](https://github.com/Hamrez95/Quantara/issues/607), [#609](https://github.com/Hamrez95/Quantara/issues/609), [#610](https://github.com/Hamrez95/Quantara/issues/610)|

## Legacy disposition

Closed as not planned during the advisory reset. References preserve relevant concerns without reviving trading capabilities. No closure here implies implementation.

|Legacy|Original scope|Successors|
|---|---|---|
|[#545](https://github.com/Hamrez95/Quantara/issues/545)|CI: renew September 2026 research source registry review|[#583](https://github.com/Hamrez95/Quantara/issues/583)|
|[#446](https://github.com/Hamrez95/Quantara/issues/446)|feature(AI): make ChatGPT supervisor setup testable, truthful and read-only|[#610](https://github.com/Hamrez95/Quantara/issues/610)|
|[#447](https://github.com/Hamrez95/Quantara/issues/447)|ux(Android): make stale flat-account state truthful and non-alarming|[#585](https://github.com/Hamrez95/Quantara/issues/585), [#600](https://github.com/Hamrez95/Quantara/issues/600)|
|[#360](https://github.com/Hamrez95/Quantara/issues/360)|Windows Local Live execution worker — management-only recovery|[#584](https://github.com/Hamrez95/Quantara/issues/584)|
|[#200](https://github.com/Hamrez95/Quantara/issues/200)|[Sprint Autonomy][P1-04] Chaos, soak and fault certification for autonomous trading|[#609](https://github.com/Hamrez95/Quantara/issues/609)|
|[#198](https://github.com/Hamrez95/Quantara/issues/198)|[Sprint Autonomy][P1-02] Hot-path performance budgets, rolling features and bounded backpressure|[#608](https://github.com/Hamrez95/Quantara/issues/608)|
|[#191](https://github.com/Hamrez95/Quantara/issues/191)|[Sprint Autonomy][EPIC] Autonomous Performance, Profit-Efficiency and Reliability|[#584](https://github.com/Hamrez95/Quantara/issues/584)|
|[#166](https://github.com/Hamrez95/Quantara/issues/166)|Recover fully protected exchange positions after app reinstall without contradictory Local Live state|[#585](https://github.com/Hamrez95/Quantara/issues/585)|
|[#138](https://github.com/Hamrez95/Quantara/issues/138)|fix: guarantee Android in-place upgrades and prevent uninstall-based RC installation|[#611](https://github.com/Hamrez95/Quantara/issues/611)|
|[#112](https://github.com/Hamrez95/Quantara/issues/112)|v1.2 P0 — Trading observability, auditability and release acceptance gate|[#609](https://github.com/Hamrez95/Quantara/issues/609), [#611](https://github.com/Hamrez95/Quantara/issues/611)|
|[#107](https://github.com/Hamrez95/Quantara/issues/107)|v1.2 P0 — Realtime Trade Bot coordinator, exchange reconciliation and protected execution|[#584](https://github.com/Hamrez95/Quantara/issues/584)|
|[#101](https://github.com/Hamrez95/Quantara/issues/101)|v1.2 P0 — Realtime market stream, event-driven scanner and latency SLOs|[#608](https://github.com/Hamrez95/Quantara/issues/608)|
|[#81](https://github.com/Hamrez95/Quantara/issues/81)|Unified release manifest and in-app updates for Android, Windows and PWA|[#611](https://github.com/Hamrez95/Quantara/issues/611)|

## Implementation cards

### Q2-01 · Reproduce the baseline and restore trustworthy CI

[#583](https://github.com/Hamrez95/Quantara/issues/583) · P0 · Prerequisites —

**Inspect** .github/workflows, scripts, docs/quality-gates.md

Compare dev with main release-only changes. Record SDK pins, failing checks and existing feature coverage. Recheck each expired research source against its publisher and document scope, reviewer and next review. Never move dates blindly.

**Acceptance** Clean checkout runs documented checks on Linux and Windows or identifies a reproducible platform blocker. Expired and untrusted fixtures still fail. Attach CI URLs, baseline screenshots and timing traces.

### Q2-02 · Remove order capabilities from every advisory surface

[#584](https://github.com/Hamrez95/Quantara/issues/584) · P0 · Prerequisites [#583](https://github.com/Hamrez95/Quantara/issues/583)

**Inspect** main.dart, owner_alpha_page.dart, features/auto_trade, src/backend, installer

Inventory manual, local, unattended, server and Windows execution, deep links, credentials, workers and scheduled resumes. Disconnect write clients and order routes from advisory composition, builds and config. Preserve independent paper research.

**Acceptance** Fake transport records zero private trading calls on cold start, restored preferences, push, background, deep link or malicious route. No order UI, trading-key prompt or bundled execution worker. CI guards regressions.

### Q2-03 · Migrate existing installs without losing history or hiding exposure

[#585](https://github.com/Hamrez95/Quantara/issues/585) · P0 · Prerequisites [#584](https://github.com/Hamrez95/Quantara/issues/584)

**Inspect** owner_alpha_controller.dart, secure storage, Android startup, journal persistence

Design versioned migration with preview, rollback and export. Never touch exchange orders. Explain monitoring stops and require users to inspect their venue independently. Disable local auto resume and remove obsolete secret references safely.

**Acceptance** Test upgrade twice, interrupted migration, offline reinstall and unknown account. Preserve watchlist, manual trades and history. Unknown never becomes zero or flat. No credentials in exports or logs.

### Q2-04 · Unify timeframes and higher-timeframe coverage

[#586](https://github.com/Hamrez95/Quantara/issues/586) · P0 · Prerequisites [#583](https://github.com/Hamrez95/Quantara/issues/583)

**Inspect** bitunix_owner_alpha_repository.dart, professional_strategy_engine.dart, owner_alpha_models.dart

Replace duplicated interval, parent and expiry switches with one registry. Fetch and cache daily context for every eligible 4h symbol. Explicitly classify unsupported data.

**Acceptance** Two symbols with identical bars receive identical eligibility when selection changes. Test 30m duration, parent, TTL, exact close, missing parent, gaps, stale bars and daily context-only.

### Q2-05 · Isolate feed errors and enforce per-symbol freshness

[#587](https://github.com/Hamrez95/Quantara/issues/587) · P0 · Prerequisites [#586](https://github.com/Hamrez95/Quantara/issues/586)

**Inspect** bitunix_owner_alpha_repository.dart, owner_alpha_controller.dart

Separate source time, receipt time and snapshot time. Preserve healthy symbols on malformed/missing ticker, timeouts and throttling. Bound retries, cancel stale scan generations and expose coverage.

**Acceptance** With 19 good symbols and one missing, 19 remain available. All missing yields unavailable. Late responses, future timestamps, paused app and clock drift never revive stale ideas.

### Q2-06 · Share one opportunity lifecycle across every view

[#588](https://github.com/Hamrez95/Quantara/issues/588) · P0 · Prerequisites [#587](https://github.com/Hamrez95/Quantara/issues/587)

**Inspect** owner_alpha_models.dart, signal_inbox_query.dart, owner_alpha_dashboard.dart

Implement deterministic transitions and timed expiry with immutable setup IDs. Separate model state from personal trade state. Use the same reducer for radar, inbox, charts and reminders.

**Acceptance** Fake-clock tests at expiry minus 1ms, equality and resume. Simulate missed entry, invalidation, duplicate event and stale feed. Counts match everywhere and an active manual trade survives expiry.

### Q2-07 · Make notifications reliable and actionable

[#589](https://github.com/Hamrez95/Quantara/issues/589) · P1 · Prerequisites [#588](https://github.com/Hamrez95/Quantara/issues/588)

**Inspect** platform_opportunity_services.dart, background_opportunity_scanner.dart, owner_alpha_controller.dart

Return explicit platform result, persist idempotent outbox with bounded retry and TTL. Support opt-in, quiet hours, deduplication and exact setup navigation. No leverage prompts.

**Acceptance** Denied permissions, delivery failure, restart, duplicate scan, offline resume and expired tap covered. Failed attempts never count as accepted. Platform acceptance never implies user delivery.

### Q2-08 · Define provider and instrument contracts for three markets

[#590](https://github.com/Hamrez95/Quantara/issues/590) · P0 · Prerequisites [#587](https://github.com/Hamrez95/Quantara/issues/587)

**Inspect** data providers, market_analysis, owner_alpha/data

Version venue, instrument type, underlying, session calendar, quote and settlement currencies, multipliers, ticks, lot/minimums, supported feeds and fee source. Validate public access, permitted use, costs and regional availability.

**Acceptance** Contract tests distinguish spot gold, gold perpetual, token, WTI and Brent expiries and crypto derivatives. Unknown specs, stale FX and unsupported symbols block sizing with a reason.

### Q2-09 · Add verified gold and oil data adapters

[#591](https://github.com/Hamrez95/Quantara/issues/591) · P0 · Prerequisites [#590](https://github.com/Hamrez95/Quantara/issues/590)

**Inspect** market data adapters and symbol directory

Implement public read-only feeds for selected gold, WTI and Brent instruments. Document vendor symbol mapping, time zones, holidays, delayed data, contract rolls and fallback provenance. Never silently substitute a proxy.

**Acceptance** Replay session close, DST, gap, rollover and provider outage. Chart and sizing identify the same contract. Show unavailable until a permitted live sample has been verified for each instrument.

### Q2-10 · Normalize crypto feeds and liquidity filters

[#592](https://github.com/Hamrez95/Quantara/issues/592) · P0 · Prerequisites [#590](https://github.com/Hamrez95/Quantara/issues/590)

**Inspect** Bitunix public adapters, discovery universe, watchlist

Verify BTC, ETH, SOL, BNB and XRP availability dynamically. Add bid/ask, volume, depth where licensed, funding, open interest and BTC context. Preserve existing watchlists and identify unavailable fields.

**Acceptance** Test delisting, wide spread, low liquidity, stale context, unavailable depth and reconnect. Missing fields are unknown. No signed exchange requests.

### Q2-11 · Correct net reward, contract sizing and margin calculations

[#593](https://github.com/Hamrez95/Quantara/issues/593) · P0 · Prerequisites [#590](https://github.com/Hamrez95/Quantara/issues/590)

**Inspect** professional_strategy_engine.dart, regime_playbook_portfolio_engine.dart, trade_idea_factory.dart

Use one deterministic decimal calculator for conservative entry, stop, all targets, fees, funding, FX and slippage. Normalize by contract, recalculate after rounding and show gross, estimated net and realized R separately.

**Acceptance** Pass all contract vectors including long, short, partial exit, minimum size, insufficient margin and adverse gap. Never round risk up. Both engines and UI agree to instrument precision.

### Q2-12 · Collect risk preferences and explain capital usage

[#594](https://github.com/Hamrez95/Quantara/issues/594) · P0 · Prerequisites [#593](https://github.com/Hamrez95/Quantara/issues/593), [#585](https://github.com/Hamrez95/Quantara/issues/585)

**Inspect** profile settings, onboarding, portfolio_risk

Require explicit equity, currency, risk budget and manual open exposure. Remove implicit demo balances from personal sizing. Present estimated loss, notional, margin and optional minimum feasible leverage separately.

**Acceptance** Blank, invalid, stale or demo equity cannot generate a personal size. Verify locale decimals, currency switch, profile restore and reset. No score-driven leverage or guaranteed-loss wording.

### Q2-13 · Enforce portfolio and drawdown limits

[#595](https://github.com/Hamrez95/Quantara/issues/595) · P0 · Prerequisites [#594](https://github.com/Hamrez95/Quantara/issues/594), [#588](https://github.com/Hamrez95/Quantara/issues/588)

**Inspect** features/portfolio_risk, journal, opportunity ranking

Combine manually recorded open risk, correlated exposures, market caps, daily/weekly losses, drawdown and consecutive losses. Persist timezone and policy version. Explain any reduction or rejection.

**Acceptance** Test simultaneous BTC/ETH/SOL, missing correlations, midnight/week boundary, restart and stale positions. Caps cannot be bypassed by splitting a trade. Unknown exposure blocks personalized sizing.

### Q2-14 · Establish visual system and accessible navigation

[#596](https://github.com/Hamrez95/Quantara/issues/596) · P0 · Prerequisites [#583](https://github.com/Hamrez95/Quantara/issues/583)

**Inspect** quantara_ui.dart, app_strings.dart, owner_alpha_page.dart

Build tokens and four destinations Home, Markets, Opportunities, Journal. Move profile to settings. Create RTL/LTR flows, desktop rail, deep links and predictable back stack. Validate prototypes before broad refactors.

**Acceptance** Golden and interaction tests at 320, 390, 768 and 1440 widths, both themes, fa/en, large text and reduced motion. Correct selected tab, focus, contrast and number direction.

### Q2-15 · Replace the crowded home screen with decisions

[#597](https://github.com/Hamrez95/Quantara/issues/597) · P0 · Prerequisites [#596](https://github.com/Hamrez95/Quantara/issues/596), [#588](https://github.com/Hamrez95/Quantara/issues/588), [#595](https://github.com/Hamrez95/Quantara/issues/595)

**Inspect** owner_alpha_home.dart, owner_alpha_dashboard.dart

Show freshness, coverage, at most three distinct eligible ideas and remaining risk first. Move diagnostics, strategies and technical details behind progressive disclosure. Explain why no setup qualifies.

**Acceptance** Verify loading, empty, partial, offline, zero risk and many ideas. No duplicate calls to action. In usability checks users identify the next action without opening settings.

### Q2-16 · Build unified markets and watchlist

[#598](https://github.com/Hamrez95/Quantara/issues/598) · P0 · Prerequisites [#596](https://github.com/Hamrez95/Quantara/issues/596), [#591](https://github.com/Hamrez95/Quantara/issues/591), [#592](https://github.com/Hamrez95/Quantara/issues/592)

**Inspect** owner_alpha_watchlist, market search, market detail

Group Gold, Oil, Crypto and favorites. Display venue, contract, session, price age and market state. Support search, add, remove, reorder and persisted filters with no silent symbol replacement.

**Acceptance** Restore watchlist on restart. Test duplicate ticker across venues, unavailable market and offline mode. Switching selected symbol cannot change unrelated signals.

### Q2-17 · Rebuild the opportunity inbox and analysis chart

[#599](https://github.com/Hamrez95/Quantara/issues/599) · P0 · Prerequisites [#596](https://github.com/Hamrez95/Quantara/issues/596), [#588](https://github.com/Hamrez95/Quantara/issues/588), [#593](https://github.com/Hamrez95/Quantara/issues/593)

**Inspect** owner_alpha_signals.dart, owner_alpha_analysis.dart, chart widgets

Default to eligible ideas, move outcomes to history. Present entry, stop, targets, invalidation, net R, sizing and TTL. Add frozen signal overlay and separate live quote. Actions are alert, inspect, dismiss and log.

**Acceptance** Open identical symbol on two timeframes from notification and inbox. Confirm exact immutable setup, no chasing missed entry, correct short overlay, accessible chart summary and no order action.

### Q2-18 · Separate manual P&L from hypothetical outcomes

[#600](https://github.com/Hamrez95/Quantara/issues/600) · P0 · Prerequisites [#599](https://github.com/Hamrez95/Quantara/issues/599), [#594](https://github.com/Hamrez95/Quantara/issues/594)

**Inspect** trading_journal_view.dart, setup_performance_report.dart, journal store

Log manual fills, partial exits, fees, funding and notes. Track all paper suggestions separately. Show counts, realized/unrealized, P&L by strategy, instrument and period, and sanitized export/import.

**Acceptance** Reconcile a fixture of 82 resolved setups including stops, partial gains, unfilled and ambiguous bars. Taken and skipped never double count. Test edits, duplicates, unknown fees, export round trip and currency consistency.

### Q2-19 · Integrate economic calendar and event blackout policy

[#601](https://github.com/Hamrez95/Quantara/issues/601) · P1 · Prerequisites [#590](https://github.com/Hamrez95/Quantara/issues/590), [#587](https://github.com/Hamrez95/Quantara/issues/587)

**Inspect** market context providers, signal gates

Source timestamped CPI, NFP, FOMC, EIA, OPEC+ and available API reports with provenance, revision and blackout policy. Display Tehran and venue time. Respect licensing and configurable impact.

**Acceptance** Replay holiday shifts, DST, delayed releases, provider outage and event boundary. Unknown critical windows block affected recommendations. No future revisions leak into historical tests.

### Q2-20 · Implement regime selection and transparent ranking

[#602](https://github.com/Hamrez95/Quantara/issues/602) · P1 · Prerequisites [#601](https://github.com/Hamrez95/Quantara/issues/601), [#588](https://github.com/Hamrez95/Quantara/issues/588), [#593](https://github.com/Hamrez95/Quantara/issues/593)

**Inspect** strategy_registry.dart, regime_playbook_portfolio_engine.dart

Classify trend, range, compression, event, high volatility and unknown. Route only compatible candidates. Apply hard vetoes before scoring, expose component contributions and deduplicate correlated ideas.

**Acceptance** Golden fixtures cover all regimes, ties, conflicting timeframes, missing inputs and high-score veto. Scores are quality points, never win probabilities. Persist strategy and policy versions.

### Q2-21 · Research gold pullback, sweep and retest variants

[#603](https://github.com/Hamrez95/Quantara/issues/603) · P1 · Prerequisites [#602](https://github.com/Hamrez95/Quantara/issues/602), [#591](https://github.com/Hamrez95/Quantara/issues/591)

**Inspect** strategy registry, market_analysis, gold fixtures

Implement isolated versioned gold hypotheses from research.md. Model structural stops, ATR buffer, resistance room and optional timestamped DXY and real-yield context.

**Acceptance** Test mirrored directions, failed break, stale macro input, news veto and invalidation. Supply reproducible replay config per variant. Research-only until evidence passes.

### Q2-22 · Research oil volatility, continuation and range variants

[#604](https://github.com/Hamrez95/Quantara/issues/604) · P1 · Prerequisites [#602](https://github.com/Hamrez95/Quantara/issues/602), [#591](https://github.com/Hamrez95/Quantara/issues/591)

**Inspect** strategy registry, oil fixtures and session calendar

Version WTI and Brent separately. Include volatility compression, structural continuation and range rules, contract rolls and EIA/OPEC windows.

**Acceptance** Test gap through stop, holiday, roll, abnormal spread and breakout against range trade. Verify actual contract prices for outcomes. Keep candidates in research.

### Q2-23 · Research crypto momentum and reversal variants

[#605](https://github.com/Hamrez95/Quantara/issues/605) · P1 · Prerequisites [#602](https://github.com/Hamrez95/Quantara/issues/602), [#592](https://github.com/Hamrez95/Quantara/issues/592)

**Inspect** strategy registry, crypto fixtures and context providers

Implement pullback, breakout, momentum, sweep and range families. Evaluate funding extremes and relative strength separately. Account for BTC regime, correlated signals and funding intervals.

**Acceptance** Replay weekend, funding flip, spread spike, BTC reversal and simultaneous altcoin signals. Record ablations and eligibility reasons. No promotion by win rate alone.

### Q2-24 · Build reproducible cost-aware market replay

[#606](https://github.com/Hamrez95/Quantara/issues/606) · P1 · Prerequisites [#593](https://github.com/Hamrez95/Quantara/issues/593), [#588](https://github.com/Hamrez95/Quantara/issues/588)

**Inspect** strategy_lab_runner.dart, trading_lab, research datasets

Version data manifests, as-of timestamps, splits, fee models, parameter grids and seeds. Simulate realistic fills, spread, partial exits, gaps and ambiguous bars. Compare with simple baselines.

**Acceptance** Identical seed and inputs yield identical ledger hash. Future-bar mutation cannot change earlier decisions. Hand-reconcile long and short vectors and prevent cross-split contamination.

### Q2-25 · Validate candidates and publish paper evidence

[#607](https://github.com/Hamrez95/Quantara/issues/607) · P1 · Prerequisites [#603](https://github.com/Hamrez95/Quantara/issues/603), [#604](https://github.com/Hamrez95/Quantara/issues/604), [#605](https://github.com/Hamrez95/Quantara/issues/605), [#606](https://github.com/Hamrez95/Quantara/issues/606), [#595](https://github.com/Hamrez95/Quantara/issues/595)

**Inspect** Strategy Lab, performance reports, docs/quality-gates.md

Run chronological holdout, walk-forward, stress, parameter stability, correlated portfolio and block-bootstrap risk-of-ruin studies. Start versioned forward paper ledger. Publish failures as well as successes.

**Acceptance** Provide per-market sample sizes, uncertainty, costs, drawdown and forward dates. Insufficient evidence stays research-only. Attach reproducible artifacts and decision record without fabricating elapsed time.

### Q2-26 · Reduce scan latency, network traffic and battery use

[#608](https://github.com/Hamrez95/Quantara/issues/608) · P1 · Prerequisites [#587](https://github.com/Hamrez95/Quantara/issues/587), [#590](https://github.com/Hamrez95/Quantara/issues/590)

**Inspect** bitunix_public_stream, scan scheduler, Flutter controllers

Use public streams for quotes and close-driven refresh with cache, request coalescing, bounded queues, backoff and gap repair. Profile rebuilds, lazy lists and CPU before isolating work.

**Acceptance** Compare cold/warm 5, 20 and 30 symbols on same device. Measure p50/p95, request counts, frame timings, memory, battery and reconnect. No duplicate polling or stale overwrite.

### Q2-27 · Add privacy-safe diagnostics and resilience tests

[#609](https://github.com/Hamrez95/Quantara/issues/609) · P1 · Prerequisites [#608](https://github.com/Hamrez95/Quantara/issues/608), [#589](https://github.com/Hamrez95/Quantara/issues/589), [#600](https://github.com/Hamrez95/Quantara/issues/600)

**Inspect** main.dart, platform services, logging, integration tests

Localize recoverable errors, tag feature and scan IDs, classify failures and redact sensitive fields. Create offline, flaky network, suspend, low memory and long-run scenarios.

**Acceptance** Demonstrate bounded retries, no duplicate alerts or lost manual fills after restart, sanitized diagnostic export and stable memory across a soak run. Attach redacted report.

### Q2-28 · Add an optional read-only Persian AI analyst

[#610](https://github.com/Hamrez95/Quantara/issues/610) · P2 · Prerequisites [#600](https://github.com/Hamrez95/Quantara/issues/600), [#602](https://github.com/Hamrez95/Quantara/issues/602)

**Inspect** AI interfaces, settings, journal summaries

Use validated fact snapshots for explanations, comparisons and weekly reviews. Support optional local Ollama and explicit consent for remote requests. Keep deterministic fallback and removal of private identifiers.

**Acceptance** Offline core works. Reject fabricated levels, prompt injection, stale facts and write requests. No tools for trading. Validate fa/en, provenance, redaction, timeout and token budget.

### Q2-29 · Certify Android and PWA advisory release

[#611](https://github.com/Hamrez95/Quantara/issues/611) · P1 · Prerequisites [#584](https://github.com/Hamrez95/Quantara/issues/584), [#585](https://github.com/Hamrez95/Quantara/issues/585), [#597](https://github.com/Hamrez95/Quantara/issues/597), [#598](https://github.com/Hamrez95/Quantara/issues/598), [#599](https://github.com/Hamrez95/Quantara/issues/599), [#600](https://github.com/Hamrez95/Quantara/issues/600), [#607](https://github.com/Hamrez95/Quantara/issues/607), [#609](https://github.com/Hamrez95/Quantara/issues/609), [#610](https://github.com/Hamrez95/Quantara/issues/610)

**Inspect** release workflows, installer, release notes, docs/quality-gates.md

Verify version manifest, existing signing identity, Android arm64 upgrade, PWA cache migration, rollback and Windows compatibility where shipped. Update README and archive superseded operating guidance. Test optional analyst disabled.

**Acceptance** Attach CI SHA, checksums, stability report, device/browser matrix, upgrade and rollback evidence, quality score and advisory-only network trace. No publication or main merge without release gates and owner authorization.
