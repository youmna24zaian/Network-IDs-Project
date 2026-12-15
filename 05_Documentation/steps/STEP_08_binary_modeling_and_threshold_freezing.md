# Step 08 — Task A — Binary Normal-versus-Attack Modeling & Threshold Freezing

## Objective

Benchmark binary classifiers, choose the champion using validation evidence, and freeze two decision thresholds before the final test is evaluated.

## Inputs and prerequisites

- Train/Validation/Final Test objects created in Step 07.
- Binary target `is_attack`.
- Configured FPR policy cap of 0.4%.

## Code walkthrough

1. `compute_binary_eval()` converts probabilities into labels at a supplied threshold and calculates confusion-matrix counts plus accuracy, balanced accuracy, precision, recall, specificity, FPR, F1, PR-AUC, and ROC-AUC.
2. `select_binary_thresholds()` derives a Max-F1 threshold from the validation precision-recall curve and a Low-FPR threshold from the validation ROC curve, selecting the highest-TPR operating point satisfying the configured FPR cap when feasible.
3. Five pipelines are benchmarked: DummyPrior, LogisticRegression, RandomForest, ExtraTrees, and LightGBM_Binary. Median imputation is included in each pipeline; RobustScaler is used by Logistic Regression.
4. Each pipeline is fitted on Train. Validation probabilities are used to compare candidates and calculate the two thresholds; the final test data is not used for model selection or threshold choice.
5. The selected non-dummy champion and its two thresholds are stored. The model is serialized and reloaded, then prediction parity is checked to confirm that the reloaded artifact reproduces the in-memory probabilities.

## Outputs

- Binary validation leaderboard.
- Best binary pipeline artifact in `models/network/`.
- Frozen Max-F1 and Low-FPR thresholds and reload-parity status.

## Validation checklist

- Verify that thresholds are derived from Validation and not from Final Test.
- Inspect FPR alongside precision, recall, and F1; a low FPR policy intentionally trades off other metrics.
- Confirm reload-parity checks pass.

## Limitations and interpretation

- The 0.4% FPR is a validation policy target, not a guarantee that the same FPR will occur on future traffic or the final test partition.

## Next stage

Refer to [Step 09](STEP_09_multiclass_modeling.md) for the next phase.
