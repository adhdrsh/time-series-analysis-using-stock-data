# Time Series Patterns in Stock Prices

In class, trend, seasonal and cyclic are just definitions with a neat diagram next to each. I wanted to see if real stock data actually behaves like that, so I took 5 years of daily closing prices for three companies where each pattern shows up pretty clearly.

| Company | Ticker | Pattern | Jul 2021 | Jul 2026 | Return | Volatility | Max drawdown |
|---|---|---|---|---|---|---|---|
| Nvidia | NVDA | Trend | $18.16 | $206.79 | +1,039% | 51.8% | -66.4% |
| Coca-Cola | KO | Seasonal | $56.40 | $84.28 | +49.4% | 16.4% | -20.9% |
| Adidas | ADS.DE | Cyclic | €311.90 | €182.95 | -41.3% | 34.6% | -72.1% |

## Nvidia — trend

![NVDA chart](images/NVDA_chart.png)

$18 to $207 in five years. Even the 2022 crash (-66%, down to about $11) didn't reverse it — the 90-day moving average kept going up through that and the early-2025 dip. The pullbacks don't follow any rhythm, the direction just survives them. That's basically the definition of a trend.

## Coca-Cola — seasonal

![KO chart](images/KO_chart.png)

![KO monthly seasonality](images/KO_monthly_seasonality.png)

The daily chart just looks like a slow climb (+49% over 5 years, lowest volatility of the three). Grouping closing prices by month across all 5 years is where it shows: averages peak around April–June (~$67–68) and dip in September–October (~$61–62). I know raw monthly averages get affected by the overall upward trend, so this isn't a proper decomposition — STL would be the next step. But the repetition being locked to the calendar is what makes it seasonal and not cyclic.

## Adidas — cyclic

![ADS.DE chart](images/ADS_DE_chart.png)

Fell from €312 to about €94 by late 2022, recovered to ~€260 by early 2025, then fell again. Boom-bust waves every 2–3 years, deepest drawdown of the three at -72%. The gap between peaks isn't constant, which is the whole difference between cyclic and seasonal.

## How to tell them apart

- **Trend** — sustained direction, no repetition (Nvidia)
- **Seasonal** — fixed period, tied to the calendar, every year (Coca-Cola)
- **Cyclic** — variable period, tied to something external (Adidas)

## Repo layout

```
├── data/            # daily OHLCV + 30/90-day moving averages, Jul 2021 – Jul 2026
│   ├── NVDA.csv
│   ├── KO.csv
│   └── ADS_DE.csv
├── images/
├── stock_time_series_analysis.ipynb
└── README.md
```

## Run it

```bash
pip install yfinance pandas matplotlib plotly jupyter
jupyter notebook stock_time_series_analysis.ipynb
```

Run all cells top to bottom. It pulls the data, saves the CSVs, plots price with 30-day and 90-day moving averages, and makes an interactive Plotly version for zooming into peaks and troughs.

## What I'd do next

- STL decomposition for KO instead of raw monthly averages
- Autocorrelation at lag 252 to test seasonality properly
- Adjusted close for returns, since KO pays dividends
