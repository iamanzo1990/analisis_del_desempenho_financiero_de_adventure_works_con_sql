# analisis_del_desempenho_financiero_de_adventure_works_con_sql
Adventure Works Financial Performance with SQL

Analysis of revenue, profitability and marketing investment by country for Adventure Works in 2017, to decide in which markets to invest the next marketing dollar.

The tools used are SQL (JOIN, LEFT JOIN, subqueries, views, NULL handling and type casting) and an Excel sheet (Dashboard) with the final results and the C→F→I (Context → Finding → Implication) insight.

Executive summary

Context & objective:

Central questions of the analysis: how much are we earning per country? and how profitable is each market once marketing spend is considered?

The analysis shows that the six markets have very similar margins (between 41.8% and 44.8%) but very different returns on marketing: the United States recovers much more per dollar invested in campaigns than the other countries, while Canada and France come last. Margin alone is therefore not enough to decide where to invest.

Data coverage:

The analysis covers 2017 sales from 6 countries in 3 regions: North America (United States and Canada), Europe (United Kingdom, Germany and France) and the Pacific (Australia). The tables ventas_2017 (sales), productos (products), productos_categorias (product categories), territorios (territories) and campanas (campaigns) were combined. The clientes (customers) table is part of the schema but is not used in the KPIs.

Methodology:

- Schema exploration: the first 10 rows of each table were reviewed and the join keys were identified (ClaveProducto, ClaveTerritorio, IDCampana).
- Cleaning: a base table, ventas_clean, was built by joining sales, products, categories and territories, with NULL handling (for example, replacing NULLs with 0 in revenue or costs).
- Calculated columns: ingreso_total (price × quantity) and costo_total (cost × quantity).
- KPIs: revenue and costs were aggregated by country/territory, campaign spend was summed by territory and joined with a LEFT JOIN. The results were saved in views.
- QA: checks of totals and margins.

KPI formulas (based on the Dashboard results):

KPI	Formula
Gross profit:	Revenue − Costs
Margin %:	    Gross profit ÷ Revenue
ROI %:	      Gross profit ÷ Campaign cost

The most important patterns are:

- The United States is the largest market (≈34% of the combined revenue) and has the highest ROI, with campaign spend lower than almost every other country.
- Canada has the highest margin but the lowest ROI, and Australia has the lowest margin.
- Campaign spend is similar across countries (between $1.8M and $2.3M), although revenue differs widely; this is why ROI drops in the smaller markets.
- In no country does gross profit fully cover campaign spend (ROI < 100%).

Recommendations

It is recommended to increase campaign spend in the United States, the market with the best ROI, and to reduce the budget in France and Canada, which have the lowest returns. In Australia, which has the lowest margin, costs should be restructured. Before moving budget, it is advisable to check whether higher spend translates into more sales, since otherwise ROI would decrease.

Limitations

- Only 2017 is analyzed, so trends and seasonality cannot be assessed.
- Gross profit does not include operating expenses other than product cost.
- Marketing spend is assigned by territory, not by product, and ROI is calculated on gross profit without subtracting the investment, so it is an approximate measure.





