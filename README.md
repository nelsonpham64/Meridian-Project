# Meridian Project

An ACCT 404 capstone that reconciles sales from three regional systems for Meridian Fixtures International. The project combines US, EU, and APAC sales for January–September 2026 into a common reporting measure: **net sales in USD, excluding VAT and sales tax**.

## My contribution

I designed and built the [interactive Tableau dashboard](dashboard/Meridian%20Dashboard.twbx) for our ACCT 404 team capstone. My teammates handled the upstream data preparation and reconciliation. I used the team's cleaned sales data to build a leadership view for assessing regional performance and deciding where to investigate growth opportunities.

- **Monitor performance.** KPI cards show net revenue, month-over-month growth, the top region, and the top product. A comparison-month selector lets users change the month shown in the growth card.
- **Explore regional trends.** Filters for category, region, product, and period let users narrow their analysis. The monthly trend chart and regional revenue comparison show how each market performs over time and how much it contributes overall.
- **Investigate product opportunities.** The top-five product chart and product-by-region heatmap let users compare which products lead overall and where the same product sells more or less across markets.

For example, a leader could use the growth card to spot the **21.82% decline from August to September 2026**, then use the regional trends and product views to investigate where the decline was concentrated. The heatmap also shows that **Drawer Slide 18in** generated **$11,373.60 in APAC** and **$6,705.42 in the EU** over the reporting period. That difference gives leadership a specific question to pursue: could distribution, promotion, or demand explain the gap?

[Open the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/nelson.pham1144/viz/Meridian_Recovery_UNTESTED/Dashboard1)

### Dashboard preview

![Meridian Tableau dashboard showing net revenue, monthly trends, and sales by region and product](dashboard/meridian-dashboard-preview.png)

### Interactive example: Hinges

![Dashboard filtered to Hinges, showing updated KPIs, regional trends, and product performance](dashboard/meridian-dashboard-hinges.png)

Selecting **Hinges** updates the KPIs and charts across the dashboard. With all regions still selected, September net revenue was **up 0.37%** from August for Hinges, while overall net revenue was **down 21.82%**. That difference gives leadership a reason to look at individual categories when investigating the overall decline.

## What the analysis does

1. **Prepare the data.** Standardize regional sales records and exchange-rate data in Power Query.
2. **Reconcile revenue.** The Python notebook standardizes dates and product names, flags duplicates, corrects currency and pricing anomalies, applies exchange rates, and removes VAT and sales tax. It keeps source-file and source-row references so original records can be traced.
3. **Report the results.** The Tableau dashboard and leadership summary present the sales results. The Python notebook includes the revenue bridge and summaries by region, product, and month.

## Results

The saved notebook reconciles **$280,912.01** in the initial raw-file calculation to **$202,142.24** in comparable net sales, a decrease of **$78,769.77**. The largest downward adjustments were correcting currency codes ($46,603.44), fixing unit prices entered at ten times their intended value ($15,706.85), and removing EU VAT ($12,722.52 at that step of the bridge).

| Region | Net sales (USD) | Share |
| --- | ---: | ---: |
| US | $78,969.36 | 39.07% |
| EU | $63,660.68 | 31.49% |
| APAC | $59,512.20 | 29.44% |
| **Total** | **$202,142.24** | **100.00%** |

## Explore the deliverables

| Deliverable | What you'll find |
| --- | --- |
| [Power Query workbook](power-query/Meridian%20Step%201%20-%20Power%20Query%20Prep.xlsx) | Excel workbook for the data preparation stage |
| [Python notebook](Python/Track3_Notebook.ipynb) | Transformation logic, saved results, and a step-by-step revenue bridge |
| [Cleaned sales](Python/Meridian_Clean_Sales.xlsx) and [Python outputs](Python/Meridian_Python_Outputs.xlsx) | Excel exports from the Python work |
| [Tableau dashboard](dashboard/Meridian%20Dashboard.twbx) | Packaged workbook for exploring the results in Tableau |
| [Leadership summary](reports/ACCT%20404%20-%20Meridian%20Leadership%20Summary.docx) | Executive-facing summary of the analysis |

The [Python folder](Python/) also contains HTML notebook exports. You can review the executed notebook and its saved outputs on GitHub. To rerun it in Jupyter, you'll need pandas, NumPy, and the five original CSVs in the working directory: `us_region_sales.csv`, `eu_region_sales.csv`, `apac_region_sales.csv`, `exchange_rates.csv`, and `product_master.csv`. Those inputs aren't included in this repository.

## Project origin

This repository contains selected deliverables from the [original team capstone repository](https://github.com/sydneycmendoza-dot/Meridian-Project-ACCT-404).
