# Amazon E-Commerce Sales & Order Fulfillment Analysis

## Project Overview
This project analyzes **250 Amazon e-commerce orders** totaling **$243.8K in gross sales** across **5 product categories** and **10 US cities**. The objective is to identify top revenue drivers, uncover regional sales trends, pinpoint order cancellation bottlenecks, and provide stakeholders with an interactive Excel reporting dashboard.

## Repository Structure

```text
amazon-ecommerce-sales-excel/
├── screenshots/
│   ├── dashboard_overview.png           # Executive Excel dashboard preview
│   └── pivot_tables_overview.png        # Pivot Tables & regional fulfillment breakdown
├── Amazon_Sales_Dashboard.xlsx          # Cleaned data, Pivot Tables & interactive dashboard
└── README.md
```

## Tools & Techniques Used
* **Microsoft Excel**
* **Data Cleaning & Validation** — Standardized date formats, handled missing/duplicate entries, and validated currency and order status fields
* **Pivot Tables & Calculated Fields** — Aggregated gross sales, order volume, average order value (AOV), and cancellation rates by category, city, and fulfillment status
* **Interactive Dashboard Design** — Built dynamic Pivot Charts, KPI summary cards, and interactive Slicers for self-service stakeholder filtering

## Methodology & Key Findings
1. **Data Preparation & Standardization:** Cleaned and structured 250 raw order records across 5 product categories and 10 US cities to ensure accurate multi-dimensional aggregation.
2. **Revenue & Category Performance:** Evaluated gross revenue ($243.8K total) and order volume across product categories and metropolitan markets to highlight high-performing segments and regional growth opportunities.
3. **Order Fulfillment & Cancellation Analysis:** Tracked order status breakdowns (Completed, Pending, Cancelled) across categories and cities to surface fulfillment bottlenecks and reduce revenue leakage.
4. **Interactive Stakeholder Dashboard:** Consolidated key KPIs, Pivot Charts, and interactive Slicers into a single executive view so stakeholders can dynamically slice performance by product category, city, and order status.

## Dashboard Preview
![Executive Dashboard Overview](amazon-ecommerce-sales-excel/screenshots/dashboard_overview.png)

## Pivot Analysis
![Pivot Tables Overview](amazon-ecommerce-sales-excel/screenshots/pivot_tables_overview.png)

## How to Use
1. Download `Amazon_Sales_Dashboard.xlsx` from this repository.
2. Open the workbook in **Microsoft Excel** (desktop version recommended for full interactive Slicer support).
3. Navigate to the **Dashboard** tab and use the interactive Slicers to filter sales and fulfillment metrics by category, city, or order status.
