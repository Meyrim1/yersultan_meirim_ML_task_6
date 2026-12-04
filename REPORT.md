# Task 6 report

Student ID: 3039
Variant: 3

## Part A — Who will leave?

1. Columns used, and every column left out with its reason: I used city, plan, contract, age, tenure_months, monthly_fee_tg, data_used_gb, support_calls_90d, late_payments_12m and outages_90d.
I excluded customer_id because it is only an identifier, days_since_last_login because the training export date introduces temporal data leakage, and churned because it is the target variable.
2. My estimate of precision at 10 %, and how I got it: Histogram Gradient Boosting achieved a mean precision@10% of 0.5896 in stratified 5-fold cross-validation on the development set.
On the independent 20% holdout set, precision@10% was 0.5667 (68 actual churners among the 120 highest-scored customers).
The estimate is more reliable because the holdout set was not used for model selection and preprocessing was fitted within the pipeline.
3. One limit of my model: One limitation is that customer behavior may change between June and September, which may reduce performance on future customers.

## Part B — Customer types, and records to check

1. What I did to the columns before clustering, and why:
2. How I chose the number of groups, and one line per group:
3. How I decided which records are suspicious:

## Part C — Support messages

1. My estimate of macro-F1, and how I got it:
2. The words my model relies on most for each topic, and what that told me:
