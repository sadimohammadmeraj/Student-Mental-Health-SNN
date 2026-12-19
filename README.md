# Student Mental Health Risk Prediction Using Spiking Neural Networks

**Research Project | Student Mental Health Classification | Neuromorphic Computing**

## Overview

This research investigates the application of **Spiking Neural Networks (SNNs)** for predicting student mental health conditions using questionnaire-based data.

The study evaluates two spike encoding techniques:

- Rate Coding
- Latency Coding

A custom Leaky Integrate-and-Fire (LIF) neuron model is implemented using PyTorch to investigate the performance of SNNs across three student mental health prediction tasks.

## Research Objectives

1. Develop an SNN-based framework for student mental health prediction.
2. Investigate Rate Coding and Latency Coding for categorical questionnaire data.
3. Evaluate model performance across three mental health-related target variables.
4. Compare the experimental SNN findings with previously published ANN research.

## Dataset

The original student mental health dataset is obtained from Kaggle.

- Original dataset: 2,050 records
- Input features: 48 categorical features
- Feature types:
  - Ordinal: 17
  - Binary: 11
  - Nominal: 20

### Prediction Targets

1. Mental health self-perception
2. Depression (feeling down or depressed)
3. Lack of interest in activities of daily living (ADLs)

Records with unreported target values are excluded from the corresponding prediction task.

## Data Preprocessing

The preprocessing pipeline includes:

- Removal of ID and target columns from input features.
- Target-specific filtering of unreported values.
- Ordinal encoding for ordinal features.
- Binary mapping for binary features.
- One-hot encoding for nominal features.
- Train-test splitting (80:20) using stratification.
- Feature normalization using training data.

## Proposed SNN Architecture

The proposed network consists of:

1. Input Layer
2. Fully Connected Layer
3. Leaky Integrate-and-Fire (LIF) Neuron Layer
4. Output Fully Connected Layer
5. Output LIF Neuron Layer

### Model Configuration

| Parameter | Configuration |
|---|---|
| Hidden neurons | 128 |
| Neuron model | LIF |
| Time steps | 20 |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Training epochs | 50 |
| Batch size | 32 |
| Loss function | Weighted Cross-Entropy |

## Experimental Results

The following results were obtained from the SNN experiments.

| Prediction Target | Encoding | Accuracy | Weighted F1 |
|---|---|---:|---:|
| Mental Health | Rate Coding | 34.89% | 35.20% |
| Mental Health | Latency Coding | 54.55% | 55.00% |
| Depression | Rate Coding | 58.06% | 58.11% |
| Depression | Latency Coding | 65.76% | 66.45% |
| ADLs | Rate Coding | 54.84% | 55.75% |
| ADLs | Latency Coding | 35.73% | 35.47% |

*Results are from the current experimental runs. Values are rounded.*

## Evaluation Metrics

The models are evaluated using:

- Accuracy
- Weighted Precision
- Weighted Recall
- Weighted F1-score
- Macro F1-score
- Classification Reports
- Confusion Matrices

## Technologies Used

- Python
- PyTorch
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Kaggle Notebooks
- Git and GitHub

## Repository Structure

```text
Student_Mental_Health/
│
├── student-mental-health-snn-research.ipynb
├── README.md
└── requirements.txt
```

Additional experimental figures, preprocessing scripts, and research documents will be added as the project develops.

## Research Reference

Base research paper:

*Mental Illness Risk Prediction in High School Students Using Artificial Neural Network.*

Acta Psychologica, 2025.

DOI: https://doi.org/10.1016/j.actpsy.2025.105324

## Important Note

This project is intended for academic research and experimental evaluation. Its predictions are not a substitute for professional mental health assessment or clinical diagnosis.

## Author

**Sadi Mohammad Meraj**

GitHub: https://github.com/sadimohammadmeraj

---

**Project:** Student Mental Health Risk Prediction Using Spiking Neural Networks
