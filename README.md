# EvolveAutoML 🚀
### Agentic AI Framework for Autonomous ML Pipeline Generation and Optimization

<p align="center">
  <strong>From Raw Data to Optimized Machine Learning Pipelines — Autonomously.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-blue?logo=python" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?logo=react" alt="React"/>
  <img src="https://img.shields.io/badge/Scikit--learn-ML-F7931E?logo=scikitlearn" alt="Scikit-learn"/>
  <img src="https://img.shields.io/badge/Project-In%20Development-orange" alt="Development status"/>
  <img src="https://img.shields.io/badge/License-To%20Be%20Decided-lightgrey" alt="License"/>
</p>

<p align="center">
  <em>An intelligent, multi-agent AutoML platform designed to automate the end-to-end machine learning lifecycle.</em>
</p>

---

## 📌 Overview

Machine Learning development involves multiple interconnected stages: understanding datasets, identifying data quality issues, preprocessing, selecting algorithms, constructing pipelines, optimizing hyperparameters and evaluating model performance.

These activities often require substantial technical expertise, repetitive experimentation and manual intervention.

**EvolveAutoML** aims to address this complexity through an Agentic AI architecture consisting of eight specialized agents. Each agent is responsible for a specific stage of the machine learning lifecycle, while a central Coordinator Agent manages task execution and communication.

The framework is designed to transform raw datasets into optimized, evaluated and explainable machine learning pipelines with minimal manual intervention.

### Our Vision

Build a modular, intelligent and accessible AutoML framework that makes machine learning development more automated, systematic and reproducible.

---

## 🎯 Problem Statement

Traditional machine learning workflows present several challenges:

- **Manual Data Preparation:** Dataset cleaning and preprocessing require repetitive effort.
- **Algorithm Selection:** Identifying appropriate algorithms requires experimentation and domain knowledge.
- **Hyperparameter Tuning:** Finding optimal configurations can consume considerable computational resources.
- **Workflow Complexity:** Different ML stages require coordination between multiple tools and processes.
- **Limited Explainability:** Understanding why a model produces particular predictions can be difficult.
- **Experiment Management:** Comparing and reproducing previous experiments can become challenging.

### 💡 Proposed Solution

EvolveAutoML proposes a multi-agent framework in which specialized agents collaborate to automate these stages.

Instead of manually managing every step, users will be able to upload a dataset and initiate an intelligent workflow that analyzes the data, prepares it, selects suitable models, builds pipelines, optimizes performance and generates evaluation results.

---

## 🧠 Core Architecture – Eight Specialized Agents

The framework follows a modular multi-agent design.

| Agent | Primary Responsibility |
|---|---|
| 01. Coordinator Agent | Controls workflow execution, delegates tasks and coordinates agents. |
| 02. Dataset Analyst Agent | Examines dataset structure, feature types, distributions and characteristics. |
| 03. Data Quality Agent | Detects missing values, duplicates, inconsistencies and potential data issues. |
| 04. Preprocessing Agent | Determines and applies suitable data transformation and preprocessing operations. |
| 05. Model Selection Agent | Recommends appropriate machine learning algorithms based on dataset characteristics. |
| 06. Pipeline Builder Agent | Constructs reproducible preprocessing and model-training pipelines. |
| 07. Optimization Agent | Optimizes hyperparameters using Optuna and defined evaluation objectives. |
| 08. Evaluation & Explainability Agent | Evaluates model performance and generates explainability insights using SHAP. |

**Shared Memory & Experiment Store:** A common infrastructure layer will maintain workflow state, relevant historical information and experiment records. It supports agent coordination but is not a ninth agent.

### Agent Execution Flow

```mermaid
flowchart TD
    A[Dataset Upload] --> B[Coordinator Agent]
    B --> C[Dataset Analyst]
    C --> D[Data Quality Agent]
    D --> E[Preprocessing Agent]
    E --> F[Model Selection Agent]
    F --> G[Pipeline Builder Agent]
    G --> H[Optimization Agent]
    H --> I[Evaluation & Explainability Agent]
    I --> J[Results and Reports]
    J --> K[Save Experiment and Export]
    M[(Shared Memory & Experiment Store)] <--> B
    M <--> C
    M <--> D
    M <--> E
    M <--> F
    M <--> G
    M <--> H
    M <--> I
```

