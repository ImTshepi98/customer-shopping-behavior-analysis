# Customer Shopping Behavior & Loyalty Analytics

> **How can retail leadership leverage customer shopping data to accelerate subscription conversion, eliminate promotional margin leakage, and optimize demographic merchandising?**

![Executive Power BI Dashboard Walkthrough](images/dashboard_overview.gif)

---

## 1. Headline Result & Executive Summary

Across **3,900 customer transaction records**, total recorded purchase revenue reached **$233,081.00** with an Average Order Value (AOV) of **$59.76** and an average review rating of **3.75 / 5.00**.

* **Primary Growth Lever (Subscription Gap):** While **79.9% (3,116 / 3,900)** of customers qualify as **Loyal** (`>10` historical purchases), **72.4% (2,518 / 3,476)** of **Repeat Buyers** (`>5` historical purchases) remain unsubscribed—making post-purchase membership conversion the highest-leverage recurring revenue opportunity.
* **Margin Leakage on Discounted SKUs:** **43.0% (1,677 / 3,900 transactions)** used a discount, yet **839 discounted transactions** still met or exceeded the **$59.76** storewide AOV. Blanket promo reliance peaked on **Hats (50.00%)**, **Sneakers (49.66%)**, and **Coats (49.07%)**.
* **Demographic & Category Concentration:** Male shoppers accounted for **$157,890 (67.7% / 2,652 records)** vs. **$75,191 (32.3% / 1,248 records)** for female shoppers. By quartile age group, **Young Adults** led revenue at **$62,143**, while **Clothing** led category volume (**1,737 orders**; **$104,264**).

### Strategic Recommendations for Leadership

| Priority | Strategic Action | Target Segment & Rationale | Expected Business Impact |
| :--- | :--- | :--- | :--- |
| **1. Subscription Conversion** | Trigger an automated post-checkout subscription offer with **complimentary Express shipping** after a customer's 5th order. | Targets the **2,518 unsubscribed Repeat Buyers** (`>5` orders), where baseline subscription adoption is currently **27.6% (958 / 3,476)**. | Lift repeat-buyer subscription adoption from **27.6% to 35%–40%**, converting ~260–430 proven repeat shoppers into recurring members. |
| **2. Promotional Governance** | Replace blanket 47%–50% promo codes on *Hats, Sneakers, and Coats* with **tiered minimum-spend thresholds ($65+)** (validated via A/B holdout). | Informed by the **839 high-spend discount buyers** already spending $\ge$ **$59.76**; setting the threshold ~9% above AOV ($65) encourages basket expansion. | Protect unit gross margins on promo-heavy SKUs while shifting unrestricted promo codes toward acquiring **New customers** (`1` order, $N = 83$). |
| **3. Merchandising & Fulfillment** | Feature category bestsellers (*Blouse, Pants, Jewelry, Jacket, Sandals*) and highest-rated items (*Gloves* at **3.86**) alongside an Express shipping progress bar. | Aligns high-velocity SKUs with **Young Adult ($62,143)** shoppers and captures the **+$2.02 higher AOV** of **Express shipping ($60.48)** vs. **Standard ($58.46)**. | Lift average order value and checkout conversion across core apparel and footwear categories. |

---

## 2. Business Problem & Stakeholder Context

### Who Uses These Results?
This analysis was built to support **Retail Merchandising, CRM/Loyalty, and Promotional Strategy teams** who observed shifting buying patterns across customer cohorts and shipping tiers but lacked granular visibility into where promotional spend was eroding margins versus driving incremental revenue.

### The 10 Core Business Questions (`sql/customer_behavior.sql`)
1. **Revenue by Gender (`Q1`):** How does total recorded revenue split between male and female shoppers?
2. **High-Spend Discount Users (`Q2`):** How many customers redeemed a discount while still spending $\ge$ the **$59.76** storewide AOV?
3. **Top-Rated Products (`Q3`):** Which 5 products achieve the highest average customer review ratings?
4. **Shipping Tier Lift (`Q4`):** How does AOV compare between **Express** and **Standard** shipping?
5. **Subscriber Economics (`Q5`):** Do active subscribers generate higher AOV or total spend than non-subscribers?
6. **Discount-Dependent SKUs (`Q6`):** Which 5 products have the highest percentage of transactions made with a discount?
7. **Customer Lifecycle Breakdown (`Q7`):** How are customers distributed across **New** (`1` purchase), **Returning** (`2–10`), and **Loyal** (`>10`) segments?
8. **Category Bestsellers (`Q8`):** What are the top 3 most ordered items within each product category?
9. **Repeat-Buyer Subscription Gap (`Q9`):** Among repeat buyers (`>5` prior purchases), how many are subscribed vs. unsubscribed?
10. **Age Cohort Revenue (`Q10`):** Which age quartile contributes the highest total revenue?

