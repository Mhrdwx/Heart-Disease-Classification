# ❤️ Heart Attack Prediction using Machine Learning

This project focuses on predicting heart attack risk using machine learning classification models.
The goal is to compare multiple algorithms and evaluate them from a **medical perspective**, with special emphasis on minimizing **False Negatives**.

---

## 📊 Dataset
- **Source:** `heart.csv`
- **Samples:** 303
- **Features:** 13 clinical and demographic attributes
- **Target:**  
  - `1` → High risk of heart attack  
  - `0` → Low risk / No heart attack

---

## ⚙️ Preprocessing
- All features were standardized using **StandardScaler**
- Reason: Models such as **KNN, Logistic Regression, and SVM** are sensitive to feature scale
- Train/Test split:
  - `test_size = 0.17`
  - `random_state = 4`

---

## 🤖 Models Implemented
The following classification models were trained and tuned:

- **K-Nearest Neighbors (KNN)**
  - Optimal `K` selected via accuracy comparison
- **Logistic Regression**
  - Hyperparameter tuning on regularization parameter `C`
- **Support Vector Machine (SVM)**
  - Kernel comparison: `linear`, `poly`, `rbf`

---

## 📈 Model Evaluation
Evaluation was performed using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

From a medical standpoint, **Recall for the heart attack class (1)** and **False Negatives** were considered the most critical metrics.

---

## 🩺 Medical-Oriented Comparison

### 🔴 False Negative Comparison
The following figure compares the number of False Negatives for each model.
Minimizing False Negatives is crucial, as failing to detect a high-risk patient can have severe consequences.

![False Negative Comparison](images/fn_comparison.png)

---

### 🟢 Recall for Heart Attack Class (1)
This chart highlights how effectively each model detects patients at high risk of heart attack.

![Recall Comparison](images/recall_attack_class.png)

---

### 🔵 Confusion Matrices
Confusion matrices provide a detailed view of correct and incorrect predictions for each model.

![Confusion Matrices](images/confusion_matrices.png)

---

## ✅ Final Conclusion
Logistic Regression and Support Vector Machine (SVM) achieved **similar and competitive performance** across all evaluation metrics.

Most importantly, after proper preprocessing and hyperparameter tuning, the final models achieved **zero False Negatives on the selected test set**, meaning that all high-risk patients were correctly identified.

This result highlights the effectiveness of the applied machine learning pipeline for medical risk prediction.
The final choice between models may depend on factors such as interpretability, computational cost, and real-world clinical deployment requirements.

---

## 🚀 Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

## 📌 Author
Machine Learning Project – Heart Attack Prediction
