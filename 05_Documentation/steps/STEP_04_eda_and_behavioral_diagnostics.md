# Step 04 — Exploratory Data Analysis & Behavioral Diagnostics

## Objective

Inspect class balance and selected behavioral feature distributions, then examine rank-based feature/target relationships using Spearman correlation.

## Inputs and prerequisites

- `df_windows` and `FEATURE_COLS` produced in Step 03.
- The figure output directory created in Step 01.

## Code walkthrough

1. The first figure counts behavioral windows per attack family and saves the class-distribution chart.
2. The second figure compares selected Normal and Attack feature distributions. Values are transformed with `log1p` after clipping to non-negative values for clearer histogram display.
3. The third figure calculates a Spearman correlation matrix for selected behavioral features and the binary `is_attack` target, then renders it as a heatmap.
4. All three figures are saved at high resolution in `outputs/figures/lsnm2024/` and also displayed in the notebook.

## Outputs

- `01_lsnm2024_family_distribution.png`.
- `02_lsnm2024_behavioral_distributions.png`.
- `03_lsnm2024_correlation_heatmap.png`.

## Validation checklist

- Look for severe class imbalance and features whose distributions differ between Normal and Attack windows.
- Correlation is a descriptive association measure, not proof of causation or a feature-selection decision.

## Limitations and interpretation

- The visual diagnostics describe the sampled behavioral windows created in Step 03; they should not be presented as a census of every packet in the original archive.

## Next stage

Refer to [Step 05](STEP_05_processed_export_and_handoff.md) for the next phase.
