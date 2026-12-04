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

1. What I did to the columns before clustering, and why: Customer_id and account_number were excluded because they are identifiers. The five remaining features were standardized so that differences in units and scales would not affect clustering.


2. How I chose the number of groups, and one line per group:  K-means was tested with 2 to 8 clusters. Four clusters gave the highest silhouette score of 0.5454.

Segment 0: Budget customers with low spending and low usage (311 customers).

Segment 1: Heavy data users with an average of 40.10 GB per month (668 customers).

Segment 2: Roaming users with an average of 8.89 roaming days (405 customers).

Segment 3: Heavy voice users with an average of 895.44 call minutes (616 customers).

3. How I decided which records are suspicious: Gaussian Mixture and nearest neighbors were used to detect unusual records. Their percentile ranks were averaged, and the 40 customers with the highest combined scores were selected.

## Part C — Support messages

1. My estimate of macro-F1, and how I got it: TF-IDF with Logistic Regression achieved a macro-F1 of 0.7959 in stratified 5-fold cross-validation and 0.8020 on a separate 20% validation set.
2. The words my model relies on most for each topic, and what that told me: The most important words were identified using the model coefficients:

Account: profile, number, family, members, contract — related to account management.

Billing: payment, invoice, total, price, fee — related to payments and charges.

Device: router, sim, modem, damaged, overheats — related to device problems.

Network: signal, dropping, delayed, website, network — related to connection problems.
Most of these words match the actual topics, while common words such as "to", "my" and "was" are less informative. Reference codes were removed to avoid misleading predictions.
