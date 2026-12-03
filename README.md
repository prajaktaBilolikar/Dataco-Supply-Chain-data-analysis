# DataCo Supply Chain Analysis (Power BI)

An end-to-end Power BI project analysing supply chain, sales and delivery performance for the DataCo dataset. It covers the data model, DAX measures, a three-page report design and the business insights and recommendations that came out of the analysis.
---

## Project overview

**Business questions**

- How are sales and profit trending, and where do they come from?
- How reliable is delivery, and which shipping modes or regions cause delays?
- Who are the customers, which products drive results, and where is money being lost?

AI-assisted modelling

This project was built with AI assistance. Claude (Anthropic's AI assistant) was connected to Power BI Desktop through the Power BI Modeling MCP server (Microsoft's Model Context Protocol server for Power BI semantic models), which lets an AI assistant read and edit the semantic model of an open Power BI file. Using that connection, Claude was used to:

- inspect the tables and columns in the model,
- create the table relationships (after checking that the dimension keys are unique and that no fact rows have unmatched keys),
- create the Dim_Date calculated table, mark it as a date table, and add the date relationships,
- create the _Measures table with all DAX measures, display folders and number formats,

Every change was made inside the open .pbix model, and the results were checked with DAX queries before being kept. The report design, the choice of KPIs, and the final review of the model, measures and conclusions are my own work and responsibility, and the visuals were built in Power BI Desktop.

**Tools:** Power BI Desktop, DAX, Power Query, Power BI Modeling MCP server, Claude.

**Scope:** order data from January 2015 to January 2018 (about 180,000 line items, 65,752 orders).

---

## Data model

Star schema with one fact table and two dimensions, plus a date table.

| Table | Type | Grain / key |
|---|---|---|
| `Fact_orders` | Fact | One row per order line item |
| `Dim_Customers` | Dimension | `Customer Id` (unique) |
| `Dim_Products` | Dimension | `Product Card Id` (unique) |
| `Dim_Date` | Date table | `Date` (marked as date table) |
| `_Measures` | Measures only | Holds all DAX measures |

## DAX measures

All measures live in the `_Measures` table, organised in display folders named after the report pages.

**Sales and Profit Overview**
`Total Sales`, `Total Profit`, `Profit Margin %`, `Total Orders`, `Avg Order Value`

**Delivery and Logistics Performance**
`Late Delivery Rate %`, `On-time Rate %`, `Avg Actual Ship Days`, `Avg Scheduled Ship Days`, `Avg Delay Days`

**Product Insights**
`Unique Customers`, `Orders per Customer`, `Units Sold`, `Avg Discount Rate`, `Profit per Order`

**time_intelligence**
`Sales YTD`, `Sales PY`, `Sales YoY %`, `Profit YTD`, `Profit PY`, `Profit YoY %`, `Orders YoY %`

---

## Report pages

Each page has five KPI cards, four charts and its own slicers. All pages share one theme (colours, fonts, card style) and synced Year and Market slicers.

### 1. Sales and Profit Overview
<img width="1287" height="727" alt="Screenshot 2026-12-03 121359" src="https://github.com/user-attachments/assets/a52f556a-0598-4ada-a8dc-f9fd75fa72d4" />


### 2. Delivery and Logistics Performance
<img width="1340" height="753" alt="Screenshot 2026-12-03 120607" src="https://github.com/user-attachments/assets/0859a4ee-58b0-4186-8902-805d936e3db4" />

### 3. Product Insights
<img width="1336" height="753" alt="Screenshot 2026-12-03 120623" src="https://github.com/user-attachments/assets/1be4df76-5c0c-4d57-ac94-543187e0abdf" />

---

## Key insights

| Area | Finding |
|---|---|
| Headline | About $36.8M sales and $4.0M profit (10.8% margin). Sales were flat to declining: $12.34M (2015), $12.30M (2016), $11.81M (2017). |
| Delivery | About 57% of shipments are late. First Class is late 100% of the time (2 actual days vs 1 promised) and Second Class about 80% (about 4 vs 2). Standard Class is late about 40%. Lateness is similar across all regions, so the cause is the shipping process rather than geography. |
| Concentration | Fan Shop is 46.5% of sales and Apparel 21.7%. Eight products account for about 85% of sales. Europe and LATAM make up 57.5% of sales. |
| Order status | About 52% of orders are in a pending, processing, on-hold or payment-review state. Cancelled and suspected-fraud orders are about 4% of sales. |

---

## Recommendations

1. **Re-set delivery promises and fix premium shipping** First and Second Class.
2. **Reduce concentration** in a few products and markets by securing supply and growing USCA and Africa.
3. **Investigate the order backlog** payment failures, holds, fraud review.

---

## How to use

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Open `DataCo_SupplyChain_DataAnalysis.pbix`.
3. If prompted, point the data source to your local copy of the dataset and click **Refresh**.
4. Explore the report pages, or inspect the model in **Model view** and **Data view**.

---

## Data source

DataCo supply chain dataset is available on Kaggle (https://www.kaggle.com/datasets/saicharankomati/dataco-supply-chain-dataset). The DataCo Smart Supply Chain dataset contains over 180,000 records and 53 features covering orders, customers, products, shipping, delivery risk, and financials across global markets.
