# Customer_Behaviour

This project analyses customer behaviour using statistical and mathematical techniques in Python. It focuses on understanding customer spending patterns, identifying factors associated with customer churn, and comparing customer behaviour across different groups.

The analysis uses descriptive statistics, hypothesis testing, probability concepts, and the Central Limit Theorem to derive meaningful insights from customer data.

Dataset

File: customer_behavior.csv

Total Records: 5,000

Total Columns: 7

Dataset Columns

CustomerID

Gender

Region

PurchaseAmount

ProductCategory

Churn

CampaignGroup

Objectives

Calculate the average, median, and mode of customer spending.

Identify outliers in purchase amounts.

Analyse skewness and kurtosis in the spending distribution.

Compare spending patterns between male and female customers.

Examine the relationship between product category and customer churn.

Analyse spending differences across regions.

Compare the performance of two email campaigns.

Test whether purchase amounts follow a normal distribution.

Understand the Central Limit Theorem through sample means.

Calculate the 95% confidence interval for average customer spending.

Analysis and Methods

Descriptive Statistics: Calculated mean, median, and mode to understand customer spending patterns.

Outlier Detection: Applied the Interquartile Range (IQR) method to identify unusually high or low purchase amounts.

Skewness and Kurtosis: Examined the shape and distribution of purchase amounts.

Hypothesis Testing: Used an independent two-sample t-test to compare spending between male and female customers.

Chi-Square Test: Investigated the association between product category and customer churn.

One-Way ANOVA: Compared average purchase amounts across different regions.

Campaign Comparison: Used an independent two-sample t-test to compare average spending between Campaign A and Campaign B.

Normality Testing: Applied the Shapiro-Wilk test to examine whether purchase amounts follow a normal distribution.

Central Limit Theorem: Analysed the distribution of sample means using repeated random sampling.

Confidence Interval: Calculated the 95% confidence interval to estimate the population's average purchase amount.

Key Findings

The average purchase amount is approximately 1003.95.

The median purchase amount is approximately 998.08.

A total of 15 high-value outliers were identified using the IQR method.

Purchase amounts show slight positive skewness.

Male customers have a slightly higher average spending than female customers, with a statistically significant difference.

No significant relationship was found between product category and customer churn.

No statistically significant spending differences were found across regions.

Campaign A has a higher average purchase amount than Campaign B, but the difference is not statistically significant.

The Shapiro-Wilk test indicates that purchase amounts do not strictly follow a normal distribution.

The Central Limit Theorem demonstrates how sample means approach a normal distribution.

The 95% confidence interval for average purchase amount is approximately 990.38 to 1017.52.

Tools and Libraries

Python

Pandas

NumPy

SciPy

Matplotlib

Seaborn

Jupyter Notebook
