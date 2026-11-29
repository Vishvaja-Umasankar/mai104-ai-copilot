# Project Charter: AI Project Copilot

| | |
|---|---|
| Course | MAI 104, Artificial Intelligence Project Management, Seneca Polytechnic |
| Project window | 8 Sep – 30 Nov 2026 (build sprint 26–30 Nov 2026) |
| Project manager | Vishvaja Umasankar (also AI/Data lead and developer from 27 Nov) |
| Sponsor / approver | [Course instructor] |
| Team | Vishvaja Umasankar, [Member], [Member], [Member] |
| Charter date | 29 Nov 2026 (written late: the team started on 26 Nov; see the scope-change log) |

## Purpose
Project managers usually learn a task is late only after its due date has passed, and
weekly status reports take time to write. AI Project Copilot gives an early, explainable
warning of delay risk for each Jira ticket and drafts the weekly status report, so the PM
spends less time on routine reporting and more on acting on risks.

## Objectives
1. Predict delay risk from information available when a ticket is created (target F1 ≥ 0.65,
   at least 10 points above a baseline).
2. Explain each risk flag in plain language.
3. Draft the weekly status report from the Jira export (target: at least 60% less writing time).
4. Keep reports accurate (target: at least 85% of statements correct).
5. Demonstrate the tool live on our own team's Jira board.

## Scope
**In scope:** delay-risk model trained on public Apache Jira data (KAFKA, FLINK, CASSANDRA);
plain-language reasons; LLM-drafted status report from a Jira CSV export; Streamlit dashboard;
evaluation of the model and the reports; full PM process (Jira board, WBS, Gantt, RACI, risk
register, stand-ups, status reports).

**Out of scope:** live Jira API integration; production deployment, accounts or security
hardening; predicting exact completion dates; private or company data.

## Deliverables and milestones

| Deliverable | Due |
|---|---|
| Project proposal | Weeks 2–3 |
| Project plan | Weeks 4–5 |
| Mid-term progress report | Weeks 8–9 |
| Working demo (model + LLM report + dashboard) | 30 Nov 2026 |
| Final report (15–25 pages), presentation (15–20 min), code repository | Final week |

## Budget and resources
No budget. Free tools only: Python and open-source libraries, Jira Cloud (free plan),
GitHub, and a local LLM (Ollama with Llama 3.1 8B) so that no paid API is needed.

## Assumptions and constraints
- "Delayed" means slower than 75% of similar tickets (open-source tickets have no due dates).
- The model is trained on open-source projects; results on our board are a demonstration.
- Fixed deadline of 30 Nov 2026; the team started late, so the build runs as one sprint.
- No personal data: no names or description text from Apache; our board stays local.

## Key risks
Data leakage; bias across ticket types; LLM hallucination; personal data; team availability;
demo failure. Full register in the final report, section 8.

## Approval

| Role | Name | Date |
|---|---|---|
| Project manager | Vishvaja Umasankar | |
| Sponsor / instructor | | |

_Drafted with AI assistance (Claude) from the proposal and project records; reviewed by
Vishvaja._
