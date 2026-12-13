# Delivery and architecture

Read [requirements](spec.md), [contracts](contracts.md), [experience](ux.md), [research](research.md) and [verification](verification.md) before choosing a task in [tasks](tasks.md).

## Baseline and approach

Planning baseline dev fd24119e, audited main 86b4ed32. Recheck remote heads. The six-file difference at planning concerned release evidence and stability tooling. Do not copy stale release evidence. No rewrite of the Flutter app or .NET services is required. Reuse tested implementations after checking behavior. Public inputs and bundled fixtures keep a clean checkout usable.

1. Establish CI truth, isolate execution and design upgrade migration. Do not automatically close or change any existing exchange position. Document how to verify exposure outside the app.
2. Establish the shared timeframe registry, event clock, provider ports, partial results and lifecycle. Adopt one immutable result across radar, inbox, background work and journal.
3. Build the instrument-aware calculator and portfolio guards with hand-verified vectors before using them on screen. Design tokens and navigation can proceed alongside the domain work.
4. Deliver the screen journeys vertically with fixtures. Connect verified public feeds. Keep unfinished providers visibly unavailable. Record paper results separately from user records.
5. Freeze candidate versions and datasets before evaluation. Profile and harden the app in parallel with forward observation. Optional AI stays removable. Certify the release using the actual merged SHA.

## Responsibilities

|Boundary|Existing starting point|Target responsibility|
|---|---|---|
|Input|owner_alpha/data/bitunix_owner_alpha_repository.dart|Venue adapters, quote source time, catalog, sessions, retry and normalized candles|
|Analysis|market_analysis, strategy_registry.dart, professional_strategy_engine.dart|Closed bars and available context only, typed reason codes, versioned decisions|
|Risk|portfolio_risk, trade_idea_factory.dart, regime_playbook_portfolio_engine.dart|One decimal policy and conformance fixtures across Dart and .NET where both calculate|
|Lifecycle|owner_alpha_controller.dart, signal_inbox_query.dart|Pure reducer, injected clock, one read model and deduplicated alert outbox|
|Presentation|owner_alpha/presentation, core/widgets, core/localization|Small components subscribing to narrow slices, no financial calculations in widgets|
|Evidence|strategy_lab, trading_lab, trading_journal|Immutable predictions, paper fills, user fills and provenance as separate ledgers|
|Distribution|src/backend, installer, .github/workflows|Advisory capabilities only, verified upgrade, no secrets or write endpoints|

Flutter feature paths are relative to src/client/quantara_app/lib/features. Inspect call sites and current tests before changing modules. Prefer an adapter around a working component to a duplicate engine.

## Operational constraints

Document data terms, refresh intervals, expected monthly cost and regional reach before selecting a vendor. Use UTC internally, venue calendars for sessions and Asia/Tehran for display. Store decimals as lossless strings across boundaries. Use a schema version and transactional, idempotent migrations. Test backup restore with no credentials. Restrict diagnostics to redacted event IDs, status, age and timings. No private prompts, positions or access tokens in CI artifacts.

Roll back by disabling an affected provider, strategy or optional feature. Preserve journal readability. An unsafe legacy executable is never an automatic fallback. If migration fails, stay in read-only recovery with export and retry. Record remaining risk in release notes.