---

## 3. Baseline Benchmarks & Evaluation Metrics

To evaluate segment performance objectively rather than looking at isolated numbers, every cohort was measured against storewide baseline benchmarks:

| Storewide Baseline Metric | Baseline Value | Analytical Purpose |
| :--- | :---: | :--- |
| **Total Transactions ($N$)** | **3,900** | Denominator for storewide penetration rates (1 row = 1 `customer_id`). |
| **Recorded Purchase Revenue** | **$233,081.00** | Sum of `purchase_amount` across all 3,900 records (net recorded transaction spend). |
| **Storewide AOV** | **$59.76** | Benchmark threshold used in `Q2` and `Q4`–`Q5` to identify high-value segments. |
| **Storewide Review Rating** | **3.75 / 5.00** | Benchmark used in `Q3` to evaluate product satisfaction outliers. |
| **Overall Subscription Rate** | **27.0% (1,053 / 3,900)** | Baseline adoption rate compared against Repeat Buyers (`27.6%`) in `Q9`. |
| **Discount Penetration Rate** | **43.0% (1,677 / 3,900)** | Baseline promo usage compared against SKU-level rates (up to `50.00%`) in `Q6`. |

---

## 4. Analytical Decisions & End-to-End Workflow

Rather than performing all transformations in a single script, each tool was chosen for its specific strength in an analytics production workflow:

```text
1. Raw Data Audit (data/customer_shopping_behavior.csv — 3,900 rows × 18 columns)
         │
         ▼
2. Data Engineering & Feature Creation (Python / Pandas)
   ├── Imputed 37 null Review Ratings via category-level medians
   ├── Standardized headers to snake_case & dropped collinear promo_code_used
   └── Engineered quartile age_group & numeric purchase_frequency_days
         │
         ▼
3. Relational Storage & Querying (MySQL 8.0 via SQLAlchemy)
   └── Loaded validated 19-column table & ran 10 SQL queries (CTEs, CASE, ROW_NUMBER)
         │
         ▼
4. Interactive Executive Reporting (Power BI Desktop & Executive Deck)
   └── Built multi-filter dashboard & packaged findings in report/
```

### Key Analytical Decisions
* **Category-Level Median Imputation (Python):** Isolated **37 missing values (`0.95%`)** in `Review Rating` and imputed them using category medians (`groupby('Category').transform('median')`) rather than a global mean so category-specific rating distributions remained unbiased.
* **Collinearity Removal (Python):** Audited `discount_applied` against `promo_code_used` and confirmed **100% redundancy** across all 3,900 rows. Dropped `promo_code_used` before SQL ingestion to maintain a clean relational schema.
* **Lifecycle & Cohort Definitions (Python & SQL):**
  * Binned `age` via `pd.qcut(age, q=4)` into four balanced quartiles (*Young Adult*, *Middle-aged*, *Adult*, *Senior*) to avoid arbitrary age cutoffs.
  * Segmented customers into **New** (`1` purchase), **Returning** (`2–10` purchases), and **Loyal** (`>10` purchases) using SQL CTEs and `CASE` logic to separate one-time buyers from habitual shoppers, while defining **Repeat Buyers** (`>5` purchases) as the target pool for subscription conversion.

<details>
<summary><strong>Click to view Python Preprocessing & SQL Query Verification Outputs (P1.1 – P3, Q5 – Q8)</strong></summary>
<br>

#### Python Data Cleaning & Feature Engineering (`notebooks/Customer_Shopping_Behaviour_Analysis.ipynb`)
| Null Value Audit (`In [6]`) | Category Median Imputation (`In [8]`) | Schema Standardization (`In [16]`) |
| :---: | :---: | :---: |
| ![Null Audit](images/P1.1.png) | ![Median Imputation](images/P1.2.png) | ![Schema Standardization](images/P1.3.png) |

| Purchase Frequency Mapping (`In [27]`) | Mapped Cadence Verification (`In [28]`) | Redundancy Drop (`In [30]`) |
| :---: | :---: | :---: |
| ![Frequency Mapping](images/P2.1.png) | ![Frequency Verification](images/P2.2.png) | ![Redundancy Drop](images/P3.png) |

