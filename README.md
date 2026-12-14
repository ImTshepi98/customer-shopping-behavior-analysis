# Customer Shopping Behavior & Loyalty Analytics

> **An end-to-end data analytics and business intelligence pipeline using Python, MySQL, and Power BI to uncover revenue drivers, promotional margin leakage, and subscription conversion opportunities across 3,900 retail customer records.**

![Executive Power BI Dashboard Walkthrough](images/dashboard_overview.gif)

---

## Executive Summary & Key Findings

* **Core Business Question:** *"How can retail leadership leverage customer shopping data to identify revenue drivers, eliminate promotional margin leakage, and accelerate subscription adoption?"*
* **Transaction Revenue & Basket Benchmark:** Across **3,900 customer transaction records**, total recorded purchase revenue reached **$233,081.00** with an Average Order Value (AOV) of **$59.76** (range: **$20.00–$100.00**) and an average customer review rating of **3.75 / 5.00**.
* **Demographic & Category Concentration:** Male shoppers generated **$157,890 (67.7% across 2,652 records)** compared to **$75,191 (32.3% across 1,248 records)** from female shoppers. By quartile age cohort, **Young Adults** led total spend at **$62,143**, followed by Middle-aged (**$59,197**), Adult (**$55,978**), and Senior (**$55,763**). **Clothing** was the highest-volume category (**1,737 orders**, generating **$104,264**).
* **Discount & Promotional Sensitivity:** **43.0% (1,677 of 3,900 transactions)** utilized a promotional discount. Notably, **839 discounted transactions** still met or exceeded the **$59.76** storewide AOV—demonstrating high intrinsic willingness to pay. Discount reliance peaked on **Hats (50.00%)**, **Sneakers (49.66%)**, and **Coats (49.07%)**.
* **Retention & Subscription Conversion Gap:** While **79.9% (3,116 of 3,900 customers)** meet the **Loyal** threshold (`>10` historical purchases), **72.4% (2,518 of 3,476)** of **Repeat Buyers** (`>5` historical purchases) remain unsubscribed—representing the single highest-leverage recurring revenue opportunity.

---

## Strategic Recommendations

| Focus Area | Recommended Action | Target Segment & Rationale | Expected Business Impact |
| :--- | :--- | :--- | :--- |
| **1. Subscription Conversion** | Trigger an automated post-checkout subscription offer with **complimentary Express shipping** immediately after a customer's 5th order. | Targets the **2,518 unsubscribed Repeat Buyers** (`>5` prior orders), where baseline subscription adoption is currently only **27.6% (958 / 3,476)**. | Lift repeat-buyer subscription adoption from **27.6% to 35%–40%**, converting ~260–430 proven repeat shoppers into recurring members. |
| **2. Promotional Governance** | Replace blanket 47%–50% promo codes on *Hats, Sneakers, and Coats* with **tiered minimum-spend thresholds ($65+)** to unlock discounts (tested via A/B holdout). | Informed by the **839 high-spend discount buyers** already spending $\ge$ **$59.76**; setting the threshold ~9% above AOV ($65) encourages basket expansion. | Protect unit gross margins on high-promo SKUs while shifting unrestricted promo budgets toward acquiring **New customers** (`1` purchase, $N = 83$). |
| **3. Merchandising & Fulfillment** | Feature category bestsellers (*Blouse, Pants, Jewelry, Jacket, Sandals*) and highest-rated items (*Gloves* at **3.86**) alongside an Express delivery progress bar. | Aligns top-performing SKUs with **Young Adult ($62,143)** shoppers and capitalizes on the **+$2.02 higher AOV** of **Express shipping ($60.48)** vs. **Standard ($58.46)**. | Increase average basket value and improve checkout conversion across high-velocity apparel and footwear categories. |

---

## Project Objectives & Business Questions

Retail leadership observed shifting purchasing behavior across customer demographics, product categories, and shipping tiers, requiring empirical answers to **10 structured business questions** implemented in MySQL (`sql/customer_behavior.sql`):

