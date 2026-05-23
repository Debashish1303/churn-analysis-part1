
# D2C Customer Churn Capstone — Part 1: Data Audit, EDA & Business Understanding

## 📌 Project Objective
The objective of this project is to perform a rigorous end-to-end data audit, comprehensive Exploratory Data Analysis (EDA), and establish baseline business hypotheses regarding customer churn for a Direct-to-Consumer (D2C) brand. Before developing predictive models, this repository acts as the foundation to ensure complete data readiness, mitigate data leakage, outline key churn drivers, and deliver actionable insights back to stakeholders.

---

## 📂 Repository Structure

```text
├── data/                         # Raw D2C datasets (Ignored from version control)
├── notebooks/
│   └── eda_audit.ipynb          # Comprehensive data profiling, EDA, & charts
├── business_memo.md             # Executive memo detailing 5 retention initiatives
├── data_quality_report.md       # Comprehensive data audit, anomalies & treatments
├── main.py                      # Core entry script
├── pyproject.toml               # Modern Python project configuration
├── uv.lock                      # Resolved dependency lock file
└── README.md                    # Setup and submission documentation (This file)

```

---

## 🛠️ Installation & Setup Instructions

This project uses modern Python (`>=3.12`) standards. You can set up the environment using standard `pip` with a virtual environment or via the fast `uv` package manager.

### Method 1: Using Standard `pip` & Virtual Environment

1. Clone the repository and navigate into it:
```bash
git clone https://github.com/Debashish1303/customer_churn_eda
cd customer_churn_eda

```


2. Create and activate a virtual environment:
```bash
python -m venv .venv
# On macOS/Linux:
source .venv/bin/activate
# On Windows:
.venv\Scripts\activate

```


3. Install the dependencies:
```bash
pip install pandas numpy matplotlib seaborn ipykernel

```


### Method 2: Using `uv` (Recommended)

If you have `uv` installed, simply run:

```bash
uv sync

```

This automatically establishes the virtual environment and locks your dependencies using the provided `uv.lock` and `pyproject.toml`.

---

## 📊 Summary of Completed Outputs

All mandatory deliverables requested for Part 1 have been systematically compiled in this repository:

### 1. Data Quality & Audit Report (`data_quality_report.md`)

Profiles the 5 designed-in data quality issues discovered during the audit process, along with their respective business risk impacts and applied software pipelines:

* **Duplicate-Like Records:** Flagged ~40 order entries in `orders.csv` ending with a `_DUP` suffix and fully removed them to prevent aggregate inflation.
* **Missing Demographics:** Identified ~1,386 null rows in `loyalty_tier` (imputed as `'None'`) and ~401 missing rows/`'NA'` markers in `skin_type` (unified to `'Unknown'`).
* **Missing Transaction Ratings:** Addressed ~80 missing satisfaction ratings using NaN-safe aggregations (`np.nanmean`) to protect transactional active states.
* **Spend Outliers:** Capped extreme positive spend skews (up to ₹24,789) at the 99th percentile (~₹4,900) to stabilize RFM metrics.
* **Target Feature Leakage:** Enforced strict chronological splitting, filtering out post-snapshot orders (`> 2025-09-30`) to establish clear feature/label boundaries.

### 2. Executive Business Memo (`business_memo.md`)

Summarizes findings over an audited cohort of 2,400 customers, outlining an overall **46.96% churn rate within 60 days**. It documents five data-driven hypotheses and concrete operational plays:

1. **Loyalty Tier Gap:** Non-members exhibit 48.3% churn vs. Platinum members at 37.1%. *Action: Gold-tier upgrade email campaign.*
2. **One-Ticket Crisis:** Peak churn occurs exactly at 1 ticket (50.3%), dropping drastically at 5+ tickets (11.1%). *Action: Auto-flag 1st tickets, route to senior staff, issue ₹150-200 credit.*
3. **Low Session Risk:** Retained users average 6.73 sessions/month vs. 4.02 for churned. *Action: Session-drop monitor trigger alerts + 3-step re-engagement emails.*
4. **Cart Abandonment Paradox:** 0 carts = 56.1% churn, whereas 4+ carts = 6.9% churn. *Action: Rapid 30-min SMS/Email automation with a 10% coupon.*
5. **Channel Quality:** Paid Google Search shows high churn (50.4%) compared to Organic (39.8%). *Action: Reallocate 15-20% of paid search budget to organic referral programs.*

### 3. Notebook Analysis & Visualization (`notebooks/eda_audit.ipynb`)

Contains clean pandas workflows, ingestion verification schemas, table joins, and generates **at least 6 core charts** addressing:

* Churn distribution trends.
* Segment distributions based on Loyalty tiers.
* Customer Support Ticket frequencies plotted against churn percentages.
* Session activity metrics.
* Cart abandonment behaviors.
* Marketing acquisition channels performance.

---

## 📈 Projected Retention Outcomes

* **Current Churn Rate:** 46.96%
* **Target Churn Rate Post-Intervention:** 37.96% (~9 percentage point drop)
* **Annualized Customer Rescue:** ~1,100 customers retained
* **Estimated 12-Month Revenue Uplift:** ₹2.5M - ₹3.2M against an implementation investment of ₹80K - ₹120K.
