# Project Overview — LSNM2024 Network Intrusion Detection

## Scope

This repository is a curated extraction of the **Network IDS / LSNM2024** workstream from the larger SentinelBank Platform. It presents the data audit, packet-behavior engineering, 100-packet window construction, exploratory analysis, binary and multiclass modeling, final-test evaluation, and prediction/model documentation.

It is an offline dataset-based ML project. It does not contain a live packet sensor, online inference service, SOC workflow, or production deployment.

## Problem framing

The project examines network traffic represented by CSV captures and derives window-level behavioral features to distinguish Normal traffic from attack activity and identify attack families. The modeling stage contains two tasks:

1. **Binary detection:** `Normal` versus `Attack`.
2. **Multiclass identification:** `Normal` plus 15 attack families (16 classes total).

## Data and feature summary

The included source-side reports record 21 CSV captures, 4,543,916 packet records, and 2 PCAP files that were inventoried separately and excluded from this tabular training path. The preprocessing notebook builds 5,924 windows of 100 consecutive packets and records 46 behavioral features.

Raw host identifiers and topology fields (such as IP/MAC addresses, frame IDs, and timestamps) are not retained as model features. Address values are used only to derive rolling diversity counters.

## Main outputs

- Capture inventory and label-provenance audit.
- Behavioral-window dataset and EDA hand-off contract (generated when the raw source archive is available).
- Feature dictionary and EDA report.
- Binary validation leaderboard, frozen thresholds, and binary model artifact.
- Multiclass LightGBM model artifact and per-class metrics.
- Final-test evaluation, diagnostics, prediction contracts, model registry, and model card.

## Main references

- [Notebook run guide](../02_Notebooks/README.md)
- [Workflow and methodology](WORKFLOW_AND_METHODOLOGY.md)
- [Step-by-step documentation](steps/README.md) (see the [step guides directory](steps/))
- [Reproducibility and limitations](REPRODUCIBILITY_AND_LIMITATIONS.md)

## Source repository

The integrated parent project is available at [SentinelBank Platform](https://github.com/safanoha75-source/SentinelBank_Platform). This repository is intentionally scoped to the Network IDS workstream only.
