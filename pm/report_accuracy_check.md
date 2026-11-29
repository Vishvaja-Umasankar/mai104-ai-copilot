# Report accuracy check (29 Nov 2026)

Method (team guide): split each AI-generated report into single statements and mark each one
**C** = correct (matches Jira and the stand-up notes), **W** = wrong (contradicts them), or
**N** = not supported (no source in the data). Accuracy = C ÷ all statements.
Target from the proposal: at least 85% correct.

We judge the AI drafts, not the edited versions. The section "Model risk flags" is written
by code, not the LLM, so it is not counted.

## What the LLM was given (the "truth" to check against)

Jira export (14:58):

| Ticket | Summary | Status |
|---|---|---|
| MAI-5 | Pull and clean Apache Jira data snapshot | Done |
| MAI-6 | Train, evaluate and explain the delay-risk model | Done |
| MAI-7 | Save model and write src/model.py | Done |
| MAI-8 | Set up LLM and get one test call working | In Progress |
| MAI-9 | Status-report generator from board export | To Do |
| MAI-10 | Streamlit dashboard: risk table + status report | To Do |
| MAI-11 | Set up Jira Scrum board, epics and backlog | In Progress |
| MAI-12 | Final report and slides | To Do |

Stand-up note: `pm/standups/2026-11-29.md` (done since last stand-up, doing today, blockers).

## Report A: before the fix (pm/generated_reports/2026-11-29_1647_draft.md)

| # | Statement | Mark (C/W/N) | Note |
|---|---|---|---|
| A1 | The team completed setting up the Jira Scrum board | C |  |
| A2 | The team created the Sprint 1 backlog plan | C |  |
| A3 | The team built the status-report generator and Streamlit dashboard | W | Stand-up says built, but Jira shows MAI-9/MAI-10 as To Do |
| A4 | The team is in the process of starting Sprint 1 | C |  |
| A5 | The team is preparing for the first full demo run on the real board | C |  |
| A6 | MAI-6 (train, evaluate, explain the model) is Done | C |  |
| A7 | MAI-7 (save model, src/model.py) is Done | C |  |
| A8 | MAI-5 (pull and clean data) is Done | C |  |
| A9 | The Jira site and MAI space were created with components | C |  |
| A10 | The Sprint 1 backlog plan was written and pushed to GitHub | C |  |
| A11 | The 4 epics and first stories were created with baseline dates | C |  |
| A12 | A free local LLM (Ollama, llama3.1 8B) was installed | C |  |
| A13 | The generator and dashboard were built and tested on a sample export | W | Same case as A3 |
| A14 | MAI-11 (Jira board) is In Progress | C |  |
| A15 | MAI-8 (LLM setup) is In Progress | C |  |
| A16 | Deadline is Nov 30 and the team started late (Nov 26) | C |  |
| A17 | PM and developer roles moved to Vishvaja; report owner not confirmed | C |  |
| A18 | Model scores on our board are expected to be mostly Low | C |  |
| A19 | Next: start Sprint 1, set statuses, export the board as CSV | C |  |
| A20 | Next: first full demo run; AI-drafted status report, edited and timed | C |  |
| A21 | Next: report notes for 4, 5, 7; PM documents | C |  |

## Report B: after the fix (pm/generated_reports/2026-11-29_1716_draft.md)

| # | Statement | Mark (C/W/N) | Note |
|---|---|---|---|
| B1 | The team has made progress on the Jira Scrum board, epics and backlog | C |  |
| B2 | MAI-6, MAI-7 and MAI-5 are completed (summary) | C |  |
| B3 | The status-report generator and Streamlit dashboard have been built and tested | W | Same case as A3 |
| B4 | MAI-11 and MAI-8 are in progress (summary) | C |  |
| B5 | MAI-6 is completed | C |  |
| B6 | MAI-7 is completed | C |  |
| B7 | MAI-5 is completed | C |  |
| B8 | MAI-11 is in progress | C |  |
| B9 | MAI-8 is in progress | C |  |
| B10 | Deadline is Nov 30 and the team started late (Nov 26) | C |  |
| B11 | Owner of the final report and slides not confirmed | C |  |
| B12 | Model scores on our board are expected to be mostly Low | C |  |
| B13 | Next: MAI-10 (dashboard) | C |  |
| B14 | Next: MAI-9 (report generator) | C |  |
| B15 | Next: MAI-12 (final report and slides) | C |  |

## Results (filled in after marking)

| Report | Statements | Correct | Wrong | Not supported | Accuracy |
|---|---|---|---|---|---|
| A (before fix) | 21 | 19 | 2 | 0 | 90% |
| B (after fix) | 15 | 14 | 1 | 0 | 93% |
| Both | 36 | 33 | 3 | 0 | 92% |

Marked by Vishvaja Umasankar on 29 Nov 2026 (one reviewer). All 3 wrong statements are the same case: the stand-up note says the generator and dashboard were built, while Jira still showed them as To Do. No statement was unsupported (no invented facts).
