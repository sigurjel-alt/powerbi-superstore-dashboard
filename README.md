# 🛒 Superstore Sales & Shipping Dashboard (Power BI)

An interactive Power BI dashboard that analyzes a US retailer's **sales, product profitability and shipping performance**, uncovering which products, regions and shipping modes create or destroy value.

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures%20%26%20Columns-0078D4)
![Focus](https://img.shields.io/badge/Focus-Retail%20Analytics-2ea44f)

![Superstore Dashboard](screenshots/dashboard1.png)

![Superstore Dashboard](screenshots/dashboard2.png)

---

## 🎯 Objective
Help stakeholders quickly answer:
- Which **categories, sub-categories and products** are profitable, and which lose money?
- How do **regions and states** compare?
- How do **discounts** affect profit?
- How fast does the company **ship**, and does order size change delivery time?

## 📦 Dataset
- **Source:** based on the widely used *Superstore* retail sample dataset
- **Size:** 9,994 order lines across 5,009 unique orders
- **Period:** January 2017 – December 2020
- **Coverage:** United States, 4 regions, 3 segments (Consumer, Corporate, Home Office), 3 categories and 17 sub-categories

## 📊 Headline Numbers

| Metric | Value |
|--------|-------|
| Total Sales | $2.30M |
| Total Profit | $286.4K |
| Profit Margin | 12.5% |
| Quantity Sold | 37,873 units |
| Transactions (unique orders) | 5,009 |
| Average Revenue per Order | ≈ $459 |

## 🧩 Dashboard Components
- **KPI cards:** Total Sales, Total Profit, Total Quantity, Total Transactions, Revenue per Transaction
- **Sales & Profit by Segment:** donut charts
- **Profit by Category & Sub-Category:** clustered bar chart
- **Monthly Sales & Profit:** combo chart for trend and seasonality
- **Top 5 / Bottom 5 Selling Products:** ranked tables
- **Profit Map:** filled map by state
- **Shipping Analysis:** Sales & Profit by Ship Mode, Average SLA by Ship Mode, Orders by Ship Mode and Segment, and a scatter plot of Order Quantity vs. SLA
- **Drillthrough page + Back button:** drill into discount details and return easily
- **Slicers:** Category, Segment, Product Name and Order Date

## 🧮 DAX & Modeling
- `SLA` (calculated column): `DATEDIFF(Order_Date, Ship_Date, DAY)`, the number of days from order to shipment
- `Avg SLA` and `Revenue Per Transaction` (measures)
- Drillthrough configured on `Discount`

## 🔍 Key Insights

1. **Healthy growth.** Sales rose from **$484K in 2017 to $733K in 2020 (+51%)** and profit nearly doubled from **$49.5K to $93.4K**.
2. **Furniture is a margin problem.** Furniture generates $742K in sales but only **$18.5K in profit (2.5% margin)**, versus **17.4% for Technology** and **17.0% for Office Supplies**.
3. **Three sub-categories lose money.** **Tables (−$17.7K)**, **Bookcases (−$3.5K)** and **Supplies (−$1.2K)** are unprofitable. Copiers (+$55.6K), Phones (+$44.5K) and Accessories (+$41.9K) lead in profit.
4. **Heavy discounts are the main profit leak.** Orders with no discount earned **$321K in profit**. Orders discounted above 20% lost **about $135K** (−$35.8K for 20–40% and −$99.6K for over 40%).
5. **Regional gaps are large.** The West leads with a **14.9% margin**, while the Central region manages only **7.9%**. Texas (−$25.7K), Ohio (−$17.0K) and Pennsylvania (−$15.6K) are the biggest loss-making states, while California (+$76.4K) and New York (+$74.0K) lead.
6. **Segments:** Consumer is the largest (51% of sales, 11.5% margin), while Home Office has the best margin (14.0%).
7. **Shipping:** Standard Class carries **59% of sales** with an average SLA of 5.0 days. First Class averages 2.2 days, Second Class 3.2 days and Same Day under 0.1 days. Profit margins are similar across modes (12–14%), so faster shipping does not cost margin.
8. **Order size does not affect delivery time.** The correlation between quantity and SLA is about **0.02**, so larger orders are not shipped more slowly.
9. **Seasonality is strong.** November ($352K), December ($325K) and September ($308K) are the peak months, while January and February are the slowest.
10. **Top vs. bottom products.** The Canon imageCLASS 2200 Advanced Copier is the best seller ($61.6K sales, $25.2K profit). The Cisco TelePresence System EX90 sells well ($22.6K) but runs at a loss.

## 💡 Recommendations
- Limit discounts above 20%, which consistently destroy profit.
- Reprice or renegotiate supplier costs for Tables and Bookcases.
- Investigate the Central region and the loss-making states (Texas, Ohio, Pennsylvania).
- Stock up and plan staffing ahead of the September–December peak.

## 🛠️ How to Open the Dashboard
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Click **Code → Download ZIP** on this repository page, or clone it with Git.
3. Open [`Superstore_Dashboard.pbix`](Superstore_Dashboard.pbix) in Power BI Desktop.

Use the slicers to filter, click chart elements to cross-filter, and use drillthrough to explore discount details.

## 🧰 Skills Demonstrated
Data modeling · DAX measures and calculated columns · KPI design · Dashboard layout and storytelling · Drillthrough and navigation · Time-series, geographic and correlation analysis · Business insight and recommendation writing

> The dataset is public sample data, used here for learning and portfolio purposes only.
