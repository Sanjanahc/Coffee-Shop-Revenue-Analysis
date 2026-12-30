# ☕ Coffee Shop Daily Revenue Analysis

### An Exploratory Data Analysis and Revenue Prediction Project Using Python

## 📌 Project Overview

This project focuses on analysing coffee shop daily revenue to understand the factors associated with business performance.

Using Python, I explored customer behaviour, average order value, operating hours, marketing spend and other factors to identify patterns and generate useful business insights.

## 🎯 Project Objectives

- Analyse daily coffee shop revenue.
- Understand customer and business-related factors.
- Identify patterns using data visualisation.
- Explore relationships between numerical variables.
- Build a Linear Regression model to predict daily revenue.

## 📂 Dataset Information

The dataset contains 2,000 records and 7 columns.

| Column | Description |
|---|---|
| Number_of_Customers_Per_Day | Daily customer count |
| Average_Order_Value | Average value per order |
| Operating_Hours_Per_Day | Daily operating hours |
| Number_of_Employees | Number of employees |
| Marketing_Spend_Per_Day | Daily marketing expenses |
| Location_Foot_Traffic | Location foot traffic |
| Daily_Revenue | Total daily revenue |

## 🛠️ Tools and Technologies

- Python
- Pandas – Data manipulation
- NumPy – Numerical operations
- Matplotlib – Data visualisation
- Seaborn – Statistical visualisation
- Scikit-learn – Machine learning
- Jupyter Notebook – Development environment

## 🔍 Analysis Performed

**1. Data Cleaning**
- Checked missing values.
- Checked duplicate records.
- Identified outliers using the IQR method.

**2. Exploratory Data Analysis (EDA)**
- Analysed numerical variables.
- Explored data distributions.
- Created histograms and scatter plots.

**3. Correlation Analysis**
- Studied relationships between numerical variables and daily revenue.
- Identified customer count and average order value as the variables with the strongest positive correlations.

**4. Model Building**
- Used Linear Regression.
- Split the dataset into training and testing sets.
- Predicted daily revenue.

## 📊 Key Findings

- Number of customers showed a positive correlation with daily revenue (0.736).
- Average order value showed a positive correlation (0.536).
- Operating hours and number of employees showed almost no linear correlation with daily revenue.

## 🤖 Model Performance

The Linear Regression model achieved the following R² scores:

| Evaluation | R² Score |
|---|---:|
| Training | 0.893 |
| Testing | 0.886 |

## 📝 Conclusion

This project helped explore how Python can be used for business data analysis and revenue prediction.

The analysis highlighted the positive relationships between customer count, average order value and daily revenue.
