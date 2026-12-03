# Hybrid CNN-LSTM for DDoS Attack Detection in IoT Healthcare Networks

![Python](https://img.shields.io/badge/Python-3.x-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep%20Learning-orange)
![Research](https://img.shields.io/badge/Project-Research-purple)
![Domain](https://img.shields.io/badge/Domain-IoT%20Cybersecurity-green)

## Overview

DDoS (Distributed Denial-of-Service) attacks pose a significant security threat to Internet of Things (IoT) environments, particularly healthcare systems where network availability and reliable communication are essential.

This research project explores deep learning-based network intrusion detection using a Hybrid CNN-LSTM architecture and comparative evaluation of multiple deep learning models.

Two experimental studies are conducted using CIC-DDoS2019 and IoT Healthcare Security datasets. The experiments investigate multiclass attack-family classification and binary intrusion detection.

## Research Objectives

- Develop a hybrid CNN-LSTM model for network traffic classification.
- Detect malicious traffic in IoT and healthcare environments.
- Compare nine deep learning architectures.
- Investigate feature preprocessing and leakage-aware evaluation.
- Evaluate model performance using multiple classification metrics.
- Analyze model accuracy, generalization and computational efficiency.

## Experimental Studies

### Experiment 1: CIC-DDoS2019 Dataset

**Notebook:** `DL_PROJECT1_FINAL(6).ipynb`

This experiment investigates multiclass network traffic classification using the CIC-DDoS2019 dataset.

**Dataset preparation:**
- Combined network traffic records from multiple Parquet files.
- Removed duplicate records.
- Applied attack-family mapping.
- Removed rare classes with insufficient samples.
- Selected 65 numerical features.
- Applied signed logarithmic transformation and StandardScaler normalization.

**Classification categories:**

1. Benign
2. NTP
3. Reflection
4. SYN
5. TFTP
6. UDP Flood

**Dataset split:**

| Dataset | Samples |
|---|---:|
| Training | 27,037 |
| Validation | 3,863 |
| Testing | 7,726 |
| Total | 38,626 |

The split uses stratified sampling with 70% training, 10% validation and 20% testing.

### Experiment 2: IoT Healthcare Security Dataset

**Notebook:** `DL_Porject2_Final(6).ipynb`

This experiment focuses on binary intrusion detection in an IoT healthcare environment.

**Classification categories:**
- Benign traffic
- Attack traffic

**Dataset preparation:**
- Combined attack, environment and patient traffic records.
- Converted network attributes into numerical features.
- Removed identifier and session-related fields.
- Removed constant and potentially shortcut features.
- Retained 15 selected features.
- Applied log transformation and feature normalization.

**Dataset split:**

| Dataset | Samples |
|---|---:|
| Training | 113,215 |
| Validation | 18,870 |
| Testing | 56,609 |
| Total | 188,694 |

A chronological 60% / 10% / 30% split is applied separately to the source traffic groups.

The training and evaluation process is repeated using three random seeds (42, 43 and 44) to examine performance consistency.

## Deep Learning Architectures

Nine architectures are implemented and evaluated across the experiments:

| Architecture | Purpose |
|---|---|
| MLP | Fully connected feature learning |
| CNN | Local feature extraction |
| LSTM | Sequential pattern learning |
| GRU | Efficient recurrent learning |
| CNN-LSTM | Hybrid convolutional and recurrent learning |
| BiLSTM | Bidirectional sequence learning |
| Transformer | Attention-based feature learning |
| BERT-style | Transformer-based representation learning |
| Light-BERT | Lightweight transformer architecture |

## Proposed CNN-LSTM Architecture

The hybrid CNN-LSTM model combines two neural network components.

**1. Convolutional Neural Network (CNN)**

The CNN component extracts relevant local patterns from network traffic features through convolutional operations.

**2. Long Short-Term Memory (LSTM)**

The LSTM component learns dependencies across sequential representations and captures temporal relationships.

**3. Classification Layer**

The learned representations are passed to the classification layer to predict the corresponding traffic category.

**Conceptual workflow:**

Network Traffic → Data Preprocessing → CNN Feature Extraction → LSTM Learning → Classification → Prediction

## Experimental Results

The following results are taken from the saved notebook outputs.

### Experiment 1: CIC-DDoS2019

| Model | Accuracy | F1-score |
|---|---:|---:|
| MLP | 97.55% | 97.55% |
| CNN | 97.86% | 97.86% |
| LSTM | 96.69% | 96.68% |
| GRU | 95.83% | 95.81% |
| CNN-LSTM | 97.68% | 97.68% |
| BiLSTM | 97.17% | 97.16% |
| Transformer | 97.71% | 97.71% |
| BERT-style | 97.89% | 97.89% |
| Light-BERT | 97.76% | 97.76% |

The BERT-style architecture achieved the highest accuracy in this experiment, while CNN-LSTM achieved 97.68% accuracy.

### Experiment 2: IoT Healthcare Security

CNN-LSTM results averaged over three random seeds:

| Metric | CNN-LSTM |
|---|---:|
| Accuracy | 98.39% |
| Precision | 100.00% |
| Recall | 96.20% |
| F1-score | 98.06% |
| ROC-AUC | 99.75% |
| PR-AUC | 99.80% |

Comparative results:

| Model | Accuracy | F1-score |
|---|---:|---:|
| CNN | 98.79% | 98.55% |
| CNN-LSTM | 98.39% | 98.06% |
| MLP | 98.00% | 97.58% |
| LSTM | 95.05% | 94.24% |
| Light-BERT | 95.38% | 94.22% |
| Transformer | 95.08% | 93.85% |
| GRU | 94.08% | 93.21% |
| BERT-style | 94.06% | 92.48% |
| BiLSTM | 92.93% | 91.52% |

The standalone CNN achieved the highest accuracy in this experiment. CNN-LSTM also demonstrated strong classification performance with 100% mean precision.

## Evaluation Metrics

The experiments use the following evaluation metrics:

- Accuracy
- Precision
- Recall
- Weighted F1-score
- Macro F1-score
- ROC-AUC
- PR-AUC
- False Positive Rate (FPR)
- False Negative Rate (FNR)
- Confusion Matrix

Additional analysis includes training time, inference time, model parameter count and learning curves.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming | Python |
| Deep Learning | TensorFlow, Keras |
| Data Processing | Pandas, NumPy |
| Preprocessing | Scikit-learn |
| Visualization | Matplotlib, Seaborn |
| Dataset Format | Parquet |
| Development | Jupyter Notebook, Google Colab |

## Repository Structure

```text
Hybrid-CNN-LSTM-DDoS-Detection/
│
├── README.md
│
├── notebooks/
│   ├── DL_PROJECT1_FINAL(6).ipynb
│   └── DL_Porject2_Final(6).ipynb
│
├── datasets/
│   └── README.md
│
├── results/
│   ├── results_family.csv
│   ├── all_runs.csv
│   ├── metrics.png
│   ├── confusion_matrices.png
│   ├── learning_curves.png
│   └── roc_pr.png
│
├── requirements.txt
│
└── docs/
    └── research_summary.md
```

*The results directory contains suggested outputs to export from the notebooks. Add only files that you have actually generated.*

## Installation and Execution

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd Hybrid-CNN-LSTM-DDoS-Detection
```

### 2. Install dependencies

```bash
pip install tensorflow pandas numpy scikit-learn
pip install matplotlib seaborn pyarrow lightgbm
```

### 3. Download datasets

Obtain the CIC-DDoS2019 and IoT Healthcare Security datasets from their respective sources.

The datasets are not included in this repository.

### 4. Run experiments

Open the notebooks using Jupyter Notebook or Google Colab.

Execute the preprocessing, model training, evaluation and visualization sections in sequence.

## Key Contributions

- Implemented and evaluated nine deep learning architectures for network intrusion detection.
- Developed and evaluated a hybrid CNN-LSTM architecture.
- Conducted experiments using two different network security datasets.
- Investigated multiclass attack-family classification and binary healthcare intrusion detection.
- Applied feature selection and preprocessing techniques to reduce potential data leakage.
- Conducted multi-seed evaluation to examine the consistency of model performance.
- Compared predictive performance alongside computational efficiency.

## Future Scope

- Real-time network intrusion detection.
- Lightweight deep learning models for resource-constrained IoT devices.
- Detection of previously unseen attack patterns.
- Explainable AI for understanding model predictions.
- Integration with Software-Defined Networking for automated attack mitigation.

## Author

**Jyothika Gunta**

B.Tech – Computer Science and Engineering  
SRM University AP

GitHub: https://github.com/jyothikagunta

LinkedIn: https://linkedin.com/in/gunta-jyothika-587525291

---

This project explores deep learning approaches for strengthening intrusion detection in IoT healthcare environments through comparative experimentation and hybrid neural network architectures.
