# Documentation Index

This folder documents the extracted LSNM2024 Network IDS workstream. The project is organized as **11 sequential steps** across two Jupyter notebooks: Steps 01–05 cover data preparation; Steps 06–11 cover model development, evaluation, and packaging.

## Start here

- [Project overview](PROJECT_OVERVIEW.md) — scope, tasks, data, and outputs.
- [Workflow and methodology](WORKFLOW_AND_METHODOLOGY.md) — end-to-end sequence, split policy, and evaluation approach.
- [Code reference](CODE_REFERENCE.md) — the main helper functions and how they are used.
- [Reproducibility and limitations](REPRODUCIBILITY_AND_LIMITATIONS.md) — setup, missing input artifacts, run order, and interpretation caveats.

## Step-by-step guides

| Step | Topic | Notebook |
|---|---|---|
| 01 | Environment, paths, and source integrity | Notebook 01 |
| 02 | Streaming archive catalog and label provenance | Notebook 01 |
| 03 | Behavioral features and 100-packet windows | Notebook 01 |
| 04 | EDA and behavioral diagnostics | Notebook 01 |
| 05 | Processed data, feature dictionary, and hand-off | Notebook 01 |
| 06 | Modeling environment and hand-off loading | Notebook 02 |
| 07 | Stratified train/validation/final-test split | Notebook 02 |
| 08 | Binary modeling and threshold freezing | Notebook 02 |
| 09 | Multiclass LightGBM modeling | Notebook 02 |
| 10 | One-time final test and diagnostics | Notebook 02 |
| 11 | Prediction contracts, registry, and model card | Notebook 02 |

Detailed guides:

- [Step 01](steps/STEP_01_environment_and_source_integrity.md)
- [Step 02](steps/STEP_02_streaming_archive_and_label_audit.md)
- [Step 03](steps/STEP_03_behavioral_feature_engineering.md)
- [Step 04](steps/STEP_04_eda_and_behavioral_diagnostics.md)
- [Step 05](steps/STEP_05_processed_export_and_handoff.md)
- [Step 06](steps/STEP_06_modeling_environment_and_handoff.md)
- [Step 07](steps/STEP_07_stratified_data_partitioning.md)
- [Step 08](steps/STEP_08_binary_modeling_and_threshold_freezing.md)
- [Step 09](steps/STEP_09_multiclass_modeling.md)
- [Step 10](steps/STEP_10_final_test_and_diagnostics.md)
- [Step 11](steps/STEP_11_prediction_contracts_registry_and_model_card.md)

## Published project artifacts

The generated documentation and reporting artifacts included in this repository are stored under [04_Reports/](../04_Reports/):

- [Dataset feature dictionary](../04_Reports/dataset_dictionaries/lsnm2024_feature_dictionary.md)
- [EDA report](../04_Reports/reports/03_lsnm2024_eda_report.md)
- [Model card](../04_Reports/model_cards/lsnm2024_model_card.md)

The notebook workflow may create additional local runtime outputs that are not committed to this repository. See [Reproducibility and Limitations](REPRODUCIBILITY_AND_LIMITATIONS.md).
