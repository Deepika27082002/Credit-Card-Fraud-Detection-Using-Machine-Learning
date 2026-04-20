# 💳 Credit Card Fraud Detection (Anomaly Detection)

🔗 **GitHub Repository:**
https://github.com/Deepika27082002/Credit-Card-Fraud-Detection-Using-Machine-Learning

---

## 📌 Overview

This project focuses on detecting fraudulent credit card transactions using **unsupervised anomaly detection techniques** on highly imbalanced financial data.

The goal is to **minimize false negatives** (missed frauds), which is critical in real-world financial systems.

---

## 🚀 Tech Stack

* **Programming:** Python
* **ML Libraries:** Scikit-learn
* **Models Used:**

  * Isolation Forest
  * One-Class SVM
  * Local Outlier Factor
* **Deployment:** FastAPI, AWS EC2

---

## 📊 Problem Statement

Credit card fraud detection datasets are highly imbalanced, where fraudulent transactions represent a very small fraction of total transactions.

Traditional models struggle in such cases, so this project uses **anomaly detection techniques** to identify rare fraudulent patterns.

---

## 🧠 Approach

### 1. Data Preprocessing

* Feature scaling using StandardScaler
* Handling class imbalance
* Train-test split

### 2. Model Building

Implemented multiple anomaly detection algorithms:

* Isolation Forest
* One-Class SVM
* Local Outlier Factor

### 3. Optimization

* Hyperparameter tuning
* Threshold adjustment
* Focus on maximizing **recall**

---

## 📈 Results

* ✅ **Recall:** 84%
* ✅ **Frauds Detected:** 119 transactions
* 🎯 Optimized for **high recall** to reduce false negatives

---

## ⚙️ Deployment

* Built REST API using **FastAPI**
* Deployed on **AWS EC2**
* Supports real-time fraud prediction

---

## 📂 Project Structure

```
├── data/                # Dataset (not included)
├── models/              # Saved models
├── app/                 # FastAPI app
├── notebooks/           # Experiments & EDA
├── requirements.txt
├── README.md
```

---

## ⚠️ Dataset

Dataset is not included due to size limits.

👉 Download from:
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

---

## ▶️ How to Run

### 1. Clone repo

```
git clone https://github.com/Deepika27082002/Credit-Card-Fraud-Detection-Using-Machine-Learning.git
cd Credit-Card-Fraud-Detection-Using-Machine-Learning
```

### 2. Install dependencies

```
pip install -r requirements.txt
```

### 3. Run FastAPI server

```
uvicorn app.main:app --reload
```

### 4. Open API docs

```
http://127.0.0.1:8000/docs
```

---

## 💡 Key Learnings

* Handling **imbalanced datasets**
* Using **unsupervised ML for anomaly detection**
* Building APIs with **FastAPI**
* Deploying ML models on **AWS EC2**

---

## 📬 Contact

Feel free to reach out for questions, suggestions, or collaboration!
