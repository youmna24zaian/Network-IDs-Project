# Network IDS Dashboard

The Streamlit dashboard is a preserved **offline analytical snapshot** of an earlier Network IDS / Pre-Integration analysis. It is separate from the current LSNM2024 notebook workflow documented in the root README. The historical source notebooks referenced by the dashboard are not included in the current repository; see [Source Traceability](SOURCE_TRACEABILITY.md).

The dashboard is an analytical reporting interface, **not** a live packet monitor or deployed intrusion-detection service.

## Contents

- `app.py` — Streamlit application entry point.
- `dashboard_logic.py` — reusable filtering helpers.
- `Data/verified_project_summary.json` — reviewed historical summary data used by the dashboard. Keep the directory capitalization exactly as shown; paths are case-sensitive on Linux.
- `Tests/` — dashboard logic tests and lightweight page/selection smoke checks.
- `.streamlit/config.toml` — Streamlit theme and server configuration.
- `SOURCE_TRACEABILITY.md` — historical source notebook references and current repository status.

## Environment setup

Run commands from the repository root so that the shared dependency files are used:

```bash
python -m pip install -r requirements.txt
```

For notebook-kernel and development/testing tools:

```bash
python -m pip install -r requirements-dev.txt
```

## Run the dashboard

From the repository root:

```bash
python -m streamlit run 03_Dashboard/app.py
```

Open the local URL printed by Streamlit.

## Tests

Run dashboard logic tests:

```bash
python -m pytest -q 03_Dashboard/Tests
```

Run the lightweight UI smoke scenarios:

```bash
python 03_Dashboard/Tests/run_ui_smoke.py
```

The smoke runner executes page-script branches using a lightweight Streamlit stub. It is not a browser-based UI test. A real local browser launch remains necessary for final runtime sign-off.

## Data and interpretation notes

- The dashboard reads the bundled historical summary at `Data/verified_project_summary.json`; it does not load or process the current raw network datasets.
- Dashboard figures belong to the historical Pre-Integration analysis and must not be attributed to the current LSNM2024 notebook pipeline.
- Only explicitly labeled records are represented in the historical supervised-learning summary. Directory names are not treated as independently verified labels.
- Historical model scores are exploratory random-row holdout results, not evidence of generalization to unseen independent captures.
- The dashboard is not live network monitoring.
- Do not commit Python cache files, local environments, credentials, or generated temporary artifacts.
