# 🚀 Data Engineering Agent (DEA)

An AI-powered **Data Engineering Agent** built on **Google Cloud Vertex AI** to accelerate, standardize, and govern data pipeline development using **Argo WorkflowTemplates** and **Iceberg-based ingestion patterns**.

---

## 🧠 What is this?

The Data Engineering Agent is an intelligent system that:

* Converts **natural language → production-ready Argo workflows**
* Reuses **approved ClusterWorkflowTemplates**
* Enforces **best practices & governance**
* Assists with **debugging, optimization, and design reviews**

👉 Think of it as a **Staff Data Engineer in a box**

---

## 🎯 Key Capabilities

### 🏗️ Pipeline Generation

* Generate Argo `WorkflowTemplate` YAML from plain English
* Compose pipelines using reusable ClusterWorkflowTemplates

---

### 🔎 Context-Aware Assistance (RAG)

* Understands:

  * Internal MD documentation
  * Confluence exports
  * Existing pipeline YAMLs
* Retrieves relevant patterns and examples

---

### ⚙️ Intelligent Recommendations

* Suggests:

  * Partitioning strategies
  * File sizes
  * Parallelism
  * Retry policies

---

### 🔍 Workflow Validation & Linting

* Detects:

  * Incorrect template usage
  * Missing parameters
  * Anti-patterns

---

### 🚨 Failure Diagnosis

* Analyzes Argo logs
* Suggests root cause and fixes

---

### 🧩 Design Review

* Reviews pipelines before deployment
* Recommends improvements for:

  * Cost
  * Performance
  * Reliability

---

## 🏛️ Architecture

```
User (CLI / UI / Backstage)
        |
        v
+-----------------------------+
|  Agent Orchestrator         |
|  (Cloud Run)                |
+-----------------------------+
        |
        v
+-----------------------------+
|  Vertex AI (Gemini)         |
|  - Planning                 |
|  - YAML Generation          |
|  - Reasoning                |
+-----------------------------+
        |
        +---------------------------+
        |                           |
        v                           v
+-------------------+      +----------------------+
| RAG Layer         |      | Tooling Layer        |
| (Matching Engine) |      | (APIs / Functions)   |
+-------------------+      +----------------------+
        |                           |
        v                           v
Docs + YAMLs              Argo / Logs / Schema APIs
```

---

## 🧱 Tech Stack

* **LLM Platform:** Google Cloud Vertex AI (Gemini)
* **Vector DB:** Vertex AI Matching Engine
* **Compute:** Cloud Run
* **Storage:** Cloud Storage
* **Logging:** Cloud Logging

---

## 📦 Project Structure

```
data-engineering-agent/
│
├── agent/
│   ├── orchestrator.py        # Main agent loop
│   ├── planner.py             # Planning logic
│   ├── generator.py           # YAML generation
│   ├── evaluator.py           # Quality checks
│
├── tools/
│   ├── rag/
│   │   ├── retriever.py       # Vector search
│   │   └── embeddings.py
│   │
│   ├── validators/
│   │   └── yaml_validator.py
│   │
│   ├── argo/
│   │   └── template_service.py
│   │
│   ├── logs/
│   │   └── log_analyzer.py
│
├── prompts/
│   ├── system_prompt.txt
│   ├── pipeline_generation.txt
│   └── evaluation_prompt.txt
│
├── schemas/
│   ├── workflow_schema.json
│
├── data/
│   ├── docs/                  # MD + Confluence exports
│   ├── samples/               # Sample YAML pipelines
│
├── api/
│   └── server.py              # FastAPI / Cloud Run entrypoint
│
├── tests/
│   ├── test_generation.py
│   ├── test_validation.py
│
├── requirements.txt
└── README.md
```

---

## 🔁 Agent Workflow

```
User Input
   ↓
Intent Parsing
   ↓
RAG Retrieval (docs + pipelines)
   ↓
Planning (LLM)
   ↓
Tool Calls (if needed)
   ↓
YAML Generation
   ↓
Validation + Evaluation
   ↓
Refinement Loop
   ↓
Final Output
```

---

## 🧰 Core Tools

| Tool                         | Description                                |
| ---------------------------- | ------------------------------------------ |
| `search_templates`           | Retrieve relevant ClusterWorkflowTemplates |
| `search_docs`                | Query internal documentation               |
| `get_similar_pipelines`      | Fetch existing pipelines                   |
| `generate_workflow_skeleton` | Create base YAML                           |
| `validate_workflow_yaml`     | Validate structure & correctness           |
| `suggest_parameters`         | Recommend configs                          |
| `analyze_failure_logs`       | Debug pipeline failures                    |

---

## 🧾 Example Usage

### Input

```
Ingest CSV files from GCS to Iceberg daily with partitioning
```

### Output (Generated YAML)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: WorkflowTemplate
metadata:
  name: gcs-to-iceberg-daily
spec:
  entrypoint: main
  templates:
    - name: main
      dag:
        tasks:
          - name: ingest
            templateRef:
              name: gcs-to-iceberg-template
              template: ingest-csv
```

---

## 🧪 Development Setup

### 1. Clone Repo

```
git clone <repo-url>
cd data-engineering-agent
```

### 2. Install Dependencies

```
pip install -r requirements.txt
```

### 3. Set Environment Variables

```
export GOOGLE_CLOUD_PROJECT=<project-id>
export REGION=<region>
```

### 4. Run Locally

```
python api/server.py
```

---

## 🔐 Governance & Guardrails

* Enforces usage of **approved templates only**
* Validates pipelines before output
* Applies **best practices automatically**
* Flags anti-patterns

---

## 🛣️ Roadmap

* [ ] RAG over MD + Confluence
* [ ] YAML generation with validation loop
* [ ] Failure diagnosis from logs
* [ ] Pattern mining across pipelines
* [ ] Backstage plugin integration
* [ ] Self-healing pipelines

---

## 🤝 Contributing

1. Add new templates to `/data/samples`
2. Update schemas if needed
3. Add tests for new capabilities
4. Submit PR

---

## 📌 Vision

> Transform data engineering from manual YAML assembly
> into **intent-driven, AI-assisted pipeline construction**
