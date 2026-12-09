# AI Output Error Audit

## Statement on the use of AI

Weeks 2, 3 and 4 of this project (notebooks and reports) were carried out with the help of generative AI (Claude, Anthropic). The AI was used as a tool: to draft code, notebook text and report text, to suggest checks, and to go faster on repetitive parts. The work was supervised by the team at every step. Each member gave the constraints of their module (data, exploration, baselines, models), read the code and the outputs, checked the results against the data, and decided what was kept, corrected or removed. The choices of the project (the question, the target, the features, the validation plan, the metrics and the interpretation of the results) are the team's, and each member is responsible for being able to explain their module. The AI helped us to be more efficient and to reach a better level of rigour; it did not replace our judgement. The main interactions are listed in `PROMPT_LOG.md`, and the errors of the AI that we caught are listed below.

## Week 2 — flaws caught in AI outputs

| Module | AI flaw | Why it matters | Correction and check |
|---|---|---|---|
| M3 Baselines / decision rule | The first cost ratio of the decision threshold was computed in volatility points, which gave a threshold of about 0.48. | The loss of a volatility seller is a variance-swap P&L, (VIX/100)² − RV²; in volatility points the asymmetry of the costs is underestimated and the threshold is wrong. | Recomputed with the variance-swap P&L on the training part of each fold only: cost ratio of about 2.2 (the Week 1 figure) and a threshold of about 0.32. |
| M3 Baselines / calibration | A chronological Platt calibration was proposed, but it failed on the first fold: the 1994–1995 calibration window contains no losing day ("only one class"). | A calibration method that cannot be fitted on every fold breaks the comparison on identical folds. | Checked the class counts per fold; the calibration step was replaced, then removed from the final (simplified) notebook. |
| M1 Data | The volume-error rule suggested by the AI flagged isolated days only, but the 2011 errors form a block of days; a single lower threshold would also have flagged real half-day sessions (holidays). | Real low-volume days would have been "corrected", and the 2011 block would have been missed. | Explicit rule for the February–March 2011 block plus the isolated-day rule, with half-days excluded; checked by listing every flagged date. |
| All modules / text | Some comments of the notebook were drafted before the results were computed (sign of the VIX effect, reading of the boxplots, coefficients) and did not match the outputs. | A written conclusion that contradicts the numbers is a false claim in the deliverable. | Every comment was rewritten from the actual outputs after running the notebook. |


## Candidate audit cases

| Module owner | AI flaw to verify | Why it matters | Human check and correction |
|---|---|---|---|
| Maximilien Bernard - M1 Data | An AI-generated merge used `bfill` or nearest-date matching for an external series, making a future observation available on an earlier S&P 500 date. | This is direct look-ahead leakage and can make validation performance misleading. | Inspect source and merge dates; align backward only, apply the documented publication delays, and compare features recomputed on the full data with features recomputed after truncating at each sampled prediction date. Keep the actual assertion output. | 
| Hadrien Bertin - M2 Exploration | An AI suggested deleting or clipping the March 2020 S&P 500 crash return as an “outlier,” without evidence that it was a recording error. | Removing a genuine market event distorts the target and understates the crisis behavior relevant to the research question. | Verify the value against the source series; retain confirmed market events and correct only documented data errors. Separate observations from interpretation in the report. |
| Alexandre Damianos - M3 Baselines | An AI suggested a shuffled random split or scaling the full dataset before cross-validation. | Adjacent targets share future returns; random splitting and global fitting can leak information across folds. | Replace with chronological validation using the agreed 21-day gap; put scaling inside a pipeline fitted separately on each training fold. Check fold dates and fitted preprocessing boundaries. |
| Julie Yerolymos - M4 Models | An AI suggested using `fwd_rv` as a predictor, resampling before the temporal split, or selecting the decision threshold based on test results. | These choices expose the target or future distribution to model selection and invalidate the final test estimate. | Keep `fwd_rv` out of the feature list; resample only inside each training fold; choose models and thresholds without test labels; evaluate the test set once in Week 4. |
## Week 3 — flaws caught in AI outputs (to be verified by the module owner)

| Module owner | AI flaw | Why it matters | Correction and check |
|---|---|---|---|
| Julie Yerolymos - M4 Models | The first AI version of the LSTM early stopping crashed on fold 1 (`best_state` was `None`): in 1990–1995 the early-stopping days contained no losing day, so their PR-AUC was undefined and the "best epoch" was never recorded. | A model that cannot be trained on the first fold breaks the comparison on identical folds; a silent fallback could also have kept an untrained network. | The criterion now uses the PR-AUC when the early-stopping days contain losing days, and the cross-entropy loss otherwise; the best score starts at minus infinity. Checked by re-running the notebook: each fold prints its best epoch (1 to 13). |

## Week 4 — flaws caught in AI outputs

| Module | AI flaw | Why it matters | Correction and check |
|---|---|---|---|
| M4 Models / decision rule | The Week 1 plan used the threshold p* = C_FP/(C_FP+C_FN) on the predicted probability, but the models are trained with balanced class weights, so their probabilities are too high (reliability curves below the diagonal, Brier score worse than the majority class). | Applying p* to uncalibrated probabilities gives a meaningless threshold. | The threshold is chosen on out-of-fold predictions of the training period (same 5 folds) by maximising the variance-swap P&L, "always sell" being one of the candidates, then applied once on the test period. |
| M4 Models / text | A first draft of the Week 4 notebook said that the test period had more losing days than the training period. | The output shows the opposite (10.2% against 14.7%); the reading of the floor of the PR-AUC depends on it. | Rewritten from the actual table, and all readings of the final notebook and report checked against the saved results. |
