<div align="center">
  <img src="header.svg" alt="Shopee Xpress Logistics Analytics" width="100%"/>

  [![Power BI](https://img.shields.io/badge/Power_BI-f2c811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
  ![DAX](https://img.shields.io/badge/DAX-0d0d0d?style=for-the-badge)
  ![Power Query](https://img.shields.io/badge/Power_Query-1c1430?style=for-the-badge)
  ![Star Schema](https://img.shields.io/badge/Star_Schema-ee4d2d?style=for-the-badge)
</div>

---

## The project

Shopee Xpress is an online-store analytics case built as my final project for the INCO championship (Kaggle data, May 2026), and it answers the questions an operations team actually argues about: Which products earn their shelf space? Which customers are worth a loyalty program? And where is shipping quietly killing the experience? Three pages, one story:

- **$2M** total netsales, **286K** total profit
- **38K** units shipped across **5,009** orders
- **793** customers served at a **4-day** average shipping time
- Sales climbing steadily every year from 2014 to 2017

## At a glance

<div align="center">
  <img src="insights.svg" alt="Headline metrics and chart" width="100%"/>
</div>


## Full walkthrough video

▶️ **[Watch the complete dashboard tour](demo.mp4)**

## The dashboard in motion

<div align="center">
  <img src="demo.gif" alt="Animated dashboard walkthrough" width="100%"/>
</div>

*Animated preview of the live dashboard - the full tour is in [demo.mp4](demo.mp4).*

## The dashboard, page by page

### 1. Executive Overview — the health check

![Executive Overview](page-overview.jpg)

The landing page puts the four headline numbers up front ($2M netsales, 286K profit, 38K quantity, 5,009 orders), then breaks the business down three ways: the **Sales by Year** trend showing uninterrupted growth from 2014 through 2017, **netsales by Region** (West leads at **$632.1K**, then East $584.2K, Central $423.5K and South $334.9K), and a donut of **segment share of total profit** — Consumer drives nearly half (**134.12K, 46.8%**), ahead of Corporate (91.98K, 32.1%) and Home Office (60.3K, 21.1%). Year, segment and region filters on the left let a manager re-slice everything in one click.

### 2. Product Analysis — where the profit really lives

![Product Analysis](page-products.jpg)

This page separates the earners from the noise: **Technology is the top category** and the **Canon imageCLASS 2200** printer alone banks about **$25.2K** in profit, roughly what four ordinary products earn combined. The **Discount vs. Quantity** view exposes the trap on the other side: Furniture and Home Office burn heavy discounts to move weak volumes, while Technology sells briskly on small discounts — proof that cutting office-supply discounts would lift profit immediately. A **Profitability vs. Sales by Sub-Category** chart flags every sub-category where revenue grows but margin leaks.

### 3. Customer & Logistics Insights — who buys and who waits

![Customer & Logistics Insights](page-customers.jpg)

The closing page joins the commercial and operational lenses: **793 total customers**, **4-day average shipping** and **$394 average order value**. A **Top 5 Customers by Sales** leaderboard names the VIPs (Tamara Chand **$18.0K**, Raymond Buch $15.1K, Sanjit Chand $13.8K) who anchor the loyalty recommendation, and the **Most Used Ship Mode** donut shows **Standard Class carrying 59.7%** of orders. The **Shipping Latency Ranking (Top 10 States)** chart is the operational punchline: most states ship in 4-5 days, but **District of Columbia lags at 6 days** — a clear, localized fix for the carrier network.

## What the analysis recommended

- Double down on **Technology**: the highest-margin category earns more variety and more shelf focus.
- Rework **discounting in Furniture and Home Office**, where price cuts buy volume but lose money.
- Reward the VIP customers with a loyalty program (for example 10% off the next order past $500).
- Review the **local shipping provider in D.C.** or add delivery capacity there to close the 2-day gap.

## Built with

Power BI · Power Query for cleaning and shaping · DAX for every measure on these pages · a star-schema data model (fact sales linked to product, customer, location and date dimensions)

## Full case study

The complete 10-page project deck from the INCO championship final project:

📄 **[Open the full case study (PDF)](https://mohammad-khairy.github.io/portfolio/media/38-inco-final-project.pdf)**
