# Contributions and Module Ownership


## Team

| Member | Module | Ownership and responsibilities | Status / evidence |
|---|---|---|---|
| Maximilien Bernard | M1 - Data | Collect and audit the five source series; clean and align observations; construct features and target; document and test leakage safeguards. | Data collection, quality audit, cleaning, target construction and leakage tests. LaTeX reports of the project specification and of the data preparation. |
| Hadrien Bertin | M2 - Exploration | Examine data quality, target distribution, temporal behavior, feature relationships, and relevant visualizations using the training period only. | Descriptive statistics, target distribution, correlations and feature analysis on the training period. Also implemented the comparison of the advanced models on the real target (grid search, ensembles, LSTM). |
| Alexandre Damianos | M3 - Baselines | Define chronological train/validation/test splits; implement majority-class, persistence, and logistic-regression baselines; evaluate with suitable metrics. | Initial dataset (data card and build script). Pipelines, chronological split and baselines (majority class, persistence, logistic regression) with their evaluation; simplification of the data-preparation notebook and its result figures. Positive-control experiment on a simulated target. |
| Julie Yerolymos | M4 - Models | Develop and compare advanced models and ensembles against the baselines using the agreed temporal validation; contribute to final test evaluation. | Models and final test evaluation: training of the selected models and single evaluation on the test period (calibration, cost-based decision threshold, confidence intervals), on the real and the simulated target. Final report (synthesis of the whole project); organisation of the deliverables (README) and AI governance. |

The implementation was shared within the team; who ran each AI interaction is recorded in `PROMPT_LOG.md`.

## Shared responsibilities

- All members review the data definitions, split design, and reported results before submission.
- Each member is responsible for being able to explain and defend their own module and its assumptions.
- AI-generated code, analysis, and text must be independently checked by the responsible module owner. Record material AI assistance and verified errors in `PROMPT_LOG.md` and `AI_AUDIT.md`.
- Update this table when work is transferred or shared. Do not infer individual authorship from a section label alone; record actual implementation, review, and validation contributions.

