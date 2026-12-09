# AI Prompt Log

## Part A — Prompt guardrails per module

The four entries below are prompt templates. For each module they state the constraints that any AI request on this module has to respect (data leakage, chronological validation, metrics, use of the test period), and the human checks that go with it. They are guardrails, not the transcript of one specific session: the real interactions with the AI are listed in Part B.
### Template 1 — M1 data preparation and leakage safeguards

- **Owner:** Maximilien Bernard
- **High-stakes decision:** Aligning raw time series and constructing predictors without look-ahead leakage.
- **Prompt template:**

  > Help review a Python preprocessing design for the daily volatility-seller dataset. Preserve this schema: a Date-indexed table with `sp500_close`, `sp500_volume`, `vix_close`, `dxy`, `brent`, and `baa10y`; predictive columns must be listed separately from `fwd_rv` and `y`. Define `y` using only S&P 500 returns from t+1 through t+21. Every predictor must use information available at or before the close of t. Align external series using backward-looking observations only and apply the documented publication delays. Do not use backward fill, centered windows, future-derived imputation, or the target/future volatility as predictors. State every assumption, flag any unverified publication-lag assumption, and propose a test that recomputes features after truncating all inputs at t. Return a table of feature name, formula, maximum source date, and expected availability.

- **Constraints:** Separate target-only columns from model features; explicitly expose timing assumptions; require a truncation-based leakage check; do not silently invent source metadata.
- **Human checks:** Compare formulas and source timing with the raw files and project specification; run the truncation test; record the actual test result and any corrections.
- **Where in the repository:** Week 2 notebook sections 1–5 and the generated clean dataset.

### Template 2 — M2 exploratory analysis

- **Owner:** Hadrien Bertin
- **High-stakes decision:** Choosing descriptive plots and interpreting an imbalanced, temporally clustered target without inspecting the held-out test period.
- **Prompt template:**

  > Review an exploratory-analysis plan for the cleaned daily dataset. Use only rows dated through 2022-11-30 for any plot, statistic, feature comparison, or interpretation involving `y`; do not inspect or summarize test labels from 2023 onward. Produce: (1) missing-value counts and handling rationale, (2) target prevalence overall and by year, (3) a correlation table for training features, and (4) concise captions for target-over-time and feature/target plots. Treat correlations as descriptive, not proof of causality or proof that leakage is absent. Do not remove genuine crisis observations solely because they are extreme. Return each claim with the calculation or plot that supports it, and label any hypothesis as a hypothesis.

- **Constraints:** Training-period-only target analysis; no test-driven feature selection; distinguish descriptive association from causal claims; preserve verified extreme events.
- **Human checks:** Recompute reported counts and percentages from the training subset; check figure inputs and captions; verify that actual outliers were not silently removed.
- **Where in the repository:** Week 2 notebook section 6 and the associated figures.

### Template 3 — M3 temporal validation and baselines

- **Owner:** Alexandre Damianos
- **High-stakes decision:** Selecting a baseline evaluation protocol that avoids overlap leakage and gives useful metrics for the minority class.
- **Prompt template:**

  > Propose a reproducible scikit-learn evaluation plan for the following fixed protocol: training/development period 1990-04-02 through 2022-11-30; purge December 2022; reserve 2023-01-03 through 2026-08-31 for the final Week 4 test. Use five chronological validation folds with `TimeSeriesSplit(n_splits=5, gap=21)`. Compare a majority-class classifier, the available prior-month target (`y_lag21`), and a class-weighted logistic regression. Fit `StandardScaler` only inside a training-fold pipeline. Never shuffle, fit preprocessing on validation/test rows, tune on the final test set, or include `fwd_rv` among predictors. Report fold-wise and mean PR-AUC, each fold's prevalence, ROC-AUC, recall, precision, F1, accuracy, and confusion matrices at a clearly stated threshold. Return pseudocode and a checklist of assertions; do not invent metric values.

- **Constraints:** Fixed chronological boundaries; purge and 21-row gap; training-fold-only fitting; PR-AUC as primary metric; metrics must be computed from actual predictions.
- **Human checks:** Inspect split indices and fold dates; verify pipeline fitting; independently recompute selected metrics from saved predictions.
- **Where in the repository:** Week 2 notebook sections 7–8 and the saved clean dataset with split labels.

### Template 4 — M4 model-comparison protocol

- **Owner:** Julie Yerolymos
- **High-stakes decision:** Extending the baseline without changing validation conditions or leaking information through resampling, tuning, calibration, or threshold selection.
- **Prompt template:**

  > Design a Week 3 comparison plan for k-NN, RBF SVM, decision tree, random forest, and gradient boosting against the existing logistic-regression baseline. Reuse exactly the agreed five chronological folds and 21-day gap. Put scaling, feature selection, resampling, and calibration inside the training-fold pipeline; resample training data only. Keep the 2023–2026 test set untouched until the single final Week 4 evaluation. Choose hyperparameters and any decision threshold using training/validation data only, and state how the cost assumptions are estimated without test labels. Return a model-by-fold result schema with columns `model`, `fold`, `train_end`, `validation_start`, `PR-AUC`, `ROC-AUC`, `recall`, `precision`, `Brier`, and `threshold`. Do not claim a model wins until actual results are available.


