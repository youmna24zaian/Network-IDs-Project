# Reproducibility, Setup & Limitations

## Required source data

The original `LSNM2024 Dataset.zip` is not included in this repository. Obtain the authorized source dataset separately and place it at:

```text
data/raw/lsnm2024/LSNM2024 Dataset.zip
```

Do not modify the original source archive. The preprocessing notebook calculates its SHA-256 checksum before analysis.

## Environment

Use Python 3 and install the repository dependencies from the repository root:

```bash
python -m pip install -r requirements.txt
python -m pip install -r requirements-network-ids.txt
python -m pip install -r requirements-dev.txt
```

- `requirements.txt` contains the core dashboard/runtime dependencies.
- `requirements-network-ids.txt` contains additional dependencies for the LSNM2024 notebook pipeline.
- `requirements-dev.txt` adds notebook-kernel and development/testing tools.

For Parquet output, `pyarrow` is included in the Network IDS dependency list. If Parquet writing is unavailable, the notebook has a Pickle fallback.

## Run order

1. Open and run [Notebook 01](../02_Notebooks/01_LSNM2024_EDA_and_Preprocessing.ipynb) from the repository root. Run all cells in order (Steps 01–05).
2. Confirm that the processed windows and `outputs/eda/lsnm2024/lsnm2024_eda_handoff_v1.json` have been generated.
3. Open and run [Notebook 02](../02_Notebooks/02_LSNM2024_Modeling_and_Frozen_Test.ipynb) from the repository root. Run all cells in order (Steps 06–11).
4. Review the split manifest, validation leaderboard, final-test metrics, class-level metrics, generated model card, and prediction contracts.

The notebooks are sequential workflows. Do not skip a cell unless all objects/files produced by it are already available and have been checked.

## What is not included in this repository

The source archive used by the notebook workflow, the generated processed-window Parquet/Pickle file, and the trained binary and multiclass `.joblib` model artifacts are not bundled. The notebooks can only be rerun end-to-end after the authorized raw source data is provided and the preprocessing outputs have been generated.

The repository does include curated reports, dictionaries, metrics, model-card metadata, and figures under [04_Reports/](../04_Reports/).

## Important methodological limitations

- **Label provenance:** the catalog records whether an explicit `label` column exists, but the downstream `attack_class` is mapped from the archive folder path; the notebook does not reconcile row-level label values against that mapping. Folder-derived class names are not independent proof of ground truth.
- **Capture independence:** the train/validation/final-test partition is stratified at the window level, not grouped by source capture. Most attack families are documented as originating from one capture file.
- **Interpretation:** final-test metrics represent the recorded within-dataset / capture-local split. They do not establish performance on unseen captures, networks, collection environments, or live traffic.
- **Low-FPR threshold:** the low-FPR threshold is selected on Validation under a 0.4% policy target. It is not a guarantee of that FPR on new traffic.
- **Offline scope:** the project evaluates stored data; it is not a deployed live packet monitor.
- **Artifact status:** a registry entry or model card does not prove that the corresponding model binary is included in this repository. Check the actual artifact path before attempting to load it.

## Presentation guidance

Use the recorded metrics with their split context and caveats. Avoid describing the results as production-ready or as verified generalization to unseen network environments.
