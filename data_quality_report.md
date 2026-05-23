# D2C Customer Churn Capstone Part 1: Data Quality & Audit Report

This report outlines our comprehensive audit of the raw D2C datasets. It profiles the 5 designed-in data quality issues, join relationships, and details the rigorous treatment pipeline applied to ensure data readiness.

---

## 1. Executive Summary of Anomalies

Our audit identified and mapped five key data anomalies across the raw files:

| Issue | File Source | Target Column(s) | Impact / Risk | Treatment Strategy |
| :--- | :--- | :--- | :--- | :--- |
| **Duplicate-Like Records** | `orders.csv` | `order_id` | Over-inflates customer frequency and monetary aggregates. | **Removal:** Drop all rows where `order_id` contains the `_DUP` suffix. |
| **Missing Demographics** | `customers.csv` | `loyalty_tier`, `skin_type` | Loss of customer data if dropped; invalid categorical labels. | **Categorical Imputation:** Fill `loyalty_tier` nulls with `'None'`; fill `skin_type` nulls and `'NA'` with `'Unknown'`. |
| **Missing Transaction Ratings** | `orders.csv` | `rating` | Distorts average product ratings; risk of dropping customer metrics. | **NaN-Safe Grouping:** Aggregate ratings using `np.nanmean` / `skipna=True` during feature extraction. |
| **Outlier Spend Values** | `orders.csv` | `gross_amount` | Extreme spend spikes (up to ₹24,789) skew RFM monetary aggregations. | **99th Percentile Capping:** Clip all gross spends at the 99th percentile (~₹4,900) to keep history intact. |
| **Target Feature Leakage** | `orders.csv` | `order_date` | Inclusion of post-snapshot orders (`> 2025-09-30`) causes data leakage. | **Chronological Splitting:** Filter and split orders into pre-snapshot (features) and post-snapshot (labels). |

---

## 2. In-Depth Quality Profiles & Statistics

### A. Order Deduplication (`orders.csv`)
* **Finding:** We detected duplicate transactions where `order_id` ends in the `_DUP` suffix. 
* **Impact:** Keeping these rows falsely multiplies transaction counts.
* **Audit Count:** ~40 records identified with `_DUP`.
* **Resolution:** These records are filtered out completely in the preprocessing stage.

### B. Missing Customer Demographics (`customers.csv`)
* **Finding:** A high frequency of missing values is present in demographics:
  * `loyalty_tier`: ~1,386 null rows (representing customers who did not enroll).
  * `skin_type`: ~401 null rows (undisclosed by the customer).
* **Resolution:** 
  * `loyalty_tier` missing values are imputed as `"None"`.
  * `skin_type` missing values or cells containing the string `"NA"` are unified and imputed as `"Unknown"`. This prevents row drops and creates robust categorical splits.

### C. Missing Transaction Ratings (`orders.csv`)
* **Finding:** ~80 orders are missing satisfaction ratings (`rating` is blank).
* **Resolution:** Rather than dropping these rows or setting ratings to 0 (which falsely indicates extreme customer distress), we use `np.nanmean` during aggregates. This ignores nulls during averages, avoiding zeroing out valid active customer transactional metrics.

### D. Spend Outliers (`orders.csv`)
* **Finding:** The distribution of `gross_amount` displays a heavy positive skew. While the median order spend is under ₹700, multiple rows contain extreme amounts (up to ₹24,789), likely representing bulk-buying or logging anomalies.
* **Resolution:** To preserve the transaction count and baseline spend without distorting models, we calculated the 99th percentile threshold (~₹4,900) and capped all values exceeding this limit.

### E. Join Integrity & Cohort Matching
* **Finding:** Joining the cohort across auxiliary tables on `customer_id` reveals structural properties:
  * **Customers (2,400 rows):** The master cohort.
  * **Orders:** 100% of customers have pre-snapshot orders (no orphaned customers).
  * **Support Tickets (~1,921 rows):** Only ~45% of customers have support tickets. This is expected. Left-joining support logs onto customers results in null ticket counts.
  * **Treatment:** We must left-join all tables and fillna with logical baselines (e.g. support ticket counts, sentiment rates, and resolution hours are imputed to 0 for ticket-free customers).
