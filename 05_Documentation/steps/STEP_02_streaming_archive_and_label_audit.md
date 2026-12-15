# Step 02 — Streaming Archive Catalog & Label Provenance Audit

## Objective

Inventory the archive contents without extracting the full ZIP, separate CSV captures from packet-capture files, count CSV records, and record where each class label comes from.

## Inputs and prerequisites

- The source archive and SHA-256 value established in Step 01.
- The archive folder convention represented by `Dataset-Ready (Use This)/`.

## Code walkthrough

1. `FOLDER_ATTACK_MAP` defines the canonical names used for the attack-family folders.
2. `_norm_key()` normalizes folder names by lowercasing and removing non-alphanumeric characters. `map_member_to_class()` uses the archive path to identify `Normal` or a known attack family.
3. `zipfile.ZipFile` and `infolist()` inspect archive members. CSV files are cataloged separately from `.pcap` and `.pcapng` files; the latter are recorded but excluded from this tabular training workflow.
4. Each CSV is opened as a stream. The header is read first, then the remaining bytes are processed in chunks to count newline-delimited records without extracting the member to disk.
5. The catalog records the member path, filename, mapped attack family, binary attack indicator, row count, column count, explicit-label-column flag, label provenance, and uncompressed size.
6. The completed catalog is sorted and saved as `lsnm2024_capture_catalog.csv`; aggregate packet counts and class coverage are printed.

## Outputs

- `outputs/eda/lsnm2024/lsnm2024_capture_catalog.csv`.
- A console summary of CSV/PCAP files, packet counts, class count, and explicit-label coverage.

## Validation checklist

- Review the mapped class for every CSV capture and inspect any `Unknown` values.
- Distinguish an explicit `label` column from a folder-derived class. They are different sources of label information.
- PCAP files are cataloged but are not converted into rows in this notebook.

## Limitations and interpretation

- The catalog records whether a `label` column exists, but the downstream `attack_class` is assigned from the archive folder path. The notebook does not compare row-level label values with the folder-derived class. A folder-derived category is not independently verified ground truth. The audit documents label provenance; it does not validate the original labeling process.

## Next stage

Refer to [Step 03](STEP_03_behavioral_feature_engineering.md) for the next phase.
