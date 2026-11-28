# 🫒 Zaytoun Express – Sales & Operations Dashboard (Power BI)

An end-to-end Power BI project for a fictional food-delivery company in Jordan. It covers the full BI workflow: **cleaning messy data in Power Query, building a star-schema data model, writing DAX measures, and designing a branded multi-page report**. The project follows the scope of the Microsoft **PL-300 (Power BI Data Analyst)** exam.

> **Note:** The dataset is synthetic and was generated for practice. It does not represent a real company.

---

## 📸 Preview

| Home | Summary |
|---|---|
| ![Home](Screenshots/home.png) | ![Summary](Screenshots/summary.png) |

| Restaurants & Menu | Operations |
|---|---|
| ![Restaurants](Screenshots/restaurants.png) | ![Operations](Screenshots/operations.png) |

| Customers |
|---|
| ![Customers](Screenshots/customers.png) |

---

## 🎯 Business Questions

- How are revenue, profit and orders performing, and which cities drive them?
- Which restaurants, cuisines and menu categories bring in the most revenue and margin?
- How reliable is delivery (delivery time, ratings, cancellations by channel and month)?
- Who are the customers (age, gender, repeat vs new), and how do they behave over time?
- How does actual revenue compare to city targets?

---

## 🗂️ Dataset

Source file: [`Data/PL300_Project_Data_Zaytoun_Express.xlsx`](Data/PL300_Project_Data_Zaytoun_Express.xlsx) (7 tables)

| Table | Description | Grain |
|---|---|---|
| `Orders` | Order header: date, status, channel, payment, delivery time, rating | 1 row per order |
| `Order_Items` | Items on each order: quantity and unit price | 1 row per order line |
| `Menu_Items` | Item name, category, list price, cost price | 1 row per menu item |
| `Restaurants` | Name, cuisine, city, partner tier | 1 row per restaurant |
| `Customers` | Name, gender, city, birth year, signup date | 1 row per customer |
| `Couriers` | Name, vehicle, base city | 1 row per courier |
| `City_Targets` | Monthly revenue targets by city (wide format) | 1 row per city per year |

The data was deliberately messy to practice real cleaning work.

---

## 🧹 Power Query (Data Preparation)

- Promoted headers and skipped junk rows in `City_Targets`, then **unpivoted** the 12 month columns into `Year / Month / Target`
- Set correct data types (dates, decimals, whole numbers, text; phone numbers kept as text)
- Cleaned text: **trimmed** spaces, fixed casing, standardised categories (Channel, Order Status, Gender, City, Vehicle)
- Converted numbers stored as text (e.g. `"2.5 JOD"`, `"$12.50"`) into numeric columns
- Parsed a **mix of date formats** into a single Date column
- Handled nulls, invalid values and outliers (impossible birth years, zero or negative quantities, extreme delivery times)
- **Removed duplicates on the primary key** of each table (OrderID, CustomerID, etc.), not on descriptive columns
- Split `Full Name` into First / Last name
- Created a **Cities** dimension (reference query) so City can filter both revenue and targets
- Checked column quality and distribution, and fixed orphan keys

---

## 🧱 Data Model

Star schema with two fact tables and shared dimensions:

- **Facts:** `Orders` (order level), `Order_Items` (line level), `City_Targets`
- **Dimensions:** `Customers`, `Restaurants`, `Menu_Items`, `Couriers`, `Cities`, `Date`
- `Orders → Order_Items` (one-to-many, single direction) keeps order-level metrics such as delivery time and rating from being double-counted
- A dedicated **Date** table (marked as a date table) connects to `Orders[Order Date]` and `City_Targets[Target Date]`
- The `Restaurants → Menu_Items` relationship is **inactive** to avoid an ambiguous filter path
- All relationships are one-to-many with single-direction filtering

---

## 📐 DAX

Examples of the measures and columns in the model. The full list is in [`Dax_Measures/`](Dax_Measures/).

```DAX
Total Revenue =
SUMX ( Order_Items, Order_Items[Quantity] * Order_Items[Unit Price] )

Gross Profit = [Total Revenue] - [Total Line Cost]

Profit Margin % = DIVIDE ( [Gross Profit], [Total Revenue] )

Cancelled Orders =
CALCULATE ( COUNTROWS ( Orders ), Orders[Order Status] = "Cancelled" )

Cancellation Rate = DIVIDE ( [Cancelled Orders], COUNTROWS ( Orders ) )

Revenue LY =
CALCULATE ( [Total Revenue], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )

Active Customers = DISTINCTCOUNT ( Orders[CustomerID] )

Age Group =
VAR Age = Customers[Customer Age]
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( Age ), "Unknown",
        Age < 25, "18-24",
        Age < 35, "25-34",
        Age < 45, "35-44",
        Age < 55, "45-54",
        "55+"
    )
```

Concepts used: `CALCULATE`, `SUMX`, `DIVIDE`, `SWITCH`, `VAR / RETURN`, time intelligence (`SAMEPERIODLASTYEAR`), `DISTINCTCOUNT`, `SELECTEDVALUE` and a custom Date table.

---

## 📊 Report Pages

1. **Home** – branded landing page with navigation
2. **Summary** – revenue, orders, profit and target KPIs; profit by city, revenue trend, orders by channel, revenue vs target
3. **Restaurants & Menu** – profit margin, top restaurants, revenue by cuisine and category, restaurant detail table
4. **Operations** – rating, delivery time, cancellation rate, cancellations by channel and month, courier performance, delivery time vs rating
5. **Customers** – customer counts, repeat customers, revenue by gender and age group, top customers

**Design:** custom background layout, a palette taken from the brand logo (olive, cream, burnt orange), sidebar page navigation with an active-page state, and synced slicers (City, Year).

---

## 🔍 Sample Insights

The data is synthetic, so these are illustrative:

- **Amman** generates the highest gross profit among the five cities
- **Main** dishes account for the large majority of revenue, and **Healthy** is the top-earning cuisine
- Overall cancellation rate is about **7.8%**, with **Web** the highest channel
- Average delivery time is about **35 minutes** and average rating is **3.66 / 5**
- The **25-34** age group contributes the most revenue

---

## 🛠️ Tools

- Power BI Desktop (Power Query, DAX, data modelling, report design)
- Microsoft Excel (source data)
- Python (Pandas), used to generate the practice dataset

---

## 📁 Repository Structure

```
├── Data/                 # Source Excel file (7 tables)
├── Dax_Measures/         # All DAX measures, columns and the Date table
├── Screenshots/          # Dashboard page screenshots
├── dashboard_cl.pbix     # Power BI report
└── README.md
```

---

## ▶️ How to Open

1. Download `dashboard_cl.pbix` and open it in **Power BI Desktop**
2. If prompted, update the Excel file path in **Transform data → Data source settings** (point it to the file in `Data/`)
3. Click **Refresh**

---

## 👤 Author

**Shahim Al-Rhahleh** – Data Analyst
Skills: SQL · Python · Power BI · Excel

🔗 [LinkedIn](https://www.linkedin.com/in/shahim-rhahleh-7b7350288/) · 💻 [GitHub](https://github.com/Shahim04) · 📧 shhmrhahlh8@gmail.com