- **Human checks:** Review pipeline boundaries and fold consistency; verify the test set was not loaded during model selection; record actual model outputs and decisions.
- **Where in the repository:** Week 3 experiment code, fold definitions, and the final Week 4 evaluation record.
## Part B — Real interactions

### Interaction 1 — Week 2 data preparation and baselines, notebook

- **Owner:** Julie Yerolymos (requested and reviewed); the Week 2 notebook was then simplified by Alexandre Damianos and the report written by Maximilien Bernard and Alexandre Damianos.
- **Date / tool / model:** 2026-12-02 (commit `c4a52d2`) / Claude (Anthropic), Claude Code.
- **High-stakes decision:** cleaning and alignment of the five series, construction of the target and of the features without look-ahead, choice of the split, of the baselines and of the metrics.
- **Prompt (summary of the constraints given):** follow the Week 2 plan in nine parts (data collection, cleaning and merging, feature engineering, leakage verification, exploratory analysis, train/test split, baselines, evaluation on validation only, conclusion); only methods of Lessons 1 to 3; chronological split with the test period 2023 to 2026 never used; `TimeSeriesSplit` with a 21-day gap; scaler inside the pipeline; PR-AUC as main metric because of the imbalance; `random_state=42`; simple English for the text.
- **Constraints visible in the output:** publication delays of the external series (credit spread and dollar 1 day, Brent 5 days); `y_lag21` instead of `y_lag1`; truncation test of every feature on 40 random days; December 2022 purged; three baselines (majority class, persistence, balanced logistic regression).
- **Human checks:** notebook re-run from scratch; leakage tests read and checked; every comment of the notebook compared with the actual outputs (several were rewritten, see `AI_AUDIT.md`); review of the notebook by the team, who then simplified it.

### Interaction 2 — Week 3 models (v0.2 to v0.4), notebook and report

- **Owner:** Hadrien Bertin (requested and ran this interaction); review of the code by the M4 module owner, Julie Yerolymos
- **Date / tool / model:** 2026-12-07 / Claude (Anthropic), model Claude Opus 5.5
- **Status:** real interaction. The Week 3 notebook on the real target (now `notebooks/week3_real_target/week3_improving_automl_real_target.ipynb`) and its report (now `report/week3_real_target/`) were drafted by the AI from this request; the module owner must review and be able to explain every line before submission.
- **High-stakes decision:** choice of the Week 3 models, of the tuning protocol and of the comparison with the baseline without touching the test set.
- **Prompt (summary of the constraints given):** follow only the Step 3 instructions of the project guidelines (limitations of v0.1, grid search of the course algorithms, ensembles, one algorithm outside the course justified by a paper, comparison with the baseline) and LAB 6 part II; reuse the Week 2 clean dataset, the same `TimeSeriesSplit(n_splits=5, gap=21)` folds and PR-AUC as main metric; never load the 2023–2026 test set; keep the format and level of the Week 2 report.
- **Constraints visible in the output:** `cv=tscv` and `scoring="average_precision"` in every `GridSearchCV`; scaler inside the pipeline (LSTM: fitted on the training part of each fold); class weights instead of resampling; selection bias of the grid search reported (best vs median configuration); references checked (Hochreiter and Schmidhuber 1997; Fischer and Krauss 2018, DOI 10.1016/j.ejor.2017.11.054).

### Interaction 3 — Week 4 final evaluation and final report

- **Owner:** Julie Yerolymos (requested and reviewed).
- **Date / tool / model:** 2026-12-09 / Claude (Anthropic), Claude Code.
- **High-stakes decision:** the single evaluation on the test period, the decision threshold and the interpretation of the final results.
- **Prompt (summary of the constraints given):** evaluate once on 2023 to 2026 the three models fixed at the end of Week 3 (baseline v0.1, gradient boosting, bagging), without changing their hyperparameters; do it on the real target and, separately, on the simulated target used as a positive control; confidence intervals; calibration; a decision threshold chosen without the test period; write the final report following the report structure of the guidelines.
- **Constraints visible in the output:** models fitted once on the training period; moving-block bootstrap (blocks of 21 days) with paired differences; threshold chosen on out-of-fold predictions of the training period; the two targets always reported side by side, never mixed.
- **Human checks:** results compared with the Week 3 validation scores; readings of the notebook checked against the saved tables (one wrong sentence corrected, see `AI_AUDIT.md`); final report read against the notebook outputs.
