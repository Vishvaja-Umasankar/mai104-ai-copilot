# RACI Accountability Matrix: AI Project Copilot

| Parameter | Details |
| :--- | :--- |
| **Course** | MAI 104 — Artificial Intelligence Project Management, Seneca Polytechnic |
| **Project** | AI Project Copilot |
| **Repository Path** | `pm/raci_matrix.md` |
| **Date Updated** | 29 Nov 2026 |

---

## 1. Governance Rules & Key Definitions

The RACI matrix governs role responsibility and accountability across all 15 core project deliverables. 

* **R — Responsible**: The team member who performs the activity and completes the work.
* **A — Accountable**: The single team member who owns the deliverable, makes decisions, and signs off. **Exactly ONE "A" per deliverable.**
* **C — Consulted**: Subject matter experts who provide key input, requirements, or code feedback.
* **I — Informed**: Team members kept updated on progress, status changes, or completion.

---

## 2. Team Role Descriptions

| Role Code | Team Role | Primary Responsibilities | Repo Ownership |
| :--- | :--- | :--- | :--- |
| **PM** | **Project Manager (You)** | Schedule, Jira board, stand-ups, WBS/Gantt, risk register, status report editing, contribution log | `pm/` |
| **AI** | **AI / Data Lead (Vishvaja Umasankar)** | Data cleaning, time split, feature engineering, model training, evaluation, feature importance, `src/model.py` | `data/`, `notebooks/`, `models/`, `src/model.py` |
| **DEV** | **LLM / Integration Developer** | Local LLM setup, prompt engineering, `src/report_generator.py`, Streamlit dashboard, demo video | `src/report_generator.py`, `app/dashboard.py` |
| **DOC** | **Documentation & Evaluation Lead** | Proposal, 15–25 page final report, slide deck, report statement accuracy evaluation, citations, AI disclosure | `docs/` |

---

## 3. Comprehensive RACI Responsibility Table

| # | Deliverable / Task | PM | AI | DEV | DOC | Deliverable Output / Location |
| :-: | :--- | :---: | :---: | :---: | :---: | :--- |
| **1** | **Project Proposal** | **A** | C | C | **R** | Submitted in Weeks 2–3 |
| **2** | **Project Charter & Scope Definition** | **A, R** | C | C | I | `pm/charter.md` |
| **3** | **WBS & Baseline Gantt Schedule** | **A, R** | C | C | I | `pm/wbs_gantt.md` & Jira Timeline |
| **4** | **Risk Register (incl. AI Risks)** | **A** | **R** | **R** | C | `pm/risk_register.md` |
| **5** | **Dataset Selection & Data Cleaning** | I | **A, R** | C | I | `data/processed/`, `notebooks/01_explore.ipynb` |
| **6** | **Delay-Risk Model & Evaluation** | I | **A, R** | C | C | `models/delay_model.joblib`, `notebooks/02_model.ipynb` |
| **7** | **LLM Status-Report Generator** | I | C | **A, R** | C | `src/report_generator.py` |
| **8** | **Streamlit Multi-Page Dashboard** | C | C | **A, R** | I | `app/dashboard.py` |
| **9** | **Report-Quality & Accuracy Evaluation** | I | C | C | **A, R** | `pm/report_accuracy_check.md` |
| **10** | **Daily Stand-ups & Report Logging** | **A, R** | C | C | C | `pm/standups/YYYY-MM-DD.md` |
| **11** | **Mid-Term Progress Report** | **A** | **R** | **R** | **R** | Submitted in Weeks 8–9 |
| **12** | **Final Project Report (15–25 Pages)** | C | **R** | **R** | **A, R** | `docs/final_report.md` |
| **13** | **Presentation & Live Demo** | **A** | **R** | **R** | **R** | Live 15–20 min presentation |
| **14** | **Code Repository & Documentation** | I | **R** | **A, R** | I | GitHub repo `mai104-ai-copilot` |
| **15** | **Contribution Log & Peer Reviews** | **A, R** | **R** | **R** | **R** | `pm/contribution_log.md` |

---

## 4. Role Handoff Agreements

1. **AI Lead $\rightarrow$ Dev**: The AI Lead delivers `models/delay_model.joblib` and `src/model.py` to the Developer by Day 4.
2. **Dev $\rightarrow$ PM & Docs**: The Developer delivers `src/report_generator.py` and `app/dashboard.py` by Day 5 for status report generation and testing.
3. **PM & Dev & AI $\rightarrow$ Docs Lead**: Section drafts and technical report notes are submitted to the Documentation Lead by Day 5 for final assembly.
