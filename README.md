# Bank Marketing Analysis: What Drives Term Deposit Signups?

Live dashboard: https://public.tableau.com/app/profile/hanna.abraham/viz/BankMarketingWhatDrivesTermDepositSignups/Dashboard1?publish=yes 

<img width="1458" height="889" alt="Bank Marketing Analysis Dashboard" src="https://github.com/user-attachments/assets/d7f6fa02-e8b4-49c9-9f8e-b4ed619a46cb" />

## Overview
Analysis of 45,211 customer records from a Portuguese bank's phone marketing campaigns, focused on which customer groups subscribe to a term deposit. The overall signup rate is 11.7% (5,289 signups).

## Tools
- Excel: data cleaning, formulas, pivot tables
- Tableau Public: KPI cards, charts, dashboard

## Data
UCI Bank Marketing dataset, 17 columns, obtained via Kaggle.
Source: Moro, Cortez and Rita (2014), "A Data-Driven Approach to Predict the Success of Bank Telemarketing," *Decision Support Systems*.

## Method
1. Kept the original data untouched on a Raw data sheet and worked on a copy (Clean data).
2. Checked for duplicate rows (none found).
3. Kept "unknown" values as their own category in job, education, contact and poutcome instead of deleting rows.
4. Kept negative balances: they are valid overdrafts, not errors. Balance is in euros.
5. Created Age Group: Young Adult (18-39), Middle Age (40-64), Senior (65+).
6. Created Signed Up (1 = yes, 0 = no) from the `y` column with `=IF(y="yes",1,0)`. The average of this column for any group is that group's signup rate.
7. Built pivot tables of signup rate and customer count by job, age group, month, and previous campaign outcome.
8. Built the dashboard in Tableau from the cleaned data.

## Key findings
1. Customers who said yes to a previous campaign signed up at 64.7%, vs 11.7% overall.
2. Students (28.7%), retirees (22.8%) and seniors 65+ (42.1%) signed up the most. Blue-collar workers, the largest group (9,732 customers), signed up the least (7.3%).
3. March, September, October and December had the highest rates (over 40%), but each has under 800 customers, and those months also contain a higher share of past-success customers. May had the most calls and the lowest rate (6.7%).

## Recommendation
Prioritize past responders, students, retirees and seniors, and don't assume busy months mean better results.

## Limitations
- Seniors are only 810 customers, so that rate is less certain.
- The data shows patterns, not causes. For example, month and previous success are tangled together.
- One bank and one campaign, so results may not generalize.
- Signup rates for small groups (unknown job, low-volume months) can swing a lot.

## Files
- `bank data.xlsx`: Raw data, Clean data, and pivot tables

