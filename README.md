# Kenya wholesale food prices (Power BI)

A Power BI report on monthly wholesale prices for 12 staple foods across 22 Kenyan markets, January 2021 to October 2026.

It's saved as a Power BI Project (.pbip), so the model and report are plain text files you can read and diff on GitHub.

![Overview page](screenshots/1-overview.png)

## What's in it

Three pages:

- **Overview.** Pick a commodity and see the latest month's price per kg, the 12-month average, how much the price swings, and the monthly trend. A bar chart shows how each market compares with the all-market average.
- **Markets.** Price per kg by market and year, filterable by region, plus a chart of how many markets reported each month.
- **Price swings.** For each commodity, the dearest month divided by the cheapest month.

![Markets page](screenshots/2-markets.png)

![Price swings page](screenshots/3-price-swings.png)

## Findings

- Maize averaged 33.5 KES per kg in 2021, climbed to 66.1 in 2023 (peaking at 73.7 in June 2023), then fell to 39.3 in 2024.
- Cowpeas swung the most: the dearest month cost 6.5x the cheapest. White potatoes (5.9x), kale (4.9x), onions (4.5x) and tomatoes (4.4x) follow. Maize was 2.4x.
- Tomatoes went from 37.5 KES per kg in October 2024 to 166.1 in April 2025.

## A caveat worth knowing

Coverage drops a lot after 2024. Up to 19 markets reported in a single month between 2021 and 2023, but from 2025 most months have only 1 to 3. So recent figures rest on very few markets, and part of the movement in 2025 and 2026 comes from which markets happened to report. The Markets page shows this so it isn't hidden.

That's also why there's no year-on-year card. I built one that only compares markets reporting in both months, and for most commodities no market reports in both.

## Data

- Source: WFP food price data for Kenya, published on HDX.
- Wholesale prices only. Prices for a bag or crate (for example 90 kg of maize, 64 kg of tomatoes) are converted to KES per kg.
- `data/fact_prices.csv` has 4,353 rows (one price per market, commodity and month). `dim_market.csv` and `dim_commodity.csv` hold the lookups.

## Model

Star schema: `fact_prices` joined to `dim_market`, `dim_commodity` and a monthly `Calendar` table. Measures live in a `Key measures` table, for example:

```DAX
Price vs all markets =
VAR here = [Avg price per kg]
VAR allMarkets = CALCULATE ( [Avg price per kg], REMOVEFILTERS ( dim_market ) )
RETURN IF ( NOT ISBLANK ( here ), DIVIDE ( here, allMarkets ) - 1 )
```

## Open it

1. Install Power BI Desktop (Windows).
2. Clone this repo, or use Code > Download ZIP on GitHub and unzip it.
3. Put the folder at `C:\kenya-food-prices-powerbi` and open `KenyaFoodPrices.pbip`. If you keep it somewhere else, go to Transform data > Edit parameters and set `DataFolder` to the `data` folder inside your copy (keep the ending `\`).
4. Click Refresh.