---

## ⚙️ Key Features

The following capabilities are planned for the framework.

### 1. Intelligent Dataset Analysis
- CSV dataset ingestion.
- Automatic identification of numerical and categorical features.
- Dataset statistics and distribution analysis.
- Initial assessment of dataset characteristics.

### 2. Automated Data Quality Assessment
- Missing-value detection.
- Duplicate-record identification.
- Data inconsistency detection.
- Recommendations for data cleaning.

### 3. Intelligent Preprocessing
- Missing-value imputation.
- Categorical feature encoding.
- Numerical feature scaling.
- Feature preparation.
- Train-test splitting.

### 4. Automated Model Selection
- Identification of suitable ML algorithms.
- Classification and regression workflow support.
- Model comparison using evaluation metrics.
- Reproducible pipeline generation.

### 5. Hyperparameter Optimization
- Optuna-based optimization.
- Configurable optimization objectives.
- Trial tracking and comparison.
- Best-configuration selection.

### 6. Model Evaluation & Explainability
- Accuracy, precision, recall and F1-score for classification.
- Suitable regression metrics such as MAE, MSE and R².
- Confusion matrix and classification reports.
- SHAP-based feature importance and explainability.

### 7. Experiment Management
- Experiment history.
- Model performance comparison.
- Dataset and pipeline metadata.
- Saved configurations and results.

### 8. User Workspace
- User registration and authentication.
- Dataset management.
- Agent execution monitoring.
- Interactive dashboards.
- Model and pipeline export.

---

## 🏗️ System Architecture

EvolveAutoML is planned as a modular full-stack application.

```mermaid
flowchart TB
    U[User]
    subgraph Frontend
      UI[React + Vite]
      DASH[Dashboard and Visualization]
    end

    subgraph Backend
      API[FastAPI REST API]
      ORCH[Agent Orchestrator]
      ML[Machine Learning Engine]
      OPT[Optimization Engine]
      EX[Explainability Engine]
    end

    subgraph DataLayer
      DB[(Supabase PostgreSQL)]
      AUTH[Supabase Auth]
      STORE[Supabase Storage]
      MEM[Shared Memory and Experiment Store]
    end

    U --> UI
    UI --> DASH
    DASH --> API
    API --> ORCH
    ORCH --> ML
    ORCH --> OPT
    ORCH --> EX
    API <--> AUTH
    API <--> DB
    API <--> STORE
    ORCH <--> MEM
    MEM <--> DB
```

### Architecture Principles

- **Modularity:** Each agent operates as an independently maintainable component.
- **Scalability:** Backend services are designed to support future expansion.
- **Reproducibility:** Experiments should retain their configurations and results.
- **Security:** Authentication and user-level data isolation are important design requirements.
- **Local-first AI:** Core ML and agent workflows are intended to run without depending on paid external AI APIs.

---

## 🛠️ Technology Stack

| Layer | Technologies | Purpose |
|---|---|---|
| Frontend | React.js, Vite | User interface |
| Styling | Tailwind CSS | Responsive UI |
| Visualization | Recharts, React Flow | Metrics and agent workflows |
| Backend | Python, FastAPI | API and application logic |
| Data Processing | Pandas, NumPy | Dataset analysis and processing |
| Machine Learning | Scikit-learn | Model training and pipelines |
| Optimization | Optuna | Hyperparameter tuning |
| Explainability | SHAP | Model interpretation |
| Authentication | Supabase Auth | User authentication |
| Database | PostgreSQL | Persistent application data |
| File Storage | Supabase Storage | Dataset and artifact storage |
| Version Control | Git, GitHub | Source code management |

---

## 🔄 End-to-End Workflow

```mermaid
flowchart TD
    A[User Registration / Login]
    B[Upload Dataset]
    C[Dataset Profiling]
    D[Data Quality Analysis]
    E[Preprocessing]
    F[Model Recommendation]
    G[Pipeline Generation]
    H[Model Training]
    I[Hyperparameter Optimization]
    J[Model Evaluation]
    K[Explainability]
    L[Save Results / Export]

    A --> B --> C --> D --> E --> F
    F --> G --> H --> I --> J --> K --> L
```

