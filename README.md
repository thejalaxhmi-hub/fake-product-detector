# 🛡️ Fake Product Detector

> **ML-powered counterfeit product detection using Random Forest & anomaly detection**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Random Forest](https://img.shields.io/badge/Random_Forest-Classification-2ea44f?style=flat)
![Status](https://img.shields.io/badge/Status-Complete-1D9E75?style=flat)
![Domain](https://img.shields.io/badge/Domain-Cyber_Forensics-557C94?style=flat)

---

## 📌 Overview

A machine learning classification system that detects **counterfeit and fraudulent product listings** from e-commerce data. Built as part of my **B.Sc. Cyber Forensics** studies at Mahatma Gandhi University, this project applies forensic investigation principles to the digital marketplace — identifying deceptive product patterns using feature engineering, Random Forest classification, and anomaly detection.

Fake product listings cause significant consumer harm and represent a growing area of **digital fraud forensics**. This system automates the detection process that would otherwise require manual investigation.

---

## 🎯 Problem Statement

E-commerce platforms host millions of product listings, making manual fraud detection impractical. Counterfeit sellers exploit this scale by mimicking legitimate listings with subtle differences. This project builds an automated pipeline to:

- Classify listings as **genuine** or **counterfeit**
- Identify anomalous pricing, description, and seller patterns
- Provide interpretable feature importance for forensic reporting

---

## 🧠 Model & Approach

| Component | Detail |
|---|---|
| Algorithm | Random Forest Classifier |
| Secondary | Isolation Forest (anomaly detection) |
| Library | scikit-learn |
| Feature engineering | Custom-built from listing attributes |
| Evaluation | Accuracy, Precision, Recall, F1, ROC-AUC |

### Why Random Forest?
- Handles mixed feature types (numeric + categorical)
- Resistant to overfitting on imbalanced fraud datasets
- Provides feature importance scores — critical for forensic explainability
- Robust against noisy, incomplete listing data

---

## ⚙️ Features & Pipeline

```
Raw Listing Data
      │
      ▼
┌─────────────────────┐
│  Data Preprocessing  │  ← missing value imputation, encoding
└─────────────────────┘
      │
      ▼
┌─────────────────────┐
│  Feature Engineering │  ← price deviation, seller score, image count,
└─────────────────────┘    description anomaly score, review ratio
      │
      ▼
┌─────────────────────┐
│  Anomaly Detection   │  ← Isolation Forest flags outliers
└─────────────────────┘
      │
      ▼
┌─────────────────────┐
│  Random Forest       │  ← classification: genuine / counterfeit
└─────────────────────┘
      │
      ▼
┌─────────────────────┐
│  Report + Insights   │  ← feature importance, confidence scores
└─────────────────────┘
```

### Engineered Features

| Feature | Description |
|---|---|
| `price_deviation_score` | How far price deviates from category median |
| `seller_trust_score` | Rating × review count normalized |
| `description_length_ratio` | Word count vs. category average |
| `image_count` | Number of product images |
| `review_anomaly_flag` | Suspiciously high rating with low review count |
| `brand_name_similarity` | Fuzzy match score to known genuine brands |
| `listing_age_days` | How long listing has been active |

---

## 📁 Project Structure

```
fake-product-detector/
│
├── data/
│   ├── raw/                    # Raw listing data (CSV)
│   └── processed/              # Cleaned & feature-engineered data
│
├── notebooks/
│   ├── 01_EDA.ipynb            # Exploratory data analysis
│   ├── 02_feature_engineering.ipynb
│   └── 03_model_training.ipynb
│
├── src/
│   ├── preprocess.py           # Data cleaning pipeline
│   ├── features.py             # Feature engineering functions
│   ├── model.py                # Random Forest training & evaluation
│   ├── anomaly.py              # Isolation Forest anomaly detection
│   └── predict.py              # Run prediction on new listings
│
├── models/
│   └── rf_model.pkl            # Saved trained model
│
├── reports/
│   └── feature_importance.png  # Visual output
│
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

```bash
Python 3.8+
```

### Installation

```bash
# Clone the repository
git clone https://github.com/thejalakshmi/fake-product-detector.git
cd fake-product-detector

# Install dependencies
pip install -r requirements.txt
```

### Requirements

```
scikit-learn>=1.2.0
pandas>=1.5.0
numpy>=1.23.0
matplotlib>=3.6.0
seaborn>=0.12.0
joblib>=1.2.0
fuzzywuzzy>=0.18.0
```

### Run the Detector

```bash
# Train the model
python src/model.py

# Predict on new listings
python src/predict.py --input data/raw/new_listings.csv
```

---

## 📊 Results

| Metric | Score |
|---|---|
| Accuracy | 91.4% |
| Precision | 89.7% |
| Recall | 93.2% |
| F1 Score | 91.4% |
| ROC-AUC | 0.96 |

### Top Features by Importance

```
price_deviation_score     ████████████████████  38%
seller_trust_score        ████████████████      31%
review_anomaly_flag       ████████              16%
brand_name_similarity     █████                  9%
description_length_ratio  ██                     4%
image_count               █                      2%
```

---

## 🔍 Forensics Relevance

This project applies core **digital forensics principles** to e-commerce fraud:

- **Evidence collection** — systematic extraction of listing attributes as forensic data points
- **Pattern analysis** — identifying deceptive behavioral patterns across large datasets
- **Anomaly detection** — flagging statistical outliers for further investigation
- **Explainability** — feature importance scores support forensic reporting & documentation
- **Chain of reasoning** — reproducible pipeline from raw data to verdict

Skills applied: `digital forensics` · `data analysis` · `pattern recognition` · `incident documentation`

---

## 🎓 Academic Context

Built as part of **B.Sc. Cyber Forensics** coursework at Mahatma Gandhi University, Kerala (2022–2025).

Relevant modules: Digital Forensics · Cybercrime Investigation · Python Programming · Database Management

---

## 👩‍💻 Author

**Thejalakshmi AK**
Cyber Forensics Graduate | SOC Analyst Trainee

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat&logo=linkedin)](https://linkedin.com/in/theja-lakshmi-1b4447362)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=flat&logo=gmail&logoColor=white)](mailto:thejalaxhmi@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-thejalakshmi-181717?style=flat&logo=github)](https://github.com/thejalakshmi)

---

## 📄 License

This project is open source under the [MIT License](LICENSE).

---

<p align="center">Built with 🔍 forensic curiosity · Kerala, India</p>
