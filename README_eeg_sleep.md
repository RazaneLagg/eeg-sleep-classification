# 🧠 EEG Sleep Stage Classification

> End-to-end deep learning pipeline for classifying EEG brain signals into sleep stages using PyTorch.

![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat-square&logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0-EE4C2C?style=flat-square&logo=pytorch)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-Time%20Series-purple?style=flat-square)

---

## 📌 Overview

Sleep stage classification from EEG signals is a fundamental task in clinical neuroscience. This project implements a **complete ML pipeline** — from raw signal preprocessing to neural network training and evaluation — achieving **87% accuracy** on multi-class temporal classification.

---

## 🧪 Results

| Metric | Value |
|---|---|
| **Accuracy** | **87%** |
| Task | Multi-class classification |
| Input | EEG time-series signals |
| Architecture | Neural Network (PyTorch) |

---

## 🔧 Pipeline

```
1. Data Loading        →  Load raw EEG recordings
2. Preprocessing       →  Filtering, normalisation, windowing
3. Feature Engineering →  Temporal features, frequency-domain extraction
4. Model Training      →  Neural network with PyTorch
5. Evaluation          →  Accuracy, confusion matrix, learning curves
6. Iteration           →  Hyperparameter tuning based on diagnostics
```

---

## 📁 Project Structure

```
eeg-sleep-classification/
├── AirplaneCrashesTSA.ipynb   # Main notebook
├── README.md
└── requirements.txt
```

---

## ▶️ How to Run

```bash
git clone https://github.com/razanelagagna/eeg-sleep-classification
cd eeg-sleep-classification
pip install torch scikit-learn pandas numpy matplotlib
jupyter notebook
```

---

## 🔑 Key Findings

- Temporal feature engineering is critical for EEG signal classification
- Learning curve analysis revealed optimal early stopping point
- Confusion matrix showed strongest performance on deep sleep vs wake stages

---

## 👩‍💻 Author

**Razane Lagagna** — Individual project — ENSIA, 2024
