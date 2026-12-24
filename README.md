# 2023 E-Commerce Orders — Sales Performance Analysis (Power BI)

**Tool:** Microsoft Power BI Desktop (Power Query, Data Modeling, DAX, Interactive Visuals)  
**Author:** Mallika Ojha  
**Year:** 2023 Dataset | Portfolio Case Study

---

## 1. Executive Summary

This project analyzes 2023 global E-Commerce order performance for a Bangalore-headquartered mobile accessories company operating across **14 countries**. Using Microsoft Power BI Desktop, the report consolidates three relational tables (`Orders`, `Customers`, and `Sales Targets`) into an interactive dashboard designed to help leadership track revenue targets, evaluate sales team and manager execution, uncover geographic and channel trends, and explore customer behavior.

### Headline 2023 KPIs

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Total Actual Sales** | ₹12.28M (12,275,890) | Across all 14 countries and 5 sales teams |
| **Total Sales Target** | ₹12.81M (12,810,000) | Sum of individual Sales POC targets |
| **Sales Variance** | -₹534.11K | Overall shortfall against annual target |
| **% Target Met** | 95.83% | Slightly below the 100% annual goal |

---

## 2. Business Context & Dataset Overview

The company sells mobile accessories globally with a fast supply chain (orders delivered within a week across 14 countries). Customers can place orders via **App**, **Website**, **WhatsApp**, or **Other** (such as a 24/7 support helpline), and are segmented into five categories (**A, B, C, D, E**).

The sales organization is divided into **5 Sales Teams** (**Alpha, Beta, Gamma, Delta, Epsilon**). Each team contains multiple Sales Managers overseeing typically 3–4 Sales POCs (Points of Contact), where each POC's individual target rolls up to their Sales Manager's target. Note that Sales POCs are not restricted to a single customer or country.

### Source Tables (Excel Workbook)

- **Orders:** Transaction-level records across 14 countries containing unique `Order ID`, `Order Datetime` (GMT), `Order Source` (`App`, `Website`, `Whatsapp`, `Other`), `Sales POC`, `Customer ID`, `Country`, and `Order Value` (in rupees).
- **Customers:** Customer dimension table with unique `Customer ID`, `Age`, `Gender`, `Customer Country`, and `Category` (`A`–`E`).
- **Sales Targets:** Mapping table linking `Sales POC` → `Sales Manager` → `Sales Team`, along with each POC's individual annual sales target.

---

## 3. Data Preparation, Modeling & DAX Architecture

- **Power Query Transformations:** Imported all three tables into Power BI Desktop, combined First Name and Last Name into a unified `Sales Manager` column, and audited missing `Sales Channel` / `Order Source` values introduced by a system bug at the start of the financial year (identifying first/last affected timestamps and documenting imputation rationale).
- **Data Model:** Connected `Orders` to `Customers` (via `Customer ID`) and `Orders` to `Sales Targets` (via `Sales POC`), ensuring accurate cross-filtering across geographic, customer, and sales hierarchy views.
- **Key Measures Table:** Consolidated all DAX calculations inside a dedicated `Key Measures` table for clean governance and reusability, including:
  - `Total_sales` — Total order revenue (formatted cleanly for cards, charts, and narratives).
  - `Target_Sales` — Total assigned sales target.
  - `Sales_varience` — Variance between actual sales and target (`-534.11K` overall).
  - `%_Target_met` — Target achievement percentage (`95.83%` overall).
  - `Total_order_count` & `Total_active_customer` — Order volume and distinct active customer counts.

---

## 4. Dashboard Pages & Interactive Features

### Page 1: Sales Targets Performance (2023)
- Features a full-width page header banner, an auto-updating **Narrative** summary strip, three aligned dropdown slicers (`Sales Team`, `Sales Manager`, `Sales POC`), KPI cards (`Sales_varience`, `%_Target_Met`, and `2023 Sales vs. Target KPI`), and a clustered column chart (`Actual vs. Target Sales by Sales Team (2023)`).
- Supports stakeholder presentations via **Bookmarks** (a slideshow view with one bookmark per Sales Team: Baseline All, Alpha, Beta, Gamma, Delta, Epsilon).

### Page 2: Interactive Explorer (Decomposition Tree)
- **Decomposition Tree** analyzing `Total_sales` across `Sales Team`, `Customer Country`, `Category`, `Order Source`, and `Sales POC`.

### Page 3: Global Sales Map & Drill-Through (`Country Manager Details`)
- A geographic Map plots `Total_sales` by country using `Orders[Country]`.
- Right-clicking any country bubble opens a dedicated **Drill-Through** page (`Country Manager Details`), showing a `← Back` button, a dynamic country card, a horizontal bar chart (`Total_sales by Sales Manager`), and a detailed matrix (`Sales Manager`, `Total_order_count`, `Total_active_customer`).
- **Key Troubleshooting Fix:** Aligned both the Map `Location` field and the destination **Drill through** well on `Orders[Country]` (with **Cross-report** and **Keep all filters** turned **Off**), cleared conflicting hardcoded tile slicers, and switched the country card to `Orders[Country]` / `Selected Country` so filters update cleanly across all visuals.

### Page 4: Mobile Layout Optimization
- Built a dedicated **Mobile layout** in Power BI Desktop (`View → Mobile layout`) focusing strictly on the **top 4–5 visuals per page** (headline KPIs, primary comparison chart, and key filter) so executives can scan performance cleanly on phones without horizontal scrolling.

---

## 5. Key Insights & Performance Highlights

- **Overall Target Gap:** In 2023, the business achieved **₹12.28M** in sales against a **₹12.81M** target (**95.83%** target met, a **-₹534.11K** shortfall).
- **Top Performing Team — Alpha:** Alpha was the only sales team to exceed its 2023 target, generating **₹3.86M** vs. **₹3.69M** (**104.72%** achieved, **+₹174.3K** surplus).
- **Primary Shortfall Drivers — Delta & Beta:**
  - **Delta** recorded **₹2.00M** (`1,999,414`) against a **₹2.31M** (`2,310,000`) target — **86.55%** target met (**-₹310.59K** variance, `-13.45%` below goal).
  - **Beta** finished at **93.05%** achieved (**-₹202.9K** variance).
  - Together, **Delta** and **Beta** accounted for the vast majority of the company's overall **-₹534.11K** variance gap.
- **Country-Level Drill-Through Spotlight (USA):** Drilling into the USA reveals **888 total orders** and **504 active customers** across **30 Sales Managers**. Top performers include:
  - **Noah Meier:** ₹412,628 (`0.41M`), 104 orders, 96 active customers (`9.65%` of USA sales)
  - **Benjamin Chen:** `0.34M`, 72 orders, 69 customers
  - **Isabella Garcia:** `0.20M`, 39 orders, 38 customers
