# AI Output Error Audit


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
