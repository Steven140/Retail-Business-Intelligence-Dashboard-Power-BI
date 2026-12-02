# Retail Business Intelligence Dashboard

A retail business intelligence project developed using **Microsoft Power BI, DAX, and Power Query** to analyse sales performance, profitability, regional performance, and product category contributions.

## 1. Business Problem

Retail businesses generate large amounts of transaction data, but without a consolidated reporting system, management can find it difficult to monitor performance and identify areas that need attention.

Some key challenges include:

- Limited visibility into overall sales, orders, and profitability.
- Difficulty comparing performance across regions.
- Limited understanding of product category contributions.
- Difficulty identifying monthly sales trends.
- Lack of a consolidated view of current and previous sales performance.

The objective of this project is to transform retail data into an interactive Power BI dashboard that supports data-driven business decisions.

## 2. Project Background

This project uses a simulated retail business dataset containing information about sales transactions, customers, products, stores, returns, and dates.

The dashboard is organised into two pages:

- **Home:** A welcome page introducing the project and providing an overview of its purpose.
- **Overview:** An interactive analytical dashboard presenting key performance indicators, sales trends, regional comparisons, and category contributions.

### Tools and Technologies

- **Power BI:** Dashboard development and data visualisation.
- **Power Query:** Data cleaning and transformation.
- **DAX:** Measures and business calculations.
- **Data Modelling:** Relationships between fact and dimension tables.

## 3. Data Modelling and Table Relationships

<img width="1130" height="660" alt="image" src="https://github.com/user-attachments/assets/fe55d783-6b58-46df-a091-7af6b3da6053" />

### Data Model

The Sales table acts as the central fact table. Customers, Products, Stores, and Calendar provide descriptive information used to analyse sales.

The main relationships are:

- Customers → Sales
- Products → Sales
- Stores → Sales
- Calendar → Sales
- Sales → Returns, linked through `OrderLineID`

The dimension tables use one-to-many relationships with Sales, with single-direction filtering. The Calendar table is marked as the date table to support time-based calculations.

## 4. Dashboard and Visual Explanations

### Page 1: Home

The Home page serves as the dashboard's landing page.

It contains:
- A welcome section introducing the dashboard.
- An About section explaining the project's purpose and scope.

<img width="1248" height="700" alt="image" src="https://github.com/user-attachments/assets/c3a89177-02f7-40e5-b340-ef171c4b3e70" />

### Page 2: Overview

The Overview page provides an interactive summary of retail business performance.

<img width="1102" height="617" alt="Overview" src="https://github.com/user-attachments/assets/66389207-bb45-4317-9c14-3a1bf44102e2" />


**KPI Cards**

- **Total Sales:** Displays the total revenue generated.
- **Total Orders:** Shows the distinct number of orders.
- **Total Profit:** Displays the overall profit generated.
- **Total Customers:** Shows the number of unique customers.

**Interactive Slicers**

Three slicers allow users to filter the report:

- **Year:** Filters the analysis by year.
- **Region:** Filters performance by geographical region.
- **Category:** Filters performance by product category.

**Monthly Sales Trend — Line Chart**

<img width="1045" height="270" alt="image" src="https://github.com/user-attachments/assets/5a68b377-1e1f-4e1e-8fc3-6d76b3cf468d" />

Displays monthly sales performance over time, helping identify revenue patterns and changes across months.

**Regional Performance — Clustered Bar Chart**

<img width="1040" height="448" alt="image" src="https://github.com/user-attachments/assets/e12e0646-4a15-45cf-9ff4-9f64a5694eb6" />
<img width="1046" height="456" alt="image" src="https://github.com/user-attachments/assets/a19ab3ca-bf62-4c69-96cf-febe2f897389" />
<img width="1037" height="456" alt="image" src="https://github.com/user-attachments/assets/6c765418-d2f1-4e29-b41e-85190f31e0e2" />

Compares three key measures across regions:

- Total Sales
- Total Profit
- Total Orders

This visual allows users to compare regional performance across revenue, profitability, and order volume.

**Sales Contribution by Category — Treemap**

<img width="1043" height="295" alt="image" src="https://github.com/user-attachments/assets/279edd71-7772-4f6a-aeb0-d549f5a26d53" />

Illustrates how each product category contributes to total sales. The relative size of each section makes it easier to identify categories with larger sales contributions.

**Sales vs Previous Sales — Line and Column Chart**

<img width="1040" height="296" alt="image" src="https://github.com/user-attachments/assets/8763805c-53d4-4e7c-ac0c-706f16eeaa60" />

Compares current sales with previous-year sales over time. The combination of columns and a line helps users evaluate sales performance against the previous period.

## 5. Recommendations

The dashboard supports the following potential business actions:

1. **Review regional performance:** Investigate regions with comparatively lower sales, profit, or order volumes.
2. **Optimise category strategy:** Use category-level sales contribution to guide product and marketing decisions.
3. **Monitor monthly trends:** Track changes in sales over time to support planning and inventory decisions.
4. **Compare sales performance:** Use the previous-year comparison to identify periods of growth or decline.
5. **Track key performance indicators:** Regularly monitor sales, orders, profit, and customer numbers to assess overall business performance.

These recommendations are potential actions based on the dashboard's analytical capabilities. Further investigation would be required to establish underlying causes and expected impact.

---

## Project Structure

```text
Retail-Business-Intelligence-PowerBI/
│
├── Dashboard/
│   └── Retail_BI_Dashboard.pbix
│
├── Dataset/
│   └── Retail_Analytics_Dataset.xlsx
│
├── Screenshots/
│   ├── Home.png
│   └── Overview.png
│
├── Documentation/
│
└── README.md
```

## Project Outcome

This project demonstrates the use of Power BI for retail business analysis through data transformation, data modelling, DAX calculations, interactive filtering, and business-focused visualisation.
