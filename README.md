# U.S. oil and gas sales, 2015–2025

The first thing I had to sort out was the date range. The data stops in May 2025, so a chart of annual totals would make the drop in sales look much larger than it was. I used January through May of every year to see how 2025 compared with earlier years.

[View the dashboard (PDF)](docs/Oil_Gas_Sales.pdf) · [Download the Excel workbook](excel/Oil_Gas_Preprocessing.xlsx?raw=true) · [Download the Power BI report](power-bi/Oil_Gas_Sales.pbix?raw=true)

![Dashboard comparing January–May oil and gas sales from 2015 to 2025, with the leading areas and offshore share for 2025](docs/dashboard.png)

## What changed in 2025?

Both oil and gas sales fell slightly from their 2024 highs. Even after the decline, the first five months of 2025 had the second-highest sales volumes for both products in the eleven years covered here.

| Sales volume | Jan–May 2024 | Jan–May 2025 | Change |
| --- | ---: | ---: | ---: |
| Oil (million barrels) | 249.4 | 245.2 | −1.7% |
| Gas (billion cubic feet) | 745.1 | 723.4 | −2.9% |

What stood out to me was where the oil sales fell. Offshore areas accounted for **93.6%** of the oil sold in early 2025, yet most of the decline came from onshore areas. Onshore sales fell by 2.98 million barrels, compared with 1.21 million offshore.

New Mexico went in opposite directions for the two products. Oil sales there fell from 15.44 to 10.95 million barrels, while gas sales rose from 467.5 to 482.8 billion cubic feet.

## How to check the figures

- **In Excel**, open the *Measured sales* sheet. The first table includes every available month. Rows 24–34 show the January–May figures used in Power BI. The *Cleaning log* records the checks on the source file.
- **In Power BI Desktop**, open the downloaded report and select **Onshore** under **Onshore or offshore**. Compare the last two points on the oil chart, then switch to **Offshore**. Clear the filter and select **New Mexico** to compare the oil and gas trends.
- **On GitHub**, you can read the [yearly figures](docs/jan-may-sales.csv) and [DAX measures](power-bi/measures.dax) without downloading either application.

## What counts as a sale?

The Office of Natural Resources Revenue (ONRR) records several ways oil and gas are used or moved. I kept all 470,830 rows in Excel and used disposition code `01` for the sales figures. This code covers measured sales with royalties due. The figures describe volumes reported to ONRR, so they cover only part of U.S. production.

I converted volumes stored as text to numbers, kept the leading zeros in county and disposition codes, and checked for duplicate rows. All 470,830 rows were distinct. I kept zero and negative entries because the source also records adjustments.

Some records have an offshore region in place of a state. Another 6,434 rows have no published state or county. These appear as **Location withheld** so their volumes still count towards the total.

The Power BI report contains a summary by year, month, land class, land category and area. Excel records gas in Mcf (thousand cubic feet). Dividing by one million gives the billion cubic feet shown in the report. Percentage changes use the unrounded totals.

## Data source

Pinar Topuz, [US Oil & Gas Production & Disposition 2015–2025](https://www.kaggle.com/datasets/pinuto/us-oil-and-gas-production-and-disposition-20152025) on Kaggle. The source file is `OGORBcsv.csv`, covering January 2015 through May 2025.
