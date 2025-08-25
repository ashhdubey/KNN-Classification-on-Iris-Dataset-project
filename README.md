# 🌸 KNN Classification on Iris Dataset

This project demonstrates **K-Nearest Neighbors (KNN)** classification using the famous **Iris dataset**.  
The goal is to classify flowers into two species (**Setosa** and **Versicolor**) based on their **sepal length** and **petal length**.

---

## 📌 Project Overview
- Dataset: **Iris dataset** (from `sklearn.datasets`)
- Selected Features:  
  - Sepal Length (cm)  
  - Petal Length (cm)  
- Selected Classes:  
  - Setosa (0)  
  - Versicolor (1)  
- Algorithm: **K-Nearest Neighbors (KNN)** with `k=5`

---

## ⚙️ Steps Implemented
1. **Import libraries** → NumPy, Pandas, Matplotlib, Scikit-learn  
2. **Load dataset** → Keep only 2 classes & 2 features for visualization  
3. **Train-Test Split & Scaling** → 70% training, 30% testing, features scaled  
4. **Train KNN Model** → `k=5`, uniform weights  
5. **Evaluation Metrics** → Accuracy, Precision, Recall, F1 Score  
6. **Confusion Matrix** → Visualize correct vs incorrect predictions  
7. **ROC Curve & AUC** → Evaluate classification performance  
8. **Scatter Plot** → Show original data distribution  
9. **Decision Boundary** → Visualize KNN classification regions

---

## 📊 Results
- **Accuracy**: 1.0  
- **Precision**: 1.0  
- **Recall**: 1.0  
- **F1 Score**: 1.0  
- **AUC**: 1.0  

✅ The model achieved **perfect classification** on the simplified dataset.

---

## 📷 Visualizations
- Confusion Matrix  
- ROC Curve  
- Scatter Plot of Features  
- Decision Boundary Plot  

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/KNN-Classification-Iris.git
   cd KNN-Classification-Iris
   ```
2. Open in **Google Colab** or Jupyter Notebook.  
3. Run all cells from top to bottom.  

---

## 🧠 What is KNN?
- KNN is a **supervised machine learning algorithm**.  
- It predicts the label of a new point based on the **majority class of its k nearest neighbors**.  
- Example: If most of your 5 closest friends are BCA students, chances are you are also BCA 😉.  

---

## 📌 Requirements
- Python 3.8+
- NumPy
- Pandas
- Matplotlib
- scikit-learn

Install them using:
```bash
pip install numpy pandas matplotlib scikit-learn
```

---

## ✨ Author
👤 **Ashish Dubey**  
📚 Project for learning **KNN Classification** using Python & Scikit-learn  
