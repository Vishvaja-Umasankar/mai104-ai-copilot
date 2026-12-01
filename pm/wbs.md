# Work Breakdown Structure (WBS): AI Project Copilot

| Parameter | Details |
| :--- | :--- |
| **Course** | MAI 104 — Artificial Intelligence Project Management, Seneca Polytechnic |
| **Project** | AI Project Copilot |
| **Repository Path** | `pm/wbs.md` |
| **Date Updated** | 29 Nov 2026 |

---

## 1. WBS Architecture & Hierarchy

The **Work Breakdown Structure (WBS)** decomposes the AI Project Copilot project into **4 Level-1 Epics** and **20 Level-2 Work Packages**. The WBS directly mirrors your team's Jira board structure, ensuring complete 1-to-1 alignment between your project plan, Jira tickets, and final course report.

```
AI Project Copilot (Level 0)
├── 1.0 Data & Model (Epic 1 - AI/Data Lead: Vishvaja Umasankar)
│   ├── 1.1 Data Pull & Inspection (Apache REST API / 10,579 tickets)
│   ├── 1.2 Data Cleaning & Filtering (10,472 tickets, 1-4 Priority mapping)
│   ├── 1.3 Time-Based Data Split & 75th Percentile Delay Labeling
│   ├── 1.4 Feature Engineering (TF-IDF, Title/Desc length, Priority, Components)
│   ├── 1.5 Model Training, Evaluation & Explainability (Baseline vs LogReg vs RandomForest)
│   └── 1.6 Saved Pipeline (`delay_model.joblib`) & Scoring Helper (`src/model.py`)
│
├── 2.0 LLM & Dashboard (Epic 2 - LLM / Integration Developer)
│   ├── 2.1 Local LLM Environment Setup (Ollama, Llama 3.1 8B, temp 0.2)
│   ├── 2.2 Status Report Generator Engine (`src/report_generator.py`)
│   ├── 2.3 Hybrid Determinism & Citation Verification (`check_citations()`)
│   ├── 2.4 Multi-Page Streamlit Dashboard (`app/dashboard.py`)
│   └── 2.5 Apache Demo Board Script (`src/make_demo_board.py`) & Backup Demo Video
│
├── 3.0 Project Management (Epic 3 - Project Manager: You)
│   ├── 3.1 Jira Scrum Board Architecture & Metadata Verification
│   ├── 3.2 Project Charter & RACI Matrix Confirmation (`pm/charter.md`, `pm/raci_matrix.md`)
│   ├── 3.3 Baseline Gantt Schedule & Variance Analysis (`pm/wbs_gantt.md`)
│   ├── 3.4 Risk Register Initialization & AI Risk Tracking (`pm/risk_register.md`)
│   └── 3.5 Daily Stand-Up Logging (`pm/standups/`) & Status Report Time-Saved Tracking
│
└── 4.0 Documentation & Evaluation (Epic 4 - Documentation & Evaluation Lead)
    ├── 4.1 Proposal Updates & Final Report Outline Setup
    ├── 4.2 Report Statement Accuracy Audit (36-statement audit, target ≥85%)
    ├── 4.3 Final Course Report Drafting (15-25 Pages, 9 Sections)
    ├── 4.4 Presentation Slide Deck (15-20 min) & Live Rehearsal
    └── 4.5 References, APA Citations & AI-Use Disclosure Section
```

---

## 2. Comprehensive Work Package Dictionary

| WBS Code | Work Package Name | Owner | Primary Deliverable / Repo Path | Key Acceptance Criteria |
| :---: | :--- | :---: | :--- | :--- |
| **1.1** | Data Pull & Inspection | AI Lead | `src/fetch_jira.py`, `data/raw/` | 10,579 fixed tickets pulled from KAFKA, FLINK, CASSANDRA. |
| **1.2** | Data Cleaning & Filtering | AI Lead | `notebooks/01_explore.ipynb` | Removed 6 epics & 101 <15 min tasks; 10,472 tickets kept. |
| **1.3** | Time-Split & Labeling | AI Lead | `notebooks/02_model.ipynb` | 80/20 train/test split by date; delay > 75th percentile per type. |
| **1.4** | Feature Engineering | AI Lead | `notebooks/02_model.ipynb` | Creation-time features only (Title TF-IDF, desc len, priority). |
| **1.5** | Model Training & XAI | AI Lead | `models/results.csv` | Random forest F1 ~0.42; top 3 plain-language reasons extracted. |
| **1.6** | Saved Pipeline & Helper | AI Lead | `models/delay_model.joblib`, `src/model.py` | Model saved; `predict_risk()` & `reasons()` exported for app. |
| **2.1** | Local LLM Setup | Dev | `src/report_generator.py` | Ollama + Llama 3.1 8B connected locally; context 16k tokens. |
| **2.2** | Report Generator Engine | Dev | `src/report_generator.py` | Prompt template generated with ticket key citations. |
| **2.3** | Hybrid Engine & Checks | Dev | `src/report_generator.py` | Code handles counts/statuses; `check_citations()` validates keys. |
| **2.4** | Streamlit Dashboard | Dev | `app/dashboard.py` | 3 pages (Risk Overview, Status Report, Model Evaluation). |
| **2.5** | Demo Script & Video | Dev | `src/make_demo_board.py`, demo video | 30-ticket demo board generated; 3-4 min MP4 video recorded. |
| **3.1** | Jira Architecture | PM | Jira Cloud (`MAI`) | 4 Epics, Sprint 1, user stories with 5 required metadata fields. |
| **3.2** | Charter & RACI | PM | `pm/charter.md`, `pm/raci_matrix.md` | Approved 1-page charter and 15-deliverable RACI matrix. |
| **3.3** | Gantt & Variance | PM | `pm/wbs_gantt.md` | Baseline timeline captured; 5-day compressed sprint logged. |
| **3.4** | Risk Register | PM | `pm/risk_register.md` | 10 risks tracked (including AI bias, leakage, hallucination). |
| **3.5** | Stand-ups & Time-Saved | PM | `pm/standups/`, `pm/generated_reports/` | Daily stand-up logs maintained; 83% time saved measured. |
| **4.1** | Proposal & Outline | Docs Lead | `docs/final_report_outline.md` | Final report structure mapped to course rubric. |
| **4.2** | Report Accuracy Audit | Docs Lead | `pm/report_accuracy_check.md` | 33/36 statements accurate (92% accuracy score achieved). |
| **4.3** | Final Course Report | Docs Lead | `docs/final_report.md` | 15–25 page comprehensive report assembled across 9 sections. |
| **4.4** | Presentation & Slides | Docs Lead | `docs/presentation_slides.pptx` | 15–20 min slide deck covering problem, demo, results, lessons. |
| **4.5** | Citations & AI Disclosure | Docs Lead | `docs/final_report.md` (Sec 9 & Ref) | APA citations formatted; AI disclosure table completed. |
