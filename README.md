# Luxury Hair Retail: Sales, Inventory & Customer Dashboard

A 3-page Power BI dashboard built on a messy, simulated 11-table retail dataset. I cleaned the data in SQL Server, modelled it, wrote the DAX measures and designed the pages.

## Dashboard Pages
### 1. Sales Performance
![Sales Performance](Screenshots/sales-performance.png)

### 2. Products, Returns & Inventory
![Products and Inventory](Screenshots/products-inventory.png)

### 3. Customer Analysis & Acquisition
![Customer Analysis](Screenshots/customer-analysis.png)
   
## Business Questions
A luxury hair retailer wants to know:

- What products are selling best across (textures, lengths and lace types), and where and when are sales highest?
- Which products should be restocked first, and in which stores?
- Which customer acquisition channels generate the most revenue?
## The data
- Simulated retail data, **Jan 2024 to Oct 2026**, in USD
- 11 tables: customers, orders, order_items, products, inventory, stores, employees, plus lookups for wig_types, textures, lace_types and suppliers
- Delivered in a deliberately messy state (duplicates, mixed formats, blanks, impossible values, broken keys)
- After cleaning: 400 customers, 6,394 orders, 8,345 order lines, 110 products, 770 stock records, 7 stores
## Tools
SQL Server (SSMS) for cleaning, Power BI for modelling and dashboards, DAX for measures.

## Data cleaning (SQL Server)
I preserved all raw tables (`Raw_` tables) and performed cleaning on separate working copies to maintain data traceability.

| Table | Data Quality Issues Identified | Cleaning Actions |
|---|---|---|
| `stores` | Inconsistent city casing and missing state values | Standardised case and populated missing state values using city information. |
| `products` | Names in capitals with extra spaces, `$` in prices and `N/A` costs | Standardised product names, removed `$` and converted prices to decimal, leaving unknown costs as NULL. |
| `customers` | Mixed name casing, 12 variations of 5 acquisition channels, 4 date formats, invalid emails and 15 duplicate customers | Trimmed and capitalised names, consolidated acquisition channels, converted dates using `TRY_CONVERT`, corrected email formats and removed duplicates after checking raw email records. |
| `orders` | Payment and status variations, mixed date formats, 120 duplicate orders, 38 impossible dates (1900 and 2030), and missing customer and employee IDs | Standardised values, converted dates, removed duplicates, set impossible dates to NULL and flagged them, retaining missing IDs as NULL. |
| `order_items` | Negative, zero and blank quantities, discounts on two scales, zero prices, invalid product IDs, orphan records and 60 duplicate lines | Flagged quantity issues before correcting signs, standardised discount scales, restored prices using `products`, flagged orphan records, removed duplicates and calculated `line_revenue`. |
| `inventory` | Negative and missing stock values | Flagged negative values before applying `ABS()`, retained missing values as NULL and added a stock status column. |

Decision rule: if the right value can be recovered from another table, fix it. If it can't, flag it and leave it out of the relevant calculation. I never guessed a value, and I kept real sales rather than deleting them.

## Data model

order_items sits at the centre of the sales model, connecting to Orders and products. Orders connects to customers, Stores and Employees. products connects to the wig type, texture, lace type and supplier lookups. Inventory connects to products and Stores. That gives 11 one-to-many relationships with single-direction filtering.

## Dashboard pages

A custom navigation menu links the three pages.

 1. **Sales Performance**: Total Revenue ($3.78M), Actual Revenue ($3.49M, completed orders only), 6,394 orders, average order value ($590.96), units sold, return rate (5.07%). Order status, revenue over time, and revenue by store, texture and lace type. Slicers: year, store, texture.

2. **Products, Returns & Inventory**: Returned revenue ($197K), 5,191 stock units, 110 products, 166 low-stock and 45 sold-out lines. Top 10 products, revenue by length, low stock by store, and a replenishment alerts table.

