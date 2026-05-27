# Friction Index — Version 1.0 Specification
## Structural Health Diagnostic for Decentralized Protocol Networks

**Status:** Pre-registered methodology. Locked prior to data collection.  
**Version:** 1.0  
**Commit purpose:** This document establishes the complete methodology, 
indicator definitions, threshold criteria, and data sources for the 
Friction Index backtest prior to any data being collected or examined. 
No indicator definitions, thresholds, or weighting criteria may be 
altered after this commit without creating a new versioned specification 
and documenting the reason for the change.

**License:** Creative Commons Attribution 4.0 International (CC BY 4.0).  
You are free to share and adapt this methodology for any purpose, 
provided appropriate credit is given to the originating framework 
(Patterns by Scale — A Diagnostic Framework for Institutional Health 
and Capture) and this specification is cited as the source.

---

## The Structural Claim Being Tested

Buffer layer stress signals — measurable from public on-chain and 
repository data — will cross defined thresholds systematically before 
Tier 3 confirmation metrics (price, TVL) move, with a lead time 
sufficient to be actionable.

---

## Theoretical Foundation

The Friction Index operationalizes three structural principles from the 
Patterns by Scale framework:

**Pattern 1 — Collapse is sequential, not simultaneous.** Systems fail 
in a predictable order. The measurement apparatus fails first. The 
buffer layer collapses second. Direct force replaces voluntary 
compliance third. The sequence does not vary. What varies is speed.

**Pattern 2 — Speed is determined by external support.** A system 
insulated from the consequences of its own failure runs the collapse 
sequence slower. Token emissions and external funding are the external 
energy subsidy in decentralized protocols. When the value of the 
subsidy no longer exceeds the thermodynamic cost of operational 
friction for the buffer layer, defection occurs — not gradually 
but discontinuously.

**Pattern 3 — The buffer layer is the diagnostic key.** The middle 
layer of any complex system — node operators, core developers, active 
governance participants — retains accurate perception of the system's 
actual condition precisely because it bears the personal cost of the 
gap between what the system claims and what it does. Its behavior is 
the leading signal. Its departure is the trigger.

---

## System Architecture

The Friction Index tracks two distinct tracks separately before 
combining them into a composite score.

**Track 3 — Human Coordination Layer**  
Measures the health of the buffer layer: governance participants, 
core developers, node operators, and insiders. This layer can 
experience epistemic exhaustion and make voluntary exit decisions.

**Track 1/2 — Mechanical Settlement Layer**  
Measures the health of the automated infrastructure: transaction 
processing, smart contract execution, automated market makers, 
arbitrage bots. This layer cannot experience exhaustion. It 
executes until it cannot.

**The Ghost Ship Signal**  
When Track 3 (Human Coordination) is declining while Track 1/2 
(Mechanical Settlement) remains stable, the system is in ghost ship 
territory — humanly bankrupt but mechanically persistent. Standard 
metrics that measure only mechanical activity will show false health 
signals during this phase.

---

## First Backtest Target

**Chain:** Algorand (ALGO)  
**Baseline period:** Q1 2020 through Q2 2021  
**Analysis window:** Q3 2021 through Q4 2023  
**Rationale:** Algorand provides clean governance records, a public 
GitHub repository, identifiable core developer addresses, and 
sufficient institutional partnership history to test Pattern 2 
(external subsidy slowing the collapse clock). The baseline period 
represents post-launch stabilization prior to the first major 
governance and foundation controversies. The analysis window covers 
the full deterioration period with sufficient distance for 
outcome documentation.

---

## Indicator Registry

### Human Coordination Score — Track 3 Indicators

---

**H1: Governance Participation Rate**

