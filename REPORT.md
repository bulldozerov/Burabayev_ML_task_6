# Task 6 report

My student ID (s-ka): 24072463
Variant: 3

## Part A

1. Here i used city, plan, contract, age, tenure_months, monthly_fee_tg, data_used_gb, support_calls_90d, late_payments_12m, outages_90d
2. I left out customer_id because it's just an ID. Then i used churned as the answer the model had to learn, dropped days_since_last_login because it can include activity after the June snapshot
3. Then trained on 80% of the labeled data and checked the model on the other 20%. Both sets had about the same share of customers who left. Of the 120 customers with the highest scores, 64 left. That gives a precision at 10% of 0.533.
4. Lastly, i checked the model on June data. If customers behave differently in September, the precision may have changed

## Part B

1. I left out customer_id and account_number because both are IDs. I put the five spending and usage columns on the same scale, so that a column with biggest numbers would not count more just because of its units
2. I tried 2 to 8 groups with K-means. Four groups had the best silhouette score of 0.545
   - Segment 0 spent the least and used little data or call time
   - Segment 1 used the most mobile data, about 40 GB per month on average
   - Segment 2 had the most roaming days and topped up most often
   - Segment 3 spent the most time on calls, about 895 minutes per month on average
3. I used Isolation Forest to score how unusual each record was based on its spending and usage. I picked 40 highest scores to check

## Part C

1. In this part i removed the helpdesk reference, then trained a TF-IDF and logistic regression model. I left aside about 20% of each topic and got a macro-F1 of 0.821 on 320 messages
2. For account, profile and my profile were among the strongest clues. They fit messages about account settings
   - For billing, payment, month, and price fit questions about bills and charges
   - For device, router, SIM, and the router fit questions about equipment
   - For network, signal and keeps dropping fit complaints about a connection cutting out
   - Some common words, like to and the, also ranked high. Those words alone tell me very little about the topic
