# AI Prompt Log

> **Illustrative draft for comparison — not a verified transcript.** The four prompts below are proposed examples designed to meet the LAB5 governance criteria. They have not been confirmed as prompts actually sent to an AI system. Before submission, replace or verify each entry against the real interaction history, add its date and tool/model, and record the actual output and human checks. Do not present these examples as historical evidence unless verified.

## Interaction 1 — M1 data preparation and leakage safeguards

- **Owner:** Maximilien Bernard
- **Date / tool / model:** To be completed from the actual interaction history.
- **Status:** Illustrative prompt; not verified as sent.
- **High-stakes decision:** Aligning raw time series and constructing predictors without look-ahead leakage.
- **Proposed prompt:**

  > Help review a Python preprocessing design for the daily volatility-seller dataset. Preserve this schema: a Date-indexed table with `sp500_close`, `sp500_volume`, `vix_close`, `dxy`, `brent`, and `baa10y`; predictive columns must be listed separately from `fwd_rv` and `y`. Define `y` using only S&P 500 returns from t+1 through t+21. Every predictor must use information available at or before the close of t. Align external series using backward-looking observations only and apply the documented publication delays. Do not use backward fill, centered windows, future-derived imputation, or the target/future volatility as predictors. State every assumption, flag any unverified publication-lag assumption, and propose a test that recomputes features after truncating all inputs at t. Return a table of feature name, formula, maximum source date, and expected availability.

- **Constraints to retain in the actual record:** Separate target-only columns from model features; explicitly expose timing assumptions; require a truncation-based leakage check; do not silently invent source metadata.
- **Human verification to document:** Compare formulas and source timing with the raw files and project specification; run the truncation test; record the actual test result and any corrections.
- **Repository evidence to link after verification:** Week 2 notebook sections 1–5 and the generated clean dataset.

## Interaction 2 — M2 exploratory analysis

- **Owner:** Hadrien Bertin
- **Date / tool / model:** To be completed from the actual interaction history.
- **Status:** Illustrative prompt; not verified as sent.
- **High-stakes decision:** Choosing descriptive plots and interpreting an imbalanced, temporally clustered target without inspecting the held-out test period.
- **Proposed prompt:**

  > Review an exploratory-analysis plan for the cleaned daily dataset. Use only rows dated through 2022-11-30 for any plot, statistic, feature comparison, or interpretation involving `y`; do not inspect or summarize test labels from 2023 onward. Produce: (1) missing-value counts and handling rationale, (2) target prevalence overall and by year, (3) a correlation table for training features, and (4) concise captions for target-over-time and feature/target plots. Treat correlations as descriptive, not proof of causality or proof that leakage is absent. Do not remove genuine crisis observations solely because they are extreme. Return each claim with the calculation or plot that supports it, and label any hypothesis as a hypothesis.

- **Constraints to retain in the actual record:** Training-period-only target analysis; no test-driven feature selection; distinguish descriptive association from causal claims; preserve verified extreme events.
- **Human verification to document:** Recompute reported counts and percentages from the training subset; check figure inputs and captions; verify that actual outliers were not silently removed.
- **Repository evidence to link after verification:** Week 2 notebook section 6 and the associated figures.

## Interaction 3 — M3 temporal validation and baselines

- **Owner:** Alexandre Damianos
- **Date / tool / model:** To be completed from the actual interaction history.
- **Status:** Illustrative prompt; not verified as sent.
- **High-stakes decision:** Selecting a baseline evaluation protocol that avoids overlap leakage and gives useful metrics for the minority class.
- **Proposed prompt:**

  > Propose a reproducible scikit-learn evaluation plan for the following fixed protocol: training/development period 1990-04-02 through 2022-11-30; purge December 2022; reserve 2023-01-03 through 2026-08-31 for the final Week 4 test. Use five chronological validation folds with `TimeSeriesSplit(n_splits=5, gap=21)`. Compare a majority-class classifier, the available prior-month target (`y_lag21`), and a class-weighted logistic regression. Fit `StandardScaler` only inside a training-fold pipeline. Never shuffle, fit preprocessing on validation/test rows, tune on the final test set, or include `fwd_rv` among predictors. Report fold-wise and mean PR-AUC, each fold's prevalence, ROC-AUC, recall, precision, F1, accuracy, and confusion matrices at a clearly stated threshold. Return pseudocode and a checklist of assertions; do not invent metric values.

