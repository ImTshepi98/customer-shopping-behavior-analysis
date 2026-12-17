# Retail Customer Shopping Behavior Dataset (`data/`)

> Raw transactional dataset of **3,900 customer-level purchase records × 18 attributes**, covering demographics, product mix, promotional redemption, satisfaction ratings, and fulfillment preferences.

---

## Dataset Overview

* **File:** `customer_shopping_behavior.csv`
* **Granularity:** 1 row per unique customer (`Customer ID` 1–3,900), pairing the current transaction with cumulative historical orders (`Previous Purchases`).
* **Dimensions:** **3,900 rows × 18 columns**
* **Known Data Quality Issues:**
  * **37 missing values (`0.95%`)** exclusively in `Review Rating`.
  * **100% collinearity** between `Discount Applied` and `Promo Code Used`.
  * Both are resolved programmatically in [`../notebooks/Customer_Shopping_Behaviour_Analysis.ipynb`](../notebooks/Customer_Shopping_Behaviour_Analysis.ipynb) prior to MySQL ingestion.

---

## Data Dictionary (Raw Schema)

| # | Column Name | Type | Range / Values | Description |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `Customer ID` | Integer | `1`–`3,900` | Unique customer record identifier. |
| 2 | `Age` | Integer | `18`–`70` | Customer age at time of purchase. |
| 3 | `Gender` | String | `Male` (2,652), `Female` (1,248) | Customer gender classification. |
| 4 | `Item Purchased` | String | 25 unique items | Specific SKU purchased (e.g., *Blouse, Pants, Jewelry, Gloves, Hat*). |
| 5 | `Category` | String | `Clothing`, `Accessories`, `Footwear`, `Outerwear` | Broad product department for the purchased item. |
| 6 | `Purchase Amount (USD)` | Integer | `$20`–`$100` (Mean: `$59.76`) | Recorded net transaction spend in USD. |
| 7 | `Location` | String | 50 US states | State where the transaction occurred. |
| 8 | `Size` | String | `S`, `M`, `L`, `XL` | Selected apparel or footwear size. |
| 9 | `Color` | String | 25 unique colors | Selected color variant. |
| 10 | `Season` | String | `Spring`, `Summer`, `Fall`, `Winter` | Season associated with the transaction. |
| 11 | `Review Rating` | Float | `2.5`–`5.0` (Mean: `3.75`) | Post-purchase rating (**37 nulls** in raw file). |
| 12 | `Subscription Status` | String | `Yes` (1,053), `No` (2,847) | Active membership flag (`27.0%` subscribed). |
| 13 | `Shipping Type` | String | `Free Shipping`, `Standard`, `Express`, `Next Day Air`, `2-Day Shipping`, `Store Pickup` | Checkout delivery or fulfillment method. |
| 14 | `Discount Applied` | String | `Yes` (1,677), `No` (2,223) | Promotional discount flag (`43.0%` of transactions). |
| 15 | `Promo Code Used` | String | `Yes` (1,677), `No` (2,223) | Duplicate promo flag (*dropped during Python ETL*). |
| 16 | `Previous Purchases` | Integer | `1`–`50` | Cumulative historical order count prior to this transaction. |
| 17 | `Payment Method` | String | `PayPal`, `Credit Card`, `Cash`, `Debit Card`, `Venmo`, `Bank Transfer` | Checkout payment instrument. |
| 18 | `Frequency of Purchases` | String | `Weekly`, `Bi-Weekly`, `Fortnightly`, `Monthly`, `Quarterly`, `Every 3 Months`, `Annually` | Self-reported or observed shopping cadence. |

---

## Schema Changes Applied Downstream

When ingested into MySQL (`customer_behavior.customer`), the table moves from **18 raw columns → 19 cleaned columns**:

1. **Standardized Headers:** All columns converted to `snake_case` (e.g., `Purchase Amount (USD)` → `purchase_amount`).
2. **Imputed Nulls:** 37 missing values in `review_rating` filled with category-level medians.
3. **Engineered Features (+2):**
   * `age_group`: Equal-frequency age quartiles (*Young Adult*, *Adult*, *Middle-aged*, *Senior*).
   * `purchase_frequency_days`: Numeric day intervals mapped from `frequency_of_purchases` (e.g., *Weekly* = `7`, *Fortnightly* = `14`, *Monthly* = `30`, *Quarterly* = `90`, *Annually* = `365`).
4. **Redundancy Removed (−1):** Dropped `promo_code_used` after confirming 100% agreement with `discount_applied`.

---

← Back to the [Main Repository Overview](../README.md)
