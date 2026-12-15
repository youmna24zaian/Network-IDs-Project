# Step 11 — Unified Prediction Contracts, Model Registry & Model Card

## Objective

Package model predictions and evaluation metadata in consistent machine-readable contracts and generate the model governance documentation.

## Inputs and prerequisites

- Final-test predictions and metrics from Step 10.
- Model names, versions, frozen thresholds, feature list, and source checksum.

## Code walkthrough

1. `EXPECTED_CONTRACT_COLS` defines the 15-field prediction schema shared by the Network domain contract.
2. The multiclass output is assembled one-to-one with final-test windows and includes source reference, actual/predicted class, score, model version, result type, evaluation split, review status, and timestamp.
3. A separate binary contract records Normal/Attack predictions and the threshold used. Binary and multiclass records are kept in separate files.
4. The official evaluation JSON stores summary metrics, class results, source hash, model version, thresholds, prediction paths, and feature-importance values.
5. The model registry JSON records model artifact paths, feature names, class definitions, thresholds, and reload-parity status.
6. The English model card is generated with the model setup, final-test results, class-level breakdown, and governance/generalization limitations.

## Outputs

- `outputs/predictions/network_final_test_unified_predictions_v1.csv` and binary companion CSV.
- `outputs/metrics/network/network_final_test_evaluation_v1.json`.
- `models/network/network_model_registry_v1.json`.
- `docs/model_cards/lsnm2024_model_card.md`.

## Validation checklist

- Confirm the unified output columns exactly match the 15-field contract.
- Keep binary and multiclass task records separate when interpreting counts.
- Review `ReviewStatus` values before treating predictions as operationally approved; the generated contract uses `Pending`.

## Limitations and interpretation

- A prediction contract and model registry improve traceability; they do not constitute a deployed, live network-monitoring service.

## Next stage

This is the packaging and documentation stage. Review the model card and limitations before presenting the results.
