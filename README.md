# Multi-agent LLM-based Phishing Email Detection

A fully local, privacy-preserving phishing detection system that uses three specialist LLM agents (Text, URL, Metadata) combined with Dempster-Shafer fusion, confidence averaging, or a Judge Agent to classify emails and provide plain-English explanations.

## Table of Contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Repository Structure](#repository-structure)
- [Dataset](#dataset)
- [Usage](#usage)
  - [1. Judge Agent Pipeline](#1-judge-agent-pipeline)
  - [2. Threshold Evaluation](#2-threshold-evaluation)
  - [3. Other Aggregation Methods](#3-other-aggregation-methods)
  - [4. Full Evaluation](#4-full-evaluation)
- [Application Prototype](#application-prototype)
- [Key Results](#key-results)
- [Thesis](#thesis)
- [License](#license)
- [Acknowledgements](#acknowledgements)

## Overview

This project implements a multi-agent LLM-based phishing detection system that:

- **Analyses** an email through three independent specialist agents:
  - **Text Agent** – examines the email body for deception, urgency, impersonation, and social engineering.
  - **URL Agent** – inspects links for typosquatting, lookalike domains, and credential-harvesting paths.
  - **Metadata Agent** – analyses headers for display-name impersonation, domain spoofing, and Reply-To mismatches.
- **Combines** their outputs using one of three aggregation methods:
  1. **Judge Agent** – a fourth LLM reads the three specialist reports and makes the final decision.
  2. **Confidence Averaging** – averages the confidence scores.
  3. **Dempster-Shafer (DS) Fusion** – mathematically combines belief masses, handling uncertainty and conflict gracefully.
- **Provides** a plain-English explanation for each verdict, making the system transparent and user-friendly.

The system is:
- **Fully local** – no data leaves your machine.
- **Zero-shot** – no training data required.
- **Deployable on consumer hardware** – runs on a standard laptop.
- **Explainable** – provides understandable reasons for every decision.

## Requirements

The pipeline runs on local models served through [Ollama](https://ollama.com/). To execute the code without any changes, you need at least **Gemma2 9B**:

```bash
ollama pull gemma2:9b
```

Optionally, **Qwen3 8B** is also supported:

```bash
ollama pull qwen3:8b
```

## Repository Structure

```
code/
├── agents.py                   # Multi-agent architecture (Judge Agent method)
├── run_pipeline.py             # Main pipeline – runs the Judge Agent on the dataset
├── other_methods.py            # Generates Confidence Averaging and DS Fusion results
├── evaluate.py                 # Evaluates all methods and produces a metrics report
├── thresh.py                   # Threshold evaluation script
├── data/
│   ├── test_dataset_final.csv  # Balanced dataset (1500 legit + 1500 phishing)
│   └── emails_french_final.csv # 200 emails translated to French (100 legit + 100 phishing)
├── app/                        # GUI application prototype
│   └── main.py                 # Run the application
└── (other Python scripts)

memoire/
├── pfe_M2_phishing.pdf         # Full thesis document
└── presentation.pdf            # Defense presentation
```

## Dataset

The `test_dataset_final.csv` was built by combining 4 public corpora sourced from the [Phishing Email Dataset](https://www.kaggle.com/datasets/naserabdullahalam/phishing-email-dataset) on Kaggle:

| Source | Type | Count |
|---|---|---|
| SpamAssassin | Legitimate | 971 |
| Enron | Legitimate | 529 |
| Nazario | Phishing | 750 |
| Nigerian Fraud | Phishing | 750 |

**Total:** 3,000 emails (1,500 legitimate + 1,500 phishing)

`emails_french_final.csv` is a subset of 200 emails (100 legitimate + 100 phishing) translated to French for validation on non-English content.

## Usage

### 1. Judge Agent Pipeline

The Judge Agent uses a fourth LLM to read the three specialist reports and produce the final verdict.

**Set the model:** in `agents.py`, change the `MODEL_TO_LOAD` variable:
- `"A"` → Qwen3 8B
- `"B"` → Gemma2 9B (default)

You can add or change options depending on the models you have installed.

**Run:**

```bash
python3 run_pipeline.py
```

**Output:**
- `results/judge_{model_name}.csv` – detailed results for each email (true label, predicted label, each agent's verdict/confidence/reason, final explanation)
- `results/{model_name}_time.txt` – total execution time

### 2. Threshold Evaluation

`thresh.py` tests the performance of the Judge Agent results across multiple thresholds (0.5, 0.55, 0.6, 0.65).

Ensure the CSV file exists for the model you want to test (edit the variable `df` in the script), then run:

```bash
python3 thresh.py
```

The script outputs F1, Recall, and False Positive Rate for each threshold.

### 3. Other Aggregation Methods

`other_methods.py` takes the Judge Agent output and generates predictions for:
- **Confidence Averaging** – simple average of the three agent scores
- **DS Fusion** – Dempster-Shafer fusion with threshold 0.6

Ensure the judge CSV exists for that model, then run:

```bash
python3 other_methods.py <model_name>
```

Example:

```bash
python3 other_methods.py gemma2_9b
```

**Output:**

```
results/<model_name>/
├── judge_agent/
│   └── judge_<model_name>.csv
├── confidence_averaging/
│   └── confidence_averaging_<model_name>.csv
└── ds_fusion/
    └── ds_fusion_<model_name>.csv
```

### 4. Full Evaluation

`evaluate.py` computes metrics for all three methods and produces a unified report.

```bash
python3 evaluate.py <model_name>
```

Example:

```bash
python3 evaluate.py gemma2_9b
```

**Output:** `results/<model_name>/metrics_<model_name>.txt`, containing:
- Per-method detailed metrics (accuracy, precision, recall, F1, FPR, MCC, confusion matrix)
- Ablation study (removing each agent to measure its contribution)
- Pairwise McNemar's statistical tests
- Final comparison table sorted by F1

## Application Prototype

The `app/` folder contains a desktop application that simulates a real email platform, allowing users to:

- **Import and analyse emails** individually or in batch mode.
- **View detailed agent reports** – each specialist's verdict, confidence, and reason.
- **Inspect plain-English explanations** for every classification.
- **Trust legitimate emails** – re-enables links and active content after the user confirms safety.
- **Protective disarming** – all links and active elements are inert by default to prevent accidental clicks, requiring explicit user trust before being enabled.

**Validation on French-translated emails:** tested on the 200 French-translated emails (`emails_french_final.csv`), achieving **97.5% accuracy** with an average processing time of **15.33 seconds** per email on consumer hardware (Mac Mini M4).

**Run the application:**

```bash
python3 app/main.py
```

**Features:**
- Batch analysis with progress tracking
- Predicted and correct class badges (colour-coded)
- Expandable agent details for full traceability
- Dark/light theme support
- Manual email insertion
- Export results to CSV

## Key Results

Best-performing configuration: **DS Fusion + Gemma2 9B**

| Metric | Value |
|---|---|
| F1-Score | 97.16% |
| Recall | 95.73% |
| Precision | 98.63% |
| False Positive Rate | 1.33% |
| MCC | 0.9444 |

**French-translated emails:** 97.5% accuracy, 15.33s average processing time per email.

This demonstrates that a fully local, zero-shot, explainable phishing detector can achieve state-of-the-art performance on consumer hardware.

## Thesis

The full thesis document and defense presentation are available in the `memoire/` folder:

```
memoire/
├── pfe_M2_phishing.pdf       # Full thesis document
└── presentation.pdf          # Defense presentation
```

## License

This project is for research and educational purposes.

## Acknowledgements

This work was conducted in partnership with **Algérie Télécom** as part of a Master's thesis at **Université M'hamed Bougara de Boumerdès**, co-authored with **MERCHICHI Amistan-Rached**, under the academic supervision of **Mr. MESBAH Abdelhak** and external supervision of **Mr. Aouidat Hamza**.