---

## 📂 Project Structure

Proposed repository organization:

```text
EvolveAutoML/
│
├── backend/
│   ├── app/
│   │   └── main.py
│   ├── api/
│   ├── agents/
│   │   ├── coordinator.py
│   │   ├── dataset_analyst.py
│   │   ├── data_quality.py
│   │   ├── preprocessing.py
│   │   ├── model_selection.py
│   │   ├── pipeline_builder.py
│   │   ├── optimization.py
│   │   └── evaluation.py
│   ├── core/
│   ├── ml/
│   ├── memory/
│   ├── database/
│   ├── utils/
│   └── tests/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── layouts/
│       ├── services/
│       ├── hooks/
│       └── assets/
│
├── datasets/
├── experiments/
├── documentation/
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

> The following setup describes the intended development environment. Full application functionality will become available as the corresponding modules are implemented.

### Prerequisites

- Python 3.12
- Node.js and npm
- Git
- Visual Studio Code (recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/Yashdot2005/EvolveAutoML.git
cd EvolveAutoML
```

### 2. Set Up the Backend

```bash
py -3.12 -m venv .venv
```

Activate the environment on Windows Git Bash:

```bash
source .venv/Scripts/activate
```

Install backend dependencies once `backend/requirements.txt` is configured:

```bash
pip install -r backend/requirements.txt
```

Start the development server:

```bash
python -m uvicorn backend.app.main:app --reload
```

Backend API documentation:

```text
http://127.0.0.1:8000/docs
```

### 3. Set Up the Frontend

```bash
cd frontend
npm install
npm run dev
```

### 4. Environment Configuration

Create environment configuration files for the backend and frontend as required.

Do not commit API keys, database passwords, JWT secrets or other credentials to GitHub.

---

## ☁️ Deployment Strategy

The target is a publicly accessible web application.

| Service | Responsibility |
|---|---|
| Cloudflare Pages | Frontend hosting |
| Render | FastAPI backend hosting |
| Supabase | PostgreSQL database, authentication and storage |
| GitHub | Source code and deployment integration |

The initial deployment will target free-tier infrastructure. Resource constraints, backend sleep behaviour, persistent storage and ML workload limits must be considered before production use.

---

## 📈 Development Roadmap

- [x] Initial repository creation
- [x] Initial backend project structure
- [ ] Finalize technology stack and system architecture
- [ ] Complete frontend structure
- [ ] Implement FastAPI backend foundation
- [ ] Integrate Supabase authentication and database
- [ ] Implement eight specialized agents
- [ ] Develop dataset analysis and preprocessing
- [ ] Implement automated model selection
- [ ] Develop pipeline generation
- [ ] Integrate Optuna optimization
- [ ] Implement model evaluation and SHAP explainability
- [ ] Build experiment history and export functionality
- [ ] Integrate frontend and backend
- [ ] Perform functional and security testing
- [ ] Deploy public demonstration

*Roadmap status should be updated as actual development progresses.*

---

## 🔐 Security & Responsible Development

The public application is intended to follow these principles:

- Secure authentication and authorization.
- User-level access controls for stored data.
- Server-side validation of uploaded files.
- Dataset upload size and format restrictions.
- Environment-based configuration for secrets.
- Isolation of user experiments and datasets.
- Controlled execution of ML workloads.

---

## 🔮 Future Scope

Potential future enhancements include:

- Support for additional dataset formats.
- Automated feature engineering.
- Advanced feature selection.
- More ML algorithms and model families.
- Distributed model training.
- Advanced experiment tracking.
- Improved agent memory and adaptive orchestration.
- Automated model deployment.
- More advanced model monitoring.

---

## 👥 Team

**Project Team:** EvolveAutoML Development Team

The project is being developed collaboratively, with responsibilities across backend development, frontend development, machine learning, research and system architecture.

---

## 📜 License

License selection and terms will be finalized before public release.

---

<p align="center">
  <strong>EvolveAutoML</strong><br/>
  Making Machine Learning Pipeline Development More Autonomous.
</p>

<p align="center">
  Built with Python, Machine Learning and Agentic AI.
</p>
