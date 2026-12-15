# Network Intrusion Detection System (Network IDS)

A curated Network Intrusion Detection System project focused on the **LSNM2024 network-traffic dataset**, covering data auditing, behavioral feature engineering, exploratory analysis, machine-learning model development, evaluation, and project reporting.

The repository currently contains two sequential Jupyter notebooks documenting 11 project steps. It also includes an offline Streamlit dashboard that preserves a separate, historical Pre-Integration analysis snapshot. The dashboard is not a live monitor and its historical figures are not outputs of the current LSNM2024 notebook workflow.

## Repository structure

```text
Network-IDs-Project/
├── 01_Datasets/              # Raw_Data and Sample_Data
├── 02_Notebooks/             # Two sequential LSNM2024 notebooks + run guide
├── 03_Dashboard/             # Offline dashboard, historical summary, tests
├── 04_Reports/
│   ├── dataset_dictionaries/
│   ├── mlops/model_cards/
│   ├── model_cards/
│   ├── outputs/              # EDA, figures, metrics
│   └── reports/
├── 05_Documentation/         # Overview, methodology, code reference, 11 steps
├── .gitattributes
├── .gitignore
├── requirements.txt
├── requirements-dev.txt
└── requirements-network-ids.txt
```

## Project workflow

### Notebook 01 — Data audit and preparation

| Step | Focus |
|---|---|
| 01 | Environment setup, project paths, and SHA-256 source integrity |
| 02 | Streaming archive catalog, CSV/PCAP inventory, and label provenance |
| 03 | Packet-level behavioral features and 100-packet window aggregation |
| 04 | Exploratory data analysis and behavioral diagnostics |
| 05 | Processed-window export, feature dictionary, EDA report, and modeling hand-off |

### Notebook 02 — Modeling and evaluation

| Step | Focus |
|---|---|
| 06 | Modeling environment and processed hand-off loading |
| 07 | Stratified train, validation, and final-test partitioning |
| 08 | Binary Normal-vs-Attack modeling and validation threshold freezing |
| 09 | 16-class LightGBM threat-family modeling |
| 10 | Final-test evaluation and diagnostic figures |
| 11 | Prediction contracts, model registry, and model-card documentation |

## Notebooks

The notebooks are located directly under `02_Notebooks/`:

- [Notebook 01 — Data Audit, Behavioral Feature Engineering & EDA](02_Notebooks/01_LSNM2024_EDA_and_Preprocessing.ipynb)
- [Notebook 02 — Modeling, Frozen Evaluation & Model Packaging](02_Notebooks/02_LSNM2024_Modeling_and_Frozen_Test.ipynb)
- [Notebook run guide](02_Notebooks/README.md)

**Execution order matters:** run Notebook 01 from top to bottom first. Notebook 02 consumes the processed windows and hand-off artifact produced by Notebook 01.

## Dataset

The `01_Datasets/Raw_Data/` folder contains the currently tracked raw capture files, including CSV and PCAP files. Git LFS is configured for raw CSV and PCAP files; install Git LFS before cloning/downloading the full dataset.

The source project records:

- 4,543,916 packet records across 21 CSV captures.
- 2 PCAP files inventoried separately and excluded from the tabular training path.
- 5,924 behavioral windows, each representing 100 consecutive packets.
- 46 engineered window-level features.
- 16 classes: Normal plus 15 attack families.

**Additional input required for the documented LSNM2024 notebook workflow:** the archive named `LSNM2024 Dataset.zip` is not currently included in this repository. The reproducibility guide explains where the notebooks expect it. The processed window files and trained model binaries are also not included as repository artifacts.

See [Reproducibility and Limitations](05_Documentation/REPRODUCIBILITY_AND_LIMITATIONS.md) before running the notebooks.

## Reports and model documentation

- [Dataset feature dictionary (Markdown)](04_Reports/dataset_dictionaries/lsnm2024_feature_dictionary.md)
- [Dataset feature dictionary (JSON)](04_Reports/dataset_dictionaries/lsnm2024_feature_dictionary.json)
- [EDA report](04_Reports/reports/03_lsnm2024_eda_report.md)
- [Model card](04_Reports/model_cards/lsnm2024_model_card.md)
- [Binary model card (JSON)](04_Reports/mlops/model_cards/reg_7_NETWORK_Binary_card.json)
- [Multiclass model card (JSON)](04_Reports/mlops/model_cards/reg_8_NETWORK_Multiclass_card.json)

Evaluation metrics, split manifest, feature-importance tables, EDA outputs, and figures are organized under [04_Reports/outputs/](04_Reports/outputs/).

## Reported model results

According to the included source evaluation artifacts:

- **Binary Random Forest:** final-test F1 = 0.9990, precision = 0.9990, recall = 0.9990, specificity = 0.9944.
- **Multiclass LightGBM:** final-test accuracy = 0.9949, macro-F1 = 0.9955, weighted-F1 = 0.9949.

These are the recorded results for the source project's split and evaluation setup. Interpret them alongside the evaluation limitation below.

## Important evaluation limitation

The modeling split is stratified at the behavioral-window level, not grouped by source capture. Most attack families originate from one capture file. Therefore, these metrics represent **within-dataset / capture-local performance** and do not establish generalization to unseen captures, networks, collection environments, or live production traffic.

## Streamlit dashboard

The offline dashboard is under `03_Dashboard/`. It preserves a **historical Pre-Integration analysis snapshot** whose six original source notebooks are not included in the current repository. Its figures and summary should not be interpreted as freshly generated from the two LSNM2024 notebooks.

- [Dashboard overview and run instructions](03_Dashboard/README.md)
- [Dashboard source traceability and historical source status](03_Dashboard/SOURCE_TRACEABILITY.md)

Run it from the repository root:

```bash
python -m pip install -r requirements.txt
python -m streamlit run 03_Dashboard/app.py
```

The dashboard is **not** a live packet monitor or a deployed intrusion-detection service. Its bundled summary data is `03_Dashboard/Data/verified_project_summary.json`.

Run the dashboard checks:

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q 03_Dashboard/Tests
python 03_Dashboard/Tests/run_ui_smoke.py
```

## Installation and dependencies

The dependency files serve different purposes:

- `requirements.txt` — core dependencies for the existing dashboard/runtime.
- `requirements-dev.txt` — development and notebook-kernel tools; includes `requirements.txt`.
- `requirements-network-ids.txt` — additional dependencies for the LSNM2024 notebook pipeline.

For the notebook pipeline, install:

```bash
python -m pip install -r requirements.txt
python -m pip install -r requirements-network-ids.txt
python -m pip install -r requirements-dev.txt
```

## Documentation

Start with the [Documentation Index](05_Documentation/README.md):

- [Project Overview](05_Documentation/PROJECT_OVERVIEW.md)
- [Workflow and Methodology](05_Documentation/WORKFLOW_AND_METHODOLOGY.md)
- [Code Reference](05_Documentation/CODE_REFERENCE.md)
- [Reproducibility and Limitations](05_Documentation/REPRODUCIBILITY_AND_LIMITATIONS.md)

The 11 detailed step guides are available in [05_Documentation/steps/](05_Documentation/steps/).

## Parent project

This Network IDS workstream was extracted from the larger [SentinelBank Platform](https://github.com/safanoha75-source/SentinelBank_Platform).
