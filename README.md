# 📊 Sales Data Analysis

<p align="center">
  <strong>A Comprehensive Sales Data Analysis Project</strong>
  <br>
  Analyzing business performance through Excel, SQL, Python, Power BI, and Web Development.
</p>

---

## 📌 1. Project Name

**Sales Data Analysis**

## 💡 2. Project Idea

### 🇬🇧 English

The project aims to analyze sales data to understand business performance by tracking customer orders, products, sales quantities, sales territories, shipping details, and financial information.

The project focuses on identifying sales trends, evaluating product and regional performance, analyzing lost sales, and providing meaningful insights to support better business decisions.

### 🇪🇬 العربية

يهدف المشروع إلى تحليل بيانات المبيعات لفهم أداء الأعمال من خلال متابعة طلبات العملاء والمنتجات وكميات البيع والمناطق الجغرافية وتفاصيل الشحن والبيانات المالية.

يركز المشروع على تحديد اتجاهات المبيعات، وتقييم أداء المنتجات والمناطق، وتحليل المبيعات المفقودة، واستخراج رؤى تساعد في اتخاذ قرارات تجارية أفضل.

---

## 👥 3. Team Members

| # | Team Member | Position |
|---|---|---|
| 1 | Eng. Mariam Ramadan Zaky | Team Member |
| 2 | Eng. Doaa Hisham | Team Member |
| 3 | Eng. Sama Said Attia | Team Member |
| 4 | Eng. Mohamed Hosny | Team Member |
| 5 | Eng. Elsayed Mohamed Elsayed | Team Member |
| 6 | Eng. Ahmed Mohamed Mahmoud Alshahat | **Team Leader** |

---

## 📅 4. Work Plan

| Task | Responsible Members |
|---|---|
| Power BI – Page 1 | Ahmed & Mohamed Hosny |
| Power BI – Page 2 | Elsayed & Mariam |
| Power BI – Page 3 | Doaa & Sama |
| SQL Analysis | Ahmed & Mohamed Hosny |
| Python Analysis | Elsayed & Mariam |
| Excel Analysis | Sama & Doaa |
| Website Development | Ahmed |

---

## 🛠️ 5. Roles & Responsibilities

- **Ahmed Mohamed Mahmoud Alshahat:** Team Leader, Power BI Page 1, SQL Analysis, and Website Development.
- **Mohamed Hosny:** Power BI Page 1 and SQL Analysis.
- **Elsayed Mohamed Elsayed:** Power BI Page 2 and Python Analysis.
- **Mariam Ramadan Zaky:** Power BI Page 2 and Python Analysis.
- **Doaa Hisham:** Power BI Page 3 and Excel Analysis.
- **Sama Said Attia:** Power BI Page 3 and Excel Analysis.

All team members collaborate to complete their assigned tasks and contribute to the successful delivery of the project.

---

## 📈 6. Key Performance Indicators (KPIs)

The project focuses on the following KPIs:

| # | KPI |
|---|---|
| 1 | Total Sales |
| 2 | Total Order Value |
| 3 | Total Quantity |
| 4 | Total Products |
| 5 | Total Product Categories |
| 6 | Valid Sales |
| 7 | Lost Sales |
| 8 | Lost Sales Percentage |
| 9 | Sales per Unit |
| 10 | Product Sales Contribution % |
| 11 | Territory Sales Growth % |
| 12 | Top Performing Territory |

**Additional Metrics:**
- Total Orders
- Total Categories
- Total Sub-Categories

---

## 🎓 7. Instructor

**Kareem Bakli**

---

## 📂 8. Project Files

The repository is organized into the following folders:

```text
Sales Data Analysis/
│
├── 📁 Excel/
│   └── Excel Analysis Files
│
├── 📁 Power Bi/
│   └── Power BI Dashboards
│
├── 📁 Presentation/
│   └── Project Presentation Slides
│
├── 📁 Python/
│   └── Python Analysis & Notebooks
│
├── 📁 Report-sales-analysis/
│   └── Project Documentation & Final Report
│
├── 📁 Sql/
│   └── SQL Queries & Scripts
│
├── 📁 Web/
│    └── Project Website Files
│ 
├── 📁 Dataset/
│   └── Sales Dataset (Sales.csv)
│
└── 📄 README.md
```

### 📁 Repository Contents

