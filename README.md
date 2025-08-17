# 📊 Complete Statistics & Basics of Probability

Welcome to this repository! This is a **comprehensive guide** for mastering **Statistics and Probability** concepts for **Data Science, Data Analysis, and Machine Learning**. It contains theory, practical examples, and exercises in **Python**.

---

## 📂 Contents

1. [Descriptive Statistics](#descriptive-statistics)  
2. [Inferential Statistics](#inferential-statistics)  
3. [Probability](#probability)  
4. [Distributions](#distributions)  
5. [Hypothesis Testing](#hypothesis-testing)  
6. [Python Notebooks & Examples](#python-notebooks--examples)  

---

## 📌 Descriptive Statistics

- **Measures of Central Tendency:** Mean, Median, Mode  
- **Measures of Dispersion:** Variance, Standard Deviation, Range, IQR  
- Skewness & Kurtosis  
- Correlation & Covariance  

**Example in Python:**

```python
import numpy as np

data = [10, 15, 20, 25, 30]
mean = np.mean(data)
median = np.median(data)
variance = np.var(data)
std_dev = np.std(data)

print("Mean:", mean)
print("Median:", median)
print("Variance:", variance)
print("Standard Deviation:", std_dev)

📌 Inferential Statistics

Population vs Sample

Sampling Techniques: Random, Stratified, Systematic

Confidence Intervals

Point & Interval Estimates

📌 Probability

Basics of Probability: Single & Multiple Events

Conditional Probability & Bayes Theorem

Random Variables: Discrete & Continuous

Expected Value & Variance

# Probability of independent events
P_A = 0.3
P_B = 0.5
P_A_and_B = P_A * P_B
print("P(A and B):", P_A_and_B)

📌 Distributions

Discrete: Binomial, Poisson

Continuous: Normal, Uniform, Exponential

Probability Mass Function (PMF) & Probability Density Function (PDF)

📌 Hypothesis Testing

Null & Alternative Hypotheses

Significance Level (α) & p-value

Tests: Z-test, t-test, Chi-square

One-tailed vs Two-tailed tests

Example:

from scipy import stats

# One-sample t-test
sample = [5, 6, 7, 8, 9]
t_stat, p_val = stats.ttest_1samp(sample, popmean=6)
print("t-statistic:", t_stat)
print("p-value:", p_val)

📌 Python Notebooks & Examples

All topics are implemented in Jupyter Notebooks

Hands-on exercises for Data Analysis

Real-world datasets for practice

🎯 Recommended For

Beginners in Data Science / Data Analytics

Students preparing for Statistics & Probability

Anyone who wants a practical understanding of probability and statistics

🚀 How to Use

Clone the repository:

git clone https://github.com/yourusername/statistics-probability.git


Open Jupyter Notebook and explore the .ipynb files.

Follow step-by-step examples and exercises.

Practice with your own datasets.

📚 Resources

Khan Academy – Statistics & Probability

NumPy Documentation

SciPy Documentation

Statistics for Data Science – Towards Data Science
