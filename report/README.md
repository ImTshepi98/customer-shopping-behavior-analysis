# Executive Report & Stakeholder Presentation (`report/`)

> **Comprehensive documentation of the Customer Shopping Behavior & Loyalty Analytics project—detailing data preparation, MySQL analytical query results, Power BI dashboard insights, and strategic business recommendations across 3,900 retail transactions.**

![Executive Power BI Dashboard](../images/PowerBI1.png)

---

## Included Deliverables

| File Name | Format | Purpose & Audience |
| :--- | :---: | :--- |
| **`Customer_Shopping_Behavior_Analysis_Report.pdf`** | PDF | Formal technical and executive report documenting data auditing, Python preprocessing, all 10 MySQL analytical queries, Power BI slicer breakdowns, and commercial recommendations. |
| **`customer_shopping_behavior_presentation.pptx`** | PPTX | 12-slide executive presentation designed for retail leadership, highlighting revenue drivers, promotional leakage, loyalty segmentation, and ROI-focused action items. |

---

## Executive Summary & Key Findings

* **Overarching Business Question:** *"How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?"*
* **Total Revenue & Basket Benchmark:** Across **3,900 retail transactions**, gross revenue reached **$233,081.00** with an average order value (AOV) of **$59.76** (range: **$20–$100**) and an average customer review rating of **3.75 / 5.00**.
* **Demographic & Category Concentration:** Male shoppers generated **$157,890 (67.7%)** vs. **$75,191 (32.3%)** from female shoppers. By age cohort, **Young Adults** led revenue at **$62,143**, followed by Middle-aged (**$59,197**), Adult (**$55,978**), and Senior (**$55,763**). **Clothing** was the highest-volume category (**1,737 orders**, generating over **$104K** in revenue).
* **Discount & Promo Dependency:** **43.0% (1,677/3,900)** of purchases used a discount, with **839 discount users** still spending above the **$59.76** storewide average. Heavy discount reliance appeared on **Hats (50.00%)**, **Sneakers (49.66%)**, and **Coats (49.07%)**.
* **Retention & Subscription Opportunity:** While **79.9% (3,116/3,900)** of customers qualify as **Loyal** (`>10` previous purchases), **72.4% (2,518/3,476)** of repeat buyers (`>5` purchases) remain unsubscribed—representing the single largest recurring-revenue conversion opportunity.

---

## Detailed Analytical Results (`../sql/customer_behavior.sql`)

| # | Business Question | Key Result & Analytical Detail |
| :--- | :--- | :--- |
| **Q1** | **Revenue by Gender** | **Male:** **$157,890** (2,652 orders, 67.7% share) \| **Female:** **$75,191** (1,248 orders, 32.3% share). |
| **Q2** | **High-Spend Discount Users** | **839 customers** applied a discount (`Yes`) while maintaining a purchase amount $\ge$ **$59.76** (storewide AOV). |
| **Q3** | **Top 5 Highest-Rated Products** | 1. **Gloves** (`3.86`) • 2. **Sandals** (`3.84`) • 3. **Boots** (`3.82`) • 4. **Hat** (`3.80`) • 5. **Skirt** (`3.78`). |
| **Q4** | **Shipping Type Comparison** | **Express Shipping** averaged **$60.48** per order vs. **$58.46** for **Standard Shipping** (+**$2.02** lift). |
| **Q5** | **Subscribers vs. Non-Subscribers** | **Non-Subscribers (`No`):** 2,847 customers, **$59.87** avg spend, **$170,436** total revenue \| **Subscribers (`Yes`):** 1,053 customers, **$59.49** avg spend, **$62,645** total revenue. |
| **Q6** | **Discount-Dependent Products** | Top 5 SKUs by discount penetration rate: **Hat** (`50.00%`), **Sneakers** (`49.66%`), **Coat** (`49.07%`), **Sweater** (`48.17%`), and **Pants** (`47.37%`). |
| **Q7** | **Customer Lifecycle Segmentation** | **Loyal** (`>10` purchases): **3,116** (79.9%) \| **Returning** (`2–10` purchases): **701** (18.0%) \| **New** (`1` purchase): **83** (2.1%). |
| **Q8** | **Top 3 Products per Category** | **Accessories:** Jewelry (`171`), Sunglasses (`161`), Belt (`161`) • **Clothing:** Blouse (`171`), Pants (`171`), Shirt (`169`) • **Footwear:** Sandals (`160`), Shoes (`150`), Sneakers (`145`) • **Outerwear:** Jacket (`163`), Coat (`161`). |
| **Q9** | **Repeat Buyers & Subscriptions** | Among **3,476 repeat buyers** (`>5` previous purchases), **2,518 (72.4%)** are non-subscribers vs. **958 (27.6%)** subscribers. |
| **Q10** | **Revenue by Age Group** | **Young Adult:** **$62,143** • **Middle-aged:** **$59,197** • **Adult:** **$55,978** • **Senior:** **$55,763**. |

