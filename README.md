# Global Electronics Sales Analysis (Excel)

An interactive Excel dashboard on the sales of Global Electronics Retailer by product, month, store and customer, ending in five findings and two recommendations. It covers 26,326 orders and $55.8M of revenue at list prices, from January 2016 to 20 February 2021.

**Built with:** Power Query, Power Pivot (data model and DAX), PivotTables, PivotCharts and slicers.

**Main finding:** revenue grew every year from $6.9M in 2016 to $18.3M in 2019, then fell 49% to $9.3M in 2020.

![Overview page of the dashboard](images/dashboard-overview.png)

**Jump to:** [Findings](#findings) · [Dataset](#dataset) · [How I built it](#how-i-built-it) · [How to open it](#how-to-open-it) · [Contact](#author-and-contact)

## Business questions

The owner needs to plan stock, offers and store reviews. I wrote six questions to support those decisions:

1. How did revenue and profit change each year, and which quarters and months drove the change?
2. In which months do customers place the most orders, and is the pattern the same every year?
3. Which product categories sell the most and the least by quantity?
4. Which customer countries and cities bring in the most revenue?
5. Which stores earn the most and the least per square meter?
6. Who are the buying customers by gender, age group and location?

The `Questions` sheet has a written answer for each one.

## Findings

| # | Finding | Evidence |
|---|---|---|
| 1 | Revenue halved in 2020 | $18.3M in 2019 to $9.3M in 2020. The fall began in Q2 and was largest in Q4 (-$4.6M against Q4 2019). Profit followed revenue, with gross margin steady at about 58 to 59% |
| 2 | Nine of the 66 physical stores have no sales in the data | They opened between 2005 and 2012 and hold 14% of the physical floor area |
| 3 | The United States is the largest market | 54% of revenue and 48% of buying customers |
| 4 | December is the peak month for orders | Highest every year from 2016 to 2019. In 2020 the peak was February |
| 5 | Revenue per square meter differs by country and by store size | **Country:** US (17 stores) $783 and Canada (3) $750, at least twice as much as Germany (5) $373, the Netherlands (4) $325 and Australia (4) $316. **Size:** within the US, the 7 smallest stores (840 to 1,330 square meters) earn $1,012 and the 7 largest (2,000) earn $667. All figures are for the whole period |

More answers from the workbook:

- **Products:** Computers sold the most units (44,151) and TV and Video the fewest (11,236).
- **Cities:** Toronto earned the most, but only about 1% of total revenue.
- **Stores:** of the 48 stores compared, Wyoming earned the most per square meter ($1,454) and Tasmania the least ($221).
- **Customers:** they are split almost evenly by gender, and each 10-year age group from 25 to 74 holds about 15%, so customer counts give no reason to target by gender or age.

## Recommendations

1. **Check the nine stores with no sales first.** If they are closed, remove them from reports. If records are missing, fix the data. If they are open, find out why they record no sales.
2. **Put December offers and stock in the United States first.** The United States brings in 54% of revenue, and December was its busiest month every year from 2016 to 2019 (676 orders in 2019). December 2020 had only 188 US orders, so start with a small test and compare its orders with December 2019 and December 2020.

![Store Performance page of the dashboard](images/dashboard-stores.png)

## Dataset

[Global Electronics Retailer](https://mavenanalytics.io/data-playground/global-electronics-retailer) from the Maven Analytics Data Playground: sales data of a fictional company, in the public domain.

| Table | One row is | Rows |
|---|---|---|
| Sales | One product line of an order | 62,884 |
| Customers | One customer | 15,266 |
| Products | One product, with unit cost and list price in USD | 2,517 |
| Stores | One store (66 physical and 1 online) | 67 |
| Exchange_Rates | One currency's rate against USD on one date | 11,215 |

**Limits of the data**

- The data does not show why revenue fell in 2020. It has no store closing dates or reasons, and nothing on price changes, marketing, offers or stock.
- No orders are recorded from 20 March to 22 April in any year. The gap is part of why March and April look low, so I draw no conclusion about demand in those two months.
- Revenue and profit use list prices and unit costs. There are no discounts in the data, so actual figures may be lower.
- 2021 covers only 1 January to 20 February.

## How I built it

1. **Clean (Power Query):** loaded the five data files (the sixth CSV in the download is a data dictionary) and compared the row counts with the source. Zip Code was read as a number and gave errors in 27.7% of rows, so I set it to text. City names in ALL CAPS were changed to title case.
2. **Model (Power Pivot):** a star schema with Sales in the middle, connected to Customers, Products, Stores and a Calendar table. Prices and costs are already in USD, so exchange rates were not needed.
3. **Measures (DAX):** revenue, profit, margin, orders, buying customers, revenue in the previous year, and revenue and profit per square meter.
4. **Analyse:** one sheet per question (`Q1` to `Q6`), each with a pivot table and a chart.
5. **Dashboard:** two pages with navigation buttons. Three slicers (year, customer country, category) filter the Overview page (`Dashboard` sheet). Three views ignore one slicer each so they can always compare every value: monthly orders ignores the year, revenue by country ignores the country, and the category table ignores the category. The key findings line always shows all data. The Store Performance page (`Stores` sheet) covers the whole period and has no slicers.
6. **Check:** the headline numbers match the raw CSV files (compared with Claude), I matched combined filters against them, Refresh All works, and a filter with no sales shows a clear message instead of an error.

**How stores are compared:** the five stores with the most total revenue are all large (1,500 to 2,000 square meters), so stores are ranked by revenue per square meter. This measure can favor small stores: the top five are also the five smallest US stores compared. Compare stores of similar size before acting on the ranking. The ranking uses 48 stores that opened before 2016 and were still selling in 2020 or later. It leaves out the nine stores with no sales and nine with a short selling period (four opened in 2018 or 2019, five stopped selling before 2020).

![Insights sheet with findings, recommendations and limits](images/insights.png)

## Project structure

```
global-electronics-sales-analysis-excel/
├── README.md
├── .gitignore
├── excel_sales_analysis.xlsx      # the workbook: data model, analysis and dashboard
└── images/
    ├── dashboard-overview.png
    ├── dashboard-stores.png
    └── insights.png
```

## How to open it

1. Download `excel_sales_analysis.xlsx` and open it in Excel for Windows (Microsoft 365, or Excel 2019 or later), which the data model needs. If Excel asks, click Enable Editing and Enable Content.
2. Start with the `Dashboard` sheet, then `Stores` and `Insights`.
3. To use Data > Refresh All, download the CSV files from the dataset link above and point the five queries to your copies in Data > Get Data > Data Source Settings > Change Source.

## Next steps

- Find the cause of the 2020 fall by adding data on store closures, prices, marketing and stock.
- Study what the US and Canada stores do differently, then review Germany, the Netherlands and Australia.

## How I used Claude

I wrote the business questions, cleaned the data, built the data model, pivots, charts, slicers and navigation, and chose the findings and recommendations. Claude (Anthropic) designed and set up the layout and theme of the dashboard and the Insights sheet, helped with some formulas, and drafted the "What it means for the owner" and limits text, which I reviewed. It also compared my numbers with the raw data, which revealed the March to April gap and made me recheck the effect of store size, and it edited the English.

## Skills used

Power Query (data cleaning), Power Pivot (star schema), DAX, PivotTables and PivotCharts, dashboard building, conditional formatting, and Excel formulas (INDEX and MATCH, IFERROR, TEXT).

## Author and contact

**Prem Gupta**, Data Analyst

- LinkedIn: [linkedin.com/in/gupta-prem](https://www.linkedin.com/in/gupta-prem/)
- Email: [premgupta1519@gmail.com](mailto:premgupta1519@gmail.com)
- More projects: [data-analyst-journey](https://github.com/data-scientist-prem/data-analyst-journey)
