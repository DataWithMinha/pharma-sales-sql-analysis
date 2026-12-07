
# 🏥 Pharma-sales-sql-analysis | SQL Server

A hands-on SQL Server analytics project where I imported, cleaned, modeled, and analyzed pharmaceutical sales data.

The project covers data cleaning, star-schema modeling, and business analysis across product performance, geography, sales channels, customer/distributor concentration, sales-force effectiveness, and time trends.

## 🎯 Project objective

The goal was to turn raw pharmaceutical sales data into a structured SQL Server model and answer business questions such as:

- Which product classes and individual products perform best?
- Which countries generate the most revenue?
- Are Pharmacy and Hospital channels performing differently?
- Is revenue dependent on a small number of customers or distributors?
- Which sales teams and managers perform best after adjusting for team size?
- Are there yearly trends or seasonal patterns in sales?

## 🛠️ Tools used

- SQL Server Management Studio (SSMS)
- T-SQL
- SQL Server Import Flat File Wizard
- GitHub

## 📂 Project structure

```text
pharma-sales-sql-analysis/
│
├── README.md
│
└── sql/
    ├── 01_data_cleaning.sql
    ├── 02_data_modeling.sql
    ├── 03_product_analysis.sql
    ├── 04_geographical_analysis.sql
    ├── 05_channel_analysis.sql
    ├── 06_concentration_analysis.sql
    ├── 07_sales_force_analysis.sql
    └── 08_time_analysis.sql
```

## 🧹 Data cleaning performed

I imported the CSV into SQL Server and performed the following cleaning steps:

- Identified and removed invalid fractional-quantity records with missing sales values.
- Investigated missing `Sales` values.
- Found that the remaining missing sales records represented product returns because they had negative quantities.
- Calculated missing sales using:

```sql
Sales = Quantity * Price
```

- Removed duplicate records using `SELECT DISTINCT`.
- Validated text consistency in Channel, Sub-channel, Country, Month, and Year.
- Checked numeric ranges and potential outliers in Price and Quantity.

## 🧱 Data model

I transformed the cleaned flat table into a star schema.

### Dimension tables

- `dim_product`
- `dim_geography`
- `dim_customer`
- `dim_sales_rep`
- `dim_date`

### Fact table

- `fact_sales`

The fact table stores transaction-level measures such as:

- Quantity
- Price
- Sales

It connects to the dimension tables using foreign keys.

## 🔍 Key insights

### Product performance

- Analgesics generated the highest overall revenue and sales volume.
- Antipyretics generated the highest revenue per unit, despite lower volume.
- Some product classes were dependent on one major product, creating product-concentration risk.

### Geographic performance

- Germany generated more total revenue than Poland.
- A direct comparison was initially misleading because Germany had data from 2017–2020, while Poland had data for 2018 only.
- A fair 2018-only comparison showed Germany still ahead, but by a much smaller margin.
- Germany’s revenue advantage was mainly driven by a larger customer base and higher volume, not dramatically higher value per customer.

### Channel analysis

- Pharmacy generated somewhat higher total revenue and volume than Hospital.
- Product-class mix was broadly similar across both channels.

### Concentration risk

- Customer revenue was widely distributed; no individual customer contributed a large share of country revenue.
- Distributor revenue was concentrated.
- The top distributor represented approximately 31% of German revenue and approximately 22% of Polish revenue.

### Sales-force effectiveness

- Raw team sales can be misleading because teams have different numbers of representatives.
- Average revenue per representative provides a fairer comparison.
- The analysis showed no extreme dependency on a single sales representative.

### Time trends and seasonality

- Germany grew through 2018, followed by a decline in 2019 and 2020.
- January was the lowest-revenue month.
- August was the highest-revenue month.
- These patterns can support demand forecasting and inventory planning.

## ▶️ How to reproduce

1. Create a database named `pharma-analysis` in SQL Server.
2. Import the raw CSV using UTF-8 encoding and comma delimiter.
3. Import the data into a table named `[pharma-data]`.
4. Run the SQL files in this order:

```text
01_data_cleaning.sql
02_data_modeling.sql
03_product_analysis.sql
04_geographical_analysis.sql
05_channel_analysis.sql
06_concentration_analysis.sql
07_sales_force_analysis.sql
08_time_analysis.sql
```

## 📌 Notes and limitations

- Germany has data from 2017–2020, while Poland has data only for 2018.
- Country comparisons should use the common year, 2018, for a fair comparison.
- Revenue is not profit because cost and margin data are not included.
- High sales may be influenced by customer size, territory, market size, product availability, and other factors not available in the dataset.

## 🙋 About my work

I completed this project as a hands-on SQL Server learning and portfolio exercise. I imported the dataset, worked through the data cleaning and star-schema process, ran the analysis queries, and documented the business meaning behind the results.

