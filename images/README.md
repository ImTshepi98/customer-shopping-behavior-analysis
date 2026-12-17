# Visual Assets & Output Screenshots (`images/`)

> **Directory of all static screenshots, animated dashboard walkthroughs, Python preprocessing outputs, and MySQL query results referenced across the repository's documentation.**

---

## Asset Index

### 1. Power BI Dashboard Previews
| File | Type | Description | Where Used |
| :--- | :---: | :--- | :--- |
| `dashboard_overview.gif` | GIF | Animated walkthrough of the interactive Power BI dashboard. | Main `README.md` hero preview |
| `PowerBI1.png` | PNG | Unfiltered executive overview showing storewide KPIs (**3,900 customers**, **$59.76 AOV**, **3.75 avg rating**). | Main `README.md`, `report/README.md` |
| `PowerBI2.png` | PNG | Filtered cohort view: *Non-Subscribed Female Footwear Buyers (Express Shipping)*. | Main `README.md`, `report/README.md` |
| `PowerBI3.png` | PNG | Filtered cohort view: *Subscribed Male Shoppers (Standard Shipping)*. | Main `README.md`, `report/README.md` |

### 2. Python Preprocessing & Feature Engineering Outputs (`../notebooks/`)
| File | Notebook Step | Description |
| :--- | :--- | :--- |
| `P1.1.png` | Null Value Audit (`In [6]`) | Identifies **37 missing values (`0.95%`)** in `Review Rating`. |
| `P1.2.png` | Median Imputation (`In [8]`) | Verifies category-level median imputation with zero remaining nulls. |
| `P1.3.png` | Schema Standardization (`In [16]`) | Shows normalized `snake_case` column headers across the dataset. |
| `P2.1.png` | Frequency Mapping (`In [27]`) | Maps categorical shopping cadences to numeric day intervals (`purchase_frequency_days`). |
| `P2.2.png` | Frequency Verification (`In [28]`) | Previews the newly mapped `purchase_frequency_days` column. |
| `P3.png` | Redundancy Drop (`In [30]`) | Confirms 100% collinearity and drops duplicate `promo_code_used` column. |

### 3. MySQL Analytical Query Outputs (`../sql/`)
| File | Query | Description |
| :--- | :---: | :--- |
| `q5_subscriber_value.png` | **Q5** | Subscriber vs. non-subscriber total revenue, customer count, and AOV comparison. |
| `q6_discount_penetration.png` | **Q6** | Top 5 products ranked by discount penetration rate (*Hat* at **50.00%** down to *Pants* at **47.37%**). |
| `q7_customer_segmentation.png` | **Q7** | Customer lifecycle counts (**Loyal:** 3,116, **Returning:** 701, **New:** 83). |
| `q8_top_products_by_category.png` | **Q8** | Top 3 most ordered items per category using `ROW_NUMBER()`. |

---

## Naming Convention

* **Power BI:** `PowerBI<view_number>.png` and `dashboard_overview.gif`
* **Python Steps:** `P<stage>.<substep>.png` (sequentially matching notebook execution order)
* **SQL Outputs:** `q<query_number>_<short_topic>.png` (matching [`../sql/customer_behavior.sql`](../sql/customer_behavior.sql))

---

← Back to the [Main Repository Overview](../README.md)

