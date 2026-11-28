# Amazon India Sales & Business Analytics Dashboard

**Created by:** Vishal
**Project Type:** Data Analytics
**Tool:** Microsoft Power BI

---

## 1. Project Overview

The Amazon India Sales & Business Analytics Dashboard is an interactive Power BI project designed to analyze e-commerce business performance.

The project focuses on sales, profitability, product performance, order status, payment methods, fulfilment, and geographic analysis.

The objective is to transform raw sales data into meaningful business insights and help management make data-driven decisions.

## 2. Dataset

**Dataset:** Amazon Sales Data India
**File Format:** Excel (.xlsx)
**Data Source:** Project-provided dataset

The dataset contains information related to:

- Orders and Sales
- Product Categories
- Profit and Revenue
- Order Status
- Payment Methods
- Fulfilment Methods
- Geographic Locations

## 3. Data Preparation & Transformation

Data preparation was performed using Power Query in Power BI.

Key activities:

- Data cleaning and transformation
- Handling missing and duplicate values
- Data type verification
- Date formatting and transformation
- Preparing fields for business analysis
- Creating calculated columns where required

## 4. Data Modeling & DAX

DAX was used to create measures and calculate important business KPIs.

### Key DAX Measures

| Measure Name        | Purpose                          |
| ------------------- | -------------------------------- |
| Total_sales         | Calculates total sales           |
| Total_Order         | Calculates total orders          |
| Total_profit        | Calculates total profit          |
| Total_unit_sold     | Calculates total units sold      |
| Profit_margin       | Measures profitability           |
| Average_order_value | Calculates average order value   |
| returned_orders     | Counts returned orders           |
| shipped_orders      | Counts shipped orders            |
| cancelled_orders    | Counts cancelled orders          |
| Delevered_orders    | Counts delivered orders          |
| Cancellation_Rate % | Measures cancellation percentage |
| Return Rate %       | Measures return percentage       |

Additional DAX measures were created to support dashboard calculations and visual analysis.

## 5. Dashboard Pages & Analysis

### Page 1: Business Overview

- Total Sales
- Total Orders
- Total Profit
- Total Units Sold
- Average Order Value
- Profit Margin
- Monthly Sales and Profit Trends

### Page 2: Category & Product Performance

- Category-wise Sales Analysis
- Category-wise Profit Analysis
- Product Performance
- Units Sold Analysis

### Page 3: Order Status & Revenue Loss

- Delivered Orders
- Shipped Orders
- Cancelled Orders
- Returned Orders
- Cancellation Rate
- Return Rate

### Page 4: Payment & Geographic Analysis

- Payment Method Analysis
- Fulfilment Analysis
- State-wise Sales Performance
- Geographic Sales Analysis

## 6. Dashboard Preview



## 7. Key Business Findings

The dashboard helps identify:

1. Sales and profit trends across different time periods.
2. Top-performing product categories and products.
3. Order cancellation and return patterns.
4. Geographic sales performance across states.
5. Customer payment and fulfilment preferences.

## 8. Business Recommendations

1. Focus on high-performing product categories to improve business growth.
2. Analyze cancellation and return patterns to identify areas requiring improvement.
3. Monitor regional sales performance to identify growth opportunities.
4. Evaluate payment and fulfilment trends to improve operational efficiency.

## 9. Dashboard Interactivity

The dashboard includes interactive filters and slicers to explore business performance.

Users can:

- Filter and analyze sales data.
- Explore category and product performance.
- Compare order statuses.
- Analyze payment and fulfilment methods.
- Explore geographic performance.

## 10. Tools & Technologies

- **Microsoft Power BI Desktop:** Dashboard Development
- **Power Query:** Data Cleaning & Transformation
- **DAX:** Measures and KPI Calculations
- **Data Modeling:** Organizing data for analysis
- **Data Visualization:** Interactive Charts, KPI Cards and Slicers
- **Microsoft Excel:** Source Dataset

## 11. Project Structure

```text
amazon-india-sales-dashboard/
│
├── README.md
│
├── data/
│   └── Amazon Sales Data_India(2).xlsx
│
├── dashboard/
│   └── Amazon_India_Dashboard.pbix
│
└── screenshots/
    └── dashboard.pdf
```

## 12. Limitations

- Analysis is based on the available dataset.
- Findings represent historical business performance.
- Future sales forecasting is not included.
- Results depend on the accuracy of the source data.

---

**Developed by Vishal | Power BI Data Analytics Project**
