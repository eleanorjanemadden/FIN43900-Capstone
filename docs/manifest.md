# FIN 43900 Capstone submission manifest

This manifest indexes the capstone submission. The video timings below are approximate final caption timestamps.

| Deliverable | Location or status |
|---|---|
| GitHub repository | [FIN43900-Capstone](https://github.com/eleanorjanemadden/FIN43900-Capstone) |
| Setup, launch, and archived allocation | [README](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/README.md#run) |
| Decision memo | [Meridian committee decision memo](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/docs/decision-memo.md) |
| Launch post | [Launch-post draft](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/docs/launch-post.md) |
| Validation and AI use | [Capstone validation record](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/docs/validation-and-ai-use.md) |
| Locked Changed-Input Record | [Changed-input evidence](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/docs/validation-and-ai-use.md#locked-changed-input-record). [AI-off pre-run prediction commit](https://github.com/eleanorjanemadden/FIN43900-Capstone/commit/42539f59ae3e4f7721730942e94cade652484019). |
| Executed capstone cases | [Archived and authorized cases](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/docs/validation-and-ai-use.md#observed-result-and-reconciliation), [deferral case](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/docs/validation-and-ai-use.md#challenge-and-independent-system-comparison), and [higher-objective stress](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/docs/validation-and-ai-use.md#observed-result--higher-return-objective) |
| Fresh-clone reproduction | [Reviewer’s reported reproduction](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/docs/validation-and-ai-use.md#reproduction-from-a-fresh-clone) |
| App and validation code | [Streamlit app](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/app.py) and [validation suite](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/validate.py) |
| AI component | [committee_ai.py](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/committee_ai.py) → `interpret_committee_note()` uses Purdue GenAI Studio’s `gpt-oss:120b`. Gemini 3.8 was an independent comparison in the deferral test. |
| Capstone video 1 and transcript | [How I built it with AI](https://youtu.be/WVRXOEdNTkM) (Unlisted, about 3:30, limit 6:00) · [Corrected caption transcript](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/docs/capstone-video-1.srt) |
| Capstone video 2 and transcript | [Technical walkthrough](https://youtu.be/V1z3-Q1IHMQ) (Unlisted, about 7:38, limit 10:00) · [Corrected caption transcript](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/docs/capstone-video-2.srt) |
| Capstone video 3 and transcript | [Committee recommendation](https://youtu.be/LXa-YEGnH9E) (Unlisted, about 4:57, limit 8:00) · [Corrected caption transcript](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/docs/capstone-video-3.srt) |

## Reused work and provenance

- The valuation uses the [pinned Project 1 engine](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/apple_valuation/dated_refresh.py) and its [source ledger](https://github.com/eleanorjanemadden/Project-1-Corporate-Finance-Application-Apple-Inc./blob/b1800da9abd4eaca9905f087b273cfda1922476a/Additional%20files/docs/source_ledger.csv).
- The portfolio uses the [inherited Project 2 mandate](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/PROJECT2-MANDATE.md), [optimizer](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/portfolio.py), and [frozen ETF inputs](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/prices.csv). The original [Project 2 evidence map](https://github.com/eleanorjanemadden/Project-2/blob/main/docs/evidence-index.md) indexes the supporting lab work.
- The capstone adds the [aligned AAPL series](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/data/aapl_monthly.csv). The [validation record](https://github.com/eleanorjanemadden/FIN43900-Capstone/blob/main/docs/validation-and-ai-use.md#project-2-evidence-carried-forward) identifies the inherited window, cost, and GS10 checks used in the capstone.
