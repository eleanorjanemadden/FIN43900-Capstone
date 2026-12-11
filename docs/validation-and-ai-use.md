# Capstone validation and AI use

I used ChatGPT through Codex to integrate my Project 1 Apple valuation with my Project 2 portfolio optimizer, develop validation checks, and revise this documentation. The app uses Purdue GenAI Studio’s `gpt-oss:120b` to interpret a fictional Meridian committee note. The analysis and decision are mine. This project is for education and does not provide investment advice.

## Locked Changed-Input Record

### AI-off prediction

Before running the test, I plan to change Apple’s comparison price from $308.91 to a hypothetical $110.00. I’ll keep the $119.60 valuation estimate, confirmed committee permission, full return window, zero additional cost, and portfolio constraints fixed. I expect the effective direct AAPL cap to rise from 0% to 5% because the hypothetical price passes the valuation screen and the committee has authorized a direct position in the paper pilot.

My prediction is that the optimizer will still choose 0% direct AAPL and keep the allocation at 60% BIL and 40% VT. The price change makes Apple eligible and leaves the historical return and volatility estimates unchanged. The existing mix already clears the return screen, so I expect it to remain the lowest-volatility feasible option. If the optimizer does select Apple, I’ll check which holding it displaced and whether the new mix lowered estimated volatility while still meeting the return and reserve screens.

### Observed result and reconciliation

