<div align="center">

# Data Quality RAG

**Upload a dataset, clean it, explore it, train a model on it, and ask questions about it in plain language.**

[![Live demo](https://img.shields.io/badge/Live%20demo-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://dataqualityproject.streamlit.app/)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-local%20LLM-000000)

[Live demo](https://dataqualityproject.streamlit.app/) · [Demo video](https://drive.google.com/file/d/1XfPMpp-l4iARA2FLsFLykLxrSUOTCEgC/view?usp=sharing)

</div>

---

## Overview

A Streamlit app for the everyday data-quality work that comes before any analysis: finding missing values, duplicates and outliers, fixing column types, and checking the result. It then lets you compare a few classification models on the cleaned data and chat with the dataset through a local LLM (Ollama).

Team project, built in December 2024. See [Team](#team).

## Features

| Area | What you can do |
|---|---|
| **Dataset info** | Columns, types, missing percentage, unique values and memory usage |
| **Describe** | Descriptive statistics for numeric and categorical columns |
| **Missing values** | Fill with mean, median, mode or a chosen value, or drop rows |
| **Duplicates** | Find and remove duplicate rows |
| **Outliers** | IQR detection, then clip or drop |
| **Transform** | Rename, normalize and replace values, log and square-root transforms, one-hot encoding, group-by summaries |
| **Visualize** | Bar, pie, histogram, box, scatter, line, area and pair plots; correlation heatmaps |
| **Analysis** | Correlation analysis, feature importance and t-tests |
| **Predictions** | Random Forest, SVM and Logistic Regression with accuracy, F1, precision, recall, confusion matrix and ROC curves; predict on new rows |
| **Chat (RAG)** | Ask questions about the dataset in natural language; answers come from a local Ollama model (`llama3.2:1b` by default) |
| **Export** | Review every change you made and download the cleaned dataset |

## Screenshots

| Loading a dataset | Dataset info |
|---|---|
| ![Loading a dataset](Src/Loding.png) | ![Dataset info](Src/DatasetInfo.png) |
| **Describe dataset** | **Handling missing values** |
| ![Describe dataset](Src/DescribeDs.png) | ![Handling missing values](Src/HandlingM.png) |

## Run locally

Requires Python 3.11 or later. The chat page also needs [Ollama](https://ollama.com) running with a model pulled.

```bash
git clone https://github.com/Ahmed15109/Data-Quality-RAG.git
cd Data-Quality-RAG

python -m venv venv
# Windows: venv\Scripts\activate
# macOS / Linux: source venv/bin/activate

pip install -r requirements.txt

# Only for the chat page
ollama pull llama3.2:1b

streamlit run RAG.py
```

The app opens at `http://localhost:8501`. Upload a CSV or Excel file from the sidebar, then pick a task.

You can also open the repository in GitHub Codespaces or a VS Code dev container: `.devcontainer/` installs the requirements and starts the app.

## Project structure

```text
RAG.py                 Main app: sidebar navigation, dataset info, analysis, RAG chat
HandlingSection.py     Cleaning, transformation and visualization tools
PredictionManager.py   Model training, comparison, metrics and predictions
requirements.txt       Dependencies
.devcontainer/         Codespaces / dev container setup
Src/                   Screenshots
```

## Tech stack

Python · Streamlit · pandas · NumPy · scikit-learn · imbalanced-learn · SciPy · Matplotlib · seaborn · missingno · Ollama

## Team

- [Abdalrhman Saad](https://github.com/3bdalrhmanS3d): original repository, [3bdalrhmanS3d/DataQualityProject](https://github.com/3bdalrhmanS3d/DataQualityProject)
- Amna Abdelrazek
- [Ahmed Abdelmonem](https://github.com/Ahmed15109): dev container setup and this copy of the project
