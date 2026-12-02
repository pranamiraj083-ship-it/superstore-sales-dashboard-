# 🛒 Superstore Sales Analytics | Power BI

<p align="center">
  <strong>Turning Retail Transactions into Business Intelligence</strong><br>
  An interactive Power BI project for exploring sales, profit, product performance, regional trends and order-level details.
</p>

<p align="center">
  <strong>Power BI Desktop</strong> · <strong>Power Query</strong> · <strong>Data Visualization</strong> · <strong>Business Intelligence</strong>
</p>

---

## 📌 Project Overview

**Superstore Sales Analytics** is an interactive Business Intelligence project created in Microsoft Power BI using the Sample Superstore Sales dataset.

The report is designed with a distinctive **Black & Gold visual identity** and a clear navigation experience. It brings together a welcome page, a sales performance dashboard and a detailed order-level report so users can move from high-level business performance to individual transactions.

The project was developed as **Power BI Practical Report 1 (PR 1)** using the task brief supplied by Red & White Skill Education.

## 🎯 Project Objectives

- Import and prepare retail sales data using Power Query.
- Explore sales, profit, quantity and discount performance.
- Compare product categories and regional performance.
- Build KPI cards and interactive charts.
- Add slicers and configure report filters.
- Enable cross-filtering between report visuals.
- Create a detailed order information page.
- Apply a consistent, professional report theme.
- Document the project and its workflow for GitHub.

## 🖥️ Report Preview

### 1. Welcome / Home Page

<p align="center">
  <img src="superstore sales dashboard/screen short/homepage.png" alt="Black and gold Superstore Analytics welcome page" width="900">
</p>

The landing page introduces the project with a premium black-and-gold design and two clear navigation areas:

- **Sales Dashboard** – explore sales, profit, quantity and regional performance.
- **Order Details** – explore customer orders, products and transactions.

### 2. Sales Performance Dashboard

<p align="center">
  <img src="superstore sales dashboard/screen short/dashboard.png" alt="Superstore sales dashboard with KPI cards, charts and slicers" width="900">
</p>

The main dashboard provides a consolidated view of business performance.

**KPI cards shown in the report**

| KPI | Displayed value |
|---|---:|
| Total Sales | 1.50M |
| Total Profit | 178.57K |
| Total Quantity | 25K |
| Average Discount | 16% |

*These are the values visible in the supplied dashboard screenshot. Values can change when report filters or slicers are applied.*

**Visual analysis included**

- Total sales by category
- Total revenue by product
- Profit by region
- Sales by sub-category
- Category selection
- Region selection

### 3. Order Details

<p align="center">
  <img src="superstore sales dashboard/screen short/order detais.png" alt="Detailed Superstore order table" width="900">
</p>

The Order Details page provides a transaction-level view. The supplied screenshot shows fields such as:

- Region Code
- Sum of Order Year
- Sum of Order Number Part
- Year, Quarter, Month and Day
- Ship Date
- Customer Name
- Product Name
- Category
- Sum of Sales
- Sum of Quantity
- Sum of Profit

This page supports detailed inspection of individual orders, customers, products and transaction performance.

---

## 📂 Dataset Information

| Item | Details |
|---|---|
| Dataset | Sample Superstore Sales Dataset |
| Source | Kaggle |
| Original file | `Sample - Superstore.csv` |
| File format | CSV |
| Original row count | 9,994 |
| Original column count | 21 |
| Main subject | Retail orders, sales and profitability |

