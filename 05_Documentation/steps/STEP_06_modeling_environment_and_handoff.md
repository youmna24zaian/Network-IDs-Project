# Step 06 — Modeling Environment & Processed Hand-off Loading

## Objective

Initialize the modeling environment, load the processed windows and metadata contract created by Notebook 01, and prepare output locations for models, metrics, predictions, figures, and model cards.

## Inputs and prerequisites

- The Step 05 processed windows file.
- The Step 05 `lsnm2024_eda_handoff_v1.json` file.
- Modeling dependencies, including scikit-learn and LightGBM.

## Code walkthrough

1. The notebook imports the classification, preprocessing, plotting, serialization, and metric utilities used in later steps.
2. `SEED`, `MODEL_VERSION`, `FPR_POLICY_CAP`, and `RUN_FINAL_TEST_ONCE` define reproducibility, artifact versioning, the validation FPR policy cap (0.4%), and the final-test execution guard.
3. `ROOT` is resolved and model/metric/prediction/figure/model-card output directories are created.
4. The hand-off JSON is loaded, then the processed window data is read from Parquet or Pickle according to `processed_format`.
5. `FEATURE_COLS` and `RAW_SHA256` are restored from the hand-off contract, keeping the modeling inputs tied to the preprocessing run.

## Outputs

- Loaded dataframe `df`.
- Feature list `FEATURE_COLS`, source checksum `RAW_SHA256`, and output-directory constants.

## Validation checklist

- Confirm the data path and dataframe shape printed by the notebook.
- Confirm the feature count and source checksum match the Step 05 hand-off.
- The modeling notebook depends on the hand-off contract; do not bypass it by manually selecting a different set of columns.

## Limitations and interpretation

- The processed windows file and trained model artifacts are not included in this ZIP extraction. Step 05 must be run first to generate the processed input.

## Next stage

Refer to [Step 07](STEP_07_stratified_data_partitioning.md) for the next phase.
