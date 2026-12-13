# Quantara 2.0 · راهنمای شروع

هدف محصول کمک به تصمیم‌گیری برای طلا، نفت و کریپتو است. کاربر خودش معامله می‌کند. این اسناد نقشه ساخت نسخه جدید هستند. نسخه‌های قبلی ممکن است هنوز قابلیت معامله داشته باشند.

از [نقشه راه #582](https://github.com/Hamrez95/Quantara/issues/582) شروع کن. اولویت اول [بررسی خط مبنا و CI](https://github.com/Hamrez95/Quantara/issues/583) است. اگر تسکی قبلاً انجام شده، شواهد آن را بررسی کن و سراغ اولین کار آزاد برو. وضعیت واقعی را از گیت‌هاب بخوان.

## Reading order

1. [Scope and scenarios](spec.md)
2. [Technical plan](plan.md) and [decisions](decisions.md)
3. [Domain contracts and test vectors](contracts.md)
4. [Persian and English interface](ux.md)
5. [Market hypotheses and validation](research.md)
6. [Ordered tasks, dependencies and legacy mapping](tasks.md)
7. [Commands, acceptance evidence and handoff](verification.md)

## Copy into any coding agent

```text
Work on Hamrez95/Quantara, base dev. Read AGENTS.md and specs/002-advisory/README.md and follow its linked specifications. Inspect tracker #582, live child issues, PRs and remote branches. Pick the first unclaimed open dependency-ready Q2 task in priority order. Confirm prerequisite evidence, claim the issue with a branch and short plan, and reuse existing work. If GitHub is inaccessible use tasks.md for offline work and flag status as unverified. Never assume a closed legacy issue was implemented.
Use a short-lived branch from current dev. Reproduce the acceptance case, add tests, implement the smallest complete change, run gates, fix and retest. Never enable exchange execution, use live credentials or invent market evidence. Attach the verification template and linked PR targeting dev. Respect repository merge rules. Verify merged dev before marking done. If blocked record the exact blocker and continue with another independent task. Refresh GitHub state between tasks. Do not publish or merge main. Leave a portable handoff on the issue before stopping.
```

This package is self-contained Markdown. If reading the initial planning PR before integration, use its version of these documents and base application changes on dev after integration.
