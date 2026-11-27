# AI Project Copilot (MAI 104)

Delay-risk classifier for Jira tasks plus an LLM-drafted weekly status report, shown in a Streamlit dashboard.

## Folders
- `data/raw/` - API snapshot of public Apache Jira issues (not edited by hand)
- `data/processed/` - cleaned data the model uses
- `notebooks/` - exploration and modelling notebooks
- `src/` - reusable code (model, report generator)
- `app/` - Streamlit dashboard
- `models/` - saved trained model
- `pm/` - stand-up notes, status reports, risk register
- `docs/` - report and slides

## Data source
Apache Software Foundation public Jira (issues.apache.org), REST API. Snapshot date recorded in `data/raw/`.

Parts of this project were drafted with AI assistance (Claude); see the AI-use disclosure in the final report.
