# Analysis-only indicators at no extra cost

**Status: proposed specification, maker checked, unreviewed (MP-209, epic MP-208, 30 November 2026).** This card
authorises no build, training, data source, spending or publication. Only the owner's words quoted below are
decisions; everything else is proposed and waits for the owner's answers in [Open decisions](#open-decisions).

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
- Qualification: purged walk-forward folds (ADR-0003), at most two campaigns a month of at most 96 learned fits each,
  192 a month in all; a candidate must beat the strongest simple baseline, then pass 8 scored weeks in shadow before
  the owner can promote it (SCI-05 to SCI-07).
- Indicators already specified in the CAP-02 rules engine: EMA 20/50/200, Wilder RSI-14, MACD 12/26/9, TRIX-15,
  Bollinger 20/2 with %B, ATR-14, realised and EWMA volatility with its percentile, one-year drawdown and 12-1
  momentum; F8 adds the 20/60 moving-average cross and the 20-session breakout, with ADX, stochastic, on-balance
  volume, Ichimoku, Donchian and Keltner as retained extensions (MP-120).

## The proposal in one rule

Each indicator below is shown in one of two ways (proposed):

1. **Descriptive, shown at once.** A measured fact as of the data cutoff: an RSI value, a spread's width in standard
   deviations, a set of what-if weights, an order's share of average volume. It carries its as-of time, its data
   freshness and, where it has one, its past track record with the case count. It is never worded as a probability.
2. **Forecast, shown only after qualification.** Any claim about what happens next ("likely to revert", a return
   range, an event probability) is a forecast. It goes through the existing qualification protocol and the trial
   budget, and shows as a forecast only after the owner promotes it. Until then it is labelled heuristic.

This lets the screens show useful analysis early without spending the trial budget, and keeps MP's rule that no
forecast appears before it has earned its place.

## The indicator families (proposed)

Module ids F9 to F11 and family R3 are proposed names, chosen to sit beside F1 to F8 and R0 to R2.

### F9 Relative value: pairs (MP-210)

- **Inputs:** daily closes already planned. Pairs are named in advance, each within one segment, one market and one
  currency; no search across every possible pair, so the multiple-testing problem stays small.
- **Method:** hedge ratio by least squares on the fit region only; Engle-Granger cointegration test; spread z-score on
  a declared trailing window; half-life from an AR(1) fit on the spread.
- **Shown:** the spread's width in standard deviations, the half-life, the test's p-value and how many pairs were
  tested, and the past cases at a similar width with what followed them and the case count. Overlapping windows are
  grouped as F4 groups them. A pair that fails the test shows as "not related", never as a signal.
- **Forecast form (later):** the probability that the spread narrows within 5, 10 or 20 sessions, qualified as an
  event classifier.

### Mean reversion from RSI and Bollinger (MP-211)

- **Inputs:** the CAP-02 RSI-14 and %B, no new calculation.
- **Method:** readings declared before scoring (proposed: RSI-14 below 30 or above 70; %B below 0 or above 1). For
  each, the past outcome over 5, 10 and 20 sessions for the same listing, compared with that listing's unconditional
  base rate over the same horizon.
- **Shown:** the reading, the past hit rate beside the base rate, and the case count. Labelled heuristic until a
  qualified probability mapping exists; only an independently qualified mapping may turn a rule output into a
  probability (SCI-04).

### F10 Portfolio what-if (MP-212)

- **Inputs:** the owner's holdings from the portfolio ledger and daily prices, in GBP by the shared FX convention.
- **Method:** covariance with a shrinkage estimator (Ledoit-Wolf proposed) on a trailing window (252 sessions
  proposed, matching R0). Three comparators beside the current mix: equal weight, risk parity (equal risk
  contribution) and minimum variance, long-only and fully invested. Plain mean-variance with estimated returns is not
  used, because it amplifies estimation error; MP's own return forecasts may feed it only after they qualify.
- **Shown:** for each mix, volatility, worst drawdown, concentration and the turnover from the current mix. Figures
  are shown twice: on the history the weights were fitted on, which flatters them and says so, and walk-forward, where
  each period's weights use only earlier data.
- **Framing:** a comparison, never an instruction to hold a weight. Every screen carries "Analysis only. MP places no
  orders." Whether this sits inside F7 (contribution experimentation) or as its own module is an open decision.

### Low-volatility factor from prices (MP-213)

- **Inputs:** daily prices; a benchmark where the segment has one.
- **Method:** trailing volatility (252 sessions proposed) and beta against the segment benchmark.
- **Shown:** a percentile within the listing's segment, with window and cutoff. Momentum is already covered by 12-1
  momentum in CAP-02. Value and quality factors are excluded (below).

### R3 Deep-learning challengers on CPU (MP-214)

