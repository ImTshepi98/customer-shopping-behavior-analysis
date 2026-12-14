# Customer Shopping Behavior & Loyalty Analytics

**An end-to-end data analytics and business intelligence project using Python, MySQL, and Power BI to uncover revenue drivers, promotional sensitivity, purchasing patterns, and customer loyalty opportunities across 3,900 retail transactions.**

<p align="center">
  <img src="images/dashboard_overview.gif" alt="Animated Power BI Dashboard Walkthrough" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/SQL-Analytics-CC2927?logo=microsoftsqlserver&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/Power%20BI-Business%20Intelligence-F2C811?logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
</p>

---

## 1. Executive Summary

### Business Problem

Retail businesses generate substantial transactional data, but extracting actionable insights from customer purchasing patterns, promotional activities, and loyalty behaviour remains a challenge.

This project develops an end-to-end analytics pipeline to investigate customer shopping behaviour, identify revenue drivers, evaluate discount usage, and uncover opportunities to improve customer engagement and subscription adoption.

**Overarching Business Question:**

*How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?*

### Key Findings

| Business Metric | Analytical Finding |
|---|---:|
| Total Transactions | 3,900 |
| Total Revenue | $233,081.00 |
| Average Order Value | $59.76 |
| Average Customer Review | 3.75 / 5.00 |
| Discounted Purchases | 1,677 (43.0%) |
| High-Spending Discount Users | 839 |
| Loyal Customers | 3,116 (79.9%) |
| Unsubscribed Repeat Buyers | 2,518 (72.4%) |

### Revenue and Customer Demographics

- Male shoppers generated **$157,890 (67.7%)** of total revenue, compared with **$75,191 (32.3%)** from female shoppers.
- Young Adults generated the highest age-cohort revenue at **$62,143**, followed by Middle-aged customers at $59,197, Adults at $55,978, and Seniors at $55,763.
- Clothing was the highest-volume category, accounting for **1,737 orders**.

### Promotional Behaviour

- **43.0% of purchases** involved discounts.
- Of the 1,677 discounted purchases, 839 exceeded the storewide AOV of $59.76.
- Hats (50.00%), Sneakers (49.66%), and Coats (49.07%) showed particularly high discount usage.

### Customer Loyalty and Subscription Opportunities

- **79.9% (3,116/3,900)** of customers qualified as loyal under the project's definition of more than 10 previous purchases.
- **72.4% (2,518/3,476)** of repeat buyers with more than five previous purchases remained unsubscribed.
- This identifies a potential opportunity to improve subscription adoption through targeted customer engagement.

---

## 2. Strategic Business Recommendations

| Focus Area | Recommended Action | Expected Business Impact |
|---|---|---|
| Subscription Conversion | Introduce targeted post-checkout subscription offers with Express Shipping benefits after a customer's fifth purchase. | Increase subscription adoption among eligible repeat buyers. |
| Promotional Governance | Investigate replacing blanket discounts on Hats, Sneakers, and Coats with tiered minimum-spend promotions. | Encourage higher basket values while protecting potential margins. |
| Merchandising | Prioritise high-performing products such as Blouse, Pants, Jewelry, Jacket, and Sandals. | Improve product visibility and merchandising effectiveness. |
| Fulfilment Strategy | Investigate differences in spending behaviour between Express and Standard shipping customers. | Identify opportunities to improve customer experience and basket value. |

*These recommendations are analytical proposals. Their actual business impact would need to be evaluated through controlled experiments and subsequent performance monitoring.*

---

## 3. Business Questions and Analytical Objectives

The analysis addresses the following business questions:

| Area | Business Question |
|---|---|
| Revenue Performance | Which product categories and customer segments generate the most revenue? |
| Customer Demographics | How does purchasing behaviour vary across age groups and genders? |
| Product Performance | Which products are the strongest performers within each category? |
| Promotional Effectiveness | How frequently are discounts used, and which products demonstrate the highest discount dependency? |
| Customer Loyalty | How can customers be segmented according to their purchasing history? |
| Subscription Adoption | How does spending behaviour differ between subscribers and non-subscribers? |
| Shipping Behaviour | How do purchasing patterns differ across shipping preferences? |

---

## 4. Technology Stack

| Technology | Application |
|---|---|
| Python | Data preparation, exploratory analysis, feature engineering and ETL. |
| Pandas | Data manipulation, cleaning and transformation. |
| NumPy | Numerical operations and analytical calculations. |
| Jupyter Notebook | Interactive analytical workflow and documentation. |
| MySQL 8.0 | Relational data storage and analytical querying. |
| SQL | Business intelligence queries, aggregations and customer segmentation. |
| SQLAlchemy | Python-to-MySQL database connectivity. |
| PyMySQL | MySQL database driver. |
| python-dotenv | Environment variable and credential management. |
| Power BI | Interactive dashboards and business intelligence reporting. |
| DAX | Measures and analytical calculations within Power BI. |
| Power Query | Data transformation and preparation within Power BI. |

