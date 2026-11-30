# Analysis-only indicators at no extra cost

**Status: proposed specification, maker checked, unreviewed (MP-209, epic MP-208, 30 November 2026).** This card
authorises no build, training, data source, spending or publication. The owner answered IND-OD-01 to IND-OD-08 on
30 November 2026 ([Owner answers](#owner-answers-30-november-2026)); those answers and the owner's words quoted below
are decisions. Every method, threshold and figure not settled by an answer stays proposed.

## What the owner asked

On 30 November 2026 the owner compared a general list of trading techniques with MP's plans and said:

> "I just need this to provide me analysis and there should screens to show me the details categorized as
> indicators, based on which I will manually place trades on separate system."

Asked "Shall I open an epic and draft this as a proposed spec?", with the choices "everything, with the paid items as
open questions" or "only the no-cost ones", the owner answered "Only the no-cost ones".

So MP stays within its mission (AGENTS.md): it analyses and shows; the owner places any trade by hand on another
system. MP executes no trade, submits no order, holds no broker credential and frames nothing as personalised advice.

## Already fixed, not reopened here

- Data: Yahoo Finance plus Twelve Data Grow 55, Basic for development (ARC-01, reconfirmed 23 November 2026, MP-196).
  Twelve Data gives NSE, BSE and the LSE at end of day. Nothing below needs a new source.
- Ceiling: £100 a month all-in, £70 planned and £30 reserve.
- Models: R0 simple baselines, R1 regularised linear models, R2 bounded boosted trees, and modules F1 to F8
  ([forecasting specification](foundation-specifications-2026-11-02/forecasting/forecasting-specification.md), SCI-04).
- Qualification: purged walk-forward folds (ADR-0003); a candidate must beat the strongest simple baseline, then pass
  8 scored weeks in shadow before the owner can promote it (SCI-05 to SCI-07). The campaign ceiling is the one part
  this card changes: see Cost and capacity.
- Indicators already specified in the CAP-02 rules engine: EMA 20/50/200, Wilder RSI-14, MACD 12/26/9, TRIX-15,
  Bollinger 20/2 with %B, ATR-14, realised and EWMA volatility with its percentile, one-year drawdown and 12-1
  momentum; F8 adds the 20/60 moving-average cross and the 20-session breakout, with ADX, stochastic, on-balance
  volume, Ichimoku, Donchian and Keltner as retained extensions (MP-120).

## Readings, experimental predictions and qualified forecasts

The owner chose to show predictions early, marked experimental, on the Indicators screens only (IND-OD-01 and its
scope question, below). So each indicator shows in one of three ways:

1. **Reading.** A measured fact as of the data cutoff: an RSI value, a spread's width in standard deviations, a set of
   what-if weights, an order's share of average volume. It carries its as-of time, its data freshness and, where it
   has one, its past track record with the case count. It is never worded as a probability.
2. **Experimental prediction.** A claim about what happens next ("likely to revert", a return range, an event
   probability) from a method that has not yet qualified. It appears only on the Indicators screens, labelled
   Experimental, and is scored in a separate experimental record. It stays out of the top-5 ranking, alerts,
   briefings and the official track record.
3. **Qualified forecast.** The same claim after it has beaten the strongest simple baseline and passed 8 scored weeks
   in shadow, and the owner has promoted it. The 8-week rule still decides promotion; showing a prediction as
   experimental is not promotion.

Proposed, not the owner's words: an experimental prediction shows its method, the date it started, its experimental
score so far with the matured count, and the baseline it must beat.

## The indicator families (proposed)

Module ids F9 to F11 and family R3 are proposed names, chosen to sit beside F1 to F8 and R0 to R2.

### F9 Relative value: pairs (MP-210)

- **Inputs:** daily closes already planned. A rule proposes candidate pairs and the owner confirms each (IND-OD-02).
  Proposed rule: same segment, market and currency, ranked by how closely the two prices moved together, at most 20
  proposed. Choosing pairs by past fit makes a test on the same history look better than it is, so (proposed) the
  rule picks on an earlier window and the test and track record use only the later one.
- **Method:** hedge ratio by least squares on the fit region only; Engle-Granger cointegration test; spread z-score on
  a declared trailing window; half-life from an AR(1) fit on the spread.
- **Shown:** the spread's width in standard deviations, the half-life, the test's p-value and how many pairs were
  tested, and the past cases at a similar width with what followed them and the case count. Overlapping windows are
  grouped as F4 groups them. A pair that fails the test shows as "not related", never as a signal.
- **Prediction form:** the probability that the spread narrows within 5, 10 or 20 sessions, shown as experimental
  until it qualifies as an event classifier.

### Mean reversion from RSI and Bollinger (MP-211)

- **Inputs:** the CAP-02 RSI-14 and %B, no new calculation.
- **Method:** readings declared before scoring (proposed: RSI-14 below 30 or above 70; %B below 0 or above 1). For
  each, the past outcome over 5, 10 and 20 sessions for the same listing, compared with that listing's unconditional
  base rate over the same horizon.
- **Shown:** the reading, the past hit rate beside the base rate, and the case count. Any probability drawn from it is
  an experimental prediction until a qualified mapping exists; only an independently qualified mapping may turn a rule
  output into a qualified probability (SCI-04).

### F10 Portfolio what-if (MP-212)

- **Inputs:** the owner's holdings from the portfolio ledger and daily prices, in GBP by the shared FX convention.
- **Method:** covariance with a shrinkage estimator (Ledoit-Wolf proposed) on a trailing window (252 sessions
  proposed, matching R0). Three comparators beside the current mix: equal weight, risk parity (equal risk
  contribution) and minimum variance, long-only and fully invested. Plain mean-variance with estimated returns is not
  used, because it amplifies estimation error; MP's own return forecasts may feed it only after they qualify.
- **Shown:** for each mix, volatility, worst drawdown, concentration and the turnover from the current mix. Figures
  are shown twice: on the history the weights were fitted on, which flatters them and says so, and walk-forward, where
  each period's weights use only earlier data.
- **Framing:** a side-by-side comparison, never an instruction to hold a weight (IND-OD-04). Every screen carries
  "Analysis only. MP places no orders." It is its own module, F10, reusing F7's matched comparisons (IND-OD-03).

### Low-volatility factor from prices (MP-213)

- **Inputs:** daily prices; a benchmark where the segment has one.
- **Method:** trailing volatility (252 sessions proposed) and beta against the segment benchmark.
- **Shown:** a percentile within the listing's segment, with window and cutoff. Momentum is already covered by 12-1
  momentum in CAP-02. Value and quality factors are excluded (below).

### R3 Deep-learning challengers on CPU (MP-214)

- **Candidates:** both, one small LSTM on lagged daily features trained on CPU and one pretrained time-series model
  used without training (IND-OD-05). Which pretrained model is proposed, not selected: Amazon's Chronos and Google's
  TimesFM are examples to check, with licence, version and CPU fit confirmed in the ADR. A pretrained model's
  quantiles can fill the existing q10/q50/q90 contract.
- **Qualification:** exactly as R1 and R2: each configuration counts against the trial budget and must beat the
  strongest simple baseline, then pass shadow.
- **Contamination:** a pretrained model may have seen the test years during its pretraining. Its outputs default to
  prospective-only, as the LLM factors do, unless a bounded contamination study supports a narrower claim.
- **Compute:** CPU only, no GPU and no new paid service. Where it runs, in the owner's words (IND-OD-05b): "Locally on
  MAC if AWS is costly for this, then later live on AWS (we can decide later based on expected monthly pricing". The
  ADR, written before any training, prices the AWS option per month so the owner can make that later call; until
  then, campaigns run on the owner's Mac with the code, data hash and versions recorded (proposed).

### F11 Execution helpers from end-of-day data (MP-215)

- **Inputs:** daily volume and close; volume only where reliable (SCI-03). A listing without reliable volume, such as
  a fund priced by NAV, shows "not applicable".
- **Method:** average daily volume and value traded over 20 and 60 sessions; the planned order as a share of it; when
  the share passes 10% of average daily volume (IND-OD-06), a split across days that keeps each day under it.
- **Shown:** those figures, with no promise of a fill price. A form that records a planned order says in one sentence
  that MP places no order (lesson 33).

## The Indicators screens (MP-216)

One area per listing, grouped by category (proposed): trend, momentum, mean reversion, volatility and risk, relative
value, factors, events and sentiment, model forecasts, portfolio what-if, and execution helpers. Trend, momentum,
volatility and events reuse indicators already specified; the screens group them, they do not redefine them.

Every card shows the reading, its as-of time and data freshness, its track record with the case count where it has
one, whether it is a reading, an experimental prediction or a qualified forecast, and "Analysis only. MP places no
orders." Options are drawn on Prism through `mp-design-first` and the owner picks before any build. The screens'
design comes first (IND-OD-08). The build starts on synthetic data after the local read API step, like the read-only
screens; real figures arrive with PH-03's market data.

## Excluded, and why

| Item | Why it is out |
| --- | --- |
| Value and quality factors | Need fundamentals with India coverage; no approved source, cost unknown (owner, 30 November 2026: no-cost only) |
| Intraday VWAP, bid-ask spread | Need intraday data; Twelve Data gives these markets end of day only (owner: no-cost only) |
| Arbitrage (NSE and BSE, futures and spot, FX triangles) | Gaps close far faster than a manual trade; needs futures data MP does not hold; a stale gap would mislead |
| Market making | Works only as continuous automated quoting against a live order book |
| Reinforcement learning for execution or sizing | Needs the owner's own fill history, which MP never sees; sizing by RL overfits |

## Cost and capacity

- **Money:** no new data source or paid service. Every calculation runs on CPU on daily data, and campaigns run on
  the owner's Mac until the owner decides on AWS.
- **Campaigns:** the owner raised the limit to four campaigns a month for all campaigns (IND-OD-07 and its scope
  question): up to 96 fits each, 384 fits a month across dev and prod. This replaces POLICY-008's two campaigns and
  192 fits. Each campaign keeps its six training instance-hours, and the owner raised the AWS bound to 24
  instance-hours a month (owner, 30 November 2026, "Raise AWS to 24 hours"), up from 12. In Virginia that adds $1.38
  (£1.32) a month: the AWS run rate becomes £19.97 ($20.80), leaving £2.03 of the £22 AWS share.
- **The £60 warning:** with 24 hours, Claude option A with the top-5 scan at its cap is £61.05 a month, £1.05 past
  the £60 warning (it was £59.73, 27p under), and the adverse-FX month with option A is £61.34. The owner accepted
  that ("Go to 24, accept the warning"). Ordinary months are £47.81 with Claude off and £56.05 with option A, all
  inside the £70 plan and below the £75 reduce mark.
- **The pass bar:** the option the owner picked says the bar is tightened for the extra tries. How is proposed: the
  2% hurdle and the paired 95% block interval stay, and a campaign's comparison accounts for every alternative tried
  across the month, not only within the campaign.
- **Queue:** readings spend no campaigns. The pairs reversion classifier, the mean-reversion mapping and the two R3
  challengers are four new learned families. If each needed one campaign per market for the US, UK and India, that is
  twelve campaigns, three months at four a month, sharing the queue with the R1 and R2 baselines and the seven event
  kinds. This is an illustration of the arithmetic, not a schedule.

## Owner answers, 30 November 2026

Asked on question cards in chat. A pick's option text is not the owner's own reasoning (lesson 42). Six picks are the
Recommended option; the owner chose otherwise on IND-OD-01, IND-OD-02 and IND-OD-07, and wrote an own answer on
IND-OD-05b.

- IND-OD-01, 30 November 2026 (MP-209): the owner picked "Predictions early, marked experimental". The option read: "Unqualified predictions also show, labelled experimental. Faster to see, but you would be reading claims MP has not tested."
- IND-OD-01 scope, 30 November 2026 (MP-209): the owner picked "Indicators screens only (Recommended)". The option read: "They appear only on the Indicators screens, labelled Experimental, and are scored in a separate experimental record. They stay out of the top-5 ranking, alerts, briefings and the official track record. The 8-week rule still decides promotion."
- IND-OD-02, 30 November 2026 (MP-209): the owner picked "A rule proposes, I confirm". The option read: "MP suggests pairs from the same segment with the closest past price relationship; you approve each. Picking by past fit makes the test look better than it is, so the results are discounted for it."
- IND-OD-03, 30 November 2026 (MP-209): the owner picked "Its own module, F10 (Recommended)". The option read: "A separate module that reuses F7's matched comparisons. Keeps F7 about contribution policies and lets the what-if change on its own."
- IND-OD-04, 30 November 2026 (MP-209): the owner picked "Side-by-side comparison (Recommended)". The option read: "Shows each mix's weights with its volatility, worst drawdown, concentration and turnover from your mix. Never says 'hold X%'. Stays inside the current rule."
- IND-OD-05, 30 November 2026 (MP-209): the owner picked "Both: small LSTM + pretrained (Recommended)". The option read: "One small LSTM trained on daily data, and one pretrained time-series model (such as Chronos or TimesFM) used without training. Two families, so double the test budget."
- IND-OD-05b, 30 November 2026 (MP-209): the owner wrote "Locally on MAC if AWS is costly for this, then later live on AWS (we can decide later based on expected monthly pricing".
- IND-OD-06, 30 November 2026 (MP-209): the owner picked "Above 10% of daily volume (Recommended)". The option read: "Above this share an order starts to move the price noticeably. MP suggests a split that keeps each day under 10%."
- IND-OD-07, 30 November 2026 (MP-209): the owner picked "Raise to four a month". The option read: "Doubles test throughput, so new families qualify sooner. More fits means more chances of a lucky pass, so the bar must account for it, and compute use doubles."
- IND-OD-07 scope, 30 November 2026 (MP-209): the owner picked "All campaigns (Recommended)". The option read: "One rule: four campaigns a month, up to 96 fits each, 384 fits a month across dev and prod. It replaces the two-campaign ceiling (POLICY-008) everywhere, and the pass bar is tightened for the extra tries."
- IND-OD-08, 30 November 2026 (MP-209): the owner picked "Screens design first (Recommended)". The option read: "Design the Indicators screens (MP-216) and you pick one. Then mean reversion (MP-211), pairs (MP-210), portfolio what-if (MP-212), low-volatility (MP-213) and execution helpers (MP-215). Deep learning (MP-214) comes last. This follows MP's design-before-build order."

## Records this touches

The epic and stories are in Jira (MP-208 to MP-216) and in `trace.json`. The [decision log](ma-reconciliation-2026-11-02/decision-log.md)
records the owner's words.

IND-OD-07 changed a standing rule, POLICY-008. With the owner's yes ("Yes, apply both", 30 November 2026) every record
that states the campaign ceiling or the costs built on the training hours was changed on this branch (lesson 4): the
root documents, the forecasting specification with its evaluation protocol, model catalogue, open decisions and
acceptance cases, the cost specification, model, acceptance cases and checkers, the policy discussion, the policy
evidence register, the MP-10 month-by-month calculator and its evidence, the PH-04 story record, the Confluence
generator and its pages, the Lucid drawings, the motion GIFs, the Market Agent and architecture explainer pages, and
the design pages and built web screens that show the month. IND-OD-01's experimental display is in the evaluation
protocol's live display policies. Dated records keep their history: the signed baseline sign-off pack, the
5 November question pack, the 2 November handover, the 3 November Region pack and the review records.
