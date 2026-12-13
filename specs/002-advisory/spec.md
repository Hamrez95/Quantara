# Quantara 2 · Product requirements

Target contract for #582. This document describes intended behavior. Existing releases may still carry live execution code. Never use them to test against a funded account.

## Product boundary

A Persian-first decision aid for an individual reviewing gold, oil and crypto. The person places and manages any trades independently. Analysis, local alerts, manual records, historical replay and paper evaluation are in scope. Real order placement, cancellation, position management, autonomous services, private exchange keys and LLM trading tools are excluded from all advisory builds. This includes hidden routes, startup tasks and old settings. No profitability promises.

## Journeys and acceptance

|Requirement|User outcome|Work packages|
|---|---|---|
|FR01 Safe upgrade|I retain journal and preferences, understand that exchange positions need independent review, and can never submit an order.|01–03, 29|
|FR02 Market coverage|I can identify contract, venue, session, timestamps, completeness and failed symbols independently.|04–05, 08–10, 16|
|FR03 Opportunity|I see the same opportunity and expiration on every surface, know why to wait and can set an alert.|06–07, 15, 17|
|FR04 Risk|I can explain entry, exit, stop, size, capital required, portfolio risk and reasons for rejection.|11–13|
|FR05 Accessible UI|I can navigate with one hand, keyboard or screen reader in Persian or English.|14–17, 27|
|FR06 Outcomes|I can separate actual logged P&L from simulated outcomes and inspect a reproducible record.|18, 24–25|
|FR07 Research|Only eligible, validated rules surface as recommendations. I can inspect the evidence and news context.|19–25|
|FR08 Reliability|I can recover from disconnects, diagnose failures safely and upgrade without uninstalling.|26–27, 29|
|FR09 Optional explanation|I can request a factual explanation without sharing my private journal by default.|28|

### Scenario A · first launch

Given no confirmed balance, show a public watchlist, sample labels and a skip option. When opening a plan, show the setup and explain which inputs are needed. Never derive a personal quantity from a demo balance. Changing currency or risk policy revalidates the preview without rewriting historical records.

### Scenario B · deciding to wait

Given a delayed gold quote or an oil contract near a blocked event, show the reason and next check time if known. If all ideas fail, show coverage, missing sources and “فعلاً فرصت معتبری پیدا نشد”. Distinguish zero qualifying ideas from an unsuccessful scan. Never fabricate three cards.

### Scenario C · decision and follow-up

Given an eligible setup, show direction, entry band, stop, targets, estimated net R, quantity, expiry, rationale, invalidation and risk. A tap opens the exact symbol, interval and frozen analysis. If price has departed the allowed band, withdraw the entry prompt. A user may record an actual fill separately, including a late or different price. Recording a fill writes only the journal. Keep the original idea immutable.

### Scenario D · handover

A new contributor can discover a dependency-ready issue, reproduce its fixtures, submit a linked PR and verify completion from a clean checkout without access to chat history, private API credentials or another developer’s machine.

## Change control

Treat thresholds, markets, vendors and UI tokens below as explicit starting hypotheses until validated. Record material changes in decisions.md with affected IDs, evidence and a migration plan. Update acceptance tests and GitHub issue scope in the same change. The advisory boundary can change only through an explicit owner decision.
