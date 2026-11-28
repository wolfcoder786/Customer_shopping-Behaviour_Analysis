# 🛍️ Customer Shopping Behaviour Analysis

End-to-end data analysis project: cleaning and feature engineering in **Python**, business analysis in **PostgreSQL**, and an interactive dashboard in **Power BI**.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-SQL-336791)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458)

---

## 📌 Project Overview

This project analyses **3,900 retail transactions** to understand who buys what, how discounts, subscriptions and shipping affect spending, and which products and customer segments drive revenue. The goal is to turn raw shopping data into insights a business could act on.

## 🎯 Objectives

- Clean and prepare the raw data for analysis
- Engineer useful features (age groups, purchase frequency in days)
- Answer 10 business questions using SQL
- Visualise the findings in an interactive Power BI dashboard

## 🗂️ Repository Structure

```
├── customer_shopping_behavior.csv        # Raw dataset (3,900 rows, 18 columns)
├── Analysis_notebook.ipynb               # Data cleaning, feature engineering, load to PostgreSQL
├── businessanalysis.sql                  # 10 business-question SQL queries
├── Customer_Shopping_Behaviour.pbix      # Power BI dashboard
└── README.md
```

## 📊 Dataset

| Property | Value |
|---|---|
| Rows | 3,900 |
| Columns | 18 (19 after feature engineering) |
| Key fields | Customer ID, Age, Gender, Item Purchased, Category, Purchase Amount (USD), Location, Season, Review Rating, Subscription Status, Shipping Type, Discount Applied, Previous Purchases, Frequency of Purchases |

## 🔧 Workflow

### 1. Data Cleaning & Feature Engineering (Python)
- Loaded the CSV with **pandas** and inspected it with `info()`, `describe()` and null checks
- Found **37 missing `Review Rating` values** and filled them with the **median rating of each product category**
- Standardised column names to `snake_case` (e.g. `Purchase Amount (USD)` → `purchase_amount_usd`)
- Created **`age_group`** (Young Adult, Adult, Middle Aged, Senior) using quartile binning (`pd.qcut`)
- Created **`purchase_frequency_days`** by mapping text frequencies (Weekly, Monthly, Quarterly…) to numbers of days
- Found that `discount_applied` and `promo_code_used` are identical in all 3,900 rows, so dropped `promo_code_used` as redundant

### 2. Loading into PostgreSQL
- Connected with **SQLAlchemy + psycopg2** and loaded the cleaned DataFrame into a `customer` table using `df.to_sql()`

### 3. Business Analysis (SQL)
Ten questions answered using aggregations, subqueries, CTEs, `CASE` and window functions (`RANK() OVER (PARTITION BY ...)`):

| # | Question |
|---|---|
| 1 | Total revenue by gender |
| 2 | Customers who used a discount but still spent above the average |
| 3 | Top 5 products by average review rating |
| 4 | Average purchase amount: Standard vs Express shipping |
| 5 | Do subscribers spend more than non-subscribers? |
| 6 | Top 5 products by share of purchases with a discount |
| 7 | Customer segmentation: New / Returning / Loyal |
| 8 | Top 3 most purchased products within each category |
| 9 | Are repeat buyers (more than 5 previous purchases) more likely to subscribe? |
| 10 | Revenue contribution by age group |

### 4. Dashboard (Power BI)
An interactive dashboard (`Customer_Shopping_Behaviour.pbix`) visualising the key metrics above.

![Dashboard](images/dashboard.png)


## 💡 Key Findings

- **Total revenue is $233,081**, with an average order value of about **$59.76**.
- **Male customers generate about 68% of revenue** ($157,890 vs $75,191), but this is because they make up 68% of customers (2,652 vs 1,248). Average spend per purchase is nearly the same (~$59.54 male vs ~$60.25 female).
- **Subscribers do not spend more per purchase.** Average spend is ~$59.49 for subscribers vs ~$59.87 for non-subscribers. Subscribers are only 27% of customers (1,053 of 3,900).
- **Shipping type has little effect on spend.** Averages range from ~$58.46 (Standard) to ~$60.73 (2-Day).
- **Clothing is the top category** at $104,264 (45% of revenue), followed by Accessories ($74,200), Footwear ($36,093) and Outerwear ($18,524).
- **Discounts are applied to roughly half of purchases of the most-discounted products** (Hat 50%, Sneakers 49.7%, Coat 49.1%, Sweater 48.2%, Pants 47.4%).
- **Highest-rated products** are Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80) and Skirt (3.79), though the ratings are very close together.
- **Most customers are Loyal**: 3,116 Loyal, 701 Returning and only 83 New customers.
- **Revenue is spread evenly across age groups**, with Young Adults slightly ahead ($62,143).

> Recommendation: since subscribing does not increase spend per order, the subscription programme should be judged on retention and purchase frequency rather than order value. Growing the female customer base is the clearest revenue opportunity.

## 🛠️ Tech Stack

- **Python**: pandas, NumPy, matplotlib, seaborn
- **Database**: PostgreSQL, SQLAlchemy, psycopg2
- **BI tool**: Power BI
- **Environment**: Jupyter Notebook

## 🚀 How to Run

1. **Clone the repo**
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2-binary jupyter
   ```
3. **Create a PostgreSQL database** named `customer_behaviour`.
4. **Set your database credentials as environment variables** (never hard-code them):
   ```bash
   export PG_USER=postgres
   export PG_PASSWORD=your_password
   ```
5. **Run `Analysis_notebook.ipynb`** to clean the data and load the `customer` table.
6. **Run the queries** in `businessanalysis.sql` using pgAdmin, psql or DBeaver.
7. **Open `Customer_Shopping_Behaviour.pbix`** in Power BI Desktop.


## 👤 Author

**Sadiq Irfan Alam**
B.Tech CSE, KIIT University, Bhubaneswar
GitHub: [@wolfcoder786](https://github.com/wolfcoder786) · LinkedIn: [Sadiq Irfan Alam](https://www.linkedin.com/in/sadiq-irfan-alam-206404259/)
