# Time Series Patterns in Stock Prices

Every stock chart looks like noise until you zoom out far enough to see the shape underneath it. This project picks three companies where that underlying shape lines up almost perfectly with one of the three classic time series patterns — trend, seasonal, and cyclic — and uses 5 years of real closing price data to show it, not just describe it.

## The companies

| Company | Ticker | Pattern | Why this one |
|---|---|---|---|
| Nvidia | NVDA | Trend | AI/GPU demand has pushed the stock in one direction for years, dips get absorbed and the climb resumes |
| Coca-Cola | KO | Seasonal | Beverage demand rises every summer, same months, every year |
| Adidas | ADS.DE | Cyclic | Multi-year boom-bust swings tied to football tournament cycles, not the calendar |

## What's actually in this repo

```
├── data/
│   ├── NVDA.csv
│   ├── KO.csv
│   └── ADS_DE.csv
├── images/
│   ├── NVDA_chart.png
│   ├── KO_chart.png
│   ├── ADS_DE_chart.png
│   └── KO_monthly_seasonality.png
├── stock_timeseries_analysis.ipynb
└── README.md
```

## Running it yourself

```bash
pip install yfinance pandas matplotlib plotly jupyter
jupyter notebook stock_timeseries_analysis.ipynb
```

Run all cells top to bottom. It pulls 5 years of daily data for all three tickers, saves the raw CSVs, plots price with 30-day and 90-day moving averages, and also gives you an interactive Plotly version you can zoom and scrub through — genuinely more convincing than a static screenshot when you're trying to defend that a pattern is real.

---

## Nvidia — trend

![NVDA chart](images/NVDA_chart.png)

Nvidia went from about $20 in mid-2021 to over $210 by mid-2026. Along the way there's a rough patch in late 2022 where it drops to around $15, and another dip in early 2025 down to about $95 — both look scary in the moment, but neither one breaks the climb. The 90-day average line barely dips, it just keeps sloping upward the entire way through. That's the whole definition of a trend right there: a sustained direction that survives its own pullbacks, with no repeating rhythm to when those pullbacks happen. Compare that to the other two charts and Nvidia is the only one that never really comes back down to where it started.

## Coca-Cola — seasonal

![KO chart](images/KO_chart.png)

KO is messier to eyeball than Nvidia, but it moves in a series of repeating up-down waves, roughly one per year, layered on top of a slow overall climb from around $56 to $84. On the daily chart alone this could pass for noise. What actually confirms seasonality is grouping the price by calendar month across all 5 years (see `KO_monthly_seasonality.png`) — warmer months average out higher than colder ones, consistently, year after year. Nobody's buying more Coke in January. The key thing that makes this seasonal and not cyclic is that the repetition is locked to the calendar. Same months, every year, no exceptions.

## Adidas — cyclic

![ADS.DE chart](images/ADS_DE_chart.png)

This is the clearest chart of the three, honestly. Adidas starts near $335 in 2021, and by late 2022 it's crashed all the way down to about $95 — over a year of straight decline. Then it climbs back up to roughly $260 by early 2025, only to fall again to around $135 in 2026, before starting to recover once more. That's a full boom-bust wave roughly every 2-3 years, and the next one won't necessarily take the same amount of time as the last. Compare that to Coca-Cola's tidy yearly waves — Adidas swings on a much longer, irregular timeline, which tracks with what's actually driving it: major football tournaments (World Cup, Euros) that happen every 2 to 4 years, not on a fixed annual schedule. That irregular gap between peaks is exactly what separates cyclic from seasonal.

---

## The one-line distinction that actually matters

**Seasonal** = fixed period, tied to the calendar, happens every year without fail (Coca-Cola).
**Cyclic** = variable period, tied to something external, and the gap between peaks isn't constant (Adidas).
**Trend** = no repetition at all, just a sustained direction that survives its own dips (Nvidia).

## Honest limitation

Stock price is a noisy proxy for the actual business cycle — plenty of market-wide noise (rate hikes, general sentiment, etc.) gets layered on top of whatever real pattern exists underneath. A cleaner version of this would use quarterly revenue instead of daily closing price, especially for Adidas where the tournament effect shows up more clearly in sales numbers than in the stock itself. For this assignment, price is good enough to demonstrate the concept — just worth knowing where the shortcut is if it comes up in a viva.
