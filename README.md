# 💳 Credit Card Fraud Detection

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Machine Learning](https://img.shields.io/badge/ML-Classification-green)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![License](https://img.shields.io/badge/License-MIT-red)

## 📌 Project Overview

Real-time credit card fraud detection system using machine learning to identify fraudulent transactions. This project demonstrates end-to-end machine learning workflow including data analysis, feature engineering, model building, and evaluation with focus on handling highly imbalanced datasets.

## 🎯 Business Problem

Credit card fraud costs billions annually. Banks need automated systems to:
- Detect fraudulent transactions in real-time
- Minimize false positives (legitimate transactions flagged as fraud)
- Maximize fraud detection rate
- Reduce financial losses and improve customer trust

## 📊 Dataset

**Source:** [Kaggle - Credit Card Fraud Detection](https://www.kaggle.com/mlg-ulb/creditcardfraud)

- **284,807** transactions
- **492** fraudulent (0.172% - highly imbalanced)
- **30** features (PCA transformed for confidentiality)
- Time span: 2 days

## 🛠️ Tech Stack

- **Language:** Python 3.8+
- **Libraries:** Pandas, NumPy, Scikit-learn, XGBoost, LightGBM, TensorFlow
- **Visualization:** Matplotlib, Seaborn, Plotly
- **Tools:** Jupyter Notebook, Git

## 📁 Project Structure
```
credit-card-fraud-detection/
│
├── data/
│   ├── raw/                    # Original dataset
│   └── processed/              # Cleaned and feature-engineered data
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_eda_and_visualization.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_modeling.ipynb
│   └── 05_model_evaluation.ipynb
│
├── src/
│   └── __init__.py
│
├── models/                     # Trained models
│
├── reports/
│   ├── figures/               # Visualizations
│   └── results/               # Model performance reports
│
├── requirements.txt
├── README.md
└── .gitignore
```

## 🚀 Getting Started

### Prerequisites
```bash
Python 3.8 or higher
pip package manager
```

### Installation

1. Clone the repository
```bash
git clone https://github.com/RajKumaar123/credit-card-fraud-detection.git
cd credit-card-fraud-detection
```

2. Install dependencies
```bash
pip install -r requirements.txt
```

3. Download dataset from [Kaggle](https://www.kaggle.com/mlg-ulb/creditcardfraud) and place in `data/raw/`

## 📈 Methodology

1. **Data Exploration**
   - Understanding data distribution
   - Identifying patterns and anomalies

2. **Exploratory Data Analysis (EDA)**
   - Fraud vs Non-fraud comparison
   - Temporal analysis
   - Feature correlation

3. **Feature Engineering**
   - Transaction frequency features
   - Amount-based aggregations
   - Time-based features

4. **Handling Class Imbalance**
   - SMOTE (Synthetic Minority Over-sampling)
   - Random Under-sampling
   - Class weight adjustment

5. **Model Building**
   - Logistic Regression (Baseline)
   - Random Forest
   - XGBoost
   - LightGBM
   - Neural Networks

6. **Model Evaluation**
   - Precision-Recall AUC
   - F1 Score
   - Confusion Matrix
   - ROC-AUC Score
   - Cost-Benefit Analysis

## 📊 Results

_Will be updated as project progresses_

| Model | Precision | Recall | F1-Score | ROC-AUC |
|-------|-----------|--------|----------|---------|
| Logistic Regression | - | - | - | - |
| Random Forest | - | - | - | - |
| XGBoost | - | - | - | - |
| LightGBM | - | - | - | - |

## 💡 Key Insights

_Will be updated after analysis_

## 🔮 Future Enhancements

- [ ] Real-time prediction API using Flask/FastAPI
- [ ] Deep Learning models (LSTM for sequential patterns)
- [ ] Explainable AI using SHAP values
- [ ] Deployment on cloud (AWS/Azure)
- [ ] Dashboard for monitoring

## 👨‍💻 Author

**Raj Kumar**
- GitHub: [@RajKumaar123](https://github.com/RajKumaar123)
- LinkedIn: [Add your LinkedIn URL here]

## 📄 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- Dataset provided by [Machine Learning Group - ULB](https://www.kaggle.com/mlg-ulb/creditcardfraud)
- Inspired by real-world banking fraud detection systems