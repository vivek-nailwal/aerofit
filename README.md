# 📊 Aerofit Customer Behavior & Product Analytics

## 🔎 Project Summary

This project performs an end-to-end Exploratory Data Analysis (EDA) on Aerofit treadmill customer data to identify behavioral patterns, key revenue drivers, and customer segments influencing product preference and usage intensity.

The analysis integrates **Probability & Statistical techniques**, correlation analysis, and visualization to derive actionable business insights that support data-driven decision-making.

---

## 🎯 Business Problem

Aerofit offers three treadmill models:

- KP281 (Entry-level)
- KP481 (Mid-range)
- KP781 (Premium)

The business objective is to:

- Identify key drivers influencing treadmill usage (Miles)
- Understand customer segments preferring premium models
- Apply probability-based reasoning to customer behavior
- Support revenue optimization and targeted marketing strategies

---

## 📂 Dataset Overview

The dataset consists of customer-level attributes including:

| Feature        | Description |
|---------------|-------------|
| Product       | Purchased treadmill model (KP281, KP481, KP781) |
| Age           | Customer age |
| Gender        | Male/Female |
| Education     | Years of education |
| MaritalStatus | Single / Partnered |
| Usage         | Average usage frequency per week |
| Fitness       | Self-rated fitness level |
| Income        | Annual income |
| Miles         | Average miles run per week |

---

## 🛠 Technical Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Probability & Statistics

---

## 📊 Analytical Approach

### 1️⃣ Data Cleaning & Validation
- Checked missing values
- Verified categorical consistency
- Validated numeric distributions

### 2️⃣ Descriptive Statistics
- Mean, Median, Standard Deviation
- Distribution analysis of Income, Age, Fitness, Usage
- Outlier detection

### 3️⃣ Probability Analysis
- Marginal probability of product purchase
- Conditional probability using crosstab normalization
- Percentage distribution across customer segments
- Segment likelihood interpretation

### 4️⃣ Bivariate Analysis
- Crosstab analysis with percentage normalization
- Segment-level product preference comparison

### 5️⃣ Correlation & Statistical Relationship Analysis
- Generated correlation matrix
- Built heatmap visualization
- Interpreted strength and direction of relationships
- Identified statistically strong drivers

---

## 🔥 Key Findings

- **Fitness (0.79) and Usage (0.76) are the strongest drivers of Miles.**
- Income shows moderate positive correlation with premium product adoption.
- Education and Income demonstrate moderate correlation (0.63).
- Age has negligible statistical impact on treadmill usage.
- High-fitness customers have a higher probability of premium product adoption.

---

## 💡 Strategic Recommendations

### 🎯 Segment-Based Targeting
- Promote KP781 to high-income, high-fitness customers.
- Position KP481 as a value-upgrade option for mid-income segments.

### 📈 Revenue Optimization
- Introduce premium service bundles (extended warranty, training programs).
- Offer EMI/financing options to increase accessibility of higher-end models.

### 🧠 Marketing Strategy
- Shift from age-based targeting to fitness-goal-based targeting.
- Highlight performance metrics and technical features for highly educated segments.

---

## 📈 Business Impact

This project demonstrates:

- Application of probability concepts in business analysis
- Identification of statistically significant behavioral drivers
- Data-driven segmentation strategy
- Translation of statistical insights into actionable business recommendations

---

## 🚀 Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Probability & Statistical Analysis
- Correlation & Driver Identification
- Customer Segmentation
- Data Visualization
- Business Insight Generation
- Strategic Thinking

---

## 📌 Future Enhancements

- Regression modeling to predict Miles
- Classification model for product prediction
- Customer clustering (K-Means)
- Dashboard development (Tableau / Power BI)
- Hypothesis testing for segment validation

---

## 👤 Author

**Vivek Nailwal**  
Aspiring Data Scientist  
Python | SQL | Tableau | Business Analytics  

---

⭐ If you found this project insightful, feel free to connect or provide feedback.
