# Cease_Desist_Agent
Engineered a stateful document ingestion and analysis engine using LangGraph and LangChain to automate the parsing, extraction, and evaluation of unstructured PDF legal communications.


# Production-Ready LangGraph PDF Classifier (with HITL & SQLite)

This notebook demonstrates a complete, production-ready LangGraph workflow for processing and classifying PDF documents (e.g., detecting "Cease and Desist" letters vs. "Irrelevant" documents). It incorporates an LLM classifier, a custom Human-in-the-Loop (HITL) review loop for low-confidence decisions, connection-managed SQLite persistence, and structured audit logs.

## 🛠️ System Architecture

The graph follows a linear-conditional state layout:

```
          +------------------+
          |   1. PDF Loader  |
          +--------+---------+
                   |
                   v
          +------------------+
          | 2. LLM Classifier|
          +--------+---------+
                   |
                   v  (Conditional Routing Node)
         [ Confidence: 0.4 - 0.8? ]
          /                      \
        YES                      NO
        /                          \
       v                            v
+---------------+            +----------------+
| 3a. HITL Node |            | 3b. Auto Node  |
| (Human Review)|            | (Deterministic)|
+-------+-------+            +--------+-------+
        |                             |
        +--------------+--------------+
                       |
                       v
            +--------------------+
            | 4. SQLite Writer   |
            +----------+---------+
                       |
                       v
            +--------------------+
            | 5. File Auditor    |
            +--------------------+
```

### Core Design Highlights
* **State Machine & Execution:** Implements a declarative `StateGraph` powered by `langgraph` and `langchain` runnables.
* **Human-in-the-Loop (HITL):** Seamlessly routes files with ambiguous scores (between `0.4` and `0.8`) to local input prompts, whilst routing highly certain predictions automatically.
* **Leak-Proof Connection Lifecycle:** Database connections are handled using Python context managers (`with sqlite3.connect(...)`) to ensure isolation, thread safety, and auto-commits.
* **Secure Keys:** Relies strictly on Google Colab Secrets (`userdata`) to prevent hardcoding raw credentials.

---

## 📋 Setup & Usage Instructions

### 1. Colab Quick Start
1. In Google Colab, open the Left Panel (🔑 symbol) and add a new secret called **`GROQ_API_KEY`**.
2. Ensure your PDF files are placed in `/content/Data` (or update `PDF_FOLDER` path in the execution cell).
3. Execute the cells sequentially.

### 2. Output Schema Saved
* **Database:** Logs metadata and execution parameters to `cease_desist.db`.
* **Audit Trails:** Serializes system states in JSON format to `audit_log.json`.