- **Constraints to retain in the actual record:** Fixed chronological boundaries; purge and 21-row gap; training-fold-only fitting; PR-AUC as primary metric; metrics must be computed from actual predictions.
- **Human verification to document:** Inspect split indices and fold dates; verify pipeline fitting; independently recompute selected metrics from saved predictions.
- **Repository evidence to link after verification:** Week 2 notebook sections 7–8 and the saved clean dataset with split labels.

## Interaction 4 — M4 model-comparison protocol

- **Owner:** Julie Yerolymos
- **Date / tool / model:** To be completed from the actual interaction history.
- **Status:** Illustrative prompt; not verified as sent.
- **High-stakes decision:** Extending the baseline without changing validation conditions or leaking information through resampling, tuning, calibration, or threshold selection.
- **Proposed prompt:**

  > Design a Week 3 comparison plan for k-NN, RBF SVM, decision tree, random forest, and gradient boosting against the existing logistic-regression baseline. Reuse exactly the agreed five chronological folds and 21-day gap. Put scaling, feature selection, resampling, and calibration inside the training-fold pipeline; resample training data only. Keep the 2023–2026 test set untouched until the single final Week 4 evaluation. Choose hyperparameters and any decision threshold using training/validation data only, and state how the cost assumptions are estimated without test labels. Return a model-by-fold result schema with columns `model`, `fold`, `train_end`, `validation_start`, `PR-AUC`, `ROC-AUC`, `recall`, `precision`, `Brier`, and `threshold`. Do not claim a model wins until actual results are available.

- **Constraints to retain in the actual record:** Same folds and metrics as baseline; all fitted transformations/resampling inside each training fold; no test use for tuning or threshold choice; no fabricated results.
- **Human verification to document:** Review pipeline boundaries and fold consistency; verify the test set was not loaded during model selection; record actual model outputs and decisions.
- **Repository evidence to link after verification:** Week 3 experiment code, fold definitions, and the final Week 4 evaluation record.
## Interaction 5 — Week 3 models (v0.2 to v0.4), notebook and report

- **Owner:** Hadrien Bertin (requested and ran this interaction); review of the code by the M4 module owner, Julie Yerolymos
- **Date / tool / model:** 2026-12-07 / Claude (Anthropic), model Claude Opus 5.5
- **Status:** real interaction. The Week 3 notebook (`notebooks/week3/week3_improving_automl.ipynb`) and the Week 3 report (`report/week3_improving_automl.tex`) were drafted by the AI from this request; the module owner must review and be able to explain every line before submission.
- **High-stakes decision:** choice of the Week 3 models, of the tuning protocol and of the comparison with the baseline without touching the test set.
- **Prompt (summary of the constraints given):** follow only the Step 3 instructions of the project guidelines (limitations of v0.1, grid search of the course algorithms, ensembles, one algorithm outside the course justified by a paper, comparison with the baseline) and LAB 6 part II; reuse the Week 2 clean dataset, the same `TimeSeriesSplit(n_splits=5, gap=21)` folds and PR-AUC as main metric; never load the 2023–2026 test set; keep the format and level of the Week 2 report.
- **Constraints visible in the output:** `cv=tscv` and `scoring="average_precision"` in every `GridSearchCV`; scaler inside the pipeline (LSTM: fitted on the training part of each fold); class weights instead of resampling; selection bias of the grid search reported (best vs median configuration); references checked (Hochreiter and Schmidhuber 1997; Fischer and Krauss 2018, DOI 10.1016/j.ejor.2017.11.054).
- **Human verification to document:** re-run the notebook from scratch (results are deterministic: two runs gave identical tables), check that the baseline gives again 0.215, check that the test rows are never used, read the LSTM code.
