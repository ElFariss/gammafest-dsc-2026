# Reproducibility Notes

This file documents how to interpret and rerun the remaining artifacts in this repository.

## Data Contract

The notebooks assume match-level football data with at least these conceptual fields:

- teams and opponent teams,
- goals for both sides,
- match date or year,
- tournament,
- gender,
- home/away or neutral context.

The original raw `train.csv` and `test.csv` files are not present in this snapshot. Place them in the path expected by the notebook before rerunning. If the notebook has path constants, update only those constants rather than rewriting modeling logic.

## Execution Order

Recommended order for a clean rerun:

1. Run `notebooks/white_nests_full_historical_eda.ipynb` to verify the data shape and temporal coverage.
2. Run `notebooks/white_nests_validation_framework.ipynb` to verify the AW-MAE implementation and validation protocol.
3. Run `notebooks/DSC26227_White Nests Association_Notebook.ipynb` for feature construction, candidate model training, and prediction generation.
4. Run `notebooks/white_nests_pipeline_timeframe_ablation.ipynb` after candidate predictions exist to compare full pipeline behavior across years and sparse timeframes.
5. Run `notebooks/white_nests_high_dimensional_model_visualization.ipynb` only after the required prediction/error artifacts are available.

## Validation Discipline

The most defensible validation evidence is temporal:

- train on past periods,
- validate on later periods,
- avoid random row splits that mix eras,
- keep two rows from the same match together when constructing out-of-fold predictions,
- report AW-MAE together with MAE, RMSE, exact-score accuracy, log-loss, and calibration diagnostics.

Pipeline selection and final reporting should be separated. A gate selected because it minimizes validation AW-MAE should be reported as a searched validation result unless it is later evaluated on an untouched temporal holdout.

## Artifact Policy

Large or regenerable artifacts should stay out of git unless they are intentionally curated:

- raw data,
- generated model checkpoints,
- candidate prediction dumps,
- notebook output folders,
- temporary figures.

If a generated artifact is required to reproduce a specific figure or result, record the command, seed, input file, and output path in the relevant notebook markdown cell.

## Minimum Result Checklist

Before reporting a model result, record:

- data boundary used for training and validation,
- number of validation rows or matches,
- AW-MAE formula version,
- candidate model family,
- routing or gating rule,
- fallback percentage,
- exact-score accuracy,
- outcome accuracy,
- calibration check if confidence is used,
- whether the result came from search validation or untouched holdout.