| # | Analytical Question | SQL Technique | Key Finding |
| :--- | :--- | :--- | :--- |
| **Q1** | **Revenue by Gender** | `GROUP BY`, `SUM()` | **Male:** **$157,890** (67.7% / 2,652 records) \| **Female:** **$75,191** (32.3% / 1,248 records). |
| **Q2** | **High-Spend Discount Users** | Scalar Subquery | **839 discounted transactions** recorded spend $\ge$ **$59.76** (storewide AOV). |
| **Q3** | **Top 5 Highest-Rated Products** | `AVG()`, `ORDER BY`, `LIMIT` | **Gloves** (`3.86`), **Sandals** (`3.84`), **Boots** (`3.82`), **Hat** (`3.80`), **Skirt** (`3.78`). |
| **Q4** | **Shipping Tier Comparison** | `WHERE IN`, `ROUND(AVG())` | **Express** averaged **$60.48** vs. **$58.46** for **Standard** (+**$2.02** basket lift). |
| **Q5** | **Subscribers vs. Non-Subscribers** | `COUNT()`, `AVG()`, `SUM()` | Non-subscribers generated **$170,436** (**$59.87** AOV / $N=2,847$) vs. **$62,645** (**$59.49** AOV / $N=1,053$) for subscribers. |
| **Q6** | **Discount-Dependent Products** | Conditional `SUM(CASE)` | Highest discount penetration: **Hat** (`50.00%`), **Sneakers** (`49.66%`), **Coat** (`49.07%`), **Sweater** (`48.17%`), **Pants** (`47.37%`). |
| **Q7** | **Customer Lifecycle Segmentation** | CTE + `CASE` | **Loyal** (`>10` orders): **3,116** (79.9%) \| **Returning** (`2–10`): **701** (18.0%) \| **New** (`1`): **83** (2.1%). |
| **Q8** | **Top 3 Products per Category** | CTE + `ROW_NUMBER()` | **Accessories:** Jewelry (`171`), Sunglasses (`161`), Belt (`161`) • **Clothing:** Blouse (`171`), Pants (`171`), Shirt (`169`) • **Footwear:** Sandals (`160`), Shoes (`150`), Sneakers (`145`) • **Outerwear:** Jacket (`163`), Coat (`161`). |
| **Q9** | **Repeat Buyers & Subscriptions** | `WHERE > 5`, `GROUP BY` | **72.4% (2,518 / 3,476)** of repeat buyers (`>5` prior purchases) are **unsubscribed** vs. **27.6% (958)** subscribed. |
| **Q10** | **Revenue by Age Group** | `GROUP BY`, `ORDER BY` | **Young Adult:** **$62,143** • **Middle-aged:** **$59,197** • **Adult:** **$55,978** • **Senior:** **$55,763**. |

---

## Tools & Technologies

* **Data Engineering & Preprocessing:** Python 3.12 (`pandas`, `numpy`, `sqlalchemy`, `pymysql`, `python-dotenv`)
* **Relational Database & Querying:** MySQL 8.0, MySQL Workbench (CTEs, Window Functions, Conditional Aggregations)
* **Business Intelligence & Visualization:** Power BI Desktop (Interactive Slicers, KPI Cards, Cohort Filtering)
* **Documentation & Deliverables:** Jupyter Notebook, Git/GitHub, Executive PDF Report, Stakeholder PPTX Deck

---

## Project Methodology & Workflow

```text
1. Data Acquisition & Quality Audit (3,900 rows × 18 columns)
         │
         ▼
2. Data Preparation & Feature Engineering (Python / Pandas)
   ├── Imputed 37 missing review ratings via category-level medians
   ├── Standardized column names to snake_case & dropped collinear promo_code_used
   └── Engineered quartile age_group & numeric purchase_frequency_days
         │
         ▼
3. Relational Database Ingestion (MySQL 8.0 via SQLAlchemy)
   └── Loaded validated 19-column schema into customer_behavior.customer
         │
         ▼
4. SQL Business Intelligence Analysis (10 Analytical Queries)
   └── Evaluated revenue, promo reliance, shipping lift & loyalty cohorts
         │
         ▼
5. Interactive Reporting & Commercial Strategy (Power BI & Executive Deck)
   └── Built multi-filter executive dashboard & quantified action plan
