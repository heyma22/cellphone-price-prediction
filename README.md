# Cellphone Price Range Prediction (PRCP-1009)

Machine learning project to predict a mobile phone's price range — Low, Medium, High, or Very High — from 20 specifications such as RAM, battery power, screen size, camera, and internal memory. Dataset: 2,000 phones.

This is Project 1 of my 5 DataMites Data Science projects.

## What I did

- Explored the data (EDA) — found RAM rises strongly with price class: ~785 MB (Low) → 1,679 MB (Medium) → 2,583 MB (High) → 3,449 MB (Very High)
- Preprocessed with a stratified 80/20 train-test split; scaling applied for Logistic Regression
- Compared 5 algorithms: Decision Tree, Random Forest, Logistic Regression, Gradient Boosting, XGBoost
- Applied GridSearchCV hyperparameter tuning and compared accuracy before vs after tuning
- Evaluated the best model with a confusion matrix, classification report, and feature importance

## Results

| Algorithm | Accuracy | Tuned Accuracy |
|---|---|---|
| **XGBoost** | **93.50%** 🏆 | 92.75% |
| Gradient Boosting | 91.25% | 93.25% |
| Logistic Regression | 91.75% | — |
| Random Forest | 88.00% | 88.50% |
| Decision Tree | 83.00% | 86.75% |

![Model comparison](images/model-comparison.png)
![Confusion matrix](images/confusion-matrix.png)
![Feature importance](images/feature-importance.png)

## Key learnings

- **RAM is the most important feature** for predicting phone price (importance 0.419), followed by battery power (0.122) and screen size.
- Tuning helped most models but slightly hurt XGBoost — default settings already generalized best.
- Errors were mostly between neighbouring price ranges, which is expected since specifications overlap.

## Notebook

- `PRCP-1009_Cellphone_Price_Prediction.ipynb` — full notebook with EDA, modelling, tuning, and evaluation
- Colab: https://colab.research.google.com/drive/19gupaEv2a9H4ETzVvMTofyaanef3N2Dp?usp=sharing

## Connect with me

- LinkedIn: https://www.linkedin.com/in/hemashree-m-605a40386
- GitHub: https://github.com/heyma22

---

*Building foundations in Python, SQL, Git/GitHub, and Machine Learning — one project at a time.*
