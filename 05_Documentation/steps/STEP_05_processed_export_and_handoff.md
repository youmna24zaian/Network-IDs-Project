# Step 05 — Processed Data Export, Feature Dictionary & EDA Hand-off

## Objective

Persist the engineered windows and create the metadata/documentation contract required by the modeling notebook.

## Inputs and prerequisites

- `df_windows`, `FEATURE_COLS`, capture catalog information, source archive checksum, and generated EDA figures.

## Code walkthrough

1. The window table is written to Parquet when the required engine is available; the code has a Pickle fallback when Parquet writing is unavailable.
2. A feature dictionary is generated in both JSON and Markdown formats to describe the engineered feature set.
3. The EDA hand-off JSON stores the processed file path/format, feature names, window size, source checksum, and other metadata required by the modeling notebook.
4. An English EDA report records the audit and exploratory findings for later review.
5. The final status messages print the paths of the processed windows, hand-off JSON, feature dictionary, and EDA report.

## Outputs

- `data/processed/lsnm2024/lsnm2024_clean_windows.parquet` or the Pickle fallback.
- `outputs/eda/lsnm2024/lsnm2024_eda_handoff_v1.json`.
- `docs/dataset_dictionaries/lsnm2024_feature_dictionary.md` and `.json`.
- `docs/reports/03_lsnm2024_eda_report.md`.

## Validation checklist

- Confirm the saved dataset exists and that the hand-off file references the same path and format.
- Check that the feature-name list matches the engineered table columns after traceability/target columns are excluded.
- Run this step successfully before opening the modeling notebook.

## Limitations and interpretation

- The processed Parquet/Pickle window dataset was not present in the supplied source archive used for this portfolio extraction; it must be generated from the original raw dataset.

## Next stage

Run [Step 06](STEP_06_modeling_environment_and_handoff.md) in Notebook 02 after confirming the processed dataset and hand-off JSON exist.
