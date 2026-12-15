# Datasets

This section contains the source data currently tracked for the Network IDS project.

## Structure

- [Raw_Data/](Raw_Data/) — original CSV and PCAP source files, organized into `Benign/` and `Malicious/`.
- [Sample_Data/](Sample_Data/) — reserved for small, documented samples created for lightweight inspection or demonstration.

## Data handling

- Preserve raw files as received.
- Do not silently rename, overwrite, relabel, or merge source files.
- Document the origin, selection method, and any transformation applied to derived samples.
- Large source files are tracked with Git LFS. See the [Raw_Data instructions](Raw_Data/README.md) and retrieve the LFS objects before attempting to read the data.
- The separate `LSNM2024 Dataset.zip` required by the two LSNM2024 notebooks is not included here; see [Reproducibility and Limitations](../05_Documentation/REPRODUCIBILITY_AND_LIMITATIONS.md).

Dataset provenance and label limitations are documented in the project documentation and reports.
