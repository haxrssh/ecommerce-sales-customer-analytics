# E-Commerce Sales & Customer Analytics Dashboard (Power BI)

An interactive 3-page Power BI dashboard that analyses sales growth, profitability, product returns and customer retention for an e-commerce business. Built end to end: data cleaning in Power Query, a star-style data model, 30+ DAX measures and a designed report.

> **Data note:** the dataset is a synthetic practice dataset (all names, transactions and metrics are fabricated for learning). Findings describe this dataset, not a real company.

---

## Dashboard Preview

| Executive Performance | Customer Intelligence | Products & Returns |
|---|---|---|
| ![Executive](images/page1_executive.png) | ![Customer](images/page2_customer.png) | ![Products](images/page3_products.png) |

---

## Business Questions Answered

1. How are sales, discounts and profit trending, and how do 2024 and 2025 compare?
2. Which product categories and states drive revenue and profit?
3. How much profit is lost to refunds, and which products and reasons drive returns?
4. How many customers buy again, and how do customer segments differ?

---

## Key Results (Delivered orders only)

| KPI | Value |
|---|---|
| Gross Sales | ₹4.10 Cr |
| Discounts | ₹39.8 L |
| Net Sales | ₹3.71 Cr |
| Refunds | ₹36.8 L |
| Profit after refunds | ₹65.5 L (19.6% margin) |
| Delivered orders | 4,075 |
| Purchasing customers | 988 (728 repeat = 73.7%) |
| Units sold / returned | 10,440 / 1,000 (9.58% return rate) |

### Insights
- Net sales grew about **29% year over year** (₹1.62 Cr in 2024 to ₹2.09 Cr in 2025), with a strong Q4 peak each year.
- **Electronics** has the highest margin after refunds (22.6%); **Books** the lowest (11.8%) despite similar sales.
- **Maharashtra** is the top state for net sales (₹54.0 L).
- Top return reason is **Size/Fit Issue** (239 units); the highest product return rate is **Data Storytelling** (17.6%).
- The **Premium** segment is the smallest (140 customers) and has the lowest revenue per customer, so it is a segment to investigate.

---

## Tools & Skills
Power BI Desktop · Power Query (M) · DAX · Data Modelling · Excel · Data Cleaning · Data Visualisation

---

## Dataset (`data/Ecommerce_Customer_Sales_Analytics_Practice.xlsx`)

| Table | Rows | Description |
|---|---|---|
| Customers | 1,200 | Segment, city, state, signup date |
| Orders | 4,200 | Order date, status (Delivered / Cancelled), channel |
| OrderItems | 8,490 | Quantity, price, discount, COGS, shipping |
| Returns | 888 | Return quantity, reason, refund amount |
| Products | 60 | 6 categories, cost, price, supplier region |

---

## Data Model
- `Calendar` (date table) → `Orders` → `OrderItems` → `Products`
- `Customers` → `Orders`; `OrderItems` → `Returns` (single direction)
- `Sales Breakdown` helper table drives the Gross-to-Net waterfall

## Data Cleaning (Power Query)
- Removed 2 invalid order lines (negative quantity / negative unit price) flagged in the source
- Trimmed and standardised `PaymentMethod` ("upi " to "UPI"), filled a missing `SalesChannel` with "Unknown"
- Removed raw duplicate columns and empty columns, kept cleaned versions
- Removed unused tables and disabled auto date/time to keep the model lean

## Key DAX Measures

```DAX
Net Sales = CALCULATE ( SUM ( OrderItems[NetSales] ), Orders[OrderStatus] = "Delivered" )

Profit After Refunds = [Profit before Returns] - [Refund Amount]

Profit Margin % = DIVIDE ( [Profit After Refunds], [Net Sales] - [Refund Amount], 0 )

Prior Year Sales = CALCULATE ( [Net Sales], SAMEPERIODLASTYEAR ( 'Calendar'[Date] ) )

First Delivered Date =
CALCULATE ( MIN ( Orders[OrderDate] ), REMOVEFILTERS ( 'Calendar' ), Orders[OrderStatus] = "Delivered" )

New Customers =
VAR s = MIN ( 'Calendar'[Date] ) VAR e = MAX ( 'Calendar'[Date] )
RETURN COUNTROWS ( FILTER ( CALCULATETABLE ( VALUES ( Orders[CustomerID] ), Orders[OrderStatus] = "Delivered" ),
    VAR f = [First Delivered Date] RETURN f >= s && f <= e ) )

Returning Customers =
VAR s = MIN ( 'Calendar'[Date] )
RETURN COUNTROWS ( FILTER ( CALCULATETABLE ( VALUES ( Orders[CustomerID] ), Orders[OrderStatus] = "Delivered" ),
    [First Delivered Date] < s ) )

Unit Return Rate % = DIVIDE ( [Returned Units], [Units Sold], 0 )
```

## Dashboard Pages
1. **Executive Performance:** KPI cards, Gross-to-Net waterfall, monthly net sales by year, category profitability, top 5 products, sales by state
2. **Customer Intelligence:** purchasing vs repeat customers, segment revenue, new vs returning customers by month
3. **Products & Return Diagnostics:** return rate by product, returned units by reason, profitability table with category and date slicers

## Challenges & How I Solved Them
- **Previous-year comparison returned blanks** because the slicer was on `Orders[OrderDate]`; moved it to the Calendar table
- **Slicer was ignored** because measures hard-coded `Delivered`; removed the slicer and built KPIs on delivered orders explicitly
- **New and repeat customers were double counted** in the same month; redefined repeat as customers whose first delivered order is before the period
- **Margin denominator mismatch** (refunds deducted from profit but not sales); corrected to net-of-refund sales

---

## How to Open
1. Download `E-Commerce_Dashboard.pbix` and open in Power BI Desktop
2. If prompted, go to Transform data → Data source settings and point to `data/Ecommerce_Customer_Sales_Analytics_Practice.xlsx` on your machine

## Repository Structure
```
├── README.md
├── E-Commerce_Dashboard.pbix
├── data/Ecommerce_Customer_Sales_Analytics_Practice.xlsx
└── images/            (dashboard screenshots)
```

## Author
**Harsh Vardhan** · MBA (Business Analytics), Maharishi University of Information Technology
LinkedIn: [www.linkedin.com/in/harsh-vardhan05] · Email: [harsharchie511@gmail.com]
