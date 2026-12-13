# Portable verification and handoff

From a clean checkout use the SDK specified in global.json and the Flutter version in .github/workflows/flutter-ci.yml. Use the same commands in PowerShell, bash or zsh from the repository root. Read docs/quality-gates.md for additional scope-specific checks.

```sh
git fetch origin --prune
git switch dev
git pull --ff-only origin dev
dotnet restore Quantara.sln
dotnet build Quantara.sln --configuration Release --no-restore
dotnet test Quantara.sln --configuration Release --no-build
cd src/client/quantara_app
flutter pub get
dart format --output=none --set-exit-if-changed lib test
flutter analyze --fatal-infos
flutter test
cd ../../..
```

Use a separate clean worktree if local work exists. On a restricted machine run available fixtures and record missing platforms as pending. Do not copy secrets or weaken checks. A successful build alone cannot certify financial logic, device behavior or strategy performance.

## Evidence required

- Domain changes require a failing regression fixture first, deterministic clock, decimal boundary tests and cross-engine parity where applicable.
- UI changes require before/after screenshots, RTL and LTR, both themes, large text, narrow Android and desktop browser tests. Document physical device versus emulator.
- Transport changes require redacted request traces covering offline, reconnect, out-of-order, throttling and rejected writes. No real exchange account.
- Benchmark identical release/profile builds on the same device, OS, dataset and network profile. Record cold and warm runs, scan p50/p95, requests, bytes, missed frames, peak memory, CPU and energy. Set budgets from the baseline before optimization. A warm scan with no new bars should fetch zero duplicate full candle histories.
- Research changes need the manifest and results in research.md format. Keep licensed data outside git.
- Distribution requires checksums, signed Android arm64 in-place update with correct package identity, PWA offline upgrade, rollback drill, stability report, quality score at least 90 and all applicable release gates. No store publication without owner approval.

## PR and resume template

```text
Issue / requirement / branch / base SHA / head SHA:
Acceptance cases and evidence links:
Commands run, environment and outcomes:
What changed and how to roll back:
Known gaps, blocked reason and next exact test:
Merged dev SHA and verification:
```

Post the handoff in the issue or linked PR when stopping. Never leave a machine-specific path as the only evidence. Close a work item only after verification on merged dev. Use an explicit closure when GitHub does not auto-close a non-default branch PR. Leave failed or untested acceptance cases open. Close #582 only after checking all dependencies and documenting any approved optional deferral.