---

## 5. Project Methodology

The project follows an end-to-end analytical workflow, from raw transactional data to business intelligence reporting.

### Stage 1: Data Acquisition and Exploration

**Tool:** Python, Pandas and Jupyter Notebook

- Imported the raw customer shopping behaviour dataset.
- Examined dataset dimensions, column names and data types.
- Conducted an initial data quality assessment.
- Investigated missing values and inconsistencies.
- Identified variables requiring transformation and preparation.

**Dataset:** 3,900 records × 18 columns.

### Stage 2: Data Cleaning and Preparation

**Tool:** Python, Pandas and NumPy

Key preparation activities included:

**Missing Value Analysis**

Identified 37 missing customer review ratings and applied category-level median imputation.

![Null Value Audit](images/P1.1.png)

**Imputation Verification**

Verified that missing review ratings were replaced using the corresponding product category median.

![Category Median Imputation Verification](images/P1.2.png)

**Column Standardisation**

Standardised column headers using snake_case naming conventions to improve consistency and maintainability.

![Column Header Standardisation](images/P1.3.png)

**Feature Engineering**

Transformed purchase frequency descriptions into numerical day intervals through a mapping process.

![Purchase Frequency Interval Mapping](images/P2.1.png)

![Mapped Purchase Frequency Preview](images/P2.2.png)

**Feature Selection and Collinearity**

Investigated the relationship between promotional variables and removed `promo_code_used` following the collinearity assessment.

![Promotional Variable Collinearity Assessment](images/P3.png)

### Stage 3: Database Ingestion

**Tool:** Python, SQLAlchemy and MySQL

- Established a connection between Python and MySQL.
- Configured database credentials using environment variables.
- Ingested the prepared transactional dataset into MySQL.
- Prepared the database for structured analytical queries.

### Stage 4: SQL Business Intelligence Analysis

**Tool:** MySQL 8.0

Developed 10 analytical SQL queries to investigate customer spending, promotional behaviour, product performance and customer loyalty.

The queries address:

- Revenue and purchasing performance.
- Customer purchasing behaviour.
- Subscriber versus non-subscriber spending.
- Discount penetration across product categories.
- Customer lifecycle segmentation.
- Top-performing products within each category.

Selected query outputs are presented below.

#### Q5: Subscriber vs. Non-Subscriber Spending

![Subscriber Value Analysis](images/q5_subscriber_value.png)

#### Q6: Discount Penetration Across Products

![Discount Penetration Analysis](images/q6_discount_penetration.png)

#### Q7: Customer Lifecycle Segmentation

![Customer Segmentation Analysis](images/q7_customer_segmentation.png)

#### Q8: Top Products by Category

![Top Products by Category](images/q8_top_products_by_category.png)

See the complete SQL implementation: [customer_behavior.sql](sql/customer_behavior.sql).

### Stage 5: Power BI Dashboard Development

**Tool:** Microsoft Power BI

Developed an interactive dashboard to communicate the project's key business findings.

The dashboard provides an overview of:

- Revenue and average order value.
- Customer demographics.
- Product category performance.
- Discount and promotional behaviour.
- Customer subscription and loyalty patterns.
- Shipping preferences.

#### Executive Dashboard

![Power BI Executive Dashboard](images/PowerBI1.png)

#### Interactive Filtering: Female Customers

The following view demonstrates filtering by Female, Footwear, Express Shipping and Non-Subscriber.

![Filtered Power BI Dashboard - Female Customers](images/PowerBI2.png)

#### Interactive Filtering: Male Customers

The following view demonstrates filtering by Male, Standard Shipping and Subscriber.

![Filtered Power BI Dashboard - Male Customers](images/PowerBI3.png)

**Dashboard deliverable:** [Open Power BI Desktop Report](powerbi/customer_behavior_dashboard.pbix).

---

## 6. Repository Structure

```text
customer-shopping-behavior-analysis/
│
├── data/
│   └── customer_shopping_behavior.csv
│
├── notebooks/
│   └── Customer_Shopping_Behaviour_Analysis.ipynb
│
├── sql/
│   └── customer_behavior.sql
│
├── powerbi/
│   └── customer_behavior_dashboard.pbix
│
├── report/
│   ├── Customer_Shopping_Behavior_Analysis_Report.pdf
│   ├── customer_shopping_behavior_presentation.pptx
│   └── README.md
│
├── images/
│   ├── dashboard_overview.gif
│   ├── PowerBI1.png
│   ├── PowerBI2.png
│   ├── PowerBI3.png
│   ├── P1.1.png
│   ├── P1.2.png
│   ├── P1.3.png
│   ├── P2.1.png
│   ├── P2.2.png
│   ├── P3.png
│   ├── q5_subscriber_value.png
│   ├── q6_discount_penetration.png
│   ├── q7_customer_segmentation.png
│   └── q8_top_products_by_category.png
│
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 7. Getting Started

### Prerequisites

Ensure the following software is installed:

- Python 3.10 or later.
- MySQL Server 8.0.
- MySQL Workbench (recommended).
- Jupyter Notebook or JupyterLab.
- Microsoft Power BI Desktop (for the `.pbix` dashboard).

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd customer-shopping-behavior-analysis
```

