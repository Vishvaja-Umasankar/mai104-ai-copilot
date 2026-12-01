# Baseline Gantt Schedule & Variance Analysis: AI Project Copilot

| Parameter | Details |
| :--- | :--- |
| **Course** | MAI 104 — Artificial Intelligence Project Management, Seneca Polytechnic |
| **Project** | AI Project Copilot |
| **Repository Path** | `pm/wbs_gantt.md` |
| **Build Sprint Window** | November 26 – November 30, 2026 (5-Day Intensive Build / 7-Day Sprint Cycle) |
| **Date Updated** | 29 Nov 2026 |

---

## 1. Executive Summary & Schedule Strategy

To build, evaluate, and deliver **AI Project Copilot** within the compressed course timeframe, the team established a **baseline schedule** mapping all 20 WBS work packages across a 5–7 day sprint window. 

The schedule employs **Critical Path Method (CPM)** tracking to ensure that sequential technical dependencies—specifically data cleaning, creation-time split, model training, LLM integration, and Streamlit app development—remain strictly on schedule to prevent downstream delays in reporting and live presentation delivery.

---

## 2. Baseline vs. Actual Schedule Table

| WBS | Work Package / Deliverable | Owner | Baseline Start | Baseline Due | Actual Start | Actual Due | Variance (Days) | Status |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1** | Data Pull & Inspection | AI Lead | Nov 26 | Nov 26 | Nov 26 | Nov 26 | 0 | **Done** |
| **1.2** | Data Cleaning & Filtering | AI Lead | Nov 26 | Nov 27 | Nov 26 | Nov 27 | 0 | **Done** |
| **1.3** | Time-Split & Delay Labeling | AI Lead | Nov 27 | Nov 27 | Nov 27 | Nov 27 | 0 | **Done** |
| **1.4** | Feature Engineering | AI Lead | Nov 27 | Nov 28 | Nov 27 | Nov 28 | 0 | **Done** |
| **1.5** | Model Training & XAI | AI Lead | Nov 28 | Nov 29 | Nov 28 | Nov 29 | 0 | **Done** |
| **1.6** | Saved Model & Helper (`src/model.py`) | AI Lead | Nov 29 | Nov 29 | Nov 29 | Nov 29 | 0 | **Done** |
| **2.1** | Local LLM Environment Setup | Dev | Nov 27 | Nov 28 | Nov 27 | Nov 28 | 0 | **Done** |
| **2.2** | Status Report Generator Engine | Dev | Nov 28 | Nov 29 | Nov 28 | Nov 29 | 0 | **Done** |
| **2.3** | Hybrid Engine & Citation Verification | Dev | Nov 29 | Nov 29 | Nov 29 | Nov 29 | 0 | **Done** |
| **2.4** | Streamlit Multi-Page Dashboard | Dev | Nov 28 | Nov 30 | Nov 28 | Nov 30 | 0 | **Done** |
| **2.5** | Demo Script & Backup Video | Dev | Nov 29 | Nov 30 | Nov 29 | Nov 30 | 0 | **Done** |
| **3.1** | Jira Architecture & Metadata | PM | Nov 26 | Nov 26 | Nov 26 | Nov 26 | 0 | **Done** |
| **3.2** | Charter & RACI Matrix | PM | Nov 26 | Nov 27 | Nov 26 | Nov 27 | 0 | **Done** |
| **3.3** | Baseline Gantt & Schedule Control | PM | Nov 27 | Nov 27 | Nov 27 | Nov 27 | 0 | **Done** |
| **3.4** | Risk Register Initialization | PM | Nov 27 | Nov 28 | Nov 27 | Nov 28 | 0 | **Done** |
| **3.5** | Daily Stand-ups & Time-Saved Log | PM | Nov 26 | Nov 30 | Nov 26 | Nov 30 | 0 | **In Progress** |
| **4.1** | Proposal & Final Report Outline | Docs Lead | Nov 26 | Nov 27 | Nov 26 | Nov 27 | 0 | **Done** |
| **4.2** | Report Statement Accuracy Audit | Docs Lead | Nov 29 | Nov 30 | Nov 29 | Nov 30 | 0 | **Done** |
| **4.3** | Final Course Report Drafting | Docs Lead | Nov 27 | Nov 30 | Nov 27 | Nov 30 | 0 | **In Progress** |
| **4.4** | Presentation Slide Deck | Docs Lead | Nov 29 | Nov 30 | Nov 29 | Nov 30 | 0 | **In Progress** |
| **4.5** | References & AI Disclosure | Docs Lead | Nov 29 | Nov 30 | Nov 29 | Nov 30 | 0 | **In Progress** |

---

## 3. Critical Path Analysis

The **Critical Path** consists of the sequence of dependent tasks that directly control the project completion date:

$$\text{Data Pull (1.1)} \longrightarrow \text{Data Cleaning (1.2)} \longrightarrow \text{Time Split (1.3)} \longrightarrow \text{Model Training (1.5)} \longrightarrow \text{Model Helper (1.6)} \longrightarrow \text{Streamlit Dashboard (2.4)} \longrightarrow \text{Live Presentation (4.4)}$$

### **Milestone Dependencies**:
1. **Milestone 1 (Data & Split Ready)**: Completed Nov 27. Unlocked feature engineering and model training.
2. **Milestone 2 (Model Pipeline Delivered)**: Completed Nov 29. Unlocked Streamlit model evaluation tab and real-time risk scoring.
3. **Milestone 3 (LLM Generator & Citation Engine)**: Completed Nov 29. Unlocked status report tab and statement accuracy audit.
4. **Milestone 4 (Final Deliverables & Presentation)**: Target Nov 30. All control documentation, report, and video ready for submission.

---

## 4. Schedule Variance & Fast-Tracking Adjustments

* **Schedule Compression**: The original scope was compressed from a standard 14-day cycle into a 5-day intensive build sprint (Nov 26–30).
* **Fast-Tracking Strategy**: To prevent delays, the **LLM Environment Setup (2.1)** and **Streamlit UI Layout (2.4)** were developed in parallel with **Model Training (1.5)** using mock data, allowing instant integration once `delay_model.joblib` was ready.
* **Variance Control**: Zero days of critical path delay were incurred. Fast-tracking enabled the team to achieve an **83% time reduction** in report generation while maintaining full delivery schedule integrity.
