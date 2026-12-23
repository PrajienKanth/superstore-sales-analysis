<div align="center">

# 📊 Superstore Sales Analysis

**End-to-end retail sales analysis with MySQL and Power BI**

![MySQL](https://img.shields.io/badge/MySQL_8-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

**9,994** order lines • **2014–2017** • **3-page** dashboard

| 💰 Sales | 📈 Profit | 🎯 Margin | 🧾 Orders |
|:---:|:---:|:---:|:---:|
| **$2.30M** | **$286.4K** | **12.47%** | **5,009** |

[Questions](#-business-questions) • [Approach](#-approach) • [Findings](#-key-findings) • [Dashboard](#-dashboard) • [Recommendations](#-recommendations) • [Files](#-files)

</div>

---

## ❓ Business Questions

1. How do sales and profit trend month by month?
2. Which products make the most profit, and which lose money?
3. Which region and category combinations are weak?
4. How do discounts affect profit?
5. How concentrated is revenue among customers?
6. How does shipping mode affect delivery time?

## 🛠 Tools

| Tool | Used for |
|---|---|
| **MySQL 8** | Data cleaning and analysis (window functions, CTEs) |
| **Power BI Desktop** | Dashboard (DAX, conditional formatting) |
| **Python** (pandas, SQLAlchemy) | Initial CSV import only |

## 🔄 Approach

```mermaid
flowchart LR
    A[CSV] -->|Python| B[(MySQL)]
    B --> C[Cleaning]
    C --> D[6 analysis queries]
    B --> E[Power BI dashboard]
```

1. Imported the CSV into MySQL (9,994 rows verified).
2. Renamed columns to snake_case and converted text dates to `DATE`, handling hidden carriage-return characters.
3. Wrote 6 analysis queries (`superstore_sales_analysis.sql`).
4. Built a 3-page Power BI dashboard on top of the MySQL table.

## 🔍 Key Findings

| Area | Finding |
|---|---|
| 📅 **Trend** | Only **2 of 48 months** were loss-making (2015-01: -$3,281, 2014-07: -$841) |
| 🏆 **Top products** | Top 10 generated **$66.5K** (23.2% of total profit); one copier alone contributed $25.2K (8.8%) |
| 📉 **Bottom products** | Bottom 10 lost **$29.5K**, erasing 44% of the top 10's profit; two Cubify 3D printer models lost $12.7K combined |
| 🪑 **Category** | Furniture is **32% of sales but only 6.4% of profit** (2.49% margin) |
| 🗺 **Region** | Central Furniture is the only loss-making region-category pair (-$2,871, -1.75% margin) |
| 🏷 **Discounts** | Lines discounted above 20% (14% of lines) averaged **-$97** each and lost **$135K**, erasing about a third of the profit earned at lower discounts |
| 👥 **Customers** | Top 20% contribute **48%** of revenue; top 40% contribute 72% |
| 🚚 **Shipping** | Standard Class handles 60% of lines at 5.0 days on average, vs 2.2 days for First Class |
| 🍂 **November margins** | Fell from 12–16% (2014–15) to 5–8% (2016–17). Discounting and category mix were ruled out; two loss-making 3D printer models explain the drop |

## 📊 Dashboard

| Page | Content |
|---|---|
| **Overview** | KPI cards, monthly sales vs profit trend, year/region/category slicers |
| **Products & Regions** | Top 10 and bottom 10 products, region × category margin matrix |
| **Discount & Shipping** | Profit by discount band, average profit per order line, delivery days by ship mode |

### Overview

![Overview page](screenshots/overview.jpg)

### Products & Regions

![Products & Regions page](screenshots/products-regions.jpg)

### Discount & Shipping

![Discount & Shipping page](screenshots/discount-shipping.jpg)

## 💡 Recommendations

- ✂️ **Cap discounts at 20%:** order lines above that threshold lose money on average.
- 🔁 **Reprice or drop loss-making products** (Cubify 3D printers, several conference tables).
- 🪑 **Review Furniture pricing and discounting** in the Central region.
- 🤝 **Focus retention on the top customer quintile**, which brings in nearly half of revenue.

## 📁 Files

| File | Description |
|---|---|
| `superstore_sales_analysis.sql` | Setup, cleaning and all analysis queries |
| `superstore_dashboard.pbix` | Power BI dashboard |
| `screenshots/` | Dashboard page screenshots |