3. **Customer Analysis & Acquisition**: Purchasing customers (400), orders and revenue per customer, top acquisition channel. Customers and revenue by channel, signups by year, top 10 customers.

## What the simulated data shows

### Sales Performance
- The Online store generated the highest revenue ($831K), representing approximately 22% of total revenue.
- Donor Bone Straight was the highest-earning texture, generating $1.6M (approximately 42% of sales).
- 28-inch and 34-inch wigs generated the highest revenue.
- Revenue peaked in November and December, averaging approximately $172K per month.
- 360 HD was the highest-earning lace type.
- TikTok generated the highest customer count and revenue.

### Products, Returns & Inventory
- Chicago Loop recorded the highest number of low-stock lines (29).
- Online and Miami had the highest numbers of sold-out lines, at 11 and 10 respectively.

### Customer Analysis & Acquisition
- TikTok generated the highest customer count (88) and revenue ($812K).
- Walk-in customers generated the second-highest revenue among acquisition channels.
- Customer sign-ups peaked in 2021, declined to 62 in 2022, and increased to 76 in 2023.
- The top 10 customers contributed approximately $326K in revenue, with Nia Okoro ranking first.

## Business Recommendations

- **Strengthen the Online sales channel:** Explore opportunities to improve sales performance in the highest-revenue store.
- **Prioritize inventory replenishment:** Reorder the 45 sold-out inventory lines, starting with products showing the strongest sales demand.
- **Review store-level stock:** Investigate low-stock levels at Chicago Loop and prioritize replenishment where appropriate.
- **Plan seasonal inventory:** Increase stock of Bone Straight wigs, particularly 28-inch and 34-inch lengths, ahead of the November and December sales peak.
- **Promote high-performing products:** Give greater promotional attention to 360 HD lace and other strong-selling product categories.
**Strengthen TikTok marketing:** Prioritize TikTok campaigns given its leading contribution to customer acquisition and revenue.
- **Develop the walk-in channel:** Explore ways to attract more walk-in customers and encourage repeat purchases.
- **Improve customer retention:** Introduce VIP rewards and personalized offers to encourage repeat purchases among high-value customers.

## Limitations

- **Simulated data:** The dataset is fictional, and some patterns, such as Bone Straight being the leading texture, were intentionally built into it. Findings should not be interpreted as actual retail market performance.
- **Customer behaviour:** Orders were assigned to customers randomly, resulting in unrealistically high repeat-purchase figures. Customer retention findings should therefore be interpreted with caution.
- **Inventory snapshot:** Inventory represents a single point in time, so the Year slicer does not apply to inventory figures.
- **Missing stock records:** Inventory lines with no recorded stock count are excluded from low-stock and sold-out figures.
  
## Next Steps

- **Time intelligence:** Create a dedicated date table to support year-on-year revenue comparisons and more detailed time-based analysis.
- **Python data cleaning:** Redo the SQL cleaning process using Python and pandas as an alternative data-cleaning workflow.
- **Returns analysis:** Expand the analysis to investigate return patterns by product and store, and locations with higher return activity.
  
## Skills Demonstrated

- **SQL:** Data cleaning and validation using CTEs, window functions, JOINs, CASE statements and TRY_CONVERT.
- **Data Modelling:** Relational data modelling and relationship management.
- **DAX:** CALCULATE, FILTER, DIVIDE, IF, SWITCH, VAR and RETURN; creating calculated measures and KPIs.
- **Power BI:** Interactive dashboard design, data visualisation, slicers and reporting.
- **Documentation:** Recording data quality issues, cleaning decisions, findings and business recommendations.
  
## Repository contents

- `/sql`: SQL scripts for data cleaning and validation.
- `/screenshots`: Screenshots of the three Power BI dashboard pages.
- `README.md`: Project overview, methodology, findings and recommendations.

## About me

Eberechi | Data analyst | SQL, Power BI, Excel | Clinical data experience LinkedIn: [www.linkedin.com/in/eberechi-rufus-62a42b380]
