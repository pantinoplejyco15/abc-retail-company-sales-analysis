# ABC Retail E-commerce Sales Analysis (Excel)

An interactive Excel dashboard that analyses two years of online sales for ABC Retail, a fictional e-commerce company. It shows where revenue comes from, how it changed from 2024 to 2025, and how often customers buy again.

> **Synthetic data.** I created this dataset for my portfolio. It does not represent a real company.

![Dashboard](images/dashboard.png)

---

## 1. Business background

ABC Retail sells electronics, fashion, beauty, home, sports and toy products online to customers across the Philippines. It sells through its website, its mobile app and social media. Management can see total sales, but it has no single view of which products, channels and periods drive revenue.

## 2. Problem statement

The business has no clear view of what drives sales growth, or of whether customers come back to buy again. It cannot decide where to focus stock, marketing budget and retention efforts.

## 3. Objectives

1. Measure revenue, orders, average order value and units sold for 2024 and 2025.
2. Identify the months, quarters, products, categories and sales channels that drive revenue.
3. Measure how often customers place repeat orders within a quarter.
4. Turn the findings into practical recommendations.

## 4. Tools and technologies

- Microsoft Excel: Excel Tables, formulas (`COUNTIFS`, `IF`, `AND`, `YEAR`, `ROUNDUP`, `GETPIVOTDATA`)
- PivotTables with a calculated field
- PivotCharts and slicers (Year, Quarter, Month)

## 5. Dataset overview

| Table | Rows | Description |
| --- | --- | --- |
| `ABC_Orders` | 9,972 | One row per order, Jan 2024 to Dec 2025 |
| `ABC_Customers` | 2,800 | Customer profile and loyalty tier |
| `ABC_Products` | 55 | Product, category, unit cost and list price |

Every column is described in the `data_dictionary` sheet. All amounts are in Philippine pesos (₱).

## 6. Data preparation

The raw order file had 10,240 rows. After cleaning, 9,972 remain.

- Removed 268 duplicate rows: 240 rows had duplicate Order_IDs, and 28 more were the same order entered twice under different Order_IDs.
- Converted prices stored as text to numbers across the whole Price column.
- Standardised sales channel spellings to Website, Mobile App, Social Media and Others (column-wide fix; count not recorded).
- Handled blank values: kept as blank or set to "Unknown"/"Others", depending on the column (count not recorded).
- Corrected product names whose acronyms had been broken by `PROPER()` (for example "Portable Ssd 1Tb" became "Portable SSD 1TB").
- Added calculated columns: `Order_Valid`, `Order_Year`, `Order_Quarter`, `Order_Count_ByQuarter`, `Customer_Once_Q`, `Repeat_Once_Q`.

The `Cleaning_Log` sheet lists every issue, the rows affected, the decision taken and its impact on the dashboard.

## 7. Analytical methodology

**KPI definitions**

| KPI | Definition |
| --- | --- |
| Revenue | Sum of `Order_Total_Amount` for **Completed** orders. Includes shipping fees (3.2% of revenue). |
| Orders | Count of Completed orders |
| Average order value | Revenue ÷ Orders |
| Units sold | Sum of `Order_Quantity` for Completed orders |
| Quarterly repeat rate | Share of customers active in a quarter who placed 2+ completed orders in that same quarter |

`Order_Total_Amount = Order_Quantity × Order_Item_Price × (1 − Order_Discount) + Order_Shipping_Fee`

**How the quarterly repeat rate is built**

1. `Order_Count_ByQuarter` counts each customer's completed orders in the same year and quarter (`COUNTIFS`).
2. `Customer_Once_Q` flags the customer's first completed order of each quarter, so every active customer is counted once.
3. `Repeat_Once_Q` flags those customers who have 2 or more completed orders in that quarter.
4. A PivotTable calculated field divides the two: `Repeat_Once_Q / Customer_Once_Q`.

The rate is valid at year and quarter level, so the Month slicer does not filter it.

All PivotTables are filtered to Completed orders and connected to the Year, Quarter and Month slicers.

## 8. Key findings

1. **Revenue grew 86%**, from ₱5.80M in 2024 to ₱10.79M in 2025. Orders rose 93% (3,030 to 5,837) and units sold rose 90%.
2. **Growth came from more customers, not bigger orders.** Buying customers rose from 996 to 1,637, while average order value dipped from ₱1,916 to ₱1,848.
3. **Q4 drives sales.** Q4 made up 46% of 2025 revenue, and 44.5% across both years. January to April are the slowest months.
4. **Electronics leads**, with about 43% of revenue in both years. The top products are Portable SSD 1TB, Mechanical Keyboard and Camping Tent 3P.
5. **The Mobile App is gaining share.** It rose from 32.5% of revenue in 2024 to 42.0% in 2025. Website and Mobile App together bring in about 78% of revenue.
6. **The quarterly repeat rate rose** from 36.2% to 42.0%.

## 9. Business recommendations

| Finding | Recommendation |
| --- | --- |
| Electronics and a few top products carry revenue | Keep top products in stock, and grow mid-tier categories such as Sports & Outdoors (12.0%). |
| App and website bring ~78% of revenue | Invest in the app and website experience, and test stronger social media content. |
| Q4 peak; Jan to Apr are the slowest months | Plan inventory and campaigns before October, and test early-year promotions. |
| Quarterly repeat rate 42.0% | Use loyalty offers and follow-up messages to raise it. A 50% target is a proposal, not a benchmark. |

## 10. Limitations

- The data is synthetic, so findings show the method, not real market behaviour.
- 130 orders have Customer_ID "Unknown", and 28 orders use customer IDs that are missing from the customer table. The repeat-rate formula treats all "Unknown" orders as one customer, which raises the rate by about 0.1 percentage point.
- Six completed orders have unusually large quantities (up to 75 units, ₱200,927 in total, 1.2% of revenue). They were kept because the source cannot confirm whether they are bulk orders or errors.
- About 5% of order lines are priced above list price. The data does not record why.
- Revenue includes shipping fees, and no cost or margin analysis is included.
- The customer table has known gaps (placeholder birthdates, "Unknown" emails and cities). No customer demographic is analysed.

## 11. Project deliverables

| File | Description |
| --- | --- |
| `ABC_Retail_Ecommerce_Dashboard.xlsx` | Workbook with Dashboard, Tables (PivotTables), cleaned data, data dictionary and cleaning log |
| `images/dashboard.png` | Dashboard screenshot |
| `README.md` | This document |

## 12. How to use the workbook

Open the workbook in Excel 2016 or later (slicers need Excel 2010+). The workbook opens on the Dashboard sheet. Use the Year, Quarter and Month slicers to filter. After changing any data, run **Data → Refresh All**.

---

*Author: Jyco Pantinople*
