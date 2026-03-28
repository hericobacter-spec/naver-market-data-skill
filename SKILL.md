---
name: naver-market-data
description: Fetch Korean and US market data from Naver Finance and Naver Stock. Use when building dashboards, widgets, or scripts that need KOSPI/KOSDAQ indices, Korean stock watchlists, US indices (S&P 500, Dow Jones, Nasdaq), or US stock quotes from Naver-only sources. Also use when replacing Yahoo or Alpha Vantage with Naver endpoints or page parsing.
---

# Naver Market Data

Use this skill when the task is to source market data from Naver for Korean or US markets.

## What this skill covers

- Korean indices: KOSPI / KOSDAQ
- Korean stock watchlists from Naver mobile stock APIs
- US indices from Naver Finance world pages
- US stock quotes from Naver stock APIs
- Replacing Yahoo / Alpha Vantage dependencies with Naver-only data paths

## Data source map

### Korean market

- Watchlist market data:
  - `https://m.stock.naver.com/api/stocks/marketValue/KOSPI?page=1&pageSize=100`
  - `https://m.stock.naver.com/api/stocks/marketValue/KOSDAQ?page=1&pageSize=100`
- Korean stock detail / realtime:
  - `https://polling.finance.naver.com/api/realtime/hasu/{code}`
  - `https://m.stock.naver.com/api/stock/{code}/integration`
  - `https://m.stock.naver.com/api/stock/{code}/consensus`
- Korean indices:
  - `https://finance.naver.com/sise/sise_index.naver?code=KOSPI`
  - `https://finance.naver.com/sise/sise_index.naver?code=KOSDAQ`

### US market

- US indices:
  - `https://finance.naver.com/world/sise.naver?symbol=SPI@SPX`
  - `https://finance.naver.com/world/sise.naver?symbol=DJI@DJI`
  - `https://finance.naver.com/world/sise.naver?symbol=NAS@IXIC`
- US stock detail pages:
  - `https://m.stock.naver.com/worldstock/stock/AAPL.O/total`
  - `https://m.stock.naver.com/worldstock/stock/RGTI.O/total`
- US stock APIs:
  - `https://api.stock.naver.com/stock/{ticker}.O/price`
  - `https://api.stock.naver.com/stock/{ticker}.O/overview`

## Recommended implementation pattern

### 1. Keep settings separate

Do not store Korean and US watchlists in the same array.

Use:
- `marketWatchCodes` for Korean 6-digit codes
- `usMarketWatchSymbols` for US tickers

### 2. Prefer APIs before HTML parsing

Order of preference:
1. Stable JSON API
2. Mobile JSON endpoint
3. HTML page parsing

For US stocks, prefer `api.stock.naver.com/stock/{ticker}.O/price` over scraping `/worldstock/stock/.../total` HTML.

### 3. Normalize US symbols

For NASDAQ tickers, convert:
- `AAPL` -> `AAPL.O`
- `TSLA` -> `TSLA.O`
- `RGTI` -> `RGTI.O`

When the market suffix is already present, keep it as-is.

### 4. Response shape

Keep Korean and US market APIs aligned:

```ts
{
  indices: [...],
  watchlist: [...],
  fetchedAt: string,
  fallback: boolean,
  source: string
}
```

## Parsing guidance

### Korean index page

Use the dedicated index page and extract the current value and change block, not arbitrary page numbers.

### US index page

Use the world index page and prefer the first row of `dayTable` for stable latest close / daily change.

### US stock price API

`/stock/{ticker}.O/price` returns an array. Use the first element as the latest row.

Fields to map:
- `closePrice`
- `compareToPreviousClosePrice`
- `fluctuationsRatio`
- `localTradedAt`
- `openPrice`
- `highPrice`
- `lowPrice`

`/stock/{ticker}.O/overview` can provide company names.

## Important cautions

- Do not mix Alpha Vantage / Yahoo assumptions into Naver-only flows.
- Do not mix Korean watch codes and US symbols in one settings field.
- If HTML parsing is unavoidable, anchor on specific selectors or table blocks; never scrape all numbers in the whole page.
- For US pages, the rendered HTML may not contain price data; prefer internal Naver APIs when available.

## When to read more

If you need exact examples and implementation notes, read `references/endpoints.md`.
