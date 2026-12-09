# 📊 SuperStore Sales Analytics Dashboard (Power BI)

An interactive, dark-themed **Executive Overview Dashboard** built in **Microsoft Power BI** using the **SuperStore Sales Excel Dataset** (`SuperStore Sales DataSet.xlsx`). This single-page executive report transforms **5,901 retail transactions (2019–2020)** into visual insights across revenue, profitability, shipping modes, payment preferences, monthly seasonality, and US state-level performance.

---

## 🖼️ Dashboard Preview

![SuperStore Sales Analytics Dashboard]
<img width="1253" height="591" alt="dashboard of super store" src="https://github.com/user-attachments/assets/c40927e7-36d0-4a71-ab51-07f1c433cd02" />


---

## 🎯 Key Highlights & KPIs

| Metric | Value | Details |
| :--- | :--- | :--- |
| **Total Sales** | **$1.57M** (`$1,565,804.32`) | Cumulative revenue across 2019–2020 |
| **Total Profit** | **$175.26K** (`$175,262.11`) | Net profit generated |
| **Profit Margin %** | **11.19%** | Overall profit-to-sales ratio |
| **Total Orders** | **3K** (`3,003`) | Distinct customer orders |
| **Total Customers** | **773** | Unique active buyers |
| **Total Quantity** | **22K** (`22,317`) | Total units sold |

---

## 📊 Dashboard Visuals & Breakdown

- **Interactive Region Slicer:** Filter the entire dashboard dynamically across **Central**, **East**, **South**, and **West**.
- **Sales by Payment Mode (Donut Chart):**
  - **COD:** `$667.42K` (`42.62%`)
  - **Online:** `$553.99K` (`35.38%`)
  - **Cards:** `$344.39K` (`21.99%`)
- **Sales by Product Category (Donut & Bar Charts):**
  - **Office Supplies:** `$643.71K` (`41.11%`)
  - **Technology:** `$470.59K` (`30.05%`)
  - **Furniture:** `$451.51K` (`28.84%`)
- **Sales by Region (Donut Chart):**
  - **West:** `$522.44K` (`33.37%`) | **East:** `$450.23K` (`28.75%`) | **Central:** `$341.01K` (`21.78%`) | **South:** `$252.12K` (`16.10%`)
- **Sales & Profit by Month (Dual-Axis Trend Charts):** Tracks monthly revenue and profit seasonality from **January to December**, highlighting peak Q4 performance (**September–December**).
- **Sales by Ship Mode (Bar Chart):** **Standard Class** leads with `$0.91M`, followed by **Second Class** (`$0.31M`), **First Class** (`$0.24M`), and **Same Day** (`$0.10M`).
- **Profit and Sales by State (US Filled Map):** Geographic distribution across **49 US States**.
- **Sales by Sub-Category (Ranked Bar Chart):** Top revenue drivers led by **Phones (`$197K`)**, **Chairs (`$182K`)**, **Binders (`$175K`)**, and **Storage (`$150K`)**.

---

## 🧹 Data Preparation & DAX Measures

### Power Query Cleaning
- Removed blank/junk columns (`ind1`, `ind2`) and standardized column headers (`Row ID`, `Order Date`, `Ship Date`, etc.).
- Replaced `null` entries in `Returns` with `0` (`287` returned items flagged as `1`).

### Core DAX Measures
```dax
Total Sales = SUM('SuperStore'[Sales])
Total Profit = SUM('SuperStore'[Profit])
Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)
Total Orders = DISTINCTCOUNT('SuperStore'[Order ID])
Total Customers = DISTINCTCOUNT('SuperStore'[Customer ID])
Total Quantity = SUM('SuperStore'[Quantity])

🛠️ Tools & Tech Stack
Visualization: Microsoft Power BI Desktop (Custom Dark Slate Theme)

Data Modeling & Calculations: DAX

ETL & Data Cleaning: Power Query

Data Source: Direct Excel Connection (SuperStore Sales DataSet.xlsx)

📂 Repository Structure
├── SuperStore Sales DataSet.xlsx          # Raw Excel dataset (5,901 rows)
├── Super_Store_Sales_Data_Project.pbix    # Power BI Desktop report file
├── screenshots/
│   └── dashboard_of_super_store.png       # Executive Overview screenshot
└── README.md                              # Project documentation

👤 Author
Vishalkumar Patel

Data Analyst | Power BI • SQL • Python • Excel

