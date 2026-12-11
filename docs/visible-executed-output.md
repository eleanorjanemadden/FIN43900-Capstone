# Visible executed output — archived capstone case

This record summarizes the AAPL-enabled archived case reported on December 10, 2026 and reproduced by a reviewer from a fresh clone. [Observed results](validation-and-ai-use.md#observed-result-and-reconciliation) · [Fresh-clone reproduction](validation-and-ai-use.md#reproduction-from-a-fresh-clone)

| Material input | Archived setting |
|---|---|
| Apple valuation as of July 31, 2026 | $119.60 estimated fair value per share |
| Archived Apple close and comparison price | $308.91 per share on July 31, 2026. The same close is embedded in the valuation’s cost-of-capital calculation. |
| Frozen portfolio input | 59 monthly returns through September 2026, with bundled AAPL enabled. The portfolio window includes observations after the valuation date. |
| Portfolio constraints | Long-only, fully invested, five-percentage-point weight increments, 6.50% numerical after-cost return screen and 3% minimum reserve. BIL and IEF are reserve eligible. |
| Additional annual cost | 0 basis points |
| Direct AAPL cap | 0% valuation-based and 0% effective. The archived price exceeds estimated fair value. |

| Constrained output | Result |
|---|---|
| Portfolio weights | **60% BIL, 40% VT, 0% IEF, 0% LQD, 0% direct AAPL** |
| Estimated annual return after additional cost | **6.6145%** |
| Estimated annual volatility | **6.0518%** |
| Reserve-eligible weight | **60%** |
| Screens | Passes the numerical return screen, reserve floor and inherited ETF universe rule. Issuer exposure and liquidity remain unresolved. |

**Decision.** Continue the 90-day paper pilot at 60% BIL / 40% VT with 0% direct AAPL and $0 live capital. Approve the system for paper-pilot scenario analysis and defer live allocation approval. The historical return estimate leaves the rolling five-year net CPI + 4% objective unverified. [Decision memo](decision-memo.md) · [Draft mandate](../PROJECT2-MANDATE.md)
