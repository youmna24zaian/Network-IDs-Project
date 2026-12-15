# Reports and Model Artifacts

This folder contains the curated reports, feature documentation, model-card metadata, evaluation outputs, and figures for the LSNM2024 Network IDS workflow.

## Folder guide

- [Dataset dictionaries](dataset_dictionaries/) — feature dictionary in Markdown and JSON.
- [Model cards](model_cards/) — human-readable LSNM2024 model card.
- [MLOps model cards](mlops/model_cards/) — binary and multiclass model-card metadata in JSON.
- [EDA report](reports/03_lsnm2024_eda_report.md) — dataset inventory, window summary, and governance notes.
- [Outputs](outputs/) — EDA hand-off, capture catalog, evaluation metrics, split manifest, feature importance, and generated figures.

## Key files

- [Feature dictionary (Markdown)](dataset_dictionaries/lsnm2024_feature_dictionary.md)
- [Feature dictionary (JSON)](dataset_dictionaries/lsnm2024_feature_dictionary.json)
- [EDA report](reports/03_lsnm2024_eda_report.md)
- [Model card](model_cards/lsnm2024_model_card.md)
- [Binary model card (JSON)](mlops/model_cards/reg_7_NETWORK_Binary_card.json)
- [Multiclass model card (JSON)](mlops/model_cards/reg_8_NETWORK_Multiclass_card.json)

## Important note

These are curated reporting artifacts from the documented project run. The processed training dataset and trained `.joblib` model binaries are not included in this repository; see [Reproducibility and Limitations](../05_Documentation/REPRODUCIBILITY_AND_LIMITATIONS.md).
