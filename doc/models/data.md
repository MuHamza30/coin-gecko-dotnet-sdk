
# Data

## Structure

`Data`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Price` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin price in usd |
| `PriceBtc` | `string` | Optional | coin price in btc |
| `PriceChangePercentage24h` | [`PriceChangePercentage24h`](../../doc/models/price-change-percentage-24-h.md) | Optional | coin price change percentage in 24 hours |
| `MarketCap` | `string` | Optional | coin market cap in usd |
| `MarketCapBtc` | `string` | Optional | coin market cap in btc |
| `TotalVolume` | `string` | Optional | coin total volume in usd |
| `TotalVolumeBtc` | `string` | Optional | coin total volume in btc |
| `Sparkline` | `string` | Optional | coin sparkline image url |
| `Content` | `string` | Optional | - |

## Example (as JSON)

```json
{
  "price": 171.88,
  "price_btc": "price_btc6",
  "price_change_percentage_24h": {
    "btc": 2.06,
    "usd": 23.86
  },
  "market_cap": "market_cap6",
  "market_cap_btc": "market_cap_btc8"
}
```

