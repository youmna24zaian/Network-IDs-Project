# Step 03 — Behavioral Feature Engineering & 100-Packet Window Aggregation

## Objective

Transform packet-level records into behavioral observations containing 46 window-level features, while keeping raw host identifiers out of the model feature matrix.

## Inputs and prerequisites

- The source archive, capture catalog, sampling constants, and project paths from Steps 01–02.

## Code walkthrough

1. `_col()` safely retrieves a named column; `_num()` converts a field to numeric form; `_text()` standardizes text fields; `_first_present_text()` selects the first available source field.
2. `_is_flag_set()` interprets TCP flag fields, `_hex_to_int()` converts hexadecimal protocol fields, and `_rolling_unique()` calculates rolling distinct-value counts.
3. `extract_packet_features()` derives numeric protocol/behavior features from Ethernet, IP, TCP, UDP, ICMP, ARP, HTTP, and timing fields. Examples include frame length, TTL, protocol code, TCP flags, packet lengths, ARP requests/replies, HTTP method/response features, URI pattern indicators, and inter-arrival time.
4. Raw IP and MAC addresses, frame numbers, timestamps, and endpoint identity fields are not retained as model features. Address values are used only transiently to derive rolling diversity counters, after which the raw identifiers are not included in the returned feature frame.
5. `aggregate_into_windows()` groups consecutive packets into blocks of `WINDOW_SIZE` (100). It computes means for behavioral features, standard deviations for selected volume/timing features, maxima for selected diversity/length features, and sums for selected burst indicators.
6. The archive is sampled in bounded blocks. The benign capture uses the configured 15%, 50%, and 85% start positions; attack captures use the configured 35% start position. Each selected block is read from the ZIP stream, converted to packet features, and aggregated.
7. The window table keeps target and traceability fields (`attack_class`, `is_attack`, `source_capture`, `block_id`) separate from `FEATURE_COLS`. A sequential `source_window_id` is added for downstream prediction traceability.

## Outputs

- The in-memory `df_windows` behavioral-window table.
- The in-memory `FEATURE_COLS` list, containing the 46 model features recorded by the source project.
- A class/window-count summary printed in the notebook.

## Validation checklist

- Confirm each window represents 100 consecutive packets and the printed feature count matches the feature dictionary.
- Verify the metadata fields are not accidentally included in `FEATURE_COLS`.
- Treat the sampling policy as part of the experiment definition; changing it changes the analyzed data.

## Limitations and interpretation

- Window aggregation discards the final incomplete group of packets in each selected block because only complete 100-packet windows are retained.
- The sampling is bounded and block-based; it is not a full scan of every packet in every capture for model training.

## Next stage

Refer to [Step 04](STEP_04_eda_and_behavioral_diagnostics.md) for the next phase.
