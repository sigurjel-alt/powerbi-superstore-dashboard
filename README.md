# 🛒 Superstore Sales & Shipping Dashboard (Power BI)

An interactive two-page Power BI dashboard that analyzes a US retailer's **sales, product profitability and shipping performance**, uncovering which products, regions and shipping modes create or destroy value.

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures%20%26%20Columns-0078D4)
![Focus](https://img.shields.io/badge/Focus-Retail%20Analytics-2ea44f)

### Page 1: Sales Performance
![Superstore Dashboard - Sales Performance](screenshots/dashboard1.png)

### Page 2: Shipping Analysis
![Superstore Dashboard - Shipping Analysis](screenshots/dashboard2.png)

---

## 🎯 Objective
Help stakeholders quickly answer:
- Which **categories, sub-categories and products** are profitable, and which lose money?
- How do **regions and states** compare?
- How do **discounts** affect profit?
- How fast does the company **ship**, and does order size change delivery time?

## 📦 Dataset
- **Source:** based on the widely used *Superstore* retail sample dataset
- **Size:** 9,994 order lines across 5,009 unique orders, 793 customers and 49 states
- **Period:** January 2017 – December 2020
- **Coverage:** United States, 4 regions (Central, East, South, West), 3 segments (Consumer, Corporate, Home Office), 3 categories and 17 sub-categories

## 📊 Headline Numbers

| Metric | Value |
|--------|-------|
| Total Sales | $2.30M |
| Total Profit | $286.4K |
| Profit Margin | 12.5% |
| Total Quantity Sold | 37,873 units |
| Total Transactions (order lines) | 9,994 |
| Unique Orders | 5,009 |
| Profit per Order (card: "Revenue Per Transaction") | $57.18 |

## 🧩 Dashboard Pages & Components

### Page 1: Sales Performance
- **KPI cards:** Total Sales, Total Profit, Total Quantity Sold, Total Transaction, Revenue Per Transaction
- **Monthly Sales & Profit:** combo chart showing trend and seasonality
- **Profit by Category & Sub-Category:** clustered bar chart
- **Sales & Profit by Segment:** donut charts
- **Profit Map:** filled map of profitability
- **Top 5 / Bottom 5 Selling Products:** ranked tables (by Sales) with profit alongside
- **Slicers:** Year (Order Date), Region, Category, Segment and a Product Name search
- **Drillthrough + Back button:** drillthrough configured on `Discount`, with a Back button for navigation

### Page 2: Shipping Analysis
- **Sales & Profit by Ship Mode:** column chart
- **Average SLA by Ship Mode:** average days from order to shipment
- **Orders by Ship Mode and Segment:** bar chart
- **Impact of Order Quantity on Shipping SLA:** scatter plot
- **Slicers:** Segment, Order Date and more

## 🧮 DAX & Modeling
- `SLA` (calculated column): `DATEDIFF(Order_Date, Ship_Date, DAY)`, the number of days from order to shipment
- `Avg SLA` (measure): average of the SLA days
- `Revenue Per Transaction` (measure): `DIVIDE(SUM(data[Profit]), DISTINCTCOUNT(data[Order_ID]))`, i.e. profit per unique order
- `Total Transaction` card: count of order lines (9,994), while there are 5,009 unique orders

## 🔍 Key Insights

1. **Healthy growth.** Sales rose from **$484K in 2017 to $733K in 2020 (+51%)**, after a small dip in 2018 (−2.8%) followed by +29.5% in 2019 and +20.4% in 2020. Profit nearly doubled from **$49.5K to $93.4K**, lifting the margin from 10.2% to 12.7%.
2. **Furniture is a margin problem.** Furniture generates $742K in sales but only **$18.5K in profit (2.5% margin)**, versus **17.4% for Technology** and **17.0% for Office Supplies**.
3. **Three sub-categories lose money.** **Tables (−$17.7K)**, **Bookcases (−$3.5K)** and **Supplies (−$1.2K)** are unprofitable. Copiers (+$55.6K), Phones (+$44.5K) and Accessories (+$41.9K) lead in profit.
4. **Heavy discounts are the main profit leak.** Order lines with no discount earned **$321K in profit**, more than the company's total profit of $286K. Lines discounted above 20% (1,393 lines) lost **about $135K**.
5. **Almost 1 in 5 order lines loses money.** 1,871 lines (18.7%) are loss-making, with combined losses of **$156K** against $443K earned by profitable lines.
6. **Regional gaps are large.** The West leads with a **14.9% margin**, while the Central region manages only **7.9%**. Texas (−$25.7K), Ohio (−$17.0K) and Pennsylvania (−$15.6K) are the biggest loss-making states, while California (+$76.4K) and New York (+$74.0K) lead.
7. **Segments:** Consumer is the largest (51% of sales, 11.5% margin), while Home Office has the best margin (14.0%).
8. **Shipping:** Standard Class carries **59% of sales** with an average SLA of 5.0 days. First Class averages 2.2 days, Second Class 3.2 days and Same Day under 0.1 days. Margins are similar across modes (12–14%), so faster shipping does not cost margin.
9. **Order size does not affect delivery time.** The correlation between quantity and SLA is about **0.02**, so larger orders are not shipped more slowly.
10. **Seasonality is strong.** November ($352K), December ($325K) and September ($308K) are the peak months, while January and February are the slowest. November has the highest sales but a lower margin (10.1%) than December (13.3%).
11. **Top vs. bottom products.** The Canon imageCLASS 2200 Advanced Copier is the best seller ($61.6K sales, $25.2K profit). The Cisco TelePresence System EX90 sells well ($22.6K) but runs at a loss. The Bottom 5 are low-value consumables (each under $8 in sales). The biggest loss-makers are 3D printers and laser printers, led by the Cubify CubeX 3D Printer Double Head Print (−$8.9K).

## 💡 Recommendations
- Limit discounts above 20%, which consistently destroy profit.
- Reprice or renegotiate supplier costs for Tables and Bookcases.
- Review pricing on the loss-making printer and 3D printer products.
- Investigate the Central region and the loss-making states (Texas, Ohio, Pennsylvania).
- Plan stock and staffing ahead of the September–December peak, and watch margins during November.

## 🛠️ How to Open the Dashboard
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Click **Code → Download ZIP** on this repository page, or clone it with Git.
3. Open [`Superstore_Dashboard.pbix`](Superstore_Dashboard.pbix) in Power BI Desktop.

Use the slicers to filter, click chart elements to cross-filter, and switch between the two pages with the page tabs.

## 🧰 Skills Demonstrated
Data modeling · DAX measures and calculated columns · KPI design · Multi-page dashboard layout and storytelling · Drillthrough and navigation · Time-series, geographic and correlation analysis · Business insight and recommendation writing

> The dataset is public sample data, used here for learning and portfolio purposes only.
