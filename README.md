# FIN43900 Project 2 — Scholarship foundation portfolio pilot

**AI disclosure.** I used ChatGPT through Codex to consolidate my lab work, verify reproducibility, test the stability claim, and draft the Week 12 materials. The analysis and decision are mine. Education, not investment advice. [Validation and AI use](docs/validation-and-ai-use.md)

The fictional scholarship foundation’s committee is deciding whether to pilot a long-only ETF allocation. I recommend a 90-day paper pilot at 60% BIL / 40% VT as the zero-additional-cost reference, with live allocation deferred. [Decision memo](docs/decision-memo.md)

## Install

Open a terminal in this folder. Use Python 3.13 (verified with 3.13.1). On macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows PowerShell, activate with `.\.venv\Scripts\Activate.ps1` after creating the environment. Dependency installation requires internet. The portfolio run uses only bundled inputs and needs no credentials.

## Run

```bash
python analyze.py && python -m streamlit run app.py
```

Open the local URL printed by Streamlit, normally http://localhost:8501. **Portfolio comparison** shows equal-weight, inverse-volatility, and constrained portfolios side by side. All three use the selected window and the same current return estimates, covariance, reserve eligibility, and mandate thresholds. Each column shows weights, estimated annual returns before and after the additional cost, volatility, reserve weight, and rule verdicts. The constrained search minimizes estimated volatility on a five-percentage-point grid subject to the after-cost numerical return screen and reserve minimum. The app flags universe compliance from the ticker labels and marks requirements that need external evidence as unresolved, including live liquidity, issuer limits, and the rolling five-year net CPI + 4% objective.

Set **Annual additional cost assumption (bps)** in the sidebar. It defaults to 0 bps to reproduce the original run. Enter only costs beyond fund expenses already reflected in the adjusted-price returns. The app subtracts the same flat annual cost from each portfolio's estimate and keeps the numerical threshold fixed when the search is infeasible. Expand **Illustrative annual cost stress** to compare 0, 25, 50, and 100 bps on the current inputs. These values are scenarios, not estimates of actual trading or advisory costs. [Executed cost scenarios and decision implications](outputs/week-12-result.md#annual-additional-cost-stress)

**Sensitivity** shows two weight changes for the bundled snapshot. The same-cost comparison uses the original all-month estimates and default reserve eligibility with the current cost, return objective, and reserve minimum. The fixed paper-reference comparison uses the original 60% BIL / 40% VT allocation at 0 bp and the default 6.50% return screen and 3% reserve minimum. With only the cost changed to 15 bp, the two metrics read 0.00 and 5.00 percentage points, respectively. The bundled data opens at 60% BIL / 40% VT. Select **Last 36 months** to see 85% BIL / 15% VT and a 25.00-percentage-point change. Keep the 6.5% return screen, 3% reserve minimum, 0 bps additional cost, and BIL/IEF eligibility at their defaults for that comparison. Clear **Use included Project 2 prices.csv** to see the Meridian training inputs. Stop the app with Ctrl+C.

