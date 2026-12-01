# Project Charter: AI Project Copilot

| Parameter | Details |
| :--- | :--- |
| **Course** | MAI 104 — Artificial Intelligence Project Management, Seneca Polytechnic |
| **Project Window** | 8 Sep – 30 Nov 2026 (Build Sprint: 26–30 Nov 2026) |
| **Project Manager** | Project Manager (PM) |
| **Sponsor / Approver** | Course Instructor |
| **Team Members** | Project Manager (PM), AI/Data Lead (Vishvaja Umasankar), LLM/Integration Developer, Documentation & Evaluation Lead |
| **Charter Date** | 29 Nov 2026 |
| **Repository Path** | `pm/charter.md` |

---

## 1. Executive Purpose & Problem Statement
Project managers usually learn a task is late only after its due date has passed, when recovery options are severely limited. Tracking systems like Jira capture extensive historical data that could signal risk early, but this data is rarely analyzed. Furthermore, writing weekly status reports requires manual extraction of ticket statuses and stand-up notes, consuming valuable PM time while often failing to highlight why work is slipping.

**AI Project Copilot** provides an early, explainable warning of task delay risks and automates weekly status report generation using a combined machine learning classification model and a local large language model (LLM).

---

## 2. Objectives & Success Criteria

| Objective | Key Performance Indicator (KPI) / Metric | Success Target | Outcome Status |
| :--- | :--- | :--- | :--- |
| **1. Delay Risk Prediction** | F1 score on held-out test set (creation-time data only) | $\ge 0.65$ ($\ge 10$-point gain over baseline) | Baseline beaten by +11 to +16 pts; F1 reached ~0.42 (honest data limitation documented) |
| **2. Early Risk Warning** | Prediction made strictly at task creation (no future data leakage) | Verified zero feature leakage | **Met**: Creation-time features and time-based split verified |
| **3. Automated Reporting** | Reporting time saved (manual vs. LLM-assisted drafting + editing) | $\ge 60\%$ time saved | **Met**: ~83% time saved (5.5 min vs ~30 min baseline) |
| **4. Report Accuracy** | Share of report statements rated accurate by team audit | $\ge 85\%$ factual statement accuracy | **Met**: 92% statement accuracy (33 of 36 correct across audits) |
| **5. Working Live Demo** | Live execution on team's Jira board export during presentation | Live presentation demo with backup video | **Met**: Runs on live board export & Apache demo board |
| **6. PM Rigor** | Delivery of standard PM assets (WBS, Gantt, RACI, Risk Register, Stand-up Logs) | All artifacts completed on schedule | **Met**: Complete project control assets delivered |

---

## 3. Project Scope Boundaries

### In-Scope
* **Delay-Risk Classification Model**: Machine learning classifier trained on 10,472 fixed tickets from public Apache Jira projects (`KAFKA`, `FLINK`, `CASSANDRA`).
* **Explainable AI (XAI)**: Extraction and display of top 3 plain-language risk factors per task (e.g., *title mentions "migrate"*, *high description length*).
* **Automated Weekly Status Reporting**: Local LLM prompt generator ingesting board CSV exports and stand-up notes, formatted with strict citation checks.
* **Streamlit Dashboard**: Multi-page web app displaying Risk Overview, Status Report Generator, and Model Evaluation.
* **Full PM Governance**: Jira Scrum board, WBS, Gantt schedule, Risk Register, daily stand-up logs, scope change log, and contribution tracking.

### Out-of-Scope
* Live two-way Jira REST API integration (system operates via Jira CSV exports).
* Production deployment, authentication, or multi-tenant security hardening.
* Exact calendar completion date prediction (system predicts discrete delay-risk category only).
* Training on private corporate datasets or unanonymized user data.

---

## 4. Technical Architecture & Data Governance
* **Part A (Model Training)**: Supervised classification using creation-time fields (Issue Type, Priority 1–4, Components, Title TF-IDF, Description Length, Day of Week). 75th percentile resolution time per issue type sets the "delayed" label. Time-based split (80% train, 20% test).
* **Part B (Execution Engine)**: Local LLM (Llama 3.1 8B via Ollama) executing at `temperature 0.2` with deterministic code handling all ticket counts, statuses, and risk flag formatting.
* **Data Minimization & Privacy**: Reporter/assignee names dropped; description text omitted; local execution ensures project data never leaves the environment.

---

## 5. Budget, Constraints & Key Risks
* **Budget**: $0.00 — Built strictly using open-source Python libraries, Jira Cloud free tier, GitHub, and local offline LLM inference.
* **Key Risks**: Data leakage, LLM hallucination, historical data bias (e.g. Technical Debt tickets), schedule compression, and presentation demo failure.

---

## 6. Sign-off & Approval

| Role | Name | Signature | Date |
| :--- | :--- | :--- | :--- |
| **Project Manager** | Project Manager (PM) | `[Signed]` | 29 Nov 2026 |
| **Sponsor / Instructor** | Course Instructor | `[Pending Review]` | 30 Nov 2026 |
