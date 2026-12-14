# Credit Card Transactions Analysis & Predictive Modeling

## 📌 Project Overview

This project focuses on analyzing historical credit card transaction data to uncover spending patterns, customer demographics, and merchant category trends. By leveraging machine learning models, the project aims to predict transaction behaviors, detect potential anomalies/fraud, and provide actionable business insights for financial institutions.

## 🎯 Objectives

* **Exploratory Data Analysis (EDA):** Understand transaction distributions across time, geography, age groups, and merchant categories.
* **Feature Engineering:** Create meaningful temporal, behavioral, and aggregated features to enhance model performance.
* **Predictive Modeling:** Train, evaluate, and tune classification/regression models to predict target transaction outcomes (e.g., fraud detection, high-value spending, or customer churn).
* **Business Recommendations:** Translate statistical findings into strategic actions for risk mitigation and targeted marketing.

## 🛠️ Tech Stack & Libraries

* **Language:** Python 3.x
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`, `plotly`
* **Machine Learning:** `scikit-learn`, `xgboost`, `lightgbm` (adjust based on specific models used)
* **Environment:** Jupyter Notebook / Google Colab

## 📂 Repository Structure

```text
├── data/                   # Dataset files (raw and processed)
├── notebooks/              # Jupyter notebooks for EDA and modeling
│   └── Credit_Card_Analysis.ipynb
├── src/                    # Modular Python scripts for preprocessing and training
├── reports/                # Generated figures and presentation slides
├── README.md               # Project documentation
└── requirements.txt        # List of dependencies
```

## 🚀 Getting Started

### Prerequisites

Ensure you have Python 3.8+ installed. Clone the repository and install the required dependencies:

```bash
git clone https://github.com/yourusername/credit-card-analysis.git
cd credit-card-analysis
pip install -r requirements.txt
```

### Usage

1. Place the dataset in the `data/` directory.
2. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```
3. Open the main analysis notebook and run all cells sequentially to reproduce the EDA, feature engineering, and model evaluation metrics.

## 📊 Key Findings & Results

* **Spending Patterns:** Peak transaction volumes occur during weekends and specific seasonal windows, with retail and groceries dominating overall frequency.
* **Demographic Insights:** Specific age brackets and geographic regions show distinct average transaction values.
* **Model Performance:** Tree-based ensemble models (e.g., Random Forest / XGBoost) outperformed baseline linear models, achieving strong ROC-AUC and F1-scores while effectively handling class imbalances.

## 🔮 Future Scope

* **Real-Time Scoring:** Deploy the trained model as a REST API using FastAPI or Flask for real-time transaction scoring.
* **Deep Learning:** Experiment with sequential models (LSTMs/Transformers) to capture complex temporal dependencies in user transaction histories.
* **Explainable AI (XAI):** Integrate SHAP or LIME values to provide transparent, per-transaction explanations for model predictions.

## 📄 License

This project is licensed under the MIT License - see the `LICENSE` file for details.