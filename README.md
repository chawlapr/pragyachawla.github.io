# Product Management Portfolio

Welcome to my portfolio! I am an AI Product Manager focused on leveraging machine learning and large language models (LLMs) to build intelligent systems that solve complex, unstructured data workflows.

---

## 🛠️ Project: Autonomous Backlog Orchestrator (A-BO)

### 📌 Executive Summary & Problem Statement
Product Managers, engineering leads, and operations teams spend hours manually triaging incoming requests from scattered, multi-channel inputs (emails, Slack, internal docs, spreadsheets). This leads to a fragmented product backlog, duplicated effort, and lost feature context. 

**A-BO** is an intelligent product operations assistant that automatically centralizes, deduplicates, and manages product backlogs. It takes unstructured text inputs, contextually compares them against an existing backlog, and autonomously decides whether to append metadata to an existing feature or log a brand-new requirement.

---

### 🎯 Product Requirements Document (PRD)

#### 1. Core User Personas
*   **The Overwhelmed PM:** Needs a single source of truth for all incoming feature requests without manually copy-pasting items from emails.
*   **The Cross-Functional Stakeholder:** Wants to easily log requests via natural language (chat/email) and automatically see if their request is already being tracked.

#### 2. Key Features & AI Logic

| Feature ID | Feature Name | Description & User Story | AI / Algorithmic Logic | Success Metric |
| :--- | :--- | :--- | :--- | :--- |
| **FR-01** | **Multi-Format Ingestion** | As a user, I can type a request into a chat interface or paste raw email text. | Text parsing, chunking, and intent classification. | Ingestion latency < 2s |
| **FR-02** | **Contextual Deduplication** | As a PM, I want the system to recognize that "Dark Mode" and "Night Theme" refer to the same feature. | Semantic similarity matching using vector embeddings (Threshold $\ge$ 0.75). | False Positive Rate < 5% |
| **FR-03** | **Dynamic Record Upgrades** | If a request exists, the AI should append the new requester's name and upvote the item instead of cloning it. | Entity extraction (Name, Department) and database upsert ($A + B$) logic. | Data accuracy 98% |

---

### 🏗️ Proposed Technical Architecture (Low-Code MVP)
```text
[User Chat Input (Gradio / Bubble)]
               │
               ▼
[Workflow Automation Engine (Make.com / Flowise)]
               │
               ├───> 1. Fetch Existing Backlog (Airtable API)
               └───> 2. Run LLM Semantic Match (OpenAI API)
               │
               ▼
[Decision Engine: Create New Row OR Append/Update Row]
               │
               ▼
   [Centralized Product Backlog]
```
#### Data Strategy & Edge Cases
*   **Cold Start Problem:** When the backlog database is completely empty, the similarity threshold is bypassed, and the first item establishes the root baseline.
*   **Ambiguity Management (The "Fix it" Loop):** If a user submits a vague prompt (e.g., *"The app button is broken"*), the LLM flags the response confidence score as low ($< 0.4$) and prompts the chatbot frontend to trigger a clarifying question: *"Which specific button or page are you referencing?"*

---

### 📊 Business & Model Metrics (KPIs)
*   **Product Metric:** 75% reduction in time spent by PMs triaging weekly backlogs.
*   **Model Performance:** Target a High Precision ($>92\%$) to ensure features are rarely grouped incorrectly, balancing against Recall.
*   **Guardrail Metric:** Cost per execution kept below \$0.02 using prompt optimization and efficient text chunking.
