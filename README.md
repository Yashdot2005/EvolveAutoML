# EvolveAutoML
### Agentic AI Framework for Autonomous ML Pipeline Generation and Optimization

**EvolveAutoML** is a proposed Agentic AI-powered framework designed to automate the end-to-end Machine Learning workflow. It aims to simplify the process of building, training, optimizing and evaluating machine learning models through a coordinated multi-agent architecture.

The goal is to make machine learning more accessible by reducing repetitive manual tasks and helping users generate optimized ML pipelines from their datasets.

---

## Project Overview

Building a machine learning model traditionally requires several manual steps, including dataset analysis, data cleaning, preprocessing, model selection, hyperparameter tuning and performance evaluation.

EvolveAutoML aims to automate these steps using specialized AI agents that collaborate to generate and optimize machine learning pipelines.

## Problem Statement

Traditional machine learning development requires significant technical knowledge and manual effort. Selecting appropriate algorithms, preprocessing datasets, tuning hyperparameters and evaluating models can be time-consuming.

EvolveAutoML proposes an intelligent, multi-agent framework to automate these processes and simplify machine learning pipeline development.

## Objectives

- Automate machine learning pipeline generation.
- Analyze datasets and identify data quality issues.
- Automate preprocessing and feature preparation.
- Select suitable machine learning algorithms.
- Optimize model performance through hyperparameter tuning.
- Evaluate models using appropriate performance metrics.
- Provide explainability and insights into model predictions.
- Maintain experiment history for comparison and reproducibility.

## Proposed Multi-Agent Architecture

The framework is designed around eight specialized agents.

| Agent | Responsibility |
|---|---|
| 1. Coordinator Agent | Manages workflow and coordinates agents. |
| 2. Dataset Analyst Agent | Analyzes dataset structure and characteristics. |
| 3. Data Quality Agent | Identifies missing values, duplicates and inconsistencies. |
| 4. Preprocessing Agent | Handles data cleaning and preprocessing. |
| 5. Model Selection Agent | Recommends suitable ML algorithms. |
| 6. Pipeline Builder Agent | Generates machine learning pipelines. |
| 7. Optimization Agent | Performs hyperparameter optimization. |
| 8. Evaluation & Explainability Agent | Evaluates models and generates explanations. |

A shared memory and experiment store will support coordination and preserve relevant workflow information. It is not a separate agent.

## Technology Stack

### Frontend
- React.js
- Vite
- Tailwind CSS
- Recharts
- React Flow

### Backend
- Python
- FastAPI
- Scikit-learn
- Pandas
- NumPy
- Optuna
- SHAP

### Database & Authentication
- Supabase Authentication
- PostgreSQL
- Supabase Storage

### Deployment & Version Control
- GitHub
- Cloudflare Pages – Frontend hosting
- Render – Backend hosting

### AI & Agent Architecture
- Custom multi-agent orchestration
- Offline similarity-based retrieval and memory
- Local-first processing without requiring paid external AI APIs

## Proposed Workflow

```text
Dataset Upload
      |
      v
Dataset Analysis
      |
      v
Data Quality Assessment
      |
      v
Data Preprocessing
      |
      v
Model Selection
      |
      v
Pipeline Generation
      |
      v
Hyperparameter Optimization
      |
      v
Model Evaluation
      |
      v
Explainability & Results
      |
      v
Save and Export
```

## Planned Features

- User registration and authentication.
- Dataset upload and management.
- Automated dataset analysis.
- Multi-agent execution and coordination.
- Automated ML pipeline generation.
- Model training and optimization.
- Model evaluation and explainability.
- Experiment history and comparison.
- Pipeline and model export.
- Public web access.

## Project Structure

The following is the intended modular project structure and may evolve during development.

```text
EvolveAutoML/
│
├── backend/
│   ├── app/
│   ├── api/
│   ├── agents/
│   ├── core/
│   ├── ml/
│   ├── memory/
│   ├── database/
│   ├── utils/
│   └── tests/
│
├── frontend/
│   ├── src/
│   └── public/
│
├── datasets/
├── experiments/
├── documentation/
├── .gitignore
└── README.md
```

## Deployment Plan

The intended deployment architecture uses free hosting services for an initial public demonstration.

| Component | Planned service |
|---|---|
| Frontend | Cloudflare Pages |
| Backend | Render |
| Database | Supabase PostgreSQL |
| Authentication | Supabase Auth |
| File Storage | Supabase Storage |
| Source Code | GitHub |

Free-tier resource limitations will be considered when designing dataset uploads and model-training workloads.

## Development Status

<escape>🚧</escape> **Currently in the initial development and research phase.**

The project architecture, technology choices and responsibilities are being planned. Features listed above represent the intended functionality and should not be considered completed until implemented and tested.

## Project Goals

EvolveAutoML aims to demonstrate how Agentic AI and Machine Learning can work together to simplify and automate the machine learning development lifecycle.

---

**Repository:** [Yashdot2005/EvolveAutoML](https://github.com/Yashdot2005/EvolveAutoML)

**Project:** EvolveAutoML – Agentic AI Framework for Autonomous ML Pipeline Generation and Optimization
