I used ChatGPT through Codex to integrate the valuation and portfolio tools, develop validation checks, and help draft this memo. The app used Purdue GenAI Studio’s `gpt-oss:120b` to interpret fictional committee notes, and I used Gemini 3.8 to independently check the deferral interpretation.

The analysis and decision are mine. This work is for education, not investment advice.

# Meridian committee decision memo

## Recommendation and committee ask

- **Portfolio action.** Continue the 90-day paper pilot at **60% BIL / 40% VT**, with **0% direct AAPL and $0 live capital**. Keep the hypothetical 5% Apple allocation on the committee’s scenario agenda. Before adding direct AAPL to the pilot, I would require a passing valuation screen, explicit committee authorization for the position, a formal amendment to the ETF-only universe, and a verified issuer exposure calculation that includes Apple held through VT.
- **System-use decision.** Approve the system for **paper-pilot scenario analysis** and defer approval for **live allocation decisions**. The fresh-clone reproduction and the two committee-note outcomes show that the system can reproduce the reference and respond to a governance change. The window and cost stresses show why I would require stronger evidence before relying on its weights for live capital. [Validation and AI-use record](validation-and-ai-use.md)

## Evidence and trade-offs

**Starting decision frame and completed capstone.** The inherited Project 2 decision was whether to pilot a long-only ETF allocation under the foundation’s reserve and return screens. The completed capstone adds the dated Apple valuation and a committee-authorization check to test when direct AAPL could enter the same portfolio search. The archived ETF recommendation still stands. The new evidence gives the committee a specific Apple scenario to review. [Inherited mandate](../PROJECT2-MANDATE.md) · [Archived capstone result](visible-executed-output.md)

I combined the July 31, 2026 Project 1 Apple valuation with the Project 2 minimum-volatility search. The estimated fair value was **$119.60 per share**. The $308.91 archived close stays embedded in the valuation’s cost-of-capital calculation. Editing the comparison price changes the eligibility screen only. The allocation uses a separate frozen classroom sample through **September 2026**, which includes months after the valuation date. All three cases below use 59 monthly returns, the 6.50% numerical return screen, a 3% reserve floor, and zero additional annual cost. [Archived and authorized runs](validation-and-ai-use.md#observed-result-and-reconciliation) · [Deferral run](validation-and-ai-use.md#challenge-and-independent-system-comparison)

| Case | Valuation cap → effective AAPL cap | Constrained BIL / VT / AAPL | Estimated annual return / volatility | Eligible reserve | Return / reserve / ETF universe |
|---|---:|---:|---:|---:|---|
| Archived $308.91 | 0% → 0% | 60% / 40% / 0% | 6.61% / 6.05% | 60% | Pass / Pass / Pass |
| Hypothetical $110, authorization confirmed | 5% → 5% | 65% / 30% / 5% | 6.69% / 5.40% | 65% | Pass / Pass / Fail |
| Hypothetical $110, direct AAPL deferred | 5% → 0% | 60% / 40% / 0% | 6.61% / 6.05% | 60% | Pass / Pass / Pass |

The 8% company-issuer check remains unresolved, including indirect Apple exposure through VT. The app checks that Purdue’s supporting quote appears verbatim in the note. I then review the full note and confirm any authorization before it can reach the optimizer. At $110, the deferral note continued the BIL/VT pilot and withheld direct Apple permission. Gemini independently agreed with Purdue’s `not_permitted` interpretation. A reviewer also reproduced the archived allocation from a fresh clone without an API key. [Live AI verification](validation-and-ai-use.md#live-ai-output-and-verification) · [Fresh-clone record](validation-and-ai-use.md#reproduction-from-a-fresh-clone)

The archived return estimate clears 6.50% by about **0.11 percentage points**. A 15 bp additional annual cost lowered the fixed mix’s estimate to 6.46%, below the screen. Using the last 36 returns moved the optimizer to 85% BIL / 15% VT, a **25-percentage-point** weight shift. [Saved window runs](../outputs/allocations.csv) · [15 bp cost test](../outputs/changed-input-cost.csv)

In a separate sensitivity test, I raised the annual after-cost return objective from **6.00% to 10.00%**. The constrained portfolio moved from **60% BIL / 40% VT** to **10% BIL / 90% VT**, with 0% direct AAPL in both cases. The higher-objective mix passed the 10.00% return screen with a 10.31% estimated after-cost return and 13.44% estimated annual volatility. Its 10% eligible reserve passed the 3% floor. The 50-percentage-point increase in VT shows how much more equity exposure the optimizer selected to meet the higher hurdle. I would use this result as a paper-pilot sensitivity and bring it to the committee before changing the pilot allocation. [Objective stress](validation-and-ai-use.md#observed-result--higher-return-objective)

## Monitoring, stop rules, and conditions for reconsideration

The $100 million foundation has a seven-year horizon and pays $750,000 quarterly. The 3% floor covers four payments under the draft’s BIL and IEF eligibility assumptions. I would ask the committee to confirm whether IEF qualifies or the reserve should be bills-only. The Meridian policy benchmark is 60% global equity / 40% investment-grade bonds. Equal weight and inverse volatility are separate model baselines. [Draft mandate](../PROJECT2-MANDATE.md)

I propose the **portfolio analyst** as monitoring owner. Each month-end, I would have the analyst record paper weights, reserve coverage, turnover, estimated costs and performance against the policy benchmark and model baselines. I would also rerun the full and shorter windows and the agreed cost and return stresses. Bring that record to the committee at **day 90**. Suspend the pilot and return to committee immediately if no allocation meets both the agreed reserve floor and the after-cost return screen. A maximum weight change above **five percentage points** under the agreed stresses triggers review and keeps live funding deferred.

Before a live vote, I would require verified total issuer exposures and the committee’s treatment of diversified-fund holdings under the 8% company limit, evidence that 90% can be liquidated within five business days, confirmed reserve and settlement terms, and a documented allowance for trading and advisory costs with agreed turnover and rebalancing rules. I would also require weights to stay within the five-point threshold across reasonable assumptions and evidence from rolling, compounded returns, realized inflation and costs. The 6.50% historical-estimate screen uses assumed inflation and leaves the rolling five-year **net CPI + 4%** objective unverified. [Decision implications and limitations](validation-and-ai-use.md#decision-implications-and-limitations)
