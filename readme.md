# 📧 Email Spam Detection with Machine Learning

## 📌 Project Overview

Spam emails are one of the most common forms of cyberattacks, often containing phishing links, scams, or unwanted advertisements. In this project, we build a **Machine Learning based Spam Email Detection System** that automatically classifies emails into:

* ✅ **Ham (Not Spam)**
* 🚫 **Spam (Unwanted/Phishing)**

This project demonstrates the **end-to-end pipeline** of a Data Science workflow from data preprocessing to model deployment  and is designed to be professional, stylish, and internship-ready.

---

## 🗂️ Dataset

* **Source:** `spam.csv`
* **Size:** \~5,000 email messages
* **Features:**

  * `label` → spam/ham
  * `message` → raw email text

---

## ⚙️ Workflow

### 1. Data Loading & Cleaning

* Load dataset, remove null values, normalize text (lowercase, punctuation & stopword removal).

### 2. Exploratory Data Analysis (EDA)

* 📊 Spam vs Ham distribution
* ✉️ Message length distribution
* 🔠 Most frequent words in spam/ham messages
* Stylish, professional graphs added

### 3. Feature Engineering

* Used **TF-IDF Vectorization** to convert raw text into numerical features.

### 4. Model Training & Comparison

* Algorithms trained:

  * Naive Bayes
  * Logistic Regression
  * Support Vector Machine (SVM)
  * Decision Tree
* 📈 Compared accuracies with a stylish bar chart.

### 5. Evaluation Metrics

* Confusion Matrix
* Classification Report
* ROC Curve & AUC Score

### 6. Prediction Demo

* Custom email prediction (Spam ✅ / Ham 🚫) with probability scores.

### 7. Save & Load Model

* Saved trained model & vectorizer using **Pickle**.
* Reloaded successfully & tested on new samples.

### 8. Project Summary

* Final summary table with steps, descriptions, and outcomes.
* Re-showed key graphs for report-ready look.

---

## 📊 Results

* **Best Model:** Naive Bayes
* **Accuracy:** \~97%
* **AUC Score:** \~0.99
* Robust performance on both training and unseen test data.

---

## 🚀 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/yourusername/email-spam-detection.git
   cd email-spam-detection
   ```

2. Install required packages:

   ```bash
   pip install -r requirements.txt
   ```

3. Run the Jupyter Notebook:

   ```bash
   jupyter notebook Email_Spam_Detection.ipynb
   ```

4. Try predictions:

   * Modify `sample_email` in prediction cell
   * Or use interactive input cell

---

## 📦 Deployment Ready

* Model & vectorizer saved as `.pkl` files
* Can be integrated into web apps (Flask, Django, Streamlit) or email filtering systems.

---

## 📝 Conclusion

* Built a **professional & stylish spam detection system** using ML.
* Demonstrated a complete **Data Science workflow**:
  Data → EDA → Features → Training → Evaluation → Deployment.
* System achieves **high accuracy & robust performance**, making it suitable for real-world applications.

---

## 👨‍💻 Author
**Zain ul Abideen**
---