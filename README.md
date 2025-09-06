# 📧 Email Classification with Machine Learning

This project demonstrates how to classify emails using word count features and compare the performance of multiple machine learning models. It includes model training, evaluation, and a visual confusion matrix to assess prediction accuracy.

---

## 🧠 Models Used

- **Multinomial Naive Bayes**
- **Logistic Regression**
- **Support Vector Machine (Linear SVC)**
- **Random Forest Classifier**

---

## 📁 Dataset

The dataset (`emails.csv`) contains:
- **Email identifier** (ignored during modeling)
- **Word count features** (used as predictors)
- **Target label** (e.g., spam or ham)

- 🚀 How to Run
1. Train and Evaluate Models
Run the script to:

Load and split the dataset

Train four classifiers

Print accuracy, confusion matrix, and classification report

2. Visualize Confusion Matrix
Generate a heatmap for Naive Bayes predictions:

Update the file path in the script to match your local setup:
```python
df = pd.read_csv(r"D:/vscode/weather_dashboard_project/emails.csv")
