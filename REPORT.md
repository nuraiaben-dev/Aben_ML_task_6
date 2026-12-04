# Task 6 report

Student ID: 2653
Variant: 1

## Part A — Who will leave?
1. **Columns used and left out:** I used city, plan, contract, age, tenure_months, monthly_fee_tg, data_used_gb, support_calls_90d, outages_90d, late_payments_12m. I did not use `customer_id` because it is just an ID. I also left out `days_since_last_login` because the train and test files have different export dates. This column causes a data leak and makes the model wrong.
2. **Precision estimate:** My estimate of Precision at 10% is **0.534**. I used Repeated Cross-Validation (5 parts, 3 times) on the train data. I checked the top 10% of customers with the highest scores. I can trust this number because 15 tests make the result stable.
3. **Limit of the model:** The model does not know about the future. For example, a competitor can make a cheap offer next month. Then more people will leave, but my model will not know it.

## Part B — Customer types, and records to check
1. **Clustering:** I used `StandardScaler` to make all features the same scale because KMeans needs it. I did not use `customer_id` and `account_number` because they are just IDs.
2. **Number of groups:** I chose `k=4` because it had the best silhouette score (0.5433). The groups are: Group 0 — high spend, many voice minutes; Group 1 — high spend, high data; Group 2 — low spend, low data; Group 3 — highest spend, many roaming days.
3. **Suspicious records:** First, I used `IsolationForest`. Then, I improved it by using `MinCovDet` (Mahalanobis distance) inside each segment. I selected the 40 customers with the highest distance. This is better because it finds anomalies compared to a customer's own group.

## Part C — Support messages
1. **Macro-F1 estimate:** My estimate of macro-F1 is **0.8289**. I got this number using 5-fold Cross-Validation. I removed the reference line (using a regex pattern) before training, so the model cannot cheat.
2. **Top words:** The model relies most on words like payment, fee, failed for billing; router, sim, modem for device; reach, website, calls cut for network; profile, app, number for account. This showed that the reference line was a big problem. When I removed it, the model started to learn real text.
