# Store Sales Analytics

### An End-to-End Power BI Business Intelligence Solution on the Superstore Sales Dataset

**DEPI Graduation Project** · Data Cleaning → Data Staging → Data Modeling → DAX Development → Data Visualization

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Preparation-1F4E9A)
![DAX](https://img.shields.io/badge/DAX-15%20Measures-0B1F4B)
![Schema](https://img.shields.io/badge/Model-Star%20Schema-2F6FE4)

<p align="center">
  <img src="Screenshots/Screenshot%20(267).png" alt="Store Sales Analytics - Home page" width="100%">
</p>

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Business Context and Problem Statement](#2-business-context-and-problem-statement)
3. [Project Objectives](#3-project-objectives)
4. [Features and Analytical Capabilities](#4-features-and-analytical-capabilities)
5. [Technologies and Tools Used](#5-technologies-and-tools-used)
6. [Project Workflow and Methodology](#6-project-workflow-and-methodology)
7. [Data Architecture and Data Model](#7-data-architecture-and-data-model)
8. [Metadata and Dataset Description](#8-metadata-and-dataset-description)
9. [Challenges Faced and Solutions Implemented](#9-challenges-faced-and-solutions-implemented)
10. [Dashboard Overview and Key Insights](#10-dashboard-overview-and-key-insights)
11. [Known Limitations and Documentation Notes](#11-known-limitations-and-documentation-notes)
12. [Project Structure](#12-project-structure)
13. [Project Team](#13-project-team)
14. [Project Instructor](#14-project-instructor)
15. [Conclusion](#15-conclusion)

---

## 1. Project Overview

**Store Sales Analytics** is a graduation project that turns a flat, raw retail transactions file into an interactive, multi-page **Microsoft Power BI** dashboard. The work follows a complete business intelligence workflow: the raw data is **cleaned** in Power Query, isolated in a **staging** layer, reshaped into a **star schema**, enriched with **DAX measures**, and finally presented through a navigable report.

The source is the **Superstore Sales Dataset**: **9,800 order-line records** across **18 columns**, covering orders placed between **3 January 2015 and 30 December 2018** by **793 customers** in the **United States**. The finished report contains **6 pages**: a Home page, four analysis pages (Executive Overview, Sales Performance, Customer Analysis, Product Analysis), and a drill-through State Details page.

| Headline figure | Value | Source of verification |
|---|---|---|
| Total sales | **$2,261,536.78** | Recomputed from the raw data; matches DAX documentation and the dashboard |
| Order-line records | **9,800** | Raw data row count |
| Distinct Order IDs | **4,922** | Recomputed from the raw data |
| Unique customers | **793** | Recomputed from the raw data |
| Average shipping time | **3.96 days** | Recomputed from the raw data; matches the dashboard |
| Order date range | **3 Jan 2015 – 30 Dec 2018** | Raw data |

---

## 2. Business Context and Problem Statement

The data describes the sales activity of a retail store: each record is one product line within a customer order, with the customer, segment, shipping method, delivery location, product hierarchy and sales value attached to it.

In its raw form the file is difficult to analyze reliably:

- It is a **single wide table** that mixes transaction facts with customer, product and location attributes.
- **Dates are stored as text** and several fields have inappropriate data types.
- A **postal code value is missing** in the source.
- **Product IDs are not unique per product name**, and **postal codes are not unique per city**, so these columns cannot safely be used as keys.
- Several questions a store manager would ask — total revenue, order volume, customer reach, delivery speed, year-over-year growth, category and regional contribution — require carefully designed calculations.

The project addresses this by building a **structured, reliable and documented analytical solution** that lets users explore sales performance by time, geography, product and customer segment.

---

## 3. Project Objectives

Based on the project documentation and the delivered implementation, the team set out to, and did:

1. **Clean and prepare** the imported dataset in Power Query: correct data types, standardize date interpretation and resolve the missing postal code.
2. **Create a staging layer** (`Stg`) to act as the single clean reference for all downstream tables and to avoid query conflicts.
3. **Design a star schema** with one fact table (`Fact_Orders`) and four dimension tables (`Dim_Products`, `Dim_Customers`, `Dim_Locations`, `Dim_Date`), using surrogate keys where source identifiers were not unique.
4. **Develop DAX measures** (15 in total) that answer defined business questions on sales, orders, customers, shipping, growth and contribution.
5. **Build an interactive dashboard** with consistent KPI cards, charts, slicers, navigation and a drill-through page.
6. **Document every phase** (cleaning, modeling, DAX, visualization) in dedicated technical documents.

---

## 4. Features and Analytical Capabilities

### Dashboard pages

| # | Page | Purpose | KPI cards | Visuals |
|---|---|---|---|---|
| 1 | **Home page** | Landing page with navigation buttons to the four analysis pages | – | 4 navigation buttons |
| 2 | **Executive Overview** | Overall performance, trends and mix | Total Sales, Total Customers, Total Orders, Average Shipping Days | YoY Sales & Orders (line), Sales by Quarter (pie), Segments Performance (column) |
| 3 | **Sales Performance** | Sales growth and how sales are distributed | Average Order Value, Sales YoY Growth %, Previous Year Sales, MTD Sales | Sales vs Previous Year (line), Sales by Category (column), Top 10 States by Sales (bar), Sales by Ship Mode (donut) |
| 4 | **Customer Analysis** | Customer activity, repeat buying and sales mix | Orders per Customer, Revenue per Customer, Repeat Customers, Repeat Customers % | Top 10 Customers per Sales (bar), Total Customers by Region (donut), Total Sales by Region (column), Total Sales by Segment (pie) |
| 5 | **Product Analysis** | Category and sub-category performance | Total Sales, Furniture Sales, Office Supplies Sales, Technology Sales | Top 10 Sub-Categories by Sales (bar), Sales by Category and Segment (column), Avg Order Value by Sub-Category (bar), Orders by Category (donut) |
| 6 | **State Details** *(drill-through)* | State-level view reached by drilling through from a state | Total Sales, Total Customers, Total Orders, Average Order Value | Sales by State (Azure map), Sales Trend in Selected State (line) |

*Counts verified from the Power BI report definition: 20 KPI cards and 17 chart visuals across the five content pages.*

### Interactivity

- **Slicers** for **Year**, **Ship Mode** and **Region** on each of the four analysis pages. The documentation records the Region slicers as sharing one sync group.
- **Navigation**: four navigation buttons on the Home page, and an **Explore** button on each analysis page that opens a hidden sidebar through bookmarks (8 bookmarks saved in the report).
- **Drill-through**: the State Details page is configured as a drill-through page on `Dim_Locations[State]` (saved with *California* as the default state) and includes a **Back** button.
- **Cross-filtering** between visuals is enabled by default, and **enhanced tooltips** are switched on in the report settings.

<p align="center">
  <img src="Screenshots/Screenshot%20(269).png" alt="Sidebar navigation opened from the Explore button" width="70%"><br>
  <em>Sidebar navigation opened with the Explore button (Region slicer set to South in this capture).</em>
</p>

---

## 5. Technologies and Tools Used

| Tool / Technology | Role in the project |
|---|---|
| **Microsoft Power BI Desktop** | Report authoring, data model and dashboard (`Dashboard_PowerBI.pbix`) |
| **Power Query Editor** | Data import, type conversion, cleaning and the staging query |
| **DAX (Data Analysis Expressions)** | Measures and the calculated `Dim_Date` calendar table |
| **Star schema modeling** | Fact and dimension tables with one-to-many relationships |
| **Azure Map visual** | Geographic view on the State Details page |
| **Source file** | `Superstore Sales Dataset.csv.xls` (see [note](#11-known-limitations-and-documentation-notes) on file format) |
| **PDF documentation** | Technical documentation for each project phase |

---

## 6. Project Workflow and Methodology

```mermaid
flowchart LR
    A["Raw data<br/>Superstore Sales Dataset"] --> B["1. Data Cleaning<br/>Power Query Editor"]
    B --> C["2. Data Staging<br/>Stg table"]
    C --> D["3. Data Modeling<br/>Star schema"]
    D --> E["4. DAX Development<br/>15 measures"]
    E --> F["5. Data Visualization<br/>6-page dashboard"]
```

### 6.1 Data Cleaning

**Environment:** Power BI Desktop → *Transform Data* → Power Query Editor.

The dataset was first reviewed for structure, data types and quality issues. The following operations were performed and documented:

| Column | Original condition / issue | Action taken |
|---|---|---|
| `Row ID` | Original data type (not stated in the documentation) | Changed to **Text**, because it identifies rows rather than being used in calculations |
| `Ship Date` | Stored as text | Converted to **Date** using *Change Type → Using Locale* with **English (United Kingdom)** |
| `Order Date` | Stored as text | Converted to **Date** using *Change Type → Using Locale* with **English (United Kingdom)** |
| `Postal Code` | Null value for **Burlington** | Missing value filled with the appropriate postal code; type then changed to **Number** |
| `Sales` | Stored as text | Converted to **Decimal Number** to allow aggregation |

Key decisions:

- The **English (United Kingdom) locale** was used so that day/month ordering is interpreted correctly. This is consistent with the raw file, where dates follow the `dd/mm/yyyy` pattern (for example `08/11/2017`).
- Identifiers (`Row ID`) were kept as text because they are labels, not quantities.
- After review, **Close & Apply** loaded the cleaned dataset into Power BI.

> **Verification note.** The cleaning documentation describes the missing postal code as *a null value for Burlington*. Inspecting the raw file shows it affects **11 rows**, all belonging to the single location **Burlington, Vermont (East region)**. The exact postal code that was entered is not stated in the documentation.

### 6.2 Data Staging

Before any modeling began, the team created a **`Stg` table** that acts as the **intermediate layer between the raw data and the final data model**. It serves as the *single, clean reference point* for every table that follows.

- **Purpose:** prevent query errors, improve data isolation and enable reuse across the project.
- **Implementation:** the fact table and all four dimension tables were built **using `Stg` as their sole reference**, which avoided query conflicts and errors during the modeling phase.
- **Where it appears:** `Stg` is not one of the tables visible in the final model (`DAX`, `Dim_Customers`, `Dim_Date`, `Dim_Locations`, `Dim_Products`, `Fact_Orders`), consistent with it being a preparation-layer query.

### 6.3 Data Modeling

The model follows a **star schema** because Power BI performs best and produces the most reliable visuals with this structure. Using `Stg` as the source, the team built **one fact table** and **four dimension tables** (details in [Section 7](#7-data-architecture-and-data-model)).

Main design decisions:

- **`Product_Key` (surrogate key)** in `Dim_Products`: not every Product ID matches a single Product Name. Instead of deleting the conflicting records, a surrogate key was generated to uniquely identify each product record.
- **`Location_ID` (generated key)** in `Dim_Locations`: a single Postal Code can correspond to more than one city, so Postal Code could not serve as a unique identifier.
- **`Dim_Date` calendar table** spanning the dataset's date range, with an **active** relationship on *Order Date* and an **inactive** relationship on *Ship Date* (usable in DAX with `USERELATIONSHIP`).

### 6.4 DAX Development

All measures live in a dedicated, data-less table named **`DAX`**. The documentation records **15 measures**, of which **12 are used on report pages**; `% of Total Sales`, `Corporate Sales` and `% of Corporate Sales` are not placed on any page.

| # | Measure | DAX | Purpose |
|---|---|---|---|
| 1 | **Total Sales** | `SUM(Fact_Orders[Sales])` | Total revenue; recalculates under any time, product or region filter |
| 2 | **Total Orders** | See [note below](#total-orders-note) | Order volume |
| 3 | **Total Customers** | `DISTINCTCOUNT(Fact_Orders[Customer ID])` | Unique buyers |
| 4 | **Average Order Value** | `DIVIDE([Total Sales], [Total Orders], 0)` | Average spend per order (safe divide) |
| 5 | **Average Shipping Days** | `AVERAGEX(Fact_Orders, DATEDIFF(Fact_Orders[Order Date], Fact_Orders[Ship Date], DAY))` | Average days from order to shipment |
| 6 | **Orders per Customer** | `DIVIDE([Total Orders], [Total Customers], 0)` | Purchase frequency |
| 7 | **% of Total Sales** | `DIVIDE([Total Sales], CALCULATE([Total Sales], ALL(Fact_Orders)), 0)` | Share of total revenue (`ALL` fixes the denominator) |
| 8 | **Previous Year Sales** | `CALCULATE([Total Sales], SAMEPERIODLASTYEAR(Dim_Date[Date]))` | Prior-year benchmark |
| 9 | **Sales YoY Growth %** | `DIVIDE([Total Sales] - [Previous Year Sales], [Previous Year Sales], 0)` | Year-over-year growth |
| 10 | **Corporate Sales** | `CALCULATE([Total Sales], Dim_Customers[Segment] = "Corporate")` | Sales for the Corporate segment only |
| 11 | **MTD Sales** | `CALCULATE([Total Sales], DATESMTD(Dim_Date[Date]))` | Month-to-date sales (formula as recorded in the visualization documentation) |
| 12 | **Revenue per Customer** | `DIVIDE([Total Sales], [Total Customers])` | Sales per customer (as recorded in the visualization documentation) |
| 13 | **Repeat Customers** | Documented as *customers whose `DISTINCTCOUNT(Order ID)` is greater than 1*; exact DAX text not recorded | Customers with more than one order |
| 14 | **Repeat Customers %** | `DIVIDE([Repeat Customers], [Total Customers])` | Share of repeat customers |
| 15 | **% of Corporate Sales** | *Formula not recorded in the documentation* | Corporate share of sales (visible in the model's `DAX` table; not on any page) |

<a id="total-orders-note"></a>
> **Total Orders: two documented definitions.** The DAX documentation specifies `DISTINCTCOUNT(Fact_Orders[Order ID])`, which gives **4,922** orders. The Visualization documentation (V8) and the saved dashboard use a row count of `Order ID`, which gives **9,800**, and the dashboard cards show **10K**. The same difference flows into *Average Order Value* ($459.48 vs $230.77) and *Orders per Customer* (6.21 vs 12.36). Both sets of values were recomputed from the raw data and are correct for their respective definitions. See [Section 11](#11-known-limitations-and-documentation-notes).

**Why `DISTINCTCOUNT`, `DIVIDE`, `ALL` and `CALCULATE`?** (from the DAX documentation)

- `DISTINCTCOUNT` avoids double-counting because the fact table is at **order-line grain**: one Order ID spans several rows when an order has several products.
- `DIVIDE` safely handles division by zero.
- `ALL(Fact_Orders)` removes the visual's filter context from the denominator so percentage contributions are calculated against total store sales.
- `CALCULATE` applies an explicit filter (for example *Segment = "Corporate"*) without altering report-level slicers.

**Recomputed values** (from the raw data, no filters): Total Sales **2,261,536.78** · Total Customers **793** · Average Shipping Days **3.96** · 2017 Sales **600,192.55** · 2018 Sales **722,052.02** · Sales YoY Growth (2018) **+20.30%** · December 2018 Sales (MTD card value) **83,030** · Revenue per Customer **2,851.87** · Repeat Customers **780 (98.36%)**.

### 6.5 Data Visualization

The report uses a consistent visual identity (navy and blue palette, rounded KPI cards with icons, uniform page header with slicers and an **Explore** button) across all pages. Each analysis page follows the same pattern: **4 KPI cards on top, charts below, slicers in the header**. Page-by-page descriptions are in [Section 10](#10-dashboard-overview-and-key-insights).

---

## 7. Data Architecture and Data Model

### 7.1 Layered architecture

```
Raw data (Superstore Sales Dataset)
        │   import · type correction · missing-value fix  (Power Query)
        ▼
 Stg  ── single clean reference table (staging layer)
        │
        ├──► Dim_Products   (PK: Product_Key)
        ├──► Dim_Customers  (PK: Customer ID)
        ├──► Dim_Locations  (PK: Location_ID)
        ├──► Dim_Date       (PK: Date)  — calendar table
        └──► Fact_Orders    (FKs to all four dimensions)
                  │
                  ▼
        DAX measure table  ──►  Power BI report (6 pages)
```

### 7.2 Star schema (actual model view)

<p align="center">
  <img src="Screenshots/Screenshot%20(274).png" alt="Power BI model view showing the star schema" width="100%">
</p>

### 7.3 Relationships

All dimensions connect to `Fact_Orders` with **one-to-many (1:M)** relationships:

| Dimension (1) | Fact (M) | Join keys | Status |
|---|---|---|---|
| `Dim_Products` | `Fact_Orders` | `Product_Key` → `Product_Key` | Active |
| `Dim_Customers` | `Fact_Orders` | `Customer ID` → `Customer ID` | Active |
| `Dim_Locations` | `Fact_Orders` | `Location_ID` → `Location_ID` | Active |
| `Dim_Date` | `Fact_Orders` | `Date` → `Order Date` | Active |
| `Dim_Date` | `Fact_Orders` | `Date` → `Ship Date` | **Inactive** |

`Dim_Date` is a **role-playing dimension**: the active *Order Date* relationship drives default time analysis, while the inactive *Ship Date* relationship can be switched on inside DAX (`USERELATIONSHIP`) when analyzing shipping timelines.

### 7.4 Model size (verified)

| Table | Rows | Source of figure |
|---|---|---|
| `Fact_Orders` | 9,800 | Visualization documentation; equals the raw row count |
| `Dim_Customers` | 793 | Visualization documentation; equals distinct Customer IDs in raw data |
| `Dim_Products` | 1,893 | Visualization documentation; equals distinct (Product ID, Name, Category, Sub-Category) combinations in raw data |
| `Dim_Locations` | 628 | Visualization documentation; equals distinct (Postal Code, City, State, Country, Region) combinations in raw data |
| `Dim_Date` | Calendar from 3 Jan 2015 | Per Visualization documentation, to 1 May 2019 (see [Section 11](#11-known-limitations-and-documentation-notes)) |

---

## 8. Metadata and Dataset Description

### 8.1 Dataset description

| Attribute | Value |
|---|---|
| **Dataset name** | Superstore Sales Dataset |
| **File** | `Raw_Data/Superstore Sales Dataset.csv.xls` (UTF-8, comma-separated text) |
| **Domain** | Retail store sales (United States) |
| **Granularity** | One row per **order line** (one product within an order) |
| **Rows × columns** | 9,800 × 18 |
| **Order date range** | 3 Jan 2015 – 30 Dec 2018 |
| **Ship date range** | 7 Jan 2015 – 5 Jan 2019 |
| **Distinct values** | 4,922 Order IDs · 793 customers · 1,861 Product IDs · 529 cities · 49 states · 1 country · 4 regions · 3 segments · 3 categories · 17 sub-categories · 4 ship modes |
| **Total sales** | 2,261,536.78 |
| **Missing values** | `Postal Code`: 11 rows (all Burlington, Vermont) |

### 8.2 Raw data dictionary (18 columns)

| # | Column | Type* | Description | Example |
|---|---|---|---|---|
| 1 | `Row ID` | Text (set during cleaning) | Unique row identifier | `1` |
| 2 | `Order ID` | Text | Order identifier; repeats across the lines of one order | `CA-2017-152156` |
| 3 | `Order Date` | Date (converted from text) | Date the order was placed | `08/11/2017` |
| 4 | `Ship Date` | Date (converted from text) | Date the order was shipped | `11/11/2017` |
| 5 | `Ship Mode` | Text | Shipping method (Standard Class, Second Class, First Class, Same Day) | `Second Class` |
| 6 | `Customer ID` | Text | Customer identifier | `CG-12520` |
| 7 | `Customer Name` | Text | Customer full name | `Claire Gute` |
| 8 | `Segment` | Text | Customer segment (Consumer, Corporate, Home Office) | `Consumer` |
| 9 | `Country` | Text | Country (United States only) | `United States` |
| 10 | `City` | Text | City | `Henderson` |
| 11 | `State` | Text | State | `Kentucky` |
| 12 | `Postal Code` | Number (converted during cleaning) | Postal / ZIP code | `42420` |
| 13 | `Region` | Text | Sales region (Central, East, South, West) | `South` |
| 14 | `Product ID` | Text | Source product identifier | `FUR-BO-10001798` |
| 15 | `Category` | Text | Furniture, Office Supplies, Technology | `Furniture` |
| 16 | `Sub-Category` | Text | Product sub-category (17 values) | `Bookcases` |
| 17 | `Product Name` | Text | Product name | `Bush Somerset Collection Bookcase` |
| 18 | `Sales` | Decimal Number (converted from text) | Line-item sales value | `261.96` |

\* *Types for `Row ID`, `Order Date`, `Ship Date`, `Postal Code` and `Sales` are those documented in the cleaning phase. Types of the remaining columns are text values observed in the raw file; the documentation does not list them explicitly.*

### 8.3 Data model tables and fields

**`Fact_Orders`** — transactional order lines

| Column | Role | Description |
|---|---|---|
| `Row ID` | Identifier | Unique row identifier for the order line |
| `Order ID` | Identifier | Transaction order identifier |
| `Order Date` | FK → `Dim_Date[Date]` (active) | Date the order was placed |
| `Ship Date` | FK → `Dim_Date[Date]` (inactive) | Date the order was shipped |
| `Ship Mode` | Attribute | Shipping method |
| `Customer ID` | FK → `Dim_Customers` | Customer link |
| `Location_ID` | FK → `Dim_Locations` | Location link |
| `Product_Key` | FK → `Dim_Products` | Product link |
| `Sales` | Measure column | Sales revenue for the order line |

**`Dim_Products`** — `Product_Key` (PK, surrogate) · `Product ID` · `Product Name` · `Category` · `Sub-Category`

**`Dim_Customers`** — `Customer ID` (PK) · `Customer Name` · `Segment`

**`Dim_Locations`** — `Location_ID` (PK, generated) · `Postal Code` · `City` · `State` · `Country` · `Region`

**`Dim_Date`** — `Date` (PK) · `Month Number` · `Month Name` · `Week Number` · `Quarter`. The report also uses a `Year` field from this table (not listed in the modeling documentation).

**`DAX`** — measure-only table with 15 measures (see [Section 6.4](#64-dax-development)).

### 8.4 Dimensions and measures at a glance

| Analytical dimension | Fields used in the report |
|---|---|
| Time | `Dim_Date[Year]`, `Dim_Date[Quarter]` |
| Geography | `Dim_Locations[Region]`, `Dim_Locations[State]` |
| Product | `Dim_Products[Category]`, `Dim_Products[Sub-Category]` |
| Customer | `Dim_Customers[Segment]`, `Dim_Customers[Customer ID]` |
| Operations | `Fact_Orders[Ship Mode]` |

---

## 9. Challenges Faced and Solutions Implemented

The challenges below are those recorded in the project documentation and confirmed against the data.

| # | Challenge | Why it occurred | Solution implemented | What the team gained |
|---|---|---|---|---|
| 1 | **Product IDs linked to multiple product names** | Source data does not keep a one-to-one mapping between Product ID and Product Name. Verified: **32 Product IDs** carry more than one name, producing **1,893** distinct product records from 1,861 IDs. | Generated a surrogate **`Product_Key`** as primary key rather than deleting the conflicting records. | Data quality problems should be modeled around, not hidden by deleting rows. |
| 2 | **Postal Code is not unique to a city** | One postal code can map to more than one city. Verified: 626 distinct postal codes against **628** location records. | Created **`Location_ID`** as primary key so each ID maps to exactly one geographic record. | Natural keys must be tested for uniqueness before use. |
| 3 | **Dates stored as text** | Date columns were imported as text in a day/month format. | Converted with *Using Locale* (**English – United Kingdom**) for both `Order Date` and `Ship Date`. | Locale-aware conversion prevents day/month misinterpretation. |
| 4 | **Missing postal code** | Null postal code values for Burlington. | Filled with the appropriate postal code before converting the column to Number. | Completeness of geographic fields supports location analysis. |
| 5 | **Query conflicts while building several tables** | Building the fact and dimensions directly from raw data risks query errors and conflicts. | Introduced the **`Stg` staging table** as the sole reference for all model tables. | A staging layer isolates raw data and enables reuse. |
| 6 | **Two roles for one date dimension** | The fact table holds both an Order Date and a Ship Date. | One **active** (Order Date) and one **inactive** (Ship Date) relationship to `Dim_Date`, with `USERELATIONSHIP` available in DAX. | A single calendar table can serve multiple date roles. |
| 7 | **Counting at the correct grain** | The fact table is at order-line grain, so counting rows is not the same as counting orders. | `DISTINCTCOUNT` is used for customers; the Total Orders definition was reviewed and its implications documented (see Section 11). | The grain of the fact table must be stated explicitly in every KPI. |

*The "What the team gained" column summarizes the lesson implied by each documented decision.*

---

## 10. Dashboard Overview and Key Insights

> Values quoted below were recomputed from the raw data or read directly from the dashboard screenshots. Screenshots show the report in Power BI Desktop; where a slicer was set in the capture, it is noted.

### 10.1 Home page

Landing page titled **STORE SALES ANALYTICS** with four navigation buttons: *Executive Overview*, *Sales Performance*, *Customer Analysis* and *Product Analysis*.

### 10.2 Executive Overview

**Purpose:** a starting point for sales, customer reach, order volume and shipping time.

<img src="Screenshots/Screenshot%20(268).png" alt="Executive Overview page" width="100%">

| Question answered | Insight (no slicers applied) |
|---|---|
| How large is the business? | **2.26M** in sales from **793** customers, **9,800** order lines (card shows 10K), average shipping **3.96 days** |
| How have sales moved over time? | Annual sales: **2015 – 479,856**, **2016 – 459,436**, **2017 – 600,193**, **2018 – 722,052** |
| Which quarter is strongest? | **Q4 = 38.52%** of sales (≈871K); **Q1 = 15.53%** (≈351K) — all four years combined |
| Which segment leads? | **Consumer**, followed by Corporate, then Home Office |

### 10.3 Sales Performance

**Purpose:** a closer look at sales over time and by category, state and shipping method.

<img src="Screenshots/Screenshot%20(270).png" alt="Sales Performance page (Region = South selected)" width="100%">

*Capture taken with **Region = South** selected; figures on the cards and charts therefore reflect the South region only.*

| Question answered | Insight (full dataset, recomputed) |
|---|---|
| How is growth trending? | **+20.30%** growth in 2018 (722,052.02) over 2017 (600,192.55) |
| Which category sells most? | **Technology** (827,456) ahead of Furniture (728,659) and Office Supplies (705,422) |
| Which states lead? | **California** (≈446K), **New York** (≈306K), **Texas** (≈169K) |
| Which shipping method dominates? | **Standard Class** (≈59% of sales), then Second Class (≈20%), First Class (≈15%), Same Day (≈6%) |

### 10.4 Customer Analysis

**Purpose:** how often customers buy, how many return, and how sales spread across customers, regions and segments.

<img src="Screenshots/Screenshot%20(271).png" alt="Customer Analysis page" width="100%">

| Question answered | Insight (no slicers applied) |
|---|---|
| How loyal are customers? | **780 of 793** customers (**98.36%**) placed more than one order |
| What is a customer worth? | **2.85K** revenue per customer (2,851.87) |
| Who are the top customers? | Top customer **SM-20320** (≈25.0K), then TC-20980 (≈19.1K) |
| Where does revenue come from? | **West** (710K) > East (670K) > Central (493K) > South (389K) |
| Which segment is largest? | **Consumer 50.76%**, Corporate 30.44%, Home Office 18.79% |

### 10.5 Product Analysis

**Purpose:** sales and order value by category, sub-category and customer segment.

<img src="Screenshots/Screenshot%20(272).png" alt="Product Analysis page" width="100%">

| Question answered | Insight (no slicers applied) |
|---|---|
| Which sub-categories lead on sales? | **Phones** (327.78K), **Chairs** (322.82K), **Storage** (219.34K) |
| Which sub-category has the highest average order value? | **Copiers** (≈2,216 per order line), followed by Machines (≈1,646) |
| How do categories compare? | Furniture 728.66K · Office Supplies 705.42K · Technology 827.46K |
| What is the order mix by category? | Office Supplies **60.3%** of order lines, Furniture **21.2%**, Technology **18.5%** |

### 10.6 State Details (drill-through)

**Purpose:** state-level KPIs, map and trend, reached through drill-through from a state.

<img src="Screenshots/Screenshot%20(273).png" alt="State Details drill-through page (California)" width="100%">

*Capture shows the drill-through for **California**: Total Sales 446.31K, 570 customers, Average Order Value 229.35.*

### 10.7 Summary of key insights

- **Growth:** sales rose from ~459K (2016) to ~722K (2018); 2018 grew **+20.30%** over 2017.
- **Seasonality:** the fourth quarter contributes the largest share of sales (38.52%).
- **Mix:** Technology is the top category (36.59% of sales); West is the top region (31.40%); Consumer is the top segment (50.76%).
- **Customers:** an active base of 793 customers, nearly all of whom (98.36%) are repeat buyers.
- **Fulfilment:** average time to ship is 3.96 days.

---

## 11. Known Limitations and Documentation Notes

Cross-checking the documents, the report file and the raw data surfaced the following points. They are listed openly so the project can be defended and refined with full awareness of them. **None of these were silently resolved.**

| # | Observation | Evidence | Status |
|---|---|---|---|
| 1 | **Total Orders definition differs between documents.** DAX documentation: `DISTINCTCOUNT(Order ID)` = 4,922. Visualization documentation and dashboard: row count = 9,800 (card shows 10K). | Dashboard screenshots (Executive Overview: 10K; Customer Analysis: 12.36); raw data (9,800 rows, 4,922 distinct IDs). | **Open.** The dashboard as saved counts order lines. Because the model's internal storage is compressed, the exact saved formula could not be read directly; confirm in Power BI Desktop. |
| 2 | **Average Order Value and Orders per Customer follow the same split** ($459.48 / 6.21 per distinct order vs $230.77 / 12.36 per order line). | Recomputed from raw data. | **Open** (follows from #1). |
| 3 | **Number of report pages.** Visualization documentation (V8) covers four analysis pages; the saved report has six (adds Home and State Details). Slicers on the pages are Year, Ship Mode and Region. | Report definition inside the `.pbix`. | Documentation is behind the report. |
| 4 | **Missing postal code scope.** Documentation mentions one null for Burlington; the raw data has 11 such rows (one location). The value that was entered is not documented. | Raw data. | Consistent in substance; value unverified. |
| 5 | **Source file format.** Documentation refers to an Excel workbook; the file in `Raw_Data` is UTF-8 comma-separated text with an `.xls` extension. | File inspection. | Note for reproducibility. |
| 6 | **`Dim_Date` end date.** Modeling documentation says the calendar spans the dataset's minimum and maximum dates; Visualization documentation states 3 Jan 2015 – 1 May 2019. The last order date is 30 Dec 2018 (last ship date 5 Jan 2019). | A 2019 point is visible on the *Sales vs Previous Year* and *Sales Trend* line charts. | Unverified. Ending the calendar at 31 Dec 2018 would remove the 2019 point. |
| 7 | **`MTD Sales` shows a full month.** With *Year = 2018* saved on the card, it shows all of December 2018 (83,030), not a partial month. | Recomputed; card filter present in the report. | Open; rename or redefine. |
| 8 | **Year filter applies to three cards only.** `Sales YoY Growth %`, `Previous Year Sales` and `MTD Sales` carry a saved *Year = 2018* filter, while the other visuals on the Sales page show all years. | Report definition. | Open; label on page if intended. |
| 9 | **Region donut is not a split of customers.** 765 of 793 customers bought in more than one region, so the slices add to 2,485. | Recomputed. | Label as *customers active in each region*. |
| 10 | **Postal codes lose leading zeros.** 429 raw postal codes have 4 digits (for example North-East states), and the column was converted to Number. | Raw data inspection. | Observation made during QA; not recorded in project documentation. |
| 11 | **One duplicated record.** Two rows (Row IDs 3406 and 3407, Order US-2015-150119) are identical except for Row ID. | Raw data inspection. | Observation; not addressed in the documentation (the rows were kept). |
| 12 | **Sidebar bookmarks are configured differently** across pages (Sidebar1 and Sidebar4 target the image; Sidebar2 targets the buttons; Sidebar3 has no explicit targets). | Visualization documentation and report definition. | Test sidebar behavior on every page. |

---

## 12. Project Structure

```
DEPI_Graduation_Project/
│
├── README.md                              # Project documentation (this file)
│
├── Raw_Data/
│   └── Superstore Sales Dataset.csv.xls   # Source dataset (9,800 rows × 18 columns)
│
├── Dashboard/
│   └── Dashboard_PowerBI.pbix             # Power BI report (6 pages, star-schema model, 15 measures)
│
├── Documentation/
│   ├── Data_Cleaning_Documentation.pdf    # Phase 1 – Power Query cleaning steps
│   ├── Modelling_Documentation_v2.pdf     # Staging layer, star schema, relationships
│   ├── DAX Measures Documentation.pdf     # Measures, formulas and business questions
│   └── Visualization_Documentation.pdf    # Pages, KPIs, visuals, interaction (V8)
│
├── Screenshots/
│   ├── Screenshot (267).png               # Home page
│   ├── Screenshot (268).png               # Executive Overview
│   ├── Screenshot (269).png               # Sidebar navigation
│   ├── Screenshot (270).png               # Sales Performance (Region = South)
│   ├── Screenshot (271).png               # Customer Analysis
│   ├── Screenshot (272).png               # Product Analysis
│   ├── Screenshot (273).png               # State Details (California)
│   └── Screenshot (274).png               # Model view (star schema)
│
└── Presentation/
    └── Graduation_Project_Presentation.pptx   # Defense presentation
```

> The original project folder also contains an empty `Infograph/` folder. Git does not track empty folders, so it will only appear on GitHub once a file is added to it.

---

## 13. Project Team

1. Ahmed Sameh Sameeh Elmeligy
2. Mohamed Hisham Khamis Abdelrasoul
3. Mahmoud Yasser Abbas Hisham
4. Kareen Badrous Zaghloul
5. Ziad Youssef Talaat Mohamed
6. Yousra Mohamed Abbady Saleh

---

## 14. Project Instructor

**Mohamed Assem**

---

## 15. Conclusion

**What was accomplished.** The team took a flat retail sales file and delivered a complete BI solution: a documented cleaning process, a staging layer, a five-table star schema with surrogate keys and a role-playing date dimension, a library of 15 DAX measures, and a six-page interactive Power BI dashboard with slicers, bookmarked navigation and a drill-through page.

**Value of the dashboard.** It lets a user move from a company-wide view (sales, customers, orders, shipping time) to growth analysis, customer behavior, product performance and state-level detail, answering questions such as *Which quarter, category, region or segment drives sales? How fast is the business growing? Do customers come back?*

**Skills demonstrated.** Power Query data preparation · data quality investigation · dimensional (star-schema) modeling · key design · DAX including time intelligence and filter-context control · dashboard design and interaction design (slicers, bookmarks, drill-through) · technical documentation.

### Future recommendations

*These are suggested improvements that have **not** been implemented.*

1. Confirm and align the **Total Orders** definition across the report and DAX documentation (and with it Average Order Value and Orders per Customer), then label the KPI as *orders* or *order lines*.
2. End `Dim_Date` at **31 December 2018** to remove the empty 2019 point from line charts.
3. Rename or redefine **MTD Sales** so the label matches what it shows.
4. Label the Region customer donut as *customers active in each region*, and note on the Sales page which cards are fixed to 2018.
5. Store `Postal Code` as **Text** to preserve leading zeros, and review the single duplicated record.
6. Replace Customer ID with **Customer Name** (or both) in the *Top 10 Customers* chart for readability.
7. Use a stricter repeat-customer rule (for example three or more orders), since 98.36% of customers currently qualify.
8. Test all bookmarks and the sidebar behavior page by page.
9. Update the documentation set so it reflects the final six-page report.

---

<p align="center"><strong>Store Sales Analytics · DEPI Graduation Project</strong></p>
