# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository state

This repository currently contains no application source code — only two shell scripts that describe the intended setup and run commands for a Streamlit app that has not yet been added to the repo:

- `gemini-code-1784727748703.sh` — installs dependencies: `pip install streamlit pandas plotly openpyxl`
- `gemini-code-1784727825708.sh` — runs the app: `streamlit run app.py`

There is no `app.py`, `requirements.txt`, README, test suite, linter config, or CI configuration in the repository yet.

## Implied stack

Based on the dependencies referenced above, this project is set up to become a **Streamlit** data app using:
- `streamlit` — UI/app framework
- `pandas` — data manipulation
- `plotly` — charting/visualization
- `openpyxl` — Excel file I/O (read/write `.xlsx`)

## Commands

```bash
# Install dependencies
pip install streamlit pandas plotly openpyxl

# Run the app (once app.py exists)
streamlit run app.py
```

There are currently no build, lint, or test commands configured — no `requirements.txt`, `pyproject.toml`, linter config, or test framework is present.

## Notes for future work

When adding the actual application code (e.g. `app.py`), consider also adding a `requirements.txt` (pinning the packages above) so dependencies aren't only documented in shell scripts.
