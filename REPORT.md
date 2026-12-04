# Task 6 report

Student ID: 24072463
Variant: 3

## Part A — Who will leave?

1. I used city, plan, contract, age, tenure_months, monthly_fee_tg, data_used_gb, support_calls_90d, late_payments_12m, outages_90d. I excluded customer_id because it identifies the customer, churned because it is the target, and days_since_last_login because the training value can include activity after the June snapshot.
2. Precision at 10% was 0.533. I held out 20% with stratification, trained on the other 80%, then found 64 actual churners among the 120 highest validation scores.
3. The validation data comes from June, so the score may change if customer behavior differs in September.

## Part B — Customer types, and records to check

1. What I did to the columns before clustering, and why:
2. How I chose the number of groups, and one line per group:
3. How I decided which records are suspicious:

## Part C — Support messages

1. My estimate of macro-F1, and how I got it:
2. The words my model relies on most for each topic, and what that told me:
