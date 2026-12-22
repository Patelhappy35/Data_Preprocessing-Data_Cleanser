# Data Cleanser – Data Preprocessing and Feature Engineering

## 🎯Project Overview

This project focuses on cleaning and preprocessing patient health data using Python. It handles missing values, detects outliers, applies different imputation techniques, and creates a final cleaned dataset.

The main goal is to improve data quality and prepare the dataset for further data analysis and machine learning.

## 🛠️Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 📂Dataset Information

The project uses a patient health records dataset containing the following attributes:

- Patient ID
- Age
- Gender
- Region
- BMI
- Blood Pressure
- Cholesterol
- Glucose
- Disease Risk

The dataset contains missing values and outliers that are handled during preprocessing.

## 📚Project Workflow

### Part A – Handling Missing Values

Different techniques are used to handle missing values:

1. Missing Value Summary Report
2. Simple Imputer using Median
3. Most Frequent Imputation
4. Missing Indicator with Random Sample Imputation
5. KNN Imputer
6. MICE Algorithm (Iterative Imputer)

A missing-value percentage chart is also created to understand missing data in each column.

### Part B – Handling Outliers

Different methods are used to detect and handle outliers:

1. Z-Score Method
2. IQR Method
3. Percentile Method
4. Winsorization Technique

Boxplots are used to visualize outliers and compare the data before and after Winsorization.

### Part C – Final Clean Dataset

After preprocessing:

- Missing values are handled.
- Outliers are treated using Winsorization.
- Before and after missing-value counts are compared.
- Final dataset information and summary statistics are displayed.
- The cleaned dataset is saved as a CSV file.

## 📊Visualizations

The project includes the following charts:

- Missing Values Percentage Chart
- Disease Risk Distribution Chart
- Outlier Detection Boxplot
- Before and After Winsorization Comparison

## 📌Key Findings

- **Most effective imputation**: **MICE** (and KNN) preserves inter-variable relationships across `bmi`, `glucose`, and `disease_risk` better than univariate median imputation, which shrinks variance.
- **Best outlier preservation**: **Winsorization** retains all 1,500 patient records for downstream ML training, whereas row-removal methods reduce sample size and can discard legitimate high-risk cases.
- **Usability impact**: The final dataset has zero missing values, bounded physiological ranges, and consistent data types ready for train/test splits and `scikit-learn` pipelines[cite: 5].


## 🎓Conclusion

This project demonstrates important data preprocessing techniques using Python. Different imputation methods and outlier detection techniques are applied to improve data quality. Winsorization helps reduce the effect of extreme values while retaining records. Finally, a cleaned dataset is generated for further analysis and machine learning applications.

## ⭐ If you find this project useful

Feel free to explore the dashboard and dataset.

**Made with Python 📊**

## 👩‍💻 Author

**Happy Patel**

Python | Excel | SQL | Power BI | Data Analytics

Data Preprocessing and Feature Engineering Project
