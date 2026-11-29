# Work log 2026-11-26 (Sprint 1, day 1)

**Written retrospectively on 2026-11-29**: no stand-up note was taken on the day.
Reconstructed from the Git history (commits 7c97388, 1c28f05, d1e7916, 25258ed) and the
project notes.

Attendees: Vishvaja Umasankar

## Done
- Data source changed from the Kaggle file to the original Apache public Jira REST API
  (the Kaggle file was a large copy, mostly comments and change history, which would
  leak the answer). Logged as a scope change.
- Pulled 10,579 fixed tickets from KAFKA, FLINK and CASSANDRA (created Jan 2023 – May
  2026) with src/fetch_jira.py; no names, comments or history fetched.
- Cleaned and verified the data (notebooks/01_explore.ipynb): removed 6 Epics and 101
  tickets closed within 15 minutes; mapped two priority schemes to one 1–4 scale;
  10,472 tickets kept.
- Set up the project folders, Python environment and the GitHub repo; first commits pushed.
- Built the delay-risk model (notebooks/02_model.ipynb): time-based split, "delayed" label
  per issue type, baseline + logistic regression + random forest. Best F1 0.42 vs 0.25
  baseline; fairness check (weak on Technical Debt); threshold tuning; explanations.
- Saved the model and wrote src/model.py; tested on a sample Jira export.

## Decisions
- Logistic regression saved for the dashboard so that scores and reasons come from the
  same model.
- Dashboard risk levels by rank: High = top 10%, Medium = top 10–25% of training scores.

## Blockers and risks
- Team started late; deadline Nov 30.
- Proposal still cites Kaggle; needs updating.

_Drafted with AI assistance (Claude) from the Git history and project notes; reviewed by
Vishvaja._
