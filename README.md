# 🎁 FNP Sales Analysis Dashboard (Microsoft Excel)

![FNP Sales Analysis Dashboard](images/dashboard.png)

An end-to-end sales analysis of **FNP (Ferns N Petals)**, an Indian online gifting company, built entirely in **Microsoft Excel** using Power Query, Data Model relationships, Pivot Tables, Pivot Charts, Slicers and Timelines.

---

## 📌 Table of Contents
1. [Business Problem](#-business-problem)
2. [Objectives](#-objectives)
3. [Dataset Description](#-dataset-description)
4. [Tools & Skills Used](#-tools--skills-used)
5. [Approach: How I Solved It](#-approach-how-i-solved-it)
6. [Dashboard Overview](#-dashboard-overview)
7. [Business Questions & Answers](#-business-questions--answers)
8. [Key Insights](#-key-insights)
9. [Repository Structure](#-repository-structure)
10. [How to Use This Project](#-how-to-use-this-project)
11. [Interview Q&A](#-interview-qa)


---

## 🧩 Business Problem

FNP sells gifts for different occasions such as **Anniversary, Birthday, Valentine's Day, Holi, Raksha Bandhan and Diwali**. The management has raw data spread across three separate tables (customers, products, orders) and cannot quickly answer questions like:

- How much revenue did we make, and from which occasions and categories?
- In which months and at what time of day do customers order the most?
- Which products and which cities drive the business?
- How fast are we delivering orders?

**My task:** combine the three datasets, clean and transform them, and build one interactive dashboard that answers these questions at a glance and helps the business plan stock, marketing and delivery.

---

## 🎯 Objectives

- Combine **Customers, Products and Orders** data into one analysis-ready model.
- Create new calculated fields (revenue, delivery time, month, hour, day name).
- Build **KPIs**: Total Orders, Total Revenue, Average Delivery Time, Average Spend per Order.
- Analyse revenue by **occasion, category, month, hour of day, product and city**.
- Add **Slicers and Timelines** so anyone can filter the dashboard by date and occasion.
- Convert the numbers into **business insights and recommendations**.

---

## 🗂 Dataset Description

The project uses three CSV files (all in the `data/` folder).

| File | Rows | Columns | What it contains |
|---|---|---|---|
| `customers.csv` | 100 | Customer_ID, Name, City, Contact_Number, Email, Gender, Address | Who the customers are and where they live |
| `products.csv` | 70 | Product_ID, Product_Name, Category, Price (INR), Occasion, Description | What FNP sells, the category and the unit price |
| `orders.csv` | 1,000 | Order_ID, Customer_ID, Product_ID, Quantity, Order_Date, Order_Time, Delivery_Date, Delivery_Time, Location, Occasion | Every order placed in 2023 (1 Jan 2023 – 29 Dec 2023) and when it was delivered |

**Relationships (Data Model):**
- `Orders[Customer_ID]` → `Customers[Customer_ID]`
- `Orders[Product_ID]` → `Products[Product_ID]`

Orders is the **fact table**; Customers and Products are **dimension tables** (a star schema).

---

## 🛠 Tools & Skills Used

| Area | Details |
|---|---|
| Tool | Microsoft Excel |
| Data cleaning & transformation | Power Query (merge queries, data types, date/time extraction) |
| Data modelling | Relationships between Customers, Products and Orders |
| Analysis | Pivot Tables, calculated columns, Excel date/time functions |
| Visualisation | Pivot Charts (column and line), KPI cards |
| Interactivity | Slicers (Occasion) and Timelines (Order Date, Delivery Date) |
| Dashboard design | Consistent colour theme, layout, KPI row and chart grid |

---

## 🔧 Approach: How I Solved It

### Step 1: Understand the data
Checked the three tables, their columns, data types and how they connect (Customer_ID and Product_ID are the keys).

### Step 2: Load and clean using Power Query
- Loaded all three CSVs into Power Query.
- Set correct data types: dates as **Date**, times as **Time**, price as **Number**, IDs as **Text/Whole number**.
- Checked for blanks, duplicates and wrong data types.

### Step 3: Combine the tables
- Merged the **Products** price into **Orders** using `Product_ID`, which created the column `Product.Price (INR)`.
- Connected **Customers** to **Orders** with `Customer_ID` in the Data Model, which is how city-wise analysis is possible.

### Step 4: Create calculated columns in Orders

| New column | Purpose | Logic |
|---|---|---|
| `Revenue` | Money earned from each order | `Quantity × Product.Price (INR)` |
| `Month Name` | Month-wise analysis | Month name extracted from `Order_Date` |
| `Day Name` | Which weekday sells the most | Weekday name from `Order_Date` |
| `Hour [order time]` | Which hour customers order | Hour extracted from `Order_Time` |
| `diff_order_delivery` / `Days` | Delivery duration in days | `Delivery_Date − Order_Date` |
| `Hour [delivery time]` | When deliveries happen | Hour extracted from `Delivery_Time` |

### Step 5: Build Pivot Tables (one per chart and KPI)
Each KPI and chart is powered by its own Pivot Table on a helper sheet.

### Step 6: Create Pivot Charts
Column charts for category comparisons, line charts for trends over time.

### Step 7: Add Slicers and Timelines
Connected one **Occasion** slicer and two **Timelines** (Order Date, Delivery Date) to **all** pivot tables using *Report Connections*, so one click updates the whole dashboard.

### Step 8: Design the dashboard
Hid gridlines, arranged KPI cards on top and charts below, applied a single green theme, and gave every chart a clear title.

---

## 📊 Dashboard Overview

### KPI Cards

| KPI | Value | How it is calculated |
|---|---|---|
| **Total Orders** | **1,000** | Count of Order_ID |
| **Total Revenue** | **₹35,20,984** | Sum of Revenue |
| **Order → Delivery Time** | **5.53 days** | Average of (Delivery_Date − Order_Date) |
| **Avg. Customer's Spend** | **₹3,520.98** | Total Revenue ÷ Total Orders (average spend per order) |

### Charts

| # | Chart | Type | What it shows |
|---|---|---|---|
| 1 | Revenue by Occasion | Column | Which occasion earns the most |
| 2 | Revenue by Category | Column | Which product category earns the most |
| 3 | Revenue by Hour (Order Time) | Line | At what time of day orders peak |
| 4 | Revenue by Months | Line | Seasonality across the year |
| 5 | Top 5 Products by Revenue | Column | Best-selling products |
| 6 | Top 10 Cities by Orders | Column | Where customers order the most |

### Interactive Filters
- **Order Date timeline**
- **Delivery Date timeline**
- **Occasion slicer**

---

## ❓ Business Questions & Answers

**Q1. What is the overall performance of the business?**
FNP received **1,000 orders** and earned **₹35,20,984** in revenue in 2023. The average order is worth about **₹3,521**.

**Q2. Which occasion generates the most revenue?**
**Anniversary** is the top occasion with about **₹6.75 lakh (≈19%)**, followed by **Raksha Bandhan (₹6.32 lakh)**, **All Occasions (₹5.86 lakh)** and **Holi (₹5.75 lakh)**. Valentine's Day (₹3.32 lakh) and Diwali (₹3.14 lakh) are the lowest.

**Q3. Which product category earns the most?**
**Colors** is the clear leader with about **₹10.06 lakh (≈29% of revenue)**. **Soft Toys (₹7.41 lakh)** and **Sweets (₹7.34 lakh)** follow. **Mugs (₹2.01 lakh)** and **Plants (₹2.12 lakh)** earn the least.

**Q4. Which months are the best and the worst?**
**August (₹7.37 lakh)** is the peak month, matching Raksha Bandhan. **February (₹7.05 lakh)** is next, driven by Valentine's Day. **March (₹5.12 lakh)** and **November (₹4.49 lakh)** also spike, matching Holi and Diwali. **January (₹0.95 lakh)** is the weakest month.

**Q5. At what time of day do customers order the most?**
Revenue peaks in the **evening around 7–8 PM** (about ₹1.86 lakh each hour) and shows a secondary peak around **6 AM**. The quietest hour is **10 AM** (about ₹0.95 lakh).

**Q6. Which are the top 5 products by revenue?**

| Rank | Product | Revenue |
|---|---|---|
| 1 | Magnam Set | ₹1,21,905 |
| 2 | Quia Gift | ₹1,14,476 |
| 3 | Dolores Gift | ₹1,06,624 |
| 4 | Harum Pack | ₹1,01,556 |
| 5 | Deserunt Box | ₹97,665 |

**Q7. Which cities place the most orders?**
Top 10 by customer city: **Imphal (29), Dhanbad (28), Kavali (27), Haridwar (24), Bidhannagar (21), Dibrugarh (21), Guntakal (20), North Dumdum (19), Bilaspur (18), Bhatpara (18)**.

**Q8. How fast does FNP deliver?**
On average, an order is delivered in **5.53 days**.

**Q9. Which weekday sells the most?**
**Tuesday (≈₹6.77 lakh)** and **Sunday (≈₹6.28 lakh)** lead; **Wednesday (≈₹4.15 lakh)** is the lowest.

---

## 💡 Key Insights

1. **Revenue is strongly seasonal.** The peaks in Feb, Mar, Aug and Nov line up with Valentine's Day, Holi, Raksha Bandhan and Diwali.
2. **Anniversary and Raksha Bandhan are the biggest occasions.** Together they bring about 37% of total revenue.
3. **Colors is the star category.** Nearly 3 of every 10 rupees come from it.
4. **Customers order in the evening.** The 7–8 PM window is the busiest.
5. **January is very weak** compared with the festive months.
6. **Delivery takes more than 5 days on average**, which is slow for a gifting business where timing matters.
7. **Order volume is spread across many cities**, with no single city dominating.

---

## 📁 Repository Structure

```
FNP-Sales-Analysis-Excel-Dashboard/
│
├── README.md
├── FNP_Sales_Analysis_Dashboard.xlsx   # Full workbook: data, pivots, dashboard
├── data/
│   ├── customers.csv
│   ├── orders.csv
│   └── products.csv
└── images/
    ├── dashboard.png                    # Dashboard screenshot
    └── fnp-logo.jpeg
```

---

## ▶️ How to Use This Project

1. Download or clone this repository.
2. Open `FNP_Sales_Analysis_Dashboard.xlsx` in Microsoft Excel (2016 or later; Slicers and Timelines need a desktop version).
3. Go to the **Dashboard** sheet.
4. Click the **Occasion** slicer or drag the **Date timelines** to filter all charts together.
5. Open the other sheets to see the cleaned data and the Pivot Tables behind each chart.

---

## 🎤 Interview Q&A

**Q: Explain your project in one minute.**
I analysed the sales data of FNP, a gifting company. I had three tables: customers, products and orders. I cleaned them in Power Query, connected them, created a Revenue column, and built Pivot Tables and Pivot Charts. The final dashboard has 4 KPIs, 6 charts and interactive slicers and timelines. It shows revenue of ₹35.2 lakh from 1,000 orders, with peaks in August and February, Colors as the top category, and an average delivery time of 5.53 days.

**Q: Why did you use Power Query?**
To import and clean data in a repeatable way. Data types, merges and new columns are recorded as steps, so if new data arrives I just refresh.

**Q: How did you calculate Revenue?**
Orders only had quantity, and the unit price was in the Products table. I merged price using `Product_ID` and calculated `Revenue = Quantity × Price`.

**Q: Why is it a star schema?**
Orders is the central fact table with transactions; Customers and Products are dimension tables linked through IDs. It avoids repeating data and keeps analysis fast.

**Q: How did you calculate delivery time?**
`Delivery_Date − Order_Date` for each order, then the average, which gives 5.53 days.

**Q: What do the slicers and timelines do?**
They filter data. I connected them to all Pivot Tables through Report Connections, so one selection updates every chart and KPI.

**Q: What is the difference between a Pivot Table and a Pivot Chart?**
A Pivot Table summarises data in rows and columns. A Pivot Chart is the visual form of the same summary and updates when the pivot changes.

**Q: Why line charts for months and hours but column charts for the others?**
Line charts show trends over continuous time. Column charts compare separate categories.

**Q: What was your biggest insight?**
Revenue depends on festivals: August (Raksha Bandhan) and February (Valentine's Day) are the top months, so inventory and marketing should be planned around them.

**Q: What would you improve?**
Add profit data, compare year-over-year performance, rebuild the dashboard in Power BI, and add customer segmentation (repeat vs. new customers).

**Q: What are the limitations?**
The data covers one year and 100 customers, has no cost or profit information, and shows no repeat-purchase trends.

---

⭐ If you found this project useful, please star the repository!
