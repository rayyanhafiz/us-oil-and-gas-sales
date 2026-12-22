# Checking the sales totals in Excel

Open [Oil_Gas_Preprocessing.xlsx](Oil_Gas_Preprocessing.xlsx?raw=true) and go to **Measured sales**. The first table shows how many months the source covers in each year. The second uses the same five months for every year.

For example, the oil total for January–May 2025 is in **C34**. The formula adds the volume for oil in 2025, keeps disposition code `01` and stops before 1 June.

| What to check | Jan–May 2024 | Jan–May 2025 |
| --- | ---: | ---: |
| Oil in barrels | C33 · 249,400,278 | C34 · 245,213,528 |
| Gas in thousand cubic feet | E33 · 745,108,497 | E34 · 723,400,442 |

To check the oil total from the underlying records, open **Cleaned data**. Filter **Year** to 2025, **Commodity** to Oil and **Disposition Code** to 01. The source ends in May, so all five months are already included. Select the visible cells in **Volume** and check the sum on the Excel status bar.

For 2024, also filter **Production Month** to January through May. Otherwise the sum includes all twelve months.