### Step 2: Create a Python Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux/macOS:**

```bash
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure MySQL Credentials

Create a local `.env` file using `.env.example` as a template.

```env
DB_USER=your_mysql_username
DB_PASSWORD=your_mysql_password
DB_HOST=localhost
DB_PORT=3306
DB_NAME=customer_behavior
```

Ensure MySQL Server is running and the configured database exists, or follow the database setup implemented in the notebook.

### Step 5: Execute the Python Notebook

Open:

`notebooks/Customer_Shopping_Behaviour_Analysis.ipynb`

Run the notebook cells sequentially to execute the data preparation, feature engineering and database ingestion workflow.

### Step 6: Execute the SQL Queries

Open:

`sql/customer_behavior.sql`

Connect to the configured MySQL database and execute the analytical queries.

### Step 7: Explore the Power BI Dashboard

Open:

`powerbi/customer_behavior_dashboard.pbix`

Use Power BI Desktop to explore the report and its interactive filters.

---

## 8. Project Deliverables

| Deliverable | Description | Access |
|---|---|---|
| Raw Dataset | Original customer shopping transactions. | [CSV Dataset](data/customer_shopping_behavior.csv) |
| Python Notebook | Data cleaning, transformation, feature engineering and ingestion. | [Jupyter Notebook](notebooks/Customer_Shopping_Behaviour_Analysis.ipynb) |
| SQL Queries | Ten business intelligence queries. | [SQL Script](sql/customer_behavior.sql) |
| Power BI Dashboard | Interactive customer shopping behaviour dashboard. | [Power BI Report](powerbi/customer_behavior_dashboard.pbix) |
| Executive Report | Formal analytical findings and recommendations. | [PDF Report](report/Customer_Shopping_Behavior_Analysis_Report.pdf) |
| Presentation | Twelve-slide stakeholder presentation. | [PowerPoint Presentation](report/customer_shopping_behavior_presentation.pptx) |
| Report Documentation | Additional report documentation and findings. | [Report README](report/README.md) |

---

## 9. Dataset and Data Limitations

The project uses a transactional customer shopping behaviour dataset containing 3,900 records and 18 original columns.

The analysis is subject to the following considerations:

- Findings represent the available dataset and may not generalise to a broader retail population.
- Historical purchasing behaviour does not necessarily predict future customer behaviour.
- Observational analysis identifies associations and patterns but does not independently establish causation.
- Proposed subscription and promotional interventions require further testing to establish their actual commercial impact.
- Customer loyalty classifications depend on the purchase-history thresholds defined in this project.

---

## 10. Future Improvements

Potential extensions to the project include:

- RFM (Recency, Frequency and Monetary) customer segmentation.
- Customer lifetime value estimation.
- Cohort-based customer retention analysis.
- Predictive customer churn modelling.
- A/B testing of promotional and subscription strategies.
- Automated ETL execution and data quality monitoring.

---

## 11. Executive Reports and Presentations

The project includes additional stakeholder-facing deliverables:

- [Download the Executive Analytics Report](report/Customer_Shopping_Behavior_Analysis_Report.pdf)
- [View the Stakeholder Presentation](report/customer_shopping_behavior_presentation.pptx)

For further information about the executive report and its findings, see [Report Documentation](report/README.md).

---

## 12. Configuration and Security

The repository includes configuration templates and dependency management files.

- `.env.example`: Documents the environment variables required for MySQL connectivity.
- `.gitignore`: Excludes local credentials, virtual environments and temporary cache files.
- `requirements.txt`: Lists the Python dependencies required to reproduce the analytical workflow.

**Security note:** Actual database credentials are stored locally in `.env` and must never be committed to version control.

---

## 13. Conclusion

This project demonstrates an end-to-end approach to retail customer analytics, integrating Python-based data preparation, MySQL analytical querying and Power BI business intelligence reporting.

By examining customer demographics, product performance, promotional behaviour and purchasing history, the analysis identifies actionable opportunities for improving customer engagement, evaluating promotional strategies and strengthening subscription adoption.

The project demonstrates how transactional data can be transformed into structured business intelligence to support evidence-based decision-making.

