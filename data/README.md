# Retail Customer Shopping Behavior Dataset (`data/`)

> **Raw transactional dataset containing 3,900 customer-level purchase records across 18 attributes—capturing demographics, product preferences, promotional sensitivity, review ratings, and fulfillment behavior.**

---

## Dataset Overview

* **File:** `customer_shopping_behavior.csv`
* **Granularity:** 1 row per unique customer (`Customer ID` 1–3,900), recording their current transaction alongside cumulative historical order counts (`Previous Purchases`).
* **Dimensions:** **3,900 rows × 18 columns**
* **Data Quality Note:** The raw CSV contains **37 missing values (`0.95%`)** exclusively in `Review Rating`, and **100% collinearity** between `Discount Applied` and `Promo Code Used`. Both issues are resolved programmatically in [`../notebooks/Customer_Shopping_Behaviour_Analysis.ipynb`](../notebooks/Customer_Shopping_Behaviour_Analysis.ipynb) prior to MySQL ingestion.

---

## Data Dictionary (Raw Schema)

| # | Column Name | Data Type | Range / Unique Values | Description |
| :---: | :--- | :--- | :--- | :--- |
| **1** | `Customer ID` | Integer | `1` – `3,900` | Unique identifier for each customer record. |
| **2** | `Age` | Integer | `18` – `70` years | Customer age at the time of purchase. |
| **3** | `Gender` | String | `Male` (2,652), `Female` (1,248) | Customer gender classification. |
| **4** | `Item Purchased` | String | 25 unique products | Specific retail item purchased (e.g., *Blouse, Pants, Jewelry, Gloves, Hat*). |
| **5** | `Category` | String | `Clothing`, `Accessories`, `Footwear`, `Outerwear` | Broad product department grouping the purchased SKU. |
| **6** | `Purchase Amount (USD)` | Integer | `$20` – `$100` (Mean: `$59.76`) | Recorded net transaction spend in US Dollars. |
| **7** | `Location` | String | 50 US states | Geographic state where the transaction occurred. |
| **8** | `Size` | String | `S`, `M`, `L`, `XL` | Apparel or footwear size selected. |
| **9** | `Color` | String | 25 unique colors | Color variant of the purchased item. |
| **10** | `Season` | String | `Spring`, `Summer`, `Fall`, `Winter` | Season associated with the transaction. |
| **11** | `Review Rating` | Float | `2.5` – `5.0` (Mean: `3.75`) | Post-purchase satisfaction score (**37 nulls** in raw file). |
| **12** | `Subscription Status` | String | `Yes` (1,053), `No` (2,847) | Indicates whether the customer holds an active membership (`27.0%` subscribed). |
| **13** | `Shipping Type` | String | `Free Shipping`, `Standard`, `Express`, `Next Day Air`, `2-Day Shipping`, `Store Pickup` | Delivery or fulfillment option selected at checkout. |
| **14** | `Discount Applied` | String | `Yes` (1,677), `No` (2,223) | Indicates whether a promotional discount was applied (`43.0%` of transactions). |
| **15** | `Promo Code Used` | String | `Yes` (1,677), `No` (2,223) | Duplicate indicator of promotional redemption (dropped during Python ETL). |
| **16** | `Previous Purchases` | Integer | `1` – `50` orders | Cumulative count of historical orders placed by the customer prior to this record. |
| **17** | `Payment Method` | String | `PayPal`, `Credit Card`, `Cash`, `Debit Card`, `Venmo`, `Bank Transfer` | Payment instrument used to complete checkout. |
| **18** | `Frequency of Purchases` | String | `Weekly`, `Bi-Weekly`, `Fortnightly`, `Monthly`, `Quarterly`, `Every 3 Months`, `Annually` | Self-reported or observed shopping cadence. |

---

## Transformations Applied Downstream (`../notebooks/`)

When loaded into MySQL (`customer_behavior.customer`), the raw schema expands from **18 columns to 19 columns**:
1. **Standardized Headers:** All columns converted to `snake_case` (e.g., `Purchase Amount (USD)` $\rightarrow$ `purchase_amount`).
2. **Imputed Missing Ratings:** The 37 null values in `review_rating` are filled using category-level medians.
3. **Engineered Features Added:**
   * `age_group`: Equal-frequency quartile cohorts (*Young Adult*, *Middle-aged*, *Adult*, *Senior*).
   * `purchase_frequency_days`: Numeric day interval mapped from `frequency_of_purchases` (e.g., *Weekly* = `7`, *Fortnightly* = `14`, *Monthly* = `30`, *Quarterly* = `90`, *Annually* = `365`).
4. **Redundancy Removed:** `promo_code_used` is dropped after verifying 100% agreement with `discount_applied`.

---

*Return to the [Main Repository Overview](../README.md).*
