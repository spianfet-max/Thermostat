# Thermostat

A live US macro heat map: about 60 FRED series across **inflation**, **jobs** and **activity**, each scored in standard deviations against its own 2016–19 monthly history. Red means hotter than normal, blue cooler; unemployment, jobless claims and financial conditions are flipped so red always means a hotter economy.

- Three heat gauges (inflation, jobs, activity) and headline figures
- A read-out written from the latest data
- Month-by-month heat grids per tab, sortable by hottest or coolest
- Drill-down charts (3Y, 5Y or since 2016) with the 2016–19 average and ±1 SD band, linked to each series on FRED
- English / 日本語, light and dark themes

Inspired by [EconHeatmap](https://econheatmap.org/).

## Data

FRED (Federal Reserve Bank of St. Louis), through [Keel](https://github.com/spianfet-max/keel)'s `/api/fred` endpoint (keyless, cached 6 hours).

- **Inside claude.ai** the page calls the `keel` connector (`api_fred`), with Firecrawl's FRED provider as a backup.
- **Anywhere else** (e.g. GitHub Pages) it calls Keel's REST API directly: `https://keel-api-tqpz.onrender.com/api/fred`. To point it at another Keel deployment, run `localStorage.setItem('keel-url', 'https://your-keel.onrender.com')` in the browser console. Keel's free Render instance sleeps, so the first load of the day can take up to a minute.

If no source answers, the page shows the last data saved in the browser.

Public data from free sources can be delayed or revised. Not investment advice.

## Run

It's a single self-contained `index.html`; open it in a browser or serve the folder.
