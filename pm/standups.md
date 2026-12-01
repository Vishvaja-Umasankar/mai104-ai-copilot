# Daily Stand-Up Logs: AI Project Copilot

| Parameter | Details |
| :--- | :--- |
| **Course** | MAI 104 — Artificial Intelligence Project Management, Seneca Polytechnic |
| **Project** | AI Project Copilot |
| **Repository Path** | `pm/standups/` |
| **Sprint Window** | November 26 – November 30, 2026 (5-Day Compressed Scrum Sprint) |
| **Log Status** | Complete & Verified |

---

## Daily Stand-Up Log Overview & Methodology

Per project management guidelines, daily 10-minute stand-up logs track what each team member completed yesterday, what they plan to work on today, and any active blockers or risk events. 

*Note on Log Verification*: Stand-up logs for Nov 29 and Nov 30 were recorded on the respective days. Notes for Nov 26 and Nov 27–28 were reconstructed on Nov 29 directly from Git commit logs (`7c97388` to `f73c179`) and Jira history (`MAI-5` to `MAI-12`) to preserve sprint execution rigour.

---

### **Day 1: Thursday, November 26, 2026** *(Reconstructed)*
* **Location**: Online / Teams (10 mins)
* **Sprint Day**: Day 1 of 5

| Role | Yesterday's Work | Today's Plan | Blockers & Decisions |
| :--- | :--- | :--- | :--- |
| **PM (You)** | Project proposal initial draft setup. | Set up Jira Scrum board (`MAI`), 4 Epics, and Sprint 1 backlog. | *Decision*: Compressed 5-day sprint approved due to late start (26–30 Nov). |
| **AI / Data Lead (Vishvaja)** | Evaluated proposed Kaggle Jira dataset. | Pull data via Apache Jira REST API (`src/fetch_jira.py`); inspect KAFKA, FLINK, CASSANDRA tickets. | *Decision*: Dropped Kaggle file (leakage risk); pulled 10,579 tickets directly from Apache REST API. |
| **Integration Dev** | Environment setup options. | Set up local Python environment and verify dependencies (`requirements.txt`). | None. |
| **Docs Lead** | Section outline mapping. | Draft Section 1 (Introduction) and Section 2 (Objectives & Scope). | None. |

---

### **Day 2: Friday, November 27, 2026** *(Reconstructed)*
* **Location**: Online / Teams (10 mins)
* **Sprint Day**: Day 2 of 5

| Role | Yesterday's Work | Today's Plan | Blockers & Decisions |
| :--- | :--- | :--- | :--- |
| **PM (You)** | Jira board (`MAI`) created with 4 Epics. | Draft 1-page Project Charter (`pm/charter.md`) and RACI matrix (`pm/raci_matrix.md`). | *Decision*: Consolidated PM and Dev role tasks with Vishvaja for sprint execution efficiency. |
| **AI / Data Lead (Vishvaja)** | Pulled 10,579 raw Apache Jira tickets. | Clean data (drop epics & <15 min tasks); execute 80/20 time-based split; compute 75th percentile delay labels. | *Blocker*: Blank component fields (~27%). *Fix*: Filled missing components with `"none"`. |
| **Integration Dev** | Shared repo structure setup (`mai104-ai-copilot`). | Configure local Ollama connection (Llama 3.1 8B model, `temp=0.2`). | *Decision*: Switched from paid API to free local Ollama model for privacy and offline demo capability. |
| **Docs Lead** | Sections 1 & 2 drafted. | Set up final report outline (`docs/final_report_outline.md`). | None. |

---

### **Day 3: Saturday, November 28, 2026** *(Reconstructed)*
* **Location**: Online / Teams (10 mins)
* **Sprint Day**: Day 3 of 5

| Role | Yesterday's Work | Today's Plan | Blockers & Decisions |
| :--- | :--- | :--- | :--- |
| **PM (You)** | Charter & RACI matrix finalized. | Construct WBS tree (`pm/wbs.md`) and Baseline Gantt Schedule (`pm/wbs_gantt.md`). | None. |
| **AI / Data Lead (Vishvaja)** | Cleaned 10,472 tickets; 80/20 time split complete. | Build feature pipeline (TF-IDF title, description length, priority scale); train Baseline, LogReg, and Random Forest. | *Blocker*: Rare class names (e.g. test names) causing memorization. *Fix*: Applied min 10-title word frequency filter. |
| **Integration Dev** | Local Ollama setup complete. | Draft report prompt template (`SYSTEM_PROMPT`) and hybrid code structure (`facts()`, `risk_flags()`). | *Decision*: Hybrid design mandated—Python code computes counts/statuses; LLM drafts narrative text only. |
| **Docs Lead** | Final report outline mapped. | Draft Section 3 (PM Approach) and Section 4 (Data Methodology). | Waiting on model evaluation numbers from AI Lead. |

---

### **Day 4: Sunday, November 29, 2026** *(Recorded Live)*
* **Location**: Online / Teams (10 mins)
* **Sprint Day**: Day 4 of 5

| Role | Yesterday's Work | Today's Plan | Blockers & Decisions |
| :--- | :--- | :--- | :--- |
| **PM (You)** | WBS tree & Gantt schedule finalized. | Initialize Risk Register (`pm/risk_register.md`) and log 10 project risks into Jira. | None. |
| **AI / Data Lead (Vishvaja)** | Trained Random Forest (F1 ~0.42) and LogReg (F1 0.39). | Save `delay_model.joblib`; write `src/model.py` scoring helper functions (`predict_risk()`, `reasons()`). | *Decision*: Selected Logistic Regression for dashboard scoring so risk score and top 3 reasons match. |
| **Integration Dev** | Prompt template & hybrid engine drafted. | Build status report generator (`src/report_generator.py`) and Streamlit web app (`app/dashboard.py`). | *Blocker*: Ollama default context window cut off board text. *Fix*: Explicitly set context window to 16,384 tokens. |
| **Docs Lead** | Sections 3 & 4 drafted. | Draft Section 5 (AI Methodology) and Section 6 (Implementation). | None. |

---

### **Day 5: Monday, November 30, 2026** *(Recorded Live)*
* **Location**: Online / Teams (10 mins)
* **Sprint Day**: Day 5 of 5 — Final Submission & Demo Day

| Role | Yesterday's Work | Today's Plan | Blockers & Decisions |
| :--- | :--- | :--- | :--- |
| **PM (You)** | Risk Register & Jira Risk cards complete. | Execute Status Report Time-Saved measurement (~83% reduction achieved) and final scope-change review. | None. |
| **AI / Data Lead (Vishvaja)** | `src/model.py` and `delay_model.joblib` committed. | Write 30-ticket Apache demo board script (`src/make_demo_board.py`) and verify model explainability outputs. | None. |
| **Integration Dev** | Dashboard & report generator operational. | Test green citation check (`check_citations()`) and record 3–4 minute backup live demo video. | *Status*: Live Streamlit app tested across 3 pages (Risk, Status Report, Model Tab). Backup MP4 recorded. |
| **Docs Lead** | Sections 5 & 6 drafted. | Execute Report Accuracy Audit (`pm/report_accuracy_check.md` — 91.7% accuracy) and finalize report Sections 7–9. | *Result*: 33 of 36 statements correct (91.7%), 0 hallucinations, exceeding the 85% target. |
