# Sprint 1 backlog plan (Jira space MAI)

Project window (course): Sep 8 – Nov 30, 2026. The team started late, on Nov 26.
Sprint 1 (compressed, one sprint): Nov 26 – Nov 30, 2026. Total 52 story points.
Sprint goal: "Working demo by Nov 30: model scores our board, LLM drafts the status
report, dashboard shows both."

Re-plan (Nov 29): PM and LLM/developer roles moved to Vishvaja; scope cut to fit about
6 working hours before the deadline. Logged in pm/scope_change_log.md.

## How to enter it
1. Create the 4 epics first (Work type = Epic).
2. Create each item below with Parent = its epic. Tick "Create another".
3. Mark the Done ones Done.
4. Edit the empty sprint: "Sprint 1", Nov 26 – Nov 30, the goal above. Drag the items
   in, then Start sprint.

Story points: Fibonacci (1, 2, 3, 5, 8), relative size, not hours.
Fill Summary + one line of Description (the model reads them). No personal details.

## Epic: Data & Model (assignee: Vishvaja)

| Summary | Type | Component | Points | Priority | Due | Status |
|---|---|---|---|---|---|---|
| Pull and clean Apache Jira data snapshot | Story | Data | 5 | High | Nov 26 | Done |
| Train, evaluate and explain the delay-risk model | Story | Model | 8 | Highest | Nov 26 | Done |
| Save model and write src/model.py | Story | Model | 3 | Highest | Nov 26 | Done |
| Score our own Jira board for the demo | Task | Model | 2 | High | Nov 29 | To Do |
| Report notes for sections 4, 5 and 7 | Task | Docs | 3 | High | Nov 30 | To Do |

## Epic: LLM & Dashboard (assignee: Vishvaja)

| Summary | Type | Component | Points | Priority | Due |
|---|---|---|---|---|---|
| Set up LLM and get one test call working | Task | LLM | 2 | Highest | Nov 29 |
| Status-report generator from board export | Story | LLM | 5 | Highest | Nov 29 |
| Streamlit dashboard: risk table + status report | Story | Dashboard | 8 | Highest | Nov 29 |
| Record 3-minute backup demo video | Task | Dashboard | 2 | High | Nov 30 |

## Epic: Project Management (assignee: Vishvaja)

| Summary | Type | Component | Points | Priority | Due | Status |
|---|---|---|---|---|---|---|
| Set up Jira Scrum board, epics and backlog | Task | PM | 2 | Highest | Nov 29 | In Progress |
| Charter, WBS and Gantt (Timeline screenshot) | Story | PM | 3 | High | Nov 29 | |
| Risk register and scope-change log | Task | PM | 2 | High | Nov 29 | |
| Stand-up notes (written on the day) | Task | PM | 1 | Medium | Nov 30 | |
| AI-drafted status report, edit and time it | Story | PM | 2 | High | Nov 30 | |

## Epic: Documentation (assignee: confirm with the team)

| Summary | Type | Component | Points | Priority | Due |
|---|---|---|---|---|---|
| Update proposal: data source and references | Task | Docs | 1 | High | Nov 30 |
| Final report and slides | Story | Docs | 8 | Highest | Nov 30 |

## Cut or reduced (record in the scope-change log)
- Plain-language reason lookup (dashboard shows the model's reasons as they are).
- Separate report-quality evaluation (one short paragraph in the report instead).
- Dashboard styling, README screenshots, mid-sprint review meeting.