#### MySQL Analytical Query Outputs (`sql/customer_behavior.sql`)
| Q5: Subscriber vs. Non-Subscriber Spend | Q6: Top 5 Discount-Dependent Products |
| :---: | :---: |
| ![Q5 Subscriber Value](images/q5_subscriber_value.png) | ![Q6 Discount Penetration](images/q6_discount_penetration.png) |

| Q7: Customer Lifecycle Segmentation | Q8: Top 3 Products per Category (`ROW_NUMBER`) |
| :---: | :---: |
| ![Q7 Customer Segmentation](images/q7_customer_segmentation.png) | ![Q8 Top Products](images/q8_top_products_by_category.png) |
</details>

---

## 5. Detailed Analytical Findings & Dashboard Views

### Summary of All 10 SQL Query Results (`sql/customer_behavior.sql`)

| # | Business Focus | Key Finding & Analytical Detail |
| :---: | :--- | :--- |
| **Q1** | **Revenue by Gender** | **Male:** **$157,890** (67.7% / 2,652 orders) \| **Female:** **$75,191** (32.3% / 1,248 orders). |
| **Q2** | **High-Spend Discount Users** | **839 discounted transactions** spent $\ge$ **$59.76** (storewide AOV). |
| **Q3** | **Top 5 Highest-Rated Products** | **Gloves** (`3.86`), **Sandals** (`3.84`), **Boots** (`3.82`), **Hat** (`3.80`), **Skirt** (`3.78`). |
| **Q4** | **Shipping Tier Comparison** | **Express Shipping** averaged **$60.48** vs. **$58.46** for **Standard Shipping** (+**$2.02** lift). |
| **Q5** | **Subscribers vs. Non-Subscribers** | **Non-Subscribers:** **$170,436** revenue (**$59.87** AOV / $N=2,847$) \| **Subscribers:** **$62,645** revenue (**$59.49** AOV / $N=1,053$). |
| **Q6** | **Discount-Dependent Products** | Top 5 SKUs by discount rate: **Hat** (`50.00%`), **Sneakers** (`49.66%`), **Coat** (`49.07%`), **Sweater** (`48.17%`), **Pants** (`47.37%`). |
| **Q7** | **Customer Lifecycle Segmentation** | **Loyal** (`>10` orders): **3,116** (79.9%) \| **Returning** (`2–10`): **701** (18.0%) \| **New** (`1`): **83** (2.1%). |
| **Q8** | **Top 3 Products per Category** | **Accessories:** Jewelry (`171`), Sunglasses (`161`), Belt (`161`) • **Clothing:** Blouse (`171`), Pants (`171`), Shirt (`169`) • **Footwear:** Sandals (`160`), Shoes (`150`), Sneakers (`145`) • **Outerwear:** Jacket (`163`), Coat (`161`). |
| **Q9** | **Repeat Buyers & Subscriptions** | **2,518 non-subscribers (72.4%)** vs. **958 subscribers (27.6%)** among customers with `>5` prior purchases. |
| **Q10** | **Revenue by Age Group** | **Young Adult:** **$62,143** • **Middle-aged:** **$59,197** • **Adult:** **$55,978** • **Senior:** **$55,763**. |

### Interactive Power BI Dashboard (`powerbi/customer_behavior_dashboard.pbix`)

#### Unfiltered Storewide Overview
![Unfiltered Executive Dashboard](images/PowerBI1.png)

#### Sliced Cohort Exploration
| Non-Subscribed Female Footwear Buyers (Express Shipping) | Subscribed Male Shoppers (Standard Shipping) |
| :---: | :---: |
| ![Filtered Dashboard View 1](images/PowerBI2.png) | ![Filtered Dashboard View 2](images/PowerBI3.png) |
| **31 customers** \| **$60.77 AOV** \| **3.89 Avg Rating** | **175 customers** \| **$60.44 AOV** \| **3.83 Avg Rating** |

---

## 6. Dataset Scope, Limitations & Where This Analysis Stops

Transparently recognizing data boundaries ensures recommendations are deployed safely:

* **Dataset Provenance & Structure:** Publicly available retail consumer shopping behavior dataset (`data/customer_shopping_behavior.csv`) comprising **3,900 unique customer records** (`customer_id` 1–3,900) across 18 raw attributes.
* **No Unit Cost (COGS) Data:** The dataset captures transaction revenue (`purchase_amount`), not wholesale item costs or exact discount percentages. Consequently, promotional margin recommendations must be validated with finance COGS tables before rollout.
* **Cross-Sectional Snapshot (No Longitudinal Tracking):** Each row captures a single transaction alongside a cumulative `previous_purchases` count rather than timestamped order histories, preventing time-series seasonality forecasting or survival-based churn modeling.
* **Correlation vs. Causation:** Observational findings—such as the **+$2.02 higher AOV** on Express shipping or the proposed **$65+ minimum-spend bundle**—identify high-probability opportunities but require controlled **A/B testing** to confirm causal lift.

