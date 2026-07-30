# High-Recall and Interpretable ML for Heart Failure Survival Prediction

> **Academic Project** | University Coursework in Machine Learning

A clinical Machine Learning pipeline designed to estimate mortality risk in patients with heart failure using baseline clinical records. Developed as an academic project, this workflow focuses on rigorous data preprocessing, model selection, and explainability.

This project addresses two critical challenges in medical AI:
1. **Prioritizing Recall over Accuracy** to minimize life-threatening False Negatives.
2. **Ensuring Interpretability** so clinicians can understand and trust model predictions[cite: 3, 4].

---

## Key Clinical & Technical Insights

* **Data Leakage Mitigation:** Identified a severe negative correlation between the `time` (follow-up duration) feature and patient mortality[cite: 3, 4]. Dropped `time` to enforce strict baseline predictions (Day 0) without historical leakage[cite: 3, 4].
* **Preserving Critical Outliers:** Retained high-value statistical outliers (e.g., severe serum creatinine spikes)[cite: 3, 4]. In a medical context, extreme blood markers represent critical patient distress rather than data errors[cite: 3, 4].
* **Class Imbalance & Recall Optimization:** Handled target class imbalance (~68% survived vs. ~32% deceased) using `class_weight='balanced'`[cite: 3, 4].
* **Methodological Rigor:** Applied differentiated scaling (StandardScaler for Logistic Regression, raw values for Tree-based models)[cite: 3, 4] and evaluated performance via **Stratified 5-Fold Cross-Validation**[cite: 3, 4].
* **Explainable AI (XAI):** Extracted standardized logistic coefficients and implemented **SHAP (SHapley Additive exPlanations)** to uncover the magnitude and direction of individual risk drivers[cite: 3, 4].

---

## Model Performance Summary (Cross-Validation)

| Architecture | Evaluation Metric | Mean Score (5-Fold CV) |
| :--- | :--- | :--- |
| **Logistic Regression** | **Recall (Mortality Class)** | **64.84%** |
| **Random Forest** | **Recall (Mortality Class)** | **49.16%** |

> **Conclusion:** Logistic Regression outperformed Random Forest in capturing high-risk patients due to dataset size constraints and the underlying linearity of key biological signals (e.g., Serum Creatinine and Ejection Fraction).

---

## 📁 Repository Structure

```text
├── heart_failure_prediction.ipynb   # Full Jupyter Notebook implementation
├── presentation.pdf                 # Executive project slide deck
├── requirements.txt                 # Required Python packages
└── README.md                        # Project documentation
