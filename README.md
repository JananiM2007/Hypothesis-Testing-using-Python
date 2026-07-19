# Marketing A/B Testing & Hypothesis Testing using Python

## Project Overview

This project analyzes the effectiveness of a digital marketing campaign using **A/B Testing** and **Statistical Hypothesis Testing**. The objective is to determine whether displaying advertisements leads to a significantly higher customer conversion rate compared to displaying a Public Service Announcement (PSA).

The project includes data cleaning, exploratory data analysis (EDA), conversion rate analysis, statistical significance testing using a **Two-Proportion Z-Test**, and a business recommendation based on the analytical findings.

---

## Business Problem

Marketing teams often run A/B experiments to evaluate whether a new advertisement campaign improves customer conversions. However, an observed improvement may simply be due to random chance.

This project answers the following business questions:

- Does the advertisement campaign improve customer conversion rates?
- Is the improvement statistically significant?
- Should the company deploy the advertisement campaign to all users?
- What business insights can be derived from user behavior?

---

## Dataset Information

The dataset contains user interaction records collected during a marketing A/B experiment.

### Dataset Features

| Feature | Description |
|----------|-------------|
| user id | Unique identifier for each user |
| test group | Advertisement (ad) or Public Service Announcement (psa) |
| converted | Indicates whether the user purchased the product |
| total ads | Total number of advertisements viewed |
| most ads day | Day on which the user viewed the highest number of advertisements |
| most ads hour | Hour during which the user viewed the highest number of advertisements |

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Jupyter Notebook

---

## Project Workflow

```
Data Collection
        │
        ▼
Data Cleaning
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Conversion Rate Analysis
        │
        ▼
Hypothesis Testing
        │
        ▼
Business Recommendation
```

---

## Data Cleaning

The following preprocessing steps were performed before analysis:

- Removed unnecessary **Unnamed: 0** column
- Checked for duplicate records
- Verified unique user IDs
- Checked missing values
- Validated categorical values
- Examined data types
- Analyzed outliers in advertisement exposure

---

## Exploratory Data Analysis

The analysis included:

- User distribution across test groups
- Overall conversion rate
- Advertisement vs PSA conversion comparison
- Distribution of advertisements viewed
- Average advertisements viewed by converted and non-converted users
- Conversion rate by day
- Conversion rate by hour

---

## Statistical Hypothesis Testing

### Null Hypothesis (H₀)

There is **no significant difference** between the conversion rates of users who viewed advertisements and those who viewed the Public Service Announcement.

### Alternative Hypothesis (H₁)

There **is a significant difference** between the conversion rates of users who viewed advertisements and those who viewed the Public Service Announcement.

A **Two-Proportion Z-Test** was performed with a significance level of **0.05**.

---

# Results

### Dataset Summary

| Metric | Value |
|---------|-------|
| Total Users | 56,547 |
| Advertisement Group | 52,629 |
| PSA Group | 3,918 |
| Overall Conversion Rate | 5.03% |

### Conversion Analysis

| Group | Conversion Rate |
|---------|----------------|
| Advertisement | **5.18%** |
| PSA | **2.99%** |

**Conversion Lift:** **2.20%**

---

## Hypothesis Test Results

| Metric | Value |
|---------|-------|
| Z-statistic | **6.07** |
| P-value | **1.279 × 10⁻⁹** |
| Significance Level | **0.05** |

Since the p-value is significantly lower than 0.05, the null hypothesis was rejected.

The analysis confirms that the advertisement campaign significantly improved customer conversions.

---

## Key Insights

- Advertisement users converted significantly more than PSA users.
- Converted users viewed approximately **136 advertisements** on average compared to **66 advertisements** for non-converted users.
- Monday recorded the highest conversion rate.
- Customer engagement peaked during the afternoon (2 PM–5 PM).
- The advertisement campaign demonstrated a statistically significant positive impact on conversions.

---

## Business Recommendation

Based on the A/B testing results, the advertisement campaign is recommended for full-scale deployment.

Key recommendations include:

- Deploy the advertisement campaign to all users.
- Continue investing in advertisement-driven marketing strategies.
- Schedule advertisements primarily between **2 PM and 5 PM**.
- Increase campaign focus on **Mondays**, which showed the highest conversion rate.
- Continuously monitor campaign performance through periodic A/B testing.
- Optimize advertisement frequency to maximize conversions while preventing advertisement fatigue.

---

## Future Improvements

- Predict customer conversion using Machine Learning.
- Perform customer segmentation.
- Analyze campaign Return on Investment (ROI).
- Develop an interactive Streamlit dashboard.
- Compare multiple advertisement variants using multivariate testing.

---

## Conclusion

This project demonstrates how statistical hypothesis testing can be applied to evaluate the effectiveness of marketing campaigns. The analysis confirms that the advertisement campaign achieved a statistically significant improvement in customer conversions and provides data-driven recommendations for business decision-making.

---

## Author

**Janani M.**

Electronics and Communication Engineering

Python | Data Analytics | Machine Learning | Embedded Systems