- **Structural concept:** Buffer layer belief that the system 
is correctable. When active participants stop showing up to 
governance, they have stopped believing intervention is possible — 
before they publicly depart.
- **Data source:** On-chain governance voting records. 
For Algorand: governance.algorand.foundation — historical 
participation records publicly available.
- **Eligible address definition:** Addresses that have interacted 
with the protocol's core logic contracts within the preceding 
90 days — not passive token holders. This filters plutocratic 
voting concentration and isolates the active buffer layer.
- **Calculation:** Active eligible addresses participating in 
governance votes as a percentage of total eligible addresses. 
Rolling 90-day window. Measured at each governance period.
- **Yellow threshold:** 20% decline from baseline period average, 
sustained across two consecutive governance periods.
- **Tier:** 1 — Most leading. Governance exit requires no 
financial commitment to execute. It precedes all other 
human departure signals.
- **Manufactured Endpoints overlay:** When H1 participation 
is stable or rising, analysts must assess whether governance 
activity shows Vector Asymmetry before treating the signal 
as genuinely healthy. Vector Asymmetry is present when 
accountability processes consistently terminate at the same 
defensive perimeter using different operational excuses across 
multiple governance periods. The diagnostic rule: one broken 
governance process is noise; a consistent pattern of processes 
terminating at the same boundary is a verified Manufactured 
Endpoint — an accountability event structurally designed to 
terminate before reaching the extraction architecture it 
appears to investigate.

  When Vector Asymmetry is detected, H1 participation data 
  should be treated as potentially manufactured. Elevated 
  participation driven by accountability theater can produce 
  a false green signal during exactly the period when capture 
  is being consolidated. In this case H1 is flagged and 
  weighted down in the composite score pending assessment 
  of whether participation reflects genuine buffer layer 
  engagement or procedural performance.

  **Crypto expression:** A DAO launches a Community Review 
  Board with high participation rates while the core multisig 
  remains unchanged. Participation is real. Correction is 
  structurally impossible. The participation signal is 
  manufactured.
  
---

**H2: Validator Concentration Delta**

- **Structural concept:** Small operator defection from the 
infrastructure layer. When the subsidy no longer covers the 
friction cost for marginal operators, they exit first — before 
developers or governance participants.
- **Data source:** On-chain block production records. 
For Algorand: participation node distribution via 
algoexplorer.io and subsequent block explorers. 
Historical snapshots available through Algorand Foundation 
governance reports.
- **Calculation:** Gini coefficient of block production share 
across active participation nodes. Calculated monthly. 
Tracked as delta from baseline period average — not 
absolute value.
- **Yellow threshold:** Gini coefficient increases more than 
0.15 from baseline period average, sustained over 60 days. 
OR top-3 producer share increases more than 20 percentage 
points from baseline.
- **Tier:** 1 — Small operators exit when subsidy no longer 
covers friction. Their exit is structurally prior to developer 
departure because their cost-benefit calculation is more 
immediate and less sentiment-driven.
- **Architecture note:** Algorand uses a pure proof-of-stake 
consensus with participation nodes. Absolute concentration 
thresholds are not used — only delta from baseline — because 
the protocol's designed architecture affects absolute 
concentration levels independently of health signals.

---

**H3: GitHub PR Friction Ratio**

- **Structural concept:** Rising coordination overhead within 
the development team before public departure. When internal 
friction is high, PRs die in review before developers 
visibly leave.
- **Data source:** GitHub public API. 
Primary repository: github.com/algorand
- **Calculation — Part A (Merge ratio):** Ratio of merged PRs 
to opened PRs, rolling 90-day window.
- **Calculation — Part B (PR type weighting):** PRs classified 
as Bug or Feature (core development) tracked separately from 
PRs classified as Documentation, Chore, or Refactor 
(administrative). A chain in Phase 1 competence purge shows 
increasing administrative PRs while core development PRs 
decline in frequency and completion rate.
- **Calculation — Part C (Days to review):** Median days 
between PR opening and first substantive review. 
Tracked as trend from baseline.
- **Yellow threshold:** Merge ratio drops below 0.5 for 
core development PRs specifically. OR median days-to-review 
doubles from baseline period average. OR ratio of 
administrative to core development PRs exceeds 2:1 
when baseline ratio was below 1:1.
- **Tier:** 2 — Appears when internal friction has become 
operationally visible but before developers publicly depart.

---

**H4: Core Developer Wallet Behavior**

- **Structural concept:** Insider conviction. When builders 
begin hedging against their own system, they have made a 
private judgment about its trajectory before any 
public signal appears.
- **Data source:** On-chain wallet tracking. Known developer 
addresses identified through the two-of-three 
verification protocol below.
- **Wallet identification protocol:** A wallet is included 
in the core developer set if and only if it appears in 
at least two of the following three public sources:
  - The protocol's official team page at any point 
  during the baseline period
  - Grant or compensation records on-chain or in 
  governance forum posts
  - GitHub commit authorship linked to a wallet 
  via ENS or public self-identification