---

## 7. Repository Structure

```text
customer-shopping-behavior-analysis/
│
├── data/
│   └── customer_shopping_behavior.csv                      # Raw transactional dataset (3,900 rows × 18 columns)
│
├── notebooks/
│   └── Customer_Shopping_Behaviour_Analysis.ipynb          # Python ETL, imputation, feature engineering & MySQL load
│
├── sql/
│   └── customer_behavior.sql                               # 10 analytical business queries in MySQL 8.0
│
├── powerbi/
│   └── customer_behavior_dashboard.pbix                    # Interactive Power BI Desktop dashboard
│
├── report/
│   ├── Customer_Shopping_Behavior_Analysis_Report.pdf      # Formal executive analytics report
│   ├── customer_shopping_behavior_presentation.pptx        # 12-slide stakeholder presentation deck
│   └── README.md                                           # Detailed report & findings documentation
│
├── images/
│   ├── dashboard_overview.gif                              # Animated Power BI dashboard walkthrough
│   ├── PowerBI1.png                                        # Unfiltered executive Power BI dashboard
│   ├── PowerBI2.png                                        # Filtered view: Female / Footwear / Express / Non-Subscriber
│   ├── PowerBI3.png                                        # Filtered view: Male / Standard Shipping / Subscriber
│   ├── P1.1.png                                            # Null audit (37 missing review ratings)
│   ├── P1.2.png                                            # Category median imputation verification
│   ├── P1.3.png                                            # snake_case column standardization
│   ├── P2.1.png                                            # purchase_frequency_days mapping
│   ├── P2.2.png                                            # Mapped frequency verification preview
│   ├── P3.png                                              # promo_code_used redundancy drop
│   ├── q5_subscriber_value.png                             # MySQL Q5 output
│   ├── q6_discount_penetration.png                         # MySQL Q6 output
│   ├── q7_customer_segmentation.png                        # MySQL Q7 output
│   └── q8_top_products_by_category.png                     # MySQL Q8 output
│
├── .env.example                                            # Environment variable template for MySQL connection
├── .gitignore                                              # Excludes local credentials (.env) and cache files
├── requirements.txt                                        # Python package dependencies
└── README.md                                               # Main repository documentation
```

---

## 8. How to Run the Project

### Prerequisites
* **Python 3.10+** (tested on Python 3.12)
* **MySQL Server 8.0+** & MySQL Workbench
* **Power BI Desktop** (Windows) to view `.pbix` visuals

### Quick-Start Instructions
1. **Clone the repository and install Python dependencies:**
   ```bash
   git clone https://github.com/<your-username>/customer-shopping-behavior-analysis.git
   cd customer-shopping-behavior-analysis
   pip install -r requirements.txt
   ```

2. **Configure local MySQL environment variables:**
   * Create an empty schema named `customer_behavior` in MySQL Workbench:
     ```sql
     CREATE DATABASE customer_behavior;
     ```
   * Copy `.env.example` to `.env` in the root folder and add your local credentials (`.env` is ignored by `.gitignore`):
     ```env
     DB_USER=root
     DB_PASSWORD=your_mysql_password_here
     DB_HOST=localhost
     DB_PORT=3306
     DB_NAME=customer_behavior
     ```

3. **Execute the workflow end-to-end:**
   * **Python ETL:** Run all cells in `notebooks/Customer_Shopping_Behaviour_Analysis.ipynb` to clean the dataset and load the `customer` table into MySQL.
   * **SQL Analysis:** Open `sql/customer_behavior.sql` in MySQL Workbench and run all 10 queries.
   * **Power BI Report:** Open `powerbi/customer_behavior_dashboard.pbix` in Power BI Desktop to explore the interactive dashboard, or review the pre-built [Executive PDF Report](report/Customer_Shopping_Behavior_Analysis_Report.pdf) and [Stakeholder Presentation](report/customer_shopping_behavior_presentation.pptx).

---

## Author & Contact

* **Tshepiso Promise Lewele** — BSc Honours in Computer Science | Microsoft Certified: Azure Data Fundamentals (DP-900)
* **GitHub:** [github.com/\<ImTshepi98\>](https://github.com/<ImTshepi98>)
* **Email:** [masterts.lewele98@gmail.com](mailto:masterts.lewele98@gmail.com)

