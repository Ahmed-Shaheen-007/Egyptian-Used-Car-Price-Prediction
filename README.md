# 🚗 Egyptian Used Car Price Prediction

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange)
![Random Forest](https://img.shields.io/badge/Random%20Forest-Best%20Model-success)

## 📌 Project Overview
This project aims to predict the prices of used cars in the Egyptian market using various Machine Learning regression algorithms. The project emphasizes **MLOps best practices**, ensuring robust data preprocessing, avoiding data leakage, and building scalable ML pipelines.

## 🚀 Key Technical Highlights
To make this model production-ready and statistically accurate, several advanced techniques were implemented:
- **Preventing Data Leakage:** Removed features like `model_average_price`, `model_min_price`, and `model_max_price` which artificially inflated model accuracy.
- **Logarithmic Transformation (`Log1p`):** Applied `np.log1p` on the highly skewed target variable (Price) to normalize its distribution, improving the performance of linear models.
- **Robust Preprocessing Pipelines:** Utilized `ColumnTransformer` and `Pipeline` to seamlessly handle numerical scaling (`StandardScaler`) and categorical encoding (`OneHotEncoder`).
- **Algorithm Comparison:** Evaluated multiple models including Linear Regression, Ridge, Lasso, Random Forest, and XGBoost to find the best fit.

## 📊 Dataset
The data is sourced from the **Egyptian Automotive Market** dataset on Kaggle. It contains details about car brands, models, manufacturing years, mileage, and prices.
- **Source:** [Kaggle Dataset Link](https://www.kaggle.com/datasets/shamsfathalla/egyptian-automotive-market-new-and-used-cars)

## 🤖 Models & Performance

After training and applying the inverse log transformation (`expm1`), the models were evaluated based on **R² Score**, **Mean Absolute Error (MAE)**, and **Mean Squared Error (MSE)**.

| Model | R² Score | MAE (EGP) | MSE |
| :--- | :---: | :---: | :---: |
| **Linear Regression** | 0.8596 | 165,170.85 | 361,143,697,581.80 |
| **Ridge Regression** | 0.8935 | 161,936.40 | 274,024,218,751.76 |
| **Lasso Regression** | 0.8103 | 279,359.41 | 488,025,603,213.15 |
| **Random Forest** | **0.9227** | **131,107.43** | **198,845,759,097.37** |
| **XGBoost** | 0.9114 | 152,850.27 | 227,929,548,649.51 |

> 🏆 **Conclusion:** **Random Forest** is the best performing model with the highest R² Score (92.27%) and the lowest Mean Absolute Error, effectively capturing the complex, non-linear relationships in the Egyptian used car market.

## 📈 Exploratory Data Analysis (EDA)

*(Data distributions and relationships before modeling)*

### 1. Price Distribution
![Price Distribution](download.png)

### 2. Mileage vs Price
![Mileage vs Price](download%20(1).png)

### 3. Log Price Transformation
![Log Price Transformation](download%20(2).png)

*(Note: Ensure the image file names in your GitHub repository exactly match the ones referenced above).*

## 🛠️ Tech Stack
- **Data Manipulation:** `Pandas`, `NumPy`
- **Data Visualization:** `Matplotlib`, `Seaborn`
- **Machine Learning:** `Scikit-learn`, `XGBoost`
- **Environment:** `Jupyter Notebook`

## ⚙️ How to Run Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/YourUsername/Car-Price-Prediction.git](https://github.com/YourUsername/Car-Price-Prediction.git)