- **Calculation:** Net native token outflow from identified 
core contributor wallets as a percentage of identified 
holdings. Rolling 60-day window.
- **Yellow threshold:** Net outflow exceeding 15% of 
identified holdings within any 60-day window.
- **Tier:** 2 — Insider wallet behavior follows governance 
exit and precedes public developer departure.
- **Limitation note:** This indicator requires the 
most manual assembly. The wallet identification list 
must be finalized and documented before any wallet 
behavior data is examined.

---

**H5: Treasury Composition Drift**

- **Structural concept:** The protocol's own hedge against 
its narrative. A treasury becoming trapped in its own 
native token signals either active diversification failure 
or insider exit from non-native holdings.
- **Data source:** On-chain treasury wallet. 
For Algorand: Algorand Foundation treasury addresses 
are publicly documented in governance reports.
- **Calculation:** Ratio of native token to stablecoins 
and other assets in treasury. Measured monthly.
- **Yellow threshold — Trap signal:** Native token share 
rises above 80% of treasury value (protocol trapped 
in own token).
- **Yellow threshold — Exit signal:** Native token share 
drops more than 30 percentage points from baseline 
within any 90-day window (active diversification away 
from own token by insiders).
- **Tier:** 2 — Treasury behavior is a lagging signal 
relative to individual insider wallets but a leading 
signal relative to public metrics.

---

**H6: Cross-Chain Contributor Migration**

- **Structural concept:** Active redeployment of human 
coordination capacity to competing systems. The decision 
to build elsewhere precedes and causes the decline 
in building here — not the reverse.
- **Data source:** GitHub public API. Contributor overlap 
between Algorand primary repository and defined 
competitor repository set.
- **Competitor repository set (locked pre-data):** 
  - Ethereum: github.com/ethereum
  - Solana: github.com/solana-labs
  - Avalanche: github.com/ava-labs
  - Near: github.com/near
  - Cosmos: github.com/cosmos
- **Calculation:** Percentage of baseline-period active 
Algorand contributors who begin making commits to any 
repository in the competitor set. Rolling 90-day window.
- **Yellow threshold:** 15% of baseline contributor set 
actively committing to competitor repositories 
within any 90-day window.
- **Tier:** 1 — Structurally the earliest human signal. 
The contrast signal from Pattern 4 — correction enters 
through contrast, not argument.

---

### Mechanical Health Score — Track 1/2 Indicators

---

**M1: Unforced Transaction Error Rate**

- **Structural concept:** Operational stress in the 
mechanical layer — the system misfiring under load 
independent of external congestion effects.
- **Data source:** Block explorer failed transaction data. 
For Algorand: algoexplorer.io historical transaction 
records. Public RPC endpoints.
- **Failure definition (locked):** Reverted transactions 
only — transactions included in a block but returning 
a failure state. Dropped transactions (never included 
in a block) are explicitly excluded because they 
reflect fee market dynamics rather than 
protocol operational stress.
- **Calculation:** Reverted transactions as a percentage 
of total attempted transactions. Rolling 7-day window.
- **Yellow threshold:** Error rate exceeds 2x baseline 
period average, sustained over 14 consecutive days.
- **Tier:** 2 — Raw unmediated behavioral evidence that 
cannot be gamed because it is output, not self-report.

---

**M2: Organic vs. Automated Volume**

- **Structural concept:** Whether volume is human-driven 
or bot-sustained. The ghost ship signal at the 
mechanical layer — persistent volume masking 
human departure.
- **Data source:** On-chain transaction records via 
block explorer and public RPC endpoints.
- **Automated transaction definition (locked — 
conservative):** A transaction is classified as 
automated if and only if it originates from a 
contract address OR originates from a wallet that 
meets both of the following criteria:
  - Interacts with a DEX or bridge 100 or more 
  times within any 24-hour period
  - Shows zero variation greater than 3 seconds 
  in time interval between sequential transactions 
  within that same 24-hour period
- **Rationale for conservative definition:** This 
definition will not capture all automated volume. 
It will capture volume that is structurally impossible 
to generate through human behavior. The conservative 
threshold prevents false positives while creating 
a trend line that cannot be gamed without exhibiting 
the exact behavioral signature being measured.
- **Calculation:** Transactions meeting the automated 
definition as a percentage of total transaction volume. 
Rolling 30-day window.
- **Yellow threshold:** Automated share exceeds 80% 
of total transaction volume.
- **Tier:** 2 — Primary ghost ship indicator. 
When this crosses yellow while Track 3 indicators 
are already yellow, the system is confirmed 
in ghost ship state.