| Folder | Description |
|---|---|
| [Excel](./Excel/) | Excel data analysis and reports |
| [Power Bi](./Power%20Bi/) | Interactive Power BI dashboards |
| [Presentation](./Presentation/) | Project presentation slides |
| [Python](./Python/) | Data analysis using Python |
| [Report-sales-analysis](./Report-sales-analysis/) | Project documentation and final report |
| [Sql](./Sql/) | SQL queries and database analysis |
| [Web](./Web/) | Project website and web development files |
| [Data Set](./Data%20Set/) | Original datasets used for the sales data analysis project |
| [Presentation Video](./presentation-video/) | Project presentation and demo video | ([View Presentation & Video](https://drive.google.com/drive/folders/1JES6wSIZPV-oSc6Q5x0GL6YkB8FfNMIH)) |
---

---

## 📊 9. Dataset Information

The project uses a sales dataset (structure similar to Microsoft's AdventureWorks sample) containing customer orders, products, sales territories, shipping and financial data.

| Dataset Information | Details |
|---|---|
| File Format | Excel (.xlsx) |
| Date Range | 31 May 2011 – 1 May 2014 |
| Rows (order lines) | 23,603 |
| Orders | 1,465 |
| Customers | 294 |
| Products | 250 (4 categories, 33 sub-categories) |
| Sales Territories | 8 (3 groups: North America, Europe, Pacific) |

> Note: 2011 (from 31 May) and 2014 (until 1 May) are partial years, so yearly totals for these two years are not directly comparable with 2012 and 2013.

### Data Model (Star Schema)

- **Fact table:** `Fact_Sales`
- **Dimension tables:** `Dim_Calendar`, `Dim_Customer`, `Dim_Product`, `Dim_SalesPerson`, `Dim_Status`, `Dim_Territory`

### Main Dataset Fields

| Field | Description |
|---|---|
| OrderDetailID | Unique order detail identifier |
| OrderID | Order identifier |
| OrderDate | Order date |
| DueDate | Expected delivery date |
| ShipDate | Shipping date |
| Status | Order status |
| CustomerID | Customer identifier |
| SalesPersonID | Salesperson identifier |
| Territory | Sales territory |
| TerritoryGroup | Territory group |
| ShipMethod | Shipping method |
| ProductID | Product identifier |
| Product | Product name |
| ProductCategory | Product category |
| ProductSubCategory | Product subcategory |
| OrderQty | Ordered quantity |
| UnitPrice | Product unit price |
| TaxAmt | Tax amount |
| Freight | Shipping cost |

---

## 🧹 10. Data Quality Checks

The following checks were performed on the dataset before analysis:

| Check | Result |
|---|---|
| Missing / NULL values | 0 |
| Duplicate records | 0 |
| ShipDate earlier than OrderDate | 0 |
| ShipDate later than DueDate | 0 |
| Zero or negative quantities | 0 |
| Zero or negative unit prices | 0 |

The cleaned data is used consistently across Excel, SQL, Python, and Power BI, and a `LineSales` field (OrderQty × UnitPrice) is used to calculate sales.

---

## 📈 11. KPI Definitions

| KPI | Definition | Value |
|---|---|---|
| Total Sales | Σ (OrderQty × UnitPrice) | $30,306,750 |
| Lost Sales | Sales of orders with status Cancelled or Rejected | $5,892,397 |
| Valid Sales | Total Sales − Lost Sales | $24,414,353 |
| Lost Sales % | Lost Sales ÷ Total Sales | 19.4% |
| Valid Orders | Distinct orders that are not Cancelled or Rejected | 1,211 |
| Avg. Order Value | Valid Sales ÷ Valid Orders | $20,160 |
| Total Quantity | Σ OrderQty | 85,866 units |
| Sales per Unit | Total Sales ÷ Total Quantity | $352.95 |

---

## 🔍 12. Key Insights

1. **Total Sales: $30.31M** across 1,465 orders. **Valid Sales: $24.41M** from 1,211 valid orders.
2. **Lost Sales: $5.89M = 19.4% of total sales** (Cancelled $3.31M + Rejected $2.58M).
3. **Top territory: Canada with $10.64M (35.1%)**. Canada and Northwest together generate 55.5% of all sales.
4. **North America contributes 58.3%** of sales, Europe 36.3%, and Pacific 5.4%.
5. **Bikes generate 80.6% of sales** but only 32.5% of units sold. Clothing represents 30.7% of units but only 2.5% of sales.
6. **Top sub-categories:** Road Bikes (30.3%), Mountain Bikes (28.3%), and Touring Bikes (22.1%).
7. **Best-selling product by value:** Mountain-200 Black, 38 ($1.37M, 4.5% of total sales).
8. **Growth:** sales increased by **86.3% from 2012 ($7.72M) to 2013 ($14.38M)**. Peak months were June–July 2013 and March 2014.
9. **Lost-sales rate by territory:** highest in Australia (26.7%), Southwest (25.3%), Northwest and United Kingdom (23.1%); lowest in Canada (14.2%).
10. **Central territory** is an outlier: only 3 orders ($33.9K), almost all cancelled.

---

## 💡 13. Business Recommendations

1. **Protect the Bikes category** (80.6% of sales): keep stock and promotions focused on Road, Mountain, and Touring bikes.
2. **Reduce order cancellation and rejection** (19.4% = $5.89M): investigate the causes first in Australia (26.7%), Southwest (25.3%), Northwest and the UK (23.1%).
3. **Replicate Canada's process** (14.2% lost sales vs 19.4% overall) in weaker territories.
4. **Grow Clothing and Accessories:** they make up 43.8% of units but only 3.4% of sales, so bundling them with bike sales is an opportunity.
5. **Develop Germany, Australia, and Southwest** (together 14.8% of sales) to reduce the dependence on Canada and Northwest.

---

## 🧰 14. Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data exploration, analysis, and reporting |
| SQL Server | Database management and SQL queries |
| Python | Exploratory Data Analysis (EDA) and visualization |
| Power BI | Interactive dashboards and business insights |
| HTML / CSS / JavaScript | Project website |

---

## 🌐 15. Project Website

🔗 **Live Website:** https://depi-sales-analytics.vercel.app/

🔗 **GitHub Repository:** https://github.com/engineera273-alt/Sales-Data-Analysis

---

## 🖼️ 16. Power BI Dashboard

The Power BI report contains three main analysis pages: Overview, Product Analysis, and Territory Analysis.

### Page 1 – Overview
![Overview Dashboard](Power%20Bi/dashboard-page1.png)

### Page 2 – Product Analysis
![Product Analysis Dashboard](Power%20Bi/dashboard-page2.png)

### Page 3 – Territory Analysis
![Territory Analysis Dashboard](Power%20Bi/dashboard-page3.png)


---

## ⚙️ 17. Requirements

- Microsoft Excel
- SQL Server
- Python 3.x and Jupyter Notebook
- Power BI Desktop
- A modern web browser




---



<p align="center">
  <strong>Sales Data Analysis Project</strong>
  <br>
  <i>Turning Data into Meaningful Insights.</i>
</p>