- **Candidates (proposed, not selected):** a small LSTM on lagged daily features, trained on CPU, and a pretrained
  time-series foundation model used without training (Amazon's Chronos and Google's TimesFM are examples to check;
  licence, version and CPU fit to be confirmed in the ADR). A pretrained model's quantiles can fill the existing
  q10/q50/q90 contract.
- **Qualification:** exactly as R1 and R2: each configuration counts against the trial budget and must beat the
  strongest simple baseline, then pass shadow.
- **Contamination:** a pretrained model may have seen the test years during its pretraining. Its outputs default to
  prospective-only, as the LLM factors do, unless a bounded contamination study supports a narrower claim.
- **Compute:** CPU only, no GPU and no new paid service. Where training runs (the owner's Mac, Lambda, or ARC-04's
  selective SageMaker training) is decided in a new ADR before any training.

### F11 Execution helpers from end-of-day data (MP-215)

- **Inputs:** daily volume and close; volume only where reliable (SCI-03). A listing without reliable volume, such as
  a fund priced by NAV, shows "not applicable".
- **Method:** average daily volume and value traded over 20 and 60 sessions; the planned order as a share of it; when
  the share passes a declared threshold (10% proposed), a split across days that keeps each day under it.
- **Shown:** those figures, with no promise of a fill price. A form that records a planned order says in one sentence
  that MP places no order (lesson 33).

## The Indicators screens (MP-216)

One area per listing, grouped by category (proposed): trend, momentum, mean reversion, volatility and risk, relative
value, factors, events and sentiment, model forecasts, portfolio what-if, and execution helpers. Trend, momentum,
volatility and events reuse indicators already specified; the screens group them, they do not redefine them.

Every card shows the reading, its as-of time and data freshness, its track record with the case count where it has
one, whether it is descriptive or a qualified forecast, and "Analysis only. MP places no orders." Options are drawn on
Prism through `mp-design-first` and the owner picks before any build. The build starts on synthetic data after the
local read API step, like the read-only screens; real figures arrive with PH-03's market data.

## Excluded, and why

| Item | Why it is out |
| --- | --- |
| Value and quality factors | Need fundamentals with India coverage; no approved source, cost unknown (owner, 30 November 2026: no-cost only) |
| Intraday VWAP, bid-ask spread | Need intraday data; Twelve Data gives these markets end of day only (owner: no-cost only) |
| Arbitrage (NSE and BSE, futures and spot, FX triangles) | Gaps close far faster than a manual trade; needs futures data MP does not hold; a stale gap would mislead |
| Market making | Works only as continuous automated quoting against a live order book |
| Reinforcement learning for execution or sizing | Needs the owner's own fill history, which MP never sees; sizing by RL overfits |

## Cost and capacity

- **Money:** no new data source or paid service. Every calculation runs on CPU on daily data. The expected marginal
  cost is about nil, to be confirmed against the cost model in the R3 ADR before any training.
- **Trial budget, the real limit:** descriptive indicators spend none. Each forecast form spends campaigns: the pairs
  reversion classifier, the mean-reversion mapping and the two R3 challengers are four new learned families. If each
  needed one campaign per market for the US, UK and India, that is twelve campaigns, six months at two a month,
  queued behind the R1 and R2 baselines and the seven event kinds already waiting. This is an illustration of the
  arithmetic, not a schedule.

## Open decisions

| Id | Question | Proposed answer |
| --- | --- | --- |
| IND-OD-01 | Is the descriptive-now, forecast-after-qualification split right? | Yes |
| IND-OD-02 | Who names the pairs, and how many? | The owner names them, at most 20, each within one segment |
| IND-OD-03 | Does the portfolio what-if sit inside F7 or as its own module F10? | Its own module, reusing F7's matched comparators |
| IND-OD-04 | Do what-if weights stay on the right side of "no personalised advice" when framed as a comparison? | Yes, as a comparison with no instruction |
| IND-OD-05 | Which R3 candidates, and where does training run? | One small LSTM and one pretrained model; where it runs in the ADR |
| IND-OD-06 | Execution helper threshold for suggesting a split | 10% of average daily volume |
| IND-OD-07 | Keep two campaigns a month, so the new families queue, or raise the budget? | Keep two; descriptive indicators fill the screens meanwhile |
| IND-OD-08 | Build order | Screens design first (MP-216), then MP-211, MP-210, MP-212, MP-213, MP-215; MP-214 last |

## Records this touches

The epic and stories are in Jira (MP-208 to MP-216) and in `trace.json`. The [decision log](ma-reconciliation-2026-11-02/decision-log.md)
records the owner's words. The forecasting specification, the phase-story baseline and the Confluence pages are not
changed by this card: they follow through `mp-plan-sync`, with the owner's yes, once the open decisions are answered.
