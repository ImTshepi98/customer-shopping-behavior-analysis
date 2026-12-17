# Python Data Cleaning, Feature Engineering & MySQL Ingestion (`notebooks/`)

> **Reproducible Jupyter Notebook ETL pipeline (`Customer_Shopping_Behaviour_Analysis.ipynb`) transforming 3,900 raw retail transactions into a validated, analysis-ready 19-column table ingested into MySQL 8.0.**

---

## Notebook Overview

* **File:** `Customer_Shopping_Behaviour_Analysis.ipynb`
* **Input:** [`../data/customer_shopping_behavior.csv`](../data/customer_shopping_behavior.csv) (**3,900 rows × 18 columns**)
* **Output:** Cleaned and engineered table `customer_behavior.customer` (**3,900 rows × 19 columns**) loaded into **MySQL 8.0**
* **Core Libraries:** `pandas`, `numpy`, `sqlalchemy`, `pymysql`, `python-dotenv`

---

## Step-by-Step Pipeline Breakdown

| Step | Action | Technical Implementation | Result / Verification |
| :---: | :--- | :--- | :--- |
| **1** | **Data Loading & Null Audit** | Loaded raw CSV into Pandas and checked data types, summary statistics, and missing counts (`df.isnull().sum()`). | Isolated **37 missing values** (`0.95%`) exclusively in `Review Rating`. |
| **2** | **Category-Level Median Imputation** | Filled missing ratings using each category's median (`groupby('Category')['Review Rating'].transform(lambda x: x.fillna(x.median()))`). | Zero nulls remaining while preserving category-specific rating distributions. |
| **3** | **Schema Standardization** | Lowercased headers, replaced spaces with underscores (`snake_case`), and renamed `purchase_amount_(usd)` to `purchase_amount`. | Clean SQL-compliant column names across all fields. |
| **4** | **Feature Engineering (`age_group`)** | Applied equal-frequency quartile binning via `pd.qcut(df['age'], q=4, labels=['Young Adult', 'Adult', 'Middle-aged', 'Senior'])`. | Balanced demographic cohorts for downstream SQL and Power BI analysis. |
| **5** | **Feature Engineering (`purchase_frequency_days`)** | Mapped categorical shopping cadences (*Weekly*, *Fortnightly*, *Monthly*, *Quarterly*, *Annually*, etc.) into numeric day intervals. | Enables quantitative cadence comparisons and future CLV modeling. |
| **6** | **Redundancy & Collinearity Audit** | Tested `(df['discount_applied'] == df['promo_code_used']).all()` and confirmed 100% agreement across all 3,900 rows. | Dropped duplicate `promo_code_used` column, finalizing the **19-column** schema. |
| **7** | **Secure MySQL Ingestion** | Loaded database credentials from `.env` via `python-dotenv` and wrote the DataFrame to MySQL using `SQLAlchemy` (`to_sql`). | Verified `customer_behavior.customer` table ready for [`../sql/customer_behavior.sql`](../sql/customer_behavior.sql). |

---

## Visual Verification Outputs

| Step 1: Null Value Audit (`In [6]`) | Step 2: Category Median Imputation (`In [8]`) | Step 3: Schema Standardization (`In [16]`) |
| :---: | :---: | :---: |
| ![Null Audit](../images/P1.1.png) | ![Median Imputation](../images/P1.2.png) | ![Schema Standardization](../images/P1.3.png) |

| Step 5: Frequency Mapping (`In [27]`) | Step 5: Mapped Cadence Preview (`In [28]`) | Step 6: Redundancy Drop (`In [30]`) |
| :---: | :---: | :---: |
| ![Frequency Mapping](../images/P2.1.png) | ![Frequency Verification](../images/P2.2.png) | ![Redundancy Drop](../images/P3.png) |

---

## How to Run the Notebook

1. **Install dependencies** from the repository root:
   ```bash
   pip install -r ../requirements.txt
   ```
2. **Configure MySQL credentials:**
   * Create an empty database named `customer_behavior` in MySQL Workbench.
   * Copy `../.env.example` to `../.env` and populate `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, and `DB_NAME`.
3. **Execute all cells:**
   ```bash
   jupyter notebook Customer_Shopping_Behaviour_Analysis.ipynb
   ```
   Run the notebook from top to bottom to reproduce all transformations and populate the `customer` table in MySQL.

---

*Return to the [Main Repository Overview](../README.md).*
