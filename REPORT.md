# Task 6 report

Student ID: 24072463
Variant: 3

## Part A — Who will leave?

1. I used city, plan, contract, age, tenure_months, monthly_fee_tg, data_used_gb, support_calls_90d, late_payments_12m, outages_90d. I excluded customer_id because it identifies the customer, churned because it is the target, and days_since_last_login because the training value can include activity after the June snapshot.
2. Precision at 10% was 0.533. I held out 20% with stratification, trained on the other 80%, then found 64 actual churners among the 120 highest validation scores.
3. The validation data comes from June, so the score may change if customer behavior differs in September.

## Part B — Customer types, and records to check

1. I excluded customer_id and account_number. I standardized the five spending and usage features so their units would not dominate the distances.
2. I compared K-means with 2 to 8 groups. Four groups gave the highest silhouette score of 0.545.
   - Segment 0 has low spending and low usage.
   - Segment 1 uses the most mobile data.
   - Segment 2 has the most roaming days and top-ups.
   - Segment 3 spends the most time on calls.
3. I used Isolation Forest on the standardized features and selected the 40 customers with the highest anomaly scores.

## Part C — Support messages

1. My estimate of macro-F1, and how I got it:
2. The words my model relies on most for each topic, and what that told me:
