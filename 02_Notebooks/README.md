# Notebook Run Guide

The Network IDS workstream is organized into 11 documented steps across two notebooks. Each notebook retains the original execution order and data dependencies; detailed Markdown walkthroughs are inserted immediately before the corresponding code cells.

## Notebook 01 — Data Audit, Behavioral Feature Engineering & EDA

`lsnm2024/01_LSNM2024_EDA_and_Preprocessing.ipynb`

- Step 01 — Environment, project paths, and source integrity.
- Step 02 — Streaming archive catalog and label provenance audit.
- Step 03 — Behavioral feature engineering and 100-packet window aggregation.
- Step 04 — EDA and behavioral diagnostics.
- Step 05 — Processed data export, feature dictionary, and modeling hand-off.

**Deliverable required by Notebook 02:** the processed window file and `outputs/eda/lsnm2024/lsnm2024_eda_handoff_v1.json`.

## Notebook 02 — Modeling, Frozen Evaluation & Model Packaging

`lsnm2024/02_LSNM2024_Modeling_and_Frozen_Test.ipynb`

- Step 06 — Modeling setup and loading the processed hand-off.
- Step 07 — Stratified Train / Validation / Final Test partitioning.
- Step 08 — Binary modeling and validation threshold freezing.
- Step 09 — Multiclass LightGBM modeling.
- Step 10 — One-time final-test evaluation and diagnostics.
- Step 11 — Unified prediction contracts, registry, and model card.

## Recommended execution approach

Run all cells from top to bottom in Notebook 01, verify its outputs, then run all cells from top to bottom in Notebook 02. Both notebooks expect to discover the repository root from the current working directory. Open Jupyter with the repository root as the working directory, and place the separately obtained raw ZIP at the path described in [Reproducibility and Limitations](../docs/REPRODUCIBILITY_AND_LIMITATIONS.md).

The code is kept in the two original sequential notebooks to preserve dependencies between cells. This project is step-documented, not a collection of independent scripts that can be run in arbitrary order.
