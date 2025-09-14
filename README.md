# Phishing Website Detection Using AI-Based Classification Models

## Introduction
Phishing attacks trick users into believing fake websites are legitimate, leading to theft of personal information. This project applies machine learning techniques to classify websites as phishing or legitimate using real-world data.

**Objectives**
- Build a machine learning model to detect phishing websites.  
- Train and test models using a public phishing dataset.  
- Compare multiple classifiers to determine the most effective one.  

---

## Methodology
1. **Data Acquisition**: Collected a phishing dataset from Kaggle.  
2. **Preprocessing**: Cleaned data, verified labels, and split into training (80%) and testing (20%).  
3. **Model Selection**: Tested Naive Bayes, Logistic Regression, and Random Forest.  
4. **Evaluation**: Used accuracy, precision, recall, and F1 score.  
5. **Visualization**: Generated correlation heatmap and confusion matrices.  
6. **Simulation**: Created a fake phishing URL and tested real-time prediction.  

---

## Dataset
- **Source**: [Phishing Website Detection Dataset](https://www.kaggle.com/datasets/omkargowda/phishing-website-dataset?resource=download)  
- **Size**: 8955 rows × 31 columns  
- **Target**: `Result` (-1 = phishing, 1 = legitimate)  

---

## Models and Results
| Model               | Accuracy | Precision | Recall | Notes                          |
|----------------------|----------|-----------|--------|--------------------------------|
| Naive Bayes          | 88.8%    | 82.1%     | 95.1%  | High recall, more false positives |
| Logistic Regression  | 93.1%    | 93.2%     | 90.9%  | Balanced performance |
| Random Forest        | 93.4%    | 96.2%     | 95.5%  | Best overall performance |

---

## Evaluation Metrics
- **Accuracy**: Overall correctness of predictions.  
- **Precision**: Correct phishing predictions among those predicted phishing.  
- **Recall**: Correctly identified phishing among actual phishing.  
- **F1 Score**: Harmonic mean of precision and recall.  

---

## Ethical Considerations
- Ensure datasets are anonymized and secure.  
- Avoid bias by training on diverse data.  
- Models should support decision-making, not replace human judgment.  

---

## Key Learnings
- Random Forest achieved the best performance.  
- Logistic Regression offered strong balance and interpretability.  
- Naive Bayes was simple and fast but less precise.  
- Future improvements: ensemble models, deep learning, and explainability tools (e.g., SHAP, LIME).  

---