**GS10 point-in-time monitoring** uses the bundled September 30, October 1, and October 29, 2026 ALFRED vintages. The decision cutoff applies to the GS10 panel. Select September 30 to see August's 4.68% annual yield, then October 1 to see September's 4.99%. The panel shows the vintage date and links to its source and the data card. The monthly yield gives context for IEF and LQD interest-rate exposure. Portfolio weights and screens still use the ETF model. Same-day pre-trade availability requires a verified publication time. [GS10 data card](evidence/lab-17/Lab_17.md#r--represent-my-data-card) · [Executed GS10 checks](outputs/gs10-validation.txt)

Run `python validate.py` for calculation checks and Streamlit interaction tests. [Executed comparison and cost checks](outputs/cost-stress-validation.txt)

## Capstone Step 5A

The app computes the July 31, 2026 Apple valuation from the pinned Project 1 engine in `apple_valuation/`. Its embedded $308.91 unadjusted close continues to feed WACC. The comparison input starts at that archived close. Alternative comparison prices are hypothetical. A finite positive price at or below the full-precision fair value gives a 5% valuation-based direct AAPL cap. Step 5B applies that cap only after committee permission is confirmed. [Pinned Project 1 source ledger](https://github.com/eleanorjanemadden/Project-1-Corporate-Finance-Application-Apple-Inc./blob/b1800da9abd4eaca9905f087b273cfda1922476a/Additional%20files/docs/source_ledger.csv)

Select **Include bundled AAPL monthly data** to add Apple to the constrained search. The inherited `prices.csv` remains the default. The portfolio data are a frozen classroom snapshot through September 2026 and have a later information cutoff than the July valuation. The 8% company-issuer check remains unresolved, including indirect Apple exposure through VT.

`data/aapl_monthly.csv` contains 60 Yahoo Finance monthly adjusted closes in USD, October 2021 through September 2026. The raw response was retrieved on December 10, 2026 UTC and is saved in `data/AAPL_yahoo.json`. Each UTC timestamp is formatted as `YYYY-MM-01` and paired with the same index in `indicators.adjclose[0].adjclose`. The app requires an exact date match before adding the column. Adjustments reflect the provider's retrieval vintage. [Yahoo Finance chart request](https://query2.finance.yahoo.com/v8/finance/chart/AAPL?period1=1633046400&period2=1790812800&interval=1mo&includeAdjustedClose=true)

## Capstone Step 5B

`committee_ai.py` provides `interpret_committee_note()` using Purdue GenAI Studio's chat-completions API and the `gpt-oss:120b` model. Create a key in GenAI Studio under **Settings → Account → API Keys** and set `GENAI_API_KEY` in the shell used to start Streamlit. On macOS or Linux, for example:

```bash
export GENAI_API_KEY='your-key'
python -m streamlit run app.py
```

Enter a fictional Meridian note and click **Interpret note** to submit it to Purdue. Review the returned status, the verbatim quote, and the whole note. Confirm only if the note records an adopted decision authorizing direct AAPL in the paper pilot. Editing the note or replacing the interpretation clears confirmation. A confirmed decision passes through the price-based cap, which is still 0% at the archived $308.91 comparison price. [Purdue GenAI Studio API guide](https://docs.rcac.purdue.edu/services/genai/api/)

Without API access, open **Manual fallback**, copy the displayed prompt into Purdue GenAI Studio, paste the model's actual JSON response, and click **Validate pasted output**. The app marks the result as manually supplied and applies the same schema, quote, and confirmation checks. The app starts without a credential. Run `python validate.py` to exercise both paths with local fixtures.

The command writes [allocations.csv](outputs/allocations.csv), full-precision estimates in `outputs/results.json`, and mandate-checker output in `outputs/mandate_search_run.txt`. [Visible executed result](outputs/week-12-result.md)

## Submission recordings

- [Video 1 How the system and decision changed](https://youtu.be/F8yuSqVVWOA) · [Transcript](docs/transcript-video-1.txt)
- [Video 2 Code and validation walkthrough](https://youtu.be/aWG3P416M40) · [Transcript](docs/transcript-video-2.txt)
- [Video 3 Committee recommendation](https://youtu.be/Ll0ZDmA_yuU) · [Transcript](docs/transcript-video-3.txt)

[Submission manifest and evidence timestamps](docs/manifest.md)

## Files and limitations

- [Mandate](PROJECT2-MANDATE.md), [Streamlit app](app.py), [portfolio engine](portfolio.py), and [frozen prices](prices.csv). The saved Yahoo adjusted monthly closes were retrieved October 20, 2026 UTC and cover October 2021–September 2026. [Download record](data/price_download.txt)
- [Labs 13–19 evidence map](docs/evidence-index.md). The Lab 14 verdicts are supporting evidence. The GS10 vintage check and the NVDA panel are standalone supporting work. The optimizer uses ETF prices and its sidebar inputs.
- [Week 12 studio record](docs/week-12.md) and [recording scripts](docs/video-outlines.md).

The historical annualized return screen and minimum-volatility search support the paper pilot. Live adoption requires stable weights, verified reserve terms, forward return evidence and an explicit cost allowance.