**Dataset source:** [Sample Superstore Dataset – Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

### Original Dataset Columns

`Row ID`, `Order ID`, `Order Date`, `Ship Date`, `Ship Mode`, `Customer ID`, `Customer Name`, `Segment`, `Country`, `City`, `State`, `Postal Code`, `Region`, `Product ID`, `Category`, `Sub-Category`, `Product Name`, `Sales`, `Quantity`, `Discount`, `Profit`.

> **Data note:** The dataset contains 9,994 rows and 21 columns before the transformations described in the practical brief. The brief asks for the Consumer and Corporate segments to be retained and for selected columns to be removed. Therefore, the final loaded row and column counts may differ from the original CSV.

## 🧹 Data Preparation – Power Query

The dataset was brought into Power BI Desktop and prepared in Power Query Editor.

The practical brief covers the following cleaning and transformation workflow:

1. Connect to the CSV / Excel data source.
2. Preview the source data in Navigator.
3. Open Power Query Editor using **Transform Data**.
4. Explore Queries, Data Preview and Applied Steps.
5. Enable Column Quality, Column Distribution and Column Profile.
6. Rename at least three columns for readability.
7. Set suitable data types:
   - Order Date → Date
   - Sales → Decimal Number
   - Quantity → Whole Number
   - Discount → Decimal Number
   - Profit → Decimal Number
8. Check Sales and Profit for null values and remove rows with nulls if present.
9. Filter Segment to retain **Consumer** and **Corporate**.
10. Split Order ID by the `-` delimiter to extract the region code.
11. Remove Row ID, Country and Postal Code as specified in the brief.
12. Use **Close & Apply** to load the prepared data.

## 📊 Dashboard Features

| Feature | Purpose |
|---|---|
| KPI Cards | Summarize sales, profit, quantity and average discount |
| Category Analysis | Compare sales across product categories |
| Product Analysis | Review revenue by product |
| Regional Analysis | Compare profit across regions |
| Sub-Category Analysis | Inspect sales across sub-categories |
| Region Slicer | Filter the report by region |
| Category Slicer | Filter the report by category |
| Order Details Table | Inspect transaction-level information |

## 🧮 KPI Measures

The following DAX measures represent the KPI calculations used or suitable for the dashboard, assuming the loaded table is named `Superstore`.

```DAX
Total Sales =
SUM(Superstore[Sales])
```

```DAX
Total Profit =
SUM(Superstore[Profit])
```

```DAX
Total Quantity =
SUM(Superstore[Quantity])
```

```DAX
Average Discount =
AVERAGE(Superstore[Discount])
```

**Formatting note:** Format Average Discount as a percentage. If the source values are stored as decimal fractions (for example, `0.16`), percentage formatting displays `16%`.

## 🎨 Design System

The report uses a **Black & Gold Business Intelligence** style.

- **Primary background:** Black / near-black
- **Accent colour:** Gold / yellow
- **Dashboard cards:** Light surfaces with gold borders
- **Typography:** Bold, high-contrast headings
- **Layout:** Clear navigation, aligned visuals and readable labels

The design aims to give the report a premium retail-analytics appearance while keeping key metrics and chart labels easy to read.

## ⚙️ Power BI Practical Tasks

The project brief lists 13 task groups. The report pages and supplied screenshots document the landing page, sales dashboard and order details view. The practical workflow includes:

| Task | Work covered |
|---|---|
| 01 | Connect to the Superstore data source |
| 02 | Explore Power Query Editor |
| 03 | Clean and transform the table |
| 04 | Explore the Fields pane |
| 05 | Explore the Visualizations pane |
| 06 | Create four KPI cards |
| 07 | Create sales and profit bar charts |
| 08 | Format titles, colours and data labels |
| 09 | Add Region and Category slicers |
| 10 | Configure page-level and visual-level filters |
| 11 | Format report pages and create an order details page |
| 12 | Apply a professional Power BI theme |
| 13 | Configure visual interactions and cross-filtering |

### Filter and Interaction Configuration in the Practical Brief

- Page-level Ship Mode filter: Standard Class and Second Class.
- Visual-level filter: Top 5 Sub-Categories by Sales.
- Region and Category slicers.
- Cross-filtering / cross-highlighting between visuals, with at least three visual pairs configured.

## 🛠️ Tools & Technologies

- **Microsoft Power BI Desktop** – report development and visualization.
- **Power Query Editor** – data cleaning and transformation.
- **DAX** – KPI and aggregation measures.
- **CSV** – source dataset format.
- **GitHub** – project version control and documentation.

## 📁 Suggested GitHub Repository Structure

Organize the repository in the following way before publishing:

```text
Superstore-Sales-dashboard/
│
├── README.md
│
├── screen short/
│   ├── 01-homepage.png
│   ├── 02-sales-dashboard.png
│   └── 03-order-details.png
│
├── data/
│   └── Sample - Superstore.csv
│
├── power bi/
│   └── Superstore_Sales_Analytics.pbix

```

The screenshots in `assets/` are included with this README package. Add your actual `.pbix` report and theme JSON file to the indicated folders if you have them. The PBIX and theme JSON were not part of the files supplied for preparing this README.

## 🚀 How to Open the Project

1. Download or clone this GitHub repository.
2. Open **Microsoft Power BI Desktop**.
3. Open `report/Superstore_Sales_Analytics.pbix`.
4. If Power BI asks for the source file location, browse to `data/Sample - Superstore.csv` and update the source path.
5. Select **Refresh** to reload the data.
6. Explore the report pages, slicers, filters and visuals.

If you are starting from the CSV instead, choose **Home → Get Data → Text/CSV**, select the dataset, and use **Transform Data** to begin the preparation workflow.

## 💡 Business Questions This Report Helps Explore

- What is the overall sales and profit performance?
- Which product category contributes the most sales?
- How does revenue vary by product?
- Which region generates the highest profit?
- Which sub-categories contribute strongly to sales?
- How do the results change when a region or category is selected?
- Which customers, products and transactions are visible in the detailed order table?

## 📈 Key Dashboard Highlights

Based on the supplied dashboard screenshot:

- Total Sales is displayed as **1.50M**.
- Total Profit is displayed as **178.57K**.
- Total Quantity is displayed as **25K**.
- Average Discount is displayed as **16%**.
- The regional profit chart shows West, East, South and Central.
- Category and Region selections are available for report exploration.

These are screenshot-level observations, not a separate statistical audit of the filtered dataset.

## 🎓 Learning Outcomes

Through this practical project, the workflow provides experience with:

- Connecting a CSV dataset to Power BI.
- Understanding Power Query and data profiling.
- Renaming columns and assigning data types.
- Filtering and splitting columns.
- Creating KPI cards and chart visuals.
- Using slicers and report filters.
- Configuring cross-filtering between visuals.
- Formatting a multi-page report.
- Presenting detailed transaction data.
- Documenting a BI project in GitHub.

## 🔮 Possible Future Enhancements

- Add a dedicated time-series sales and profit trend.
- Add a Top 10 customers analysis page.
- Add year-over-year sales and profit comparisons.
- Add drill-through from category charts to product details.
- Add tooltips with additional product and customer metrics.
- Publish the report to Power BI Service where access permits.

## 📋 Submission Checklist – PR 1

Use this checklist before submitting the practical:

- [ ] Final `.pbix` file with the 13 task groups completed.
- [ ] At least 8 Power Query transformation steps.
- [ ] Four formatted KPI cards and two formatted bar charts.
- [ ] Region and Category slicers.
- [ ] Page-level and visual-level filters configured.
- [ ] Cross-filtering on at least three visual pairs.
- [ ] Theme applied and visuals consistently formatted.
- [ ] At least two report pages.
- [ ] Recorded video showing face and Power BI screen (5–10 minutes).
- [ ] Public GitHub repository containing project files.
- [ ] README with meaningful project screenshots.
- [ ] At least three descriptive Git commits.
- [ ] Video link shared through Google Drive or an unlisted YouTube link.

## 👩‍💻 Author & Project Links

| Detail | Information |
|---|---|
| Author | **Raj Kumar** |
| GitHub Username | `pranamiraj083-ship-it` |
| GitHub Profile | [github.com/pranamiraj083-ship-it](https://github.com/pranamiraj083-ship-it) |
| Project Repository | [Superstore Sales Dashboard](https://github.com/pranamiraj083-ship-it/superstore-sales-dashboard-) |
| Project | Superstore Sales Analytics |
| Subject | Power BI – Practical Report 1 |
| Institute | Red & White Skill Education |
| Dataset | Sample Superstore Sales Dataset ([Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)) |

<p align="center">
  <strong>SUPERSTORE SALES ANALYTICS</strong><br>
  <em>Smarter Insights. Better Decisions. Stronger Business Performance.</em>
</p>
