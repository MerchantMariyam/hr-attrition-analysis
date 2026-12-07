# Employee Attrition Analysis

Why are employees leaving the company? I explored an HR dataset of 311 employees in Python and used statistical tests to find which factors are really linked to attrition.

## Problem
The company has an attrition rate of 33.4%, which means about 1 in 3 employees left. Each exit costs money in hiring and training. The goal was to find out what is linked to employees leaving and suggest what HR can do.

## Dataset
- [Human Resources Data Set](https://www.kaggle.com/datasets/rhuebner/human-resources-data-set) on Kaggle (`HRDataset_v14.csv`)
- 311 employees, 36 columns (salary, department, performance, engagement, recruitment source, etc.)

## What I did
1. **Cleaning:** dropped 22 columns not needed for the analysis (IDs, personal details), converted dates, and fixed extra spaces in department names.
2. **Feature engineering:** created a Tenure column (in years) from the hire and termination dates.
3. **EDA:** univariate and bivariate analysis with Matplotlib and Seaborn, comparing attrition rates across groups.
4. **Hypothesis testing:** tested 9 hypotheses with chi-square (categorical) and Mann-Whitney U (numerical) tests.

## Key findings
- **Recruitment source is the strongest factor (p ≈ 0.000001).** Only 16.1% of employee-referral hires left, compared with 61.2% of Google Search hires.
- **Department matters (p = 0.024).** Production has 39.7% attrition and makes up about 80% of all leavers.
- **About 60% of exits were preventable:** people left for another position, more money, being unhappy, a career change or working hours.
- **Salary, absences and performance** show small trends, but none of them is statistically significant.
- **People don't only leave early:** only 30% of leavers left in their first 2 years; the median tenure of leavers is 3.4 years.

![Attrition rate by recruitment source](attrition_by_source.png)

## Recommendations
- Focus retention efforts on the Production department.
- Hire more through employee referrals, and review hiring from Google Search, Diversity Job Fair and CareerBuilder.
- Use stay interviews, salary reviews and growth plans to reduce preventable exits.
- Pay attention to employees with 3 to 5 years of experience, not only new joiners.

## Limitations
- Only 311 employees from one company, and some groups are very small.
- The analysis shows relationships, not causes.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Google Colab

## Files
- `HR_Attrition_EDA.ipynb`: full analysis
- `HRDataset_v14.csv`: dataset
