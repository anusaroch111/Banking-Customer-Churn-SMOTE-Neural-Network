# Learning Personalised Rules in Churn Prediction Task for Banking Sector

MSc Thesis Project — Data Science, AI, and Digital Business  
**Author:** Anu Saroch  
**Supervisor:** Dr. Muhammad Tanvir Afzal  
**Institution:** Gisma University of Applied Sciences  
**Year:** Summer 2026  

## Overview

This research addresses a critical limitation in the benchmark Neural Network model proposed by Bhattacharjee et al. (2026) — the severely low Recall of 41.28% — which indicated that most actual churning customers were not being accurately identified.

This study evaluates data-level resampling techniques (SMOTE, BorderlineSMOTE, ADASYN) as alternatives to the benchmark's model-level weighted cross entropy approach, and proposes SMOTE as the most effective method for banking customer churn prediction.

## Key Results

| Metric | Benchmark (WCE) | SMOTE (Proposed) |
|---|---|---|
| Accuracy | 86.60% | 84.25% |
| Precision | 85.28% | 59.42% |
| Recall | 41.28% | **62.60%** |
| F1 Score | 55.63% | **60.97%** |
| ROC AUC | 86.57% | 85.50% |

The proposed SMOTE-based Neural Network improved Recall by 21.32 percentage points and F1 Score by 5.34 percentage points over the benchmark.

## Dataset

Bank Customer Churn Dataset from Kaggle — 10,000 customer records with 12 features.

## Technologies Used

- Python 3
- TensorFlow / Keras (Neural Network)
- Scikit-learn (preprocessing, evaluation)
- Imbalanced-learn (SMOTE, BorderlineSMOTE, ADASYN)
- Pandas, NumPy (data manipulation)
- Matplotlib, Seaborn (visualization)

## How to Use

1. Open `Thesis_Complete_Final.ipynb` in Google Colab or Jupyter Notebook
2. Run all cells from top to bottom
3. Results will be displayed at the end

## License

MIT License
