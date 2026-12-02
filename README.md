# SWYNEX Final Data Analytics Project: Superstore Sales Case Study

An end-to-end analytics project covering data cleaning, exploratory analysis, an interactive dashboard and business recommendations. Completed as **Task 4** of the SWYNEX Technologies Data Analytics internship.

## 1. Problem Statement
A retail business (Superstore) sells furniture, office supplies and technology across four US regions. Sales are growing, but profit does not always follow. This project asks:
- Which products, regions and states make or lose money?
- How do discounts affect profitability?
- When does demand peak?
- What should the business do to improve profit?

## 2. Dataset Information
| Item | Detail |
|---|---|
| Source | Superstore sample sales data |
| Size | 10,194 rows, 21 columns |
| Period | 2023 to 2026 |
| Key fields | Order/Ship Date, Customer, Region, State, Category, Sub-Category, Sales, Quantity, Discount, Profit |
| Totals | Sales 2,326,534 / Profit 292,297 / 5,111 orders / 804 customers |

## 3. Data Cleaning (Python: Pandas)

- Inspected the data with head, tail, info, describe and shape.
- Checked for missing values and duplicates (none in the raw data).
- Reviewed categorical columns and trimmed extra whitespace.
- **Fixed a data type bug in Postal Code:** the column mixed integers (US zips) and text (Canadian codes). Stripping whitespace turned 9,983 US zips into nulls. The fix was to convert the column to text before stripping and restore the leading zeros lost in Excel (e.g. 7094 → 07094).
- Validated the result (0 missing values, 10,194 rows kept) and exported `Superstore_cleaned2`.

## 4. Exploratory Analysis (Python: Pandas, Matplotlib, Seaborn)

- Summary statistics and key totals
- Trends by year and seasonality by month
- Performance by category, sub-category, region and segment
- Anomalies: discount impact, loss-making states, profit outliers
- Correlation between sales, profit, quantity and discount

## 5. Dashboard (Tableau)

- **KPIs:** Total Sales, Total Profit, Profit Margin (12.56%), Order Count
- **Charts:** sales and profit trend, profit by sub-category, region performance, discount impact, state profit map
- **Filters:** Year, Segment, Category, Region, plus click-to-filter on the charts

## 6. Key Business Insights
1. **Growth:** sales rose from about 494K (2023) to about 746K (2026), and profit from about 52K to about 96K.
2. **Seasonality:** sales peak in September, November and December, and are lowest in January and February.
3. **Furniture:** about 755K in sales but only about 2.6% margin, versus about 17% for Office Supplies and Technology.
4. **Loss-making products:** Tables lose about 17.8K despite about 208K in sales. Bookcases and Supplies also lose money.
5. **Discounts:** orders with no discount average about +66 profit, while discounts of 40% or more average about -105.
6. **Regions:** West and East earn the most profit, and Central is weak. Texas, Ohio, Pennsylvania and Illinois are the biggest loss-making states.
7. **Quantity vs profit:** profit has a weak link to quantity (about 0.07) and a negative link to discount (about -0.22).

## 7. Recommendations
- Cap discounts at about 20%.
- Review pricing and costs on Tables and Bookcases.
- Investigate the Central region and the loss-making states.
- Plan inventory and campaigns around Q4.

## 8. Limitations
- A few rows are identical except for the Row ID (4 rows); they were kept as possible repeat line items.
- Some Product IDs map to more than one product name in the source data; this was documented but not changed.
- The data is a sample dataset, so conclusions illustrate the method more than a real business.

## 9. Tools Used
Python (Pandas, NumPy, Matplotlib, Seaborn), Jupyter Notebook, Tableau, Excel, GitHub

## 10. How to Run
1. Clone or download the repository.
2. Install the libraries: `pip install pandas numpy matplotlib seaborn openpyxl`
3. Open the notebooks in Jupyter and run them in order. Keep the data files in the `data` folder, or update the file paths.
4. Open the `.twbx` file in Tableau Desktop or Tableau Public.

## Author
[Your Name] | SWYNEX Technologies Internship
