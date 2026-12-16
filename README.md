# Retail Sales & Profit Analysis (Excel)

An end-to-end data analyst project built in Microsoft Excel: cleaning a retail sales dataset, calculating key metrics, answering business questions with Pivot Tables, and presenting everything in an interactive dashboard.

![Dashboard](image.png)
## Pivot Tables

![Pivot Table ](pivot.png)

![Pivot Table ](pivot%202.png)
## Objective

Analyse a retail sales dataset (8,399 order lines, Jan 2009 to Dec 2012) to find out:

1. Which region generates the highest sales?
2. Which product category is the most profitable?
3. Which products generate the highest revenue?
4. Which customer segment contributes the most profit?
5. What is the monthly sales trend?

## Dataset

21 columns, including: Row ID, Order ID, Order Date, Order Priority, Order Quantity, Sales, Discount, Ship Mode, Profit, Unit Price, Shipping Cost, Customer Name, Province, Region, Customer Segment, Product Category, Product Sub-Category, Product Name, Product Container, Product Base Margin, Ship Date.

## Tools & Skills

- Microsoft Excel: formulas, Pivot Tables, Pivot Charts, Slicers
- Data cleaning and validation
- KPI and dashboard design
- Business insight generation

## Workflow

### 1. Data Cleaning
- Checked for duplicate records: none found
- Checked for missing values: 63 blank `Product Base Margin` values
- Corrected about 3,400 `Order Date` values where day and month were swapped, and formatted `Order Date` and `Ship Date` as proper dates
- Formatted numeric columns (Sales, Profit, Discount, Shipping Cost, etc.) correctly
- Final cleaned dataset: 8,399 rows x 21 columns

### 2. Key Metrics

| Metric | Value |
|---|---|
| Total Sales | 14,915,601 |
| Total Profit | 1,521,768 |
| Total Orders (unique Order IDs) | 5,496 |
| Average Discount | 4.97% |
| Total Shipping Cost | 107,831 |

### 3. Business Analysis
Pivot Tables for: Sales by Region, Sales by Product Category, Top 10 Products by Sales, Profit by Customer Segment, Sales by Order Priority, Monthly Sales Trend.

### 4. Dashboard
An Excel dashboard with KPI cards (Total Sales, Total Profit, Total Orders, Average Discount, Total Shipping Cost) and charts for Sales by Region, Sales by Product Category, Top Products by Sales, Monthly Sales Trend and Profit by Customer Segment.

## Key Insights

| Question | Answer |
|---|---|
| Highest sales region | **West**: 3,597,549 (about 24% of total). Followed by Ontario (3,063,212) and Prairie (2,837,305). Nunavut is lowest (116,376). |
| Most profitable category | **Technology**: profit 886,314 (about 58% of total). Furniture has high sales (5,178,591) but the lowest profit (117,433). |
| Top products by revenue | Global Troy Executive Leather Low-Back Tilter (275,942), Polycom ViewStation ISDN Videoconferencing Unit (255,304), Canon PC940 Copier (210,911), Riverside Palais Royal Lawyers Bookcase (206,494), Hewlett Packard LaserJet 3310 Copier (194,880). |
| Most profitable segment | **Corporate**: profit 599,746 (about 39% of total). Home Office (318,354), Small Business (315,708) and Consumer (287,960) follow. |
| Sales trend | Yearly sales fell from 4.21M (2009) to 3.55M (2010) and 3.44M (2011), then recovered to 3.72M (2012). Highest month: January 2009 (516K). Lowest month: June 2011 (198K). |

**Takeaway:** Furniture brings in a lot of revenue but very little profit, while Technology and the Corporate segment drive most of the profit. Pricing and discounts on Furniture are worth a closer look.

## Repository Structure

```
retail-sales-profit-analysis/
├── README.md
├── data/
│   └── Project-01_Retail_Sales_Profit_Analysis.xlsx   # raw data, cleaned data, pivots, dashboard
├── docs/
│   └── Project_Brief.docx                             # project problem statement
└── images/
    └── dashboard.png                                  # dashboard screenshot
```

## How to Use

1. Download the `.xlsx` file from the `data/` folder.
2. Open it in Microsoft Excel (365 recommended, as the order count uses the `UNIQUE` function).
3. Sheets inside the workbook:
   - `Sheet1`: raw data
   - `cleaned data`: cleaned dataset
   - `Analysis`: key metrics
   - `pivot tables`: pivot tables used for the analysis
   - `Dashboard`: final dashboard
   - `Summary`: summary of insights

## Notes

- Total Orders counts unique Order IDs. In region-wise views, an order spanning more than one region is counted once, in its first region.

## Author

**Anshika Jain**
B.Tech CSE (Artificial Intelligence), Teerthanker Mahaveer University
[LinkedIn](https://www.linkedin.com/in/anshika-jain-0b1781326) | anshikajain203@gmail.com
