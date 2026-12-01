# Risk Register: AI Project Copilot

| Parameter | Details |
| :--- | :--- |
| **Course** | MAI 104 — Artificial Intelligence Project Management, Seneca Polytechnic |
| **Project** | AI Project Copilot |
| **Repository Path** | `pm/risk_register.md` |
| **Date Initialized** | 27 Nov 2026 |
| **Date Updated** | 29 Nov 2026 |

---

## 1. Governance & Risk Management Framework

The **Risk Register** identifies, assesses, and tracks software engineering, project management, and **AI-specific risks** throughout the project lifecycle. 

### **Probability & Impact Rating Scale**:
* **Probability (P)**: 1 (Low, <20%), 2 (Medium, 20–50%), 3 (High, >50%)
* **Impact (I)**: 1 (Low, minor inconvenience), 2 (Medium, manageable delay/degradation), 3 (High, critical failure/grade impact)
* **Risk Severity Score (P × I)**:
  * 🔴 **High Risk (6–9)**: Requires immediate mitigation and active monitoring.
  * 🟠 **Medium Risk (3–4)**: Requires defined contingency plans.
  * 🟢 **Low Risk (1–2)**: Acceptable risk, monitor periodically.

---

## 2. Initialized Risk Tracking Matrix

| Risk ID | Risk Category | Risk Event / Description | Prob (P) | Imp (I) | Score (P×I) | Primary Owner | Mitigation & Prevention Strategy | Contingency Plan | Status |
| :-: | :--- | :--- | :-: | :-: | :-: | :---: | :--- | :--- | :-: |
| **R-01** | **AI / Data** | **Data Leakage in Model Training**: Accidentally including post-creation features (e.g., resolution time, comment count, updated timestamp) in the predictor. | 2 | 3 | 🔴 **6** | AI Lead | Filter dataset strictly to creation-time fields (Issue Type, Priority 1–4, Components, Title TF-IDF, Description length). | Re-train model strictly on filtered feature schema; run automated time-split audit. | **Closed / Mitigated** |
| **R-02** | **AI / Model** | **Low Model Predictive Performance (F1 < 0.65)**: Class imbalance and noisy Apache Jira data resulting in low F1 score (~0.42). | 3 | 2 | 🔴 **6** | AI Lead | Tune hyperparameters, apply class weighting, compare Baseline vs. LogReg vs. Random Forest. | Document data limitations honestly in Section 7; evaluate against baseline (+11 to +16 pt gain over baseline). | **Closed / Mitigated** |
| **R-03** | **AI / LLM** | **LLM Hallucination & Fact Fabrication**: Local LLM inventing ticket statuses, non-existent ticket keys, or incorrect ticket counts in status reports. | 3 | 3 | 🔴 **9** | Dev | Implement hybrid engine: Python code calculates exact counts and risk flags; LLM drafts narrative text at `temp=0.2`. | Build `check_citations()` function to validate ticket keys; fall back to deterministic report template. | **Closed / Mitigated** |
| **R-04** | **Technical** | **Live Demo System Failure**: Local Ollama server crash or Streamlit dashboard error during the live presentation. | 2 | 3 | 🔴 **6** | Dev | Pre-record a 3–4 minute high-definition MP4 backup demo video showing all 3 app tabs. | Seamlessly switch to the backup video during the live presentation if local app fails. | **Mitigated** |
| **R-05** | **AI / Ethical** | **Historical Bias in Jira Dataset**: Model reflecting developer/project-specific biases (e.g., Technical Debt tickets labeled disproportionately delayed). | 2 | 2 | 🟠 **4** | AI Lead | Evaluate model across sub-components; extract plain-language risk reasons for transparency. | Include explicit Bias & Limitations disclosure in Report Section 5 and presentation slides. | **Mitigated** |
| **R-06** | **Schedule** | **Sprint Compression & Time Shortage**: 5-day compressed sprint window causing milestone slippage for report assembly. | 2 | 2 | 🟠 **4** | PM | Fast-track Streamlit UI using mock data stubs in parallel with model training. | Reallocate Docs Lead and PM resources to assist with final report formatting. | **Closed / Mitigated** |
| **R-07** | **Scope** | **Scope Creep (Live Jira API Sync)**: Attempting 2-way live REST API integration, consuming excessive developer time. | 2 | 2 | 🟠 **4** | PM | Enforce Project Charter boundary: operate strictly via Jira board CSV exports. | Reject live API requests; maintain CSV export workflow for Streamlit dashboard. | **Closed / Mitigated** |
| **R-08** | **Dependency** | **Inter-Role Handoff Delay**: Integration Dev blocked while waiting for `delay_model.joblib` delivery from AI Lead. | 2 | 2 | 🟠 **4** | PM | Establish hard delivery deadline (Day 4); provide mock scoring helper function `src/model.py`. | Use heuristic risk scoring rules in Streamlit app until `joblib` model file is committed. | **Closed / Mitigated** |
| **R-09** | **Compliance** | **APA Citation & AI Disclosure Failure**: Incomplete academic citations or uncredited AI assistance in final report. | 1 | 3 | 🟠 **3** | Docs Lead | Conduct audit of all references; complete formal AI Tool Disclosure table in Section 9. | Review draft against Seneca Polytechnic academic integrity rubric prior to submission. | **Mitigated** |
| **R-10** | **Environment**| **Dependency / Package Version Mismatch**: Python library incompatibilities across team member environments. | 2 | 1 | 🟢 **2** | Dev | Maintain centralized `requirements.txt` locking Streamlit, scikit-learn, and Ollama versions. | Re-create clean Python virtual environment (`venv`) on impacted local machine. | **Closed / Mitigated** |

---

## 3. Detailed AI-Specific Risk Mitigation Protocols

### **Protocol A: Data Leakage Prevention (Risk R-01)**
1. **Creation-Time Rule**: Features are strictly restricted to fields populated at the exact moment a ticket is created.
2. **Excluded Post-Creation Fields**: Resolution time, resolution code, total comment count, updated timestamp, and assignee changes are hard-dropped during data ingestion.
3. **Time-Based Split**: Training (80%) and testing (20%) datasets are split strictly chronologically to prevent temporal leakage across project phases.

### **Protocol B: LLM Hallucination & Fact Safeguards (Risk R-03)**
1. **Hybrid Architecture**:
   $$\text{Jira Board CSV Export} \longrightarrow \text{Python Deterministic Parser (Exact Counts \& Risk Flags)} \longrightarrow \text{Ollama Llama 3.1 8B (Narrative Formatting Only)}$$
2. **Strict Grounding Rules**: System prompt enforces: *"Generate text using strictly the provided ticket facts. Invent no metrics or ticket keys."*
3. **Automated Verification**: The `check_citations()` function parses output text, extracts bracketed keys (e.g., `[MAI-5]`), and verifies their existence against the board CSV.

---

## 4. Risk Review & Monitoring Schedule
* **Daily Stand-up Review**: PM reviews Risk Register status during daily 10-minute stand-ups.
* **Mid-Sprint Assessment**: Re-evaluate risk scores on Day 4 following model training and LLM engine integration.
* **Post-Mortem**: Document final risk outcomes and lessons learned in **Section 8 (Risk Management)** of the final course report.
