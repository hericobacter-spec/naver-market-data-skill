# Naver market endpoints

## Korean market

### Watchlist pages
- `https://m.stock.naver.com/api/stocks/marketValue/KOSPI?page=1&pageSize=100`
- `https://m.stock.naver.com/api/stocks/marketValue/KOSDAQ?page=1&pageSize=100`

### Korean stock detail
- `https://polling.finance.naver.com/api/realtime/hasu/{code}`
- `https://m.stock.naver.com/api/stock/{code}/integration`
- `https://m.stock.naver.com/api/stock/{code}/consensus`

### Korean indices
- `https://finance.naver.com/sise/sise_index.naver?code=KOSPI`
- `https://finance.naver.com/sise/sise_index.naver?code=KOSDAQ`

## US market

### US indices
- `https://finance.naver.com/world/sise.naver?symbol=SPI@SPX`
- `https://finance.naver.com/world/sise.naver?symbol=DJI@DJI`
- `https://finance.naver.com/world/sise.naver?symbol=NAS@IXIC`

### US stock pages
- `https://m.stock.naver.com/worldstock/stock/AAPL.O/total`
- `https://m.stock.naver.com/worldstock/stock/TSLA.O/total`
- `https://m.stock.naver.com/worldstock/stock/RGTI.O/total`

### US stock APIs
- `https://api.stock.naver.com/stock/AAPL.O/price`
- `https://api.stock.naver.com/stock/AAPL.O/overview`
- `https://api.stock.naver.com/stock/RGTI.O/price`
- `https://api.stock.naver.com/stock/RGTI.O/overview`

## Example field mapping

### US `/price` latest row
Use the first array item.

```json
{
  "closePrice": "252.89",
  "compareToPreviousClosePrice": "0.27",
  "fluctuationsRatio": "0.11",
  "localTradedAt": "2026-03-26T16:00:00-04:00",
  "openPrice": "252.12",
  "highPrice": "257.00",
  "lowPrice": "250.77"
}
```

### US `/overview`
Use `companyName` or `companyNameEng` for labels.

## Suggested symbol normalization

```ts
function toNaverUsSymbol(symbol: string) {
  const upper = symbol.trim().toUpperCase();
  if (upper.includes('.')) return upper;
  return `${upper}.O`;
}
```
