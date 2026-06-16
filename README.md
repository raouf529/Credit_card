# Account Standing — Dataset README

Dataset: `CC GENERAL.csv`

Short description
- This dataset contains anonymized customer credit-card activity and account standing metrics used for customer segmentation and clustering (K-means).
- data tooken from (kaggle)[https://www.kaggle.com/datasets/youssefelbadry10/cc-general]
- Before clustering, drop `CUST_ID` (unique identifier) so it does not influence clustering.

Dataset fields

Account Standing
- `CUST_ID` — unique customer identifier (drop before clustering)
- `BALANCE` — current balance on the account
- `BALANCE_FREQUENCY` — how regularly the balance is updated (0 to 1, where 1 = frequently updated)
- `CREDIT_LIMIT` — the customer's credit limit
- `TENURE` — number of months the customer has been with the bank

Purchases
- `PURCHASES` — total purchase amount
- `ONEOFF_PURCHASES` — total amount spent in single one-time purchases
- `INSTALLMENTS_PURCHASES` — total amount spent via installment plans
- `PURCHASES_FREQUENCY` — how often purchases are made (0 to 1)
- `ONEOFF_PURCHASES_FREQUENCY` — how often one-off purchases are made (0 to 1)
- `PURCHASES_INSTALLMENTS_FREQUENCY` — how often installment purchases are made (0 to 1)
- `PURCHASES_TRX` — number of purchase transactions

Cash Advances
- `CASH_ADVANCE` — total cash taken as advance (borrowing against credit)
- `CASH_ADVANCE_FREQUENCY` — how often cash advances are taken (0 to 1)
- `CASH_ADVANCE_TRX` — number of cash advance transactions

Payments
- `PAYMENTS` — total amount paid by the customer
- `MINIMUM_PAYMENTS` — total minimum payments made (313 missing values observed)
- `PRC_FULL_PAYMENT` — percentage of months the customer paid the full balance (0 to 1)

Notes & recommended preprocessing
- `CUST_ID` should be removed prior to clustering.
- `MINIMUM_PAYMENTS` contains missing values (~313 rows). In the analysis these were filled with `0` and a missing flag column was created (`MINIMUM_PAYMENTS_missing`) because missingness appeared non-random (many missing rows had `PRC_FULL_PAYMENT == 0`). Choose imputation strategy based on business logic.
- Several monetary and transaction-count features are highly right-skewed; common transforms used: `np.log1p` for heavy skew, `np.sqrt` for moderate skew.
- Use a robust scaler (e.g., `RobustScaler`) to reduce influence of outliers before clustering.
- Dimensionality reduction (PCA) can improve cluster separation; compare clustering on original vs PCA-transformed features.
- For this analysis K-means with `k=3` produced interpretable segments (transactors, revolvers, inactive), but always verify with metrics (silhouette, Calinski–Harabasz, Davies–Bouldin) and cluster profiles.

Suggested next steps
- Run side-by-side clustering comparisons (original, noise-removed, PCA) and inspect cluster profiles and sizes.
- Visualize clusters with PCA/TSNE and per-sample silhouette plots to validate separation.
