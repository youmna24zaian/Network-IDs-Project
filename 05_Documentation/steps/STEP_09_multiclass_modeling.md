# Step 09 — Task B — Multiclass Attack-Family Modeling

## Objective

Train a multiclass LightGBM classifier to distinguish Normal traffic from the 15 recorded attack families.

## Inputs and prerequisites

- Train/Validation/Final Test partitions from Step 07.
- Multiclass target `attack_class` and the shared feature list.

## Code walkthrough

1. The ordered categorical class definition is used to encode train, validation, and test labels consistently.
2. A class-balanced LightGBM multiclass pipeline is fitted using the training partition.
3. Validation predictions are evaluated using accuracy, macro-F1, weighted-F1, and per-class precision/recall/F1.
4. The fitted pipeline is serialized as a `.joblib` artifact and the LightGBM model is also exported in native text format.
5. The saved artifacts are reloaded and their predictions are compared with the in-memory model outputs to check reload parity.

## Outputs

- Multiclass LightGBM `.joblib` and native `.txt` artifacts under `models/network/`.
- Validation aggregate and per-class metrics displayed in the notebook.

## Validation checklist

- Confirm that all class labels map to the same categorical order in each partition.
- Review per-class recall and F1 rather than relying only on the aggregate score.
- Confirm reload parity passes.

## Limitations and interpretation

- Class-balanced training helps address differences in class frequency but does not remove the source-capture overlap limitation in the split.

## Next stage

Refer to [Step 10](STEP_10_final_test_and_diagnostics.md) for the next phase.
