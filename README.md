# Gammafest DSC 2026: White Nests Association

This repository contains the preserved research artifacts for the White Nests Association football score prediction pipeline. The project studies a long-horizon temporal forecasting problem: historical football matches are used to predict later match scorelines under a distribution shift between older training seasons and more modern test seasons.

## Competition Result

![Gammafest 2026 Most Creative Approach certificate](assets/gammafest_2026_most_creative_approach_certificate.png)

- Selected as Top 5 Finalist out of 298 teams in a Kaggle-style football score prediction competition.
- Received Honorable Mention for "Most Creative Approach" among finalist teams.

## Research Objective

Predict football match scorelines while handling three sources of instability:

- temporal drift between old and modern football data,
- heterogeneous segments such as tournament, gender, home/neutral status, and team history,
- sparse or cold-start rows where a single global model is unlikely to behave consistently.

The central modeling idea is not a single estimator. It is an adaptive ensemble pipeline that builds many candidate scoreline predictions, then routes each row or segment to the candidate that is most defensible under temporal validation behavior.

## Evaluation Metric

The project uses Augmented Weighted Mean Absolute Error (AW-MAE). Lower is better.

At match level, the metric combines:

- base absolute error over the two score components,
- an exact-score penalty,
- an outcome penalty for win/draw/loss mistakes,
- a goal-difference penalty,
- an outcome multiplier,
- tournament-specific weighting.

This makes the metric stricter than plain MAE: a prediction can be close in total goals but still be penalized if it misses the exact score, the match outcome, or the goal difference.

## Pipeline Summary

```mermaid
flowchart LR
    A[Match data] --> B[Temporal EDA]
    B --> C[Feature expansion]
    C --> D[Candidate models]
    D --> E[Candidate pool]
    E --> F[Row-wise expert routing]
    F --> G[Temporal validation and ablation]
    G --> H[Selected prediction pipeline]
    E -. coverage check .-> I[Fallback]
    I -. valid output .-> H
```

| Component | Role |
| --- | --- |
| Feature expansion | Builds historical, temporal, team, tournament, gender, and interaction-style representations. |
| Candidate models | Produces scoreline candidates from historical priors, tree models, neural/GPU models, and specialist variants. |
| Candidate pool | Stores multiple candidate predictions so the pipeline can choose between alternatives instead of trusting one model globally. |
| Row-wise expert routing | Chooses different candidates for different rows or segments based on row-level fit, confidence, and segment behavior. |
| Temporal gate | Searches gate configurations under temporal validation windows and compares sparse minima/maxima behavior. |
| Fallback | Ensures every row receives a valid scoreline even when a specialist candidate is weak or unavailable. |

## Main Model Families

| Name | Interpretation |
| --- | --- |
| `validation_hgb_raw` | Baseline validation model using raw common train/test features. |
| `ts_all_history` | Historical time-series feature family using team history, gender history, tournament history, and head-to-head signals. |
| `gating_v9_selected` | Selected confidence-gating candidate from the validation search family. |
| `segment_switcher` | Segment-aware switcher that chooses candidates based on team group, gender, tournament, and history density. |
| `row_survival_selector` | Selector that favors candidates that remain reliable across row groups and date groups. |
| `modern_specialists` | Specialist candidates focused on modern-era rows. |
| `candidate_ranker_zoo` | Meta-ranker trained over many candidate predictions to decide which candidate is most plausible for a row. |

## Repository Contents

| Artifact | Purpose |
| --- | --- |
| [notebooks/DSC26227_White Nests Association_Notebook.ipynb](<notebooks/DSC26227_White Nests Association_Notebook.ipynb>) | Main modeling notebook with high-dimensional feature expansion and model training workflow. |
| [notebooks/white_nests_validation_framework.ipynb](notebooks/white_nests_validation_framework.ipynb) | Validation notebook covering temporal holdout, grouped OOF prediction, AW-MAE, MAE/RMSE, exact-score accuracy, log-loss, calibration, and segment diagnostics. |
| [notebooks/white_nests_pipeline_timeframe_ablation.ipynb](notebooks/white_nests_pipeline_timeframe_ablation.ipynb) | Pipeline-level ablation by year/timeframe, including sparse minima/maxima analysis. |
| [notebooks/white_nests_full_historical_eda.ipynb](notebooks/white_nests_full_historical_eda.ipynb) | Full historical EDA covering train/test year distribution, tournament mix, scoreline behavior, world-cup-related views, regions, and country/team history. |
| [notebooks/white_nests_eda_reasoning.ipynb](notebooks/white_nests_eda_reasoning.ipynb) | EDA reasoning notebook used to connect raw data behavior to routing decisions. |
| [notebooks/white_nests_high_dimensional_model_visualization.ipynb](notebooks/white_nests_high_dimensional_model_visualization.ipynb) | Static and animated visualizations of high-dimensional model behavior. |
| [assets/gammafest_2026_most_creative_approach_certificate.png](assets/gammafest_2026_most_creative_approach_certificate.png) | Certificate documenting the Most Creative Approach honorable mention. |
| [REPRODUCIBILITY.md](REPRODUCIBILITY.md) | Practical notes for rerunning and interpreting the artifacts. |
| [requirements.txt](requirements.txt) | Minimal Python dependency list for local notebook execution. |

## Recommended Reading Order

1. Open `notebooks/white_nests_full_historical_eda.ipynb` to understand temporal drift, tournament concentration, and scoreline distribution.
2. Open `notebooks/white_nests_validation_framework.ipynb` to inspect the validation framework and metric implementation.
3. Open `notebooks/white_nests_pipeline_timeframe_ablation.ipynb` to compare pipeline behavior across years and sparse segments.
4. Use `notebooks/DSC26227_White Nests Association_Notebook.ipynb` as the main training and prediction workflow when the original data files are available.

## Reproducibility Notes

The original raw competition data and generated model/checkpoint folders are not included in this repository snapshot. The notebooks are preserved as scientific artifacts, but full reruns require the original `train.csv`, `test.csv`, and any generated candidate prediction artifacts expected by the notebooks.

For a local environment:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Some branches of the main notebook reference GPU-oriented tooling such as PyTorch and RAPIDS/cuML. CPU-only execution is still useful for EDA, validation inspection, and many baseline checks, but GPU-specific cells may require adaptation.

## Scientific Caveats

This repository treats temporal validation as the primary evidence source. Random K-fold is not sufficient for this dataset because rows are ordered by time and football score distributions change across eras.

Minima-based gate selection should be interpreted carefully: a configuration selected from many temporal windows can be strong for competition optimization, but the most rigorous generalization claim requires an untouched temporal holdout that is not used during gate search.

Leaderboard or submission-comparison files should be used only for final checking and audit. They should not be part of the training path for a scientifically defensible pipeline.

## References

- Chen, T. and Guestrin, C. (2016). XGBoost: A Scalable Tree Boosting System.
- Dorogush, A. V., Ershov, V., and Gulin, A. (2018). CatBoost: Gradient Boosting with Categorical Features Support.
- Breiman, L. (2001). Random Forests. Machine Learning, 45(1), 5-32.
- Dixon, M. J. and Coles, S. G. (1997). Modelling Association Football Scores and Inefficiencies in the Football Betting Market.
- Goodfellow, I., Bengio, Y., and Courville, A. (2016). Deep Learning. MIT Press.
