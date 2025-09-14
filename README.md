# Telecom Customer Churn Prediction

This project builds a **machine learning pipeline** to predict customer churn in telecom using **XGBoost, SHAP, SMOTE, and PeerChurn**.  
It balances **accuracy, fairness, and interpretability**, while giving **actionable insights** for retention strategies.

---

## Overview
- **Dataset:** Telco Churn (7,043 customers, 21 features)  
- **Goal:** Predict churn + explain results for business use  
- **Methods:**  
  - XGBoost (main model)  
  - SMOTE (class balancing)  
  - SHAP (explainability)  
  - PeerChurn (social influence feature)  

---

## Results
| Metric      | XGBoost | Logistic Regression | Decision Tree |
|-------------|---------|----------------------|---------------|
| Precision   | 0.8383  | 0.8252               | 0.7793        |
| Recall      | 0.8703  | 0.8525               | 0.7932        |
| F1-Score    | 0.8537  | 0.8385               | 0.7860        |
| ROC-AUC     | 0.9322  | 0.9213               | 0.7848        |
| Brier Score | 0.1048  | 0.1142               | 0.2152        |

1. XGBoost best performer  
2. SMOTE boosted recall  
3. SHAP explained feature impacts  

## Explainability (SHAP Results)

**Global Insights (Beeswarm Plot):**  
- Top churn drivers → Monthly Charges, Contract Type, Tenure.  
- Higher monthly charges and short tenure increase churn risk.

 **Local Insights (Force Plot):**  
- Explains individual customer churn risk.  
- Example: One customer predicted to churn mainly due to high charges + short contract.  

---

## Business Impact
- Discounts for high charges  
- Promote long-term contracts  
- Loyalty offers for short-tenure customers  
- PeerChurn → target groups at churn risk  

---

## Future Work
- Time-series models (RNN, LSTM)  
- Compare SHAP with LIME/Anchors  
- Apply to multiple providers  
- A/B test in CRM systems  

---

## Author
**Sai Suraj Durgumahanti** – Project  

## License & Usage
This project was developed as part of an MSc Dissertation and is intended **for academic purposes only**.  
You may view, reference, or adapt the code **with proper citation**, but commercial use is not permitted.  

