# MySQL Analytical Queries (`sql/`)

> **Production MySQL 8.0 query suite (`customer_behavior.sql`) answering 10 core commercial questions across revenue distribution, promotional sensitivity, fulfillment lift, product satisfaction, and customer lifecycle retention.**

![Q7 Customer Lifecycle Segmentation](../images/q7_customer_segmentation.png)

---

## Database & Table Schema

* **Script:** `customer_behavior.sql`
* **Target Database:** `customer_behavior`
* **Target Table:** `customer` (**3,900 rows × 19 cleaned columns**, ingested via Python `SQLAlchemy` from [`../notebooks/Customer_Shopping_Behaviour_Analysis.ipynb`](../notebooks/Customer_Shopping_Behaviour_Analysis.ipynb))
* **SQL Concepts Demonstrated:** Aggregations (`SUM`, `AVG`, `COUNT`), Scalar Subqueries, Conditional Logic (`CASE WHEN`), Common Table Expressions (`CTEs`), Window Functions (`ROW_NUMBER() OVER (PARTITION BY ...)`), and Percentage Penetration Calculations.

---

## Index of Business Intelligence Queries

| Query | Business Question | Key SQL Techniques | Summary of Analytical Output |
| :---: | :--- | :--- | :--- |
| **Q1** | **Total Revenue by Gender** | `GROUP BY`, `SUM()` | **Male:** **$157,890** (67.7%) \| **Female:** **$75,191** (32.3%). |
| **Q2** | **High-Spend Discount Buyers** | Scalar Subquery (`WHERE >= (SELECT AVG...)`) | Identified **839 discounted transactions** with spend $\ge$ **$59.76** (storewide AOV). |
| **Q3** | **Top 5 Highest-Rated Products** | `ROUND(AVG())`, `ORDER BY DESC`, `LIMIT 5` | **Gloves** (`3.86`), **Sandals** (`3.84`), **Boots** (`3.82`), **Hat** (`3.80`), **Skirt** (`3.78`). |
| **Q4** | **Express vs. Standard Shipping AOV** | `WHERE IN`, `GROUP BY`, `AVG()` | **Express** averaged **$60.48** vs. **$58.46** for **Standard** (+**$2.02** basket lift). |
| **Q5** | **Subscribers vs. Non-Subscribers** | `COUNT()`, `ROUND(AVG())`, `SUM()` | **Non-Subscribers:** **$170,436** revenue (**$59.87** AOV / $N=2,847$) \| **Subscribers:** **$62,645** revenue (**$59.49** AOV / $N=1,053$). |
| **Q6** | **Top 5 Discount-Dependent Products** | `SUM(CASE WHEN ...)`, Percentage Ratio | **Hat** (`50.00%`), **Sneakers** (`49.66%`), **Coat** (`49.07%`), **Sweater** (`48.17%`), **Pants** (`47.37%`). |
| **Q7** | **Customer Lifecycle Segmentation** | `WITH` (CTE) + `CASE WHEN` | **Loyal** (`>10` orders): **3,116** (79.9%) \| **Returning** (`2–10`): **701** (18.0%) \| **New** (`1`): **83** (2.1%). |
| **Q8** | **Top 3 Most Purchased Items per Category** | `WITH` (CTE) + `ROW_NUMBER() OVER(PARTITION BY)` | **Accessories:** Jewelry (`171`), Sunglasses (`161`), Belt (`161`) • **Clothing:** Blouse (`171`), Pants (`171`), Shirt (`169`) • **Footwear:** Sandals (`160`), Shoes (`150`), Sneakers (`145`) • **Outerwear:** Jacket (`163`), Coat (`161`). |
| **Q9** | **Repeat Buyers & Subscription Propensity** | `WHERE previous_purchases > 5`, `GROUP BY` | Among **3,476 repeat buyers**, **2,518 (72.4%)** are unsubscribed vs. **958 (27.6%)** subscribed. |
| **Q10** | **Revenue Contribution by Age Group** | `GROUP BY`, `SUM()`, `ORDER BY DESC` | **Young Adult:** **$62,143** • **Middle-aged:** **$59,197** • **Adult:** **$55,978** • **Senior:** **$55,763**. |

---

## Featured Query Output Previews

| Q5: Subscriber vs. Non-Subscriber Economics | Q6: Top 5 Discount-Dependent Products |
| :---: | :---: |
| ![Q5 Output](../images/q5_subscriber_value.png) | ![Q6 Output](../images/q6_discount_penetration.png) |

| Q7: Customer Lifecycle Segmentation | Q8: Top 3 Products per Category (`ROW_NUMBER`) |
| :---: | :---: |
| ![Q7 Output](../images/q7_customer_segmentation.png) | ![Q8 Output](../images/q8_top_products_by_category.png) |

---

## How to Run (`sql/customer_behavior.sql`)

1. Ensure the `customer_behavior.customer` table has been populated by running [`../notebooks/Customer_Shopping_Behaviour_Analysis.ipynb`](../notebooks/Customer_Shopping_Behaviour_Analysis.ipynb).
2. Open **MySQL Workbench** (or any MySQL 8.0+ client) and connect to your local server.
3. Open `sql/customer_behavior.sql`, select the `customer_behavior` schema (`USE customer_behavior;`), and execute the script to reproduce all 10 result sets.

---

*Return to the [Main Repository Overview](../README.md).*
