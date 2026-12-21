# Time Series Patterns in Stock Prices

Built alongside the time series coursework in my M.Sc. Integrated Data Science programme at SASTRA (Thanjavur): trend, seasonal and cyclic are the three patterns the course defines first, and this project checks whether they actually show up in real data. It takes 5 years of daily closing prices for three companies chosen because each one shows a different pattern cleanly, and checks the pattern against the numbers instead of just eyeballing the chart.

## The three patterns, in one table

| Company | Ticker | Pattern | Start (16 Jul 2021) | End (16 Jul 2026) | 5-yr return | Annualised volatility | Max drawdown |
|---|---|---|---|---|---|---|---|
| Nvidia | NVDA | Trend | $18.16 | $206.79 | **+1,039%** | 51.8% | -66.4% |
| Coca-Cola | KO | Seasonal | $56.40 | $84.28 | +49.4% | 16.4% | -20.9% |
| Adidas | ADS.DE | Cyclic | €311.90 | €182.95 | -41.3% | 34.6% | -72.1% |

Same market, same 5 years, three completely different shapes. That contrast is the point.

## Nvidia — trend

![NVDA chart](images/NVDA_chart.png)

A trend is a sustained direction that survives its own pullbacks. Nvidia is the textbook case: $18 to $207 in five years, and even a -66% drawdown in 2022 (down to about $11) didn't reverse it — the 90-day moving average kept sloping up through both the 2022 crash and the early-2025 dip. The pullbacks have no repeating rhythm; the direction does all the work.

## Coca-Cola — seasonal

![KO chart](images/KO_chart.png)

![KO monthly seasonality](images/KO_monthly_seasonality.png)

Seasonality is repetition locked to the calendar. On the daily chart KO just looks like slow climb plus noise (+49% over 5 years, the lowest volatility of the three at 16.4%). Grouping closing prices by calendar month across all 5 years is what exposes it: average prices peak in April–June (~$67–68) and trough in September–October (~$61–62). One caveat worth stating plainly: raw monthly averages are partly confounded by the overall upward trend, so this is evidence of a seasonal shape, not a clean seasonal decomposition. Detrending first (e.g. STL) is the obvious next step.

## Adidas — cyclic

![ADS.DE chart](images/ADS_DE_chart.png)

A cycle repeats too, but not on a fixed schedule. Adidas fell from ~€312 to ~€94 by late 2022, recovered to ~€260 by early 2025, then dropped again — boom-bust waves every 2–3 years, with a -72% maximum drawdown, the deepest of the three. The irregular gap between peaks is what separates cyclic from seasonal: the driver (major football tournaments, every 2–4 years) isn't tied to the calendar.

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
├── images/          # charts used above
├── stock_time_series_analysis.ipynb
└── README.md
```

## Run it

```bash
pip install yfinance pandas matplotlib plotly jupyter
jupyter notebook stock_time_series_analysis.ipynb
```

Run all cells top to bottom: it pulls 5 years of daily data for the three tickers, saves the CSVs, plots price with 30-day and 90-day moving averages, and builds an interactive Plotly version for zooming into peaks and troughs.

## What this covers from the course

- Identifying trend / seasonal / cyclic components in a real series
- Moving-average smoothing (30-day and 90-day) to separate signal from daily noise
- Monthly aggregation to expose seasonality
- Volatility and drawdown as basic risk summaries

## Limitations / next steps

- KO seasonality should be checked after detrending (STL decomposition) rather than on raw monthly averages.
- Pattern labels are assigned by inspection + summary stats; a formal test (e.g. autocorrelation at lag 252 for seasonality) would harden the claim.
- Prices are unadjusted closes for the headline returns; dividend-paying KO would look slightly better on adjusted close.
