# Kenya wholesale food prices (Power BI)

This is a Power BI report on monthly wholesale prices for 12 staple foods across 22 Kenyan markets, from January 2021 to October 2026. I saved it as a Power BI Project (.pbip), so the data model and the report are plain text files that you can read on GitHub.

![Overview page](screenshots/Overview.png)

## Data

The prices come from the World Food Programme's food price data for Kenya, published on the [Humanitarian Data Exchange](https://data.humdata.org/dataset/wfp-food-prices-for-kenya). I kept the wholesale prices only. Prices are given for a bag or crate (for example 90 kg of maize or 64 kg of tomatoes), so I converted them all to KES per kg.

- `data/fact_prices.csv` 4,353 rows, one price per market, commodity and month
- `data/dim_market.csv` and `data/dim_commodity.csv` the lookup tables

## Tools

- Power BI Desktop (Power Query, DAX)
- Python to prepare the CSV files

## Report pages

1. Overview. Pick a commodity to see the latest month's price per kg, the 12-month average, how much the price swings and the monthly trend. There's also a bar chart of each market against the average of all markets.
2. Markets. Price per kg by market and year, with a region filter, and a chart of how many markets reported each month.
3. Price swings. For each commodity, the dearest month divided by the cheapest month.

![Markets page](screenshots/Markets.png)

![Price swings page](screenshots/PriceSwings.png)

## Findings

Maize averaged 33.5 KES per kg in 2021. It climbed to 66.1 in 2023 (with a peak of 73.7 in June 2023) and then fell to 39.3 in 2024.

Cowpeas swung the most, with the dearest month at 6.5x the cheapest. After that came white potatoes (5.9x), kale (4.9x), onions (4.5x) and tomatoes (4.4x). Maize was 2.4x.

Tomatoes went from 37.5 KES per kg in October 2024 to 166.1 in April 2025.

## Limitations

Fewer markets report after 2024. Up to 19 markets reported in a single month between 2021 and 2023, but from 2025 most months only have 1 to 3. So the recent numbers rest on very few markets, and some of the movement in 2025 and 2026 is just down to which markets happened to report that month. I added the markets-reporting chart so this is visible in the report.

It's also why there is no year-on-year card. I tried one that only compares markets that reported in both months, but for most commodities no market did.

## Data model

A star schema: `fact_prices` joined to `dim_market`, `dim_commodity` and a monthly `Calendar` table. The measures are in a `Key measures` table. For example:

```DAX
Price vs all markets =
VAR here = [Avg price per kg]
VAR allMarkets = CALCULATE ( [Avg price per kg], REMOVEFILTERS ( dim_market ) )
RETURN IF ( NOT ISBLANK ( here ), DIVIDE ( here, allMarkets ) - 1 )
```

## How to open it

1. Install Power BI Desktop (Windows).
2. Clone this repo, or use Code > Download ZIP on GitHub and unzip it.
3. Put the folder at `C:\KenyaFoodPricesPowerBI` and open `KenyaFoodPrices.pbip`. If you keep it somewhere else, go to Transform data > Edit parameters and set `DataFolder` to the `data` folder in your copy (keep the `\` at the end).
4. Click Refresh.