---

**M3: Gas Fee Volatility Index**

- **Structural concept:** Operational friction in the 
settlement layer — a coincident indicator of 
mechanical stress rather than a leading signal.
- **Data source:** On-chain fee data via block explorer.
- **Calculation:** Standard deviation of transaction fees 
over rolling 14-day windows, normalized to 
baseline period average.
- **Yellow threshold:** Volatility exceeds 3x baseline 
standard deviation.
- **Tier:** 3 — Coincident anchor only. Excluded from 
composite scoring. Included for visualization 
against Tier 3 confirmation metrics only.

---

## Tier 3 Confirmation Metrics

These are tracked separately as the comparison standard 
the Friction Index is validated against. They are 
not inputs to the Friction Index.

- **TVL:** DeFiLlama historical data for Algorand ecosystem
- **Native token price:** CoinGecko historical ALGO/USD
- **Total daily active addresses:** Block explorer 
historical data

---

## Scoring Methodology

### Backtest Scoring — Option C (Two Diverging Lines)

For the backtest publication, the Human Coordination Score 
and Mechanical Health Score are reported separately 
as independent time series. No composite score is 
calculated for the backtest.

**Human Coordination Score:** Each Track 3 indicator 
(H1 through H6) is scored as 0 (green — below threshold), 
1 (yellow — threshold crossed), or 2 (red — threshold 
crossed and sustained beyond the defined 
sustainment window). The Human Coordination Score 
is the sum of individual indicator scores, 
reported monthly.

**Mechanical Health Score:** Each Track 1/2 indicator 
(M1, M2) is scored as 0, 1, or 2 using the 
same convention. M3 is excluded from scoring.

**Ghost Ship Identification:** Ghost ship state is 
confirmed when Human Coordination Score exceeds 6 
(majority of Track 3 indicators yellow or red) 
while Mechanical Health Score remains below 2 
(Track 1/2 indicators green or early yellow).

---

### Cascade Weighting Protocol

**Theoretical basis:** The Degradation Cascade 
sequence identifies a causal chain between 
indicator failures that is not captured by 
treating each threshold crossing independently.

The sequence runs as follows:
```
[M2 Legitimacy Signal Fails]
↓
[Narrative Logs Poisoned by Omission]
↓
[Reputation Metrics Corrupted]
↓
[H2 Validator Concentration Accelerates]
↓
[Power Head Capture — Terminal State]
```

**The mechanic:** When M2 (Organic vs Automated 
Volume) crosses yellow, this is identified as a 
Legitimacy Layer failure signal. The degradation 
cascade predicts that Power Head capture — 
measurable through H2 (Validator Concentration 
Delta) — follows Legitimacy Head failure with 
increased velocity.

**The adjustment:** When M2 crosses yellow, the 
composite weighting of H2 automatically increases 
by 5 percentage points. This increase is drawn 
equally from H4 (2.5 percentage points) and H5 
(2.5 percentage points).

**Rationale for pre-registration:** This adjustment 
is derived from the framework's structural 
degradation cascade logic, not fitted to 
historical data. It reflects a theoretical 
causal relationship between indicator failures 
and is therefore consistent with the 
pre-registration integrity of this specification.

**Cascade weighting is applied in the product 
composite score only — not in the backtest 
scoring, where indicators are reported as 
independent time series.**

---

### Product Scoring — Option A (Weighted Composite)

For the live product following backtest validation, 
a single Friction Index composite score is calculated 
using dependency-sequence weighting derived from 
the framework's structural logic.

Tier 1 indicators are weighted most heavily because 
the framework's collapse sequence predicts they 
appear first. Their early crossing is the most 
structurally significant signal.

**Standard Weighting (M2 Green):**

| Indicator | Weight | Rationale |
|-----------|--------|-----------|
| H1 Governance Participation | 20% | Tier 1 — earliest human signal |
| H2 Validator Concentration Delta | 20% | Tier 1 — infrastructure defection |
| H6 Cross-Chain Migration | 15% | Tier 1 — contrast signal |
| H3 GitHub PR Friction | 15% | Tier 2 — coordination overhead |
| H4 Developer Wallet Behavior | 15% | Tier 2 — insider conviction |
| H5 Treasury Composition | 10% | Tier 2 — institutional hedge |
| M1 Transaction Error Rate | 5% | Tier 2 — mechanical stress |
| M2 Organic vs Automated Volume | 0% backtest / included live | Ghost ship signal |

