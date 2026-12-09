# Will the volatility seller lose next month? (ESILV A4, Machine Learning project)

Team: Alexandre Damianos, Maximilien Bernard, Hadrien Bertin, Julie Yerolymos.

Each trading day we predict whether the volatility realized over the next 21 days will be above the VIX, i.e. whether a seller of S&P 500 volatility will lose over the next month.

## Organisation

| Week | Notebook | Report |
|---|---|---|
| Week 1: project definition | (data sources: `vix_project_data.zip`, `vix_dataset.csv`) | `report/week1_project_specification.pdf` |
| Week 2: data preparation and baselines | `notebooks/week2/week2_data_preparation_baselines.ipynb` | `report/week2_data_preparation_and_baseline.pdf` |
| Week 3: improving the standard AutoML (v0.2 to v0.4), real target | `notebooks/week3_real_target/week3_improving_automl_real_target.ipynb` | `report/week3_real_target/week3_improving_automl_real_target.pdf` |
| Week 3: same models on a simulated target (positive control) | `notebooks/week3/week3_improving_automl.ipynb` | `report/week3_improving_automl.pdf` |
| Week 4: final evaluation on the test period | `notebooks/week4/week4_final_evaluation.ipynb` | `report/week4_final_report.pdf` (final report) |

- Data: `notebooks/week2/data/` (raw downloads and clean dataset, real target), `notebooks/week3/data/` (simulated target, used as a positive control).
- Result tables: `notebooks/week3_real_target/results/`, `notebooks/week3/results/`, `notebooks/week4/results/`. Figures: `report/figures/`.
- AI governance: `ai_governance/PROMPT_LOG.md`, `ai_governance/AI_AUDIT.md`, `ai_governance/CONTRIBUTIONS.md`.

## How to run

```bash
pip install -r requirements.txt
cd notebooks/week4
jupyter nbconvert --to notebook --execute week4_final_evaluation.ipynb
```

Each notebook must be run from its own folder (relative paths). The Week 2 notebook rebuilds the clean dataset from the saved raw files; Week 3 and Week 4 read the saved datasets. The 2023 to 2026 test period is used only in Week 4.
