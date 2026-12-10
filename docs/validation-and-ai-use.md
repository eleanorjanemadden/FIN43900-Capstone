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


## Cross-component validation

The Apple valuation supplies a direct-position limit to the portfolio optimizer. The optimizer receives a 5% maximum direct AAPL weight only when the comparison price passes the valuation screen and I confirm that the committee note authorizes a direct position in the paper pilot. The optimizer then searches the permitted allocations in five-percentage-point increments.

The archived comparison price of $308.91 exceeds the calculated fair value of $119.60 per share. With the archived price, all months, and zero additional cost, the AAPL-enabled run reproduced 60% BIL and 40% VT, with 0% in IEF, LQD, and direct AAPL. The estimated annual return was 6.6145% and estimated annual volatility was 6.0518%. The reported validation run passed 74 checks. The checks included enforcement of the 0% and 5% weight bounds and validation of the committee-note workflow. [Validation script](../validate.py)

[Add the cross-component test evidence. Show the allocation the optimizer would select in a labeled test fixture when AAPL is permitted, then show the valuation screen forcing direct AAPL to 0% in that same fixture. Link the executed test or its output.]

## Live AI output and verification

On December 10, 2026, I used Purdue GenAI Studio’s `gpt-oss:120b` through the capstone app to interpret a fictional committee note. The model returned `permitted` and quoted the sentence authorizing a direct AAPL position in the 90-day paper pilot, subject to the valuation screen and a 5% direct-weight limit.

The model captured the authorization and the conditions in the sentence it quoted. It omitted the next sentence, which reiterated that the authorization applied only to the paper pilot. The selected quote already identified the pilot, and the second sentence reinforced that scope. This is why the app asks me to review the quote and the full note before I confirm the interpretation.

The app checks the response format and verifies that the supporting quote appears verbatim in the source note. Permission can affect the cap only after I confirm the interpretation. Editing the note or replacing the interpretation clears that confirmation. [AI function and prompt](../committee_ai.py)

[Link the exact prompt and note sent for this run and the captured response or screenshot.]

### Challenge and independent system comparison

[Use a fictional note that proposes adding Apple but authorizes only the existing ETF pilot. Run the same prompt and note through Purdue GenAI Studio and a second AI system in a fresh session. Save both responses before comparing them.]

| System | Model/version shown | Interaction date | Output and supporting quote | My verification and decision |
|---|---|---|---|---|
| Purdue GenAI Studio API | [Identifier shown] | [Actual date] | [Link and result] | [What the note supports and whether you accepted or withheld confirmation] |
| [Second AI system] | [Identifier shown] | [Actual date] | [Link and result] | [Where the systems agreed or differed and how you resolved it] |

[Explain what the systems handled well and where either struggled. If both handled the note correctly, describe the distinction you checked and report that result.]

### Other material AI use

| Tool and model/version shown | Interaction date | Key prompt and output | Verification and reflection |
|---|---|---|---|
| ChatGPT through Codex · [model/version shown, or state that it was not exposed] | [Actual date] | [Link the prompt and output for the valuation integration or optimizer change] | [Describe what you checked, what worked, and any change you made after reviewing the output] |
| ChatGPT through Codex · [model/version shown, or state that it was not exposed] | [Actual date] | [Link the prompt and output for the validation or app work] | [Describe the check you ran and what it established] |

## Reproduction from a fresh clone

[After someone follows the README independently, add the date, the commit they used, what they ran, the result they reproduced, and any setup problem they encountered. Link their dated note or screenshot. State whether they reproduced the archived allocation, the AI workflow, or both.]

## Project 2 evidence carried forward

Changing the estimation window from all 59 monthly returns to the last 36 moved the inherited ETF allocation from 60% BIL and 40% VT to 85% BIL and 15% VT. The maximum weight change was 25 percentage points against a five-point review threshold. The numerical return screen was feasible in both cases. The weight change supports limiting use of the model to a paper pilot. [Saved allocations](../outputs/allocations.csv)

In the inherited 15 bp cost sensitivity, the fixed 60% BIL and 40% VT mix fell to an estimated 6.4645% after costs, below the 6.50% screen. Reoptimization moved the allocation to 55% BIL and 45% VT, with an estimated 6.8342% after costs and higher volatility. Codex assisted with that historical experiment and its prediction. [Saved cost experiment](../outputs/changed-input-cost.csv)

The inherited GS10 panel supplies dated monitoring context for IEF and LQD. The validated vintages did not change the ETF allocations, and intraday availability remains unresolved. [GS10 validation](../outputs/gs10-validation.txt)

## Decision implications and limitations

The 6.50% after-cost screen uses historical return estimates and an assumed 2.50% inflation rate. Meeting that screen does not establish that the portfolio will earn CPI plus 4% net of costs over a rolling five-year period. The 8% single-company limit remains unresolved, including how Apple exposure through VT should be counted. The dated Apple valuation and portfolio return estimates also use different cutoffs, which the app displays separately.

[After validation, state your portfolio recommendation and your separate decision to approve, revise, defer, or reject the system for a specific use. Explain what evidence would change each decision. Link the final decision memo.]