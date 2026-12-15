# Step 07 — Stratified Train / Validation / Final Test Partitioning

## Objective

Create separate training, validation, and final-test partitions while preserving class representation across the three partitions.

## Inputs and prerequisites

- Loaded behavioral windows `df` and `FEATURE_COLS` from Step 06.

## Code walkthrough

1. The first stratified split holds out 20% of all windows as `df_test`.
2. The remaining 80% is split again, reserving 20% of that remainder for validation. This yields approximately 64% Train, 16% Validation, and 20% Final Test overall.
3. Feature matrices are built from `FEATURE_COLS`; binary targets use `is_attack`; multiclass targets use `attack_class`.
4. The code verifies that every observed class is present in Train, Validation, and Final Test.
5. A split manifest records counts, proportions, Normal/Attack counts, attack rate, and unique class coverage for each partition.

## Outputs

- `df_train`, `df_val`, and `df_test` plus corresponding feature/target objects.
- `outputs/metrics/network/network_split_manifest_v1.csv`.

## Validation checklist

- Confirm the split proportions and that all 16 classes appear in every partition.
- Use the manifest to inspect the Normal/Attack distribution in each partition.

## Limitations and interpretation

- This is a stratified random window-level split, not a source-capture-group split. If windows from the same source capture occur in multiple partitions, final-test performance does not establish generalization to unseen capture files or networks.

## Next stage

Refer to [Step 08](STEP_08_binary_modeling_and_threshold_freezing.md) for the next phase.
