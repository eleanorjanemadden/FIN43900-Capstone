# FIN 43900 Capstone submission manifest (draft)

This manifest indexes the current capstone files. The recording and transcript entries will be completed when the capstone links are available.

| Deliverable | Location or status |
|---|---|
| Setup, launch, and archived allocation | [README](../README.md#run) |
| Decision memo | [Meridian committee decision memo](decision-memo.md) |
| Launch post | [Launch-post draft](launch-post.md) |
| Validation and AI use | [Capstone validation record](validation-and-ai-use.md) |
| Locked Changed-Input Record | [AI-off prediction, pre-run commit, and reconciliation](validation-and-ai-use.md#locked-changed-input-record) |
| Executed capstone cases | [Archived and authorized cases](validation-and-ai-use.md#observed-result-and-reconciliation), [deferral case](validation-and-ai-use.md#challenge-and-independent-system-comparison), and [higher-objective stress](validation-and-ai-use.md#observed-result--higher-return-objective) |
| Fresh-clone reproduction | [Reviewer’s reported reproduction](validation-and-ai-use.md#reproduction-from-a-fresh-clone) |
| App and validation code | [Streamlit app](../app.py) and [validation suite](../validate.py) |
| AI component | [committee_ai.py](../committee_ai.py) → `interpret_committee_note()` uses Purdue GenAI Studio’s `gpt-oss:120b`. Gemini 3.8 was an independent comparison in the deferral test. |
| Capstone video 1 and transcript | Video pending. Transcript pending. |
| Capstone video 2 and transcript | Video pending. Transcript pending. |
| Capstone video 3 and transcript | Video pending. Transcript pending. |

## Reused work and provenance

- The valuation uses the [pinned Project 1 engine](../apple_valuation/dated_refresh.py) and its [source ledger](https://github.com/eleanorjanemadden/Project-1-Corporate-Finance-Application-Apple-Inc./blob/b1800da9abd4eaca9905f087b273cfda1922476a/Additional%20files/docs/source_ledger.csv).
- The portfolio uses the [inherited Project 2 mandate](../PROJECT2-MANDATE.md), [optimizer](../portfolio.py), and [frozen ETF inputs](../prices.csv). The original [Project 2 evidence map](https://github.com/eleanorjanemadden/Project-2/blob/main/docs/evidence-index.md) indexes the supporting lab work.
- The capstone adds the [aligned AAPL series](../data/aapl_monthly.csv). The [validation record](validation-and-ai-use.md#project-2-evidence-carried-forward) identifies the inherited window, cost, and GS10 checks used in the capstone.
