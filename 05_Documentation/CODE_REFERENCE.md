# Code Reference

This page summarizes the main helpers and the role each plays in the notebooks. For the complete implementations, use the corresponding code cells in the notebooks.

## Notebook 01 — Data audit and preparation

| Function / object | Role | Used in |
|---|---|---|
| `compute_sha256(path, block_size=4 MB)` | Calculates a streaming SHA-256 digest for the source archive. | Step 01 |
| `_norm_key(text)` | Normalizes folder names to simplify matching. | Step 02 |
| `map_member_to_class(member_path)` | Maps archive paths to `Normal` or a canonical attack-family label using folder structure. | Step 02 |
| `_col(df, name)` | Safely returns a requested source column or an empty/missing series representation. | Step 03 |
| `_num(df, name)` | Converts a source field to numeric data for feature calculations. | Step 03 |
| `_text(df, name)` | Retrieves a text field in a consistent string representation. | Step 03 |
| `_first_present_text(df, *candidates)` | Selects the first available endpoint/address field among the alternatives. | Step 03 |
| `_is_flag_set(df, name)` | Converts a TCP flag indicator to a numeric feature. | Step 03 |
| `_hex_to_int(series)` | Converts hexadecimal protocol-field values to integer form. | Step 03 |
| `_rolling_unique(values, window=50)` | Computes rolling distinct-value counts used as diversity features. | Step 03 |
| `extract_packet_features(df, window=50)` | Converts packet rows into numeric behavioral features. | Step 03 |
| `aggregate_into_windows(packet_feats, window_size=100)` | Aggregates consecutive packet feature rows into window-level means, standard deviations, maxima, and sums. | Step 03 |

### Important Step 03 design distinction

The feature extractor may read identity-bearing source columns to calculate temporary diversity counters. Those raw identity values are not included in the returned model feature list. The returned feature list is constructed by excluding `source_window_id`, `attack_class`, `is_attack`, `source_capture`, and `block_id`.

## Notebook 02 — Modeling and evaluation

| Function / object | Role | Used in |
|---|---|---|
| `compute_binary_eval(y_true, probs, threshold)` | Converts binary probabilities to labels and calculates threshold-specific metrics and confusion counts. | Step 08 / Step 10 |
| `select_binary_thresholds(y_true, probs, fpr_cap)` | Selects the Max-F1 and Low-FPR operating thresholds from Validation predictions. | Step 08 |
| `BINARY_MODELS` | Defines the five binary baseline pipelines. | Step 08 |
| `FPR_POLICY_CAP` | Defines the maximum validation FPR target (0.004 = 0.4%). | Steps 06, 08 |
| `RUN_FINAL_TEST_ONCE` | Guard used to control final-test evaluation. | Step 10 |
| `EXPECTED_CONTRACT_COLS` | Defines the expected 15-field prediction output schema. | Step 11 |

## Key data objects

- `catalog_df`: file-level capture inventory and label-provenance summary.
- `df_windows`: engineered 100-packet behavioral windows.
- `FEATURE_COLS`: model input feature names.
- `handoff`: metadata JSON connecting preprocessing and modeling.
- `df_train`, `df_val`, `df_test`: stratified data partitions.
- `X_train`, `X_val`, `X_test`: feature matrices.
- `y_train_bin`, `y_val_bin`, `y_test_bin`: binary targets.
- `y_train_multi`, `y_val_multi`, `y_test_multi`: multiclass targets.
- `bin_leaderboard`: binary validation model comparison.
- `BEST_BIN_PIPE`: selected binary pipeline.
- `rel_multi_pipe`: reloaded multiclass pipeline used for evaluation.
- `unified_net_df` / `bin_pred_df`: multiclass and binary prediction contracts.

## Reading the notebooks

Each step begins with a Markdown code walkthrough describing the goal, prerequisites, sequence, outputs, validation checks, and limitations. The Python code immediately below performs that step. The detailed standalone pages are under [`docs/steps/`](steps/).
