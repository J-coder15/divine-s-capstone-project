# divine-s-capstone-project# Global Superstore Analytics – Power BI Dashboard

![Power BI](https://img.shields.io/badge/PowerBI-Report-yellow) ![Status](https://img.shields.io/badge/status-live-brightgreen) ![License](https://img.shields.io/badge/license-MIT-blue)

A comprehensive Power BI report analyzing the **Global Superstore** dataset across sales, profitability, customers, products, and shipping. This README documents the project structure, business questions, data model, and usage instructions so anyone can reproduce or extend the analysis.

---

## Table of Contents

* [Overview](#overview)
* [Key Questions Answered](#key-questions-answered)
* [KPIs & Metrics](#kpis--metrics)
* [Report Pages](#report-pages)
* [Data Sources](#data-sources)
* [Data Model](#data-model)
* [Columns & Transformations](#columns--transformations)
* [DAX Measures (Examples)](#dax-measures-examples)
* [How to Open the Report](#how-to-open-the-report)
* [How to Use](#how-to-use)
* [Performance Tips](#performance-tips)
* [Project Structure](#project-structure)
* [Screenshots](#screenshots)
* [Contributing](#contributing)
* [License](#license)
* [Acknowledgments](#acknowledgments)

---

## Overview

The **Global Superstore Analytics** dashboard provides interactive insights across 147+ countries and 10k+ products spanning **Office Supplies, Furniture, and Technology** categories. It highlights profitability drivers, shipping costs, discounting impacts, and customer value to guide strategic decisions for growth and efficiency.

**Highlights**

* Dynamic drilldowns from global → region → country → state/city
* Profitability decomposition by **Category → Sub-Category → Product**
* Customer segmentation with RFM-style recency/frequency/spend patterns
* Shipping performance by carrier & ship mode, order-to-ship SLA
* Discount impact & price sensitivity analysis

---

## Key Questions Answered

1. Which **countries/regions** drive the most **sales vs. profit**? Where are we losing money?
2. What **products** and **sub-categories** are most/least profitable?
3. How do **discounts** affect margin and return rates?
4. Which **customer segments** contribute the most **lifetime value**?
5. How do **shipping modes** and **delivery times** correlate with costs and satisfaction proxies?
6. Where are **stockouts/backorders** or **late shipments** concentrated (if available)?

---

## KPIs & Metrics

* **Total Sales, Total Profit, Profit Margin %**
* **Order Count, Quantity, Avg. Order Value (AOV)**
* **Discount % vs. Profit Impact**
* **Top/Bottom Products by Profit**
* **On-Time Ship %**, **Avg. Processing Days** (Order → Ship)
* **Customer Retention %**, **Repeat Purchase Rate**, **Customer Lifetime Value (CLV)** *(if data permits)*

---

## Report Pages

1. **Executive Summary** – High-level KPIs, trends, and quick insights.
2. **Sales & Profit** – Trends by date, region, category, product.
3. **Customer Analytics** – Segment performance, RFM-style indicators.
4. **Product & Discounting** – Price/discount vs. margin analysis; top/bottom performers.
5. **Shipping & Operations** – Ship mode performance, costs, SLA adherence.
6. **Geography** – Map visuals by country/state/city.
7. **Details** – Drill-through tables for audit and export.

> *Note:* Page names may vary slightly in your PBIX; update to match.

---

## Data Sources

* **Primary:** Global Superstore orders dataset (CSV/Excel). Common fields include:

  * `Order ID`, `Order Date`, `Ship Date`, `Ship Mode`, `Customer ID`, `Customer Name`,
    `Segment`, `Country`, `City`, `State`, `Postal Code`, `Region`, `Product ID`,
    `Category`, `Sub-Category`, `Product Name`, `Sales`, `Quantity`, `Discount`, `Profit`.
* **Optional:** External calendar table, currency rates, shipping SLA lookup.

> Place raw data under `/data/raw/` and any cleaned outputs under `/data/processed/`.

---

## Data Model

A simple **star schema** is used:

* **Fact Table**: `Fact_Sales` (one row per order line)
* **Dimensions**: `Dim_Date`, `Dim_Customer`, `Dim_Product`, `Dim_Geography`, `Dim_Ship` (optional)

**Relationships**: One-to-many from each dimension to `Fact_Sales` via surrogate keys (e.g., `DateKey`, `CustomerID`, `ProductID`). Ensure single-direction filters from dimensions → fact for performance.

---

## Columns & Transformations

Performed in **Power Query** unless noted:

* **Data Types**: Ensure dates, decimals, and text types are correctly set.
* **Calendar Table**: Continuous date range with Year, Quarter, Month, Week, `IsCurrent*` flags.
* **Processing Days**: `ProcessingDays = [Ship Date] - [Order Date]` (duration → whole number).
* **Discount %**: If only `Discount` absolute given, compute `% = Discount / Sales`.
* **Profit Margin %**: `Profit / Sales`.
* **Country/Region Cleanup**: Trim/case normalize; map inconsistent labels.
* **Outlier Handling**: Cap extreme discounts (e.g., > 60%) in visuals with filters where appropriate.

---

## DAX Measures (Examples)

```DAX
Total Sales = SUM(Fact_Sales[Sales])

Total Profit = SUM(Fact_Sales[Profit])

Profit Margin % =
DIVIDE([Total Profit], [Total Sales])

Order Count = DISTINCTCOUNT(Fact_Sales[Order ID])

Avg Order Value = DIVIDE([Total Sales], [Order Count])

Discount % =
VAR Disc = SUM(Fact_Sales[Discount])
RETURN DIVIDE(Disc, [Total Sales])

Processing Days =
AVERAGEX(
    VALUES(Fact_Sales[Order ID]),
    DATEDIFF(MIN(Fact_Sales[Order Date]), MIN(Fact_Sales[Ship Date]), DAY)
)

Top N Products by Profit =
CALCULATE(
    [Total Profit],
    TOPN(10, ALL(Dim_Product[Product Name]), [Total Profit], DESC)
)

On-Time Ship % =
VAR OnTime = CALCULATE([Order Count], Dim_Ship[OnTimeFlag] = TRUE())
RETURN DIVIDE(OnTime, [Order Count])
```

> Adjust field/table names to your model.

---

## How to Open the Report

1. Install **Power BI Desktop** (latest).
2. Clone/download this repository.
3. Open `./report/Global_Superstore_Analytics.pbix`.
4. In **Transform Data**, update file paths for your local environment if prompted.
5. Refresh the report to load data.

---

## How to Use

* Use **slicers** for Date, Region, Segment, Category to narrow the scope.
* Hover over visuals for **tooltips** with additional context.
* Right-click on items to **drill through** to the Details page.
* Use the **Bookmarks** pane (if provided) to toggle between views.

---

## Performance Tips

* Prefer **star schema** and avoid many-to-many relationships.
* Use **import mode** for small/medium datasets; **DirectQuery** only when necessary.
* Limit bi-directional filters and avoid heavy calculated columns where measures suffice.
* Use **Aggregations** for very large tables and disable unnecessary auto date/time.

---

## Project Structure

```
├── data
│   ├── raw/                # Original datasets (not tracked if large)
│   └── processed/          # Cleaned/feature-engineered datasets
├── report
│   └── Global_Superstore_Analytics.pbix
├── docs
│   ├── screenshots/        # PNGs used in README
│   └── model/              # Data model diagrams
├── scripts/                # Optional: PQ/DAX exports or helpers
└── README.md
```

---

## Screenshots

> Add your images to `docs/screenshots/` and update the links below.

* **Executive Summary**
  ![Executive Summary](docs/screenshots/executive-summary.png)
* **Sales & Profit**
  ![Sales & Profit](docs/screenshots/sales-profit.png)
* **Customer Analytics**
  ![Customer Analytics](docs/screenshots/customer-analytics.png)
* **Shipping & Operations**
  ![Shipping & Operations](docs/screenshots/shipping-ops.png)

---

## Contributing

Pull requests are welcome! Please open an issue to discuss major changes first. For new visuals/measures, include:

* Brief rationale
* Screenshot of the visual
* DAX/Power Query steps

---

## License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

* Dataset: *Global Superstore* (commonly used for analytics demos)
* Made with ❤️ in Power BI