**Cascade Weighting (M2 Yellow or Red):**

| Indicator | Standard Weight | Cascade Weight | Change |
|-----------|----------------|----------------|--------|
| H1 Governance Participation | 20% | 20% | None |
| H2 Validator Concentration Delta | 20% | 25% | +5% |
| H6 Cross-Chain Migration | 15% | 15% | None |
| H3 GitHub PR Friction | 15% | 15% | None |
| H4 Developer Wallet Behavior | 15% | 12.5% | -2.5% |
| H5 Treasury Composition | 10% | 7.5% | -2.5% |
| M1 Transaction Error Rate | 5% | 5% | None |
| M2 Organic vs Automated Volume | included live | included live | Trigger |

**Cascade weighting activates automatically 
when M2 crosses yellow and remains active 
until M2 returns to green for 30 consecutive days.**

Note: M2 weighting is set to 0% in the backtest 
because its primary function is ghost ship 
identification rather than collapse prediction. 
It is included at 5% weight in the live product 
composite, reducing H1 and H2 proportionally 
under standard weighting.

---

## Validation Criteria

The backtest result is considered valid if and only 
if all three of the following conditions are 
simultaneously true:

**Condition 1 — Sequence integrity:** Tier 1 indicators 
cross yellow before Tier 2 indicators, which cross 
yellow before Tier 3 confirmation metrics move 
materially. If Tier 2 crosses before Tier 1, 
the framework's dependency sequence claim requires 
revision before publication.

**Condition 2 — Ghost ship confirmation:** The Human 
Coordination Score and Mechanical Health Score 
diverge in the pattern the ghost ship thesis predicts — 
human coordination declining while mechanical 
health persists for a measurable period.

**Condition 3 — Actionable lead time:** The interval 
between the Friction Index first crossing yellow 
(two or more Tier 1 indicators in yellow state 
simultaneously) and Tier 3 confirmation metrics 
moving materially must be a minimum of 60 days. 
Lead time below 60 days is considered 
insufficient for actionable positioning.

---

## Replication Standard

This methodology is considered independently replicable 
if a researcher following this specification using 
the identified data sources arrives at indicator 
threshold crossings within the same calendar month 
as the crossings identified in the published backtest.

All data sources identified in this specification 
are publicly accessible without subscription or 
payment at the time of this commit.

---

## Version Control

Any modification to indicator definitions, threshold 
criteria, data sources, or scoring methodology 
after this commit must be documented in a new 
versioned specification with explicit change log. 
The original Version 1.0 commit hash remains the 
reference point for the initial backtest. 
Subsequent versions apply only to subsequent analyses.

---

## Limitations

**Limitation 1 — Foundation intermediation:** Algorand's 
foundation-heavy structure means a portion of buffer layer 
behavior runs through the Algorand Foundation rather than 
being fully on-chain. Some H4 (Core Developer Wallet 
Behavior) signals may be partially obscured by the 
foundation acting as intermediary between individual 
actors and on-chain behavior. This is a data availability 
constraint specific to this backtest case, not a 
methodology flaw. Chains with lighter foundation 
intermediation will produce cleaner H4 signals.

**Limitation 2 — Market cycle confounding:** The 
2021-2023 analysis window coincides with a broad crypto 
market downturn affecting all chains simultaneously. 
Distinguishing Algorand-specific structural decay from 
market-wide pressure requires careful baseline 
normalization. The delta-from-baseline threshold 
definitions partially address this but do not 
eliminate it. Future applications during periods of 
market-wide growth will produce cleaner signal 
isolation.

**Limitation 3 — Single case proof of concept:** A 
single backtest establishes proof of concept, not 
general validity. Algorand's deterioration was 
partially legible in hindsight, which creates a 
selection bias risk even with pre-registration 
controls in place. A second backtest on a more 
ambiguous case — where deterioration was not legible 
in hindsight prior to data collection — is required 
before general validity claims can be published. 
The pre-registration commit mitigates but does not 
eliminate this risk.
