# Titanic Data Analysis and Visualization

## 📌 Project Overview

This project demonstrates a complete data analysis workflow using the Titanic dataset. It includes data cleaning, preprocessing, feature engineering, exploratory data analysis (EDA), encoding, scaling, and visualization. The project aims to extract meaningful insights from the dataset and prepare it for machine learning applications.

---

## 📂 Dataset

* **Dataset Name:** Titanic Dataset
* **Format:** CSV
* **Number of Records:** 891
* **Number of Features:** 12

### Features

* PassengerId
* Survived
* Pclass
* Name
* Sex
* Age
* SibSp
* Parch
* Ticket
* Fare
* Cabin
* Embarked

---

## 🚀 Project Workflow

### 1. Data Loading

* Loaded the dataset using Pandas.

### 2. Data Cleaning

* Checked missing values.
* Filled missing values in the **Age** column using the median.
* Filled missing values in the **Embarked** column using the mode.
* Removed the **Cabin** column because it contained a large number of missing values.

### 3. Data Manipulation

* Created a new feature called **FamilySize**.
* Performed grouping and aggregation for analysis.

### 4. Exploratory Data Analysis (EDA)

The following visualizations were created:

* Histogram
* Bar Chart
* Scatter Plot
* Correlation Heatmap

### 5. Feature Engineering

* Created new features for better analysis.
* Converted categorical data into numerical values using **Label Encoding**.

### 6. Feature Scaling

* Applied **StandardScaler** to numerical features such as Age and Fare.

---

## 📊 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## 📈 Key Insights

* Most passengers travelled in **Third Class**.
* Female passengers had a higher survival rate than male passengers.
* First-class passengers generally paid higher fares.
* The Cabin column contained a large number of missing values and was removed.
* Data preprocessing improved the dataset quality for further analysis and machine learning.

---

## ▶️ How to Run the Project

1. Clone this repository.
2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
3. Open the Jupyter Notebook.
4. Run all cells sequentially.
5. Review the visualizations and insights.

---

## 📁 Project Structure

```
Titanic-Data-Analysis/
│
├── Titanic_Analysis.ipynb
├── Titanic-Dataset.csv
├── README.md
├── Report.pdf
└── images/
```

---

## 📌 Future Improvements

* Build machine learning models for survival prediction.
* Compare multiple classification algorithms.
* Create an interactive dashboard using Streamlit or Power BI.

---

## 👩‍💻 Author

**Muskan Gill**
