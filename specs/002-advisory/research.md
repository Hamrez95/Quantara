# Research protocol · FR07

All strategies and thresholds are experimental. No backtest, historical edge or forward result is claimed here. Never mix a proxy’s price with an actual contract’s size. Record vendor terms, acquisition date, source time and adjustment policy.

## Preregister before running

Use closed bars only. Freeze instrument universe as of each date, session calendar, tick model, parameters, code hash, seed, split dates and candidate count. Initial comparison uses daily context, 4h trend, 1h structure and 15m confirmation. Compare 5m and 30m separately. For a testable starting point define the range by the previous 20 completed bars, ATR14, EMA20/50/200 and a confirmed pivot with two completed bars on each side. A pivot is available only after confirmation. Use a 0.25 ATR buffer as an experimental parameter. Mirror directional rules for shorts. Never assume a fill on the confirmation bar.

|Candidate|Trigger for research|Exit and invalidation|
|---|---|---|
|Gold pullback|4h higher highs/lows, close above EMA200, EMA20 above EMA50, touch support or EMA band and 15m close back above|Stop below confirmed swing minus buffer. Test nearest resistance, prior high and trailing remainder independently.|
|Gold or crypto sweep|Trade through prior range extreme then close back inside and break a confirmed local pivot|Stop beyond sweep extreme plus buffer. Reject insufficient room to opposing structure.|
|Gold or crypto retest|Close beyond prior range, retest within buffer and close on breakout side|Stop behind failed level or retest swing. Cancel on re-entry before fill.|
|Oil compression break|ATR percentile below 25 over preceding 100 bars, then expanding ATR and confirmed breakout with retest|Reject roll discontinuities, gaps, spread spikes and blocked news. Use retest stop.|
|Oil continuation|Aligned daily and 4h direction, 1h structural pullback and renewed close with trend|Stop beyond structure. Test ATR trail against fixed exit.|
|Oil or crypto range|Sideways parent, ADX14 below 19 and efficiency20 below 0.38, rejection of prior boundary|Stop outside range. Compare midpoint and opposite boundary. Invalidate on breakout.|
|Crypto momentum|1h breakout with volume above prior 20-bar median and aligned BTC trend|Compare direct next-bar entry with retest. Use structural stop and time exit.|
|Crypto context|Test pullback baseline, cross-sectional 20-bar relative return and extreme historical funding percentiles independently|Treat funding, OI, BTC dominance and depth as timestamped filters. Reject thin liquidity and control correlated exposure.|

Specify exact fill expiry, slippage, target fractions and trailing rules in versioned run configs before comparison. No discretionary chart labels. Persist every rejection. Macro overlays include DXY, real yields, CPI, FOMC and NFP for gold, and EIA, OPEC+, licensed API and supply shocks for oil. Evaluate ±30 minutes around oil announcements as a hypothesis. Use actual historical publication times, holidays and revisions. No hindsight labels.

## Selection and evidence

Hard vetoes precede scoring. Missing critical data, unsupported instrument, stale quote, abnormal spread, high-impact blackout, unconfirmed parent, invalid stop, inadequate net R or exhausted risk each prevent a recommendation. Test initial weights trend 20, structure 15, entry 15, net R 15, parent 10, liquidity 10, volatility 5, event context 5 and data quality 5. Normalize each component to [0,1] and record reasons. Proposed A+/A/B/C cutoffs 90/80/70/60. Below 60 reject. Never interpret points as probabilities.

Split chronologically with training, validation and untouched holdout. Purge overlapping outcome windows, walk forward, compare a simple trend baseline and no exposure, stress spreads, fees, funding, FX and gaps. Preserve failed trials. Report net expectancy in R, drawdown, profit factor, Sharpe with sampling basis, win rate, payoff, sample count, uncertainty, regime stability, block bootstrap loss streak and ruin probability with the ruin threshold declared. Include rejected, untriggered and unresolved counts outside closed-trade returns.

Exploratory targets from the brief include 200 observations where feasible, profit factor above 1.3, positive out-of-sample expectancy, Sharpe above 1 and average reward/risk above 1.5. Follow stricter repository gates. Run 8–12 weeks of dated forward paper observation with adequate sample size. Neither elapsed time nor passing a metric alone promotes a strategy. Insufficient evidence stays in the research area.

References to revalidate for each study: [CME sizing](https://www.cmegroup.com/education/courses/trade-and-risk-management/proper-position-size), [EIA calendar](https://www.eia.gov/petroleum/supply/weekly/schedule.php), [WGC context](https://www.gold.org/goldhub/research/gold-mid-year-outlook-2026), [momentum research](https://www.aqr.com/insights/research/journal-article/time-series-momentum), [crypto study](https://www.nber.org/papers/w24877). None validates these exact rules.
