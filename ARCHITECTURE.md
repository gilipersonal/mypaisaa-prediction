<div align="center">

<img src="docs/brand/mark-small.svg" width="40" height="40" alt="Mypaisaa Prediction mark">

# Mypaisaa Prediction: Architecture

**Proposed architecture, from the owner-selected directions ARC-01 to ARC-12 (2 November 2026). Nothing here is deployed.**

[README](README.md) · [Tech stack](TECH-STACK.md) · [Lucid: the system on AWS](https://lucid.app/lucidchart/65667c0c-9413-4c63-863d-a60b6e67ba26/edit)

</div>

---

> [!NOTE]
> Every element on this page carries one of five status labels, and only evidence moves a label forward:
> **Proposed**, **Owner-selected**, **Approved architecture**, **Implemented**, **Deployed and verified**.
> Today the baseline's structure and the twelve directions, as refined by the owner's later answers, are Approved
> architecture (owner sign-off, 3 November 2026, MP-20); the detailed contracts and the open items below stay Proposed
> or open, and the only Implemented code is the
> FastAPI health route and sample SSE stream. Where this page and an owner decision differ, the decision wins:
> current owner instructions, then the [policy answers](docs/planning/foundation-policy-discussion-2026-11-02.md),
> then the [selected directions](docs/planning/ma-reconciliation-2026-11-02/direction-summary.md), then the drafts.

## Contents

1. [The four rules](#1-the-four-rules)
2. [The system on AWS](#2-the-system-on-aws)
3. [Four journeys through it](#3-four-journeys-through-it)
4. [Components](#4-components)
5. [Records](#5-records)
6. [Forecasting](#6-forecasting)
7. [Claude and the agents](#7-claude-and-the-agents)
8. [API and events](#8-api-and-events)
9. [Identity, security and retention](#9-identity-security-and-retention)
10. [Operations and cost](#10-operations-and-cost)
11. [Clients](#11-clients)
12. [The twelve directions](#12-the-twelve-directions)
13. [What is still open](#13-what-is-still-open)
14. [Diagram sources](#14-diagram-sources)

## 1. The four rules

1. **Numbers come from code and models, words from Claude.** The ledger, returns, XIRR and risk are Python. Forecasts
   are numerical models. Claude extracts and explains, and every figure it uses comes from a versioned tool result.
2. **Every forecast is frozen, then graded.** Append-only records: a correction is a new version, an outcome is a new
   record, and the original forecast is never rewritten.
3. **Nothing changes without the owner.** One controlled writer commits to the ledger, and only an exact change the
   owner approved. A challenger model is promoted only by the owner, with its evidence. Bounded self-correction
   (owner, 3 November 2026): code, never an agent, makes small calibration and weighting adjustments inside bands the
   owner approves in advance, with automatic rollback if scores worsen; anything outside a band waits for the owner.
4. **It cannot trade.** No broker credentials, no order path, no personalised advice.

## 2. The system on AWS

[![The system on AWS, Lucid page 1: two doors, CloudFront, Cognito, API Gateway, FastAPI on Lambda, DynamoDB, the Scheduler, SQS, durable workflows, Claude route workers, data workers, private S3, SageMaker and an inference Lambda, with numbered flows](docs/diagrams/mp-architecture-2026-11-02/01-system-on-aws.png)](https://lucid.app/lucidchart/65667c0c-9413-4c63-863d-a60b6e67ba26/edit)

<sub>Lucid page 1 of 9, native AWS 2024 shapes. [Open it in Lucid](https://lucid.app/lucidchart/65667c0c-9413-4c63-863d-a60b6e67ba26/edit) · [manifest](docs/diagrams/mp-architecture-2026-11-02/manifest.json) · [the script that drew it](docs/diagrams/mp-architecture-2026-11-02/lucid_spec.py).</sub>

The shape is serverless and small on purpose: nothing runs when nobody is asking, which is how a £100 all-in month
stays possible. Two AWS accounts, dev and prod, have the same shape (ARC-11). There is no NAT Gateway, load balancer,
RDS or always-on endpoint; any of those needs a costed ADR first.

| Layer | Services | Status |
| --- | --- | --- |
| Doors | SvelteKit PWA served by CloudFront from S3; SwiftUI app in a React Native shell | Owner-selected |
| Edge and identity | API Gateway (HTTPS and SSE), Cognito with Google and passkeys; Sign in with Apple waits for the paid Apple Developer Program (owner, 3 Nov 2026) | Owner-selected |
| API | FastAPI on ordinary Lambda, `/api/v1` | Starter implemented locally; Lambda Owner-selected |
| Work | EventBridge Scheduler, SQS with dead-letter queues, Lambda Durable Functions in Python | Owner-selected |
| Claude | One Lambda worker per task route, calling the Anthropic API through the Python client SDK | Owner-selected |
| Models | SageMaker CPU training jobs, capped; approved artefacts served from a Lambda | Owner-selected |
| Records | DynamoDB (ledger, forecasts, audit) and private, encrypted S3 (sources, artefacts, evidence) | Owner-selected |
| Operations | CloudWatch and X-Ray, CloudTrail; secrets in SSM Parameter Store (owner-selected) | Proposed |
| Outside AWS | Anthropic API; Yahoo Finance and Twelve Data Grow | Owner-selected |

## 3. Four journeys through it

<div align="center">

<img src="docs/motion/system-flow.gif" width="900" alt="Animation: four journeys light up in turn across the system: opening the app, importing a statement, the daily forecast, and asking why">

<sub>One system, four journeys. An explainer, not live traffic. <a href="docs/motion/system-flow.png">Still image</a>.</sub>

</div>

The numbers in brackets match the numbered flows on the Lucid page.

[![Importing a statement, Lucid page 5: the lanes from owner to ledger](docs/diagrams/mp-architecture-2026-11-02/05-importing-a-statement.png)](https://lucid.app/lucidchart/65667c0c-9413-4c63-863d-a60b6e67ba26/edit)

<sub>Lucid page 5. Importing a statement, lane by lane.</sub>


| Journey | Path | What holds |
| --- | --- | --- |
| **Open the app** | Door → CloudFront and S3 (1) → Cognito sign-in (2) → API Gateway (3) → FastAPI (4) → DynamoDB (5) | Reads pin one complete published version of the ledger and forecasts. SSE carries short notices only; the client then re-reads durable state. |
| **Import a statement** | Door → API → private S3 → durable workflow (7) → Claude extraction with no tools (8) → proposal → owner approval → controlled writer (14) | The file is quarantined first. An extraction is a draft until the owner approves the exact change. S3 and DynamoDB share no transaction, so a commit is idempotent and resumable. |
| **The daily forecast** | Scheduler (6) → SQS → data workers (10) → market data → S3 → workflow → inference Lambda → DynamoDB (13) | Prices are stamped and checked for rights and freshness. Inputs freeze at the cutoff. Only approved artefacts run. |
| **Ask why** | Door → API → Claude route worker → Anthropic API (9) → read-only tools over DynamoDB → answer | Every figure in the answer comes from a tool result. Source text is data, never an instruction. |

The daily window, chosen 2 November 2026 and still to be proven against real sources, runs from the market close:
collection starts at +15 minutes, a retry for missing data starts at +40, the cutoff freezes at +60, and forecasts are issued by +75. Quote and risk checks every
30 minutes are a separate, lighter path and never produce a formal forecast.

## 4. Components

| Component | Job | Technology | Status |
| --- | --- | --- | --- |
| API | Authenticated commands, read models, bounded SSE, job admission | FastAPI on Lambda, Pydantic schemas at every boundary | Starter implemented |
| Ledger | Transactions, holdings, cash, reconciliation, XIRR | DynamoDB through one controlled write service | Owner-selected; atomicity proof pending |
| Imports | CSV, Excel, PDF, screenshot and manual input to an approved commit | S3 quarantine, durable workflow, tool-free extraction, owner approval | Owner-selected |
| Market data | Provider adapters, symbol mapping, quality flags, quotas | Data worker Lambdas, Yahoo and Twelve Data | Owner-selected; rights per listing unverified |
| Forecast engine | Features, walk-forward training, calibration, scoring | Python with scikit-learn-style pipelines, SageMaker CPU jobs | Owner-selected |
| Prediction registry | Frozen forecasts, model runs, cutoffs, outcomes, approvals | Append-only DynamoDB records with S3 artefacts | Proposed |
| Research and chat | Cited research, extraction, explanations, chat | Claude route workers with a shared bounded runner | Owner-selected |
| Evaluation | Agent scenarios, transcripts, replays, scored reports | Inspect AI and deterministic checks | Owner-selected |
| Admin | Files, audit, runs, models, approvals, costs, incidents, identity | Full journeys specified before the first build (ARC-08) | Owner-selected |

## 5. Records

Every record carries its source, its timestamps and a version. Market observations store the provider, the symbol
mapping, the source time, the ingestion time and quality flags, and are validated before they are kept.

[![The core records, Lucid page 8](docs/diagrams/mp-architecture-2026-11-02/08-records.png)](https://lucid.app/lucidchart/65667c0c-9413-4c63-863d-a60b6e67ba26/edit)

<sub>Lucid page 8. The data model. PROPOSED.</sub>


| Record | Holds |
| --- | --- |
| Instrument | Internal ID, asset class, provider symbols, exchange, currency, active state |
| Market observation | Instrument, provider, source and received times, interval, values, quality flags |
| Transaction | Immutable ID, account and import batch, instrument, quantity, price, fees, currency, dates, source |
| Import | Object version and hash, row or page evidence, extractor version, preview hash, approval, commit or reversal |
| Feature set | Version, data cutoff, definition hash, universe, storage reference |
| Model run | Training cutoff, feature set, folds, parameters, metrics, calibration, artefact hash |
| Prediction | Model run, instrument, as-of, data cutoff, target, horizon, distribution or probability, calibration, explanation references, version |
| Outcome | Prediction, realised value and time, scoring method, metrics, version |
| Research item | Source, publisher and date, retrieval time, claims, citations, agent run |
| Job, audit and approval | Owner and environment, run IDs, attempts, terminal state, versions, approval evidence |
| Cost record | Request, environment, feature, model, reserved and actual spend, price and FX version, reconciliation |

## 6. Forecasting

[![The forecast pipeline, Lucid page 3: data, cutoff, features, walk-forward training on SageMaker, the registry, shadow, owner promotion, daily inference and outcome scoring](docs/diagrams/mp-architecture-2026-11-02/03-forecast-pipeline.png)](https://lucid.app/lucidchart/65667c0c-9413-4c63-863d-a60b6e67ba26/edit)

<sub>Lucid page 3. From data to a scored outcome.</sub>


**What is forecast.** Each target, horizon, currency and market kind is its own task with its own eligibility:
the next day, 5, 10 and 20 trading days, and 3, 6 and 12 calendar months. A month anniversary that is not a trading
day rolls back to the preceding valid session. Separate 3 and 5 year scenarios use templates with editable
assumptions and claim no likelihood.

**How models earn trust.** Never a random split. Walk-forward folds with a purge and embargo sized to the horizon,
every transform, imputer and calibrator fitted inside its training fold, and labels used only once they have matured.

| Rung | Models | To pass |
| --- | --- | --- |
| R0 baselines | Rules, zero return, trailing events, empirical distributions | Correct semantics, chronological comparison |
| R1 regularised | Ridge for returns, logistic for events | Fold-local transforms, purging, matured labels, justified calibration |
| R2 challengers | Histogram gradient-boosted return, quantile and event models | Beat the baseline with uncertainty and coverage, then shadow, then owner promotion |

Scores report hit rate alongside calibration, error, interval coverage, turnover and the benchmark. Ranked actions
combine growth, protection and opportunity at 35, 40 and 25, and only when all three are eligible; a missing score is
neither zero nor a reason to reweight. Training is capped at four campaigns a month across dev and prod, each at most
96 fits and six training-instance hours, 384 fits and 24 instance-hours a month in all (owner, 30 November 2026,
MP-209; this replaces two campaigns). Indicator predictions that have not qualified show only on the Indicators
screens, labelled Experimental, and never in the ranking, alerts, briefings or the track record (MP-208).

**Event and analog research (F4), owner, 3 November 2026:** the first event wave covers all seven event kinds: rate
surprises, inflation surprises, tariffs, conflict, earnings, OPEC+ decisions and elections, across the US, UK and India,
each qualifying on its own evidence. The similar-days search runs over every eligible session since 2015, about ten
years. Both supersede the narrower proposals in the foundation forecasting specification (earnings first, a
756-session lookback), which took them on in the MP-20 consolidation (3 November 2026). MP203-09, 24 November 2026 (MP-203): the owner picked "All seven, gaps shown" (pressed on the page). The option read: "All seven stay the target. A kind that no checked source covers shows as no source yet, and informs no forecast until one qualifies."

**Gold and silver valuation days (24 November 2026, MP-203):** MP203-10, 24 November 2026 (MP-203): the owner picked "The provider's bar days" (pressed on the page). The option read: "Each day the provider publishes a daily bar is a valuation day. A missing bar is recorded as missing, never filled."

**Learning and release rules, owner, 3 November 2026:** code, never an agent, makes bounded self-corrections: a
forecast's probabilities may shift at most 5 percentage points a week, and how much a signal counts at most 10% a
month; anything larger waits for the owner, and an adjustment rolls back automatically if scores worsen. A new model,
and any change to the rules, runs 8 weeks in shadow before the owner can approve it; a week that cannot be scored (a
data outage, a holiday week) pauses that count, and for the 3, 6 and 12-month horizons the 8 weeks check clean running
and calibration on what has matured while walk-forward history carries the accuracy evidence. A promoted model is on
probation for 4 live weeks and reverts after 2 bad weeks; after that, scoring worse than the previous approved model
for 4 weeks running reverts it automatically. Switching forward or restarting a paused forecast needs the owner's yes.
The rules-versus-models split is shown from launch, and an F7 contribution policy only after it beats simple rules for
8 weeks; both are labelled experimental.

**The owner's answers on the trial and probation, 24 November 2026 (MP-203):** MP203-04, 24 November 2026 (MP-203): the owner picked "Pairs when there are any" (pressed on the page). The option read: "A 3-month model is judged on any pairs that mature in its 4 weeks, from forecasts it made in shadow, and is checked for clean running too. With no pairs, clean running only." MP203-05, 24 November 2026 (MP-203): the owner picked "Once, as a standing rule" (pressed on the page). The option read: "You approve once that for range tasks the strongest simple range baseline stands in for the rules. Each promotion screen names it, and you still approve every promotion." MP203-06, 24 November 2026 (MP-203): the owner picked "Confirm: no hurdle, no interval" (pressed on the page). The option read: "A lower average score than each comparator on the same matured forecasts is enough in the trial. The 2% hurdle and the 95% interval stay in the walk-forward test only."

<div align="center">

<img src="docs/motion/learning-loop.gif" width="760" alt="Animation: a dot travels a loop of six steps, record, wait, score, propose, shadow, and you approve, then a badge reads promoted with its evidence">

<sub>Self-learning means this loop, with the owner as the gate for new models and anything outside the approved bands. <a href="docs/motion/learning-loop.png">Still image</a>.</sub>

</div>

## 7. Claude and the agents

[![Claude routes and the batch lane, Lucid page 4](docs/diagrams/mp-architecture-2026-11-02/04-claude-routes-batching.png)](https://lucid.app/lucidchart/65667c0c-9413-4c63-863d-a60b6e67ba26/edit)

<sub>Lucid page 4. Which route runs which model, live or batched.</sub>


Claude runs on Anthropic, called through the official Python client SDK in an explicit, server-controlled loop: not
Bedrock, and not the Agent SDK. Each task route (extraction, research, structured factors, explanations and
briefings, chat) is its own Lambda worker sharing one bounded runner, so each keeps its own context, tools and
budget.

**Models per route (ARC-06b, Owner-selected 2 November 2026):** Haiku 5.5 triages every news, filing and calendar
item and prepares model inputs; Opus 5.5 analyses at most three material events a day; Sonnet 5.5 answers chat, writes
explanations and the 07:30 briefing (on weekdays: MP40-Q11b "Weekdays only", 5 November 2026), and grades evaluations. Triage, event analysis, model inputs and eval grading run
overnight through the Message Batches API at half price; anything a person waits for runs live. Each route must pass
its evaluation before it is switched on, and Opus keeps event analysis only if it beats Sonnet there.
[The card](docs/planning/claude-models-and-batching-2026-11-02.md) has the costs and rules.

[![Who may do what, Lucid page 2: a table of five actors against six actions, with refusals shaded rose](docs/diagrams/mp-architecture-2026-11-02/02-who-may-do-what.png)](https://lucid.app/lucidchart/65667c0c-9413-4c63-863d-a60b6e67ba26/edit)

<sub>Lucid page 2. Authority is enforced in code, not asked of a prompt.</sub>

- Tools are allowlisted and read-only by default, with typed schemas and per-call budgets for time, tokens and steps.
- Files, pages and tool output are untrusted data. Extraction runs with no tools and no write authority.
- Agents cannot write the ledger, publish or change a forecast, promote a model, read secrets or trade.
- Inspect AI organises the evaluations: deterministic checks and replays first, budgeted live checks and
  human-calibrated judges later. Runtime guardrails and numerical forecast validation are separate evidence.

## 8. API and events

All routes live under `/api/v1`. Responses are Pydantic schemas, never storage records.

| Route family | Purpose |
| --- | --- |
| `health` | Liveness and non-sensitive dependency status (implemented) |
| `instruments`, `prices` | The instrument catalogue, price history with freshness |
| `portfolio`, `imports` | Preview, approval, commit and reversal; holdings and reconciliation |
| `predictions` | Current and past forecasts, outcomes, model provenance |
| `research`, `conversations`, `jobs` | Cited briefings, chat, task state and confirmations |
| `costs`, `audit`, `settings` | Spend by environment, activity, protected controls |
| `stream` | Authenticated server-sent events (a sample stream is implemented) |

SSE is one-way and carries only an event ID, a type, a time and a resource reference: never holdings, credentials,
provider payloads or model artefacts. It sends heartbeats, resumes from the last event ID where it can, and the
client always re-reads the durable record. On AWS, response streaming needs a REST API proxy integration in stream
mode and a Lambda streaming adapter; that is still to be proven. The starter's stream has no authentication or
durable replay. Proposed (MP-36): every error response carries a code, a message, the `request_id` and the
`trace_id`.

## 9. Identity, security and retention

[![Identity and step-up, Lucid page 6](docs/diagrams/mp-architecture-2026-11-02/06-identity-step-up.png)](https://lucid.app/lucidchart/65667c0c-9413-4c63-863d-a60b6e67ba26/edit)

<sub>Lucid page 6. Sign-in, recovery and step-up.</sub>


- **Sign-in:** Cognito with Google and passkeys, verified owner linking and two independent recovery paths. Sign in
  with Apple waits for the paid Apple Developer Program, which the owner has not bought for now (3 November 2026).
  Sensitive actions need a fresh, strong sign-in (ARC-07). Which acts, 5 November 2026 (MP-184): OWN-39 "Anything that writes or widens": the option read "Every act that changes a record, widens what MP may do or opens an original needs a fresh sign-in; reading and stopping do not. Both times are set from measured proof before the identity phase ends." Both times (how recent a sign-in must be, and how fast a revoke works) stay
  open until then.
- **Approvals:** a financial approval allows 15 minutes to start the exact commit; an export link allows new
  downloads for one hour.
- **Secrets:** in SSM Parameter Store (SecureString) or the iOS Keychain only; never in git, logs, fixtures, screenshots or errors.
- **Data:** encrypted storage, private S3 origins, per-environment authority, rate limits on sign-in and expensive
  routes, CSRF protection on cookie sessions, and logs scrubbed of values and provider responses.
- **Retention:** core financial and decision records for the life of the account, subject to deletion; originals
  for a renewable 24 months; operational logs 14 days, rich traces 30 days, run summaries 90 days.

## 10. Operations and cost

Every run records its trigger, model calls, tokens, cost, tools and outcome. One trace follows a request from the door
to the model. Proposed (MP-36): that one trace covers the hops a person waits on; queued, resumed, scheduled and
batched work starts a new trace joined by business ids and span links, and Activity stays complete when a span is missing
(PL-12). The planned dashboard separates dev from prod and shows estimates, credits and reconciled billing, with
the lag stated: internal estimates live, Anthropic usage every six hours, AWS billing daily.

The ceiling is £100 a month all-in, planned as £70 of operation and a £30 reserve, warning at £60, reducing optional
work at £75 and pausing it at £85. These controls cannot stop every AWS charge instantly, so hard caps on requests,
concurrency, timeouts and retention back them. With the owner's choices a month is about £47.81, or £56.05 with Claude on,
plus up to £5 for the top-5 scan (at most £61.05, which passes the £60 warning; the owner accepted that with 24 training
hours a month on 30 November 2026, MP-209);
[TECH-STACK.md](TECH-STACK.md#9-monthly-cost) shows the earlier drafts and why Grow 55 fits.

**The owner's cost picks, 5 November 2026 (MP-184):** OWN-36 "Cut in a set order": the option read "Code cuts backfills first, then challenger models, then Claude jobs, and says which step it reached." OWN-25 "Daily forecasts keep running": the option read "At £85 optional paid work stops and daily forecasts carry on. Cost paused shows only where a forecast needs that paid work." MP40-Q6 "Approve all three": the option read "Past 36 hours relevant optional work waits. Credit counts only with proof under 30 minutes old. The £15 above the £85 pause stays for sign-in, ledger reads, audit and recovery." The owner, 5 November 2026 (MP-184), asked whether daily forecasts run inside the £15 kept above £85: "Yes, add them". The list of what the £15 covers now also holds daily forecasts.
OWN-04 "Approve paid Claude at launch": the option read "You approve paid use, so chat, research and explanations can run from day one, each route after passing its evaluation." Picking it does not turn Claude on: paid calls still need the owner's explicit word when the time comes. MP40-Q5 "Adopt the key": the option read "The prod collector alone reads it from secure storage every six hours and fills the Claude line. Ready stands." The key's price, and whether the account can have one, are unverified.

**No customer VPC at launch (5 November 2026, MP-184):** MP40-Q7 "Stay with no private network": the option read "Sign-in, permissions and each worker's allowed hosts stay the controls, with no VPC." The optional lockdown steps stay costed on the
perimeter page.

**Production releases (24 November 2026, MP-203):** MP203-08, 24 November 2026 (MP-203): the owner picked "An environment replaces route A" (pressed on the page). The option read: "A merge to main starts the release, which waits in the production environment for your approval." It replaces route A, a release workflow the owner
alone dispatched, which the owner chose on 3 November 2026 because GitHub's Free plan could not enforce a prod approval
while the repository was private (PL-11, MP-30). The repository is public since 24 November 2026, where GitHub Free
offers environments with required reviewers. Administrators can bypass environment rules by default (recorded 24 November 2026). Proposed: the prod role trusts only that environment, checked against GitHub's documentation before build. It costs £0 while the repository is public; on a private repository required reviewers would need GitHub Enterprise, about £20.16 a user a month (recorded 3 November 2026).

**MP-29 (2 November 2026):** Virginia (us-east-1) is owner-selected. On 3 November 2026 the owner chose Terraform for every AWS change,
SSM Parameter Store for secrets, and Organizations with all features plus a cost-guard SCP. On 5 November 2026 (MP-184) three
more policies joined it (keep CloudTrail on, deny root actions, forbid leaving the organisation): MP40-Q4 "Add all three": the option read "The three policies join the cost guard in Terraform, and they bind the dev and prod accounts." The owner also approved N0 (no VPC, with an empty
N1 scope), a read-only management-account role for the cost collector, global Claude inference at the standard price,
and the existing domain, mypaisapp.com. Proposed: a boundary matrix for every role
([region, network and envelope](docs/planning/region-network-2026-11-03/README.md)).

[![Environments and delivery, Lucid page 7](docs/diagrams/mp-architecture-2026-11-02/07-environments-delivery.png)](https://lucid.app/lucidchart/65667c0c-9413-4c63-863d-a60b6e67ba26/edit)

<sub>Lucid page 7. Two accounts of the same shape, and the CI checks as they stood before MP-35 added Plan sync and Confluence receipts.</sub>

## 11. Clients

- **Web:** a prebuilt, static SvelteKit PWA on S3 and CloudFront. Private data and commands go through the
  authenticated FastAPI (ARC-10). Holdings first, with the top 5 per segment below (owner, 3 November 2026), chat to explain.
- **Apple:** SwiftUI owns the iOS and iPadOS screens, persistence, widgets, Keychain and notifications. The React
  Native shell owns cross-platform navigation and typed bridge contracts only.
- **Owner decisions, 5 November 2026 (MP-184):** MP40-Q12a "Your own devices only": the option read "Support and test the iPhone and iPad you own, at the iOS they run. You give the models." MP40-Q12b "Any window width": the option read "The Apple app lays out by window width, so a narrow iPad window uses the phone layout." MP40-Q13 "Widgets and share first": the option read "Widgets and statement sharing come at launch, and Spotlight, Siri and Live Activities are recorded as later."
  MP40-Q12c "Both keep the five": the option read "A browser keeps the same five kinds, each with its age, as the web frames draw now." OWN-37 "Saved copy also times out": the option read "The copy clears on the next connection, and the app also stops showing it after a set time without reaching the server. You choose the time." Still open: the models, the time-out's one value, how a browser protects its offline copy
  (it needs an architecture answer before build), and whether widgets and statement sharing work on free seven-day builds.
- **Owner decisions, 24 November 2026 (MP-203):** MP203-01, 24 November 2026 (MP-203): the owner picked "Same rule, same time" (pressed on the page). The option read: "The browser's copy clears on its next connection and stops showing after the same time-out as the Apple app. One value, which you still set." MP203-07, 24 November 2026 (MP-203): the owner picked "Widen three existing stories" (pressed on the page). The option read: "MP-47 gains the unlock step, MP-107 the factsheet reader and MP-163 the two builds." So MP-47 carries the local unlock step, MP-107
  the factsheet reader and MP-163 the widget and share-sheet builds, and the baseline stays at 136 stories. MP203-11, 24 November 2026 (MP-203): the owner picked "Build and unit tests in CI" (pressed on the page). The option read: "Each pull request that touches the Apple app builds it and runs XCTest on a free macOS runner. Maestro journeys and real-device builds stay on your Mac."
- **Owner decisions, 3 November 2026 (MP-39):** the owner's holdings plus the top 5 per segment (US large caps and
  tech, India Nifty 50 and midcap, ETFs as one top 5 each for the US, UK and India, gold and silver) from a curated
  universe of about 150; new markets and
  watch-only listings added from chat after a coverage check and the owner's confirm; the Apple app as free local
  builds for now, with notifications through Web Push.
- **Both:** accessible and responsive, and never hide risk, staleness or a provider's status behind a spinner.
- **Owner-selected 3 November 2026 (MP-177):** WCAG 2.2 Level AA as the accessibility standard for web, iPhone and iPad.

## 12. The twelve directions

| Card | Area | Selected |
| --- | --- | --- |
| ARC-01 | Source rights and budget | Keep Yahoo and Twelve Data Grow; verify uses, investigate gaps |
| ARC-02 | Ledger and imports | DynamoDB and S3, with one controlled write service |
| ARC-03 | Durable workflows | Lambda Durable Functions in Python, not Step Functions |
| ARC-04 | ML training and serving | Selective SageMaker training, portable Lambda inference |
| ARC-05 | Experiments and calibration | Baselines first, then bounded challengers |
| ARC-06 | Claude routes | A separate Lambda worker for each task route |
| ARC-07 | Identity and step-up | Cognito with assurance and freshness checks |
| ARC-08 | Admin, audit, retention, recovery | Every admin journey specified before the first build |
| ARC-09 | Guardrails and evaluation | Inspect AI with deterministic checks |
| ARC-10 | Client rendering | Static SvelteKit PWA with authenticated FastAPI |
| ARC-11 | Environments | Separate dev and prod AWS accounts |
| ARC-12 | Documentation freeze | Architecture-area specs linked to phases and stories |
| ARC-06b | Claude models and batching | Haiku triage, Opus event analysis, Sonnet live; batch what can wait (2 November 2026) |

The [decision log](docs/planning/ma-reconciliation-2026-11-02/decision-log.md) holds each answer's exact scope.

## 13. What is still open

- **52 gaps** in the [gap register](docs/planning/ma-reconciliation-2026-11-02/gap-register.json). The 64 local story
  drafts are now 136 ready Jira stories ([MP-40](docs/planning/story-readiness-2026-11-03/README.md)), awaiting the
  owner's acceptance, with 14 new owner questions (MP40-Q1 to Q14): Q3 and Q14 answered on 3 November 2026, the rest on
  5 November 2026 (MP-184), with the values below still open.
- **Round 2 (MP-203):** the eleven questions the 5 November picks and MP-199 left open were answered on 24 November
  2026 ([answers](docs/planning/owner-question-pack-2026-11-24/answers.json)) and are recorded above.
- **Source rights (MP-10):** on published terms, Yahoo forbids automated collection and Twelve Data labels Grow
  view-only. On 2 November 2026 the owner confirmed ARC-01 for personal hobby use and accepted that risk, with
  Twelve Data Grow 55 ($29) alongside Yahoo ([MP-10 findings](docs/planning/source-rights-2026-11-02/README.md)). The Region is Virginia
  (us-east-1). The Apple Developer Program is not bought for now (free 7-day local builds); if the owner buys it,
  its fee month is the one allowed month above £100.
- **Cost fit:** on the owner's selected inputs (Grow 55 at $29, Virginia) every month fits £100, and £70 with Claude
  on and the top-5 scan at its cap, except the one allowed Apple fee month. It stays conditional on the Grow 55
  checkout price, listing rights and the measured workload; Claude spend is credit-funded, or cash only with the
  owner's paid approval. Paid use at launch: OWN-04 "Approve paid Claude at launch" (5 November 2026, MP-184). Picking it does not turn Claude on: paid calls still need the owner's explicit word when the time comes. The domain line is out of the cost model (MP-20); the cost questions still open are in the
  [sign-off pack](docs/planning/baseline-signoff-2026-11-03/README.md).
- **Apple Developer Program:** not bought for now; the owner will say when. Until then no TestFlight, Apple push or
  Sign in with Apple.
- **VPC lockdown:** none at launch: MP40-Q7 "Stay with no private network" (5 November 2026, MP-184).
- **Values the owner's picks of 5 November 2026 leave open (MP-184):** how recent a fresh sign-in must be and how fast
  a revoke works (OWN-39); the one time after which a saved copy stops showing offline, in the Apple app and a browser
  alike (OWN-37, MP203-01); the iPhone and iPad
  models (MP40-Q12a); each alert line's value (MP40-Q11a); the four upload limits, set from the owner's real
  statements when they arrive (MP40-Q1); the price grace (OWN-07); the reconciliation limit (OWN-31); a replay's wait
  (OWN-08). Unproved: passkeys in a phone's browser and a revoke removing a passkey (MP-197), browser storage of the
  offline copy, the Anthropic admin key's price and availability, factsheet rights, official-source coverage (a kind no
  checked source covers shows as no source yet, MP203-09), and
  widgets and statement sharing on free seven-day builds.
- **Proofs:** DynamoDB ledger atomicity, durable-function replay, streaming through API Gateway, Cognito tier and
  recovery, and listing coverage per market.
- **Claude:** the refusal-fallback choice, per-route chat caps, the measured event-analysis volume in the cost
  model, and the evaluation sets that qualify each route ([ARC-06b](docs/planning/claude-models-and-batching-2026-11-02.md)).
- **Story readiness (CD-01):** the owner signed off this baseline on 3 November 2026 at commit `98ba348`
  ([sign-off pack](docs/planning/baseline-signoff-2026-11-03/README.md)), which leaves every item above open. The 64
  story drafts are now 136 Jira stories that meet the readiness protocol
  ([MP-40](docs/planning/story-readiness-2026-11-03/README.md)); UX starts once the owner accepts them.

## 14. Diagram sources

| Diagram | Source | Exports |
| --- | --- | --- |
| Nine pages: the system on AWS, who may do what, the forecast pipeline, Claude routes and batching, importing a statement, identity and step-up, environments and delivery, records, the road | [Lucid](https://lucid.app/lucidchart/65667c0c-9413-4c63-863d-a60b6e67ba26/edit), drawn from [`lucid_spec.py`](docs/diagrams/mp-architecture-2026-11-02/lucid_spec.py) | PNGs and the [manifest](docs/diagrams/mp-architecture-2026-11-02/manifest.json) in [`docs/diagrams/mp-architecture-2026-11-02/`](docs/diagrams/mp-architecture-2026-11-02/) |
| The animations on this page | [`docs/motion/build_motion.py`](docs/motion/build_motion.py) | GIFs and stills in [`docs/motion/`](docs/motion/) |

Exports are snapshots; an edit in Lucid reaches the repo only when it is exported again and the manifest updated.
