# Step 10 — One-Time Final Test Evaluation & Diagnostics

## Objective

Evaluate the reloaded binary and multiclass models on the held-out final-test partition using the thresholds frozen from Validation.

## Inputs and prerequisites

- Final-test features and labels from Step 07.
- Reloaded binary and multiclass model artifacts from Steps 08–09.
- Frozen validation thresholds from Step 08.

## Code walkthrough

1. The `RUN_FINAL_TEST_ONCE` guard must be enabled before scoring the final-test partition.
2. The binary model produces probabilities and predictions at both frozen operating thresholds; the evaluation reports confusion counts and the binary metrics.
3. The multiclass pipeline predicts the 16 attack-family labels and produces aggregate and per-class results plus a 16×16 confusion matrix.
4. Diagnostic figures include binary ROC/precision-recall curves, multiclass confusion-matrix diagnostics, and top LightGBM feature importances.
5. Final evaluation JSON/CSV metrics and figures are saved for downstream reporting and model governance.

## Outputs

- `outputs/metrics/network/network_final_test_evaluation_v1.json` and associated metric tables.
- `outputs/metrics/network/network_multiclass_per_class_final_test.csv`.
- `outputs/metrics/network/network_feature_importance_v1.csv`.
- Final-test diagnostic and feature-importance figures under `outputs/figures/lsnm2024/`.

## Validation checklist

- Do not change model selection or thresholds after viewing Final Test and then report the same partition as an untouched test.
- Read binary metrics under both policies separately; they represent two different operating points.
- Inspect per-class results and the confusion matrix for attack-family weaknesses.

## Limitations and interpretation

- Final-test scores are valid for this recorded split only. The documented source overlap means they do not establish unseen-capture or real-world network generalization.

## Next stage

Refer to [Step 11](STEP_11_prediction_contracts_registry_and_model_card.md) for the next phase.
