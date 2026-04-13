# 🚗 Car Price Prediction Project

## 📌 Overview

This project aims to predict the resale value of used cars using Machine Learning techniques. It involves end-to-end data science workflow including data cleaning, exploratory data analysis (EDA), feature engineering, model building, and deployment using Flask.

---

## 🎯 Problem Statement

Estimating the correct resale price of a used car is challenging due to multiple influencing factors such as age, mileage, fuel type, and transmission. This project builds a predictive model to accurately estimate car prices and assist buyers, sellers, and dealers.

---

## 📂 Dataset

The dataset contains the following features:

* Car_Name
* Year
* Selling_Price (Target)
* Present_Price
* Kms_Driven
* Fuel_Type
* Seller_Type
* Transmission
* Owner

---

## 🧹 Data Cleaning

* Handled missing values using median and mode
* Removed duplicate records
* Standardized categorical values (e.g., Petrol, petrol → petrol)
* Treated outliers using IQR method

---

## 📊 Exploratory Data Analysis (EDA)

* Identified strong correlation between Present Price and Selling Price
* Observed depreciation effect with increasing car age
* Analyzed impact of fuel type, transmission, and ownership on price
* Visualized distributions and relationships using Matplotlib and Seaborn

---

## ⚙️ Feature Engineering

* Created new feature: **Car Age**
* Applied log transformation to handle skewed data
* Encoded categorical variables using One-Hot Encoding

---

## 🤖 Model Building

Models used:

* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor

---

## 🔧 Model Optimization

* Hyperparameter tuning using GridSearchCV
* Improved performance by handling outliers and feature engineering

---

## 📈 Model Performance

* Achieved improved R² score after optimization
* Reduced Mean Squared Error (MSE)

---

## 🌐 Deployment

* Built a Flask web application for real-time predictions
* User inputs car details via a web form
* Model predicts selling price instantly

---

## 🛠️ Technologies Used

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
* Flask

---

## 💡 Key Insights

* Present Price is the most important factor in predicting resale value
* Car value decreases with age and higher mileage
* Diesel and automatic cars tend to have higher resale value

---

## 🚀 Future Improvements

* Use advanced models like XGBoost
* Deploy using cloud platforms (Render, AWS)
* Improve UI with interactive dashboards


---

## 📌 Conclusion

This project demonstrates the complete data science lifecycle from raw data to deployment. It highlights the importance of data preprocessing, feature engineering, and model tuning in improving prediction accuracy.
