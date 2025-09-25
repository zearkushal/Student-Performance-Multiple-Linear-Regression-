# Student Performance Prediction using Multiple Linear Regression

## 📌 Project Overview
This project demonstrates the use of **Multiple Linear Regression** to predict a student's **Performance Index** based on several academic and lifestyle factors. The dataset was already **perfectly clean**, so no preprocessing or missing value handling was required.

The project follows the complete machine learning workflow:  
- Exploratory Data Analysis (EDA)  
- Train/Test split  
- Model training using **Linear Regression**  
- Model evaluation with metrics such as **R², RMSE, and MAE**  
- Visualization of predicted vs actual performance  

---

## 📊 Dataset
You can download the dataset from Kaggle:  
[Student Performance — Multiple Linear Regression Dataset](https://www.kaggle.com/datasets/nikhil7280/student-performance-multiple-linear-regression?resource=download)  

The dataset includes the following features:

- **Hours Studied** (numeric)  
- **Previous Scores** (numeric)  
- **Extracurricular Activities** (binary: 0 = No, 1 = Yes)  
- **Sleep Hours** (numeric)  
- **Sample Question Papers Practiced** (numeric)  

**Target Variable**:  
- **Performance Index** (continuous numeric value)

Since the dataset was well-structured and clean, no preprocessing (scaling, encoding, missing value handling) was necessary.

---

## 🧠 Model
The model used is **Multiple Linear Regression** from `scikit-learn`.

- **Training Set Size:** 80% (8000 samples)  
- **Test Set Size:** 20% (2000 samples)  

---

## 📈 Results
The model performed exceptionally well:

- **Train R²:** 0.9886  
- **Test R²:** 0.9890  
- **Train RMSE:** 2.05  
- **Test RMSE:** 2.01  
- **Train MAE:** 1.62  
- **Test MAE:** 1.61  

These results indicate that the model generalizes very well and predictions are highly accurate.

---



## 🛠️ Technologies Used
- **Python 3**  
- **Pandas**  
- **NumPy**  
- **Matplotlib**  
- **Seaborn**  
- **scikit-learn**

---