---

## Methodology & Visual Evidence

### 1. Python Data Cleaning & Feature Engineering (`../notebooks/`)

* **Missing Value Imputation & Schema Standardization:** Isolated **37 null values** in `Review Rating` (`0.95%` of records), imputed them using category-level medians (`groupby('Category').transform('median')`), and normalized all column headers to `snake_case`.

  <details>
  <summary>Click to view Jupyter Notebook cleaning outputs (P1.1 – P1.3)</summary>
  <br>

  **Step 1.1 — Null Value Audit (`In [6]`):**
  ![Missing Value Audit](../images/P1.1.png)

  **Step 1.2 — Category-Level Median Imputation (`In [8]` – `Out[9]`):**
  ![Median Imputation](../images/P1.2.png)

  **Step 1.3 — Column Header Standardization (`In [16]` – `Out[17]`):**
  ![Schema Standardization](../images/P1.3.png)
  </details>

* **Feature Engineering:** Created equal-frequency quartile cohorts (`age_group` via `pd.qcut()`) and mapped categorical shopping cadences into standardized numeric day intervals (`purchase_frequency_days`).

  <details>
  <summary>Click to view Jupyter Notebook feature engineering outputs (P2.1 – P2.2)</summary>
  <br>

  **Step 2.1 — Purchase Frequency Interval Mapping (`In [27]`):**
  ![Frequency Mapping](../images/P2.1.png)

  **Step 2.2 — Mapped Cadence Verification (`In [28]`):**
  ![Frequency Preview](../images/P2.2.png)
  </details>

* **Redundancy Audit & MySQL Ingestion:** Verified 100% collinearity between `discount_applied` and `promo_code_used`, dropped the duplicate column, and ingested the cleaned 3,900-row table into **MySQL 8.0** (`customer_behavior.customer`) via `SQLAlchemy` and `.env` credentials.

  <details>
  <summary>Click to view collinearity check & column drop output (P3)</summary>
  <br>

  **Step 3 — Redundancy Drop & Validated 19-Column Schema (`In [30]` – `Out[35]`):**
  ![Redundancy Drop](../images/P3.png)
  </details>

### 2. Core MySQL Query Outputs (`../sql/customer_behavior.sql`)

| Q5: Subscriber vs. Non-Subscriber Spend | Q6: Top 5 Discount-Dependent Products |
| :---: | :---: |
| ![Q5 Subscriber Value](../images/q5_subscriber_value.png) | ![Q6 Discount Penetration](../images/q6_discount_penetration.png) |
| *Non-subscribers account for $170,436 (73.1%) of total revenue with virtually identical AOV ($59.87 vs. $59.49).* | *Hats (50.00%) and Sneakers (49.66%) rely heavily on discounts for nearly half of all unit volume.* |

| Q7: Customer Lifecycle Segmentation | Q8: Top 3 Products per Category (`ROW_NUMBER`) |
| :---: | :---: |
| ![Q7 Customer Segmentation](../images/q7_customer_segmentation.png) | ![Q8 Top Products](../images/q8_top_products_by_category.png) |
| *79.9% (3,116) of customers have >10 prior purchases, demonstrating strong baseline retention.* | *Blouse, Pants, and Jewelry tie as top volume drivers at 171 orders each.* |

### 3. Power BI Segment Drill-Downs (`../powerbi/`)

| Non-Subscribed Female Footwear Buyers (Express Shipping) | Subscribed Male Shoppers (Standard Shipping) |
| :---: | :---: |
| ![Filtered View 1](../images/PowerBI2.png) | ![Filtered View 2](../images/PowerBI3.png) |
| **31 customers** \| **$60.77 AOV** \| **3.89 Avg Rating** | **175 customers** \| **$60.44 AOV** \| **3.83 Avg Rating** |

---

## Strategic Recommendations

| Focus Area | Recommended Action | Expected Business Impact |
| :--- | :--- | :--- |
| **Subscription Conversion** | Launch an automated post-checkout subscription offer with Express shipping perks after a customer's 5th order. | Convert the **2,518 unsubscribed repeat buyers** into recurring members and lift adoption above **27%**. |
| **Promotional Governance** | Replace blanket 47%–50% promo codes on Hats, Sneakers, and Coats with tiered minimum-spend bundles (**$65+**) to unlock discounts. | Protect gross margins while capitalizing on the **839 high-spend discount buyers** willing to exceed store AOV. |
| **Merchandising & Fulfillment** | Feature category bestsellers (*Blouse, Pants, Jewelry, Jacket, Sandals*) and top-rated items (*Gloves* at **3.86**) alongside Express shipping prompts. | Lift conversion across high-revenue age brackets and capture the higher basket value (**$60.48** vs. **$58.46**) of Express delivery. |

---

*Return to the [Main Repository Overview](../README.md).*
