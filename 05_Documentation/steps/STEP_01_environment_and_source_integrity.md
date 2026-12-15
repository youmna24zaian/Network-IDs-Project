# Step 01 — Environment, Project Paths & Source Integrity

## Objective

Prepare the analysis environment, create the Network IDS output folders, confirm that the source archive exists, and calculate its SHA-256 checksum.

## Inputs and prerequisites

- The original `LSNM2024 Dataset.zip` at `data/raw/lsnm2024/LSNM2024 Dataset.zip`.
- A Python environment with the notebook dependencies installed.

## Code walkthrough

1. `gc`, `hashlib`, `io`, `json`, `re`, `zipfile`, `Path`, and the data/plotting libraries are imported. `psutil` is optional and is used only to display available RAM.
2. `SEED`, `WINDOW_SIZE`, `PACKETS_PER_BLOCK`, `BENIGN_START_FRACTIONS`, and `ATTACK_START_FRACTIONS` define reproducibility and the packet-sampling policy used later.
3. `ROOT` is resolved from the known project path or the current working directory and its parents. The code then builds the raw-data, processed-data, EDA, figure, dictionary, and report paths.
4. The output directories are created when absent. An `assert` stops execution immediately when the raw ZIP is missing.
5. `compute_sha256()` reads the archive in 4 MB blocks and updates a SHA-256 digest. Chunked reading avoids loading the entire archive into memory.

## Outputs

- Resolved project and archive paths.
- SHA-256 digest of the source archive.
- Created output directories and environment details printed in the notebook.

## Validation checklist

- Confirm the printed raw archive path points to the intended source dataset.
- Keep the SHA-256 value with the run outputs so the source version can be identified.
- The checksum verifies file identity/integrity; it does not prove that the dataset labels are correct.

## Limitations and interpretation

- The raw dataset archive is not included in this portfolio extraction. Obtain it separately and place it at the documented path before running the notebook.

## Next stage

Refer to [Step 02](STEP_02_streaming_archive_and_label_audit.md) for the next phase.
