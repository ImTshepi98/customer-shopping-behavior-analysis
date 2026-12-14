# Customer Shopping Behavior & Loyalty Analytics

> **An end-to-end data analytics and business intelligence pipeline using Python, MySQL, and Power BI to uncover revenue drivers, promotional sensitivity, and customer loyalty patterns across 3,900 retail transactions.**

![Executive Power BI Dashboard](images/dashboard_overview.gif)

---

## Executive Summary & Key Findings

* **Overarching Business Question:** *"How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?"*
* **Total Revenue & Basket Benchmark:** Across **3,900 retail transactions**, gross revenue reached **$233,081.00** with an average order value (AOV) of **$59.76** (range: **$20–$100**) and an average customer review rating of **3.75 / 5.00**.
* **Demographic & Category Concentration:** Male shoppers generated **$157,890 (67.7%)** vs. **$75,191 (32.3%)** from female shoppers. By age cohort, **Young Adults** led revenue at **$62,143**, followed by Middle-aged (**$59,197**), Adult (**$55,978**), and Senior (**$55,763**). **Clothing** was the highest-volume category (**1,737 orders**).
* **Discount & Promo Dependency:** **43.0% (1,677/3,900)** of purchases used a discount, with **839 discount users** still spending above the **$59.76** storewide average. Heavy discount reliance appeared on **Hats (50.00%)**, **Sneakers (49.66%)**, and **Coats (49.07%)**.
* **Retention & Subscription Opportunity:** While **79.9% (3,116/3,900)** of customers qualify as **Loyal** (`>10` previous purchases), **72.4% (2,518/3,476)** of repeat buyers (`>5` purchases) remain unsubscribed—representing the single largest recurring-revenue conversion opportunity.

## Strategic Recommendations

| Focus Area | Recommended Action | Expected Business Impact |
| :--- | :--- | :--- |
| **Subscription Conversion** | Launch an automated post-checkout subscription offer with Express shipping perks after a customer's 5th order. | Convert the **2,518 unsubscribed repeat buyers** into recurring members and lift adoption above **27%**. |
| **Promotional Governance** | Replace blanket 47%–50% promo codes on Hats, Sneakers, and Coats with tiered minimum-spend bundles (**$65+**) to unlock discounts. | Protect gross margins while capitalizing on the **839 high-spend discount buyers** willing to exceed store AOV. |
| **Merchandising & Fulfillment** | Feature category bestsellers (*Blouse, Pants, Jewelry, Jacket, Sandals*) and top-rated items (*Gloves* at **3.86**) alongside Express shipping prompts. | Lift conversion across high-revenue age brackets and capture the higher basket value (**$60.48** vs. **$58.46**) of Express delivery. |

---

## Repository Structure & Deliverables

```text
customer-shopping-behavior-analysis/
├── data/
│   └── customer_shopping_behavior.csv                      # Raw transactional dataset (3,900 rows × 18 columns)
├── notebooks/
│   └── Customer_Shopping_Behaviour_Analysis.ipynb          # Python ETL, imputation, feature engineering & MySQL ingestion
├── sql/
│   └── customer_behavior.sql                               # 10 business intelligence queries in MySQL 8.0
├── powerbi/
│   └── customer_behavior_dashboard.pbix                    # Interactive Power BI Desktop report
├── report/
│   ├── Customer_Shopping_Behavior_Analysis_Report.pdf      # Formal executive analytics report
│   └── customer_shopping_behavior_presentation.pptx        # 12-slide stakeholder presentation deck
├── images/                                                 # Dashboard GIF, Power BI views, Python & SQL outputs
├── .env.example                                            # Environment variable template for local MySQL setup
├── .gitignore                                              # Excludes local credentials (.env) and cache artifacts
├── requirements.txt                                        # Python package dependencies
└── README.md                                               # Project documentation and executive summary