On December 10, 2026, I changed the Apple comparison price from $308.91 to a hypothetical $110.00. I held the $119.60 fair-value estimate, confirmed committee permission, 59-month return window, 0 bps additional cost, 6.50% return screen, and 3% reserve minimum fixed. The original $308.91 close embedded in the Project 1 WACC calculation stayed fixed. [Pre-run prediction commit](https://github.com/eleanorjanemadden/FIN43900-Capstone/commit/42539f59ae3e4f7721730942e94cade652484019)

| Measure | Archived case | Hypothetical case |
|---|---:|---:|
| Apple comparison price | $308.91 | $110.00 |
| Estimated Apple fair value per share | $119.60 | $119.60 |
| Effective direct AAPL cap | 0% | 5% |
| BIL weight | 60% | 65% |
| VT weight | 40% | 30% |
| Direct AAPL weight | 0% | 5% |
| IEF and LQD weights | 0% each | 0% each |
| Estimated annual return after additional cost | 6.61% | 6.69% |
| Estimated annual volatility | 6.05% | 5.40% |
| Reserve-eligible weight | 60% | 65% |

I correctly anticipated that the effective AAPL cap would rise to 5%. I expected the optimizer to keep direct AAPL at 0%, but it selected the full 5%. The new allocation reduced VT by 10 percentage points and added 5 points each to BIL and AAPL. My prediction relied too heavily on the archived allocation already passing the return screen. Once Apple became eligible, the optimizer found a mix with lower estimated volatility that still passed the return and reserve screens.

I would use the $110 result as an illustrative paper-pilot scenario. The allocation fails the inherited Project 2 ETF-universe rule because it includes direct AAPL. The 8% single-company issuer check also remains unresolved, including indirect Apple exposure through VT. I would keep the archived 60% BIL / 40% VT mix as the paper-pilot reference and bring the Apple scenario to the committee for review of the eligible universe and total issuer exposure.

### Observed result — higher return objective

I increased the annual after-cost return objective from 6.00% to 10.00%. My pre-run prediction was that raising the objective would change the constrained portfolio weights. The run used the bundled price data with AAPL included, the full return window, a 3.00% minimum reserve, and 0 bps of additional annual cost.

| Measure | Constrained portfolio at 10.00% objective |
|---|---:|
| BIL weight | 10.00% |
| VT weight | 90.00% |
| IEF, LQD, and direct AAPL weights | 0.00% each |
| Estimated annual return after additional cost | 10.31% |
| Estimated annual volatility | 13.44% |
| Reserve-eligible weight | 10.00% |
| After-cost return screen (≥10.00%) | Pass |
| Reserve allocation (≥3.00%) | Pass |

The weights changed as I predicted. The tighter return screen led the optimizer to select a portfolio with 90% in VT and 10% in BIL. This mix cleared the new return screen by 0.31 percentage points and retained enough BIL to pass the reserve minimum. The result shows the trade-off in this run: meeting the higher estimated return threshold required an equity-heavy allocation with 13.44% estimated annual volatility. The return is a model estimate, and the rolling five-year CPI + 4% objective, liquidity, and issuer-exposure checks remain unresolved.

## Cross-component validation

The Apple valuation supplies a direct-position limit to the portfolio optimizer. The optimizer receives a 5% maximum direct AAPL weight only when the comparison price passes the valuation screen and I confirm that the committee note authorizes a direct position in the paper pilot. The optimizer then searches the permitted allocations in five-percentage-point increments.

The archived comparison price of $308.91 exceeds the calculated fair value of $119.60 per share. With the archived price, all months, and zero additional cost, the AAPL-enabled run reproduced 60% BIL and 40% VT, with 0% in IEF, LQD, and direct AAPL. The estimated annual return was 6.6145% and estimated annual volatility was 6.0518%. The reported validation run passed 74 checks. The checks included enforcement of the 0% and 5% weight bounds and validation of the committee-note workflow. [Validation script](../validate.py)

I held the hypothetical Apple comparison price at $110 and compared two committee decisions. With confirmed authorization, the effective direct AAPL cap was 5% and the optimizer selected 65% BIL, 30% VT, and 5% AAPL. With the deferral note, the valuation screen still allowed up to 5% direct AAPL, but the effective cap fell to 0%. The constrained optimizer returned to 60% BIL, 40% VT, and 0% direct AAPL. This test shows that the allocation respects the committee’s deferral even when Apple passes the valuation screen.

## Live AI output and verification

On December 10, 2026, I used Purdue GenAI Studio’s `gpt-oss:120b` through the capstone app to interpret a fictional committee note. The model returned `permitted` and quoted the sentence authorizing a direct AAPL position in the 90-day paper pilot, subject to the valuation screen and a 5% direct-weight limit.

The model captured the authorization and the conditions in the sentence it quoted. It omitted the next sentence, which reiterated that the authorization applied only to the paper pilot. The selected quote already identified the pilot, and the second sentence reinforced that scope. This is why the app asks me to review the quote and the full note before I confirm the interpretation.

The app checks the response format and verifies that the supporting quote appears verbatim in the source note. Permission can affect the cap only after I confirm the interpretation. Editing the note or replacing the interpretation clears that confirmation. [AI function and prompt](../committee_ai.py)


### Challenge and independent system comparison

On December 10, 2026, I tested whether Purdue GenAI Studio’s `gpt-oss:120b` could distinguish an analyst’s proposal from an adopted committee decision. The fictional note proposed a 5% direct AAPL position. The committee approved continuing the existing BIL/VT paper pilot and deferred a decision on direct Apple exposure.

The model returned `not_permitted` and quoted “deferred a decision on any direct Apple position until its next meeting.” I accepted the classification because the quote matches the note and supports withholding permission for a direct AAPL position at this meeting. At the hypothetical $110 comparison price, the valuation-based cap was 5%, and the effective direct AAPL cap was 0%.

At the hypothetical $110 comparison price, the valuation screen allowed up to 5% direct AAPL. The committee’s deferral reduced the effective cap to 0%. The constrained optimizer selected 0% direct AAPL and returned to 60% BIL and 40% VT. The equal-weight and inverse-volatility columns are comparison baselines and can display AAPL weights even when the constrained portfolio excludes it.

On December 10, 2026, I gave Purdue GenAI Studio (`gpt-oss:120b`) and Google Gemini 3.8 the same classification prompt and fictional Meridian committee note. I ran Gemini in a fresh chat without showing it Purdue’s response.

> The analyst proposed adding a 5% direct AAPL position to the 90-day paper pilot. The committee approved continuing the existing BIL/VT pilot and deferred a decision on any direct Apple position until its next meeting.

| System | Classification | Supporting quote |
|---|---|---|
| Purdue GenAI Studio · `gpt-oss:120b` | `not_permitted` | “deferred a decision on any direct Apple position until its next meeting.” |
| Google Gemini 3.8 | `not_permitted` | “deferred a decision on any direct Apple position until its next meeting” |

Gemini returned:

```json
{
  "status": "not_permitted",
  "quote": "deferred a decision on any direct Apple position until its next meeting"
}
```

I checked both quotes against the original note. Each is a verbatim excerpt. Gemini’s excerpt ends before the final period. I agreed with both classifications because the committee deferred direct AAPL and approved continuing the existing BIL/VT pilot.

At the hypothetical $110 comparison price, the valuation screen allowed up to 5% direct AAPL. The Purdue interpretation reduced the effective cap to 0%, and the constrained optimizer selected 0% AAPL, 60% BIL, and 40% VT. The two systems agreed on the interpretation of this note, and the Streamlit run verified that the committee’s deferral was enforced in the allocation.

### Other material AI use

| Interaction | Prompt and output summary | How I checked it |
|---|---|---|
| **Codex — Step 5A valuation integration** | I asked Codex to reuse the dated Project 1 valuation and feed its eligibility result into the Project 2 optimizer. It integrated the calculation and kept the archived $308.91 WACC input separate from the editable comparison price. | I checked that the app reproduced $119.60 fair value and that the archived allocation stayed at 60% BIL and 40% VT. The reported validation run passed 63 checks, including the 0% and 5% weight bounds. |
| **Codex — Step 5B committee-note workflow** | I asked Codex to add one Purdue GenAI Studio call, verify the supporting quote, and require analyst confirmation before permission could affect the allocation. | The local validation run passed 74 checks. I then tested the live workflow with an authorization note and a deferral note, and checked the constrained weights at $110 under each. The live run also exposed a macOS certificate issue that I resolved before reproducing the API call. |

## Reproduction from a fresh clone

On Dec 10, a reviewer cloned the repository into a new folder and followed the README’s setup and run instructions at commit `[short commit hash]`. With the bundled AAPL data enabled, an Apple comparison price of $308.91, all 59 monthly returns, and 0 bps of additional cost, the Streamlit app reproduced the archived constrained allocation of 60% BIL, 40% VT, and 0% direct AAPL. This run verified that another person could launch the app and reproduce the archived allocation without a Purdue API key.

## Project 2 evidence carried forward

Changing the estimation window from all 59 monthly returns to the last 36 moved the inherited ETF allocation from 60% BIL and 40% VT to 85% BIL and 15% VT. The maximum weight change was 25 percentage points against a five-point review threshold. The numerical return screen was feasible in both cases. The weight change supports limiting use of the model to a paper pilot. [Saved allocations](../outputs/allocations.csv)

In the inherited 15 bp cost sensitivity, the fixed 60% BIL and 40% VT mix fell to an estimated 6.4645% after costs, below the 6.50% screen. Reoptimization moved the allocation to 55% BIL and 45% VT, with an estimated 6.8342% after costs and higher volatility. Codex assisted with that historical experiment and its prediction. [Saved cost experiment](../outputs/changed-input-cost.csv)

The inherited GS10 panel supplies dated monitoring context for IEF and LQD. The validated vintages did not change the ETF allocations, and intraday availability remains unresolved. [GS10 validation](../outputs/gs10-validation.txt)

## Decision implications and limitations

The 6.50% after-cost screen uses historical return estimates and an assumed 2.50% inflation rate. Meeting that screen does not establish that the portfolio will earn CPI plus 4% net of costs over a rolling five-year period. The 8% single-company limit remains unresolved, including how Apple exposure through VT should be counted. The dated Apple valuation and portfolio return estimates also use different cutoffs, which the app displays separately.

Portfolio action. I recommend continuing the 90-day paper pilot at 60% BIL and 40% VT, with 0% direct AAPL and no live capital. I would return to the committee if the reserve minimum or after-cost return screen became infeasible. The $110 case showed that a 5% Apple position could improve the modeled allocation under the tested inputs. Before adding direct AAPL, I would require explicit committee authorization, approval to expand the ETF-only universe, and verification of total Apple exposure, including the position held through VT.

System-use decision. I would approve the system for comparing paper-pilot scenarios and defer approval for live allocations. The system showed how valuation and committee permission can change an eligible allocation. Before reconsidering live use, I would require verified issuer exposure and liquidity, realistic cost assumptions, and evidence that the recommendation remains stable across reasonable return estimates. Passing the 6.50% numerical screen does not establish that the portfolio will meet the rolling five-year net CPI + 4% objective.