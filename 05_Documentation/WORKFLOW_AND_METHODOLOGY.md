# Workflow and Methodology

## Pipeline at a glance

```mermaid
flowchart TD
    A[Step 01: Environment and SHA-256] --> B[Step 02: Streaming catalog and label audit]
    B --> C[Step 03: Packet features and 100-packet windows]
    C --> D[Step 04: EDA and diagnostics]
    D --> E[Step 05: Processed windows and EDA hand-off]
    E --> F[Step 06: Load hand-off and initialize modeling]
    F --> G[Step 07: Stratified Train / Validation / Final Test]
    G --> H[Step 08: Binary benchmark and frozen thresholds]
    G --> I[Step 09: Multiclass LightGBM]
    H --> J[Step 10: One-time final test and diagnostics]
    I --> J
    J --> K[Step 11: Prediction contracts, registry, and model card]
```

## Data preparation (Steps 01–05)

The raw archive is inspected in streaming mode. CSV files are cataloged and PCAP files are recorded separately. Folder structure is used to map captures to canonical attack-family names, while the catalog records whether an explicit `label` column exists. This is a provenance record, not an independent verification of ground truth.

Packet features are engineered from protocol, packet-size, TCP/UDP/ICMP/ARP, HTTP, and timing information. Consecutive packets are aggregated into 100-packet windows. The feature frame excludes raw host identity and topology identifiers. The preprocessing notebook then creates EDA figures, a feature dictionary, a processed-window file, and a hand-off JSON consumed by the modeling notebook.

## Modeling and evaluation (Steps 06–11)

The modeling notebook reads the EDA hand-off and processed windows. The data is split in two stratified passes: 20% is held out as Final Test; 20% of the remaining 80% is held out as Validation. This yields approximately 64% Train, 16% Validation, and 20% Final Test.

The binary task benchmarks five pipelines and derives two thresholds from Validation: Max-F1 and Low-FPR under the configured 0.4% FPR policy cap. The multiclass task trains a class-balanced LightGBM classifier across 16 classes. The notebook reloads saved artifacts and performs parity checks before running the one-time final test evaluation.

The last step exports separate binary and multiclass prediction contracts, evaluation and registry JSON, and an English model card.

## Why the 100-packet window matters

The unit of modeling is a behavioral window rather than an individual packet. The notebook's design aggregates consecutive packet-level feature rows into one observation and computes summary statistics (means, selected standard deviations, maxima, and burst sums). This is intended to expose behavior that may be difficult to identify from a single packet in isolation.

## Evaluation boundary

The split is stratified at the window level; it is not source-capture-group aware. The source documentation notes that most attack families originate from a single capture file. Consequently, a capture may contribute windows to more than one partition. The metrics should therefore be described as within-dataset / capture-local results, not proof of generalization to unseen captures, networks, or production traffic.

## Provenance boundary

A file's folder-derived class and an explicit `label` column are recorded separately. Folder names are not equivalent to independently validated row-level ground truth. The catalog and reports should be used to preserve that distinction whenever the results are presented.
