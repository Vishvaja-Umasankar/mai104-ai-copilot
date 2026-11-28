# Sprint 1 backlog plan (Jira space MAI)

Sprint 1: Nov 26 – Dec 2, 2026 (Day 1 = Nov 26). Total about 79 story points.
Sprint goal: "Working demo: model scores our board, LLM drafts the status report,
dashboard shows both."

## How to enter it
1. Create the 4 epics first (Work type = Epic): Data & Model, LLM & Dashboard,
   Project Management, Documentation.
2. Create each story or task below and set Parent = its epic. Tick "Create another"
   to add them one after another.
3. Mark the finished ones Done.
4. Edit the empty sprint: name "Sprint 1", dates above, the goal above. Drag the stories
   in, then Start sprint.

Story points use Fibonacci (1, 2, 3, 5, 8): relative size, not hours.
Priority: Highest = blocks other work or the demo; High = graded deliverable;
Medium = important but has slack; Low = cut first.
Fill Summary and 1–2 lines of Description: the delay-risk model reads them.
No personal details in ticket text.

## Epic: Data & Model (assignee: Vishvaja)

| Summary | Type | Component | Points | Priority | Due | Status |
|---|---|---|---|---|---|---|
| Pull Apache Jira data snapshot via REST API | Story | Data | 3 | High | Nov 26 | Done |
| Clean and verify the dataset, log every rule | Story | Data | 3 | High | Nov 26 | Done |
| Time split, delay label and features | Story | Model | 3 | High | Nov 26 | Done |
| Train baseline + 2 models; evaluate and check fairness | Story | Model | 5 | Highest | Nov 26 | Done |
| Explain predictions, save model, write src/model.py | Story | Model | 5 | Highest | Nov 26 | Done |
| Score our own Jira board for the demo | Task | Model | 2 | High | Nov 30 | To Do |
| Report notes for sections 4, 5 and 7 | Task | Docs | 3 | High | Nov 30 | To Do |

## Epic: LLM & Dashboard (assignee: Vishvaja)

| Summary | Type | Component | Points | Priority | Due |
|---|---|---|---|---|---|
| Choose LLM provider and get one test call working | Task | LLM | 2 | Highest | Nov 27 |
| Write the status-report prompt template | Story | LLM | 3 | High | Nov 28 |
| Test generated reports on our board; save outputs | Story | LLM | 3 | High | Nov 28 |
| Turn risk reasons into plain-language explanations | Story | LLM | 2 | Medium | Nov 29 |
| Build the Streamlit dashboard (3 pages) | Story | Dashboard | 8 | Highest | Nov 30 |
| README with setup steps and screenshots | Task | Docs | 2 | Medium | Dec 1 |
| Record 3-minute backup demo video | Task | Dashboard | 2 | High | Dec 1 |

## Epic: Project Management (assignee: Vishvaja)

| Summary | Type | Component | Points | Priority | Due | Status |
|---|---|---|---|---|---|---|
| Set up Jira Scrum board, epics and backlog | Task | PM | 2 | Highest | Nov 27 | In Progress |
| Write the one-page project charter | Task | PM | 2 | High | Nov 27 | |
| WBS and Gantt chart (Timeline screenshots) | Story | PM | 3 | High | Nov 27 | |
| Start the risk register | Task | PM | 2 | High | Nov 27 | |
| Scope-change log: data source switch, role changes | Task | PM | 1 | Medium | Nov 27 | |
| Daily stand-up notes in pm/standups/ | Task | PM | 2 | Medium | Dec 2 | |
| Mid-sprint review: decide what to cut | Task | PM | 1 | High | Nov 29 | |
| AI-drafted status report, edit and time it | Story | PM | 2 | High | Nov 30 | |

## Epic: Documentation (assignee: leave empty until the team confirms)

| Summary | Type | Component | Points | Priority | Due |
|---|---|---|---|---|---|
| Update proposal: data source and references to Apache Jira | Task | Docs | 1 | High | Nov 27 |
| Find Apache's terms of use for the ethics section | Task | Docs | 1 | Medium | Nov 27 |
| Evaluate quality of generated reports | Story | Docs | 3 | High | Dec 1 |
| Final report (15–25 pages) | Story | Docs | 8 | Highest | Dec 2 |
| Presentation slides | Story | Docs | 3 | High | Dec 2 |

## Why these values
- Dashboard = 8 points: the biggest unknown (3 pages, model + LLM integration).
- LLM test call = Highest: all LLM work waits on it; keys, limits and costs surprise people.
- Video and README lower: important, but they block nothing.
