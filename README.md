# Nykaa Sales & Customer Analytics Dashboard
## 📊 Dashboard Preview

![Nykaa Power BI Dashboard](C:\Users\hp\Downloads\Nykaa Dataset\NYKAA_Dashboard_Image.png)

### Dashboard Highlights

- Total Sales: ₹2.18M
- New Customers: 2K
- Repeat Customers: 603
- Repeat Rate: 30.15%
- Customer Acquisition Cost: ₹298.725

## Project Overview

This project is a Power BI data analytics dashboard built to explore Nykaa's sales performance, customer behaviour, product categories, acquisition channels, repeat purchases, and customer acquisition cost (CAC).

The dashboard combines four CSV datasets and presents key performance indicators (KPIs), comparisons, and interactive filters to support business analysis.

## Tools & Technologies

- Microsoft Power BI
- Power Query (for data preparation, if used in the report)
- DAX (for measures used in the report)
- CSV datasets

## Dataset Information

The project contains four datasets:

| File | Records | Description |
|---|---:|---|
| `Products.csv` | 29 | Product details, brands, categories, and MRP |
| `Channels.csv` | 4 | Acquisition channels, channel type, marketing spend, and spend descriptions |
| `Customers.csv` | 2,000 | Customer details, first order date, city, city tier, age group, acquisition channel, and welcome offer |
| `Orders.csv` | 3,028 | Order details, order date, customer, product, quantity, discount, and order type |

*Record counts are based on the supplied CSV files.*

## Dashboard Highlights

The supplied Power BI report includes these KPI measures:

- Sales
- New Customers
- Repeat Customers
- Repeat Rate
- Customer Acquisition Cost (CAC)

It also includes visual analysis of:

- Repeat rate by acquisition channel
- Repeat rate by welcome offer
- Total orders by product category and order type
- Customer acquisition cost by acquisition channel and city

### Interactive Filters

- City Tier
- Brand
- Order Date

## Repository Structure

```text
Nykaa-Sales-Customer-Analytics/
│
├── NYKAA_Dashboard.pbix
├── Products.csv
├── Channels.csv
├── Customers.csv
├── Orders.csv
└── README.md
```

## How to Use This Project

1. Download or clone this repository.
2. Install or open Microsoft Power BI Desktop.
3. Open `NYKAA_Dashboard.pbix`.
4. If Power BI asks for data-source locations, point the queries to the corresponding CSV files in this project folder.
5. Refresh the data if required.
6. Explore the dashboard using the available slicers and visuals.

## Business Questions Explored

- What are the overall sales and customer KPIs?
- How many customers are new versus repeat customers?
- Which acquisition channels have higher repeat rates?
- How do welcome offers relate to repeat rates?
- How are orders distributed across product categories and order types?
- How does customer acquisition cost vary by channel and city?

## Author

**Payal Vikas Patil**

MCA Student | Aspiring Data Analyst

---

If you find this project useful, feel free to explore the dashboard and datasets.


